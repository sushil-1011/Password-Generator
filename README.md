
# Random Password Generator

A simple and secure web-based password generator built using HTML, CSS, and JavaScript. The application features a classic desktop-style interface with a dark colour scheme and customizable password generation options.

It allows users to generate random passwords based on their preferred length and character types without relying on external libraries or APIs.

## Features

- Generate secure random passwords.
- Customizable password length (8, 12, 16, 24, or 32 characters).
- Selectable character types:
  - Uppercase letters (A-Z)
  - Lowercase letters (a-z)
  - Numbers (0-9)
  - Special characters
- Copy generated passwords to the clipboard.
- Clear generated passwords.
- Real-time status messages.
- Responsive design for desktop and mobile devices.
- Classic dark interface with yellow, red, and blue accents.
- Client-side password generation without a backend.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Webpage structure and layout |
| CSS3 | Styling and responsive design |
| JavaScript | Password generation and user interactions |
| Web Crypto API | Secure random number generation |
| Clipboard API | Copying generated passwords |

## Project Structure

    Random-Password-Generator/
    |
    |-- index.html
    |-- Style.css
    |-- README.md

## Getting Started

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Open the `index.html` file in a web browser.
4. For the best experience, run the project using the Live Server extension.

No additional dependencies or installations are required to run the application in a modern browser.

## How to Use

1. Select your preferred password length.
2. Choose the character types to include.
3. Click the Generate button.
4. Click Copy to copy the generated password.
5. Click Clear to reset the password display.

## How It Works

The application collects the selected character types and combines them into a character pool.

It uses `crypto.getRandomValues()` to generate cryptographically secure random values. At least one character from each selected character type is included, and the generated characters are shuffled before displaying the final password.

All password generation takes place locally within the user's browser.

## UI Design

The application follows a classic desktop utility design with a two-column layout, rectangular buttons, a configuration panel, a password display area, and a dedicated status bar.

### Colour Palette

| Colour | Hex Code |
|--------|----------|
| Jet Black | #101010 |
| Vintage Yellow | #D4B34C |
| Crimson Red | #942F2F |
| Prussian Blue | #203D69 |

## Improvements in This Version

- Completely redesigned HTML structure.
- Classic desktop-style user interface.
- Customizable password length and character selection.
- Cryptographically secure password generation.
- Randomized character arrangement.
- Improved clipboard functionality.
- Clear button and dedicated status bar.
- Responsive layout for different screen sizes.
- Removed external image and library dependencies.

## Privacy and Security

Passwords are generated entirely within the browser. The application does not send generated passwords to any external server or store them in a database.

For sensitive accounts, longer passwords with multiple character types are recommended.

## Future Enhancements

- Password strength indicator.
- Custom password length input.
- Option to exclude ambiguous characters.
- Multiple password generation.
- Additional interface themes.

## Author

Developed by Sushil Shrestha.

GitHub: [sushil-1011](https://github.com/sushil-1011)
