# Lexington Center for Recovery · Public TV Wallboard

Live at **https://lcfr.gtecus.com** (GitHub Pages, custom domain via the `CNAME` file).

A clean, glanceable, zero-scroll 16:9 wallboard for a public screen inside Lexington Center for Recovery (3rd Floor, Garnet Health Medical Center, Harris, NY). It contains no personal information.

## What's on screen
- **Top bar:** official Lexington Center for Recovery logo, facility name and location, large live Eastern Time clock and full date, discreet light/dark and fullscreen buttons.
- **Quote card:** 486 unique positive quotes, each by a real named author (no anonymous or generic attributions) with author attribution, cross-fading to a new quote every 60 seconds with a progress hairline (shuffled, no repeats until the full list has shown).
- **Weather:** live Harris, NY conditions (temperature, condition, feels-like, wind, humidity) and a 5-day forecast from the free, keyless Open-Meteo API. Refreshes every 15 minutes and is cached in `localStorage`.
- **Weekend info:** Weekend Phones (Sat & Sun 12–4 PM) and Weekend Visits (Sat & Sun 1–4 PM).
- **Today's Schedule:** Eastern-time daily schedule that switches automatically at midnight, with a NOW / UP NEXT strip, completed items dimmed, and the active and next items highlighted.
- **TV polish:** night dimming after Lights Out (10:30 PM–6:30 AM Sun–Thu nights, 11:30 PM–7:00 AM Fri–Sat nights), subtle 1–2 px anti-burn-in drift every 10 minutes.

Adapts to laptops, tablets and phones (stacked, scrollable layout).

## Staff controls
A discreet **+** button in the bottom-left corner opens a small panel with two tabs:
- **Announcements:** add a notice (keep for 24 hours, or keep until deleted) and delete existing ones. Active announcements show as a banner at the top and rotate every 10 seconds; expired 24-hour notices are removed automatically.
- **Positive Quotes:** add up to 3 custom quotes for today, with an optional "Your Name / Signed by". They show on the quote card with a "Today's Quote" badge and clear automatically at midnight Eastern.

Both are stored in the browser's `localStorage` on that screen only.

## Files
- `index.html` – the wallboard
- `quotes.json` – quote list (`["quote", "author"]`)
- `icons/lexington-logo.svg`, `icons/lexington-favicon.svg` – official logo from lexingtonctr.org
- `CNAME` – custom domain
