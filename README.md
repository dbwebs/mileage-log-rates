# Mileage Log rates

`rates.json` lists the IRS standard mileage rates and the date each one starts. The Mileage Log app downloads it so a rate change reaches every user without an App Store release.

Source for every figure: https://www.irs.gov/tax-professionals/standard-mileage-rates

## Changing a rate

1. Add a new period to `RateTable.builtIn` in the app's `Sources/Core/RateTable.swift` and raise `version` (use the date, for example 20261220).
2. In the app folder run `REGENERATE_RATES=1 swift test`. That rewrites this file from the app's own table and checks it.
3. Commit, then run `git push origin main main:gh-pages`. GitHub Pages serves the `gh-pages` branch at https://dbwebs.github.io/mileage-log-rates/rates.json and picks up the new file within a few minutes.

The app refuses a file that fails its safety checks (version not higher, a rate outside 5 cents to 2 dollars, a jump over 25%, or a silent change to a period already published), so a mistake here cannot reach users' tax logs.
