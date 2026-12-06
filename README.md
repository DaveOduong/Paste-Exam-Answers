# Dynamic Exam Answer Key Matrix

## Overview
A lightweight, responsive web application that converts pasted exam answers into a numbered answer-key matrix. It automatically organizes answers into columns of 10 for easy viewing, revision, and presentation.

## Features
- **Flexible Input:** Accepts answers separated by spaces, commas, semicolons, or new lines.
- **Automatic Numbering:** Assigns sequential numbers to answers.
- **Numbered Answer Matrix:** Displays answers in columns of 10.
- **Dark & Light Modes:** Switch between two display themes.
- **Responsive Design:** Adapts to different screen sizes.
- **Answer Counter:** Displays the total number of answers.
- **Clear Function:** Clears the input for a new answer key.
- **Simple Navigation:** Switch between the input and answer views.

## Technologies Used
- HTML5 – Application structure.
- CSS3 – Styling, responsive layout, and themes.
- JavaScript – Answer parsing, numbering, and dynamic rendering.

## How to Use
1. Open `index.html` in a web browser.
2. Paste the exam answers into the text area.
3. Click **View Answers**.
4. View the automatically numbered answer matrix.
5. Switch between Dark and Light modes if needed.
6. Click **Home** to return or **Clear** to start again.

## Input Examples

**Space-separated:**
```text
A B C D A B C D
```

**Numbered answers:**
```text
1. A
2. B
3. C
4. D
```

**One answer per line:**
```text
A
B
C
D
```

All supported formats are automatically converted into sequentially numbered answers.

## Project Structure
```text
Dynamic-Exam-Answer-Key/
└── index.html
```

## Installation
No installation, external libraries, database, or server is required. Simply download the project and open `index.html` in a modern web browser.

## License
Free to use, modify, and distribute for personal and educational purposes.
