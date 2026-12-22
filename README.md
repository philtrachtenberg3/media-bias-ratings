# Media bias ratings explorer

An interactive site that compares how four media-rating services rate about 2,150 news outlets:
[Media Bias/Fact Check](https://mediabiasfactcheck.com/) (MBFC), [AllSides](https://www.allsides.com/media-bias/ratings),
[Ad Fontes Media](https://adfontesmedia.com/) and [Ground News](https://ground.news/).

- Search an outlet and press Enter to open its ratings card
- Filter by lean, factual reporting, credibility, media type, country, traffic and how much the raters agree
- Sort by name, reliability, lean or disagreement
- Scatter chart of Ad Fontes bias vs reliability for the 337 outlets with public Ad Fontes scores

It is a static site: one HTML page plus a JSON data file. There is no build step and nothing to install.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole site (HTML, CSS and JavaScript) |
| `data/ratings.json` | The data the page loads (compact arrays, one per outlet) |
| `data/ratings.csv` | The same data as a readable spreadsheet |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Put it on GitHub Pages

1. Create a new public repository on GitHub, for example `media-bias-explorer`.
2. Upload the files: on the repo page choose **Add file → Upload files**, drag in `index.html`, `README.md`, `.nojekyll` and the `data` folder, then **Commit changes**.
   (Or from a terminal: `git init`, `git add .`, `git commit -m "First version"`, `git branch -M main`, `git remote add origin https://github.com/<you>/media-bias-explorer.git`, `git push -u origin main`.)
3. In the repo go to **Settings → Pages**. Under *Build and deployment* pick **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/media-bias-explorer/`.

## Run it locally

The page loads `data/ratings.json` with `fetch`, which browsers block when you open the file straight from disk. Serve the folder instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Data notes

- Collected December 20–22, 2026 from each service's public pages.
- An outlet is included when at least two of MBFC, AllSides and Ad Fontes rate it. Ground News is shown but not counted, because its ratings blend the other three.
- Ad Fontes numeric scores (reliability 0–64, bias −42 to +42) exist only for the ~700 sources with public profile pages. For other outlets the Ad Fontes lean and reliability labels are the ones Ground News displays.
- AllSides ratings are mostly the current ones shown on Ground News; a few (marked *2019 snapshot* in the CSV) come from an older public copy of the AllSides list.
- A few MBFC labels (marked in the data) are the MBFC rating Ground News shows, where the MBFC page itself couldn't be read.
- "Steps apart" puts each rater's label on one five-step scale (left, lean left, center, lean right, right) and measures the gap between the furthest-apart raters.

## Credits and terms

All ratings belong to the services that publish them. Please credit them if you reuse the data, and check each service's terms before any commercial use. AllSides Media Bias Ratings™ are licensed [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (non-commercial use with attribution). This project is not affiliated with any of these services.
