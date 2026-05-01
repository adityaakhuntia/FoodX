# 🛵 FoodX — Delivery Route Optimizer

A futuristic, animated delivery route optimizer for food delivery partners — built entirely in a single HTML file.

---

## ✨ Features
- **Shortest Route Algorithm** — Uses Dijkstra's algorithm and Nearest Neighbor TSP for optimal routing.
- **Live Animated Map** — Canvas-based city graph with animated route drawing and live rider tracking.
- **Order Management** — Select orders, toggle urgency, and calculate distances instantly.
- **Zero Dependencies** — Pure HTML, CSS, and JS. No build step required.

## 🧠 How it Works
FoodX extracts restaurant and customer node pairs from selected orders. It uses Nearest Neighbor TSP to determine the stop order and Dijkstra's Algorithm to find the shortest sub-paths between stops, animating the final route on a canvas map.

## 🚀 Getting Started
Simply open the `index.html` file in any modern browser to use the application. No installation needed!
Alternatively, you can serve it locally using Python (`python -m http.server 8080`) or Node (`npx serve .`).

## 🕹️ Usage
1. Open `index.html`.
2. Click on order cards in the left panel to select them.
3. Click **⚡ Compute Route** to see the optimal delivery path animated on the map.
4. View distance, ETA, and other metrics in the stats dashboard.
5. Use **↺ Reset** to clear and start a new route.

## 🔧 Customization
All logic, styling, and markup are contained in the single `index.html` file. You can easily add new orders or map nodes by modifying the `ORDERS` array and `BASE` object directly in the JavaScript section.

## 📄 License
Distributed under the MIT License.
