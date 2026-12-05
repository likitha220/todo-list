Interactive To-Do List

A responsive task manager built with HTML, CSS and JavaScript. Tasks are saved in the browser with localStorage, so they are still there after a page reload. Built as Project 02 of the Intercircle web development internship.

Live site: https://likitha220.github.io/todo-list/

Features
Add tasks (empty tasks are rejected with a message)
Mark tasks as complete or active with a checkbox
Delete individual tasks
Filter tasks by All, Active or Completed
See how many tasks are left
Clear all completed tasks in one click
Tasks persist on page reload using localStorage
Responsive layout with automatic light and dark mode
Keyboard-friendly, with visible focus and screen reader labels
Built with
HTML5
CSS3 (CSS variables, Flexbox)
Vanilla JavaScript (DOM manipulation, localStorage)
Hosted on GitHub Pages
How it works
Each task is an object with an id, text and done value.
The list of tasks is stored as JSON under the key todo-tasks in localStorage.
Every add, complete, delete or clear action updates the array, saves it, and redraws the list.
Task text is inserted with textContent, so anything typed is displayed as plain text.
Run locally
Clone the repository:
git clone https://github.com/likitha220/todo-list.git
Open the folder and double-click index.html in your browser. No installation is needed.
Author

Likitha N – GitHub | LinkedIn
