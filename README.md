# Join – Task Management App

A collaborative task management application built with Angular and Firebase. Organize work on a Kanban board, manage contacts, and track progress in real time.

## Features

- **Kanban Board** – Drag tasks through columns: To Do, In Progress, Await Feedback, Done
- **Task Management** – Create tasks with description, due date, priority, subtasks, and assignees
- **Contact Management** – Add and edit contacts with email and phone number
- **Summary Dashboard** – Quick overview of current task status
- **Authentication** – Secure login with Firebase Auth and route guards

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Angular 20 |
| UI | Angular Material + SCSS |
| Backend | Firebase (Firestore + Auth) |
| Reactive | RxJS |
| Language | TypeScript 5.9 |

## Getting Started

### Prerequisites

- Node.js ≥ 18
- Angular CLI: `npm install -g @angular/cli`

### Installation

```bash
npm install
```

### Development Server

```bash
ng serve
```

Open [http://localhost:4200](http://localhost:4200) in your browser. The app reloads automatically on file changes.

### Build

```bash
ng build
```

Production build output is written to `dist/`.

### Tests

```bash
ng test
```

Runs unit tests via [Karma](https://karma-runner.github.io).

## Project Structure

```
src/
├── app/
│   ├── auth/           # Login & auth guard
│   ├── board/          # Kanban board
│   ├── contacts/       # Contact management
│   ├── add-task/       # Task creation
│   ├── summary/        # Dashboard overview
│   └── shared/         # Shared components & services
├── styles/             # Global SCSS styles
public/
└── assets/             # Icons & fonts
```

## Firebase Setup

This app requires a Firebase project with Firestore and Authentication enabled. To run it yourself, create a project in the [Firebase Console](https://console.firebase.google.com) and replace the Firebase config in `src/app/app.config.ts` with your own credentials.
