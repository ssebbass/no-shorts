# No Shorts

![No Shorts logo](extension/icons/icon-128.png)

Minimal Manifest V3 Chrome extension that hides YouTube Shorts exclusively from the YouTube Home
feed (`https://www.youtube.com/`).

## Behavior

- **Hidden:** Horizontal Shorts shelves and individual Shorts cards mixed into the Home feed
  (`ytd-browse[page-subtype="home"]`).
- **Untouched:** Left navigation sidebar, Search results, Subscriptions, Channel pages, Watch page
  recommendations, and top Home filter chips.
- **No popup or background worker:** Pure CSS injected at `document_start` with no JavaScript and no
  extra permissions. Declares `"action"` only so Chrome renders the toolbar icon in full color. To
  pause or disable the extension, toggle it off in `chrome://extensions`.

## Directory Layout

Load only the `extension/` folder in Chrome:

```text
no-shorts/
|-- .gitignore
|-- README.md
\-- extension/
    |-- manifest.json
    |-- content.css
    \-- icons/
        |-- icon-16.png
        |-- icon-24.png
        |-- icon-32.png
        |-- icon-48.png
        \-- icon-128.png
```

## Install in Google Chrome (macOS and Windows)

1. Clone this repository to a local folder on your computer:

   ```bash
   git clone git@github.com:ssebbass/no-shorts.git
   ```

2. Open `chrome://extensions` in Google Chrome.
3. Turn on **Developer mode** (top-right toggle).
4. Click **Load unpacked**.
5. Select the `no-shorts/extension` folder.
6. Reload any open YouTube tab to apply immediately.

## Updating Across Computers

After pulling changes on any macOS or Windows computer:

1. Run `git pull` inside your local `no-shorts` clone.
2. Open `chrome://extensions` and click the reload button on the **No Shorts** card.
3. Refresh any open YouTube tab.
