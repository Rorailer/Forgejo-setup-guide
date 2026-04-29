# Self-Hosted Forgejo Setup Guide — Docker, Ubuntu/Debian, SQLite

A practical, no-fluff guide by [rorailer](https://github.com/rorailer) for self-hosting Forgejo (a lightweight, Gitea-fork alternative to GitHub) using Docker on Ubuntu, Debian, or any Linux server. By the end you'll have your own GitHub-like git server running on your own hardware, with admin-controlled signups so no one can create an account and see everything.

## Who this is for

- Homelabbers who want to keep their code on their own hardware.
- Small teams tired of managing private repos and collaborator lists on GitHub.
- Anyone who wants to self-host more of their tooling.

## Why I did this

I set this up for the company I work at, after recommending we move off GitHub for our internal projects. Simple reasoning: on GitHub, every internal project repo had to be made private, and every time a new person joins or needs access we have to add them as collaborator for them to even see the repo. If someone forgets to give them access, they don't even know the repo exists — and that sucks.

With Forgejo, we just make the repos public on our own self-hosted instance. Everyone on the team can see all our projects by default, `.env` files and all. No more "Did I make the repo private? Did I add that person?". Everything stays inside our network, and no more worrying about who can see what on a third-party platform.

## Why Forgejo (vs. Gitea, GitLab, cgit)

I'll be completely honest: I picked Forgejo mostly because it was light on resources and looked feature-complete. It's a fork of Gitea, runs in a single Docker container, and gives 90% of what GitHub does for managing repos — without something as heavyweight as GitLab. The resource drain of GitLab matters when running on a homelab or a small VPS.

Other options exist, look for what suits your needs best: Gitea, GitLab, cgit, etc. Forgejo gives me what I need.

## What you need

- A server to run this on. (I did this on a VPS running Ubuntu 24.04, but any Linux box works.)
- Docker installed. On Ubuntu/Debian run this one liner:

  ```bash
  curl -fsSL https://get.docker.com | sudo sh
  ```

- A domain to point it to (subdomains work too — I used a subdomain).
- About 25 minutes of time (time may vary).

No prior Docker or Forgejo experience needed. If you can copy a file and edit a few lines, you're good.

---

## Architecture

The setup is intentionally minimal. One container, one folder, SQLite for the database. That's it.

### How it's exposed

| Service | Internal Port | External Port | Function |
|---|---|---|---|
| Forgejo HTTP | 3000 | 3000 | Web Interface |

Just the web port. We will run git commands over HTTPS, which means no SSH keys, extra ports, etc. Simply put, you will use your account's login password to run git commands.

I'm using SQLite inside the Forgejo container, which keeps the whole stack to a single container. No separate container for the DB, no DB credentials to worry about. For a small team or a homelabber this is more than enough.

### Folder layout

```
/Forgejo/
├── docker-compose.yaml
└── data/        # repos, db, config, etc.
```

One folder. If I ever need to move it, I just pick this up and take it. Easy backups too.

The reverse proxy + HTTPS setup is its own thing — covered in a separate guide linked at the end. For now, Forgejo just runs on `http://your-ip:3123`.

---

## Setup

On your server, create a folder named `Forgejo` (or whatever you prefer). In this folder create a file named `docker-compose.yaml` and paste the following in it:

```yaml
networks:
  forgejo:
    external: false

services:
  server:
    image: codeberg.org/forgejo/forgejo:14
    container_name: forgejo
    environment:
      - USER_UID=1000
      - USER_GID=1000
    restart: always
    networks:
      - forgejo
    volumes:
      - ./data:/data
      - /etc/localtime:/etc/localtime:ro
    ports:
      - 3123:3000
```

That's it. One service, one volume, one port mapping.

### Notes

- `./data:/data`: all of Forgejo's state (repos, database, config, etc.) lives in the `data/` folder next to your compose file. Backing up Forgejo is as simple as copying this folder.
- `3123:3000`: Forgejo's external port is `3123`, change it if you want. `3000` is the internal port — don't change that.
- No DB service: Forgejo will use SQLite by default and store the DB file inside the data volume.

### Starting Forgejo

From inside the `Forgejo` folder, run:

```bash
docker compose up -d
```

> **Note:** If this fails and says something about not getting access to the socket, run with `sudo`.

To verify the service is running, run:

```bash
docker ps
```

You should see the Forgejo container listed as `Up`.

---

## First boot / initial setup

Open `http://your-server-ip:3123` in a browser. You'll see the initial Forgejo configuration screen. It has a lot on it, but don't worry — you won't be changing much, if anything.

### What you need to do

Scroll to the very bottom, you'll see an **Administrator Account Settings** dropdown — expand it and create your admin account.

You can also change the **Instance Title** and **Slogan** if you want; these settings are towards the top. This is what will be displayed on the site instead of "Forgejo".

After this just hit **Install Forgejo** at the very bottom. Now you're in.

### Creating a user

Currently you are in the admin account; you need to create user accounts for everyone else.

To create a user account:

1. Click the profile icon on the top right → **Site Administration**
2. In the left sidebar, expand **Identity & Access** → **User Accounts**
3. Top right of the page, click **Create User Account**
4. Fill the fields and click create.

Done.

---

## Locking down visibility

By default anyone can see your public repos without logging in. We don't want that. It's an easy step to fix.

On your server go into the `Forgejo` folder and run:

```bash
nano data/gitea/conf/app.ini
```

In here find the `[service]` section using your arrow keys. Find this line under `[service]`:

```ini
REQUIRE_SIGNIN_VIEW = false
```

Change it to:

```ini
REQUIRE_SIGNIN_VIEW = true
```

Save with `Ctrl+O`, press `Enter` to confirm, then exit with `Ctrl+X`.

Now restart Forgejo by going to the `Forgejo` folder and running:

```bash
docker compose restart
```

Anyone who visits your Forgejo will now need to log in to see any repos. No more public browsing.

---

## Using with Git

You probably know how to set the remote origin for your repo.

By default, every `git push` or `git pull` will ask you for your Forgejo username and password. Typing it every time gets old fast. The fix is git's built-in credential helper, which stores your credentials so git uses them automatically.

There are two parts to this:

1. Set your global git identity (so every commit is tagged with your name and email).
2. Tell git to remember your Forgejo login.

### Set your global git identity

This isn't authentication — it's just the name and email that shows up on your commits. Run these once on your machine:

```bash
git config --global user.name "Your username"
git config --global user.email "your@mail.com"
```

The setup is slightly different per OS. Pick yours.

### Linux

```bash
git config --global credential.helper store
```

The first time you push or pull, git will ask for your Forgejo username and password once. After that, it saves them in `~/.git-credentials` (plain text, file permissions only) and never asks again.

If you want something more secure that doesn't write credentials to disk:

```bash
git config --global credential.helper "cache --timeout=86400"
```

This caches credentials in memory for 24 hours instead of storing them on disk. You'll re-enter them once a day.

### macOS

macOS has a built-in keychain that git can plug into:

```bash
git config --global credential.helper osxkeychain
```

The first push/pull will prompt you; after that your credentials are stored encrypted in the macOS Keychain.

### Windows

If you installed Git for Windows (the standard installer from git-scm.com), it ships with Git Credential Manager out of the box. Verify it's set:

```bash
git config --global credential.helper manager
```

The first push/pull will pop up a small window asking for your Forgejo credentials, and Windows Credential Manager handles them from there. No more prompts.

### A note on personal access tokens (optional but recommended)

If you'd rather not store your actual password anywhere, generate a personal access token in Forgejo and use it like a password instead.

In Forgejo: profile icon → **Settings** → **Applications** → **Generate New Token**. Give it a name (e.g. "my-laptop"), pick the scopes you need (for normal git push/pull, `repo` is enough), and copy the token. You won't see it again.

When git prompts for a password, paste the token instead. The credential helper stores it the same way, but if your machine is ever compromised you can revoke just that token from Forgejo without changing your actual password.

---

## Done

Now you have your own GitHub, self-hosted, on your own hardware. No worry.

A few things worth doing once you're comfortable:

- Generate a personal access token instead of using your password (Settings → Applications). Same workflow, safer if your machine ever gets compromised.
- Back up the `data/` folder. That's the entire Forgejo state. Copy it somewhere safe and you're protected.
- Keep Forgejo updated. Pull the latest image periodically and restart:

  ```bash
  docker compose pull
  docker compose up -d
  ```

### What this guide left out

1. **HTTPS / Reverse Proxy:** If you want `https://git.yourdomain.com` instead of `http://your-ip:3123`, you need to set up a reverse proxy. I'll do a guide soon.
2. **Forgejo's own docs.** When you outgrow this guide, read the official docs to understand Forgejo more in depth: <https://forgejo.org/docs/>

---

## Related projects

If you're going further down the self-hosting path, you might find these useful:

- [Forgejo-setup-script](https://github.com/rorailer/Forgejo-setup-script) — Bash script that sets up Forgejo with Docker on Ubuntu/Debian. Lazy-mode companion to this guide.
- [Server-Setup-Script](https://github.com/rorailer/Server-Setup-Script) — One-script self-hosting setup. Fresh VPS to Docker + Portainer + NPM + Cloudflared + firewall rules in minutes.

## About

Maintained by **rorailer** — Fullstack & DevOps engineer.

- 🌐 Portfolio: [rorailer.site](https://rorailer.site)
- 🐙 GitHub: [github.com/rorailer](https://github.com/rorailer)
- 💼 LinkedIn: [linkedin.com/in/rorailer](https://linkedin.com/in/rorailer)