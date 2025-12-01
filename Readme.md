# 🌍 SmartVoyager+ — Intelligent Travel Planner

*Autocomplete • Autocorrect • Abbreviation Expansion • Route Optimization • Streamlit UI*

SmartVoyager+ is an interactive, DSA-powered travel-planning system that intelligently assists users in selecting cities, destinations, preferences, and computing the **optimal travel route** across multiple stops. The project integrates **Trie-based autocomplete**, **hashmap abbreviation expansion**, **Levenshtein-based autocorrect**, and **graph algorithms (Dijkstra + TSP)** inside a modern Streamlit interface.

This README summarizes the system design, algorithms, dataset, and usage instructions, based on the project report  and the application codebase .

---

## 🚀 Features

### 🔤 Smart Input Assistance

Every input field supports:

* **Autocomplete (Trie)**
* **Abbreviation expansion (HashMap)**
* **Typo correction (Levenshtein edit distance)**
* **Ranked suggestions (popularity + edit distance scoring)**

### 🗺️ Multi-Destination Trip Planning

* Supports **1–5 destinations**
* Computes the **optimal visiting order** using an exact TSP solver for small k (≤5)
* Uses **Dijkstra’s algorithm** for shortest path between cities
* Displays leg-wise distance and reconstructed paths

### 🍽️ Enriched Travel Information

* Shows **famous meals** of selected cities
* Displays live previews of selections and resolved names

### 💡 Streamlit Interface

* Clean, responsive UI
* Suggestion chips for quick selection
* Session-state based input handling
* Live preview panel showing:

  * selected cities
  * meals
  * generated route
  * preferences

---

## 🧠 System Architecture (DSA Overview)

| Component             | Data Structure / Algorithm  | Purpose                        |
| --------------------- | --------------------------- | ------------------------------ |
| Autocomplete          | **Trie**                    | Fast prefix lookup             |
| Abbreviation handling | **HashMap**                 | Constant-time expansion        |
| Autocorrect           | **Levenshtein DP**          | Error-tolerant input           |
| Ranking engine        | **Heap (priority ranking)** | Top-k best suggestions         |
| Route graph           | **Adjacency list**          | City-to-city distance modeling |
| Shortest path         | **Dijkstra’s Algorithm**    | Leg-wise optimal paths         |
| Route ordering        | **Permutation-based TSP**   | Exact optimal sequence (≤ 5)   |

---

## 📂 Project Structure

```
SmartVoyager+/
│
├── smartvoyager_plus_app.py      # Main Streamlit application
├── smartvoyager_plus_dataset.csv # Consolidated dataset
├── README.md                     # Project documentation
└── project_report.docx           # Full academic report
```

---

## 📊 Dataset Overview

The dataset includes:

* **Cities** (Full name, abbreviation, connections, distances)
* **Popularity scores**
* **Famous meals**
* **Airlines, hotels, activities, modes**
* **Abbreviations for common travel terms**

Graph edges (Connected_Cities → Distances_km) build the weighted adjacency list.

---

## 🛠️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd SmartVoyager+
```

### 2. Install dependencies

```bash
pip install streamlit pandas
```

(Your code uses only built-in libraries + pandas and Streamlit.)

### 3. Ensure the dataset file is present

Place:

```
smartvoyager_plus_extended_dataset.csv
```

in the project folder root.

### 4. Run the app

```bash
streamlit run smartvoyager_plus_app.py
```

---

## 🖥️ How to Use

1. Enter **source city**
2. Add up to **5 destinations** using:

   * typing
   * autocomplete suggestions
   * abbreviation expansion
3. Select preferences:

   * mode
   * airline
   * season
   * activity
   * hotel
   * meal type
   * budget
   * companion
4. Click **“Plan my trip”**
5. View:

   * optimal route
   * step-by-step legs
   * famous meals
   * distance summary
   * preferences summary

---

## 🧪 Algorithms Used

### 1. Trie Autocomplete

Efficient prefix search to show possible matches as the user types.

### 2. Levenshtein Edit Distance

Corrects spelling mistakes and ranks suggestions when no direct prefix match exists.

### 3. Popularity-Based Ranking

A composite score:

```
score = popularity * 10 – edit_distance * 5
```

### 4. Dijkstra’s Algorithm

Used between every pair of nodes (source + destinations).

### 5. Exact TSP (Brute Force for ≤5)

Enumerates all permutations to compute the optimal order.

---

## 🧩 Example Output

* Optimal route order
* Total distance in km
* Per-leg path and distance
* Famous meals
* Preferences summary

---

## 🔍 Limitations

* TSP exact approach scales only to **≤ 5 destinations**
* Dataset graph is sparse → some cities may be disconnected
* Edit-distance fallback is expensive for very large datasets
* No real-time API integration (flights, trains, prices)

---

## 📘 Future Enhancements

* Map visualization (Folium / PyDeck)
* Faster autocorrect (BK-tree, SymSpell)
* Heuristic TSP for >5 destinations
* Expand dataset graph with more edges
* Export itinerary as PDF
* Add user personalization

---

