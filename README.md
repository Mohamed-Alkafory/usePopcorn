# 🍿 usePopcorn

A React movie search and tracking app that lets you search for movies, view details, rate them, and build a personal watched list — all persisted in your browser's localStorage.

**Built with:** React 19 · OMDb API · Custom Hooks · localStorage

## ✨ Features

- **🔍 Movie Search** — Search the OMDb database in real-time (triggers after 3+ characters)
- **📄 Movie Details** — View poster, plot, cast, director, genre, and IMDB rating for any movie
- **⭐ Star Rating** — Rate movies on a 1–10 scale with an interactive star widget
- **📋 Watched List** — Track movies you've watched with your personal ratings
- **💾 Persistent Storage** — Your watched list is saved to localStorage and survives page reloads
- **⌨️ Keyboard Shortcuts** — Press **Enter** to focus search, **Escape** to close movie details
- **📊 Statistics** — See averages for IMDB rating, your rating, and runtime across your watched list

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher)

### Installation

```bash
# Clone the repository
git clone https://github.com/Mohamed-Alkafory/usePopcorn.git

# Navigate to the project
cd usePopcorn

# Install dependencies
npm install

# Start the development server
npm start
```

The app will open at [http://localhost:3000](http://localhost:3000).

## 🏗️ Project Structure

```
src/
├── App.js                  # Main app + all UI components
├── StarRating.js           # Reusable interactive star rating component
├── useMovies.js            # Custom hook — fetches movies from OMDb API
├── useLocalStorageState.js # Custom hook — syncs state with localStorage
├── useKey.js               # Custom hook — global keyboard shortcut listener
├── index.js                # Entry point
└── index.css               # Styles
```

## 🧩 Custom Hooks

| Hook                                 | Purpose                                                                                  |
| ------------------------------------ | ---------------------------------------------------------------------------------------- |
| `useMovies(query)`                   | Fetches search results from OMDb API with abort controller for race condition prevention |
| `useLocalStorageState(initial, key)` | Drop-in `useState` replacement that reads/writes to localStorage                         |
| `useKey(key, action)`                | Attaches a global keydown listener with proper cleanup on unmount                        |

## 🛠️ Built With

- [React 19](https://react.dev/) — UI library
- [OMDb API](http://www.omdbapi.com/) — Movie data
- [Create React App](https://create-react-app.dev/) — Project scaffolding
