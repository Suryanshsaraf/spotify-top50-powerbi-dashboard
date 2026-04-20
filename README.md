# Spotify Top 50 World Analytics Dashboard

![Dashboard Demo](./demo.mp4)

## Project Overview
This project features a comprehensive Power BI dashboard analyzing the Spotify "Top 50 World" playlist dataset. The dashboard is designed to provide deep insights into song popularity, artist dominance, track characteristics, and overall music trends with a highly polished, Spotify-themed user interface.

## Key Features & Insights
*   **Spotify-Inspired UI/UX**: The dashboard uses a custom dark theme with Spotify's signature green accents, custom navigation, and glassmorphism elements to emulate the feel of a modern web application.
*   **Dynamic Music Player Card**: A highly customized visual that mimics a music player interface, displaying the currently selected track, album art, and artist details.
*   **Interactive Analytics**: Fully cross-filtered pages allowing for seamless drill-downs from high-level KPIs to specific artists and songs.
*   **Trend Analysis**: Tracking distinct songs over time (Month/Quarter/Year) and evaluating the distribution of explicit vs. non-explicit content.
*   **Performance Metrics**: Evaluating average popularity, song duration, and ranking distributions across different album types (Album, Single, Compilation).

## Dashboard Structure
The report is structured into 4 main pages:
1.  **Home**: A navigation landing page with action buttons.
2.  **Overview**: High-level summary with KPI scorecards, area charts for popularity trends, gauge charts, and advanced slicers.
3.  **Artists**: Detailed analysis of top artists by average popularity and total hit count.
4.  **Songs**: Granular view of track-level data and temporal distributions.

## Key DAX Measures
*   `Average Popularity`
*   `Average Duration (min)`
*   `Distinct Songs`
*   `Total Songs`
*   `Max Popularity`
*   `Explicit vs Non-Explicit Track Counts`

## Tools Used
*   **Power BI Desktop**: Data modeling, DAX calculations, and interactive visualization.
*   **Custom Theming**: Advanced layout configuration using JSON themes and custom images/icons.

## How to View
To interact with the dashboard:
1. Clone this repository.
2. Open the `spotify-top50.pbix` file using Power BI Desktop.
