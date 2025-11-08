# 🧭 TaskNest – Smart To-Do Organizer

### 🧩 Overview
**TaskNest** is a minimal yet elegant **To-Do List Web App** built with **HTML, CSS, and JavaScript**.  
It lets users create, check, and delete tasks with smooth UI transitions and auto-save using **local storage** — so your tasks are never lost, even after a page reload.  

This app is designed with a **modern SaaS feel**, clean typography, and a responsive layout for all screen sizes.



---

### 🚀 Features
✅ Add new tasks instantly  
✅ Mark tasks as complete with a single click  
✅ Delete tasks easily  
✅ Auto-save using local storage  
✅ Responsive & mobile-friendly design  
✅ Elegant gradient background with smooth UI  

---

### 👁️ Preview

![TaskNest Preview](./screenshot.png)

---

### 🧠 Tech Stack
| Technology | Purpose |
|-------------|----------|
| **HTML5** | Structure of the app |
| **CSS3** | Styling and responsiveness |
| **JavaScript (ES6)** | App logic and local storage handling |

---

### 🛠️ How It Works
1. Enter your task in the input field.  
2. Click the **“Add”** button to add it to your task list.  
3. Click a task to **mark it as done** (turns pink).  
4. Click the **× (cross)** icon to delete it.  
5. All tasks are automatically **saved in local storage**.

---

### 📂 Project Structure
```
to-do-app/
│
├── index.html          # Main HTML file
├── style.css           # Styling file
├── script.js           # App logic and data persistence
├── list-icon.png       # App icon
├── checkbox-blank-circle-icon-md.png
├── check-circle.png
└── README.md           # Project documentation
```

---

### 🧩 Code Highlights

**Local Storage Integration**
```js
function saveData() {
  localStorage.setItem("tasks", listContainer.innerHTML);
}

function showData() {
  listContainer.innerHTML = localStorage.getItem("tasks");
}
showData();
```

**Toggle Completed Tasks**
```js
listContainer.addEventListener('click', (el) => {
  if (el.target.tagName == 'LI') {
    el.target.classList.toggle('checked');
    saveData();
  } else if (el.target.tagName == 'SPAN') {
    el.target.parentElement.remove();
    saveData();
  }
});
```

---

### 🌐 Live Demo
You can deploy it easily on platforms like:
- [Vercel](https://vercel.com/)
- [Netlify](https://www.netlify.com/)
- [GitHub Pages](https://pages.github.com/)

---

### 🧑‍💻 Author
Bharti Thapa

---

### 📜 License
This project is licensed under the **MIT License** — free to use and modify with attribution.
