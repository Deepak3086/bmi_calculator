# Ex06 – BMI Calculator using React Router


## Aim

To create a BMI calculator using React Router.

## Algorithm

| Step | Description |
|------|-------------|
| 1. State Initialization | Manage the current page (Home or Calculator) using React Router. |
| 2. User Input | Accept weight and height inputs from the user. |
| 3. BMI Calculation | Calculate the BMI based on user input. |
| 4. Categorization | Classify the BMI result into Underweight, Normal weight, Overweight or Obesity. |
| 5. Navigation | Navigate between pages using React Router. |

## BMI Categories

| BMI | Category |
|-----|----------|
| Below 18.5 | Underweight |
| 18.5 – 24.9 | Normal weight |
| 25 – 29.9 | Overweight |
| 30 and above | Obesity |

## Tech Stack

React 18, React Router DOM v6, Vite

## Project Structure

```
bmi-calculator/
├── index.html
├── package.json
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── index.css
    ├── components/
    │   └── Navbar.jsx
    ├── pages/
    │   ├── Home.jsx
    │   ├── Calculator.jsx
    │   └── NotFound.jsx
    └── utils/
        └── bmi.js
```

## Setup

```bash
npm create vite@latest bmi-calculator -- --template react
cd bmi-calculator
npm install
npm install react-router-dom
npm run dev
```

Open http://localhost:5173

## Program

### src/main.jsx

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App.jsx";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);
```

### src/App.jsx

```jsx
import { Routes, Route } from "react-router-dom";
import Navbar from "./components/Navbar.jsx";
import Home from "./pages/Home.jsx";
import Calculator from "./pages/Calculator.jsx";
import NotFound from "./pages/NotFound.jsx";

export default function App() {
  return (
    <>
      <Navbar />
      <main className="container">
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/calculator" element={<Calculator />} />
          <Route path="*" element={<NotFound />} />
        </Routes>
      </main>
    </>
  );
}
```

### src/components/Navbar.jsx

```jsx
import { NavLink } from "react-router-dom";

export default function Navbar() {
  const linkClass = ({ isActive }) => (isActive ? "nav-link active" : "nav-link");

  return (
    <nav className="navbar">
      <span className="brand">BMI Calculator</span>
      <div className="nav-links">
        <NavLink to="/" end className={linkClass}>
          Home
        </NavLink>
        <NavLink to="/calculator" className={linkClass}>
          Calculator
        </NavLink>
      </div>
    </nav>
  );
}
```

### src/utils/bmi.js

```js
// BMI = weight (kg) / height (m)^2
export function calculateBMI(weightKg, heightCm) {
  const heightM = heightCm / 100;
  return weightKg / (heightM * heightM);
}

export function getCategory(bmi) {
  if (bmi < 18.5) return { label: "Underweight", className: "underweight" };
  if (bmi < 25) return { label: "Normal weight", className: "normal" };
  if (bmi < 30) return { label: "Overweight", className: "overweight" };
  return { label: "Obesity", className: "obese" };
}
```

### src/pages/Home.jsx

```jsx
import { Link } from "react-router-dom";

const CATEGORIES = [
  { label: "Underweight", range: "Below 18.5" },
  { label: "Normal weight", range: "18.5 – 24.9" },
  { label: "Overweight", range: "25 – 29.9" },
  { label: "Obesity", range: "30 and above" },
];

export default function Home() {
  return (
    <section className="card">
      <h1>Check your Body Mass Index</h1>
      <p>
        BMI compares your weight with your height. Enter both on the calculator
        page to see which category you fall into.
      </p>

      <table className="table">
        <thead>
          <tr>
            <th>Category</th>
            <th>BMI</th>
          </tr>
        </thead>
        <tbody>
          {CATEGORIES.map((c) => (
            <tr key={c.label}>
              <td>{c.label}</td>
              <td>{c.range}</td>
            </tr>
          ))}
        </tbody>
      </table>

      <Link to="/calculator" className="btn">
        Open calculator
      </Link>
    </section>
  );
}
```

### src/pages/Calculator.jsx

```jsx
import { useState } from "react";
import { calculateBMI, getCategory } from "../utils/bmi.js";

