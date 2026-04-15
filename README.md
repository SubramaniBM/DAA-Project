# AlgoBoss — DAA Algorithm Visualizer

An interactive, step-by-step visualizer for **Design and Analysis of Algorithms (DAA)** concepts. Built as a single-page HTML application with a premium dark-mode interface.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)

---

## ✨ Features

- **Step-by-step visualization** with play, pause, step forward & backward controls
- **Custom input support** — enter your own arrays, targets, weights, and values
- **Live complexity analysis** — dynamically computes Big-O for your input size
- **Execution log** — real-time trace of each algorithmic step, dynamically updating when stepping forward or backward
- **Theory panel** — recurrence relations, best/avg/worst case breakdown
- **Responsive dark UI** — built with Tailwind CSS, Lucide Icons, and JetBrains Mono

---

## 🧠 Algorithms Implemented

| Algorithm | Strategy | Time Complexity |
|---|---|---|
| **Maximum Subarray** | Divide & Conquer | O(n log n) |
| **Binary Search** | Decrease & Conquer | O(log n) |
| **0/1 Knapsack** | Dynamic Programming | O(n × W) |

---

## 🚀 Getting Started

No build step needed. Just open the HTML file in any modern browser:

```bash
# Clone the repo
git clone https://github.com/<your-username>/DAA-Project.git
cd DAA-Project

# Open in browser
start algorithm_visualizer.html    # Windows
open algorithm_visualizer.html     # macOS
xdg-open algorithm_visualizer.html # Linux
```

> **Note:** An internet connection is required on first load (for Tailwind CSS CDN, Google Fonts, and Lucide Icons).

---

## 🎮 How to Use

1. **Select an algorithm** from the sidebar
2. **Enter custom input** in the right panel (or use defaults)
3. Click **Run** to generate the visualization steps
4. Use the **playback controls** to step through:
   - ⏪ Step Back
   - ▶️ Play / Pause
   - ⏩ Step Forward
   - 🔄 Reset
5. Adjust **speed** with the slider
6. Watch the **execution log** and **theory panel** for live insights

---

## 📂 Project Structure

```
DAA-Project/
├── algorithm_visualizer.html   # Entire application (single file)
├── README.md                   # This file
└── .gitignore
```

---

## 🛠 Tech Stack

- **HTML5** — Structure
- **Vanilla JavaScript** — All algorithm logic, state management, and rendering
- **Tailwind CSS** (CDN) — Styling
- **Lucide Icons** — UI iconography
- **Google Fonts** — Inter & JetBrains Mono typography

---

## 📝 Algorithm Details

### Maximum Subarray (Divide & Conquer)
Finds the contiguous subarray with the largest sum by recursively dividing the array in half and computing the maximum crossing sum at each level.  
**Recurrence:** `T(n) = 2T(n/2) + Θ(n)`

### Binary Search (Decrease & Conquer)
Searches a sorted array by repeatedly halving the search interval. Compares the middle element to the target and eliminates one half each iteration.  
**Recurrence:** `T(n) = T(n/2) + Θ(1)`

### 0/1 Knapsack (Dynamic Programming)
Finds the maximum value achievable within a weight capacity using a bottom-up DP table. Each cell represents the optimal value for a subset of items at a given capacity.  
**Recurrence:** `dp[i][w] = max(val[i] + dp[i-1][w-wt[i]], dp[i-1][w])`

---

## 👥 Authors

DAA Mini Project

---

## 📄 License

This project is for educational purposes.
