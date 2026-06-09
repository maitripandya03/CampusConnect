# How this website works (simple guide)

## The big picture

Think of the project like a **restaurant**:

- **Your web browser** (Chrome, Edge, etc.) is the **customer**. You only see the **menu and tables** — that is the **website** (the colorful pages).
- A small program on your computer called the **server** is the **kitchen**. It receives orders, saves information, and sends answers back. You do not “see” it; it runs in a black window called **Terminal**.
- **MongoDB** is the **filing cabinet** where names, passwords, and complaints are stored.

All three must work together for login and reports to function.

---

## What you need on your computer

1. **Node.js** — lets you run this project. [Download Node.js](https://nodejs.org/) (LTS version is fine).
2. **MongoDB** — the filing cabinet software. Either install it on your PC or use a free cloud account (MongoDB Atlas).

---

## How to start everything (easiest way)

Do this **once** from the **main project folder** (the one that contains `client` and `server`):

1. Open a terminal in that folder.
2. Run:
   - `npm install`
   - `npm run install:all`
3. Copy `server\.env.example` to `server\.env` and open `server\.env` in Notepad.
   - Set **JWT_SECRET** to any long random text (letters and numbers).
   - Set **MONGODB_URI** to your MongoDB address (the example file shows a simple local one).
4. Start **MongoDB** on your computer (if you use local MongoDB).
5. Run:
   - `npm run dev`

Wait until you see **no big red errors**. Then open your browser and go to:

**http://localhost:5173**

(If that address does not open, read the terminal — it might say another port like **5174** or **5175**. Use exactly what it prints.)

The **kitchen** (API) usually runs at **http://localhost:5000** — you do not need to open that in the browser for normal use; the website talks to it for you.

---

## If something fails

| Problem | What to try |
|--------|----------------|
| “Cannot connect” / login never works | Make sure **MongoDB** is running and `MONGODB_URI` in `server\.env` is correct. |
| Port already in use | Close old terminal windows, or run `npm run dev:clean` from the main folder (if your project has that script). |
| Page is blank or wrong | Use the **exact** link the terminal shows (port 5173, 5174, etc.). |

---

## Who logs in where

| Who | Address in the browser |
|-----|-------------------------|
| Student | `http://localhost:5173/login` (after the site opens) |
| Staff | `http://localhost:5173/login/staff` |
| Admin | `http://localhost:5173/login/admin` |

The first time you start the server, it can create **demo** admin and staff accounts using the emails and passwords listed in `server\.env` (see the example file).

---

## Words you might see (in plain English)

- **localhost** — “this same computer,” not the internet.
- **Port** — a door number. **5173** is for the website; **5000** is for the kitchen (API).
- **Terminal** — a text window where you type commands to start the project.
- **.env** — a small text file with secret settings (passwords for the database connection, etc.). Do not share it publicly.

---

## Looking at your data (MongoDB Compass)

If you install **MongoDB Compass**, you can open the **same** `MONGODB_URI` string from `server\.env`, connect, and click the database named **cprs** to see saved users and complaints — like opening a drawer in the filing cabinet.

That is optional; you only need it if you want to **look at** the raw data.
