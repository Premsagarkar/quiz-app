# 🧠 JavaScript Quiz Application

An interactive, responsive, client-side web application designed to evaluate and strengthen fundamental JavaScript knowledge. Built using **HTML5**, **CSS3**, **Vanilla JavaScript (OOP)**, **jQuery**, and styled with **Bootstrap 4** and **Font Awesome**.

---

## 📸 Screenshots

| 1. Quiz Interface (Question 1) | 2. Navigation & Answering |
| :---: | :---: |
| ![Quiz Starting Screen](screenshots/01-quiz-start.png) | ![Question Navigation](screenshots/02-question-navigation.png) |

| 3. Final Results & Question Breakdown |
| :---: |
| ![Final Results Screen](screenshots/03-quiz-results.png) |

---

## ✨ Features

- **25 Comprehensive Questions**: Curated questions covering core JavaScript topics including DOM script placement, functions, loops, conditionals, arrays, Math methods, browser objects, and data types.
- **Dynamic DOM Rendering**: Questions and options are populated dynamically from structured JavaScript object data.
- **State-Aware Navigation**: "Previous" and "Next" controls with automatic boundary disabling (e.g., Previous disabled on question 1, Next disabled on completion).
- **Real-Time Answer Evaluation**: Tracks user selections, evaluates answers against the answer key, and records individual item scores.
- **Complete Score Breakdown**: End-of-quiz scorecard showing total score, fraction, and a detailed review of all 25 questions with visual indicators (<i class="fa fa-check text-success"></i> correct, <i class="fa fa-remove text-danger"></i> incorrect) and the correct answer displayed.
- **HTML Entity Escaping**: Handles code snippets in questions and answers safely (e.g., `<script>`, `&lt;` entities).
- **Responsive & Modern Design**: Styled with vibrant gradient backgrounds, Bootstrap 4 card components, and accessible layout on desktop, tablet, and mobile viewports.
- **Zero Build / Server-Free**: Pure client-side architecture; runs instantly in any modern web browser without dependencies, bundlers, or compilation steps.

---

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Semantic structure, form controls, and layout |
| **CSS3** | Custom styling, option hover states, and card design (`styles.css`) |
| **JavaScript (ES5+)** | Application logic, object-oriented state engine (`quizApp`) |
| **jQuery 3.6.0** | Event delegation, DOM manipulation, dynamic rendering |
| **Bootstrap 4.6.2** | Responsive grid, badges, card layouts, and buttons |
| **Font Awesome 4.7.0** | Status icons, navigational arrows, and branding badges |

---

## 📁 Project Structure

```text
Quiz/
├── index.html               # Main application entry point and HTML layout
├── styles.css               # Custom CSS styles for layout, options & results
├── app.js                   # Quiz dataset (25 questions) and quizApp OOP logic
├── .gitignore               # Git ignore configuration for clean version control
├── README.md                # Comprehensive project documentation
└── screenshots/             # Visual demonstrations of the running application
    ├── 01-quiz-start.png
    ├── 02-question-navigation.png
    └── 03-quiz-results.png
```

---

## 🚀 Getting Started

### Prerequisites

No build tools, package managers, or runtimes are required. All external libraries (jQuery, Bootstrap, Font Awesome) are loaded via high-availability CDNs.

### Running the Application

#### Option 1: Direct Browser Launch (Quickest)
Simply double-click `index.html` or open it directly in any modern browser (Chrome, Edge, Firefox, Safari).

#### Option 2: Using VS Code Live Server
1. Open the `Quiz` folder in Visual Studio Code.
2. Install the **Live Server** extension (by Ritwick Dey).
3. Right-click `index.html` and select **"Open with Live Server"** (or click `Go Live` in the status bar).
4. The application will launch at `http://127.0.0.1:5500/index.html`.

#### Option 3: Using Python HTTP Server
```bash
# Navigate to the project root directory
cd Quiz

# Start a lightweight local HTTP server
python -m http.server 8000
```
Open [http://localhost:8000](http://localhost:8000) in your browser.

#### Option 4: Using Node.js (npx serve)
```bash
npx serve .
```

---

## 🔍 Code Architecture Highlights

- **`quiz` Object**: Contains the question repository (`quiz.JS`), where each item includes a unique identifier `id`, `question` string, `options` array, `answer` key, `score`, and evaluation `status`.
- **`quizApp` Constructor**: Implements four primary methods:
  - `displayQuiz(cque)`: Renders the active question, sets badges, renders dynamic radio buttons, and handles completion triggers.
  - `checkAnswer(option)`: Normalizes HTML entities and evaluates the user's selected radio value against the answer key.
  - `changeQuestion(delta)`: Advances or rewinds the current question index (`+1` or `-1`).
  - `showResult(score)`: Builds and displays the final score dashboard and itemized answer review.

---

## 🔒 Security & Secrets Audit

- **Zero Secrets / Credentials**: The project contains no API keys, tokens, `.env` files, or proprietary secrets.
- **Client-Side Safe**: Safe for open-source publication and public GitHub repositories.
- **Strict .gitignore**: Configured to prevent accidental commits of system files, environments, or future dependency directories.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
