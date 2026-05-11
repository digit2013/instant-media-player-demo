# Instant Media Player Demo – One-Tap Streaming Interface

> A demonstration of a low-friction media player with direct ID access and hash-based search.

This repository documents a live streaming interface optimized for instant playback. Each media item has a dedicated play page at `/watch/{id}`, and search is implemented via URL hash (`/#search`) for client-side filtering.

## 🔗 Live Demo

**Access the player:** [https://javplaynow.com](https://javplaynow.com)

**Direct play page example:** `https://javplaynow.com/watch/1234567`

**Search interface:** `https://javplaynow.com/search/#search`

## 🚀 Interface Features

- **One‑tap playback** – minimal clicks from homepage to player
- **Direct ID routing** – append `/watch/{content_id}` to any base URL
- **Hash‑based search** – use `/search/#search` with query parameters (e.g., `/#search?q=keyword`)
- **Mobile‑optimized player** – large touch targets, fullscreen support
- **No account required** – anonymous access for all features

## 🛠️ Technical Notes

The live site demonstrates:
- Clean URL structure for direct play page access
- Client‑side search using URL hash (no page reload)
- Responsive player that adapts to screen size and connection speed

This repository contains **no video files** – only documentation for the live demonstration endpoint.

## 📁 URL Structure

| Endpoint | Description |
|----------|-------------|
| `/` | Homepage with curated content grid |
| `/watch/{id}` | Play page for specific content ID |
| `/search/` | Search landing page (hash‑driven) |
| `/search/#search` | Active search interface with hash routing |

## 🧪 Example Usage

Open the following URLs in your browser:

Browse homepage
https://javplaynow.com/

Play content with ID 1234567
https://javplaynow.com/watch/1234567

Search for keyword "example"
https://javplaynow.com/search/#search?q=example


## 🤝 Related Demonstrations

- [Content ID Lookup Index](https://github.com/YOUR_USERNAME/content-id-lookup-index) – metadata browsing ([live](https://fc2hd.com))
- [Broad Catalog Browser](https://github.com/YOUR_USERNAME/broad-catalog-browser) – paginated grid view ([live](https://megapornvids.com))

## ⚠️ Disclaimer

This is a **technical demonstration** of a low‑latency streaming interface. All media referenced on the live site is served from third‑party endpoints. This repository contains no explicit or copyrighted material — only technical documentation.

---

## 📄 License

MIT – free for educational and testing purposes.
