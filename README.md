# Rail Ticket Finder BD

A Chrome and Brave extension that helps you find available Bangladesh Railway tickets using your own logged-in eticket session.

## Direct download

**[Download Rail Ticket Finder BD v14](https://github.com/Saifbro01/rail-ticket-finder-bd/releases/download/v14/rail-ticket-finder-v14.zip)**

Release page: https://github.com/Saifbro01/rail-ticket-finder-bd/releases/tag/v14

## What is new in v9

- Added an English / বাংলা language switch. English is the default language.
- Bangla uses proper Bangla script throughout the interface, not Banglish.
- The selected language also controls voice alerts, notifications, status messages, history, refund-pattern messages, and passenger-autofill messages.
- The command box accepts English and Bangla-script commands.
- All existing ticket-search and Agent Mode features remain available.

## Main features

- Search for available tickets by route, date, and class.
- Automatically check nearby stations, other classes, and nearby dates.
- Agent Mode watches a date range and repeatedly checks for the number of seats you need.
- Distance-aware station selection: stations are sorted by approximate rail distance from Quasba.
- By default, Agent Mode tries Quasba and stations before Quasba, because a ticket from an earlier station covers boarding at Quasba.
- Stations after Quasba are optional and clearly marked as risky.
- Narsingdi is never tried because it is too far beyond Quasba.
- Sound, localized voice, browser notification, and badge alerts when seats are found.
- Opens the official ticket page and highlights available seats. It does not select seats, book, or pay for you.
- Smart ranking using class, seat count, distance, fare, fare per kilometre, budget, and preferred travel time.
- English and Bangla command box. English example: `Quasba to Dhaka, 3 S_CHAIR seats, cheapest, morning, 1 January, budget 1500`
- Bangla example: `কসবা থেকে ঢাকা, ৩টি S_CHAIR আসন, সবচেয়ে সস্তা, সকাল, ১ জানুয়ারি, বাজেট ১৫০০`
- Presets and up to six saved watches.
- Passenger name and mobile autofill only. National ID, one-time codes, CAPTCHA, and payment details are never saved or filled.
- Seat-open history and refund-pattern learning from your own previous matches.
- No AI service or API key is required.

## How to install

1. Download the ZIP file using the direct download link above.
2. Extract the ZIP file.
3. Open `chrome://extensions` in Chrome or `brave://extensions` in Brave.
4. Turn on **Developer mode**.
5. If an older version is installed, remove it first.
6. Click **Load unpacked**.
7. Select the extracted folder that contains `manifest.json`.
8. Pin **Rail Ticket Finder BD** to the browser toolbar for quick access.

## How to use

1. Open https://eticket.railway.gov.bd/ and log in with your own account.
2. Keep the eticket tab open.
3. Open the Rail Ticket Finder BD extension.
4. Choose **English** or **বাংলা** from the language switch at the top. English is selected by default, and your choice is saved.
5. For a one-time search, choose the route, date, and class, then click **Find available ticket**.
6. For automatic watching, set the Agent Mode date range, seats needed, check interval, maximum distance, time preference, seat mode, and optional budget.
7. Click **Start agent**.
8. When matching seats are found, the extension alerts you and opens the official ticket page.
9. Review the train, station, date, class, seats, and fare carefully, then complete the booking and payment manually on the official website.

Keep your computer awake and stay logged in to the eticket website while Agent Mode is running.

## Important distance rule

If you plan to board at Quasba, a ticket bought from a station before Quasba covers your journey from Quasba. A ticket bought from a station after Quasba does not cover boarding at Quasba. For that reason, after-Quasba stations are disabled by default and are available only through the clearly marked risky option.

## Safety and limits

- The extension uses your own logged-in eticket session.
- It does not ask for or store your Railway password.
- It does not bypass CAPTCHA.
- It does not automatically book tickets or make payments.
- Passenger autofill is limited to name and mobile number saved locally on your computer.
- Seat availability can change at any moment. A seat shown as available may be taken by another user before you complete the booking.
- The extension uses an undocumented Railway API, so an API change may require an extension update.
- Train live-status information is not connected yet. The extension does not invent delay or train-position information.
- This project is not affiliated with Bangladesh Railway or Shohoz.

## Changelog

### v9.0.0

- Added an English / বাংলা language switch with English as the default. Bangla uses proper Bangla script, including localized alerts, voice messages, commands, history, and status text.

### v8.0.0

- Added seat highlighting, sound and voice alerts, refund-pattern learning, presets, multiple watches, passenger autofill, and history.

### v7.0.0

- Added smart ranking, fare-per-kilometre analysis, time preferences, budget rules, duplicate-alert suppression, command parsing, and click-based learning.

### v6.0.0

- Added distance intelligence, a maximum-distance slider, nearest-station sorting, and a hard distance cap for stations after Quasba.

### v5.0.0

- Agent Mode defaults to Quasba and stations before Quasba only.

### v4.0.0

- Added Agent Mode and corrected the station spelling to Quasba.

### v3.0.0

- Fixed seat parsing for the current Shohoz response format.

### v2.0.0

- Fixed session/device headers and the API date format.
