# To-do: voice service report app

Status: **planning only**. Nothing here is built. Build the first version only when the full picture is agreed.

## The idea

Dictate a service report in Hebrew while driving. The app fills in the report, reads it back, and saves the PDF and JSON when told to.

## Structure

1. **Speak:** the app listens (headset button or shortcut to start, screen can be off).
2. **Speech to text:** Android turns the Hebrew speech into text.
3. **Text to fields:** the Claude API (Haiku) sorts the text into the report fields and handles corrections.
4. **Match:** customer, instrument type and serial number are matched against the Google Sheet.
5. **Ask:** the app asks about anything missing or unclear.
6. **Read back:** the app reads the report aloud.
7. **"Save":** only now does it take the next report number from the Google Apps Script.
8. **Files:** the existing report code makes the PDF and JSON, saved on the phone. Never in GitHub.

## Agreed so far

- [ ] Android APK that holds the existing HTML app; form, PDF layout and signatures stay as they are
- [ ] Native parts added around it: microphone, background listening, reading aloud, saving files
- [ ] Dictate to the app itself; no Claude Code or Claude Duet needed for daily use
- [ ] Start with the Haiku model; use a bigger one only if tests show it is needed
- [ ] API key never in the code, the APK or GitHub
- [ ] Customer and instrument database in Google Sheets
- [ ] Move settings and saved customer names once, with the settings export below

## Customer and instrument database (Google Sheet)

- [ ] **Customers** tab: one row per customer, with contact person, email address, WhatsApp number and how they get reports
- [ ] **Instruments** tab: one row per instrument: customer, type, manufacturer, serial number
- [ ] Linked lists: customer filters the instrument types, type filters the serial numbers
- [ ] Only one match left: fill it in automatically. Several left: ask which one
- [ ] New customer, type or serial number: ask "New, add it?", then the script adds it
- [ ] Existing rows stay as they are; no duplicates
- [ ] Extend the Apps Script to read and add these rows, and to check the login on every request
- [ ] Keep a copy of the lists on the phone for when there is no signal

## Settings

First step, in the current HTML app, before the APK:

- [ ] **Export settings** button: saves one settings file (JSON) on the phone
- [ ] **Import settings** button: loads that file, here or in the new app
- [ ] In the file: dark mode, PDF direction, save mode, photo quality, signature colour and thickness, saved signatures, mail recipients, customer names, Google Sheet address
- [ ] Not in the file: login password and API key. Enter these again in the new app
- [ ] The save folder has to be chosen again in the new app
- [ ] Never put the settings file in GitHub

New settings for the voice app:

- [ ] API key field, if the key is kept on the phone
- [ ] Voice: language, reading aloud on/off
- [ ] Refresh the customer and instrument lists
- [ ] Default sending app: Outlook, can be changed (for example to Gmail)
- [ ] Which other sending apps to show as buttons: Gmail, WhatsApp

## Extra ideas

- [ ] **Report templates:** common jobs fill in the standard text and parts, so only the differences are dictated
- [ ] **Service history:** choosing an instrument shows its last visit and what was done (needs each saved report logged in the Sheet)
  - A "Last visits" box under the serial number: date, report number, short summary
  - Tap a line to open the old report, read-only, from its JSON file
  - "Copy from this report" button to start a new report with the same work and parts
- [ ] **Working hours from the clock:** say "start" and "finish" on site and the hours fill in
  - Forgotten: say the time instead ("I started at nine"). Times can still be changed by hand
  - The start time is saved straight away, so closing the app does not lose it
  - Travel the same way: "leaving now" and "arrived"
- [ ] **Offline mode:** without signal, keep the dictation and report on the phone, then finish when back online (needs a way to handle the report number)
  - Several reports can wait on the phone, with no fixed limit (photos take the most space)
  - Each waiting report is a draft without a number. Back online, they take their numbers in order
  - Then the app makes the final PDF and JSON and updates the Sheet
  - Claude needs internet: offline, fill in field by field or keep the dictation for later
  - Show clearly which reports are still waiting
  - Client needs the PDF on the spot without signal: rare, so no special solution in the first version. The client signs on the phone and gets the PDF once it has a number
- [ ] **Sending the report by email, with Outlook:** once it is signed and has its number, Outlook opens with the recipients, subject and PDF filled in, and the user taps send
  - Not sent in the background
  - The office is always a recipient
  - Most customers get the report too: the Customers tab says how: email, WhatsApp, both or none
  - Extra people are suggested by instrument type (a setting: type -> people)
  - Before Outlook opens, the user can add or remove people for this report, by tap or by voice
  - Email text: before Outlook opens, the app asks "anything to add?" and puts the dictated text in the email
  - Email addresses are kept in the app settings or the Sheet, never in GitHub
- [ ] **Send screen:** one main button for the default app (Outlook), and "Also send with" buttons for Gmail and WhatsApp
  - The same report can be sent more than once, with different apps
  - A customer marked as WhatsApp in the Customers tab gets the WhatsApp button suggested
- [ ] **Sending by WhatsApp:** for customers who get it that way, WhatsApp opens with the PDF attached, and the user checks the chat and taps send
  - To check: can the app open the right customer's chat with the PDF attached, or must the user pick the chat?

## Later, low priority

- [ ] **Service reminders:** the Sheet flags instruments due for service. This is the office's responsibility, so only a nice extra for the future
- [ ] **Voice photo notes:** say "photo", take the picture, then speak a short caption that becomes the photo's name

## Files on the phone

- [ ] Keep using the existing PDF and JSON folders, visible in the file manager (not a hidden app folder)
- [ ] Choose the folders once; after that the app saves and reads without asking. Test this on the real phone in the first version
- [ ] Old reports open from the phone first, so it works without signal

## Open questions

- [ ] Is Hebrew speech recognition good enough? Hardest: customer names, serial and part numbers, English words inside Hebrew
- [ ] Where to keep the API key: app settings on the phone, or Apps Script properties?
- [ ] Speak freely (needs Claude), or field by field (simple rules, no API cost)?
- [ ] Offline: does speech to text in Hebrew work without internet on this phone?
- [ ] Which extra ideas go into the first version, and which later?
- [ ] Client signature: sign on the phone at the site, before or after dictating?
- [ ] Should the PDF and JSON also be copied to Google Drive?
- [ ] Changing an old report by voice: how to choose which one?
- [ ] Does anyone else use the app, or need an iPhone version?
- [ ] Email: one email to the customer and office together, or two separate ones (so notes for the office stay internal)?

## First version and test

- [ ] Agree the full structure
- [ ] Add settings export and import to the current app
- [ ] Try Hebrew dictation with a few sample reports
- [ ] Build the first APK
- [ ] Test with dummy reports that use no real report number
- [ ] Compare the PDF with one from the current app
- [ ] Test hands-free while parked, before using it on the road
