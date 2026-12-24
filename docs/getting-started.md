# Getting started
<!-- agent-hint
covers: from a running hivemind-core to a first message in the page
source: hivemind_webchat/__init__.py, hivemind_webchat/static/js/app.js
generated: no
verify: grep -q "Welcome to the HiveMind Webchat client!" hivemind_webchat/static/js/app.js
see: configuration.md
-->

Do these steps to send a first message to your assistant.

## Before you start

- [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) runs with an agent behind it,
  which answers the questions. With no agent, a question gets no answer.
  [Install and run a server](https://github.com/JarbasHiveMind/HiveMind-core/blob/dev/docs/install-and-run.md)
  has the steps.
- The server is a hivemind-core prerelease. The page needs protocol v3, and the stable release
  4.0.0 is too old: `pip install --pre -U hivemind-core`.
- You can use the command line of the server.
- Your computer has Python 3.11 or later, a browser and internet access. The page loads its
  libraries from public servers.

## 1. Create the client

On the server:

```bash
hivemind-core add-client --name webchat --allow recognizer_loop:utterance
```

The command prints a node ID, an access key and a password. A client may send nothing that you
did not allow, so do not leave out `--allow`.

## 2. Start the page

On your computer:

```bash
pip install --pre -U hivemind-webchat
hivemind-webchat
```

```text
Starting WebChat: 127.0.0.1:9090
```

## 3. Connect

Open `http://localhost:9090` and select **Connect to HiveMind**.

| Field | Value |
| :--- | :--- |
| **IP** | The address of hivemind-core, for example `127.0.0.1` |
| **Port** | The port of hivemind-core, usually `5678`. Not the port of the page |
| **Access Key** | From step 1 |
| **Password** | From step 1 |

Select **Submit**. The button changes to **Connected**, and the page greets you:

```text
Welcome to the HiveMind Webchat client!
```

## 4. Send a message

Type "what time is it" and press Enter. The answer of the assistant appears below your message.

Use one access key for each browser. The browser makes its own key pair, and hivemind-core keeps
the public key of the first connection.

The browser stores the private key for one combination of page address, **IP**, **Port** and
**Access Key**. When the page address, the **IP** or the **Port** changes, the browser makes
another key pair for the same access key, and hivemind-core refuses it.
[Troubleshooting](troubleshooting.md#hivemind-connection-lost-directly-after-the-greeting) has the
fix.

---
[Home](index.md) · [Configuration →](configuration.md)
