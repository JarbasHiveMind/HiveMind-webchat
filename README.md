# HiveMind WebChat
<!-- agent-hint
covers: what the package does, install, one quickstart, links to all documentation
source: hivemind_webchat/__main__.py, hivemind_webchat/templates/index.html
generated: no
verify: hivemind-webchat --help | grep -q "default 9090"
see: docs/index.md
-->

Chat with your [HiveMind](https://github.com/JarbasHiveMind/HiveMind-core) assistant from a web
page. A small Python program serves the page, and the page connects from your browser to
hivemind-core over an encrypted connection.

![A chat in the page: the user asks what time it is and the answer appears below](docs/img/chat.png)

> [!NOTE]
> This is pre-release software. Behavior can change between releases.

## Install

You need Python 3.11 or later.

```bash
pip install --pre -U hivemind-webchat
```

## Quickstart

You need a running [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) with an agent
behind it, which answers the questions. The page needs protocol v3, and the stable hivemind-core
4.0.0 is too old. Install a prerelease on the server:

```bash
pip install --pre -U hivemind-core
```

On the server, create a client that may send text:

```bash
hivemind-core add-client --name webchat --allow recognizer_loop:utterance
```

The command prints an access key and a password. On your computer, start the page:

```bash
hivemind-webchat
```

```text
Starting WebChat: 127.0.0.1:9090
```

Open `http://localhost:9090` and select **Connect to HiveMind**. Enter the address of
hivemind-core, the port `5678`, the access key and the password. The page shows
`Welcome to the HiveMind Webchat client!`. Type a message.

## Documentation

| Page | When to read it |
| :--- | :--- |
| [Getting started](docs/getting-started.md) | You connect the page for the first time |
| [Configuration](docs/configuration.md) | You change the port, the address or the connection options |
| [Deployment](docs/deployment.md) | Other computers must open the page |
| [How it works](docs/architecture.md) | You want to know which part does what, or use the Python bridge |
| [Troubleshooting](docs/troubleshooting.md) | The page does not load, connect or answer |
| [Testing](docs/testing.md) | You change the code |

## Related projects

- [HiveMind-js](https://github.com/JarbasHiveMind/HiveMind-js): the client library of the page
- [hivemind-webspeech](https://github.com/JarbasHiveMind/hivemind-webspeech): a page that listens
  to the microphone
- [HiveMind-cli](https://github.com/JarbasHiveMind/HiveMind-cli): text chat in a terminal

## Credits

The chat page comes from
[jcasoft/external-services](https://github.com/jcasoft/external-services).

## License

Apache 2.0. See [LICENSE](./LICENSE).
