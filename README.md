# wsida-media

Public media host for What Should I Dream About? social posts (TikTok, Instagram Reels, Pinterest). Buffer fetches these files by direct URL.

This repo is **not** the live site. Do not add site code, secrets, API tokens, or anyone's real name (use Dreamer names only).

## URLs

- Release assets: `https://github.com/gaszakkevin/wsida-media/releases/download/media-YYYY-MM-DD/FILE`
- Git files: `https://raw.githubusercontent.com/gaszakkevin/wsida-media/main/YYYY-MM-DD/FILE`

Files stay under 100MB. The box script `wsida-tiktok/tools/host_media.sh` uploads here first, then falls back to litterbox / uguu.se if GitHub is unavailable.

The repo can be deleted at any time.
