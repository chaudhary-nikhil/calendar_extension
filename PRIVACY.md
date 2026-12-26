# Calendar Quick Add: Privacy Policy

Last updated: December 26, 2026

Calendar Quick Add is a Chrome extension that creates Google Calendar events from text you select. The developer does not run a server and does not receive any of your data.

## What the extension handles

- **Text you select.** Only when you right-click a selection and choose "Add to Google Calendar", up to the first 1,000 characters of that text, plus your time zone and the current date, are sent to Google's Gemini API to find the event's title, date and time.
- **Your Gemini API key.** You provide it during setup. It is stored in this browser's extension storage and sent only to Google's Gemini API.
- **Google sign-in.** Chrome handles sign-in and gives the extension an access token. The token is sent only to the Google Calendar API, to create events you ask for on your primary calendar. The extension does not read your existing events.
- **The last event it read.** The selected text and the title, date and time found in it are kept in this browser's extension storage so the popup can show them. They are cleared when you open the popup.
- **.ics files.** Files you drop on the popup are read in your browser, and the event is sent only to Google Calendar.
- **Pointer position.** The page script remembers where your pointer is so it can place the "Added" note. This stays in the page's memory and is never saved or sent.

## Sharing

Data goes only to Google (the Gemini API and the Google Calendar API), to do what you asked. It is never sold, used for advertising, or shared with anyone else. Google handles it under its own terms and privacy policy. Depending on the plan your Gemini key is on, Google may use content sent to Gemini to improve its products, so avoid selecting confidential text.

## Limited Use

Calendar Quick Add's use of information received from Google APIs adheres to the Chrome Web Store User Data Policy and the Google API Services User Data Policy, including the Limited Use requirements.

## Removing your data

Uninstalling the extension deletes everything it stored in your browser. You can revoke its calendar access at https://myaccount.google.com/permissions and delete your Gemini key in Google AI Studio.

## Contact

reachnikhilc@gmail.com
