# Task Notes App (`practice`)

A simple file-based task/notes web application built with **Express 5**, **EJS**, and **Tailwind CSS** (via CDN). Tasks are stored as `.txt` files inside the `files/` directory using Node's built-in `fs` module.

## Features

- View all saved task files on the home page
- Create a new task (title spaces are removed and saved as `<title>.txt`)
- Read the contents of any task file
- Rename existing task files

## Tech Stack

- **Runtime:** Node.js (CommonJS)
- **Server:** Express `^5.2.1`
- **Templating:** EJS `^6.0.1`
- **Styling:** Tailwind CSS (`@tailwindcss/browser@4` CDN)
- **Storage:** Local filesystem (`./files/`)

## Project Structure

```text
.
├── files/                 # Stored task files (.txt)
├── public/                # Static assets
│   ├── images/
│   ├── javascripts/
│   └── stylesheets/
├── views/
│   ├── index.ejs          # Home page (create form + task list)
│   ├── show.ejs           # Task detail view
│   └── edit.ejs           # Rename file form
├── index.js               # Express server and routes
├── package.json
└── package-lock.json
```

.....