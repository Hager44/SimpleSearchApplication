# User Search App

A React + TypeScript application that fetches users from an external API and allows searching/filtering by name, username, or email.

## Features

- Fetches user data from [JSONPlaceholder](https://jsonplaceholder.typicode.com/users) on mount
- Search by name, username, or email
- Graceful fallback to local data when the network is unavailable
- Fully typed with TypeScript

## Tech Stack

- React 19
- TypeScript
- Vite

## Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Project Structure

```
src/
├── App.tsx           # Root component
├── SearchInput.tsx   # Search input with user list
├── main.tsx          # App entry point
└── vite-env.d.ts     # Vite type declarations
```
