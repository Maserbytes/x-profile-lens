# X Profile Lens

Open an X profile and click **X Profile Lens** in the Chrome toolbar. Its dashboard opens in Chrome’s Side Panel and defaults to the last seven days. When you visit a profile, recent capture starts automatically even if the panel is closed.

The panel follows your device’s appearance setting automatically, with a white background in light mode and a black background in dark mode.

## Load unpacked

1. Open `chrome://extensions` in the Chrome profile where you use X.
2. Turn on **Developer mode** and choose **Load unpacked**.
3. Select this folder, the one containing `manifest.json`.
4. Open an X profile, then click **X Profile Lens** in the toolbar or the Extensions menu.

## Read the dashboard

- **7D**, **14D**, and **30D** filter the recent capture. **90D**, **All Time**, and custom ranges over 30 days use a separate inactive tab to page through the profile’s X timeline. It closes when the scan ends.
- **Compare** accepts a second handle or X profile URL and applies the same range to both profiles. **Export CSV** saves all eligible rows for the primary profile in the selected range, with blank cells for unavailable counts.
- **Breakout Posts** highlights posts with at least twice the median public views in the selected range. The median uses at least five eligible posts with view counts. The three strongest appear first and the list can expand to show all breakouts.
- **Posting Heatmap** groups the selected range by local weekday and four-hour posting window. Select a cell to see its median public views and sample size. Shading ranks only windows with at least three posts. Both features use current public view counts, so older posts may have had more time to accumulate views.
- **Estimated views gained** is a separate seven-day estimate. Select **Start tracking** on a profile to take a daily snapshot of public views on its available posts, quotes, and replies. The first estimate needs at least seven days of local snapshots. Chrome must be running and signed in for new snapshots. The estimate compares the latest snapshot with one close to seven days earlier, counts increases on matched posts, and includes views on posts published after that baseline. Posts with missing or incomparable counts are omitted. This is an estimate of public view activity and can differ from X’s private account impressions. **Pause** stops automatic snapshots for that profile.
- Standalone and quote posts count. Replies, reposts, embedded quoted posts, and promoted entries are excluded. Replies and quotes *received by eligible posts* still contribute to their engagement.
- Engagement rate equals the sum of likes, reposts, bookmarks, replies, and quotes divided by views. X can combine reposts and quotes in the on-post repost badge. This extension reports reposts and quotes individually in the table and CSV. Views are X’s public post view counts. The selected dates refer to post publication. Counts are snapshots taken at capture time.
- All Time covers the timeline X makes available to the signed-in browser. X can limit which posts it returns. If a response fails, stalls, repeats a cursor, or is rate-limited, the panel marks the scan incomplete. Captured rows can still be inspected or exported.

The extension uses vanilla HTML, CSS, and JavaScript. Posts and settings used by the extension stay in local Chrome extension storage. The extension makes timeline requests only to `x.com` and needs no API key, build step, external server, or third-party runtime.
