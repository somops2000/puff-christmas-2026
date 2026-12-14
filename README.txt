PUFF CHRISTMAS EVENTS – LANDING PAGE
=====================================

WHAT'S IN HERE
- index.html   The whole page (Overview + Challenge tab + Lucky Draw tab). All images are built in.
- videos/      Put the daily Lucky Draw recordings here.


PUT IT ONLINE (GitHub Pages, one time)
1. On GitHub, create a new public repository, e.g. "puff-christmas".
2. Click "Add file" > "Upload files", drag in index.html and the videos folder, then click "Commit changes".
3. Go to Settings > Pages. Under "Branch", choose "main" and "/ (root)", then click Save.
4. After about 1 minute the page is live at:  https://<your-github-name>.github.io/puff-christmas/
5. Open the link on a phone, inside the app's in-app browser, before sending it out.


GOOGLE SHEET (leaderboard + daily winners)
The page reads the FIRST tab of this sheet:
https://docs.google.com/spreadsheets/d/1pq9a4ik7MOohwbTAMEZQNRPyoe2LH7-NUWlcTbzNk_U

One-time setup:
- Row 1 headers:  A "Name" | B "Points" | C "Last updated" | D (empty) | E "Date" | F "1st" | G "2nd" | H "3rd"
- Share > General access > "Anyone with the link" > Viewer

Every day:
- Columns A–C: the leaderboard (masked names like "Chi***", challenge total, optional update note)
- Columns E–H: that day's Top 3, one row per day (date like "Dec 17")
The page picks up changes as soon as the sheet is saved. No re-upload needed.


LUCKY DRAW (after each daily draw)
1. Upload the recording to the videos folder, named by date:  videos/2026-12-17.mp4
   (optional cover picture: videos/2026-12-17.jpg)
2. Open index.html on GitHub (pencil icon to edit), search for "const DRAWS = [" and add that day's entry.
   There is a ready-made example just above it. Copy it, change the date, draw code and winners.
3. Commit. The page updates in about 1 minute.


PREVIEW OTHER STATES (for the team only)
Add one of these to the end of the link:
  ?preview=before    ?preview=live    ?preview=ended
Sample names are shown in preview mode only. Customers never see them.


EVENT SETTINGS
All dates, prizes and rules are in the "EDIT HERE" block near the bottom of index.html.
Dates are set in Nigeria time; each visitor sees them in their own local time.
