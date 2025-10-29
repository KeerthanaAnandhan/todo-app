# 📝 Todo App

A simple, elegant **Todo List Application** built using **HTML, CSS, and JavaScript**.
It allows you to add, complete, delete, and filter your tasks — all while saving them in **localStorage** so your progress persists even after refreshing the page.

---

## 🚀 Features

* ➕ **Add Tasks** — Quickly add new todos using the input field.
* ✅ **Mark as Completed** — Click the checkbox to mark a task as done.
* ❌ **Delete Tasks** — Remove any task instantly.
* 🔄 **Filter Tasks** — View **All**, **Active**, or **Completed** todos easily.
* 💾 **Local Storage Support** — Tasks are automatically saved and reloaded on page refresh.
* 📅 **Dynamic Date Display** — Shows the current date in the header.
* 🧹 **Clear Completed** — Remove all completed tasks with a single click.
* 🎨 **Modern UI** — Clean and responsive interface with smooth hover effects.

---

## 🧠 How It Works

1. **Add Task:**
   Type your task in the input box and press **Enter** or click the **➕ button**.
   It’s added to the task list and stored in localStorage.

2. **Mark Complete / Uncomplete:**
   Clicking the checkbox toggles the task’s completion state.

3. **Delete Task:**
   Hover over a task and click the ❌ button to remove it.

4. **Filter Tasks:**
   Choose between:

   * **All:** shows every task
   * **Active:** shows incomplete tasks
   * **Completed:** shows only finished tasks

5. **Clear Completed:**
   Removes all completed tasks at once.

6. **Persistent Data:**
   The app saves tasks in your browser’s local storage automatically.

---

## 🧩 File Structure

```
project/
├── index.html       # Main HTML structure
├── style.css        # All styling for the app
└── script.js        # Core JavaScript logic
```

---

## 🖼️ Preview

**Header**

* Shows app title and current date (from `setDate()` function).

**Todo List Section**

* Displays dynamically generated `<li>` items for each task with:

  * Checkbox
  * Task text
  * Delete button

**Footer**

* Shows number of remaining tasks and “Clear Completed” button.

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
---

## ⚙️ Technologies Used

* **HTML5**
* **CSS3 (Variables, Flexbox, Transitions)**
* **Vanilla JavaScript (ES6)** — for logic, DOM manipulation, and localStorage.

---

## 💡 Future Enhancements

* 🕒 Add task deadlines or reminders.
* 🌙 Add dark/light theme toggle.
* 📱 Improve mobile responsiveness further.
* 🔔 Add notifications for overdue tasks.

---

## 📅 Example Output

**Date Display Example:**

```
Monday, Oct 27
```

**Todo Example:**

```
[✔️] Buy groceries
[ ] Complete project
```

---

## 🧑‍💻 Author

**Keerthana Anandhan**
Frontend Developer | Passionate about clean UI & functional design
