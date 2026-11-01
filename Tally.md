Welcome to the Tallycalculator wiki!
Tally is a calculator for the browser, built with plain HTML, CSS and JavaScript. It's styled like a desk calculator, with a screen and keys that press down. There are no frameworks and nothing to install.

## Features

- Add, subtract, multiply and divide, and chain operations as you type
- Percent, change sign, and delete the last digit
- Shows the running expression above the result
- Thousands separators, and long numbers shrink to fit the screen
- Decimal rounding is fixed, so `0.1 + 0.2` gives `0.3`
- Repeat the last operation by pressing `=` again
- Shows an error message instead of breaking when you divide by zero
- Works with a keyboard, a mouse and touch
- Light and dark themes that follow your device setting

## Using Tally

| Key | What it does |
| --- | --- |
| `AC` / `C` | `C` clears the number you're typing. `AC` clears everything. |
| `⌫` | Deletes the last digit |
| `%` | Turns the number into a percentage. After an operator, it takes that percent of the first number (`200 + 10%` gives `220`). |
| `+/−` | Switches the number between positive and negative |
| `=` | Shows the result. Press it again to repeat the last operation. |

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `0`–`9` and `.` | Enter numbers |
| `+` `-` `*` `/` | Operators (`x` also works for multiply) |
| `Enter` or `=` | Equals |
| `Backspace` | Delete the last digit |
| `Esc` or `Delete` | Clear |
| `%` | Percent |

## Run it yourself

1. Download or clone the repository.
2. Open `index.html` in any modern browser.

That's all you need.

## Built with

- HTML for the layout
- CSS for the look, including custom properties for the light and dark themes
- JavaScript for the calculator logic

## Contributing

Found a bug or have an idea? Open an issue on the repository. Pull requests are welcome.