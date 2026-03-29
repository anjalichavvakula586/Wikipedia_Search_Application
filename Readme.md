# 📚 Wikipedia Search Application

A responsive web application that allows users to search Wikipedia articles in real-time using an API. Built using **HTML, CSS, and JavaScript**, this project demonstrates API handling, DOM manipulation, and asynchronous programming.

---

## 🚀 Live Demo

👉 **Live Project Link:**
https://anjalichavvakula586.github.io/Wikipedia_Search_Application/

---

## 📸 Project Screenshot

![project Screenshot](./assets/project_overview.png)

---

## ✨ Features

* 🔍 Real-time Wikipedia search
* ⚡ API integration using Fetch API
* 🔄 Loading spinner while fetching data
* 📄 Displays title, link, and description
* ⌨️ Search triggered using Enter key
* 📱 Responsive design

---

## 🛠️ Tech Stack

* HTML5
* CSS3
* JavaScript (ES6)
* REST API

---

## 📂 Folder Structure

```
wikipedia-search-app/
│
├── index.html
├── styles.css
├── script.js
│
├── assets/
│   ├── wikipedia_logo.png
│   └── project_overview.png
│
└── README.md
```

---

## ⚙️ How to Run the Project

### 👉 Run Locally

1. Download or clone the repository:

```
git clone https://github.com/anjalichavvakula586/Wikipedia_Search_Application.git
```

2. Open the project folder:

```
cd wikipedia-search-app
```

3. Open `index.html` in your browser

---

### 👉 Run using VS Code

1. Open the project folder in VS Code
2. Install **Live Server Extension**
3. Right click on `index.html`
4. Click **"Open with Live Server"**

---

## 🌐 API Used

```
https://apis.ccbp.in/wiki-search?search=QUERY
```

---

## 🔥 Concepts Covered

### ✅ HTTP Methods

* GET → Used to fetch data from API

### ✅ Fetch API

Used to make API calls:

```
fetch(url, options)
```

### ✅ Promises & Callbacks

```
fetch(url)
  .then(function(response) {
    return response.json();
  })
  .then(function(data) {
    console.log(data);
  });
```

### ✅ DOM Manipulation

* createElement()
* appendChild()
* classList.add()

### ✅ Event Handling

```
element.addEventListener("keydown", function(event) {
    if (event.key === "Enter") {
        // trigger search
    }
});
```

### ✅ JSON Handling

* Parsing API response using `.json()`
* Accessing API data

---

## 🧩 How It Works

1. User enters a search query
2. Presses Enter key
3. API request is sent
4. Loading spinner appears
5. Data is fetched from API
6. Results are displayed dynamically

---

## ⚠️ Common Errors (Debugging Tips)

* Incorrect variable names
* Missing function parameters
* API URL mistakes
* Event listener not added
* Appending wrong element

👉 Use browser console (F12 → Console) to debug errors

---

## 📦 Deployment (GitHub Pages)

1. Push your project to GitHub
2. Go to Settings → Pages
3. Select branch as `main`
4. Save and get your live link

---

## 📌 Future Improvements

* Add search suggestions
* Improve UI/UX
* Add dark mode
* Add pagination

---

