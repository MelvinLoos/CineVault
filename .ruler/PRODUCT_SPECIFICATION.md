# THE PRODUCT SPECIFICATION (DOMAIN-DRIVEN DESIGN)

## 1. The Ubiquitous Language (Glossary)
* **The Host:** The physical Intel N100 Mini-PC running Debian 13.
* **The Edge:** The Nvidia Jetson Orin Nano running the AI inference API.
* **The Ingress:** The secure Cloudflare Tunnel connecting the outside world.
* **The Library:** The structured physical directory where completed, renamed media files (movies, tv, books and audiobooks) reside permanently.
* **The Indexer:** A search engine for Usenet/Torrents (managed by Prowlarr).
* **The Download Client:** The software (SABnzbd) responsible for pulling the raw data from Usenet to a temporary directory.
* **The Bookshelf:** The Audiobookshelf libraries (Books and Audiobooks) that serve The Library's ebooks and audiobooks to readers and listeners.
* **The Solver:** FlareSolverr, the isolated headless-browser service Shelfarr uses to pass anti-bot protection on optional direct sources.
* **The Stage:** The Android TV receiver (SingPulse `/tv`) that plays karaoke tracks for a party.
* **The Party Token:** The short secret guests must present when reaching SingPulse through The Ingress.

## 2. Bounded Contexts
1. **Identity & Access:** Cloudflare Access + Seerr Auth. Verifies *who* is asking for access.
2. **Media Request:** Seerr (movies, tv) and Shelfarr (books, audiobooks). Provide the UI and API for discovering and requesting media.
3. **Acquisition:** Sonarr, Radarr, Prowlarr, Shelfarr. Receives requests, queries indexers, enforces quality profiles. Shelfarr queries The Indexer and hands grabs to The Download Client itself, using The Solver for optional direct sources.
4. **Processing:** SABnzbd. Connects to Usenet, downloads, repairs, and unpacks files.
5. **Delivery:** Jellyfin and Audiobookshelf. Jellyfin scans finished files, fetches metadata, manages watch states, and transcodes video via Intel QuickSync. Audiobookshelf serves The Bookshelf (ebooks and audiobooks).
6. **Entertainment:** SingPulse. House-party karaoke: guests queue songs from their phones, The Stage plays cached karaoke tracks fetched via yt-dlp.