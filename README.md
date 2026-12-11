# Pterodactyl Web Eggs

A collection of Pterodactyl eggs for running web applications. Each egg has its own repository with the full documentation; this repository holds the current egg files in one place.

## Available Eggs

| Egg | Use case | Stack | Egg file |
|-----|----------|-------|----------|
| [pterodactyl-nginx-egg](https://github.com/Ym0T/pterodactyl-nginx-egg) | PHP websites, WordPress, static sites | Nginx + PHP 8.2 – 8.6 | [egg-nginx-v3.json](egg-nginx-v3.json) |
| [pterodactyl-nginx-nodejs-egg](https://github.com/Ym0T/pterodactyl-nginx-nodejs-egg) (Beta) | Node.js apps and static builds | Nginx + Node.js 22, 24, 26 | [egg-nginx-nodejs.json](egg-nginx-nodejs.json) |
| [pterodactyl-rust-web-egg](https://github.com/Ym0T/pterodactyl-rust-web-egg) | Rust web applications | Rust stable / nightly | [egg-rust-web.json](egg-rust-web.json) |

### Installation

1. Download the egg file from the table above
2. In your Pterodactyl panel, go to **Nests** and import it with **Import Egg**
3. Create a new server with the egg

---

## Pterodactyl Nginx Egg

A versatile egg featuring Nginx, PHP 8.x, WordPress, Git, Composer, Cronjob, ionCube Loader, Auto-Update, and Cloudflare Tunnel support.

### Features

- **PHP Versions**: 8.6, 8.5, 8.4, 8.3 (security-only), 8.2 (security-only)
- **WordPress**: Optional WordPress installation
- **Composer**: Installs packages from `composer.json` or a fallback variable
- **ionCube Loader**: Auto-detected for encrypted PHP
- **Static / SPA mode**: Nginx without PHP-FPM for Angular, React, Vue & co.
- **PHP and Nginx settings in the panel**: Memory limit, upload size, OPcache, PHP-FPM workers and more
- **Real visitor IP**: Cloudflare IP ranges updated automatically, your own proxies through `NGINX_TRUSTED_IPS`
- **Multi-arch**: AMD64 & ARM64

### Docker Images

| Image | PHP |
|-------|-----|
| `ghcr.io/ym0t/pterodactyl-nginx-egg:8.6-latest` | 8.6 |
| `ghcr.io/ym0t/pterodactyl-nginx-egg:8.5-latest` | 8.5 |
| `ghcr.io/ym0t/pterodactyl-nginx-egg:8.4-latest` | 8.4 |
| `ghcr.io/ym0t/pterodactyl-nginx-egg:8.3-latest` | 8.3 (security-only) |
| `ghcr.io/ym0t/pterodactyl-nginx-egg:8.2-latest` | 8.2 (security-only) |

### What Gets Updated

| Updated | Not Updated |
|---------|-------------|
| modules/ | www/ (your website) |
| nginx/ | nginx/conf.d/default.conf |
| php/ | |
| start-modules.sh | |

---

## Pterodactyl Nginx Node.js Egg (Beta)

Nginx in front of your Node.js app, or Nginx serving the build of your static site.

### Features

- **Node.js**: 22, 24 and 26 with npm, pnpm, Yarn (Corepack) and Bun
- **Server mode**: Nginx forwards to your app (Next.js, Nuxt, NestJS, Express, ...) with WebSockets, streaming and real visitor IPs
- **Static mode**: Nginx serves your build output (Vite, React, Vue, Angular, Astro, ...) with SPA fallback
- **Install and build on startup**: Package manager detected from your project, install skipped when nothing changed
- **Without Nginx**: Optional, your app then listens on the server port itself
- **Real visitor IP**: Cloudflare IP ranges updated automatically, your own proxies through `NGINX_TRUSTED_IPS`
- **Multi-arch**: AMD64 & ARM64

### Docker Images

| Image | Node.js |
|-------|---------|
| `ghcr.io/ym0t/pterodactyl-nginx-nodejs-egg:26-latest` | 26 (Active LTS) |
| `ghcr.io/ym0t/pterodactyl-nginx-nodejs-egg:24-latest` | 24 (Maintenance LTS, default) |
| `ghcr.io/ym0t/pterodactyl-nginx-nodejs-egg:22-latest` | 22 (Maintenance LTS until April 2027) |

### What Gets Updated

| Updated | Not Updated |
|---------|-------------|
| modules/ | app/ (your app) |
| nginx/ | nginx/conf.d/default.conf |
| start-modules.sh | |

---

## Pterodactyl Rust Web Egg

An egg for running Rust web applications with a pre-installed Rust toolchain.

### Features

- **Rust Toolchain**: cargo, clippy and rustfmt pre-installed
- **Stable & Nightly**: Choose the toolchain with the Docker image

### Docker Images

| Image | Use Case |
|-------|----------|
| `ghcr.io/ym0t/pterodactyl-rust-web-egg:stable` | Production (recommended) |
| `ghcr.io/ym0t/pterodactyl-rust-web-egg:nightly` | Experimental features |

### What Gets Updated

| Updated | Not Updated |
|---------|-------------|
| modules/ | app/ (your app) |
| start-modules.sh | |

---

## Common Features

All eggs share these capabilities:

- **Auto-Update**: Signed differential updates via the open-source [GitHub Version API](https://github.com/Ym0T/github-version-api), only changed files are downloaded
- **Git Module**: Deploy from a Git repository and `git pull` on every start
- **Cronjob**: Container-native cron engine
- **Certbot**: SSL certificates via DNS-01 challenge
- **Cloudflare Tunnel**: Expose your server without port forwarding
- **LogCleaner**: Automatic cleanup of old logs and temp files
- **User Data Protection**: Updates never touch your website, your app or your Nginx server block

### Auto-Update Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `AUTOUPDATE_STATUS` | `1` | Enable update checking |
| `AUTOUPDATE_FORCE` | `1` | Apply updates automatically |

---

## License

All eggs are released under the [MIT License](https://choosealicense.com/licenses/mit/).

<br>

<div align="center">

Eggs by [Ym0T](https://github.com/Ym0T)

</div>
