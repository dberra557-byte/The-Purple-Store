# The Purple Store

A simple React e-commerce application with **Test-Driven Development (TDD)**, automated testing, and a **CI/CD pipeline to Vercel** using GitHub Actions.

This project demonstrates modern front-end best practices: clean components, automated unit and integration tests, and automated deployment.

---

## Features

- **Product Listing** – Display products with name, price, and add-to-cart button.
- **Cart System** – Add products to a cart and see updates in real-time.
- **Test Coverage** – Includes unit tests for components and an integration test for cart functionality.
- **CI/CD Pipeline** – Automatically builds, tests, and deploys the app to Vercel on every push to `main`.

---

## Tech Stack

- React 18
- React Testing Library + Jest
- GitHub Actions for CI/CD
- Vercel for deployment

---

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/the-purple-store.git
cd the-purple-store
2. Install dependencies
Bash
Copy code
npm install
3. Run the app locally
Bash
Copy code
npm start
Open http://localhost:3000� to view it in your browser.
4. Run tests
Bash
Copy code
npm test
CI/CD Pipeline
This project uses GitHub Actions:
CI: Runs unit and integration tests on every push to main.
CD: Deploys the application to Vercel only if tests pass.
Vercel Setup
Add these secrets to your GitHub repository:
VERCEL_TOKEN – Your personal Vercel token
VERCEL_ORG_ID – Vercel organization ID
VERCEL_PROJECT_ID – Vercel project ID
Once set up, any push to main will trigger automated deployment.
Project Structure
Copy code

src/
├─ components/
│ ├─ ProductCard.jsx
│ └─ Cart.jsx
├─ App.jsx
├─ index.js
└─ __tests__/
   ├─ ProductCard.test.jsx
   ├─ Cart.test.jsx
   └─ App.test.jsx
.github/workflows/main.yml
package.json
