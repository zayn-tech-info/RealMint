# RealMint

RealMint is a real estate web application for browsing properties, viewing property details, and estimating ownership costs. This repository contains the frontend MVP.

Live demo: https://real-mint.vercel.app

## Features

- Home page with featured property listings
- Property listing pages with search and filters
- Property details page
- Fractional ownership calculator for estimating the cost of owning a share of a property
- Reusable listing cards and layout components

## Tech stack

- React with Vite
- Tailwind CSS
- React Router

## How it works

The single-page app in `frontend/` renders listings from local data, routes between home, listings, and details views, and runs the ownership calculation in the browser.

## Getting started

```bash
cd frontend
npm install
npm run dev
```
