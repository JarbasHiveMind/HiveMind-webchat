# Troubleshooting
<!-- agent-hint
covers: each message of the page, its cause and its fix
source: hivemind_webchat/static/js/app.js
generated: no
verify: for t in 'Could not connect to HiveMind: ' 'Hivemind connection lost...' 'Message not sent: ' 'Error connecting to HiveMind: ' 'did not answer'; do grep -qF "$t" hivemind_webchat/static/js/app.js || exit 1; done
see: testing.md
-->

Find the text that you see in the chat, and do the fix below it.

## The browser does not load the page

Check that `hivemind-webchat` runs. On the same computer, open `http://localhost:9090`, or use the
port that you set with `--port`. From another computer, read [Deployment](deployment.md).

When the page loads and **Connect to HiveMind** does nothing, the browser could not load a script.
Look for failed requests in its console (F12).

## `Could not connect to HiveMind: ...`

| The text contains | Cause and fix |
| :--- | :--- |
| `invalid api key` | The access key is wrong, or the client was deleted. Compare it with `hivemind-core list-clients` |
| `wrong PSK/password or tampered negotiation` | The password or the PSK is wrong |
| `too many failed handshakes` | hivemind-core blocks an access key after repeated failed handshakes. Correct the password, wait one minute and submit the form again |
| `connection refused before handshake completed` | The browser did not reach the server, or it does not trust the certificate of a `wss://` server. Other causes are an empty **Password** with no **Provisioned PSK**, and a server that is too old for protocol v3. Check the address, the port and the password. Use the port of hivemind-core, not 9090. For `wss://`, see [TLS on the server](deployment.md#tls-on-the-server) |
| `did not answer` | The handshake did not finish in 15 seconds. Check the address, the port and the firewall of the server |
| `handshake failed:` with `digest`, or `failed to initialize Noise handshake:` | The page is on plain `http://` and not on `localhost` or `127.0.0.1`. See [Why TLS is necessary](deployment.md#why-tls-is-necessary). Two other causes give the second text. A **Server key pin** that is not exactly 64 hexadecimal characters: correct the pin, or leave the field empty. An old browser without X25519 in its Web Crypto functions: update the browser |
| `server Noise static key mismatch` | The key of the server is not the key in **Server key pin**. Correct the pin, in lowercase, or leave the field empty |
| `handshake failure:` | The server refused the handshake. With a value in **Server key pin**, a wrong pin, password or PSK can give this text. Correct the value, or leave the pin empty |

## `Error connecting to HiveMind: ...`

The page could not start the connection. Check that **IP** has a value and that **Port** is a number. A
**Provisioned PSK** has exactly 64 hex characters.

## `HiveMind error: ...`

The client reports a problem outside a connection attempt. When the button shows
**Connect to HiveMind**, submit the form again.

## `Hivemind connection lost...` directly after the greeting

hivemind-core has another key for this access key. You used the access key in another browser,
cleared the site data, or changed the page address, **IP** or **Port**.

The server log has `contradicts the pinned key`. Create a client for this browser, or forget the
old key:

```bash
hivemind-core reset-noise-pin NODE_ID
```

`hivemind-core list-clients` shows the node ID.

## `Message not sent: ...`

The page is not connected. Select the button at the top and submit the form again. The page does
not connect again by itself.

## No answer arrives

1. Read the log of hivemind-core. `policy denied 'recognizer_loop:utterance'` means that the
   client may not send text. Allow it with
   `hivemind-core allow-msg recognizer_loop:utterance NODE_ID`.
2. When the log has no such line, check that the agent runs and that it is connected to
   hivemind-core.

---
[← How it works](architecture.md) · [Home](index.md) · [Testing →](testing.md)
