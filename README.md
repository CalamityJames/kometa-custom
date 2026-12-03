# 🎬 LEGACY Kometa Config & Images

<p align="center">
  <img src="screenshots/nichtlegacy_banner.png" alt="kometa-config-images Banner" />
</p>

Custom images and YAML configurations for Plex collections, overlays, and metadata in Kometa. This configuration is adapted from [nichtlegacy/kometa-config-images](https://github.com/nichtlegacy/kometa-config-images).

nichtlegacy designed the original universe and movie-list artwork in Photoshop. The upstream project also uses artwork from Posterizarr, ThePosterDB, MediUX, TMDb, and IMDb. Artwork bundled with this repository is in `posters/` and the overlay image directories.

## Kometa 2.5.5 and Quickstart 0.10.18

### Migration audit

The supplied 32-minute execution log contained 121 missing-builder errors and 32 duplicate collection warnings. Kometa 2.5.5 strips retired Trakt builders before loading collection definitions. The migration retains all 156 existing static definitions and 53 existing universe keys, excluding the inert Quickstart compatibility entries. Provider searches and franchise groups can yield different membership and ordering from the old curated lists. [Kometa 2.5.5 source](https://github.com/Kometa-Team/Kometa/tree/v2.5.5)

| Area | Change |
| --- | --- |
| Decades and themed films | Decades use IMDb feature films ranked by rating with a 5,000-vote floor. Themes retain verified IMDb and MDBList sources where available, or use TMDb genres and keywords. Nostalgia uses IMDb popularity by vote count over the 1980s and 1990s. |
| List failures | Removed the IMDb lists that failed for Animated, Coming-of-Age and Fight Movies, and the two inaccessible Anime Movies lists found during verification. Working IMDb lists remain. Anime uses TMDb’s anime keyword and animation genre. DC Animated and DC Extended use public MDBList replacements. Fast & Furious and X-Men use TMDb franchises and relevant spin-offs. |
| Studios and originals | Studios use TMDb production companies or existing IMDb lists. Disney live-action remakes use a curated set of TMDb movie IDs. The four streaming originals use their public MDBList originals lists. |
| Universes | Movie franchises use TMDb IDs, a TMDb list or public MDBList lists. Relevant TV universes use curated IMDb series IDs. This pack also covers Arrowverse, Mummy Universe and DC Universe from the overlapping built-in pack. Universes use release order and keep the original minimum of two matching items. |
| TV lists | Adaptations use TMDb keywords. Sitcoms use the TMDb sitcom keyword with a vote floor, and Nickelodeon uses its TMDb network. Halloween and Christmas match those words in Plex episode titles. The Clone Wars collection contains all 133 episodes from the Lucasfilm order and matches them by TVDb series, season and episode. The theatrical film is outside this episode collection. [Lucasfilm’s episode order](https://www.starwars.com/news/star-wars-the-clone-wars-chronological-episodeorder) |
| Posters and overlays | Corrected the IMDb and TMDb chart paths to `chart/color/`, repaired the Action & Adventure mapping, and wired custom universe and studio artwork. Repo image entries omit `.png` because Kometa appends it. The four missing HLG graphics come from the tagged Kometa overlay defaults. [Chart artwork](https://github.com/Kometa-Team/Default-Images/tree/master/chart/color) · [Kometa resolution artwork](https://github.com/Kometa-Team/Kometa/tree/v2.5.5/defaults/overlays/images/resolution) |
| YAML and compatibility | Removed the Radarr directives from the chart definitions. Kometa requires a Radarr connection even for explicit `false` directives. Numeric-looking resolution and section codes are quoted where they are used as text. The resolution and universe files expose non-empty `collections` mappings for Quickstart, with permanent run guards on the compatibility entries. [Quickstart 0.10.18 validator](https://github.com/Kometa-Team/Quickstart/blob/v0.10.18/modules/validations_yaml_files.py) |
| Legacy example | Corrected the local example’s library nesting and retired settings, removed its reference to an absent playlist file, and kept its optional language overlay compatible with the queue schema. Use the deployment fragment below for the UK setup. |

### One deployment from Quickstart

1. After reviewing and publishing the migration to the intended Git ref, set and save **Custom Repo** on Quickstart’s **Settings** page. Use the raw repository root for that ref. Quickstart’s **Repo** file entries use paths such as `config/universe.yml` with the YAML extension. Both Quickstart and Kometa must be able to fetch the published YAML and PNG files.
2. Use [custom/libraries.yml](custom/libraries.yml) as the reference for **Libraries**. Match the two sections to the existing Plex libraries and replace their collection and overlay file selections with the fragment’s selections. Preserve the existing connection, operations, schedules and other unrelated settings. The fragment is a partial config and needs the existing Plex and TMDb settings.
3. Keep each collection pack once per library. For Films, retain **Genre** and **Decade** only with the supplied exclusions. The custom packs own the overlapping themes and the 1960s–2020s. Select one custom resolution collection file, `config/resolution.yml`. The older `config/resolution-custom.yml` remains usable by earlier configs. For TV, use the custom universe and show lists in place of **Universe** and **Based**. Keep the two UK rating defaults and the seasonal pack from the fragment. The seasonal settings preserve the March Mother’s Day window and disable the specified US observances. British streaming settings use `GB`.
4. Keep the existing MDBList connection enabled for Disaster Movies, the streaming originals and the relevant DC universes. Leave collection-level Radarr and Sonarr overrides absent when the services are unconfigured. Remove the missing asset-directory entry reported in the log or point it to an existing path visible to Kometa. If needed, use the current plural setting `playlist_sync_to_users`.
5. Review the generated YAML against the fragment before deploying. Check the genre and decade exclusions, Films’ library-level `template_variables.region`, the season toggles and the quoted resolution keys if you also edit external YAML. If Quickstart’s editor logs a 404 while refreshing `builders/trakt.yml`, that is a stale schema download entry in 0.10.18. The collection and overlay schemas are still available. [Quickstart schema downloader](https://github.com/Kometa-Team/Quickstart/blob/v0.10.18/modules/helpers/_schema.py)

### Validation and remaining runtime checks

- The tagged Kometa schema validator checked all 21 configuration-directory YAML files, plus the deployment fragment merged with placeholder Plex and TMDb settings. Both Quickstart validation paths accepted the 20 external files. Template expansion and builder parsing were exercised locally with representative Plex metadata, including both library types, the resolution assets and the ordered Clone Wars IDs.
- IMDb returned items for all 78 retained lists and all 10 replacement IMDb searches. TMDb IDs were checked against the provider’s public exports. MDBList pages were checked for public list contents. Authenticated provider calls and the final intersections with the Plex libraries remain deployment checks.
- GitHub artwork was checked as image content. ThePosterDB returned HTTP 403 to the audit client. The existing URLs were preserved because the supplied run recorded successful uploads for 39 of the 40, with the Shinkai poster previously skipped by the missing Plex director tag.
- The chart and Action & Adventure URLs reported as Plex 502s now resolve to valid images. If a valid URL still fails on the server, use the same image as a local collection asset and enable asset priority. Kometa sends local artwork to Plex as file bytes. TVDb intermittent responses and unmatched or missing Plex metadata are also runtime checks. [Kometa image upload implementation](https://github.com/Kometa-Team/Kometa/blob/v2.5.5/modules/plex.py)

The bundled HLG PNGs retain the [Kometa project’s MIT attribution](https://github.com/Kometa-Team/Kometa/blob/v2.5.5/LICENSE).

---

## 📂 Contents

This repo includes support for:

- [🎭 **Actors**](#actors) – Smart collections for top actors with matching posters  
- [🎬 **Directors**](#directors) – Curated filmographies from famous directors and writers  
- [🕰️ **Decades**](#decades) – Best movies grouped by decade  
- [🎞️ **Resolution**](#resolution) – Collections based on video quality (4K, 1080p, DV, Remux, etc.)  
- [🏷️ **Editions & Formats**](#editions--formats) – IMAX, Extended, Remux, CAM, TS, and more  
- [🧠 **IMDb Charts**](#imdb-charts) – Popular and Top 250 lists with custom filters  
- [🎯 **TMDb Charts**](#tmdb-charts) – Popular and Top Rated collections  
- [🏆 **Oscars**](#oscars) – Winners by year and category (e.g., Best Picture, Director)  
- [📋 **Movie Lists**](#movie-lists) – Handpicked themes (Apocalyptic, Heist, Stoner, etc.)  
- [🏢 **Studios & Originals**](#studios--originals) – Group movies by studio or streaming platform  
- [🌌 **Universes**](#universes) – Movie and series universes like MCU, Star Wars, X-Men, etc.  
- [📺 **TV Show Lists**](#tv-show-lists) – Sitcoms, top episodes, nostalgia shows, video game adaptations  
- [🔁 **Chronological TV Orders**](#chronological-tv-orders) – Ordered episodes (e.g., Star Wars: The Clone Wars)  
- [👤 **Person-Based Lists**](#person-based-lists) – Lists from creators like BeHaind, BelYves  
- [🖼️ **Overlays for Movies**](#overlays-for-movies) – Resolutions, formats  
- [🖼️ **Overlays for TV Shows**](#overlays-for-tv-shows) – Streaming network overlays  

---

### Actors

![Actors](screenshots/actors.png)  
Smart collections for popular actors using TMDB IDs and custom ThePosterDB posters.

---

### Directors

![Directors](screenshots/directors.png)  
Curated director collections with full filmographies and matching posters.

---

### Decades

![Decades](screenshots/decades.png)  
Collections of the best movies from each decade (60s–2020s).

---

### Resolution

![Resolution](screenshots/resolution.png)  
Organize your media by quality: 4K, 1080p and other resolutions.

---

### Editions & Formats

![Editions & Formats](screenshots/editions--formats.png)  
Special editions like IMAX, Extended, Remux, 4K Dolby Vision

---

### IMDb Charts

![IMDb Charts](screenshots/imdb-charts.png)  
Auto-generated collections from IMDb Popular and Top 250 lists.

---

### TMDb Charts

![TMDb Charts](screenshots/tmdb-charts.png)  
Top rated and popular movies based on TMDb data.

---

### Oscars

![Oscars](screenshots/oscars.png)  
Collections for Best Picture, Director, and dynamic yearly winners.

---

### Movie Lists

![Movie Lists](screenshots/movie-lists.png)  
Themed collections like Apocalyptic, Heist, Mindfuck, Stoner Movies, etc.

---

### Studios & Originals

![Studios & Originals](screenshots/studios--originals.png)  
Group films by production studios or streaming platforms.

---

### Universes

![Universes](screenshots/universes.png)  
Cinematic universes like MCU, Star Wars, X-Men, Wizarding World, and more.

---

### TV Show Lists

![TV Show Lists](screenshots/tv-show-lists.png)  
![TV Show Lists](screenshots/tv-show-lists2.png)  
Favorite sitcoms, nostalgia shows, top episodes and adaptations from games/books.

---

### Chronological TV Orders

![Chronological TV Orders](screenshots/chronological-tv-orders.jpg)  
TV episode collections sorted in official chronological order, including the Lucasfilm order for The Clone Wars.

---

### Person-Based Lists

![Person-Based Lists](screenshots/person-based-lists.png)  
IMDb lists from creators like BeHaind and BelYves.

---

### Overlays for Movies

![Overlays for Movies](screenshots/overlays-for-movies.png)  
Visual overlays for resolution and video format.

---

### Overlays for TV Shows

![Overlays for TV Shows](screenshots/overlays-for-tv-shows.png)  
Network overlays for series like Netflix, HBO, Prime, etc.

---

## 📸 Screenshots Folder

All sample images are stored under the `/screenshots/` directory.

---

## 🙏 Acknowledgments

This setup combines the power of:
- [Kometa](https://kometa.wiki)
- [Posterizarr](https://github.com/fscorrupt/Posterizarr)
- [ThePosterDB](https://theposterdb.com)
- [MediUX](https://mediux.pro/)
- [Trakt](https://trakt.tv)
- [TMDb](https://www.themoviedb.org)
- [IMDb](https://www.imdb.com)
- [mdblist](https://mdblist.com/)

---

## 🚀 More Projects

Other projects from nichtlegacy:

- 🎥 [PlexWatch](https://github.com/nichtlegacy/PlexWatch) – Discord bot for real-time Plex stream & server monitoring  
- 📢 [Plexboxd](https://github.com/nichtlegacy/Plexboxd) – Log Plex watches to Letterboxd + send rich Discord notifications  
- 📈 [Letterboxd Graph](https://github.com/nichtlegacy/letterboxd-graph) – GitHub-style graph of your Letterboxd activity for GitHub profiles  
- 📉 [Trakt Graph](https://github.com/nichtlegacy/trakt-graph) – GitHub-style graph of your Trakt watch history for GitHub profiles  


---

Use this repo as a foundation and expand your own Plex experience! Enjoy your upgraded Plex library! 🎉
