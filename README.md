# Your Life in Data

**Author:** Christian Gee  
**Live Presentation:** [View Rendered RevealJS Slides](https://christiangee-pixel.github.io/stat133-life-in-data-christiangee/) *(Update filename if your `.qmd` is named differently, e.g., `.../index.html`)*

## Overview & Research Questions
Digital platforms log thousands of timestamped actions, revealing detailed patterns about daily routines and personal habits. In this project, I analyzed personal data exports in R to answer two primary questions:
1. **How accurately do platform logs capture real-world behavior?** Using a controlled YouTube Takeout dataset, I audited which user actions (watches, searches, playlists, subscriptions) leave a trace versus which go unrecorded.
2. **What do years of Instagram activity reveal about my daily schedule and shifting habits?** Using my personal Instagram data export dating back to 2015, I investigated my most-liked accounts, whether I was active during my Fall 2026 class schedule (`STAT 133`, `ECON C125`, `MATH 55`), and whether my share of late-night activity (10:00 PM – 5:00 AM PT) has shifted since 2021.

## Data & Privacy Note
* **YouTube Staff Dataset (`data-staff/`):** JSON and CSV export logs (`watch-history.json`, `search-history.json`, `playlists.csv`, `subscriptions.csv`) paired with an observational action log.
* **Personal Instagram Export (`data/`):** Nested JSON records (`liked_posts.json`) parsed using `jsonlite` and `purrr`, converted from UTC Unix timestamps to Pacific Time (`America/Los_Angeles`), and joined against my university course timetable. *(Raw personal export files are excluded from this public repository for privacy.)*

## Key Findings
* **Platform Logs Miss Passive Interactions:** YouTube's Watch History only records playback initiation timestamps (after ads finish), leaving stalled loads, hover previews, pauses, and direct-from-search playlist saves completely unrecorded.
* **Temporal & Academic Patterns:** Converting Instagram like timestamps to Pacific Time exposes clear sleep/wake cycles and allows cross-referencing engagement against specific lecture blocks.
* **Shifting Nighttime Habits:** Breaking down activity by time of day from 2021 onward highlights how the proportion of late-night engagement fluctuates across academic years.

## Featured Visualization

![When I Like Instagram Posts (Pacific Time)](figures/likes_heatmap.png)

*Hourly and weekly distribution of my Instagram likes in Pacific Time, revealing clear daily activity and sleep boundaries.*

## Tools Used
* **R:** `tidyverse` (`dplyr`, `ggplot2`, `tidyr`, `stringr`, `purrr`), `jsonlite`, `lubridate`, `gt`
* **Publishing:** Quarto (`revealjs`) & GitHub Pages
