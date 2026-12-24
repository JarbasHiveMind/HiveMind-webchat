# HiveMind WebChat documentation
<!-- agent-hint
covers: the reading order of the documentation and the shortest working setup
source: docs/
generated: no
verify: for f in getting-started configuration deployment architecture troubleshooting testing; do test -f docs/$f.md || exit 1; done
see: getting-started.md
-->

HiveMind WebChat is a chat page for your HiveMind assistant.

![A chat in the page: the user asks what time it is and the answer appears below](img/chat.png)

## Quickstart

```bash
pip install --pre -U hivemind-core                                          # on the server
hivemind-core add-client --name webchat --allow recognizer_loop:utterance   # on the server
pip install --pre -U hivemind-webchat                                       # on your computer
hivemind-webchat
```

The server must run with an agent behind it, which answers the questions.

Open `http://localhost:9090` and select **Connect to HiveMind**. Enter the address of hivemind-core,
the port `5678`, the access key and the password.

## Pages

| Page | What it covers |
| :--- | :--- |
| [Getting started](getting-started.md) | Create the client, start the page, send a message |
| [Configuration](configuration.md) | Command options, the connection form, the launcher |
| [Deployment](deployment.md) | TLS, Docker and access from other computers |
| [How it works](architecture.md) | The parts, the protocol features and the Python bridge |
| [Troubleshooting](troubleshooting.md) | Messages of the page and their fixes |
| [Testing](testing.md) | The Python and JavaScript tests, and the dependencies |

## Which client to use

| Client | Input | Output |
| :--- | :--- | :--- |
| **HiveMind WebChat** | Text in a browser | Text |
| [HiveMind-cli](https://github.com/JarbasHiveMind/HiveMind-cli) | Text in a terminal | Text |
| [hivemind-webspeech](https://github.com/JarbasHiveMind/hivemind-webspeech) | Microphone in a browser | Text, or speech that the browser makes |
| [hivemind-mic-satellite](https://github.com/JarbasHiveMind/hivemind-mic-satellite) | Microphone | Speech |
| [HiveMind-voice-sat](https://github.com/JarbasHiveMind/HiveMind-voice-sat) | Microphone, with local speech recognition | Speech |
