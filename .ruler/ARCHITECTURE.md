# THE ARCHITECTURE PLAN (SYSTEM DESIGN)

## 1. File System Architecture (State Isolation)
The system mandates a single root directory for all media data to enable **Atomic Hardlinks** (instantaneous, zero-space copies between download and library folders).

```text
/opt/mediastack/                 
├── docker-compose.yml           
├── .env                         
├── appdata/                     <-- Config state (Must reside on fast SSD)
│   ├── jellyfin/
│   ├── radarr/
│   ├── sonarr/
│   ├── prowlarr/
│   ├── sabnzbd/
│   ├── seerr/
│   ├── shelfarr/                <-- Shelfarr database + generated secret key
│   ├── audiobookshelf/          <-- config/ + metadata/ (regenerable cache excluded from backup)
│   └── singpulse/               <-- Karaoke MP4 cache + polaroids
└── data/                        <-- The Media Payload (Resides on High-Capacity Drive)
    ├── usenet/                  <-- SABnzbd active downloads
    └── media/
        ├── movies/              <-- Final destination for Radarr
        ├── tv/                  <-- Final destination for Sonarr
        ├── books/               <-- Final destination for Shelfarr (ebooks)
        └── audiobooks/          <-- Final destination for Shelfarr (audiobooks)
```

## 2. Network Topography (Zero-Trust Micro-segmentation)
* `ingress_net`: `cloudflared`, `seerr`, `jellyfin`, `singpulse`, `shelfarr`, `audiobookshelf`
* `internal_api`: `seerr`, `radarr`, `sonarr`
* `acquisition_net`: `radarr`, `sonarr`, `prowlarr`, `sabnzbd`, `shelfarr`
* `solver_net`: `shelfarr`, `flaresolverr` (no published ports; `flaresolverr` has no other network)

## 3. Hardware Acceleration & Resource Constraints
* Jellyfin must have the `/dev/dri/renderD128` device explicitly mapped.
* SABnzbd must be strictly constrained via Docker resource limits (e.g., max 2 CPUs, 2GB RAM) to prevent host starvation during unpacking operations.
* SingPulse must be constrained via Docker resource limits (max 2 CPUs, 1GB RAM) so yt-dlp/ffmpeg merges cannot starve Jellyfin QuickSync transcoding.
* Shelfarr must be constrained via Docker resource limits (max 1 CPU, 1GB RAM).
* Audiobookshelf must be constrained via Docker resource limits (max 2 CPUs, 1GB RAM) so ffmpeg audiobook transcodes cannot starve Jellyfin QuickSync transcoding.
* FlareSolverr must be constrained via Docker resource limits (max 1 CPU, 1GB RAM) because it runs headless Chromium.
* All containers must execute under a non-root `PUID` and `PGID` corresponding to a dedicated `mediasvc` system user.