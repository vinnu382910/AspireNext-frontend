# 🎓 College Dashboard Frontend

A **React + Redux** frontend application for the **College Dashboard** — where users can explore colleges, write reviews, and manage their favorite colleges.
This frontend integrates seamlessly with the Node.js + Express backend.

---

## 📋 Table of Contents

* [✨ Features](#-features)
* [🧠 Tech Stack](#-tech-stack)
* [📁 Folder Structure](#-folder-structure)
* [⚙️ Setup & Installation](#️-setup--installation)
* [🌙 Dark & Light Theme](#-dark--light-theme)
* [🔐 Authentication Flow](#-authentication-flow)
* [🌐 API Integration](#-api-integration)
* [🧩 Redux Store Overview](#-redux-store-overview)
* [🚀 Available Scripts](#-available-scripts)

---

## ✨ Features

✅ Browse and filter colleges by **location**, **course**, **fees**, and **keywords**
✅ View college details
✅ Add or remove colleges from **favorites**
✅ Write and view **reviews** (for registered users)
✅ **Register/Login/Logout** with JWT token-based authentication
✅ **Dark / Light Mode** with preference saved in localStorage
✅ Global state management using **Redux Toolkit**
✅ Clean and responsive UI

---

## 🧠 Tech Stack

| Category           | Technology                            |
| ------------------ | ------------------------------------- |
| Frontend Framework | React.js                              |
| State Management   | Redux Toolkit                         |
| Routing            | React Router DOM                      |
| HTTP Requests      | Axios                                 |
| Styling            | CSS (Custom + Theming)                |
| Persistence        | LocalStorage (for theme & auth token) |

---

## 📁 Folder Structure

```
college-dashboard-frontend/
├─ src/
│  ├─ api/
│  │  └─ axios.js                 # Axios base config
│  ├─ app/
│  │  └─ store.js                 # Redux store setup
│  ├─ components/
│  │  ├─ Navbar/                  # Navbar component
│  │  │  ├─ index.js
│  │  │  └─ index.css
│  │  ├─ CollegeCard/             # Reusable card for colleges
│  │  │  ├─ index.js
│  │  │  └─ index.css
│  │  ├─ Loader.js
│  │  └─ ThemeToggle.js           # Dark/Light mode switch
│  ├─ features/
│  │  ├─ auth/                    # Auth slice (login/register/logout)
│  │  │  └─ authSlice.js
│  │  ├─ colleges/                # College listing & filters
│  │  │  ├─ collegesSlice.js
│  │  │  └─ Colleges.js
│  │  ├─ favorites/               # Add/remove favorites
│  │  │  └─ favoritesSlice.js
│  │  ├─ reviews/                 # Write and view reviews
│  │  │  └─ reviewsSlice.js
│  │  └─ theme/                   # Theme state management
│  │     └─ themeSlice.js
│  ├─ pages/
│  │  ├─ Home.js
│  │  ├─ Login.js
│  │  ├─ Register.js
│  │  ├─ Favorites.js
│  │  ├─ Reviews.js
│  │  └─ Logout.js
│  ├─ App.js                      # Main routes + layout
│  ├─ index.js                    # React root + Provider
│  └─ index.css                   # Global styles
├─ .env                           # API base URL
├─ package.json
└─ README.md
```

---

## ⚙️ Setup & Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/college-dashboard-frontend.git
   cd college-dashboard-frontend
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Set your backend URL in `.env`:**

   ```
   REACT_APP_API_URL=http://localhost:5000
   ```

4. **Run the application:**

   ```bash
   npm start
   ```

5. Open your browser → [http://localhost:3000](http://localhost:3000)

---

## 🌙 Dark & Light Theme

* Users can toggle between **Dark** 🌑 and **Light** ☀️ themes using the theme switch in the Navbar.
* The preference is saved in `localStorage`, so the theme persists after page reloads.

```js
// Example: localStorage theme persistence
localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme");
```

---

## 🔐 Authentication Flow

| Action               | Description                                         |
| -------------------- | --------------------------------------------------- |
| **Register**         | `/register` page creates a new account              |
| **Login**            | `/login` page verifies credentials & stores JWT     |
| **Protected Routes** | `/favorites` & `/reviews` require token             |
| **Logout**           | Clears token & redirects to logout page             |
| **Auto Redirect**    | Logged-in users cannot revisit login/register pages |

**Example Flow:**
→ User visits `/colleges` → Clicks “Add to Favorite”
→ If not logged in → Prompt “Create account to add favorite”
→ After login → Can add/remove colleges from favorites instantly

---

## 🌐 API Integration

All API calls are made using Axios.

Example: **Fetching Colleges**

```js
const resp = await axios.get(`/colleges?location=Hyderabad&course=Computer%20Science`);
```

Example: **Adding Favorite**

```js
await axios.post(`/favorites`, { collegeId }, {
  headers: { Authorization: `Bearer ${token}` }
});
```

---

## 🧩 Redux Store Overview

| Slice              | Purpose                                                |
| ------------------ | ------------------------------------------------------ |
| **authSlice**      | Handles login, registration, logout, token persistence |
| **collegesSlice**  | Fetches and filters colleges                           |
| **favoritesSlice** | Manages favorite colleges                              |
| **reviewsSlice**   | Manages reviews                                        |
| **themeSlice**     | Toggles dark/light mode                                |

Each slice uses **Redux Toolkit's createAsyncThunk** for async requests.

---

## 🚀 Available Scripts

| Command         | Description                 |
| --------------- | --------------------------- |
| `npm start`     | Run app in development mode |
| `npm run build` | Build for production        |
| `npm test`      | Run tests                   |
| `npm run lint`  | Run linting                 |

---

## 🧠 Notes

* If **no colleges found** after applying filters, a “No Colleges Found” message is shown (no server errors).
* Theme is applied globally using Redux state and CSS variables.
* Favorites and reviews require user authentication.
* All API URLs are relative to `REACT_APP_API_URL` from `.env`.

---

## 💡 Example Screens

| Page               | Description                               |
| ------------------ | ----------------------------------------- |
| **Home**           | App introduction with navigation          |
| **Colleges**       | Search, filter, and sort college listings |
| **Favorites**      | View & manage favorite colleges           |
| **Reviews**        | Post and view reviews                     |
| **Login/Register** | Authentication forms                      |
| **Logout**         | Confirmation message                      |

---

## ✅ Conclusion

This frontend is built with scalability and clarity in mind, following modern React + Redux best practices.
You can now connect this frontend with your backend (`college-dashboard-backend`) to have a complete **MERN stack College Dashboard application**.

---
