# Conference Event Planner

A front-end web application built as part of the IBM Front-End Development coursework to plan conference events by selecting rooms, equipment, and meal options with live cost calculation.

## Overview

Event organizers can configure a conference setup step by step—choosing venue spaces, adding audio/visual or presentation equipment, and selecting catering/meal packages—while viewing real-time totals and summaries before finalizing their selections.

## Features

- **Conference Room Selection:** Browse available rooms, view capacities/pricing, and adjust quantities or selections.
- **Equipment Add-ons:** Select presentation and event equipment (such as projectors, microphones, or screens) and update quantities dynamically.
- **Meal & Catering Options:** Choose meal packages and calculate costs based on attendee count or selected items.
- **Live Cost & Summary View:** Track subtotal and overall event costs automatically as selections change.
- **Responsive UI:** Built for desktop and mobile viewports using modern CSS / styling utilities.

## Tech Stack

- **UI Library:** React
- **State Management:** Redux Toolkit (update if using React Context / local state)
- **Styling:** HTML5, CSS3 (update if using Bootstrap, Tailwind, or CSS Modules)
- **Tooling:** Node.js, npm, Git & GitHub

## Project Structure

```text
conference-event-planner/
├── public/
├── src/
│   ├── components/      # UI components (rooms, equipment, meals, summary/modal)
│   ├── store/           # Redux store and slices (if applicable)
│   ├── data/            # Mock data for rooms, equipment, and meals
│   ├── App.jsx          # Main application component
│   └── main.jsx         # Application entry point (or index.js)
├── package.json
└── README.md
