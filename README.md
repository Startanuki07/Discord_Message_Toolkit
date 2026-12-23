# 📮 Message Toolkit for Discord Web Client

**A userscript that adds a message utility toolbar, an enhanced forwarding panel, cross-channel shortcuts, an expression collection manager, header utility controls, a server media gallery, a personal message manager, floating image windows, and more to the Discord web client.**

---

<details open>
  <summary><small style="color: #666;">Hide image</small></summary>
  <img src="https://greasyfork.s3.us-east-2.amazonaws.com/98fl32fpnvfmdtk5g5wnnoyxhblh" alt="Image">
</details>
<details>
  <summary><small style="color: #666;">Show image 👈🏻 </small></summary>
  <img src="https://greasyfork.s3.us-east-2.amazonaws.com/q2t9xn23vkjom40iexg2xu1yu1e1" alt="Image">
</details>

> 💡 **Overview**
> This script consists of **12 independent modules** that extend Discord's web client. The core is the **Message Utility Toolbar** — a per-message toolbar for copying text, downloading media, and converting social media URLs. Supplementary modules add forwarding shortcuts, a server media gallery, personal message management, and more. Each module can be individually enabled or disabled at any time via the **⚙️ Module Settings** panel.

---

## 🎛 UI Entry Points

| Icon | Module | Feature | Where It Appears |
|------|--------|---------|-----------------|
| ⠿ | Message Utility Toolbar | Per-message action toolbar | Top-right corner of any message on hover (or click, if configured) |
| ⚙️ | Module Settings | Toggle individual modules on/off | Inside the ⠿ toolbar — click the ⚙️ icon |
| 📋 | Forwarding Manager | Enhanced forward panel | Inside Discord's native Forward modal |
| 😀 | Expression Manager | Saved emoji/GIF/sticker collections | Inside the emoji/GIF picker panel |
| 🌀 | Wormhole Panel | Channel shortcut sidebar | Persistent panel in the Discord sidebar |
| 🖱️ | Anti-Hijack Toggle | Right-click menu restore | Discord top bar, next to the Inbox icon |
| 📄 | Conceal Name Toggle | Upload filename masking | Discord top bar, next to the Inbox icon |
| 🔗 | Webhook Manager | Send content to webhooks | Message toolbar menu |
| 🔍 | Duplicate URL Checker | Detects re-shared links | Banner above the chat input — appears automatically |
| 🔎 | Channel Scout | Full-text channel search | Floating **🔍** button near the chat input, or press **F2** |
| 🌫️ | Mute User Messages | Visually suppress messages | Right-click any message; manage panel via **Alt+B** |
| 📝 | My Posts Manager | Browse and delete your own messages | Discord top bar icon, or press **Alt+P** |
| 🖼 | Mosaic — Server Media Gallery | Scan and browse all channel media | Lightly tinted **🖼** button near the chat input |
| 🪟 | Floating Image Window | Keep images and videos on screen in movable windows | **🪟 Float This Image** in the ⠿ toolbar menu, a hover pin, or drag media out of a message |

> 💡 Each module operates independently. You do not need to enable all of them.

---

## 🚀 Core Features

### 🛠️ Message Utility Toolbar

Appears when you hover over (or click on) any Discord message.

- **Text Copying**: Copy the full message text, or insert it directly into the chat input box
  - Long-press the copy button (0.5s) to insert text into chat
  - Shift+Click to copy and insert simultaneously
- **Link Utilities**: Extract and copy tracker-free URLs, copy all links line-by-line, or format a link as a Markdown hyperlink
- **Hidden Format**: Wrap message content in spoiler tags for redaction
- **Media Downloader**: Download all images or videos attached to a message in one click
  - Right-click any media item to copy its source URL directly to clipboard
- **URL Converter**: Convert social media links into embed-friendly proxy formats to restore Discord's link previews
  - Twitter / X → vxtwitter, fixupx, fxtwitter, or cunnyx
  - Instagram → kkinstagram
  - Bilibili → FX Bilibili / VX Bilibili
  - Pixiv → phixiv / pixiv.cat
  - Use **Convert All (N)** to batch-process every link of the same type in a message

