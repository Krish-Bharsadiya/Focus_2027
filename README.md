# Focus list

A small, prioritized to-do checklist built for beating procrastination.

- A "Start here" panel always shows your single most important task
- 10-minute timer: just start, and you're allowed to stop afterward
- Three priority groups: Do first, Do next, If time allows
- Progress bar and dark mode support
- Tasks are saved in your browser (localStorage), so there's no server and no account

It's a single file (`index.html`) with no dependencies and no build step.

## Run it locally

Open `index.html` in any browser.

## Host it free on GitHub Pages

1. Create a new repository on GitHub (for example `focus-list`).
2. Upload `index.html` and `README.md`, or push them:
   ```
   git init
   git add .
   git commit -m "Add focus list"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/focus-list.git
   git push -u origin main
   ```
3. In the repository, open **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. After a minute, your app is live at `https://YOUR-USERNAME.github.io/focus-list/`.

## Notes

- Tasks live in each browser separately, so they don't sync between devices.
- Your commits track changes to the code, not to your task list.
