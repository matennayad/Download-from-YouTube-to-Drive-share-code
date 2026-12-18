# Graph Report - download-from-youtube-to-drive-share-code  (2026-12-18)

## Corpus Check
- 16 files · ~70,794 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 8 file(s) not represented in the graph (top: (none) 5, .gs 2, .example 1)

## Summary
- 439 nodes · 756 edges · 31 communities (21 shown, 10 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 9 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `54570fe3`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- _spawn_telegram_bot
- _kan_get_working_proxy
- inputs
- ✉️ פקודות במייל: הורדה בלי טופס
- Download from YouTube to Drive.user.js
- הורדה מיוטיוב לדרייב — מדריך הקמה מלא
- app.py
- unified_search
- route
- channel_listing_candidates
- kan_page_fetch
- steps
- API_GUIDE.md
- _ddg_search_links
- mako_resolve_episode_via_wayback
- _extract_hidden_m3u8_once
- _ascii_header
- mako_fail_fast_hub
- הורדת ערוצים שלמים
- normalize_channel_url
- build_log_text
- _try_download_once
- steps
- drive_bridge.py
- downloads/appsscript.json
- upload_gemini_image
- start.sh
- PROMPT_FOR_AI.md
- CLAUDE.md

## God Nodes (most connected - your core abstractions)
1. `download()` - 19 edges
2. `kan_page_fetch()` - 16 edges
3. `startChannelFlow()` - 16 edges
4. `_extract_hidden_m3u8_once()` - 15 edges
5. `list_episodes()` - 13 edges
6. `direct_download()` - 13 edges
7. `createFloatingMenu()` - 13 edges
8. `הורדה מיוטיוב לדרייב — מדריך הקמה מלא` - 12 edges
9. `run_season_job()` - 11 edges
10. `checkAuthAndShowOptions()` - 11 edges

## Surprising Connections (you probably didn't know these)
- `מגבלות שחשוב להכיר` --references--> `cleanup_stale_jobs()`  [INFERRED]
  docs/CHANNELS.md → download-service/app.py
- `get_drive_service()` --calls--> `bridge_credentials()`  [EXTRACTED]
  download-service/app.py → download-service/drive_bridge.py
- `health()` --calls--> `bridge_credentials()`  [EXTRACTED]
  download-service/app.py → download-service/drive_bridge.py
- `drive_diag()` --calls--> `bridge_url()`  [EXTRACTED]
  download-service/app.py → download-service/drive_bridge.py

## Import Cycles
- None detected.

## Communities (31 total, 10 thin omitted)

### Community 0 - "_spawn_telegram_bot"
Cohesion: 0.22
Nodes (10): _bot_api_probe(), _bot_key_ok(), _bot_log(), bot_restart(), bot_status(), _bot_watchdog(), _spawn_telegram_bot(), _pump() (+2 more)

### Community 1 - "_kan_get_working_proxy"
Cohesion: 0.33
Nodes (3): _kan_fetch_proxy_candidates(), _kan_get_working_proxy(), _kan_proxy_works()

### Community 2 - "inputs"
Cohesion: 0.05
Nodes (38): default, description, options, required, type, API_KEY, IN_FMT, IN_URL (+30 more)

### Community 3 - "✉️ פקודות במייל: הורדה בלי טופס"
Cohesion: 0.40
Nodes (4): הפעלה (פעם אחת), הפקודות, כללים, ✉️ פקודות במייל: הורדה בלי טופס

### Community 4 - "Download from YouTube to Drive.user.js"
Cohesion: 0.14
Nodes (44): addHoverEffect(), addToChannelLog(), beginWorkingState(), channelLogKey(), checkAuthAndShowOptions(), clearChannelLog(), clearPendingVerification(), closeCurrentOverlay() (+36 more)

### Community 5 - "הורדה מיוטיוב לדרייב — מדריך הקמה מלא"
Cohesion: 0.11
Nodes (18): 3א. יצירת הטופס, 3ב. הכנת הגיליון, 3ג. מזהים שצריך לאסוף מהטופס, איך הכל מתחבר, בדיקה מקצה לקצה, 🎁 בונוס — שליחת בקשה ישירות מגיטהאב, הורדה מיוטיוב לדרייב — מדריך הקמה מלא, 📦 מה יש בחבילה (+10 more)

### Community 6 - "app.py"
Cohesion: 0.06
Nodes (3): _is_youtube_block_error(), record_list(), record_stop()

### Community 7 - "unified_search"
Cohesion: 0.50
Nodes (3): _search_cache_get(), _search_cache_put(), unified_search()

### Community 8 - "route"
Cohesion: 0.06
Nodes (43): build_channel_plan(), channel_download(), channel_preview(), detect_platform(), direct_download(), release_slot(), stream_and_cleanup(), _direct_rate_ok() (+35 more)

### Community 10 - "kan_page_fetch"
Cohesion: 0.09
Nodes (22): debug_kan(), kan_diag(), kan_episode_slug(), kan_extract_hub_season_nums(), kan_extract_kaltura_entry(), kan_extract_m3u8_urls(), kan_extract_series_page(), _kan_fetch_impersonated() (+14 more)

### Community 11 - "steps"
Cohesion: 0.08
Nodes (23): API_KEY, runs-on, steps, timeout-minutes, jobs, import-check, name, on (+15 more)

### Community 12 - "API_GUIDE.md"
Cohesion: 0.18
Nodes (10): 🔑 אימות, 📚 דוגמאות curl, 🚀 דרכים לשלוח בקשה, כפתור בגיטהאב, 🌐 כתובת השרת, 📖 מדריך API: שרת ההורדות, 📡 נקודות הקצה, סרטון בודד (+2 more)

### Community 13 - "_ddg_search_links"
Cohesion: 0.11
Nodes (10): _ddg_search_links(), _parse_bing(), _parse_series_query(), _search_kan_multi(), _search_kan_site(), _search_mako_multi(), _search_mako_site(), _search_youtube_via_ytdlp() (+2 more)

### Community 14 - "mako_resolve_episode_via_wayback"
Cohesion: 0.27
Nodes (6): mako_episode_map(), mako_fetch_hub_html_via_jina(), mako_parse_hub_episode_map(), mako_resolve_episode_via_wayback(), note(), resolve_from_jina()

### Community 15 - "_extract_hidden_m3u8_once"
Cohesion: 0.14
Nodes (12): _extract_hidden_m3u8_once(), add_candidate(), inspect_response(), mako_direct_playlist(), mako_scrape_diag(), mako_ticket_candidates(), try_validate_candidates(), validate_hls_in_context() (+4 more)

### Community 18 - "הורדת ערוצים שלמים"
Cohesion: 0.13
Nodes (13): `GET /job/<id>`, `POST /channel/download`, `POST /channel/preview`, `POST /job/<id>/cancel`, איפה הקבצים נשמרים, הורדת ערוצים שלמים, למה עבודה ברקע ולא בקשה רגילה, לפני העלייה לאוויר (+5 more)

### Community 24 - "_try_download_once"
Cohesion: 0.22
Nodes (8): build_ytdlp_options(), download_m3u8_with_ffmpeg(), find_downloaded_file(), il_site_profile(), kan_get_episode_page(), mako_title_from_media_url(), _try_download_once(), write_cookies_file()

### Community 25 - "steps"
Cohesion: 0.13
Nodes (14): runs-on, steps, timeout-minutes, jobs, check, name, on, pull_request (+6 more)

### Community 32 - "drive_bridge.py"
Cohesion: 0.11
Nodes (7): drive_diag(), _drive_error_hint(), health(), AppsScriptDriveCredentials, bridge_credentials(), bridge_url(), main()

### Community 36 - "downloads/appsscript.json"
Cohesion: 0.25
Nodes (7): dependencies, exceptionLogging, runtimeVersion, timeZone, webapp, access, executeAs

### Community 47 - "upload_gemini_image"
Cohesion: 0.40
Nodes (3): gemini_image_upload(), _get_or_create_gemini_folder(), upload_gemini_image()

## Knowledge Gaps
- **10 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `cleanup_stale_jobs()` connect `הורדת ערוצים שלמים` to `app.py`?**
  _High betweenness centrality (0.037) - this node is a cross-community bridge._
- **Should `inputs` be split into smaller, more focused modules?**
  _Cohesion score 0.05128205128205128 - nodes in this community are weakly interconnected._
- **Should `Download from YouTube to Drive.user.js` be split into smaller, more focused modules?**
  _Cohesion score 0.1393939393939394 - nodes in this community are weakly interconnected._
- **Should `הורדה מיוטיוב לדרייב — מדריך הקמה מלא` be split into smaller, more focused modules?**
  _Cohesion score 0.10526315789473684 - nodes in this community are weakly interconnected._
- **Should `app.py` be split into smaller, more focused modules?**
  _Cohesion score 0.05714285714285714 - nodes in this community are weakly interconnected._
- **Should `route` be split into smaller, more focused modules?**
  _Cohesion score 0.05711263881544157 - nodes in this community are weakly interconnected._
- **Should `kan_page_fetch` be split into smaller, more focused modules?**
  _Cohesion score 0.08522727272727272 - nodes in this community are weakly interconnected._