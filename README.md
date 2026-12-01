# Portfolio — Next.js Web App

An earlier version of my personal portfolio. I built this project to experiment with presenting my work and building a portfolio backed by server-side data and integrations.

This is separate from my [current portfolio and CMS](https://github.com/emmanuelpam03/My_Portfolio).

## Tech stack
- Next.js and React
- Tailwind CSS
- Neon PostgreSQL client
- Zod validation
- Resend for email-related functionality
- Motion and Lucide icons

## Project structure
- `app/`: pages, components, server actions, and related logic
- `assets/` and `public/`: images and static files
- `scripts/`: setup utilities

## Run locally
```bash
git clone https://github.com/emmanuelpam03/Portfolio.git
cd Portfolio
pnpm install
pnpm dev
```
Open **http://localhost:3000**. External-service features may need database or email configuration; supply your own credentials privately.

## Why I built it
This project helped me experiment with the structure and functionality of a developer portfolio. I later used that experience to build a more complete portfolio with content management.

[This repository](https://github.com/emmanuelpam03/Portfolio) · [Current portfolio](https://emmanuelpam.work)
