## YouTube Watch Later Bulk Remover

Bulk remove videos from your YouTube Watch Later playlist directly from the browser console.
Supports removing a continuous selected range of videos based on playlist indexes after sorting by oldest/newest.

## Features

- Remove multiple Watch Later videos automatically
- Remove a continuous range of videos using start/end indexes
- Delete videos based on playlist order after sorting
- Supports oldest-first cleanup workflows
- No external dependencies
- Runs entirely in your browser
- Works with oldest-first sorting

## How It Works

The script simulates normal UI clicks:

1. Opens the 3-dot menu
2. Clicks "Remove from Watch later"
3. Repeats automatically

It does not use private APIs or require login tokens.

---

## Usage

### 1. Open Watch Later

Go to:

https://www.youtube.com/playlist?list=WL

---

### 2. Sort Playlist

Sort your Watch Later playlist by:

`Date added (oldest)` or `Date added (newest)`

according to your preference

Scroll down till end to make sure all videos are being loaded

---

### 3. Open Browser Console

Press:

- `F12`
- or `Ctrl + Shift + I`

Then open the `Console` tab.

Make sure the console context is:

- `top`
- or the main `youtube.com` page

---

### 4. Paste the Script

Copy the contents of:

`remove-watch-later.js`

Paste into the console and press Enter.

---

## Configuration

Modify this value:
The number you are seeing beside the video thumbnail is index 
```js
let startIndex = 0;  
let endIndex = 250;
````
---

## Stop Script Manually

Run:

```js
clearInterval(interval)
```

---

## Notes

* YouTube UI updates may occasionally break selectors.
* Keep the tab active while running.
* Removing large playlists may take several minutes.

````

---

# remove-watch-later.js

```js
// Configure range
let startIndex = 0;   // inclusive
let endIndex = 250;   // inclusive

let currentIndex = 0;
let removed = 0;
let totalToRemove = endIndex - startIndex + 1;

let interval = setInterval(async () => {

    if (removed >= totalToRemove) {
        clearInterval(interval);
        console.log("Done removing selected range");
        return;
    }

    let videos = document.querySelectorAll("ytd-playlist-video-renderer");

    if (!videos.length) {
        console.log("No videos found");
        clearInterval(interval);
        return;
    }

    // Always target the current start index
    let targetVideo = videos[startIndex];

    if (!targetVideo) {
        console.log("Target video not loaded yet. Scroll more.");
        return;
    }

    // Open action menu
    let menuBtn = targetVideo.querySelector(
        'button[aria-label="Action menu"]'
    );

    if (!menuBtn) return;

    menuBtn.click();

    // Wait for menu
    await new Promise(r => setTimeout(r, 300));

    // Find remove option
    let items = [...document.querySelectorAll("yt-formatted-string")];

    let removeBtn = items.find(el =>
        el.innerText.includes("Remove from")
    );

    if (removeBtn) {
        removeBtn.click();

        removed++;
        currentIndex++;

        console.log(
            `Removed ${removed}/${totalToRemove} | Playlist Index: ${startIndex} → ${endIndex}`
        );
    }
   // you can change 1000 to 500 or less for faster execution
}, 1000);
````
