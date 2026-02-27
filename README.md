# 📊 React Analytics Dashboard — Volt UI + Bootstrap 5

I forked the Volt React dashboard template and turned it into something I actually
wanted to build: a fully data-driven admin interface that connects to a REST API,
with reusable components, real Chart.js visualizations, and a clean component architecture.

The base template gave me the UI skeleton. The interesting work was making it alive.

---

## What the dashboard looks like (ASCII)

```
┌─────────────────────────────────────────────────────────────────┐
│  ⚡ Dashboard          [🔔 3]  [👤 Abderrahmane]               │
├──────────────┬──────────────────────────────────────────────────┤
│              │                                                   │
│  📌 Overview │   ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  📦 Products │   │ Revenue  │ │  Orders  │ │   Users      │   │
│  🧾 Orders   │   │ $24,600  │ │   182    │ │    1,240     │   │
│  👥 Users    │   │ ▲ 12.4%  │ │ ▲ 8.1%  │ │  ▲ 3.2%     │   │
│  📈 Reports  │   └──────────┘ └──────────┘ └──────────────┘   │
│  ⚙️ Settings │                                                   │
│              │   ┌─────────────────────────┐ ┌───────────────┐ │
│              │   │  Revenue Chart (Line)   │ │  Top Products │ │
│              │   │   ▁▂▃▅▄▆▇█▆▅▃▄▅▇      │ │  1. Product A │ │
│              │   │  Jan ──────────── Dec  │ │  2. Product B │ │
│              │   └─────────────────────────┘ │  3. Product C │ │
│              │                               └───────────────┘ │
│              │   ┌─────────────────────────────────────────┐   │
│              │   │         Recent Transactions Table       │   │
│              │   │  Date     | Customer  | Amount | Status │   │
│              │   │  2024-11  | Alice     | $320   | ✅ Paid │   │
│              │   │  2024-11  | Bob       | $120   | ⏳ Pend │   │
│              │   └─────────────────────────────────────────┘   │
└──────────────┴──────────────────────────────────────────────────┘
```

---

## Tech stack & what I customized

**Base**: Volt React Dashboard (open-source template by Themesberg, React + Bootstrap 5)

**What I built on top:**

- Connected every component to real API data via `useEffect` + `fetch` hooks
- Built a centralized `ApiService` class to manage base URL, auth headers, and error handling
- Added JWT auth flow: login page → token stored in state → `PrivateRoute` wrapper
- Replaced all static mock data with async-loaded data + loading skeletons
- Built 3 custom Chart.js components: `LineChart`, `BarChart`, `DonutChart` — all configurable via props
- Added `DataTable` component with client-side sorting, filtering, and pagination
- Dark/light mode toggle that persists in `localStorage`

---

## Component architecture

```
src/
│
├── components/
│   ├── charts/
│   │   ├── LineChart.jsx       ← revenue over time
│   │   ├── BarChart.jsx        ← orders by category
│   │   └── DonutChart.jsx      ← traffic sources
│   │
│   ├── tables/
│   │   └── DataTable.jsx       ← sort + filter + paginate
│   │
│   ├── widgets/
│   │   └── StatCard.jsx        ← KPI card with trend %
│   │
│   └── layout/
│       ├── Sidebar.jsx
│       └── Navbar.jsx
│
├── pages/
│   ├── DashboardPage.jsx
│   ├── ProductsPage.jsx
│   ├── OrdersPage.jsx
│   └── LoginPage.jsx
│
├── services/
│   └── ApiService.js           ← base URL, auth headers, error handling
│
└── hooks/
    ├── useAuth.js
    └── useFetch.js             ← reusable data fetching hook
```

---

## Running locally

```bash
git clone https://github.com/elouafi-abderrahmane-2002/volt-react-dashboard.git
cd volt-react-dashboard
npm install
npm start
# → http://localhost:3000
```

Point it at your own backend by editing `src/services/ApiService.js`:
```js
const BASE_URL = 'http://localhost:8081/api/v1';  // your Spring Boot / Laravel API
```

---

## What surprised me about React

The data-driven component model is genuinely elegant once it clicks. Passing data as props
and letting components re-render when state changes feels natural — until you have deeply
nested components that all need the same data, and you realize you need to think about
state lifting and context early, not as an afterthought.

The other lesson: Chart.js inside React requires careful lifecycle management.
If you don't destroy the chart instance before re-creating it, you get "Canvas already
in use" errors. Handling this properly with `useEffect` cleanup functions taught me
a lot about how React manages the DOM.

---

*Final-year engineering project — ENSET Mohammedia, Big Data & Cloud Computing*
*By **Abderrahmane Elouafi** · [LinkedIn](https://www.linkedin.com/in/abderrahmane-elouafi-43226736b/) · [Portfolio](https://my-first-porfolio-six.vercel.app/)*
