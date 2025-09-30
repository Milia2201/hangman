# hangman

Coding Challenge: Hangman Game

Goal

Build a classic Hangman game entirely within a single HTML file, using only Vanilla JavaScript, CSS, and HTML. No external frameworks, libraries (like jQuery, React, or Tailwind), or preprocessors are allowed.

1. Core Requirements (Must-Haves)

Technology Constraint: Use pure Vanilla HTML, CSS, and JavaScript (ES6+).

Word List: The game must select a word randomly from an internal list of at least 15 words.

Guess Limit: The player has a maximum of 10 incorrect guesses.

Game End: If the player reaches 10 mistakes, the game ends, displays a “Game Over” message, and reveals the hidden word.

Visual Feedback: The user needs to know which letters he already used. Distinguish between positive and negative selection.

Restart: A clearly visible “Restart Game” button must be present to reset the game state and select a new word.

2. Structure & Design

A. Layout

The entire game must be contained within a centered main area on the screen.
B. UI Elements

Visual Area: Show the Hangman figure and the “Guesses Remaining” counter.

Word Display: Show the word using blanks/underscores for unguessed letters.

Virtual Keyboard: Display A-Z letter buttons for user input. These buttons must become disabled/grayed out after they are clicked.

3. Bonus Features (Optional)

Keyboard Input: Allow the user to guess letters by typing on their physical keyboard (keydown event).

Sound Effects: Play a simple sound (e.g., a “thud” or “buzz”) when the user makes an incorrect guess.

The layout should be fully responsive.
