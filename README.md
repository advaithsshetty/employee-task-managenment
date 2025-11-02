# Employee Task Management

## Features

* **Authentication & Roles**

  * Demo login for `Admin`, `Manager`, and `Employee`
  * Role-based menu & page access
* **Dashboard**

  * Metrics: projects, tasks, completed, pending
* **Projects & Tasks**

  * CRUD projects & tasks
  * Task types, priorities
* **User Management** (Admin only)

  * Add/remove users, toggle status
* **Settings**

  * Dark/light theme (Material UI theme provider)
* **Persistence**

  * LocalStorage keeps data between refreshes
* **Tech**

  * React + Vite
  * Material UI + MUI Icons
  * React Context Api

---

## Demo Users

| Role     | Email                                               | Password    |
| -------- | --------------------------------------------------- | ----------- |
| Admin    | [admin@demo.com](mailto:admin@demo.com)       | admin123    |
| Manager  | [manager@demo.com](mailto:manager@demo.com)   | manager123  |
| Employee | [employee@demo.com](mailto:employee@demo.com) | employee123 |

---

## Installation

```bash
git clone https://github.com/advaithsshetty/employee-task-managenment.git
cd employee-task-managenment

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

---

## 🛠️ Scripts

* `npm run dev` – start Vite dev server
* `npm run build` – build production app
* `npm run preview` – preview built app

---

## 📂 Project Structure

```bash
src/
 ├─ components/
 ├─ context/
 ├─ App.jsx
 ├─ main.jsx
```
