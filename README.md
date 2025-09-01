# DataVinci Assignment

This project is a submission for the **DataVinci Frontend Assignment**.  
It is built with **ReactJS** and covers two main tasks:  

1. Responsive Layout implementation (Desktop & Mobile)  
2. Nested Checkbox component with correct parent-child logic  

---

## 🚀 Features

### Task 1: Responsive Layout
- Implemented the provided Figma design for **Desktop** and **Mobile**.
- **Mobile-first approach**: styles start from small screens, then scale up.
- Layout uses **Flexbox** and **CSS Grid** for proper alignment.
- Navigation bar collapses into a hamburger menu on smaller screens.
- Product page includes:
  - Product images
  - Title, description, reviews
  - Pricing and subscription options
  - Beauty Bundle section
  - Delivery details
  - UMF Scale and Taste Profile

### Task 2: Nested Checkbox Component
- "Select All" checkbox selects or deselects everything.
- Parent checkboxes (like **Fruits** or **Vegetables**) toggle their children.
- Child checkboxes update the parent state:
  - **All children selected** → Parent is checked  
  - **No children selected** → Parent is unchecked  
  - **Some children selected** → Parent is indeterminate  

---

## 🧩 Logic Explanation

### Responsive Layout
- **Breakpoints**:  
  - Desktop: `>1024px`  
  - Mobile: `<768px`  
- **Desktop** uses multiple columns for product details.  
- **Mobile** collapses everything into a single-column layout.  
- Handled using **media queries**, Flexbox, and Grid.

### Nested Checkbox
- Implemented with a **tree-like data structure**.  
- **Downward update**: Selecting a parent checks or unchecks all children.  
- **Upward update**: Selecting children updates the parent state (checked, unchecked, or indeterminate).  
- "Select All" acts as a root parent that controls all categories.  
- Logic managed using **React state and event handlers**.

---

## 📱 Responsive Design
- Tested on multiple screen sizes using Chrome DevTools.  
- Verified spacing, typography, and alignment against the Figma design.  

---

## 🛠️ Tech Stack
- ReactJS  
- CSS (Flexbox + Grid)  
- React Hooks for state management  

---

## ▶️ Demo Includes
1. Desktop layout matching the Figma design.  
2. Mobile layout with hamburger navigation.  
3. Nested checkbox with correct behavior for:
   - Select All  
   - Parent checkboxes  
   - Child checkboxes with indeterminate state  

---

## 📂 Installation

Clone the repository:
```bash
git clone https://github.com/mounika-2510/Datavinci-Assignment.git
cd Datavinci-Assignment

---

Install dependencies:
npm install

---
Run locally:
npm start

The app will be available at http://localhost:5173.