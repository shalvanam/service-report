# To-do: voice service report app

**Status: planning only.** Nothing here is built. The first version gets built when the full picture is agreed.

**In one line:** dictate a service report in Hebrew, hear it read back, say "save", and the PDF and JSON are made and ready to send.

- [How it works](#how-it-works)
- [Decided](#decided)
- [Open questions](#open-questions)
- [Step 0: Hebrew dictation check](#step-0-hebrew-dictation-check)
- [Step 1: settings export in the current app](#step-1-settings-export-in-the-current-app)
- [Step 2: Google Sheet and script](#step-2-google-sheet-and-script)
- [Step 3: the Android app](#step-3-the-android-app)
- [Step 4: dictation](#step-4-dictation)
- [Step 5: saving and offline](#step-5-saving-and-offline)
- [Step 6: sending](#step-6-sending)
- [Step 7: test the first version](#step-7-test-the-first-version)
- [After the first version](#after-the-first-version)
- [Low priority](#low-priority)

## How it works

1. **Start:** headset button or shortcut. The screen can be off.
2. **Speak:** Android turns the Hebrew speech into text.
3. **Sort:** Claude (Haiku) puts the text into the report fields and handles corrections.
4. **Match:** customer, instrument type and serial number are matched to the Google Sheet.
5. **Ask:** the app asks about anything missing or unclear.
6. **Read back:** the app reads the report aloud.
7. **Sign:** the client signs on the phone, as today.
8. **"Save":** only now does the report take its number from the Google Sheet script.
9. **Files:** the app makes the PDF and JSON and saves them on the phone.
10. **Send:** Outlook opens with everything filled in, and the user taps send.

## Decided

- An Android app (APK) that holds the existing HTML app. Form, PDF layout and signatures stay as they are
- Dictate to the app itself. Claude Code and Claude Duet are not needed for daily use
- Speak freely, in any order. Claude Haiku sorts it; a bigger model only if tests show it is needed
- Customers and instruments live in a Google Sheet
- PDF and JSON stay in the folders used today, visible in the file manager
- Outlook is the default sending app, and nothing is sent without a tap
- No API key, password, email address or customer data in GitHub (this repository is public)
- One user for now, on Android
- The client normally signs after the report is dictated: dictate, check, client signs, save

## Open questions

Needed before building:

- [ ] Is Hebrew speech recognition good enough? (Step 0 answers this)
- [ ] API key: in the app settings on the phone (preferred so far) or in the Apps Script?

Can wait:

- [ ] Email: one email to customer and office together, or two, so notes for the office stay internal?
- [ ] Changing an old report by voice: choose it by number, or by customer and date?
- [ ] Changing a report that is already signed: keep the signature, or sign again?
- [ ] Copy the PDF and JSON to Google Drive as a backup?

## Step 0: Hebrew dictation check

Do this first, because everything depends on it.

- [ ] Dictate 3 to 5 made-up reports in Hebrew on the real phone
- [ ] Include the hard parts: customer names, serial numbers, part numbers, English words inside Hebrew
- [ ] Try it in a quiet room, in a parked car with the engine on, and with the headset or car microphone
- [ ] Try it without internet
- [ ] Note what goes wrong, and whether matching to the customer list would fix it

**Done when:** most text is right, and the mistakes are ones the app can catch or ask about.

## Step 1: settings export in the current app

Useful straight away as a backup, and needed for the move to the new app.

- [ ] **Export settings** button: saves one JSON file on the phone
- [ ] **Import settings** button: loads that file, in the current app or the new one
- [ ] Included: dark mode, PDF direction, save mode, photo quality, signature colour and thickness, saved signatures, mail recipients, customer names, Google Sheet address
- [ ] Left out: login password and API key (typed once in the new app)
- [ ] Chosen again in the new app: the save folders

**Done when:** a file exported from the current app restores everything after the data is cleared.

## Step 2: Google Sheet and script

**Customers tab**, one row per customer:

- [ ] Customer name
- [ ] Contact person
- [ ] Email address
- [ ] WhatsApp number
- [ ] How they get reports: email, WhatsApp, both or none

**Instruments tab**, one row per instrument:

- [ ] Customer
- [ ] Instrument type
- [ ] Manufacturer
- [ ] Serial number

**Script:**

- [ ] Keep the report counter working exactly as today
- [ ] Read the customers and instruments
- [ ] Add a new customer or instrument. Existing rows stay as they are, no duplicates
- [ ] Check the login on every request
- [ ] Test on a copy of the Sheet first, never on the real counter

**Filling it:**

- [ ] Bring in the customer names saved on the phone (names only; the app does not save the rest today)
- [ ] Add instrument types, manufacturers and serial numbers, by hand or read from old JSON reports

## Step 3: the Android app

- [ ] Put the existing HTML app inside an Android app
- [ ] Include the PDF tools and the font in the app. Today they load from the internet, so they would fail offline
- [ ] Choose the PDF and JSON folders once; after that, save and read without asking
- [ ] Import the settings file from step 1
- [ ] Keep unfinished reports when the app closes or the phone restarts

**Drop-down lists:**

- [ ] Customer filters the instrument types
- [ ] Instrument type filters the serial numbers
- [ ] One match left: filled in automatically. Several left: the app asks which one
- [ ] New customer, type or serial number: ask "New, add it?" before adding
- [ ] Keep a copy of the lists on the phone for when there is no signal

**New settings:**

- [ ] API key (if kept on the phone)
- [ ] Reading aloud on/off
- [ ] Refresh the customer and instrument lists
- [ ] Default sending app: Outlook, can be changed
- [ ] "Also send with" buttons to show: Gmail, WhatsApp
- [ ] Extra recipients for each instrument type

## Step 4: dictation

- [ ] Start with a headset button or shortcut, with the screen off
- [ ] Show a notification while the app is listening
- [ ] Understand free speech in any order
- [ ] Handle corrections, such as "no, make it three hours"
- [ ] Match names and serial numbers to the lists, and ask when unsure
- [ ] Never guess a serial number, part number or hours: ask
- [ ] Ask for the fields the app needs before saving: customer, contact, date, instrument type, technician, start time and end time
- [ ] Read the report back, then wait for "save"
- [ ] Voice commands: save, change, read again, cancel

**Working hours from the clock:**

- [ ] "Start work" and "finish work" fill in the times
- [ ] Forgotten: "I started at nine"
- [ ] Travel: "leaving now" and "arrived"
- [ ] The start time is saved straight away
- [ ] Times can still be changed by hand
- [ ] One open report per customer, so two visits in a day don't mix

## Step 5: saving and offline

- [ ] Take the report number only at "save", so a cancelled dictation does not use one up
- [ ] If saving fails and is tried again, keep the same number
- [ ] Make the PDF and JSON with the existing report code
- [ ] Changing an old report: open its JSON, keep its number, save again
- [ ] Fix: total work hours stay blank when a report is loaded from JSON

**Signature:**

- [ ] After the read-back, show the report and the signature box to the client
- [ ] Report dictated after leaving the site: allow "save without signature", or keep it as a draft until the client signs
- [ ] Before saving, say so if the client's signature is missing

**Without signal:**

- [ ] Keep the dictation or report on the phone as a draft
- [ ] Any number of drafts can wait
- [ ] Back online, drafts take their numbers in order, and then the PDF and JSON are made
- [ ] Show clearly which reports are still waiting
- [ ] Client needs the PDF on the spot: rare, so they get it once the report has a number

## Step 6: sending

- [ ] Main button: the default app (Outlook)
- [ ] "Also send with": Gmail and WhatsApp. The same report can be sent more than once
- [ ] Ask "anything to add?" and put the dictated text in the email
- [ ] Fill in recipients, subject, text and PDF; the user checks and taps send

**Who gets it:**

- [ ] The office, always
- [ ] The customer, as set in the Customers tab
- [ ] Extra people, suggested by instrument type
- [ ] The user can add or remove anyone for each report, by tap or by voice

**WhatsApp:**

- [ ] Suggest it for customers marked as WhatsApp
- [ ] Attach the PDF
- [ ] Check: can the app open the right customer's chat, or must the user pick it?

## Step 7: test the first version

- [ ] Use made-up reports that take no real report number
- [ ] Compare the PDF with one from the current app: layout, font, Hebrew, total hours
- [ ] Load an old JSON and save it again
- [ ] Turn off the internet in the middle of a report, then reconnect
- [ ] Close the app in the middle of a report
- [ ] Save files several times without being asked for permission again, also after a phone restart
- [ ] Send to yourself with Outlook, Gmail and WhatsApp
- [ ] Test hands-free while parked, before using it on the road
- [ ] Check the API cost of a few reports
- [ ] Keep the current app working next to the new one until the new one is trusted

## After the first version

**Service history**

- [ ] "Last visits" box under the serial number: date, report number, short summary
- [ ] Tap a line to open the old report, read-only, from its JSON on the phone
- [ ] "Copy from this report" button, or say "same as last time"
- [ ] Log every saved report in the Sheet

**Report templates**

- [ ] Collect examples of the common jobs
- [ ] Each template fills in the standard text and parts, so only the differences are dictated

**Other users (decide later)**

- [ ] Keep names, addresses, keys and the Sheet address in settings, not fixed in the code, so adding users later is easy
- [ ] Each user has their own login and API key

## Low priority

- [ ] **Voice photo notes:** say "photo", take the picture, speak a short caption that becomes the photo's name
- [ ] **Service reminders:** flag instruments due for service. This is the office's responsibility, so only a nice extra
