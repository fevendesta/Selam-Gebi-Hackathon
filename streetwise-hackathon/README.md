# Streetwise Addis

## General Description
Streetwise Addis is a night-safety map for Addis Ababa. Users can view and report local hazards (broken streetlights, open trenches, flooding, isolated stretches) and active late-night spots, using landmark names people actually navigate by.

## Development Roles
* Rediet Leul: Engineering
* Meron Getachew: UI/UX + Engineering
* Feven Desta: UI/UX + Engineering

## Technologies Used
* JavaScript: the app's logic. It saves pins, stores the landmarks and text, and caches the map for offline use.
* JSX (React): the screen. It builds the map, sidebar, menu and forms.
* CSS: the design. It sets colors, layout and fonts.
* HTML: the starting page that loads the app.
* JSON: the list of libraries the project needs.
* Markdown: this README, which explains the project and how to run it.
* Tools: Vite (build tool), Leaflet + OpenStreetMap (free map, no API key needed), React Router (navigation).

## Problems We're Solving
* Many streets in Addis Ababa are unsafe at night because of broken streetlights, open trenches, seasonal flooding and isolated stretches.
* Women and other pedestrians have no easy way to find safer routes or see recent reports from their neighborhood.

## Advantages
* Community-sourced reports that anyone can add
* Landmark jump (Bole Medhanialem, Megenagna, Mexico, Meskel Square, Piassa, 4 Kilo) for quick navigation
* No API keys or billing needed
* Map tiles are cached for offline-friendly use
* All UI text is in one file, ready for Amharic, Afaan Oromo, Tigrinya and Somali

## Solution
* Users can drop pins to report hazards and active late-night spots.
* Users can browse reports near them on an interactive map of Addis Ababa.
* Pins are currently saved in the browser (localStorage), so the app works without a backend.