> ⚠️ **Third-Party URL Conversion Services Notice**
> This feature relies on external open-source proxy services (vxtwitter, kkinstagram, etc.) to embed social media content. These third-party services are **not operated or endorsed by this script's author**. Before using URL conversion:
> - Verify that you trust the target proxy service
> - Understand that the third party may log, inspect, or modify content passing through their service
> - Check the uptime and reliability of the service — if the proxy domain goes offline, converted links will break
> - Be aware that Discord users who click converted links will visit the third-party proxy URL, not the original social media site
>
> Use URL conversion responsibly and only with links you trust. If you have concerns about any proxy service, do not use that conversion option.

### 📋 Forwarding Manager

Accessible when opening Discord's native Forward panel.

- **Pinned Channels**: Save frequently used channels or users to a persistent quick-access bar at the top
- **Fuzzy Search**: Click the ⏎ icon to search using partial keywords or abbreviations, bypassing Discord's exact-match search
- **History Log**: Automatically tracks recently forwarded destinations for quick re-selection

### 🪟 Floating Image Window

Keep an image or video on screen while you scroll, reply, or switch channels. Each one becomes a small window that you can move, zoom, stack, and browse.

> ⚠️ **This module is off by default.** Enable it via the **⚙️ Module Settings** panel.

<details open>
  <summary><small style="color: #666;">Hide video</small></summary>

  <video
    src="https://files.catbox.moe/nq9a8l.mp4"
    controls
    width="800">
  </video>

</details>

**Three ways to float media:**

| Method | How to use | Works with | Default |
|---|---|---|---|
| Toolbar menu | Open the ⠿ toolbar on a message with an image and choose **🪟 Float This Image** (the first image, if there are several) | Images | Available once the module is on |
| Hover pin | Turn on the **✨** switch next to that menu entry, then hover a large image and click the pin in its bottom-right corner | Images | Off |
| Drag to pin | Turn on **Drag media out to float**, then drag an image or video out of a message | Images and videos | Off |

> 💡 The **✨** switch, the small **⚙️** settings button, and **🗑️ Close All** sit on the same row as **Float This Image**. Open the toolbar on an image message to reach them.

#### 📌 Drag to pin

<details open>
  <summary><small style="color: #666;">Hide video</small></summary>

  <video
    src="https://files.catbox.moe/96oshg.mp4"
    controls
    width="800">
  </video>

</details>

- **Drag it out**: Drag an image or video attached to or embedded in a message. The window follows your cursor and stays where you drop it
- **Larger by default**: Dragged-out windows open up to 500 px wide, compared with 200 px from the menu or hover pin
- **Video handoff**: A floating video picks up at the same position and volume. With **Play animated images** on, it plays in the floating window and the copy in chat pauses. Once a video has been played, its bottom control area cannot be used to start a drag
- **Normal drag**: Hold **Ctrl / ⌘ / Shift / Alt** to use the browser's usual drag and drop
- **Faded pin**: While drag to pin is on, the hover pin on attachments is faded but still clickable

#### Window controls

- **Move**: Drag the window
- **Zoom**: Scroll over a window to change its size, from 40 px up to 1200 px wide. Scroll zoom is not saved across reloads
- **Hover buttons**: Download, copy the image URL, open in a new tab, open the lightbox (images only), or close. They are hidden when a window is very small
- **Close**: Double-click an image window, or click **✕**. On videos, double-click is left to the video player, so use **✕**. **🗑️ Close All** removes every window at once
- **Stays put**: Windows remain open when you switch channels, and their positions and stacks are restored after a page reload (restored videos start muted). Up to 60 windows can be open

#### Stacking and lightbox

