# Hermes Agent + SenseNova (Hostinger VPS, Docker)

📺 **Video walkthrough:** https://youtu.be/cFyi5Kx_abA

This guide connects Hermes Agent, running in Docker on a Hostinger VPS, to the SenseNova API as a custom provider. It also fixes the error you get as soon as Hermes uses a tool:

```
❌ custom rejected the request and retrying won't help: HTTP 400: inference request is invalid
```

---

## What you need

- A Hostinger VPS with Hermes Agent running in Docker
- A SenseNova API key (starts with `sk-`) from the SenseNova Token Plan console
- SSH access to your VPS (or the **Browser terminal** in Hostinger hPanel)

> 🔒 Never share your API key in videos, screenshots or chats. If it leaks, delete it in the SenseNova console and create a new one.

---

## Step 1: Log in to your VPS

Your VPS IP and root password are in **hPanel → VPS → Overview**.

```bash
ssh root@YOUR_VPS_IP
```

Or open **hPanel → VPS → Browser terminal**.

---

## Step 2: Find your Hermes container

```bash
C=$(docker ps --format '{{.ID}} {{.Image}} {{.Names}}' | grep -i hermes | head -1 | cut -d' ' -f1) && echo "Hermes container: $C"
```

All the commands below use `$C`. If you open a new terminal, run this step again.

---

## Step 3: Check your API key and see the available models

Replace `YOUR_SENSENOVA_KEY` with your key:

```bash
export SN_KEY="YOUR_SENSENOVA_KEY"
curl https://token.sensenova.ai/v1/models -H "Authorization: Bearer $SN_KEY"
```

You should get a list of models. For Hermes, use one of these chat models:

| Model ID | Notes |
|---|---|
| `sensenova-6.8-flash` | Main model (recommended) |
| `sensenova-6.8-flash-lite` | Lighter and faster |

The `sensenova-u1.5-*` models generate images. They can't be used as Hermes's chat model.

---

## Step 4: Set SenseNova as the Hermes provider

```bash
docker exec -it "$C" hermes config set model.provider custom
docker exec -it "$C" hermes config set model.base_url https://token.sensenova.ai/v1
docker exec -it "$C" hermes config set model.api_key "$SN_KEY"
docker exec -it "$C" hermes config set model.default sensenova-6.8-flash
docker exec -it "$C" hermes config set model.context_length 262144
```

⚠️ **Common mistake:** `model.default` is the model ID on its own (`sensenova-6.8-flash`). Don't add a prefix like `custom/sensenova-6.8-flash`. SenseNova doesn't recognise that name and rejects every request.

Check the result:

```bash
docker exec -it "$C" hermes config show
```

---

## Step 5: Install the SenseNova fix (required for tools)

**Why it's needed:** after Hermes runs a tool (terminal, web search and so on), it sends the model's reasoning back to SenseNova in two fields at once, `reasoning` and `reasoning_content`. SenseNova accepts either field alone, but rejects requests that contain both with `HTTP 400: inference request is invalid`. That's why plain chat works but anything involving a tool fails.

This command installs a small fix that removes the duplicate field before each request and leaves everything else unchanged. Then it restarts Hermes. Copy and paste the whole block:

```bash
C=$(docker ps --format '{{.ID}} {{.Image}} {{.Names}}' | grep -i hermes | head -1 | cut -d' ' -f1) && \
SP=$(docker exec "$C" /opt/hermes/.venv/bin/python -c "import site;print(site.getsitepackages()[0])") && \
docker exec -i -u root "$C" sh -c "cat > $SP/sn_reasoning_fix.py && echo 'import sn_reasoning_fix' > $SP/sn_reasoning_fix.pth" <<'EOF' && \
docker restart "$C" && echo "✅ SenseNova fix installed. Send /new in Hermes, then test."
# Fix for SenseNova + Hermes: SenseNova rejects messages that contain both
# "reasoning" and "reasoning_content" (HTTP 400 "inference request is invalid").
try:
    from collections.abc import Mapping as _M
    from openai.resources.chat.completions import completions as _c
    if not getattr(_c.Completions.create, "_sn_fix", False):
        def _one(m):
            if isinstance(m, _M) and "reasoning" in m and "reasoning_content" in m:
                return {k: v for k, v in m.items() if k != "reasoning"}
            if not isinstance(m, _M) and hasattr(m, "model_dump"):
                d = m.model_dump(exclude_none=True)
                if "reasoning" in d and "reasoning_content" in d:
                    d.pop("reasoning"); return d
            return m
        def _lst(x):
            if x is None or isinstance(x, (str, bytes)): return x
            try: return [_one(m) for m in x]
            except TypeError: return x
        def _fix(kw):
            if "messages" in kw: kw["messages"] = _lst(kw["messages"])
            eb = kw.get("extra_body")
            if isinstance(eb, _M) and "messages" in eb:
                eb = dict(eb); eb["messages"] = _lst(eb["messages"]); kw["extra_body"] = eb
            return kw
        _o = _c.Completions.create
        def _create(self, *a, **kw): return _o(self, *a, **_fix(kw))
        _create._sn_fix = True
        _c.Completions.create = _create
        _ao = _c.AsyncCompletions.create
        async def _acreate(self, *a, **kw): return await _ao(self, *a, **_fix(kw))
        _c.AsyncCompletions.create = _acreate
except Exception:
    pass
EOF
```

Check that the fix is active. This should print `True`:

```bash
docker exec -it "$C" /opt/hermes/.venv/bin/python -c "from openai.resources.chat.completions import completions as c; print(getattr(c.Completions.create, '_sn_fix', False))"
```

---

## Step 6: Test it

In Telegram (or wherever you chat with Hermes):

1. Send **`/new`** and approve it. This matters: a session that already failed stays broken.
2. Ask: **"what is the time in berlin right now?"**

This question makes Hermes use a tool. If you get the time back, everything works. 🎉

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Still getting `HTTP 400` | Send `/new` first. Old failed sessions keep failing. |
| `HTTP 401` | Wrong API key. Repeat Step 3 and Step 4. |
| `HTTP 404` | Wrong model ID. Copy it exactly from the list in Step 3. |
| Plain chat works, tool questions fail | The fix isn't installed or Hermes hasn't restarted. Repeat Step 5. |
| Broke after a Hermes update | Updates and container rebuilds remove the fix. Run Step 5 again. |
| More than one Hermes container | Step 2 picks the first one. Set `C=your-container-id` by hand. |

Read the Hermes error log:

```bash
docker exec -it "$C" sh -c 'grep -n -i "inference request is invalid" /opt/data/logs/agent.log | tail -n 20'
```

---

## Remove the fix

```bash
SP=$(docker exec "$C" /opt/hermes/.venv/bin/python -c "import site;print(site.getsitepackages()[0])")
docker exec -u root "$C" rm -f "$SP/sn_reasoning_fix.py" "$SP/sn_reasoning_fix.pth"
docker restart "$C"
```

---

## Notes

- This guide is for **Docker installs** of Hermes, such as on a Hostinger VPS. If Hermes is installed directly with pip or the install script, Python lives in a different place, so Step 5 won't work as-is.
- The fix is a workaround until Hermes or SenseNova fixes this compatibility bug.
