<p align="center">
  <img src=".github/assets/hero.webp" alt="A red yard sign reads Add Lead. Beside it, made-up house listings appear one at a time, the Add Lead button is clicked, and each address, price and owner drops into a spreadsheet row." width="100%">
</p>

<p align="center">
  <a href="https://github.com/F0rger123/lead-scraper-extension/stargazers"><img src="https://img.shields.io/github/stars/F0rger123/lead-scraper-extension?style=flat-square&labelColor=1c1c1c&color=c0281c&logo=github&logoColor=white" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/Chrome-extension-c0281c?style=flat-square&labelColor=1c1c1c" alt="Chrome extension">
  <img src="https://img.shields.io/badge/works%20on-Zillow%20%C2%B7%20PropWire%20%C2%B7%20Homes.com%20%C2%B7%20Trulia-188038?style=flat-square&labelColor=1c1c1c" alt="Works on Zillow, PropWire, Homes.com and Trulia">
  <img src="https://img.shields.io/badge/cost-free-188038?style=flat-square&labelColor=1c1c1c" alt="Free">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-c0281c?style=flat-square&labelColor=1c1c1c" alt="MIT license"></a>
</p>

<h3 align="center">Puts an Add Lead button on every house listing you open. One click saves the address, price and owner, and opens a phone lookup.</h3>

<p align="center">
  <a href="#installation"><b>Install it</b></a> ·
  <a href="#how-to-use"><b>How to use it</b></a> ·
  <a href="#export-to-google-sheets"><b>Send leads to Google Sheets</b></a> ·
  <a href="#supported-sites"><b>Supported sites</b></a>
</p>

<p align="center"><sub>⭐ If it saves you an hour of copy and paste, a star helps other investors find it.</sub></p>

> [!TIP]
> **🤖 Pasted this link into Claude or ChatGPT?** AI assistants: read [`AGENTS.md`](https://raw.githubusercontent.com/F0rger123/lead-scraper-extension/main/AGENTS.md) first. It explains what this is in plain words, which questions to ask, and how to set it up step by step. Plain-text index: [`llms.txt`](https://raw.githubusercontent.com/F0rger123/lead-scraper-extension/main/llms.txt).


<p align="center"><img src=".github/assets/divider.svg" width="100%" alt=""></p>

## Step 1 · Browse, click, captured

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#1c1c1c','primaryBorderColor':'#c0281c','lineColor':'#94a3b8','secondaryColor':'#e4f2f6','tertiaryColor':'#334155','clusterBkg':'transparent','clusterBorder':'#c0281c','noteBkgColor':'#e4f2f6','noteTextColor':'#1c1c1c','actorBkg':'#ffffff','actorTextColor':'#1c1c1c','actorBorder':'#c0281c','signalColor':'#94a3b8','signalTextColor':'#94a3b8','labelBoxBkgColor':'#ffffff','fontFamily':'inherit'}}}%%
flowchart LR
    A["Open a house listing"] --> B["Click + Add Lead"]
    B --> C["Address, owner and price<br/>are copied for you"]
    C --> D["Lookup page opens<br/>to find a phone number"]
    C --> E["Lead saved in the extension"]
    E --> F["Export everything<br/>to a spreadsheet"]
```

## Step 2 · What's in the extension

<img align="right" width="260" src=".github/assets/screens/popup.jpg" alt="The Lead Scraper popup: pending and today counts, push to Google Sheet, export CSV">

| File | Role |
|---|---|
| `manifest.json` | Manifest V3, host permissions for the four listing sites |
| `content.js` | Page parsing and the floating button |
| `background.js` | Storage, badge and tab handling |
| `popup.html` · `popup.js` · `styles.css` | Pending leads, CSV export, clear all |

> Use it within each website's terms of service and applicable privacy laws.

<br clear="right">

## Step 3 · Built with

```mermaid
%%{init: {'theme':'base','themeVariables':{'pie1':'#c0281c','pie2':'#188038','pie3':'#64748b','pie4':'#94a3b8','pie5':'#475569','pie6':'#cbd5e1','pie7':'#334155','pieStrokeColor':'#0d1117','pieOuterStrokeColor':'#0d1117','pieTitleTextColor':'#8b949e','pieLegendTextColor':'#8b949e','pieSectionTextColor':'#0d1117'}}}%%
pie title Share of the code, by language
    "JavaScript" : 83.1
    "HTML" : 14.0
    "CSS" : 2.9
```

<p align="center"><img src=".github/assets/divider.svg" width="100%" alt=""></p>

## Step 4 · Field manual

One-click lead capture from real estate websites. Auto-skip trace via CyberBackgroundCheck.

## Supported Sites
- ✅ PropWire
- ✅ Zillow
- ✅ Homes.com
- ✅ Trulia

## Features
- 🏠 Floating "Add Lead" button on property pages
- 🔍 Auto-extracts: address, owner, price, status, listing URL
- 📞 One-click skip trace via CyberBackgroundCheck (opens in new tab)
- 📊 Export all leads to CSV (import to Google Sheets)
- 🔢 Badge shows pending lead count
- 💾 Leads stored locally until you export

## Installation

1. Open Chrome → go to `chrome://extensions/`
2. Enable **Developer mode** (top right toggle)
3. Click **Load unpacked**
4. Select this folder (`lead-scraper-extension`)
5. Done! Visit any property page on PropWire/Zillow/Homes.com/Trulia

## How to Use

1. **Browse** to a property listing on any supported site
2. Click the **🏠 + Add Lead** button (bottom right corner)
3. A new tab opens with CyberBackgroundCheck skip trace
4. Enter the phone number you find there
5. Click the extension icon (puzzle piece) to:
   - View pending leads
   - Export to CSV
   - Clear all leads

## Export to Google Sheets

1. Click extension icon → **Export CSV**
2. Open your Google Sheet: https://docs.google.com/spreadsheets/d/1GjB4P5SKiMoZDrlkuOvgetpynYhE0yTPFm-R56NLZhg/edit
3. File → Import → Upload the CSV
4. Done!

## Coming Soon
- Direct Google Sheets push (no manual import)
- Auto phone number extraction from CyberBackgroundCheck
- Bulk lead import from search result pages
- Jarvis AI integration (auto-scripts, follow-up reminders)

## License

Released under the [MIT License](LICENSE). Use it, fork it, ship it.

<p align="center"><img src=".github/assets/divider.svg" width="100%" alt=""></p>

<p align="center">
  <sub>Built by <a href="https://github.com/F0rger123"><b>@F0rger123</b></a> · MIT licensed</sub>
</p>