- **Stack**: Drag one image window over another to merge them, up to 5 per stack by default. Videos do not stack
- **Unstack**: Drag a card away, or scroll over it
- **Move a stack**: Drag the round handle at the stack's bottom-left corner
- **Stack buttons**: Hover over a stack to open the lightbox, download all images, or close the whole stack (no confirmation)
- **Lightbox**: Browse all floating images in a fanned card view. Click a card or use the arrow keys to switch, scroll to zoom, drag to pan when zoomed, and press Esc to exit. Each card can be copied, downloaded, opened in a new tab, or closed

#### Floating window settings

Open them with the small **⚙️** button next to **Float This Image**.

| Setting | What it does | Default |
|---|---|---|
| Throw with inertia | Windows glide after you let go and bounce off screen edges | Off |
| Drag media out to float | Enables drag to pin | Off |
| Play animated images | Plays animated images and floating videos; in a stack, only the top card animates | On |
| Rotation angle | Tilt between stacked cards (0–20°) | 7 |
| Offset distance | Spacing between stacked cards (0–40 px) | 14 |
| Max per stack | Cards allowed in one stack (2–10) | 5 |
| Reset to Default | Restores the three stacking values above | — |

### 🖼 Mosaic — Server Media Gallery

A dedicated media gallery panel for browsing all images and videos shared in a channel or server. Open it via the lightly tinted **🖼** button near the chat input.

- **Scan for media**: Click **Scan** to collect media from messages within a chosen time range — Last 1 day, 1 week, or 1 month. Results are saved locally and reused on subsequent visits until you rescan
- **Filter by type**: Switch between All, Images, Videos, and GIFs using the type selector
- **Scope**: Toggle between the current channel and the entire server using the scope selector
- **Browse grid**: Media is displayed in a scrollable mosaic grid. The layout adjusts automatically as you resize the panel
- **View and download**: Click any thumbnail to open a full-size lightbox viewer. Right-click to download the file or copy its source URL
- **Dock to edge**: Click the **⇤** button in the panel header to slide the panel to the nearest screen edge — only a thin indicator line remains visible. Hover over the indicator to expand the panel back; move away to retract it. Click **⇥** to undock and restore the panel to its previous position
- **Panel controls**: Drag the panel header or either side edge to reposition it. Drag the corner handle to resize. Press Esc or click **✕** to close

> ⚠️ **Scan coverage is subject to Discord's search limits.** A single scan retrieves up to approximately 5,000 messages. For busy servers or longer time ranges, some older media may not appear. Reducing the time range (e.g. Last 1 day) gives more complete results within the limit. YouTube and other external video links are excluded from the gallery, as they do not produce previewable media files.

### 🌀 Wormhole Shortcuts

<details open>
  <summary><small style="color: #666;">Hide image</small></summary>
  <img src="https://greasyfork.s3.us-east-2.amazonaws.com/xindj9tuu510cbcbta7co1o22grh" alt="Image">
</details>

A persistent shortcut panel in the Discord sidebar.

- **Channel Shortcuts**: Paste any Discord channel URL into the Wormhole panel (click ＋) to create one-click navigation shortcuts
- **Organization**: Right-click any Wormhole to rename, delete, set a custom icon, assign to a named group folder, or mark as VIP (auto-pinned to top). VIP entries in their original list position are visually dimmed so the pinned area stays in focus
- **Focus Mode**: Toggle the panel to icon-only compact view using the button at the top-right of the Wormhole panel
- **Send Message Overlay**: Right-click a Wormhole → **Send Message Here** to open a send overlay without navigating away
  - Supports pasting images directly via Ctrl+V
  - **Mode A (Navigate)**: Switches to the target channel, injects the text, then returns
  - **Mode B (Direct API)**: Sends via Discord API without page transition — requires opt-in token interception
- **History Badges**: Purple badges display recently visited channels; click to return instantly
- **Unread Count (Mode B only)**: When Mode B is enabled, you can optionally enable unread message count detection on individual Wormholes

### 😀 Expression Manager

Integrated into Discord's emoji/GIF picker.

- **Collections**: Organize emojis, stickers, and GIFs into custom named tabs
- **Target Mode**: Activate to save any GIF or sticker visible on screen with a single click

