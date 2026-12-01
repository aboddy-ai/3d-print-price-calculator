# 3D Print Price Calculator

A simple browser-based calculator that prices a 3D print from its print time, filament use, and an hourly rate.

## What it does

- Takes the print time from your slicer estimate (in hours)
- Works out total filament used from your average grams per hour
- Calculates material cost from a flat filament price (default $25/kg)
- Adds a time cost based on the hourly rate you charge for printer time
- Shows a live breakdown (filament grams, material cost, time cost) and the final price

Price = (hours × g/hr ÷ 1000 × $/kg) + (hours × $/hr charge)

Because the time cost scales with print length, large and long prints automatically carry more of the price than small ones.

## How to run it

No installs, no accounts, no internet connection needed.

1. Download this project (green **Code** button on GitHub, then **Download ZIP**).
2. Unzip the folder anywhere on your computer.
3. Open the folder and double-click `index.html`. It opens in your default web browser.
4. Enter your numbers in the four fields. The price updates as you type:
   - **Print time (hours):** from your slicer's estimate
   - **Filament used per hour (g/hr):** slicer grams ÷ slicer hours from a past print
   - **Filament cost ($/kg):** what you pay per kilogram of filament
   - **Charge per hour of print time ($/hr):** what you want to bill for printer time

To change the default values, open `index.html` in a text editor and edit the `value="..."` on the matching `<input>` line.

## Built with

- HTML, CSS, and vanilla JavaScript (no frameworks, libraries, or external APIs)
- Built with Claude (Anthropic)

## Screenshots

_Screenshots coming soon. Replace this line with an image, e.g. `![Calculator screenshot](screenshots/calculator.png)`._

## License

MIT. See [LICENSE](LICENSE).
