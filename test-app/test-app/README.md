# Quiz CLI

An interactive, terminal-based quiz game built with Node.js. The Quiz CLI is an educational command-line application designed to help you learn and test programming knowledge (JavaScript, Node.js fundamentals, and general programming concepts) using simple, dependency-free code.

---

## Project Description

Quiz CLI is a small, well-documented example project that demonstrates modern Node.js features and core JavaScript concepts while providing a fun quiz experience in the terminal. It's implemented using ES modules, async/await, the Node.js filesystem API, and a minimal custom input layer based on the built-in readline module.

This repository includes a set of categorized quiz questions (JSON) and a Quiz class that handles game flow, scoring, and results.

Key learning goals showcased by the code:
- ES Modules (import/export)
- Async/await and Promises
- File system operations (reading JSON data)
- User input handling with readline
- Classes and OOP patterns
- Array methods and destructuring
- ANSI terminal colors (no external dependency)

---

## Requirements

- Node.js >= 18.0.0
- No external packages required — the app uses built-in Node APIs

---

## Setup Instructions

1. Clone this repository (or copy the files into a local directory):

   git clone <repository-url>

2. Change into the project directory:

   cd test-app/test-app

3. (Optional) Install dependencies. This project has no runtime dependencies, but you can run npm install to prepare the project for scripts:

   npm install

---

## How to Run

Start the quiz from the project root (where package.json is located) with:

npm start

Or run directly with node:

node index.js

When you run the app you will:
- Be presented with a welcome banner
- Choose a category (JavaScript Basics, Node.js Fundamentals, General Programming)
- Choose how many questions to attempt (All, 3, or 5 when available)
- Answer multiple-choice questions by entering the option number
- See immediate feedback for each question and an explanation if available
- View a final results summary with score, performance message, and a review of incorrect answers

---

## Key Features

- Category-based question sets loaded from data/questions.json
- Randomized question order each playthrough (Fisher–Yates shuffle)
- Progress indicator and visual progress bar
- Per-question explanations and immediate feedback
- Final results summary with performance message and review of incorrect answers
- Clean, dependency-free implementation using only Node.js core modules

---

## Project Structure

- index.js - Application entry point and main loop
- package.json - Project metadata and npm scripts
- data/questions.json - Questions organized into categories (editable to add more questions)
- src/
  - quiz.js - Quiz class and game logic
  - input.js - Simple readline-based input helpers (prompt, select, confirm)
  - colors.js - ANSI color helpers for terminal output

---

## Adding or Editing Questions

Questions live in data/questions.json under categories. Each category has a `name` and a `questions` array. Each question object should follow this shape:

{
  "question": "Question text",
  "options": ["option A", "option B", "option C"],
  "answer": 0,        // index of correct option (0-based)
  "explanation": "Optional explanation text"
}

Add new categories or questions to extend the quiz.

---

## Contributing

Contributions are welcome! A few suggestions:
- Add more questions and categories to data/questions.json
- Improve UX (keyboard navigation, input validation, timed quizzes)
- Add unit tests for the Quiz class and input helpers

Please open an issue or a pull request with a clear description of the change.

---

## Troubleshooting

- If you see a syntax error related to modules, ensure you're running Node.js v18+ (the project uses ES module syntax and import.meta.url).
- If the app cannot find data/questions.json, make sure you run the program from the project root (where index.js and data/ live), or supply the correct working directory.

---

## License

MIT

---

Enjoy learning and feel free to expand the question bank!