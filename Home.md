# MetaJot user guide

MetaJot writes stock-photo metadata for you. Point it at a folder of `.jpg` photos and it uses an OpenAI vision model to write a title, description, keywords, categories and location for each one. It then saves that metadata into the photos and creates the CSV upload sheets for **Adobe Stock** and **Shutterstock**.

> ⚠️ **MetaJot is in alpha.** It writes directly into your photo files, so try it on copies first.

**Contents:** [Install](#install) · [Get an OpenAI API key](#get-an-openai-api-key) · [Tagging a folder](#tagging-a-folder) · [Editorial photos](#editorial-photos) · [Location](#location) · [What it costs](#what-it-costs) · [Settings](#settings) · [Troubleshooting](#troubleshooting)

---

## Install

Download the file for your computer from the [latest release](https://github.com/vallka/metajot/releases):

| Your computer | Download |
|---|---|
| Windows 10 or 11 | `MetaJot-<version>-windows.zip` |
| Mac with Apple Silicon (M1 or later) | `MetaJot-<version>-macos-arm64.dmg` |
| Mac with an Intel processor | `MetaJot-<version>-macos-intel.dmg` |

To check which Mac you have, open the Apple menu → **About This Mac**. "Chip: Apple M…" means Apple Silicon; "Processor: …Intel…" means Intel.

### Windows

1. Unzip the download anywhere, for example into your Documents folder.
2. Open the `MetaJot` folder and run `MetaJot.exe`. Keep the `_internal` folder next to it, because the app needs it.
3. The first time, Windows shows **"Windows protected your PC"**. Click **More info**, then **Run anyway**.

This warning appears because MetaJot isn't code-signed yet; it isn't a sign of a problem with the file.

### Mac

1. Open the `.dmg` and drag **MetaJot** into **Applications**.
2. Open MetaJot from Applications. macOS refuses the first time.
3. Go to **System Settings → Privacy & Security**, scroll down to the message about MetaJot, and click **Open Anyway**.

This is needed once, because MetaJot isn't signed with an Apple developer certificate yet.

### Running from source (developers)

Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/vallka/metajot.git
cd metajot
uv sync
uv run metajot
```

---

## Get an OpenAI API key

MetaJot uses your own OpenAI account, so you pay OpenAI directly for what you use. The cost is small: see [What it costs](#what-it-costs).

1. Sign in or sign up at [platform.openai.com](https://platform.openai.com). This is separate from a ChatGPT subscription; a ChatGPT Plus plan doesn't include API use.
2. Add credit under **Settings → Billing**. The minimum top-up is a few dollars, and that covers many photos.
3. Go to **API keys**, click **Create new secret key**, and copy it.
4. In MetaJot, click **Settings...**, paste the key, and click **Test** to check it works. Then click **Save**.

The key is stored in your computer's secure credential store (Windows Credential Manager or the macOS Keychain), not in a plain-text file.

---

## Tagging a folder

MetaJot works in three separate steps, so you can review everything before it touches your files:

**Process with AI → Write Metadata → Export CSVs**

### 1. Open a folder

Click **Select Folder...**, or pick a recent one from **Open Recent**. MetaJot lists every `.jpg` in the folder, with a thumbnail and any title already in the file.

### 2. Process with AI

Photos ticked in the **Process** column are sent to the AI. Photos MetaJot hasn't processed before are ticked automatically. Use the checkbox in the column header to tick or untick all of them.

Click **Process with AI (N)**. Photos are processed one at a time, and each one's status changes as it's done. **Cancel** stops after the current photo.

Each processed photo shows the tokens it used and an estimated cost under its status. Hover over it for the details. When the run finishes, a summary shows the total for the run.

**Tip:** the AI uses any title, keywords and location already in the photo. If it's a landmark or a specific place, you can add the name first (see the next step) and the AI uses it too. That's the best way to get accurate place names.

### 3. Review and edit

Click a thumbnail to open the photo's details. There you can edit:

- title and description
- keywords
- location: city, state/province and country
- Adobe Stock category and Shutterstock categories

**Previous** and **Next** move through the photos in the list's current order. Click a column header to sort the list.

Editing isn't possible while the AI is running.

### 4. Write Metadata

Click **Write Metadata** to save the metadata into the photo files. MetaJot writes it in the standard IPTC, EXIF and XMP fields, so Windows Explorer, Lightroom and the stock sites all see the same values.

Nothing is saved into your photos until you click this. The **Status** column shows which photos have unsaved changes.

### 5. Export CSVs

Click **Export CSVs** to create two files in the photo folder:

- `adobe_stock.csv`: filename, title, keywords and category
- `shutterstock.csv`: filename, description, keywords, categories and editorial flag

Upload your photos to each site, then use the site's CSV upload to apply the metadata to them.

Export uses the metadata already saved in the photos. You can reopen a folder days later, change something such as the Editorial ticks, and export again without running the AI again.

### What the Status column means

| Status | Meaning |
|---|---|
| Pending | Not processed by MetaJot yet |
| Processing... | The AI is working on it now |
| Generated (unsaved) | The AI has written metadata; click **Write Metadata** to save it |
| Edited (unsaved) | You changed something in the details; not saved yet |
| Editorial changed (unsaved) | You ticked or unticked Editorial; not saved yet |
| Written | Saved into the photo in this session |
| Done | Processed in an earlier session and saved in the photo |
| Pending (edits saved) | Your manual edits are saved, but the AI hasn't processed it yet |
| Error: … / Write failed | Something went wrong; the message says what |

---

## Editorial photos

Tick **Editorial** for photos that can only be sold for editorial use, for example news, events, or recognisable people and brands without releases.

When you export, Shutterstock's description for those photos starts with the dateline Shutterstock requires:

> `Edinburgh, UK - June 12, 2025: Crowds gather on the Royal Mile...`

The place comes from the photo's location and the date from the photo's own date. If either is missing, MetaJot exports the photo without the dateline and lists it in a warning, so you can add a location and export again.

The Editorial tick is saved into the photo by **Write Metadata**, so it's still there when you reopen the folder.

---

## Location

MetaJot picks each photo's location in this order:

1. A location already saved in the photo
2. The photo's GPS position, if it has one. The city is looked up offline, with no internet request.
3. The AI's best guess from the image and its keywords

The location is saved in the standard City, State/Province and Country fields. You can correct it in the photo's details.

---

## What it costs

Each photo is one request to OpenAI. With the default model (`gpt-5-mini`) and the default image size, a photo uses roughly 3,000–4,000 tokens. At OpenAI's list prices that's **about a third of a cent per photo**, or roughly $3–4 for 1,000 photos.

- MetaJot shows the estimated cost for each photo and for each run.
- Your actual bill is on OpenAI's **Usage** page. It can be lower than MetaJot's estimate, for example if your account gets free tokens through OpenAI's data-sharing programme.
- Larger models such as `gpt-5` give richer results but cost several times more.
- A smaller **Max image size** in Settings uses fewer tokens, at some cost to detail.

---

## Settings

| Setting | What it does |
|---|---|
| OpenAI API key | Your key from platform.openai.com. **Test** checks it with one small request. |
| Model | The AI model to use. It must be able to read images. Default: `gpt-5-mini`. |
| Base URL | Leave empty for OpenAI. Set it to use another OpenAI-compatible service. |
| Max image size | Photos are scaled down to this many pixels on the long side before sending. Default: 1024. The files themselves aren't changed. |

Settings are saved in:

- **Windows:** `%LOCALAPPDATA%\MetaJot\config.toml`
- **Mac:** `~/Library/Application Support/MetaJot/config.toml`

The API key isn't in that file; it's kept in the system credential store.

---

## Troubleshooting

**Windows says "Windows protected your PC", or the Mac won't open the app.**
This is expected for now; see [Install](#install).

**"API key is missing", or the key test fails.**
Open **Settings...** and paste the key again. Check that your OpenAI account has credit under **Billing**.

**Some photos show "Error: … rate limit …".**
New OpenAI accounts have low request limits. MetaJot waits and retries automatically. If photos still fail, tick just those photos and process them again later.

**A place name is wrong.**
Open the photo's details, correct the location (or add the place to the keywords), and process it again. The AI uses your correction.

**An Editorial photo was exported without a dateline.**
It has no location or no date. Add a location in its details, click **Write Metadata**, and export again.

**Only some files show up.**
MetaJot reads `.jpg` and `.jpeg` files only.

---

Found a bug or have an idea? [Open an issue](https://github.com/vallka/metajot/issues).

