# 🎬 CineMatch – Movie Discovery & Watchlist

A modern, responsive movie discovery and watchlist web application built using **HTML5, CSS3, and Vanilla JavaScript**, powered by the [OMDb API](https://www.omdbapi.com/).

Discover movies, explore detailed information, search your favorite titles, and manage your personal watchlist — all in one place.

---

## ✨ Features

- 🎬 **Featured Hero Banner** – Dynamically displays featured movies with posters, IMDb ratings, and movie information.
- 🔍 **Real-Time Movie Search** – Search movies instantly with a 400ms debounce to optimize API requests.
- 🏷️ **Content Type Filtering** – Filter search results by Movies, Series, and Episodes.
- 📋 **Movie Details Modal** – Explore detailed movie information, including:
  - Plot synopsis
  - Cast and director
  - Genre and runtime
  - Release date
  - IMDb ratings
  - Box office collection
- ❤️ **Personal Watchlist** – Add and remove favorite movies with persistent storage using LocalStorage.
- 🔢 **Live Watchlist Counter** – Instantly updates the number of saved movies.
- 🔔 **Toast Notifications** – Get instant feedback when adding or removing movies.
- 💀 **Loading Skeletons** – Smooth shimmer loading effects while fetching movie data.
- ⚠️ **Error Handling** – Handles invalid API keys, network failures, and movies that cannot be found.
- 📱 **Fully Responsive Design** – Optimized for desktop, tablet, and mobile devices.
- 🌙 **Dark Cinema Theme** – Modern movie-inspired interface with smooth transitions and animations.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling, animations, Flexbox and Grid |
| JavaScript (ES6+) | Application logic and DOM manipulation |
| OMDb API | Movie data and information |
| Fetch API | HTTP requests and API integration |
| LocalStorage | Persistent watchlist and API configuration |
| Git & GitHub | Version control and deployment |
| GitHub Pages | Application hosting |

---

## 📂 Project Structure

```text
cinematch/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   ├── config.js
│   ├── api.js
│   └── app.js
│
└── README.md
```

### File Description

- `index.html` – Main application layout, search interface, and modal dialogs.
- `css/style.css` – Dark cinematic theme, responsive layouts, and animations.
- `js/config.js` – API configuration, endpoints, and storage settings.
- `js/api.js` – OMDb API integration, fetch requests, and error handling.
- `js/app.js` – Application logic, state management, DOM manipulation, and event handling.

---

## 🚀 Getting Started

Follow these steps to run CineMatch locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/cinematch.git
```

### 2. Navigate to the Project

```bash
cd cinematch
```

### 3. Get Your OMDb API Key

1. Visit [OMDb API](https://www.omdbapi.com/apikey.aspx).
2. Select the Free API plan.
3. Enter your email address.
4. Verify your email using the confirmation link.
5. Copy your activated API key.

### 4. Configure Your API Key

**Option A – Using the Application Settings**

1. Open the application in your browser.
2. Open the API configuration dialog or click the Settings icon.
3. Enter your OMDb API key.
4. Click **Save & Connect**.

Your API key will be saved in your browser's LocalStorage.

**Option B – Using config.js**

Open `js/config.js` and configure your API key:

```javascript
const OMDB_CONFIG = {
    API_KEY: 'YOUR_OMDB_API_KEY_HERE',
    BASE_URL: 'https://www.omdbapi.com/'
};
```

### 5. Run the Application

You can open `index.html` directly in your browser.

Alternatively, start a local development server:

```bash
npx serve .
```

Open the local URL displayed in your terminal.

---

## 🌐 Deployment – GitHub Pages

Deploy CineMatch using GitHub Pages:

1. Push your project to a GitHub repository.
2. Open your repository on GitHub.
3. Navigate to **Settings → Pages**.
4. Under Build and Deployment, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder.
6. Click **Save**.

Your application will be available at:

```text
https://YOUR_USERNAME.github.io/cinematch/
```

---

## 🔐 API Configuration & Security

- CineMatch uses the OMDb API to retrieve movie information.
- API configuration can be stored locally using browser LocalStorage.
- Avoid committing personal API keys to public repositories.
- For a public deployment, remember that client-side API keys cannot be completely hidden. Consider using a backend proxy to protect your API key.

---

## 🎯 Future Improvements

- [ ] Add movie genre-based filtering.
- [ ] Add pagination or infinite scrolling.
- [ ] Add advanced movie sorting.
- [ ] Add user authentication.
- [ ] Sync watchlists across devices.
- [ ] Add movie recommendations based on user preferences.
- [ ] Add a dedicated watchlist page.

---

## ⚖️ Attribution

This product uses the [OMDb API](https://www.omdbapi.com/) but is not endorsed or certified by OMDb.

Movie information and posters are provided by the OMDb API and their respective data sources.

---

## 👨‍💻 Author

**Dhina Bharani**

- GitHub: [@Dhinabharani](https://github.com/Dhinabharani)

---

⭐ If you like this project, consider giving it a star on GitHub!

**CineMatch – Discover. Explore. Watchlist. 🍿**
