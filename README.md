# <p align="center">🍿 usePopcorn</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-blue?logo=react" alt="React 19" />
  <img src="https://img.shields.io/badge/API-OMDb-fcc419" alt="OMDb API" />
  <img src="https://img.shields.io/badge/Storage-localStorage-green" alt="localStorage" />
  <img src="https://img.shields.io/badge/Hooks-Custom-orange" alt="Hooks" />
</p>

---

**usePopcorn** is a sleek, modern React application that transforms how you track your cinematic journey. Search thousands of movies, dive into detailed plots, and build your ultimate watched list—all with a seamless, keyboard-optimized interface.

---

## 🚀 Key Features

### 🔍 Powerful Search

Experience real-time movie discovery powered by the OMDb API. Results appear as you type (3+ characters), giving you instant access to global cinema.

### ⭐ Interactive Ratings

Your opinion matters! Rate movies on a 1–10 scale using our custom, hand-crafted Star Rating component. See your rating persist alongside official IMDB scores.

### 📋 Personal Film Library

Manage your "Watched" collection with ease.

- **Persistent Storage**: Thanks to `localStorage`, your list is safe even if you refresh or close the tab.
- **Dynamic Stats**: Automatically calculates your personal viewing statistics (average ratings, total runtime).

### ⌨️ Optimized Workflow

Keyboard enthusiasts will love the accessibility:

- **`Enter`**: Instant focus on the search bar.
- **`Esc`**: Quickly exit movie details and return to your list.

---

## 🛠️ Technical Excellence

### Mastered Custom Hooks

The app's logic is cleanly encapsulated into three core custom hooks:

- **`useMovies(query)`**: Manages complex API fetching, including loading states and request abortion (race condition safety).
- **`useLocalStorageState(initial, key)`**: A powerful abstraction that syncs your app's state with the browser's storage effortlessly.
- **`useKey(key, action)`**: A clean, reusable way to bind keyboard shortcuts to specific UI actions.

### Modern React Patterns

- **Component Composition**: Uses 'children' props for maximum layout flexibility.
- **State Management**: Sophisticated use of standard Hooks and custom wrappers.
- **Cleanup Patterns**: Ensures zero memory leaks or ghost event listeners.

---

## 🏁 Quick Start

1. **Clone & Enter**

   ```bash
   git clone https://github.com/Mohamed-Alkafory/usePopcorn.git && cd usePopcorn
   ```

2. **Install & Run**

   ```bash
   npm install && npm start
   ```

3. **Enjoy!**
   Open [http://localhost:3000](http://localhost:3000) and start exploring.

---

## 🎓 Learning Journey

This project was built as part of my professional front-end development path. I developed this application while following **Jonas Schmedtmann's** highly acclaimed course:

> **[The Ultimate React Course 2025: React, Next.js, Redux & More](https://www.udemy.com/course/the-ultimate-react-course/)**

Through this project, I masterfully applied:

- **Advanced State Management**: Lifting state, derived state, and the specialized `useLocalStorageState` pattern.
- **The Power of Effects**: Handling side effects, API integration, and cleanups using `useEffect`.
- **Custom Hook Logic**: Encapsulating complex behavior into reusable primitives like `useMovies` and `useKey`.
- **Component Composition**: Building a flexible UI architecture using the `children` prop pattern to avoid "prop drilling".

---

<p align="center">Built with ❤️ by Mohamed Hamed</p>
