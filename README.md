# GitHub Repository Finder

A lightweight, production-ready micro-app built with React and TypeScript that allows users to search for GitHub repositories, bookmark their favorites, and filter the results. This project emphasizes modern development practices, performance optimization, and clean architecture.

![App Screenshot](./screenshot.png)  
*A placeholder for a screenshot of the application's interface*

---

## 📑 Table of Contents
- [Features](#-features)
- [Tech Stack & Libraries](#-tech-stack--libraries)
- [Getting Started](#-getting-started)
- [Available Scripts](#-available-scripts)
- [Architectural Decisions & Best Practices](#-architectural-decisions--best-practices)
- [License](#-license)

---

## ✨ Features
- ⚡ **Debounced Live Search:** Fetches repository data from the GitHub API as you type, with a debounce mechanism to prevent excessive API calls and avoid rate-limiting.  
- 🔖 **Persistent Bookmarking:** Users can bookmark their favorite repositories. All bookmarks are saved to localStorage and persist across page reloads.  
- 💾 **Persistent Search State:** The last search term and its results are also persisted, so the application state is fully restored on a browser refresh.  
- 🔄 **Smart Filtering:** A simple toggle allows users to filter the view to show either all search results or only their bookmarked items.  
- 💯 **User Experience Feedback:** The UI provides clear "Typing..." and "Searching..." indicators, along with robust error handling, to keep the user informed of the application's state.  
- 🚀 **Optimized Performance:** Utilizes React.memo on list items to prevent unnecessary re-renders, ensuring a smooth experience even with rapid user input.  
- 📱 **Responsive Design:** The UI is built with a responsive grid that adapts cleanly to different screen sizes, from mobile to desktop.  

---

## 🛠️ Tech Stack & Libraries
- **Framework:** React (with TypeScript)  
- **Build Tool:** Vite  
- **Data Fetching & Caching:** TanStack Query v5  
- **Global State Management:** Zustand  
- **Styling:** Plain CSS with a modern, responsive layout  

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or later)  
- npm or yarn  

### Installation
```bash
# Clone the repository
git clone https://github.com/your-username/your-repo-name.git

# Navigate to the project directory
cd your-repo-name

# Install dependencies
npm install

# Run the development server
npm run dev
```

## 🏛️ Architectural Decisions & Best Practices

This project was built with a focus on modern React architecture and performance.

---

### 1. State Management with Zustand
Instead of relying solely on local component state (`useState`), this project uses **Zustand** for global state management. This provides several advantages:

- **Separation of Concerns:** All logic related to bookmarks and search history is decoupled from the UI, making the `App` component cleaner and more focused.  
- **Persist Middleware:** Zustand's `persist` middleware handles all `localStorage` interactions automatically. This eliminates the need for manual `useEffect` hooks to read from or write to storage, reducing boilerplate and potential bugs.  
- **Performance:** Zustand is optimized to prevent unnecessary re-renders by default. Components only re-subscribe to the specific parts of the store they use.  

---

### 2. Data Fetching with TanStack Query
All interactions with the GitHub API are managed by **TanStack Query**, which is designed to handle server state.

- **Declarative & Automatic:** Simplifies data fetching, caching, and background updates.  
- **Robust State Handling:** Provides dedicated states like `isFetching` and `isError` out of the box, making it easy to build a responsive and informative UI.  
- **Caching:** Automatically caches API responses. If you search for the same term again, results are served instantly from the cache while a fresh copy is fetched in the background.  

---

### 3. Performance Optimization
- **React.memo:** The `RepoCard` component is wrapped in `React.memo`. This prevents all 30 cards from re-rendering every time the user types a character in the search box, which would otherwise be a significant performance bottleneck.  
- **Debouncing:** The search input is debounced to ensure API calls are only made when the user has paused typing. This conserves GitHub API rate limits and provides a smoother user experience.  



---

## ⚖️ Trade-offs

### Zustand vs. Redux Toolkit or Context API
- **Decision:** I chose **Zustand** for its simplicity and minimal boilerplate.  
- **Trade-off:** For a larger application with more complex state transitions and middleware needs, **Redux Toolkit** might have provided a more structured (but more verbose) solution. Compared to React's built-in **Context API**, Zustand offers superior performance out-of-the-box by preventing re-renders of components that don't use a specific piece of state.  

### localStorage for Persistence
- **Decision:** Using **localStorage** is simple and requires no backend.  
- **Trade-off:** Bookmarks are tied to a single browser on a single device. A full-stack solution would store bookmarks in a backend database, allowing them to sync across devices for a logged-in user.  

### Plain CSS vs. a UI Library
- **Decision:** I used **plain CSS** to keep the project lightweight and dependency-free.  
- **Trade-off:** This provides maximum control but requires more time and effort for styling. Using a utility-first framework like **Tailwind CSS** or a component library like **MUI** would have significantly sped up development but would also have added to the bundle size and introduced another dependency.  

---

## 🔮 Possible Next Steps

- **Pagination or Infinite Scroll:** The app currently shows only the first 30 results. Add pagination buttons or infinite scroll to load more repositories.  
- **Authentication with GitHub:** Implement OAuth to allow users to sign in with GitHub. This would increase the API rate limit (from 60 → 5,000 requests/hour) and enable user-specific features.  
- **Backend Storage for Bookmarks:** With authentication, bookmarks could be saved to a backend database (e.g., Firebase Firestore, Supabase) instead of localStorage, syncing across devices.  
- **Advanced Filtering and Sorting:** Add UI controls to sort repositories by stars, forks, last updated, and filter by language.  
- **Unit and Integration Testing:** Introduce **Vitest** with React Testing Library to test components and hooks, ensuring long-term robustness and maintainability.  