export default function Calculator() {
  const [weight, setWeight] = useState("");
  const [height, setHeight] = useState("");
  const [result, setResult] = useState(null);
  const [error, setError] = useState("");

  const handleCalculate = () => {
    const w = parseFloat(weight);
    const h = parseFloat(height);

    if (!w || !h || w <= 0 || h <= 0) {
      setResult(null);
      setError("Enter a weight and height greater than 0.");
      return;
    }

    const bmi = calculateBMI(w, h);
    setError("");
    setResult({ bmi, ...getCategory(bmi) });
  };

  const handleReset = () => {
    setWeight("");
    setHeight("");
    setResult(null);
    setError("");
  };

  return (
    <section className="card">
      <h1>BMI Calculator</h1>

      <label htmlFor="weight">Weight (kg)</label>
      <input
        id="weight"
        type="number"
        min="0"
        placeholder="e.g. 65"
        value={weight}
        onChange={(e) => setWeight(e.target.value)}
      />

      <label htmlFor="height">Height (cm)</label>
      <input
        id="height"
        type="number"
        min="0"
        placeholder="e.g. 170"
        value={height}
        onChange={(e) => setHeight(e.target.value)}
      />

      <div className="actions">
        <button className="btn" onClick={handleCalculate}>
          Calculate
        </button>
        <button className="btn secondary" onClick={handleReset}>
          Reset
        </button>
      </div>

      {error && <p className="error">{error}</p>}

      {result && (
        <div className={`result ${result.className}`}>
          <p className="bmi-value">{result.bmi.toFixed(1)}</p>
          <p className="bmi-category">{result.label}</p>
        </div>
      )}
    </section>
  );
}
```

### src/pages/NotFound.jsx

```jsx
import { Link } from "react-router-dom";

export default function NotFound() {
  return (
    <section className="card">
      <h1>Page not found</h1>
      <p>The page you asked for does not exist.</p>
      <Link to="/" className="btn">
        Back to home
      </Link>
    </section>
  );
}
```

### src/index.css

```css
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  background: #f2f5f7;
  color: #1c2b33;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 24px;
  background: #0f4c5c;
  color: #fff;
}
.brand { font-weight: 700; font-size: 1.1rem; }
.nav-links { display: flex; gap: 8px; }
.nav-link {
  color: #cfe3e8;
  text-decoration: none;
  padding: 6px 12px;
  border-radius: 6px;
}
.nav-link:hover { background: rgba(255, 255, 255, 0.12); }
.nav-link.active { background: #fff; color: #0f4c5c; font-weight: 600; }

.container { max-width: 480px; margin: 32px auto; padding: 0 16px; }

.card {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
}
h1 { margin-top: 0; font-size: 1.5rem; }

label { display: block; margin: 14px 0 6px; font-weight: 600; }
input {
  width: 100%;
  padding: 10px 12px;
  font-size: 1rem;
  border: 1px solid #b8c5cc;
  border-radius: 8px;
}
input:focus { outline: 2px solid #0f4c5c; border-color: transparent; }

.actions { display: flex; gap: 10px; margin-top: 20px; }
.btn {
  display: inline-block;
  padding: 10px 18px;
  background: #0f4c5c;
  color: #fff;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  text-decoration: none;
  cursor: pointer;
}
.btn:hover { background: #0b3844; }
.btn.secondary { background: #e3eaee; color: #1c2b33; }
.btn.secondary:hover { background: #d3dde3; }

.table { width: 100%; border-collapse: collapse; margin: 16px 0 20px; }
.table th, .table td { text-align: left; padding: 8px; border-bottom: 1px solid #e3eaee; }

.error { color: #b3261e; margin-top: 14px; }

.result { margin-top: 20px; padding: 16px; border-radius: 10px; text-align: center; }
.bmi-value { font-size: 2.4rem; font-weight: 700; margin: 0; }
.bmi-category { margin: 4px 0 0; font-size: 1.1rem; font-weight: 600; }
.result.underweight { background: #dbeafe; color: #1e40af; }
.result.normal { background: #dcfce7; color: #166534; }
.result.overweight { background: #fef3c7; color: #92400e; }
.result.obese { background: #fee2e2; color: #991b1b; }
```

## Output

### Home Page
<img width="1552" height="907" alt="image" src="https://github.com/user-attachments/assets/d8e2e6a8-c122-436c-8210-4950007f0960" />


### Calculator Page
<img width="1553" height="905" alt="image" src="https://github.com/user-attachments/assets/184e37da-14dc-4b8b-95da-46b0f5fe5031" />


### BMI Result
<img width="1560" height="915" alt="image" src="https://github.com/user-attachments/assets/b5169a76-34c2-401a-addb-2c15bc3cdc22" />


## Result

The program for creating a BMI Calculator using React Router is executed successfully.