### 🖱️ Anti-Hijack — Right-Click Context Menu Restore

Two toggle buttons appear in the Discord top bar next to the Inbox icon. Both buttons support short-press and long-press.

By default, Discord intercepts all right-click events and replaces the browser's native context menu with its own. **Anti-Hijack** blocks this interception, restoring access to the browser's standard right-click menu on all page elements.

**How to use:**

- **Short-press** the 🖱️ button to toggle on/off for the current session (button turns green when active)
- **Long-press (0.5s)** to toggle and save as the default for all future sessions
- Hover to see multilingual status tooltip and the current saved default

This feature is off by default and must be manually enabled.

### 📄 Conceal Name — Upload Filename Masking

When uploading a file to Discord, the original filename is visible to all recipients. **Conceal Name** replaces the filename during upload with a randomly generated string while preserving the original file extension.

The file content is not altered — only the name visible to the recipient and stored on Discord's servers is replaced.

**How to use:**

- **Short-press** the 📄 button to toggle on/off for the current session (button turns green when active)
- **Long-press (0.5s)** to toggle and save as the default for all future sessions
- Hover to see multilingual status tooltip and the current saved default

This feature is off by default and must be manually enabled.

### 🔗 Webhook Manager

Send messages to Discord webhooks directly from the message toolbar.

- **Add Webhooks**: Click the 🔗 icon in the message toolbar to open the Webhook Manager panel
- **Save Multiple Webhooks**: Store unlimited webhook URLs with custom names for quick access
- **Test Webhooks**: Verify that a webhook is valid and accessible before using it
- **Send Message Content**: Send the current message text directly to any saved webhook with one click
- **Send URLs**: Extract and send all links from the current message to a webhook
- **Automatic Channel Detection**: The script automatically detects and stores the source guild and channel for each webhook, enabling one-click navigation back to the source channel after sending

All webhook URLs and metadata are stored locally in your browser. The script only makes requests to Discord's official API endpoints.

### 🔍 Duplicate URL Checker

Automatically checks whether a URL you paste into the chat input has already been shared in the current channel.

- When a duplicate is detected, a dismissible **banner appears above the chat input** showing where the link was previously shared
- **Two detection modes** are available depending on your setup:
  - **DOM mode** (default): Scans messages currently loaded in the view — no credentials required
  - **API mode**: Performs a broader search via Discord's API. Requires Wormhole Mode B to be enabled and the token to have been intercepted. Activates automatically when the conditions are met; all other users stay on DOM mode
- Paste detection fires in under 150 ms, so the banner appears almost immediately

### 🔎 Channel Scout

A full-text search panel for the current channel, opened via the **🔍** button.

- **Open the panel**: Click the floating **🔍** button near the chat input when the text box is focused, or press **F2** anywhere outside the input. Click it again, press Esc, or click outside to close
- **Real-time search**: Results update within 150 ms as you type, with the matched keyword highlighted in gold
- **Quick navigation**: Click any result to scroll directly to that message and briefly highlight it with a colored border
- **Saved search tags**: Save up to 5 frequently used search terms as quick-launch tabs — left-click to run, right-click to delete
- **Search history**: Click the clock button to see your recent searches; click any entry to re-run it. History is auto-saved after you type at least 2 characters
- **Paste shortcut**: Click the clipboard button to paste directly from your clipboard into the search field

> ⚠️ Channel Scout searches **only the messages currently loaded** in Discord's DOM. Messages not yet rendered (further back in history) will not appear in results.

### 🌫️ Mute User Messages

Visually suppress messages from specific users without blocking them — useful for reducing noise in busy channels.

<details open>
  <summary><small style="color: #666;">Hide image</small></summary>
  <img src="https://greasyfork.s3.us-east-2.amazonaws.com/5bpzh6k3k806tz7csllpoja2jtj4" alt="Image">
</details>

<details open>
  <summary><small style="color: #666;">Hide image</small></summary>
  <img src="https://greasyfork.s3.us-east-2.amazonaws.com/gvqrcylt8viywo6lkr1q0p1je7vb" alt="Image">
