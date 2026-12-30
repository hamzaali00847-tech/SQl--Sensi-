# SQL Sensi

SQL Sensi is a desktop app for asking questions about a database in plain English. It writes the SQL for you, runs it safely, and shows results, query plans and charts. It works with SQLite, MySQL and PostgreSQL.

**Built with:** Electron, Next.js 14, React 18, TypeScript, Chart.js, and Groq for the AI features.

## How to run

### 1. Install the requirements

- [Node.js](https://nodejs.org) 22 or newer
- [Git](https://git-scm.com)
- pnpm 8:

```bash
npm install -g pnpm@8
```

Use pnpm 8, because the lockfile was made with it.

### 2. Download the project

```bash
git clone https://github.com/hamzaali00847-tech/SQl--Sensi-.git
cd SQl--Sensi-
```

### 3. Install the packages

```bash
pnpm install
```

### 4. Add your Groq API key

The AI features need a free key from [console.groq.com](https://console.groq.com). Everything else works without one.

Create a file named `.env` in the project folder with this line:

```env
GROQ_API_KEY=your_groq_api_key_here
```

The file must be named `.env`, not `.env.local`. Never commit it. `.env.example` lists the optional settings.

### 5. Start the app

```bash
pnpm dev
```

This starts the Next.js server on port 3000 and then opens the desktop window. The first start is slower because Electron is downloaded and the pages are compiled. Use the desktop window, not the browser: the app's features do not work in a browser tab.

## First use

1. Register an account. The first account becomes the administrator. Passwords need at least 8 characters, with an uppercase letter, a lowercase letter and a number.
2. Open **Connections** and choose a SQLite `.db` file, or enter your MySQL or PostgreSQL details.
3. Open **Ask AI** and type a question, or write SQL yourself in **SQL Editor**.

No sample database is included, so use one of your own.

## Build a Windows installer

```bash
pnpm build:app
```

The installer is created in the `dist` folder.

> **Warning:** the build copies your `.env` file into the installer, so anyone who has the installer can read your API key. Do not share an installer that was built with a real key.

## Other commands

| Command | What it does |
|---|---|
| `pnpm test` | Runs all tests |
| `pnpm type-check` | Checks the TypeScript types |
| `pnpm lint` | Checks the code style |

## Common problems

| Problem | Fix |
|---|---|
| `pnpm` is not recognized | Run `npm install -g pnpm@8`, then open a new terminal |
| "AI is not configured" | Check `GROQ_API_KEY` in `.env`, then restart the app |
| Port 3000 is already in use | Close the other program using port 3000, then run `pnpm dev` again |
| The desktop window does not open from the VS Code terminal | Run `pnpm dev` from a normal PowerShell or Command Prompt window |
