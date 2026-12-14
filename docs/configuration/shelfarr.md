# Shelfarr + Audiobookshelf — Books and Audiobooks
[Shelfarr](https://github.com/Pedro-Revez-Silva/shelfarr) is the request and
acquisition engine for **ebooks and audiobooks** (Media Request + Acquisition
bounded contexts). It searches The Indexer (Prowlarr), hands grabs to The
Download Client (SABnzbd) and imports finished files into The Library under
`data/media/books/` and `data/media/audiobooks/`. **Audiobookshelf** (ABS) is
**The Bookshelf**: it serves those folders to readers and listeners.
**FlareSolverr** (**The Solver**) lets Shelfarr pass anti-bot protection on
its optional direct sources.

Ansible provisions the containers, appdata, library directories, firewall
rules, backup excludes and Homepage tiles. Shelfarr keeps its settings in its
own database, so everything below is a one-time WebUI step.

| Service | Port | Networks | Notes |
| :--- | :--- | :--- | :--- |
| Shelfarr | 5056 | `ingress_net`, `acquisition_net`, `solver_net` | 1 CPU / 1GB RAM |
| Audiobookshelf | 13378 | `ingress_net` | 2 CPUs / 1GB RAM (ffmpeg must not starve Jellyfin QuickSync) |
| FlareSolverr | none | `solver_net` | No published ports; reachable by Shelfarr only |

!!! note "FlareSolverr runs as its own user"
    The image already runs as a non-root `flaresolverr` user and keeps its
    Chromium profile in `/app`, so it is the one documented exception to the
    `PUID`/`PGID` rule (like `cloudflared`). It is stateless: no volumes.

---

## 1. First Run
1. Open `http://mediacenter.local:5056` and register. **The first account is the admin.**
2. Open `http://mediacenter.local:13378`, create the ABS root user, then add two libraries:
    - **Books** (media type: Book) on `/data/media/books`
    - **Audiobooks** (media type: Book) on `/data/media/audiobooks`

---

## 2. Connect Shelfarr (Admin → Settings)
| Setting | Value |
| :--- | :--- |
| `indexer_provider` | `prowlarr` |
| `prowlarr_url` / `prowlarr_api_key` | `http://prowlarr:9696` / Prowlarr → Settings → General |
| `prowlarr_tags` | `books` (tag your book-capable indexers in Prowlarr first) |
| `ebook_output_path` | `/data/media/books` |
| `audiobook_output_path` | `/data/media/audiobooks` |
| `download_local_path` | `/data/usenet` (SABnzbd's completed folder; no remote path mapping needed) |
| `completed_download_import_mode` | `hardlink` |
| `audiobookshelf_url` | `http://audiobookshelf:80` |
| `audiobookshelf_api_key` | ABS → Settings → Users → your user → API token |
| `audiobookshelf_ebook_library_id` / `..._audiobook_library_id` | The IDs in the URL of each ABS library |

**Download client** (Admin → Download Clients): type `sabnzbd`, URL
`http://sabnzbd:8080`, the SABnzbd API key, category `books`. Create the
`books` category in SABnzbd first (Config → Categories).

!!! info "Why hardlinks work"
    Shelfarr mounts the same `./data` tree as SABnzbd, Radarr and Sonarr, so
    `data/usenet` and `data/media/books` share one filesystem. Hardlinks fall
    back to copies if that ever stops being true.

---

## 3. Direct Sources (optional, off by default)
Set `flaresolverr_url` to `http://flaresolverr:8191`. Anna's Archive
(`anna_archive_enabled`) and Z-Library (`zlibrary_enabled`) stay **disabled
until you enable them yourself**. Check the legal status of any direct source
where you live before turning it on.

---

## 4. Homepage Widget
Put the ABS API token in `/opt/mediastack/.env` as `AUDIOBOOKSHELF_API_KEY=`
and re-run the playbook. Until then the Audiobookshelf tile renders without
its widget. See [Homepage](homepage.md).

---

## 5. Cloudflare Public Hostname (The Ingress)
In the Cloudflare Zero Trust dashboard (**Networks > Tunnels > your tunnel >
Public Hostname**):

| Field | Value |
| :--- | :--- |
| Subdomain / Domain | `books` / `example.com` |
| Service | `http://shelfarr:80` |

Place the rule above any catch-all `*` rule and attach a **Cloudflare Access
policy** (Shelfarr is a request UI that can start downloads; never expose it
without one). Shelfarr's own login stays on as a second layer; optional SSO is
available through the `SHELFARR_SETTING_OIDC_*` environment overrides.

### Audiobookshelf (`read.example.com`)
Published the same way as `dashboard.example.com`:

| Field | Value |
| :--- | :--- |
| Subdomain / Domain | `read` / `example.com` |
| Service | `http://audiobookshelf:80` |

Place it above the catch-all and attach a **Cloudflare Access policy**.

!!! warning "Mobile apps and Access"
    The ABS web UI works behind Access. The ABS mobile apps cannot complete
    Access's browser login, so for the apps either add an Access policy that
    bypasses the API paths, or use a service token. ABS's own login stays on
    as a second layer.

---

## 6. Verification Checklist
- [ ] `docker ps` shows `shelfarr`, `audiobookshelf` and `flaresolverr` as `(healthy)`.
- [ ] `docker exec shelfarr curl -s http://flaresolverr:8191/health` answers.
- [ ] `docker exec prowlarr curl -m 5 http://flaresolverr:8191` fails (isolation).
- [ ] A requested public-domain ebook downloads under SABnzbd category `books`.
- [ ] `stat` shows the same inode for the file in `data/usenet/` and `data/media/books/`.
- [ ] The book appears in the ABS Books library.
- [ ] `https://books.example.com` and `https://read.example.com` show the Cloudflare Access login first.
