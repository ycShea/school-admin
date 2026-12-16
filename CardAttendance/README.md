🔗 **[Spreadsheet](https://docs.google.com/spreadsheets/d/1TwiC64KaG0Zk7HPsonFx9CaIN3QYcMGnbgeGgsQmzN8/edit?gid=205884407#gid=205884407)** | **[Web App](https://script.google.com/a/macros/hkugac.edu.hk/s/AKfycbwdsC5cZx5G9pt8D7aKB_vVOK3kSU4tIV3ycOS9p9FxDGejwAjyZiubpd3CVGWw2vcp/exec)**

# Card Attendance System

Students tap a card at the door. The screen shows their name, class and photo, and the tap is recorded in a Google Sheet as **Present** or **Late**. All times are **Hong Kong time**. It runs entirely inside the school's Google account: a Google Sheet plus an Apps Script web app. There are **no triggers** and nothing to set up beyond deploying it.

## How it works

1. The card reader types the card number (like a keyboard) into the door page and presses Enter.
2. The script looks up: **CardID → UserLogin → Student ID → name, class, photo**.
3. The first tap of the day is **Present** (at or before the cutoff time) or **Late** (after it).
4. The result stays on screen until the next tap, with a beep and a colour: green, amber, blue, or red.
5. The tap is written to the **Attendance Log** about 1 to 2 seconds later.

## Files

| File | Purpose |
|---|---|
| `Code.gs` | Server side: lookup, late rule, log writing |
| `Index.html` | The door page (screen, beep, photo, offline queue) |
| `appsscript.json` | Time zone `Asia/Hong_Kong`, web app runs as the owner, school domain only |

## Spreadsheet sheets

Header rows are in **row 2** of `Card Number` and `Student list`.

| Sheet | What it holds |
|---|---|
| **Card Number** | `UserLogin` (student number, sxxxxxx, any case) and `CardID`. One student can have several cards (for example a replacement). One card must belong to one student only. |
| **Student list** | `Student ID` (two columns with this name are fine, either may match), `Class`, `Class no`, `Eng Name` (or `Stud_Eng_Name`), `Chin_Name`, `House`. |
| **Setting** | `B1` cutoff time, for example `08:00`. `B2` link to the Google Drive photo folder. `B3` seconds a result stays on screen (default 30, from 3 to 600). |
| **Attendance Log** | Created automatically. See below. |

### Attendance Log columns

`A` Timestamp, `B` Date, `C` Time (B and C are plain text), `D` UserLogin, `E` Class, `F` Class No, `G` Eng Name, `H` Chin Name, `I` Card, `J` Status, `K` Location, `L` Waive.

Status values: `Present`, `Late`, `Late (waived)`, `UNKNOWN CARD`, `UNKNOWN STUDENT`.

- Only the **first tap of each day** is logged for a student. Later taps show "Already checked in at HH:mm" and add no row.
- Unknown cards are logged every time, so you can see who is using an unregistered card.
- The script adds 500 empty rows (with tick boxes) whenever fewer than 500 are left.

## Waiving a late record

Tick the **Waive** box in column L next to a **Late** record. Its status changes to `Late (waived)`. Untick to undo it. Only late records can be waived. This works for any teacher who can edit the sheet, and Google's version history shows who changed it.

## Photos

Put photos in one Drive folder and paste its link in `Setting!B2`. Name each file by student number: `S123456.jpg` (`.jpeg` and `.png` also work; case doesn't matter). Share the folder with the school domain. The photo list refreshes about once an hour, and the photo loads after the name appears.

## Deploy (once)

1. Open the spreadsheet, then **Extensions → Apps Script**.
2. Paste `Code.gs` into the code file. Add an HTML file named `Index` and paste `Index.html`.
3. In Project Settings, tick **Show "appsscript.json"**, and paste that file.
4. **Deploy → New deployment → Web app**. Execute as **Me**, access **Anyone in your school domain**. Authorize when asked.
5. Copy the web app URL. Add `?loc=Main%20Gate` to name the reader's location, for example `…/exec?loc=Main%20Gate`.

**Updating later:** edit the code, save, then **Deploy → Manage deployments → Edit → New version**. The URL stays the same. Do not create triggers. If old ones exist (`clearWaivers`, `refreshCache`, `refreshPhotos`, `minuteJob`), delete them on the Triggers page.

## Door PC

- **Reader:** test it first in Notepad. A tap should type the number and press Enter.
- **Kiosk shortcut:** use a Chrome shortcut whose Target is:

```
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --kiosk --autoplay-policy=no-user-gesture-required --user-data-dir="C:\KioskProfile" "https://script.google.com/a/macros/hkugac.edu.hk/s/AKfycbwdsC5cZx5G9pt8D7aKB_vVOK3kSU4tIV3ycOS9p9FxDGejwAjyZiubpd3CVGWw2vcp/exec?loc=Main%20Gate"
```

**What each part means**

| Part | Meaning | Can it be left out? |
|---|---|---|
| `"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"` | Starts Chrome. Your path may differ (for example `Program Files` without `(x86)`). Keep whatever your Chrome shortcut already has. | **No** |
| `--kiosk` | Full screen with no address bar or tabs. Exit with Alt + F4. | **Yes**, but then the page opens in a normal window. Fine for testing, not for the door. |
| `--autoplay-policy=no-user-gesture-required` | Lets the beep play from the very first tap. | **Yes.** The first tap after a restart may then be silent. |
| `--user-data-dir="C:\KioskProfile"` | Uses a separate Chrome profile in that folder, so the kiosk is kept apart from normal Chrome. Sign in to the school account once, and it is remembered. | **Yes**, but then close all Chrome windows first. If Chrome is already running, it may ignore `--kiosk`. |
| `"https://script.google.com/…/exec?loc=Main%20Gate"` | The attendance web app. Always keep the quotation marks. | **No** (the part before `?`) |
| `?loc=Main%20Gate` | The reader's location, saved in the **Location** column (K) of the log. `%20` means a space. | **Yes.** If left out, the location is recorded as "Main Gate". Use a different name for each reader, for example `?loc=Gym`. |

The options must come **before** the web address.

- **Start on boot:** put the shortcut in the folder opened by `Win + R` → `shell:startup`.
- **Sign-in:** the door PC must be signed in to a school Google account.
- **Power:** turn off sleep, screen lock, and update notifications. A wired network cable is more reliable than Wi-Fi.
- **Exit:** press **Alt + F4**. Press **Ctrl + Shift + H** to show or hide the exit message.
- **Before using kiosk mode:** close all Chrome windows first, or the shortcut opens a normal window.

## Screen colours

| Colour | Meaning |
|---|---|
| Green | Present, or Late (waived) |
| Amber | Late |
| Blue | Already checked in today |
| Red | Card or student not recognised, or a system error |
| Red "NOT READY" | The page lost focus. Click anywhere on the screen. |

## What runs in the background

There are no triggers. While a door page is open, it contacts the server every minute to keep it awake, reload the cutoff time and hold time, and refresh card and student data (every 5 minutes) and the photo list (every hour). After each result, the page also asks the server to write the waiting taps to the log.

## Troubleshooting

| Problem | What to check |
|---|---|
| "Card not recognised" | Compare the number typed in Notepad with `CardID`. Check that the card is in the **Card Number** sheet. |
| "Student ID … not in student list" | `UserLogin` has no match in either `Student ID` column. |
| Red "Log not saved yet, retrying…" | The page retries every 10 seconds and loses nothing. The error text beside it shows the reason. Check **Executions** in Apps Script. |
| Changes to the sheets do not show | Cutoff and hold time update within about 1 minute. Cards and students update within about 5 minutes. |
| No beep on the first tap | Add `--autoplay-policy=no-user-gesture-required` to the shortcut. |
| Photo missing | The file name must match the student number. The folder must be shared with the school domain. Wait up to an hour. |
| "Already checked in" after deleting log rows | The script checks the real log, so this only happens if the student is still in today's log. |

## Good to know

- **Offline:** if the internet drops, taps are saved in the browser and sent later. The page must already be open. Names and photos are not shown offline.
- **Waiting taps:** between a tap and its log write, the tap sits in Google's temporary cache for 1 to 2 seconds. Google can clear that cache at any time, so this window is very small but not zero.
- **Speed:** each tap makes a round trip to Google, which takes roughly 1 second. The first tap after a quiet period can take several seconds.
- **Privacy:** the web app is limited to the school domain. Keep the spreadsheet shared with administrators only, and give teachers the log, not the card list.
