---
title: How do I share an app running on my computer with someone outside my network?
slug: /knowledge-base/deploy/share-local-app-outside-network
description: Let someone on another network try a Streamlit app that runs on your computer, using a tunnel or a private network instead of deploying the app.
keywords: share local app, share localhost, tunnel, cloudflared, ngrok, tailscale, remote access, work in progress, websocket, corsAllowedOrigins
---

# How do I share an app running on my computer with someone outside my network?

## Problem

You're running an app with `streamlit run` on your own computer. You want someone on another network to try it, such as a colleague or client reviewing a work-in-progress version, and you don't want to deploy it yet.

## Solution

When you run `streamlit run`, Streamlit prints a **Local URL** (`http://localhost:8501`) that works on your computer and a **Network URL** that works for other devices on the same network. People on other networks can't open either one.

To let them in without deploying your app, run a tunnel or a private network tool on your computer and point it at `http://localhost:8501`. The other person then opens the address it gives you in their browser. The options below are in alphabetical order.

- **[Cloudflare Quick Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/trycloudflare/)**
  - **You set up:** `cloudflared tunnel --url http://localhost:8501`. You don't need a Cloudflare account or domain. You get a temporary `trycloudflare.com` address that changes each time you start the tunnel. Cloudflare says Quick Tunnels are for testing and development.
  - **They need:** A browser. With `--allowed-mail`, they also need an email address that receives a one-time PIN. They don't need a Cloudflare account.
  - **Who can open it:** Anyone with the address, or, with `--allowed-mail` (cloudflared 2026.9.2 or later), only the email addresses you allow.
- **[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)**
  - **You set up:** A Cloudflare account, a domain on Cloudflare, and `cloudflared` running on your computer. You map a public hostname to `http://localhost:8501`.
  - **They need:** A browser.
  - **Who can open it:** Anyone who has the hostname. You can add [Cloudflare Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/) to require sign-in.
- **[ngrok](https://ngrok.com/docs/getting-started/)**
  - **You set up:** An ngrok account: `ngrok config add-authtoken <token>`, then `ngrok http 8501`.
  - **They need:** A browser. On the free plan, ngrok shows a warning page before HTML pages. Paid plans remove it.
  - **Who can open it:** Anyone with the address, unless you add sign-in rules with ngrok's [Traffic Policy](https://ngrok.com/docs/gateway/traffic-policy/).
- **[Tailscale Funnel](https://tailscale.com/kb/1223/funnel)**
  - **You set up:** Tailscale on your computer, with Funnel enabled for your tailnet: `tailscale funnel 8501`.
  - **They need:** A browser. They don't need Tailscale.
  - **Who can open it:** Anyone on the internet who has the address.
- **[Tailscale Serve](https://tailscale.com/kb/1312/serve)**
  - **You set up:** Tailscale on your computer: `tailscale serve 8501`.
  - **They need:** A device on your tailnet.
  - **Who can open it:** Devices in your tailnet, subject to its access rules.

<Important>

Streamlit doesn't add a sign-in to your app. Anyone who can open the address can use your app, and your app runs with your computer's files, secrets, and network access. If only certain people should use it, choose an option that limits who can open the address, or add [user authentication](/develop/concepts/connections/authentication) to your app with `st.login()`.

</Important>

### Before you share

- An address that anyone can open works like a password: whoever has it gets in. Send it only to the people you mean, and stop the tunnel when you're done.
- If your app uses `st.login()`, set `redirect_uri` in `secrets.toml` to the public address followed by `/oauth2callback`, and register the same URL with your identity provider. A Quick Tunnel address changes each time you start it, so use an option with a fixed hostname for this.
- To keep your app available when your computer is off, [deploy it](/deploy) instead.

### If the app never finishes loading

Streamlit keeps a WebSocket connection open to `/_stcore/stream`. If the page shows skeleton elements forever and your terminal shows a message like this one, the tunnel or proxy is replacing the `Host` header with your local address:

```none filename="Terminal output"
Rejecting WebSocket connection with disallowed Origin or Host header: origin=https://example.trycloudflare.com, host=localhost:8501
```

Streamlit compares the browser's `Origin` header with the `Host` header, and it refuses the connection when they don't match and the origin isn't allowed. This happens, for example, when you set cloudflared's `httpHostHeader` origin setting to `localhost`, when an ngrok Traffic Policy sets the `host` header, or with nginx's default `proxy_set_header Host $proxy_host`. To fix it, do one of the following:

- Keep the original `Host` header. cloudflared, ngrok, and Tailscale keep it unless you configure them to replace it. In nginx, add `proxy_set_header Host $http_host;` and set up [WebSocket proxying](https://nginx.org/en/docs/http/websocket.html).
- Add the public address to `server.corsAllowedOrigins`, as in the following command.

```bash
streamlit run your_app.py --server.corsAllowedOrigins=https://example.trycloudflare.com
```

Don't set `server.enableCORS` to `false` to fix this. That makes Streamlit accept a WebSocket connection from any website. For other loading problems, see [App is not loading when running remotely](/knowledge-base/deploy/remote-start).
