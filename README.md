# Responsive Web Calculator

A fully functional, responsive web calculator.

This project was built by forking a clean UI design created by [KhalidLab007](https://github.com/KhalidLab007). While the original repository contained the beautiful HTML and CSS layout, **I contributed the complete Vanilla JavaScript logic to make the calculator functional.**

## 🚀 Features Added

- **Full Arithmetic Operations:** Addition, subtraction, multiplication, and division.
- **State Management:** Handles storing the previous number, current number, and selected operator.
- **Edge Case Handling:** Prevents multiple decimal points and consecutive operators.
- **Clear & Delete:** Includes a `C` button to reset all state, and a `DEL` button to remove the last typed character.
- **Event Delegation:** Utilizes a single event listener on the button container for efficient DOM manipulation.

## 🛠️ Tech Stack

- **HTML5 & CSS3:** Grid layout, custom styling, and responsive design (Original UI).
- **Vanilla JavaScript (ES6+):** Logic, state management, and DOM events.

## 🧠 Key Learnings

This project was an excellent exercise in building a "State Machine." It taught me how to manage string inputs (while typing numbers) vs. numeric calculations (using `parseFloat`), and how to simplify validation using `!isNaN()`.

## 🙏 Acknowledgements

A huge thank you to [KhalidLab007](https://github.com/KhalidLab007) for providing the excellent CSS design and layout for this calculator.

[Link to original repository](https://github.com/KhalidLab007/Responsive-calculator-/)

## 📸 Screenshots

### Desktop View

![Desktop View](./screenshots/desktop.png)

### Mobile View

![Mobile View](./screenshots/mobile.png)
