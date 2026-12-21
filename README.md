# Kbootar

Kbootar — messenger for your APIs.

This repo holds releases only — no source code lives here.

## Features

- Request builder — method, URL, headers, params, body (raw, form-data, urlencoded, binary)
- Auth — Basic, Bearer, API key, OAuth2 (client credentials), JWT
- Collections with folders; import from Postman, Insomnia, cURL, HAR; export/import as `.kbtr`
- Environments with variable substitution; multiple workspaces
- Response viewer — status, timing, headers, cookies
- TLS inspection — certificate chain, trust status, self-signed detection; mutual TLS (client certificates)
- Cookie jar; HTTP/HTTPS proxy support
- Remote Executor mode — send requests through a service you run on another machine or network
- Pre-request and test scripts
- History, grouped by host
- Pipelines — chain saved requests with If, Repeat, Parallel, checks and scripts on a canvas, and keep each run's results
- Git panel — stage, commit, fetch, pull and push the workspace's collections, environments and pipelines, with branches and remotes
- Workspace password — once set, credential fields and secret variables are written to the workspace's files encrypted, so they can be committed
- Auto-updates

## See it in action

### Send a request

![Send a request](gifs/send-request.gif)

Pick a method, type an address and press Send. The desktop app makes the call itself, so there is no browser sandbox and no CORS in the way. Headers, query parameters, the body and auth each have their own tab, and the response shows its status, timing and headers beside the body.

---

### Import a cURL command

![Import a cURL command](gifs/curl-import.gif)

Paste a cURL command and Kbootar turns it into a request: the method, address, headers, query parameters and body each land in their own place, ready to edit and send. Any request can be copied back out as cURL too.

---

### TLS certificate inspection

![TLS certificate inspection](gifs/tls-inspection.gif)

Every HTTPS response comes with what the connection looked like: the server's certificate chain, issuer, subject and names, validity dates, whether it is trusted or self-signed, and the TLS version and cipher suite that were agreed. A chain with 30 days or fewer left is marked on the response. Custom CA certificates and client certificates for mutual TLS (PEM or PKCS#12) are set per workspace.

---

### Switch environments

![Switch environments](gifs/environments.gif)

Keep values such as a base URL or a client ID in an environment and refer to them as `{{name}}` anywhere in a request. Switching the environment in the header changes where the same saved request goes, with nothing else to edit.

---

### Organize requests into collections

![Organize requests into collections](gifs/collections.gif)

Save requests into collections and folders, then move, clone and delete them from the sidebar. A saved request keeps its auth, settings and scripts. Collections are plain files in the workspace folder, so they can be backed up or kept in Git.

---

### OAuth2 client credentials — fetched once, cached after

![OAuth2 client credentials](gifs/oauth2.gif)

Fill in the token endpoint, client ID and secret once. Kbootar fetches a token on the first send and reuses it until shortly before it expires, so later sends go straight out. Tokens are held in memory only and never written to disk. *Always fetch a new token* skips the cache for a request. Client credentials is the one grant supported today.

---

### Cookie jar — captured automatically, reused automatically

![Cookie jar](gifs/cookie-jar.gif)

Each workspace has its own cookie jar. Cookies a server sets are stored under their domain and path rules and sent back on later requests that match, the way a browser would. The Cookie Jar panel lists them by domain and can delete one cookie, one domain's cookies or all of them.

---

### Request history, grouped by host

![Request history](gifs/history.gif)

Every request sent is recorded with its response. The History tab groups entries by host, and opening one brings back the whole request and response as they were. Entries can be deleted one at a time, per address, or all at once.

---

### Prepare and Evaluate scripts — mutate the request, assert on the response

![Prepare and Evaluate scripts](gifs/hooks.gif)

A request can carry two small JavaScript scripts. *Prepare* runs before the send and can change the request; *Evaluate* runs after it and can check the response. Scripts run in a sandbox with no access to files, the network or the rest of the app, and scripts that arrive with an imported collection do not run until you trust them.

---

### Export and import collections as `.kbtr`

![Export and import .kbtr](gifs/kbtr.gif)

Export a collection as a single `.kbtr` file, choosing which environments go with it, and import it on another machine or hand it to a teammate. Credentials are left out of an export unless you tick *Include credentials*. Kbootar also imports Postman collections, Insomnia exports, OpenAPI specifications, HAR files and cURL commands.

---

### Response viewer — raw/preview toggle and search

![Response viewer](gifs/response-viewer.gif)

JSON, XML, HTML and plain-text bodies are each shown formatted, with a toggle between the raw body and a rendered preview for HTML. Search finds text anywhere in the body.

---

### Pipelines — chain requests and checks, and see the path a run took

![Pipelines](gifs/pipelines.gif)

A pipeline runs saved requests one after another on a canvas and passes values from one response into the next request. Logic blocks sit between them: If, Switch, Repeat, Parallel, Wait, checks, scripts and more. During a run the path it takes lights up, green where a block passed and red after one that failed. Each run's results are kept, so two runs can be compared block by block.

---

### Git panel — stage, commit and review changes without leaving the app

![Git panel](gifs/git-panel.gif)

When a workspace folder is in a Git repository, the Git tab shows what changed and lets you tick files into a commit, read a diff, and fetch, pull and push, with branches and remotes managed from the same panel. Before a commit it looks through the staged files for credentials saved as plain text. It runs the Git already installed on your machine.

---

### Workspace password — encrypt the secrets a workspace keeps in its files

![Workspace password](gifs/workspace-password.gif)

Credentials in a workspace are saved as plain text until you set a workspace password. With one set, the credential fields of saved requests and the variables marked secret are written to the workspace's files encrypted, while names and every other value stay readable. The files can then be committed and shared, and the secrets open only with the password. A forgotten password cannot be recovered.

## Remote Executor

In Remote mode the app sends each request through a service you run, so the call leaves from that network instead of your machine. That helps when the target is only reachable from a VPN, a corporate network, or a host that holds the private CAs and client certificates.

[kbootar/remote-executor](https://github.com/kbootar/remote-executor) has the OpenAPI spec for that service and a Spring Boot reference implementation. To write your own in any language, implement `POST /api/execute` as described in the spec.

## Download

| | macOS (Apple Silicon + Intel) | Windows (x64) |
|---|---|---|
| **Beta** — available now | [Download .dmg](https://github.com/kbootar/app/releases/download/latest-beta/kbootar-beta_universal.dmg) | [Download .exe](https://github.com/kbootar/app/releases/download/latest-beta/kbootar-beta_x64-setup.exe) |
| **Stable** — coming soon | Coming soon | Coming soon |

The beta links always point to the newest beta build. Earlier builds are on the [releases page](https://github.com/kbootar/app/releases), marked Pre-release.

macOS builds are signed and notarized by Apple, so there is no security warning on first open.

Each release also has a `kbootar-beta_<version>_universal.app.tar.gz`. Only the in-app auto-updater uses it; don't install it by hand.

## Channels

- **Beta** (`kbootar Beta.app` on macOS) — available now. New features land here first, so it can be less polished. It installs side by side with stable.
- **Stable** (`kbootar.app`) — coming soon, for everyday use once beta has settled.

Installed builds update automatically — checked every 2 hours, whenever the app regains focus, or on demand from the app's "Check for Updates…" menu item.

## Feedback & issues

- In-app: the feedback button in the header
- Here: [open an issue](https://github.com/kbootar/app/issues)
