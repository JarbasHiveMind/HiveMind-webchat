# Troubleshooting
<!-- agent-hint
covers: each message of the page, its cause and its fix
source: hivemind_webchat/static/js/app.js
generated: no
verify: for t in 'Could not connect to HiveMind: ' 'Hivemind connection lost...' 'Message not sent: ' 'the hub did not answer'; do grep -qF "$t" hivemind_webchat/static/js/app.js || exit 1; done
see: testing.md
-->

Find the text that you see in the chat, and do the fix below it.

## The browser does not load the page

Check that `hivemind-webchat` runs, and open the address that it printed. From another computer,
read [Deployment](deployment.md).

When the page loads and **Connect to HiveMind** does nothing, the browser could not load a script.
Look for failed requests in its console (F12).

## `Could not connect to HiveMind: ...`

| The text ends with | Cause and fix |
| :--- | :--- |
| `invalid api key` | The access key is wrong, or the client was deleted. Compare it with `hivemind-core list-clients` |
| `wrong PSK/password or tampered negotiation` | The password or the PSK is wrong |
| `connection refused before handshake completed` | The browser did not reach the server. Check the address and the port. Use the port of hivemind-core, not 9090 |
| `the hub did not answer` | The server accepted the connection and sent nothing for 15 seconds. Check the port |
| `Cannot read properties of undefined (reading 'digest')` | The page is on plain `http://` and not on `localhost`. See [Why TLS is necessary](deployment.md#why-tls-is-necessary) |

## `Hivemind connection lost...` directly after the greeting

hivemind-core has another key for this access key, because you used it in another browser or
cleared the site data. The server log has `contradicts the pinned key`. Create a client for this
browser, or forget the old key:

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
2. When the log has no such line, check that the assistant runs and that it is connected to
   hivemind-core.

---
[← How it works](architecture.md) · [Home](index.md) · [Testing →](testing.md)
