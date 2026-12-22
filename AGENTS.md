# AGENTS.md for HiveMind-webchat

A chat page for [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core). The Python
program serves static files. The connection runs in the browser through
[HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js). `WebchatBridge` is an optional
Python client without a browser.

## Map

| Path | Content |
| :--- | :--- |
| `hivemind_webchat/__main__.py` | The `hivemind-webchat` command |
| `hivemind_webchat/webchat.py` | The Tornado server |
| `hivemind_webchat/templates/index.html` | The page and the libraries that it loads |
| `hivemind_webchat/static/js/app.js` | The form and the chat |
| `hivemind_webchat/bridge.py` | The Python bridge |
| `all_in_one/` | The launcher and the Docker image |
| `tests/` | All tests. `docs/testing.md` explains them |
| `docs/` | The documentation. Start at `docs/index.md` |

## Setup and tests

```bash
uv venv && uv pip install --prerelease=allow -e ".[e2e]"
.venv/bin/python -m pytest tests
npm install
HIVEMIND_JS_PATH=/path/to/HiveMind-js/static/js/hivemind.js PYTHON=.venv/bin/python npm test
```

## Rules of this code

- The web server never connects to hivemind-core. Only the browser page and `WebchatBridge` do.
- The page speaks protocol v3 only. Never set the `legacyHub` option of HiveMind-js.
- Set `globalThis.HiveMindNoble` before `hivemind.js` loads.
  `tests/page_noise_provider_order.test.mjs` checks this.
- Text from the user and from the server is untrusted. Write it with `.text()`, never as HTML.
- Show each connection failure in the chat. Never connect again by itself after a refusal.
- The browser and hivemind-core can be on different machines. Never assume a shared file system.
- Never put an access key or a password in source, tests or documentation.

## Rules for changes

- Branch from `dev` and open a draft pull request against `dev`. Never push to `dev` or `master`,
  and never merge a release pull request.
- Use conventional commits. `feat:` is only for a feature that a user sees.
- Each pull request, issue and comment that an agent writes starts with a line that names the
  model and says that no human reviewed the text.
- Dependencies go in `pyproject.toml` with a minimum version. Use no lockfile and no git URL, and
  add no GPL or AGPL dependency. `package.json` is for test tools only.
- A regression test fails before the fix and passes after it, and it checks real behavior, not
  only that a mock was called.
- Documentation is timeless and has no notes about the change. Run each command before you
  document it.
