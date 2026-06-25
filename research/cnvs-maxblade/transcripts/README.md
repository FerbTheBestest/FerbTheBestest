# transcripts/ — EMPTY (by infrastructure block, not by choice)

No YouTube transcripts could be downloaded. `www.youtube.com` is blocked by this
environment's egress policy: the gateway returns **403 to CONNECT www.youtube.com:443**.

- `yt-dlp` installed successfully (v2026.06.09) but every channel/caption request failed
  at the proxy (see `../raw/ytdlp_*.log`).
- A third-party transcript service also returned 403.
- Per the proxy README ("do not route around a policy-blocked host"), no bypass was attempted.

To populate this folder, run the original yt-dlp caption commands from the research brief on a
network where YouTube egress is permitted. Video IDs are listed in `../maxblade_videos.txt`.
