# Celia Yang · Film portfolio

The full site lives in **index.html**. The old works.html and about.html files redirect existing bookmarks. Keep them when updating the repository.

## Update the existing GitHub Pages site

1. Extract the ZIP. The folder containing index.html is the website root.
2. Check the bio, credit lines, descriptions and contact information in **portfolio.js**. Replace the email placeholder before making the site public. The email becomes a clickable link when you supply a valid address.
3. In your FilmPortfolio repository, upload the extracted contents to the same place as the old index.html. Keep **media** and **fonts** as folders. Include the new **media/previews** files and **media/sample-reel.mp4**. Avoid nesting everything in another folder.
4. Commit the files together. If Pages is already publishing the root of your branch, keep those settings. If setting up branch publishing, select the branch with index.html and **/(root)** in Settings → Pages.
5. Wait for the Pages deployment to finish. Open the site and test **#works**, **#about**, **#links** and **#connect**. If the browser still shows an older copy, hard refresh with Ctrl+Shift+R. For later changes, increment the ?v=5 suffix on the changed CSS or JS link inside index.html.

You can open index.html directly to try local photos and videos. To serve it over HTTP, run **python preview.py** in this folder and open http://127.0.0.1:8000/. Windows users can use **py preview.py**, and macOS and Linux users can use **python3 preview.py**. Ctrl+C stops the server. Python is optional and runs only on your computer.

## Replace the background reel

The included sample-reel.mp4 is a silent 19-second edit of six uploaded photos. It is a standalone file. Changing the featured images won't change the video.

1. Put your own MP4 files in **media/**. Use H.264 video for broad compatibility. Short, compressed, silent clips keep the background light.
2. In the profile block in **portfolio.js**, replace the existing backgroundVideos list. Use paths relative to index.html and match the capitalization of each filename.

```js
  "backgroundVideos": [
    "media/first.mp4",
    "media/second.mp4"
  ]
```

The clips play silently in order and repeat. One entry loops by itself. An empty list uses the first featured still. The timer at the bottom right shows the current clip's elapsed time. Press its pause icon to stop playback. The video pauses when the Home section leaves the screen or the viewer opens. With reduced motion enabled, visitors can start playback manually.

The **Play showreel** button opens a separate player. Set **showreel** to a local MP4 path or an embeddable HTTPS YouTube or Vimeo share link for your own work. Set **showreelCaptions** to an optional .vtt file for local video. An empty showreel string hides the button.

## Add or update a project

Copy a project inside **projects** in portfolio.js. Keep one comma between blocks. For example, put the following before the first project. Supply the two example files first.

```js
  {
    "id": "after-hours",
    "section": "narrative",
    "title": "After Hours",
    "year": "2026",
    "cover": "media/after-hours.jpg",
    "alt": "A bus at an empty stop after sunset",
    "video": "media/after-hours.mp4",
    "name": "Celia Yang",
    "role": "Director",
    "location": "Toronto, ON",
    "description": "Two strangers wait for the last bus across town."
  },
```

- Each **id** must be unique. Use **commercial**, **narrative** or **photography** for section.
- **Details** displays the description, name, role, year and location. These also appear in the viewer. Use **title** for the project and **name** for the person credited. Empty fields display a dash. The example stills use Photographer as a default. Confirm the credits and fill in missing locations before publishing. Clicking the title or picture opens the media viewer. Set video to an empty string for a photo.
- **cover** is the full photo or video poster. The optional **preview** field points to a smaller copy for the landing page and Works. When replacing a picture, change both paths or remove preview. JPEG, PNG and WebP are supported. Use **focus** such as "60% center" to move a crop.
- Add the ID to **featured** to show it on Home. The first ID is the opening shot. Remove the ID and its project block to take it off the site. If the image is in the sample video, replace that video separately.
- Set **logo** to your own image path. The supplied CY.jpg has extra black margins, so it has a specific scale rule in style.css. Use a new filename for a different logo.

## Updating from the sidebar version

Keep a backup of any customized portfolio.js and media files. For a customized copy, update index.html, style.css, folder.css, stock.svg, site.js, reel.js, folder.js, cuts.js and iris.svg together. The old letter.js is no longer loaded. Keep your current media, fonts and profile. Add name, role and location to each project as shown above. Old credit text still appears if supplied. For a fresh installation, use all files in the ZIP.

## About me folder

Open About Me from the top bar to see the closed file. Hover over the cover for a preview or click it to keep it open. Click a paper tab for About Me, Links or Contact. Press Escape or use Close to fold it shut. On a phone, tap the cover or any tab. The portrait moves onto the first sheet on smaller screens.

The folder uses the profile block in portfolio.js. Set portrait and portraitAlt for the taped photo. The filmstrip uses the first three featured stills. Each string in bio becomes one paragraph. The Links tab automatically includes the categories and the showreel if supplied. Add verified external links inside the links object, for example

```js
  "links": {
    "Instagram": "https://www.instagram.com/yourhandle/",
    "Vimeo": "https://vimeo.com/yourhandle"
  },
```

Use full HTTPS URLs. Contact uses note and email. Enter an actual email address to activate the mail link. The Contact tab uses the original #connect address, so saved links still work.

## Navigation and cuts

- Move the pointer within 96 pixels of the top edge to reveal the bar. Move away to hide it. On touch screens tap the orange menu control. Escape closes the menu or player.
- Use the thumbnails, keyboard arrows or a horizontal swipe on the featured shot. Open a project to see its credits and move through the archive.
- The site samples brightness and edge direction from stills and local video frames. It centres similar patches at the cut. As Works comes into view, a circular crop of the selected shot lines up with the reel. No file names or coordinates are required.
- Embedded players use their cover images. Keep a local cover for every project. If a remote image blocks pixel sampling, the cut uses the centre. If the next file is slow to load, the transition gives way to normal playback. Reduced motion skips the cuts.
- The background cuts between separate clips. An individual MP4 keeps its own internal edits.

## Files and controls

- **site.js** handles the top bar, clock, featured images, video queue and player.
- **cuts.js** finds matching areas and draws the transitions.
- **reel.js** builds the Works sections and winds the film as you scroll.
- **folder.js** handles the cover, tabs and contact info. Change 240 for the hover delay or 500 for how long the preview stays open after the cursor leaves. Both are in milliseconds.
- **folder.css** controls the paper, tabs and hinge. Change --turn to adjust the opening speed. **stock.svg** supplies the paper grain.
- **style.css** controls the layout. Change --orange near the top to adjust the accent.
- **fonts/** contains the original typefaces and licences. Keep the licences with the files.
