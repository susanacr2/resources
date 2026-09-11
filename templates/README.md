# My Hub

A single-file personal work hub. Sprints, a Kanban board, a backlog, documents and expenses, in one HTML file with no build step, no dependencies to install and no server.

Open `my-hub.html` in a browser. That is the whole setup.

There is no hosted version and no accounts to create. Every copy is self-hosted: you run the file, and if you want it on more than one device you point it at storage you control. Nobody else can see your hub, and the author holds none of your data.

## What it does

- **Sprints** organised by week, Monday to Sunday, with a done/total count per sprint
- **Tasks** with subtasks, priority, goals, due dates and status, all editable inline
- **Filters** on any property, stacked like Notion's, with the current view remembered
- **Kanban** scoped to one sprint at a time so the board reflects the week you are in
- **Documents** dragged straight from your file manager and kept in the browser
- **Expenses** with your own payment methods and card labels
- **Backup** across four independent layers, described below

## Setup

1. Open the file. The first screen asks you to choose a password.
2. It then asks what to call the workspace. A first name becomes "Maya's Workplace"; anything else is used as-is. Click the name in the sidebar to change it later.
3. Everything else is configured from inside the app.

### About that password

It is not a security boundary and the app says so. This is a client-side file, so anyone who can open the page can read the data in it whatever the login screen does. The password keeps a passer-by out of your hub and nothing more.

If you host this somewhere public and want real protection, put an access proxy in front of it — Cloudflare Access, Tailscale, basic auth at the web server. Do not rely on the login screen.

## Where your data lives

Nothing leaves your browser unless you turn on sync. There is no telemetry, no analytics and no phone-home.

Four layers, weakest to strongest:

| Layer | What it survives | Browser support |
|---|---|---|
| localStorage | Normal use, reloads | All |
| IndexedDB copy | One store being evicted or corrupted | All |
| Linked file on disk | Clearing your browser, switching browsers | Chrome, Edge |
| Sync endpoint | Losing the machine | All |

**Linked file** is the simplest strong option. Backup → Link a file, pick a location once, and every change is written there automatically.

**Sync** is for using the hub on more than one device. It is off by default and needs an endpoint you control. Backup → Sync has a Cloudflare Worker you can copy; a free KV namespace is enough. Any endpoint that answers `GET` with your JSON and accepts `PUT` will work, so Supabase, a Gist proxy or your own box are all fine.

Two rules the sync obeys, both learned the hard way:

- An empty hub is never allowed to overwrite a populated endpoint.
- When both sides have data, it asks which one wins instead of merging silently.

**Attached documents are the exception.** File contents live in IndexedDB and are not included in the JSON backup or the sync payload, because a few PDFs would dwarf everything else. The document list travels; the files stay on the device where you added them. Treat the hub as an index and keep originals wherever you normally keep them.

## Making it yours

Everything a person would want to change is in the app, not the source: workspace name, password, goals, payment methods, card labels, sprint dates.

### Keeping hubs separate

Near the top of the script:

```js
const STORAGE_PREFIX = 'myhub';
```

Every key the app writes starts with this word. Change it and you get a completely separate hub in the same browser: its own tasks, its own settings, its own password. Two people sharing a machine, or one person keeping work and personal apart, each pick their own and never see the other's data.

Changing it deletes nothing. The old data stays under the old prefix, and the Backup page will spot it and offer to bring it across.

One deliberate exception: only the default `myhub` prefix inherits data from earlier versions of this file. If you have chosen your own prefix you have asked for a clean hub, and inheriting whatever the last person left in the browser would be the wrong answer to that.

Backups import across prefixes. A file exported from any hub restores into yours, because the importer matches on the part after the prefix rather than the whole key.

### Styling

The styling is driven by a handful of CSS custom properties at the top of the file. `--accent-primary`, `--accent-hover` and `--accent-active` control every button state. `--surface-tint` is the flat fill behind section headers. There are no gradients and no build tooling; change the values and the whole app follows.

`LOGO_URL` near the top of the script takes a public image URL if you would rather show a logo than the wordmark.

## Browser support

Chrome, Edge, Firefox and Safari, desktop and mobile. The linked-file feature is Chrome and Edge only because it uses the File System Access API; every other feature works everywhere, and sync covers the same ground in other browsers.

## Licence

MIT. Do what you like with it.
