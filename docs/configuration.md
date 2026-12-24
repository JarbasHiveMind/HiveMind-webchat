# Configuration
<!-- agent-hint
covers: the command options, the connection form and the launcher options
source: hivemind_webchat/__main__.py, hivemind_webchat/templates/index.html, all_in_one/launch.py
generated: no
verify: hivemind-webchat --help | grep -q WEBCHAT_HOST && python all_in_one/launch.py --help | grep -q -- --self-signed
see: deployment.md
-->

The command has two options. All connection settings are in the page.

## The command

```bash
hivemind-webchat --port 8080
```

| Option | Default | Description |
| :--- | :--- | :--- |
| `--port` | `9090` | The port of the page. It has no relation to the port of hivemind-core |
| `--host` | `$WEBCHAT_HOST`, or `127.0.0.1` when it is not set | The address to listen on. `0.0.0.0` lets other computers open the page, but read [Deployment](deployment.md) first |

## The connection form

**IP**, **Port** and **Access Key** are necessary. You also need a **Password**, or a provisioned
PSK. The page does not save these values, so you enter them again after a reload.

The section **Protocol v3 (Noise)** has two optional fields:

| Field | Use |
| :--- | :--- |
| **Provisioned PSK** | A key of 64 hex characters that replaces the password |
| **Server key pin** | The static Noise public key of the server, 64 lowercase hex characters. The page then refuses a server with another key |

The server prints a PSK with this command:

```bash
hivemind-core derive-psk --password PASSWORD --node-id "SERVER_NODE_ID"
```

`PASSWORD` is the password of the client. `SERVER_NODE_ID` is the node id of the server. It is
not the Node ID that `add-client` prints.

The node id is the `public_key` value in the identity file of the server,
`~/.config/hivemind/hivemind-core/_identity.json` by default. The value is a PEM text of several
lines, and the file shows each line break as `\n`. Give the text to `--node-id` as one quoted
argument with real line breaks.

[Protocol v3](https://github.com/JarbasHiveMind/HiveMind-js/blob/dev/readme.md#protocol-v3-noise-handshake)
in HiveMind-js explains both fields.

For a server with TLS, write the scheme in the **IP** field, for example
`wss://assistant.example.org`.

## The launcher

`all_in_one/launch.py` in the repository serves the page and can also start a
[Python bridge](architecture.md#the-python-bridge). The Docker image uses it.

| Option | Default | Description |
| :--- | :--- | :--- |
| `--webchat-port` | `9090` | The port of the page |
| `--webchat-host` | `$WEBCHAT_HOST`, or `127.0.0.1` | The address to listen on |
| `--access-key` | none | Starts the bridge with this access key |
| `--host` | `ws://127.0.0.1` | The address of hivemind-core for the bridge, with its scheme |
| `--port` | `5678` | The port of hivemind-core for the bridge |
| `--password` | none | The password for the bridge |
| `--self-signed` | off | Accepts a self-signed certificate |

The last five options change nothing on the page.

---
[← Getting started](getting-started.md) · [Home](index.md) · [Deployment →](deployment.md)
