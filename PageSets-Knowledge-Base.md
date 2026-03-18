# PageSets Wiki

---

## 1. Getting Started

PageSets helps you reopen the same set of websites—already organized into tab groups—in seconds.

Instead of rebuilding your tabs every morning, create a **PageSet** once using a simple **Plain Text** or **JSON** file. 
You can then relaunch them anytime with a single click (or a keyboard shortcut, if enabled).

### What you get

- **Repeatable Workspaces** — Tab groups open in a new, dedicated Chrome window, already organized.
- **Faster Navigation** — Named, color-coded tab groups make it easy to find what you need, when you need it.
- **Saved, Local Library** — Store multiple PageSets and relaunch any of them anytime. Your data, on Your device. No Cloud!
- **Free + Pro options** — Free covers everyday use; Pro adds power-user features if, and when, you need more.

---

## 2. Installation

### Install from the Chrome Web Store

1. Open Chrome and visit the **[PageSets listing on the Chrome Web Store](https://chromewebstore.google.com/detail/pagesets/inmidfdnkfljfmnokogogpjnbfpelddf)**.
2. Click **Add to Chrome**.
3. When prompted, click **Add extension** to confirm.
4. PageSets is now installed. You’ll see the **puzzle-piece** icon in your Chrome toolbar.

### Pin PageSets to the Toolbar (Recommended)

1. Click the **puzzle-piece** icon (Extensions) in the top-right of Chrome.
2. Find **PageSets** in the list.
3. Click the **pin** icon to keep PageSets visible in your toolbar.

### First Launch

Click the **PageSets** icon in your toolbar. 
The first time you open it, your library will be empty—next you’ll **import** or **create** your first PageSet.
- **ProTip:** Right Click anywhere in a Chrome window, choose **"Start PageSets"**

---

## 3. Supported File Formats

PageSets supports two file formats. Both work well—choose the one that fits your specific workflow.

| Feature | Plain Text (`.txt`) | JSON (`.json`) |
|---|:---:|:---:|
| **Free tier** | Read ✅ | Read ✅ · Save ✅ |
| **Pro tier** | Read ✅ · Save ✅ | Read ✅ · Save ✅ |
| **Easy to edit by hand** | Very easy | Moderate |
| **Supports all PageSets directives** | ✅ | ✅ |
| **Best for** | Most users | Developers / automation |

> **Recommendation:** Use **Plain Text (`.txt`)** *unless you specifically need JSON.
It’s the easiest to read and edit in any text editor.*

---

### Plain Text Format (`.txt`)

A PageSet plain-text file is a list of URLs—one per line. Optional **directives** at the top (lines starting with **"@"**) configure the PageSet name, tab-group color, and launch behavior.

```txt
@name Morning Workflow
@color blue
@title Morning Workflow

https://mail.google.com | Gmail
https://calendar.google.com | Calendar
https://notion.so | Notion
https://github.com | GitHub
```

**Rules:**
- Lines starting with **"#"** are comments — ignored by PageSets
- Blank lines are ignored
- The URL and optional display label are separated by | (space-pipe-space).
- Directives must appear before the first URL

---

### Directives Reference

Use directives at the top of a PageSet file to control how it launches. Directives must appear **before** the first URL.

| Directive | Example | What it does | Tier |
|:---:|---|:---:|:---:|
| `@name` | `@name AI Research` | Sets the tab group name. If omitted, PageSets uses the filename. | Free + Pro |
| `@color` | `@color purple` | Sets the tab-group color. | Free + Pro |
| `@title` | `@title *** AI Research ***` | Sets the Chrome window title *(MacOS Only)*. | Pro |
| `@collapse` | `@collapse` | Launches the group collapsed. | Pro |

**Valid colors:** `grey` · `blue` · `red` · `yellow` · `green` · `pink` · `purple` · `cyan`

> **Pro Tip:** *Inline comments after directives are supported:*
>
> ```txt
> # Last Update 3/1/2025 
> #
> @color purple  # change this seasonally
> ```

---

### JSON Format (`.json`)

```json
{
  "company": "LumiCore Software",
  "product": "PageSets",
  "version": "1.0",
  "dashboard": {
    "name": "Morning Workflow",
    "windowTitle": "*** Morning Workflow ***",
    "color": "blue",
    "collapsed": false
  },
  "sites": [
    { "url": "https://mail.google.com", "title": "Gmail", "pinned": false, "active": true },
    { "url": "https://calendar.google.com", "title": "Calendar", "pinned": false, "active": false }
  ]
}
```

> **Note:** *`windowTitle`, and `collapsed` are Pro version only fields. They are accepted in Free version files but ignored at launch.*

---

## 4. Launching PageSets

### Import a File

1. Open the **PageSets** popup.
2. Click the **file drop area** (or drag and drop a `.txt` / `.json` file onto it).
3. PageSets parses the file and creates a library card showing the PageSet name and tab count.
4. Click **Launch** or **double-click the card** to open it.

After importing, the PageSet is automatically added to your **Recents** library.

### Launch from Your Library (Recents PageSet List)

**Double-Click any Card/Tile** *(this is the primary launch action).* 
Your PageSet opens in a new, dedicated Chrome window with tabs grouped and named.

### Other Ways to Launch

| Method | How | Notes |
|---|---|---|
| **Launch Button** | Import a file → click **Launch** | Best for first-time imports |
| **Double-Click Card/Tile** | Double-click anywhere on a library card | Primary repeat-launch method |
| **Right-Click Menu** | Right-click a page → **Start PageSets** | Opens the popup; launch from there |
| **Keyboard Shortcut** | `Cmd+Shift+L` (Mac) · `Ctrl+Shift+L` (Windows) | Opens the popup |
| **Quick Launch** | `Cmd+Shift+1 / 2 / 3` | Launches the 1st/2nd/3rd most recent PageSet *(Pro)* |
| **Quick Search** | In the **PageSets** window, press `Cmd+K` and type a name | Fuzzy search + launch *(Pro)* |

> **Note:** *See 'Keyboard Shortcuts' above for Mac/Windows usage (CMD vs CTRL)*

---

## 5. Reload from File

The **Reload** icon (↺) on each library card re-reads your source file and updates the saved PageSet. It **does not launch** the PageSet—after reloading, **double-click the card** to launch.

**Use this when:** You’ve edited the `.txt` or `.json` file and want **PageSets** to pick up the changes.

### How it works

| Situation | What happens |
|---|---|
| First time you click Reload | A file picker opens—select the source file. PageSets saves permission for future reloads. |
| Same browser session | Reload happens silently (no picker, no prompts). |
| After a Chrome restart | Chrome may show **“Allow PageSets to read this file?”** Approve once, then reloads are silent again. |
| File moved or deleted | An error appears because the source file can’t be found. |
| Permission denied | PageSets keeps the last, most current version (nothing launches). |

### Typical flow after editing a file

1. Edit your **PageSets** compatible `.txt` or `.json` file in any text editor and save.
2. Open **PageSets** → click **↺** on the PageSet card.
3. Confirm the status message updates (for example: `✓ Refreshed · N tabs · double-click to launch`).
4. **Double-click** the card to launch using the updated content.

---

## 6. Saving PageSets

### Save the Current Window

Capture all open tabs in your current Chrome window and save them as a new PageSet file.

1. Open **PageSets** and click **Save Window**.
2. Enter a name for the PageSet.
3. Choose a format:
    - **JSON** *(Free)*
    - **TXT** *(Pro, default)*
4. Click **Download** — the file saves to your **Downloads** folder (or your browser’s configured download location).
5. The PageSet is also added to your **Recents** library automatically.

### File Format Options by Version

| Feature | Free | Pro |
|---|:---:|:---:|
| Save as JSON (.json) | ✅ | ✅ |
| Save as Plain Text (.txt) | ❌ | ✅ (default) |
| Save with directives (`@color`, `@title`, `@collapse`) | ❌ | ✅ |

> **Pro Tip:** *When you save as `.txt` in the **Pro** version, **PageSets** automatically includes useful directives like `@name`, `@color`, and `@title` based on your current tab group. Your file is ready to edit and relaunch.*

---

## 7. Managing Your Library

Your library shows your **3 most recent** PageSet's. *(Up to 50 in **Pro**)*
> **Pro Tip: *Using PageSets Pro, you can add up to 50 page sets.*

### Card actions

| Control | Action |
|:---:|---|
| **Double-Click Card** | Launch the PageSet |
| **↺ Reload** | Re-read the source file and update the saved PageSet |
| **🗑 Trash** | Remove from your library *(does not delete the source file)* |
| **✕ Close** | Close the PageSet’s active window (Pro) |
| **★ Star** | Mark as a favorite (pins it to the top) (Pro) |

### Favorites (Pro)

Starred PageSet's stay at the top of your library and rank higher in **Quick** *"Cmd+K"* **search results**. Favorites persist across Chrome restarts.

### Clear all recents

**"Clear Recents"** *will removes all cards from your library. Your files are not changed. You can re-import them anytime.*

---

## 8. Pro Features

**PageSets Pro** Unlocks the full feature set for power users.

| Feature | Free | Pro |
|---|---:|---:|
| Import TXT files | ✅ | ✅ |
| Import JSON files | ✅ | ✅ |
| Save as JSON | ✅ | ✅ |
| Chage Tab Group Color | ✅ | ✅ |
| Support for up to 50 recents | ❌ | ✅ |
| Save as Plain-Text | ❌ | ✅ |
| Import Multiple Files at Once | ❌ | ✅ |
| Support for local `file://` URLs | ❌ | ✅ |
| Chrome Window Naming (`@title`) *MacOS Only* | ❌ | ✅ |
| Launch Groups Collapsed (`@collapse`) | ❌ | ✅ |
| Close an Active PageSet Window | ❌ | ✅ |
| Close all PageSets | ❌ | ✅ |
| Check for Duplicates Tabs on Relaunch | ❌ | ✅ |
| Favorites Support| ❌ | ✅ |
| Quick Search 'Cmd+K' | ❌ | ✅ |
| Quick Launch Keyboard Shortcuts (1/2/3) | ❌ | ✅ |
| Auto Close “notification” Tabs | ❌ | ✅ |

### Activating Pro

1. Open **PageSets**, Click **✨ Upgrade to PageSets Pro** (or visit *`pagesets.co/upgrade`)*.
2. Complete your purchase. You’ll receive a license key via the email you provided at time of purchase.
3. Open **PageSets**, Click **Settings**, look for  **License**, Enter your **License Key**, then Click **Activate**.
4. On successfull upgrade activation, you should see the 'FREE" badge at the top of **PageSets** changes from **FREE** to **PRO**.

---

## 9. Platform Setup

### macOS

No additional setup is required for core PageSets features.

#### Chrome Window Naming (Pro)

Mac users can utilize the `@title` directive to set the Chrome Window Title using the **PageSets Pro** macOS application (**PageSets.app**). 
 - **To Enable Window Naming**

1. Download **PageSets.app** from **[pagesets.co/upgrade](https://pagesets.co/upgrade.html)**.
2. Move **PageSets.app** to your **Applications** folder.
3. From your **Applications** folder, Launch **PageSets.app**. If macOS requests it, open **System Settings, | Privacy & Security** and Click **Open Anyway.** It's possible, you may need to confirm this again.
4. Window Titles will now be applied automatically when you launch PageSet's that includes the `@title` directive in their configuration file.

> **Without PageSets.app**, Everything else will continue to work normally. **PageSets** will still apply the **Tab Group Names** and **Color.** Chrome Wwindow Titles just won’t change.

---

## Windows Setup Guide

The **PageSets** extension works fully on Windows Chrome with the following notes:

**What works on Windows:**
- All import, launch, save, and reload functionality ✅
- Tab group naming and color ✅
- All Pro features except window naming ❌
- Right-click context menu ✅
- All keyboard shortcuts ✅

**What is not available on Windows:**
- **Chrome Window Title Naming** — The `@title` directive and **PageSets.app** are macOS-only in the current release. 
Support for Windows is planned for a future version. Your `@title` directive will be saved in your configuration file but ignored at launch on Windows.

**Installation on Windows:**
1. Open Chrome on Windows
2. Visit the **[PageSets Chrome Web Store listing](https://chromewebstore.google.com/detail/pagesets/inmidfdnkfljfmnokogogpjnbfpelddf)** *(link)*
3. Click **Add to Chrome → Add extension**
4. Pin PageSets to your toolbar via the Extensions menu (puzzle-piece icon)
5. Use `Ctrl+Shift+L` to open PageSets via keyboard shortcut

> No additional installation is required for Windows.

---

## 10. Troubleshooting

### Pro activation issues

#### License key not accepted
- Make sure there are **no extra spaces** before or after the key when pasting.
- Keys are **case-sensitive** — paste from your confirmation email instead of retyping.
- Confirm you’re **online** — activation requires a one-time server check.

#### “Already activated” on a new device
- Pro licenses can be activated on multiple personal devices.
- If you reach the activation limit, contact **support@pagesets.co** and include your **order number**.

#### Activation worked, but the badge still shows **FREE**
1. Close and reopen the PageSets popup.
2. If it still shows **FREE**, go to **Settings / License / Revalidate**.
3. If the issue persists, remove and reinstall the extension. Your library is stored separately and should not be lost.

#### Purchased, but never received a key
- Check your spam/junk folder for the confirmation email from our **License Provider** *(Stripe/LemonSqueezy/PayPal)*.
- Contact **support@pagesets.co** and include your purchase receipt and your **order number**..

---

### “Start PageSets” 'Right Mouse Click' menu item is missing.

The **Start PageSets** right-click menu item is registered when the extension is first installed. If it’s missing:

1. Open `chrome://extensions` in a new browser tab.
2. Find **PageSets**, click **Remove**.
3. Reinstall **PageSets** from the Chrome Web Store.
4. The context menu item should appear after the fresh install.

> **IMPORTANT:** Clicking **'Reload'** on the extensions page does not re-register Chrome Menu Support. You need to remove and reinstall. This is required.

---

### PageSets Current Known Issues

#### Chrome 145 — Gray, Unnamed Tab Group Without Group Title

- **Affected versions:** Chrome 145.x (all builds)
- **Status:** Resolved in Chrome 146

Chrome 145 introduced what is refered to as a tab strip rewrite that affects how some extensions programmatically set tab group “pill” labels. In **PageSets**, the tab group **name** and **color** are still saved correctly, but on launch the pill may appear as a **unnamed with a gray background. Somes with a dot**.

##### Workaround

After launching a PageSet:

1. **Click the small gray background once** to expand the group.
2. **Click it again** to collapse it (or leave it expanded).

This forces Chrome’s UI to re-render the group, and the correct name and color should appear immediately.

##### Resolution

This is fixed in **Chrome 146**. Once you update to Chrome 146, no workaround is needed.

---

#### Minimum Chrome Version

PageSets requires **Chrome 122 or later**. Older versions don’t support the Session Storage API that **PageSets** relys on for certain Pro features (such as **Close** and **De-dupe**).

To update Chrome, go to **Chrome menu, Click Help, Click About Google Chrome**.

---

## 11. Reference

### Keyboard Shortcuts

**Mac vs Windows notation:**  
- **Mac** uses `Cmd` (⌘)  
- **Windows / Linux** uses `Ctrl`  
In the table below, shortcuts are written as **Mac / Windows**.

| Shortcut (Mac | Windows) | Action |
|:---:|:---:|---|
| `Cmd+Shift+L` | `Ctrl+Shift+L` | Open the **PageSets** |
| `Cmd+Shift+1` | `Ctrl+Shift+1` | Launch the most recent PageSet *(Pro)* |
| `Cmd+Shift+2` | `Ctrl+Shift+2` | Launch the 2nd most recent PageSet *(Pro)* |
| `Cmd+Shift+3` | `Ctrl+Shift+3` | Launch the 3rd most recent PageSet *(Pro)* |
| `Cmd+K` | `Ctrl+K` | Open Quick Search in **PageSets** *(Pro)* |
| `↑` | `↓` | Navigate Search Results *(Pro)* |
| `Enter` | `Enter` | Launch the selected result *(Pro)* |
| `Escape` | `Escape` | Close the Quick Search overlay |

> Shortcuts can be customized at `chrome://extensions/shortcuts`.

---

### Supported URL Schemes

PageSets supports the following URL types:

| Scheme | Free | Pro |
|---|---:|---:|
| `https://` | ✅ | ✅ |
| `http://` | ✅ | ✅ |
| `file://` | ❌ | ✅ |

---

### Limits

| Limit | Free | Pro |
|---|---:|---:|
| Max tabs per PageSet | 10 | 50 |
| Max files per import | 1 | Unlimited |
| Recent library size | 3 | 50 |

---

## 12. FAQ

### Can I use PageSets on more than one computer?
Yes. Install PageSets Pro on each computer and activate Pro using the same license key. Your source files live wherever you store them—use iCloud, Dropbox, Google Drive, or any sync service to keep them consistent across machines.

Note: Your **Recents** library is stored locally per **Chrome profile**, so it won’t automatically sync between computers.

### Does PageSets store or transmit my browsing data?
No. PageSets stores your PageSet configurations locally in Chrome’s extension storage. Your URLs and tab data do not leave your device.

The only external request is a **one-time license validation** during Pro activation.

### What happens to my library if I uninstall PageSets?
Your **Recents** library is stored in Chrome’s local extension storage, so it is cleared when you uninstall the extension.

Your `.txt` and `.json` source files on disk are unaffected—reinstall PageSets and re-import your files.

### Can I rename a PageSet?
Yes.

- For Plain Text (`.txt`): edit the `@name` directive in your `.txt` file.
- For JSON (`.json`): edit the `dashboard.name` field in your `.json` file.

Then click **↺ Reload** on the PageSet card to update it.

Note: Renaming may create a new entry in your library. If you see the old name still listed, you can remove that older card manually.

### Why does my tab group show as gray and unnamed?
You’re likely using **Chrome 145**. See **Known Issues → Chrome 145** above. The workaround is to click the gray tab-group pill once to force Chrome to re-render it.

### Can I have multiple PageSets open at the same time?
Yes. Each PageSet launches in its own dedicated Chrome window.

Pro users can close individual PageSets by clicking **✕** on a card, or use **Close All** to close ALL active PageSets window.

### The popup won’t open from the keyboard shortcut
Chrome can disable extension shortcuts if there’s a conflict. Go to `chrome://extensions/shortcuts`, find PageSets, and verify or reassign the shortcut.

---

## 13. Release Notes

### v1.2.0 — March 2026

- New Feature: **Right-click context menu:** Right-click any page and select **Start PageSets** to open the popup instantly.
- New Feature (User Request): **Reload from file:** The **↺ Reload** icon on each library card re-reads your source `.txt` or `.json` file and updates the saved PageSet—no re-import needed after editing.
- New Feature (User Request): **Double-click is the primary launch action:** Double-click any card to launch. This is now the default, recommended way to open PageSets from your library.
- Chrome Bug: (Workaround) **Chrome 146 confirmed:** Tab group name and color render correctly on Chrome 146, and the Chrome 145 workaround code has been removed.
Fixed: - `@color` directives with inline comments now parse correctly.

---

***PageSets 1.2.0 Created and Developed by LumiCore Software · [pagesets.co](https://pagesets.co) · support@pagesets.co*

*Copyright (c) 2025 LumiCore Software - All Rights Reserved*

---