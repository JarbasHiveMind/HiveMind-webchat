# Deployment
<!-- agent-hint
covers: how to serve the page to other computers, with TLS or with Docker
source: hivemind_webchat/__init__.py, all_in_one/Dockerfile, all_in_one/launch.py
generated: no
verify: grep -q "WEBCHAT_HOST=0.0.0.0" all_in_one/Dockerfile && grep -q "EXPOSE 9090" all_in_one/Dockerfile
see: architecture.md
-->

By default, only your own computer can open the page. Other computers need HTTPS for the page and
TLS for hivemind-core.

## Why TLS is necessary

Browsers have two rules:

- They hide the encryption functions from a page on plain `http://`, except on `localhost` and
  `127.0.0.1`. The handshake then fails.
- They do not let an `https://` page open a plain `ws://` connection to another machine.

| The page is on | hivemind-core is at | Result |
| :--- | :--- | :--- |
| `http://localhost` or `http://127.0.0.1` | `ws://` anywhere | Works |
| `https://` | `wss://` with a valid certificate | Works |
| `https://` | `ws://` on another machine | The browser blocks the connection |
| `http://` on another machine | Any | The handshake fails |

## TLS on the server

Set `ssl` to `true` under `network_protocol.hivemind-websocket-plugin` in the `server.json` of
hivemind-core. `cert_dir` and `cert_name` select the certificate and the key. Use a certificate
that the browser trusts.

When neither file exists, hivemind-core makes a self-signed certificate,
which a browser does not trust by default. When only one of the two files exists, the server does
not start its WebSocket listener, and the log names the missing file.

Restart the server, and write `wss://` in the **IP** field of the page.

## Put the page behind a proxy

`hivemind-webchat` speaks plain HTTP. Keep it on `127.0.0.1` and put a web server with TLS in
front of it. An nginx example:

```nginx
server {
    listen 443 ssl;
    server_name webchat.example.com;
    ssl_certificate     /etc/ssl/webchat.crt;
    ssl_certificate_key /etc/ssl/webchat.key;

    location / {
        proxy_pass http://127.0.0.1:9090;
    }
}
```

The page asks for no login, so everybody who reaches the address can open it. They still need an
access key and a password to connect.

## Docker

Build the image from the root of the repository:

```bash
docker build -t hivemind-webchat -f all_in_one/Dockerfile .
docker run -p 127.0.0.1:9090:9090 hivemind-webchat
```

The image has the page and the launcher. It does not contain hivemind-core or an assistant.

To start the bridge too, add its options after the image name:

```bash
docker run -p 127.0.0.1:9090:9090 hivemind-webchat \
    --access-key ACCESS_KEY --password PASSWORD --host ws://SERVER --port 5678
```

The bridge keeps its key in the home folder of the container. A second container from the image
has another key, and hivemind-core refuses it. Use `docker start` for the same container, or run
`hivemind-core reset-noise-pin NODE_ID` before you make another one.

## The hosted page

The page at `jarbashivemind.github.io/HiveMind-webchat` is an old build that cannot connect to
hivemind-core ([issue 68](https://github.com/JarbasHiveMind/HiveMind-webchat/issues/68)).
Serve the page yourself.

---
[← Configuration](configuration.md) · [Home](index.md) · [How it works →](architecture.md)
