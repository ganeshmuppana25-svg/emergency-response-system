# Emergency Response Management System (ERMS)

A frontend-only emergency response management interface that simulates real-time incident tracking and vehicle dispatch using interactive maps.

## Key Features

- Interactive map display using Leaflet.js with OpenStreetMap tiles
- Incident reporting and tracking dashboard
- Vehicle location simulation with live marker updates
- LocalStorage-based data persistence for incidents and vehicle positions
- Responsive design with separate landing page and dashboard views

## Technology Stack

- **Frontend:** HTML, CSS, Vanilla JavaScript
- **Maps:** Leaflet.js, OpenStreetMap
- **Testing:** smoke-test.js (automated browser tests)
- **Package Management:** npm (package.json)

## Local Setup

1. Open `index.html` directly in a browser (no server required for static files)
2. For testing: run `npm install` then `node smoke-test.js`

## Limitations

- **Frontend-only:** No backend server or database; all data persists only in browser LocalStorage
- **Simulation only:** Vehicle tracking, incident dispatch, and location updates are simulated, not real
- **No AI integration:** No machine learning or AI-based incident classification
- **No real SMS/email:** No actual notification system; alerts are simulated
- **Demo:** https://emergency-response-system-theta.vercel.app/
