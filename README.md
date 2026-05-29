# 🗺️ Mapty — Map Your Workouts

<div align="center">

![JavaScript](https://img.shields.io/badge/JavaScript-ES2020+-yellow?style=for-the-badge\&logo=javascript)
![Leaflet](https://img.shields.io/badge/Leaflet-1.6.0-green?style=for-the-badge\&logo=leaflet)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-Tiles-blue?style=for-the-badge\&logo=openstreetmap)
![LocalStorage](https://img.shields.io/badge/Storage-LocalStorage-orange?style=for-the-badge)

### 🚴 Track Your Runs & Rides Directly on the Map

A beautiful workout tracking application that allows users to log **running** and **cycling** workouts using an interactive map powered by **Leaflet** and **OpenStreetMap**.

📍 Mark workout locations
🏃 Track running sessions
🚴 Log cycling workouts
💾 Persist data with Local Storage

</div>

---

## ✨ Demo Preview

### Running Workout

* Distance (km)
* Duration (min)
* Cadence (spm)
* Automatic Pace Calculation

### Cycling Workout

* Distance (km)
* Duration (min)
* Elevation Gain (m)
* Automatic Speed Calculation

---

## 🚀 Features

### 🌍 Interactive Map

* Uses browser geolocation to detect your current position.
* Loads an interactive Leaflet map centered on your location.
* Powered by OpenStreetMap tiles.

### 🏃 Running Workouts

* Log distance, duration, and cadence.
* Automatically calculates pace.
* Displays workout details in the sidebar.

### 🚴 Cycling Workouts

* Log distance, duration, and elevation gain.
* Automatically calculates speed.
* Easily distinguish cycling sessions from running workouts.

### 📌 Map Markers

* Every workout is represented by a marker on the map.
* Popup information shows workout details.
* Click a workout from the list to instantly navigate to its location.

### 💾 Persistent Storage

* Workouts are stored in Local Storage.
* Data remains available even after refreshing the page.
* No backend or database required.

---

## 🛠️ Tech Stack

| Technology           | Purpose           |
| -------------------- | ----------------- |
| HTML5                | Structure         |
| CSS3                 | Styling           |
| JavaScript (ES2020+) | Application Logic |
| Leaflet.js           | Interactive Maps  |
| OpenStreetMap        | Map Tiles         |
| Local Storage API    | Data Persistence  |

---

## 📂 Project Structure

```text
Mapty/
│
├── index.html      # Main application layout
├── style.css       # UI styling
├── script.js       # App logic & classes
└── assets/         # Icons and images
```

---

## ⚙️ How It Works

### Step 1️⃣

The application requests access to your current location.

### Step 2️⃣

A Leaflet map loads and centers around your position.

### Step 3️⃣

Click anywhere on the map to create a workout.

### Step 4️⃣

Select:

* 🏃 Running
* 🚴 Cycling

and enter the required details.

### Step 5️⃣

The workout is:

✅ Saved to Local Storage
✅ Added to the workout list
✅ Displayed on the map as a marker

### Step 6️⃣

Click any workout from the sidebar to automatically pan and zoom to its location.

---

## 🧠 Object-Oriented JavaScript Concepts Used

This project demonstrates several advanced JavaScript concepts:

* ES6 Classes
* Inheritance
* Encapsulation
* Private Class Fields
* Event Handling
* DOM Manipulation
* Geolocation API
* Local Storage API
* Array Methods
* OOP Architecture

Perfect for developers learning modern JavaScript patterns.

---

## 💾 Local Storage

Workouts are stored using:

```javascript
localStorage.setItem('workouts', JSON.stringify(workouts));
```

To clear all saved workouts:

```javascript
app.reset();
```

or manually clear your browser storage.

---

## ▶️ Running the Project

### Option 1: Open Directly

Simply open:

```text
index.html
```

in your browser.

### Option 2: Use a Local Server (Recommended)

Because some browsers restrict geolocation on `file://` URLs.

Using VS Code:

1. Install **Live Server**
2. Right-click `index.html`
3. Click **Open with Live Server**

---

## 📸 Application Flow

```text
User Location
      │
      ▼
Load Map
      │
      ▼
Click on Map
      │
      ▼
Enter Workout Details
      │
      ▼
Create Workout Object
      │
      ▼
Render Marker + Sidebar Entry
      │
      ▼
Save to Local Storage
```

---

## ⚠️ Current Limitations

* No edit workout functionality
* No delete workout functionality
* No cloud synchronization
* Data is device/browser specific
* Requires geolocation permission

---

## 🔮 Future Improvements

* ✏️ Edit workouts
* 🗑️ Delete workouts
* 📊 Workout statistics dashboard
* ☁️ Cloud database integration
* 📱 Progressive Web App (PWA)
* 🌙 Dark Mode
* 📈 Charts & Analytics

---

## 🙌 Credits

This project is inspired by the legendary **Mapty Project** from **Jonas Schmedtmann's Complete JavaScript Course**.

Special thanks to:

* Jonas Schmedtmann
* Leaflet.js
* OpenStreetMap

---

## ⭐ Support

If you found this project helpful:

⭐ Star the repository
🍴 Fork the project
🛠️ Contribute improvements

---

<div align="center">

### 🚀 Happy Coding & Keep Moving!

"Every workout starts with a single click."

</div>
