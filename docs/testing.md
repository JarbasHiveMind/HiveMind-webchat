# Testing
<!-- agent-hint
covers: the Python and JavaScript tests, what they need, and the dependencies of the package
source: tests/, package.json, pyproject.toml, .github/workflows/
generated: no
verify: for f in $(grep -o 'tests/[A-Za-z0-9_./-]*\.\(mjs\|py\)' docs/testing.md | sort -u); do test -f "$f" || exit 1; done
see: index.md
-->

The package has Python tests for the server and the bridge, and Node.js tests for the page.

## Python tests

```bash
uv venv
uv pip install --python .venv/bin/python --prerelease=allow -e ".[e2e]"
.venv/bin/python -m pytest tests
```

| File | What it tests |
| :--- | :--- |
| `tests/e2e/test_webchat_hivemind_e2e.py` | The bridge against a real hivemind-core on a local port, with an answer that comes back |
| `tests/test_smoke.py` | Import, version and construction, without a network |
| `tests/test_server_bind.py` | The address and port options |
| `tests/test_identity_app_name.py` | The name of the bridge identity |
| `tests/test_frontend_js.py` | Runs the `app_*.test.mjs` files. Skipped without Node.js |
| `tests/test_layout_render.py` | The layout in Chromium. Skipped without Playwright |
| `tests/test_dead_code.py` | The package has no unused assets, and `app.css` loads nothing from another host |

## JavaScript tests

You need Node.js and the Python environment from the section above:

```bash
npm install
npm run fetch-client
PYTHON=.venv/bin/python npm test
```

`npm run fetch-client` downloads the [HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js)
client into `tests/vendor/`.

To test another copy, set `HIVEMIND_JS_PATH` to the absolute path of its `hivemind.js`. That copy
must be able to load the `@noble` packages, so run `npm install` in its repository too. Without
`HIVEMIND_JS_PATH`, two of the tests prefer a `HiveMind-js` folder next to this repository.

| File | What it tests |
| :--- | :--- |
| `tests/page_noise_provider_order.test.mjs` | The page sets the cryptography libraries before it loads the client |
| `tests/v3_negotiation.test.mjs` | The choice of the encryption suite and the PSK |
| `tests/e2e.mjs` | The client against a real hivemind-core, which must receive one message |
| `tests/app_connection.test.mjs`, `tests/app_escaping.test.mjs`, `tests/app_accessibility.test.mjs` | The page script. `npm test` does not run them, the Python tests do |

`npm run test:v3` runs the first two and needs no Python. When `tests/e2e.mjs` ends with a
fixture timeout, the Python program did not start in time. Check the `PYTHON` variable first.

## Dependencies

| Package | Used for |
| :--- | :--- |
| `tornado` | The web server |
| `hivemind-bus-client` | The Python bridge |
| `ovos-utils` | The log of the bridge and the launcher |

`pyproject.toml` has the versions. The minimum version of `hivemind-bus-client` is a pre-release,
because the bridge needs protocol v3. The `e2e` extra adds
[hivescope](https://github.com/JarbasHiveMind/hivescope) and hivemind-core for the tests.
`package.json` has test tools only: the page loads its libraries from public servers.

---
[← Troubleshooting](troubleshooting.md) · [Home](index.md)
