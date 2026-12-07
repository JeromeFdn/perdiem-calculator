# Per Diem Calculator

Works out meal and incidental per diem for a trip using GSA CONUS rates, handles the
75% rule for the first and last travel days, deducts any meals that were provided, and
prints a clean reimbursement summary to PDF for upload to Divvy.

Repository: [JeromeFdn/perdiem-calculator](https://github.com/JeromeFdn/perdiem-calculator)

Live at <https://jeromefdn.github.io/perdiem-calculator/>

Everything runs in the browser. Nothing is uploaded, nothing is stored, and the form is
empty again when you close the tab.

## Using it

Enter the traveler, the trip purpose, and the departure and return dates and times. The
times matter: the tool uses them to work out which meals fall inside the travel window on
the first and last days, and meals outside that window are shown in gray and cannot be
claimed.

Pick a destination. New York City and Minneapolis/St. Paul carry their own NSA rates;
anything else falls back to the standard CONUS rate, and there is a manual entry option
for a city with its own rate that you look up on GSA's site.

Check a meal only if it was provided to you, such as a conference lunch or a dinner
included in a registration fee. Checking it deducts that meal's GSA value from the day.

Lodging defaults to being expensed separately against the actual hotel receipt, which is
the usual case. The GSA calculation option is there for the times it is not.

"Print / Save as PDF" produces the version that goes to Divvy. Choose Print, then pick
Save as PDF as the printer.

## Updating the GSA rates

Rates change each federal fiscal year, on October 1. The header carries the date they
were last updated, so change it in the same pass.

The numbers live near the top of the script block, as plain JavaScript:

- `RATE_TABLE` is the per-city M&IE rate list
- `MIE_BREAKDOWN` maps each M&IE rate to its breakfast, lunch, dinner, and incidental split
- `NYC_RATE`, `MN_RATE` and `STANDARD_RATE` are the three headline M&IE figures
- `NYC_LODGING`, `MN_LODGING` and `STANDARD_LODGING` are twelve monthly lodging caps each,
  January through December, which is how GSA handles seasonal rates

There is a Claude skill, `per-diem-rate-update`, that does this from the GSA API files.
Download the current year's M&IE and geographic JSON from api.gsa.gov, hand them to
Claude, and it rewrites those tables. Doing it by hand works too; the arrays are readable.

## Updating the tool itself

The whole thing is one file, `index.html`. To change it, go to the repository on GitHub,
use Add file then Upload files, upload the new `index.html`, and commit. GitHub Pages
rebuilds within about a minute, and the live address does not change.

## Design

Jerome Foundation's palette and Figtree, matching the other staff tools.

Teal is the accent, used for section headers, buttons, and amounts. Crimson marks meal
deductions, errors, and the keyboard focus ring. Blue marks partial travel days, so the
75% days read differently from full days at a glance. The darker teal, crimson, and blue
variants in the `:root` block exist so small text clears 4.5:1 against its own tint;
if you change a color, check the pair rather than just the swatch.

The day type is also written out in words on every row, so the color is never the only
thing carrying the meaning.

Figtree is loaded from Google Fonts. If that request is blocked, the stack falls back to
Aptos and then the system sans. Figures use a monospace stack so columns of dollar amounts
line up; that one is deliberately system fonts, not a webfont, to keep the page light.

## Known limits

Lodging uses the GSA cap for the month of each night. It does not handle a stay that
crosses a seasonal rate boundary differently from GSA's own method, which is to apply each
night's own monthly rate.

The printed page uses a CSS page-margin box for page numbers. Chrome and Edge honor it;
other browsers may not.

CONUS only. Foreign travel runs on State Department rates, which are not in here.
