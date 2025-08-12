# 📽️ Knitflix — Your Personal Movie Browser

Welcome to Knitflix, a responsive Angular application that lets users browse movies, view details, manage their favorites, and update their profile—all with a clean, intuitive UI.

## 🚀 Features

🔍 Browse a curated list of movies

🎬 View movie details including genre, director, and synopsis

❤️ Add or remove favorite movies

👤 Register, log in, and manage your user profile

🧠 Dialog-based UI for genre and director info

🌈 Responsive design with Angular Material

## 🛠️ Technologies Used
| Frontend | Backend |
| --- | --- |
| Angular	| Node.js + Express |
| Angular Material |	MongoDB (via Mongoose) |
| TypeScript |	JWT Authentication |
| RxJS	| CORS-enabled REST API |

## 📦 Installation & Setup
1. Clone the Repository
```bash
git clone https://github.com/KamilaKnits/myFlix-Angular-client.git
cd myFlix-Angular-client
```
2. Install Dependencies
```bash
npm install
```
3. Run Locally
```bash
ng serve
Visit http://localhost:4200 in your browser.
```

## 🌐 Deployment
GitHub Pages
```bash
ng build --base-href "https://KamilaKnits.github.io/myFlix-Angular-app/"
npx angular-cli-ghpages --dir=dist/myFlix-Angular-app
```
## Backend
The backend is deployed on Heroku and handles user authentication, movie data, and favorites.

🔐 Make sure your Heroku backend has proper CORS settings to allow requests from GitHub Pages.

## 🧵 Developer Notes
- Favorite movie status syncs across views

- Profile updates reflect instantly

- Dialogs are modular and reusable

- Error handling is built-in for smoother UX