</details>

- **Mute**: Right-click any message → **🌫️ Mute: {username}**. A style picker appears with six visual options
- **Unmute**: Right-click a muted user's message → **Unmute: {username}**, or open the management panel with **Alt+B** and click the unmute button next to their name. Changes take effect immediately on screen
- **Temporary mute**: In the style picker, enable the timer option to automatically unmute after a set duration

**Visual styles:**

| Badge | Style | What it looks like |
| --- | --- | --- |
| 🌫 | Dim | The message fades to very low opacity with reduced saturation. Hovering over the avatar and name for about 1.3 seconds temporarily reveals the message. |
| 👻 | Ghost | Message body and attachments are hidden; only a small avatar remains. |
| ━ | Collapse | The entire row is compressed to a thin separator line labeled "muted · click to expand". Click to expand. |
| 〰 | Fog Strip | A soft horizontal band replaces the message row. |
| ▬ | Redacted | The message content is replaced by a shimmering redacted bar. |
| ▎ | Sidebar | Only a thin colored accent bar remains; the message content is hidden. |

### 📝 My Posts Manager

Browse, search, and batch-delete your own messages across Discord — with daily rate-limit controls to protect your account.

> ⚠️ **This module is off by default.** Enable it via the **⚙️ Module Settings** panel. A security notice about credential access will appear when you enable it for the first time.

- **Open the panel**: Click the 📝 icon injected into the Discord top bar, or press **Alt+P**
- **Browse tab**: View your own messages in the current channel, thread, or server scope. Switch between list view and grid view (media-focused). Filter by message type — text, replies, slash commands, and others
- **Search**: Filter displayed messages by keyword directly in the panel
- **Favorites**: Mark messages as favorites to protect them from batch deletion. Favorited messages are skipped when a delete task runs
- **Single delete with Undo**: Delete a message directly from the panel; a 5-second undo window appears before the deletion is permanent
- **Batch delete tasks**: Select multiple messages in the Browse tab, then create a delete task. Tasks run in the background with built-in delays to stay within Discord's rate limits
- **Daily quota control**: Set a daily deletion limit — Conservative (20/day), Balanced (50/day, default), Aggressive (100/day), or a custom value. The quota resets each day and pauses tasks automatically when the limit is reached
- **Task management**: View active and completed tasks in the Tasks tab. Pause, resume, or cancel any task at any time

---

## 🧪 Experimental Features & Known Limitations

- **Wormhole Mode A**: Sending via Mode A causes a brief visible page transition to the target channel before returning
- **Mosaic — Scan Coverage**: Discord's search API limits each scan to approximately 5,000 messages. On busy servers or with longer time ranges selected, scans may stop before reaching the oldest content. Using a shorter time range improves completeness
- **Channel Scout**: Only searches messages currently loaded in Discord's DOM — messages that haven't been rendered yet are not reachable
- **Floating Image Window**: Videos can only be floated with drag to pin, do not stack, and do not appear in the lightbox. Videos served from temporary `blob:` URLs cannot be floated. Restored windows reload media from its original link, so they may fail to load once that link expires
- **Mute User Messages**: Author identification depends on Discord's current DOM structure. Discord UI updates may temporarily break detection until the script is patched
- **My Posts Manager**: Search results depend on Discord's own Search API and are subject to its availability and rate limits. The module reads your session token from browser storage — only enable this on devices you trust
- **Third-Party URL Proxies**: URL conversion features depend on external open-source services (vxtwitter, kkinstagram, fxtwitter, phixiv, etc.). These services are independent from this script and not endorsed by its author. Availability depends on the uptime of those domains. Converted links direct users to third-party proxy services, which may inspect or log traffic. Do not use these conversions if you do not trust the respective proxy services. If a proxy service goes offline, previously converted links will break
- **Discord UI Compatibility**: This script injects UI elements into Discord's web client. Discord updates may temporarily break injected features until the script is updated

