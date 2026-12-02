# Polish Calendar

A React calendar project that displays the months of a selected year, highlights weekends and Polish public holidays, and shows the current date and time. The interface and holiday data are focused on Poland.

> **Project status:** This is a learning project and is still a work in progress. The calendar year currently starts at 2024, and some UI content and date handling may need refinement. It is not presented as a production-ready calendar.

## Features

- Displays all 12 months in a year
- Navigate to the previous or next year
- Highlights weekends
- Loads Polish public holidays using `date-holidays`
- Shows today's date and a live clock
- Built with reusable React components

## Tech stack

- React 18
- JavaScript (ES6+)
- CSS
- [`date-holidays`](https://www.npmjs.com/package/date-holidays)
- Create React App

## Getting started

Requirements: Node.js and npm.

```bash
# Clone the repository
git clone https://github.com/escobarrro/Kalendarz.git
cd Kalendarz

# Install dependencies
npm install

# Start the development server
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available scripts

```bash
npm start     # Start the development server
npm test      # Run tests
npm run build # Build the app for production
```

## Project structure

The interface is split into React components for the calendar header, month grids, and current-date information. Calendar day data is generated in the main calendar component, while Polish holiday dates are provided by `date-holidays`.

## Possible next steps

- Use the current year by default instead of a fixed year
- Add automated tests for month layouts, leap years, and holiday highlighting
- Improve accessibility and responsive layout
- Refine date and time formatting and make the display language configurable
