# Social Media Dashboard

**[Open the live dashboard in Google Sheets →](https://docs.google.com/spreadsheets/d/1IHoohEyHfnf6isCbfSlX9C9g4X2W_7Q0Wn2RE71Mj7g/edit?usp=sharing)**

A Google Sheets tracking system for planning, scheduling, and monitoring social media content across platforms (Instagram, Facebook). It combines a content management workflow with a live data analysis dashboard.

![Dashboard Preview](Dashboard_preview.png)

## What It Does

- **Calendar:** Tracks dates, events, content, platform (Instagram/Facebook), and status (`Posted`, `Draft`, `Scheduled`).
- **Content Bank:** Stores incoming content ideas, planned post dates, and target platforms.
- **Progress Dashboard:** Automatically calculates completion percentage, platform-level post counts, and updates a live chart showing posting progress.

## Key Features

- **Automated Calculations:** Uses `VLOOKUP` and `COUNTIF` formulas to pull data from the Calendar and Content Bank into the dashboard without manual entry.
- **Live Progress Tracking:** Completion percentage updates automatically as statuses change.
- **Platform Breakdown:** Counts and charts posted content by platform (Facebook, Instagram, All Social Media).
- **Last Updated Timestamp:** Shows when the sheet was last modified for accountability.
- **Status Workflow:** Clear three-state tracking (`Posted`, `Draft`, `Scheduled`) for each content item.

## Formula Example

![Formula Preview](formula_preview.png)

The dashboard pulls data automatically using `VLOOKUP` and `COUNTIF` formulas, so no figures are typed in by hand.

## Skills Demonstrated

- **Social Media Management:** Content planning, platform coordination, scheduling workflows, and status tracking.
- **Data Analysis:** Structured data organization, formula logic (`VLOOKUP`), automated aggregation, and visual reporting.
- **Dashboard Design:** Clean, readable layout focused on quick status comprehension.

## How to Use It

1. Open the live sheet via the link at the top.
2. Add content ideas to the **Content Bank** tab.
3. Schedule items in the **Calendar** tab with platform and status.
4. Open the **Progress Dashboard** tab to view live completion stats and charts.

## What I'd Add Next

- Multi-platform support (Twitter/X, LinkedIn, TikTok).
- Automated reminder emails for scheduled posts.
- Historical trend view (posts per week/month).
