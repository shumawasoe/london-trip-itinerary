# London Trip Itinerary (New Years 2026–2027)

A lightweight, single-file interactive itinerary and map viewer for a 3-day New Year's trip to London (**Dec 31, 2026 – Jan 2, 2027**). Built with Tailwind CSS, Leaflet, and Jawg Maps.

## Features

* **3-Day Itinerary Tabs:** Quickly switch between **Dec 31, 2026**, **Jan 1, 2027**, and **Jan 2, 2027**.
* **Interactive Synced Map:** Powered by [Leaflet](https://leafletjs.com/) and [Jawg Maps](https://www.jawg.io/). Hovering or clicking any stop in the timeline highlights the matching pin on the map (and vice versa).
* **Route Visualization:** Displays solid lines for walking segments and dashed orange lines for Tube/bus segments.
* **Expandable Panels:** Full-screen expand/collapse toggles for both the timeline list and the map (press `Esc` to exit).
* **Google Maps Integration:** One-click **Open route in Google Maps** link pre-loaded with each day's full route.
* **Client-Side Password Gate:** Configured with a SHA-256 password lock using `sessionStorage` so it stays unlocked during your browser session.
* **Responsive Design:** Adapts cleanly across desktop, tablet, and mobile screens.

## Itinerary Overview

* **Dec 31, 2026:** Whitechapel Gallery → Tower Bridge → Borough Market → Tate Modern → London Eye → Westminster Bridge → Downing Street → St James's Park → Buckingham Palace Garden → City of London
* **Jan 1, 2027:** Whitechapel Gallery → Old Spitalfields Market → Beigel Bake (Brick Lane) → HOKO Cafe → Columbia Road Flower Market → Young V&A → Shoreditch High Street → Old Spitalfields Market → Babel Grill House
* **Jan 2, 2027:** Whitechapel Gallery → Aldgate East → Trafalgar Square → The National Gallery → Lunch near Covent Garden / Bloomsbury → The British Museum

## Hosting

Hosted via **GitHub Pages** directly from the `main` branch (`/ (root)`):

`https://shumawasoe.github.io/london-trip-itinerary/`