---

## ⚙️ Settings & Module Control

### ⚙️ Module Toggle Panel

The script's twelve modules can be enabled or disabled individually without reinstalling. Access the panel by opening the **⠿ Message Utility Toolbar** on any message and clicking the **⚙️** icon. If the toolbar itself fails to load, a small **⚙️ rescue button** appears in the bottom-right corner of Discord as a fallback.

| Module | Default State |
|---|---|
| ⠿ Message Utility Toolbar | On |
| 📋 Forwarding Manager | On |
| 😀 Expression Manager | On |
| 📌 Header Mods (Anti-Hijack + Conceal Name) | On |
| 🌀 Wormhole Shortcuts | **Off** |
| 🔗 Webhook Manager | Off |
| 🔍 Duplicate URL Checker | **Off** |
| 🔎 Channel Scout | **Off** |
| 🌫️ Mute User Messages | **Off** |
| 📝 My Posts Manager | Off |
| 🖼 Mosaic — Server Media Gallery | Off |
| 🪟 Floating Image Window | Off |

> 💡 Default states apply to **new installations only**. If you have previously used this script, your existing per-module settings are preserved and are not affected by default state changes between versions.

The **Message Utility Toolbar** is the primary feature. The remaining modules are bonus additions that may not work reliably in all environments and depend on Discord's internal UI structure. Any problematic module can be disabled here without affecting the others.

### ⚙️ Additional Configuration Options

- **Toolbar Behavior**: Switch the Message Utility toolbar trigger between **Hover** and **Click** modes
- **Menu Layout**: Toggle between Flat and Grouped menu styles
- **Custom String Panel**: Save reusable text snippets — Click to copy, long-press to insert into chat box, Shift+Click to delete
- **Settings Backup**: Export all script settings (pinned channels, Wormholes, collections) as JSON string via **Export Settings**, and restore on any device via **Import Settings**
- **Language Switching**: Switch script UI language using the 🌐 icon — Supported: English, Traditional Chinese, Simplified Chinese, Japanese, Korean

---

## 🔐 Security & Privacy Notice

> ⚠️ **This script includes opt-in features that access your Discord session credentials.**

| Data Type | Purpose | Storage | Transmitted To |
|---|---|---|---|
| Discord Auth Token (Wormhole Mode B) | Authenticate direct API requests for sending messages without page navigation | Volatile memory (RAM) only — cleared on page close or refresh | `discord.com` official API endpoints only |
| Discord Auth Token + User ID (My Posts Manager) | Query and delete your own messages via Discord's Search and Delete APIs | Volatile memory (RAM) only — cleared on page close or refresh | `discord.com` official API endpoints only |

**This script does not collect, share, or transmit your credentials to any external server.**

> 💡 **Both features are opt-in only — no action means no risk.**
>
> **Wormhole Mode B**: Token access is triggered exclusively when you manually enable Mode B by long-pressing the ＋ button for 1 second and confirming the consent prompt. All other Wormhole features operate without any credential access.
>
> **My Posts Manager**: The module reads your session token from browser storage when you open the panel. A security notice appears the first time you enable this module. Only enable it on devices you trust.
>
> All other features — including Mode A sending, message copying, URL conversion, media downloading, forwarding, expression management, Anti-Hijack, Conceal Name, Channel Scout, Duplicate URL Checker, Mute User Messages, Mosaic, and Floating Image Window — operate entirely without any credential access.
> Reviewing the source code before enabling either feature is recommended.
>
> ⚠️ **Terms of Service Notice**: Using a personal user token to make automated API requests is classified as "self-botting" under Discord's Terms of Service. This carries risk of account flagging or suspension. Users who enable Wormhole Mode B or My Posts Manager do so at their own discretion and accept full responsibility for any consequences.

---

- This userscript is primarily maintained on Greasy Fork.
- Built with AI assistance by a hobbyist developer. Bug fixes and updates may not be immediate.
- Feedback is welcome. Responses may be assisted by translation tools if needed.