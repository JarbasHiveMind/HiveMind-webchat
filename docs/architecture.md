# How it works
<!-- agent-hint
covers: the parts of the package, the protocol features of the page, and the Python bridge
source: hivemind_webchat/__init__.py, hivemind_webchat/webchat.py, hivemind_webchat/bridge.py, hivemind_webchat/static/js/app.js
generated: no
verify: python -c "import inspect; from hivemind_webchat.bridge import WebchatBridge as B; assert list(inspect.signature(B).parameters) == ['access_key','host','port','password','self_signed','lang','bus','identity']"
see: troubleshooting.md
-->

The Python program only serves files. The connection to hivemind-core runs in your browser.

```mermaid
flowchart LR
    P[hivemind-webchat] -- HTML, scripts --> B[Browser page]
    B -- encrypted WebSocket --> C[hivemind-core]
    C --> A[Assistant]
    R[Python bridge, optional] -- encrypted WebSocket --> C
```

## The parts

| Part | Does |
| :--- | :--- |
| `hivemind_webchat/__init__.py` | `WebChat`, a Tornado web server. `/` gives the page, and `/static` gives its files |
| `hivemind_webchat/templates/index.html` | The page. It loads [HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js) and two cryptography libraries from jsDelivr, jQuery from Google and Bootstrap from BootstrapCDN |
| `hivemind_webchat/static/js/app.js` | The form, the chat and the messages |
| `hivemind_webchat/bridge.py` | The optional Python client |

The page loads HiveMind-js from its `dev` branch, so the client version can change while this
package stays the same ([issue 69](https://github.com/JarbasHiveMind/HiveMind-webchat/issues/69)).

## A message

1. You type text. The page sends it as a `recognizer_loop:utterance` message. The message names
   no language.
2. hivemind-core checks that the client may send this type, and gives it to the agent.
3. The agent answers with a speech message. The page shows its text and plays no sound.

## Protocol features

| Feature | The page | The Python bridge |
| :--- | :--- | :--- |
| Protocol version | 3 only | 3. With an older server it uses the legacy handshake |
| Handshake | Noise `XXpsk2`. `KKpsk0` when you enter a server key and the server has the key of this browser | Noise `XXpsk2`, then `KKpsk0` |
| Encryption | ChaCha20-Poly1305 or AES-256-GCM | ChaCha20-Poly1305 or AES-256-GCM |
| Messages above 65000 bytes from hivemind-core | No. The connection ends | Yes |
| Connects again after a lost connection | No. Submit the form again | Yes |

The page refuses a server that is older than protocol v3.

## The Python bridge

`WebchatBridge` sends text to the assistant from Python, without a browser:

```python
import time
from hivemind_webchat.bridge import WebchatBridge

bridge = WebchatBridge(access_key="ACCESS_KEY", host="ws://127.0.0.1", port=5678, password="PASSWORD")
bridge.say("hello")
time.sleep(5)
```

The constructor returns when the connection is ready. It raises `ConnectionRefusedError` when the
server refuses the access key. With a wrong password it tries again, and it raises
`ConnectionRefusedError` when hivemind-core blocks the access key after repeated failed
handshakes. It waits without a time limit when the server does not answer.

The bridge writes each answer to the log as `HiveMind: <answer>`. To use the answer in your
program, make a subclass and override `handle_speak(message)`. The text is in
`message.data["utterance"]`.

The `lang` argument sets the language of your text and defaults to `en-us`.

The bridge does not connect to the page. It needs its own access key, and the permission to send
`recognizer_loop:utterance`.

The bridge keeps its identity in `~/.config/hivemind/webchat/`. When that folder has no identity
file and `~/.config/hivemind/_identity.json` exists, it uses the shared
file.

---
[← Deployment](deployment.md) · [Home](index.md) · [Troubleshooting →](troubleshooting.md)
