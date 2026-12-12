# Language Translator

A React-based Language Translator application that allows users to translate text between multiple languages using the Microsoft Translator Text API.

## Live Demo

[View Language Translator](https://language-translator-ps593.netlify.app/)

## Overview

Language Translator is a web application built with React.js that provides a simple interface for translating text from one language to another.

Users can select their preferred source and target languages, enter text, and receive the translated output through an external translation API. The application also provides options to swap languages and clear the entered text.

The project demonstrates React state management, API integration, asynchronous JavaScript, and dynamic user interface updates.

## Features

- **Multiple Language Support:** Choose from a wide range of available languages.
- **Text Translation:** Translate entered text into the selected target language.
- **Language Switching:** Swap the source and target languages with a single action.
- **Clear Input:** Remove entered text and reset the translation output.
- **Dynamic Output:** Display translated text within the application.
- **Loading Indicator:** Show a loading animation while the translation request is being processed.
- **Responsive Layout:** Adapt the interface for smaller screen sizes.

## Tech Stack

- **Frontend:** React.js
- **Programming Language:** JavaScript (ES6+)
- **Styling:** CSS
- **API Integration:** Microsoft Translator Text API
- **API Provider:** RapidAPI
- **State Management:** React `useState` Hook
- **Development Environment:** Create React App

## How It Works

1. Select the source language.
2. Select the target language.
3. Enter the text you want to translate.
4. Click the **Translate** button.
5. The application sends a request to the Microsoft Translator Text API.
6. The translated text is displayed in the output section.

Users can also swap the selected languages or clear the input to start a new translation.

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/pragati-singh-593/language-translator.git
   ```

2. Navigate to the project directory:

   ```bash
   cd language-translator
   ```

3. Install the dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm start
   ```

5. Open your browser and visit:

   ```text
   http://localhost:3000
   ```

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Runs the application in development mode |
| `npm run build` | Creates an optimized production build |
| `npm test` | Runs the test suite |

## Project Structure

```text
language-translator/
├── public/
├── src/
│   ├── components/
│   │   ├── Translator.js
│   │   ├── Translator.css
│   │   └── language.json
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
├── package-lock.json
└── README.md
```

## Future Improvements

- Move API requests to a secure backend to protect API credentials.
- Add better error handling for failed translation requests.
- Implement input validation and character limits.
- Add a copy-to-clipboard option for translated text.
- Provide an option to listen to translated text using text-to-speech.
- Improve accessibility and keyboard navigation.
- Enhance the user interface for a better mobile experience.

## Author

**Pragati Singh**

- GitHub: [pragati-singh-593](https://github.com/pragati-singh-593)
- Project Repository: [language-translator](https://github.com/pragati-singh-593/language-translator)
