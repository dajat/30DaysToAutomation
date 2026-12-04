# 📘 30 Days to Automation  
*A 30‑day journey to design, build, and refine automation frameworks for two fictional applications: a Banking Platform and an E‑Commerce Shop.*

---

## 🚀 Overview  
This project documents a 30‑day challenge focused on building end‑to‑end automation frameworks from scratch. The goal is to simulate real‑world QA automation work by designing scalable, maintainable, and modular test frameworks for:

- **Fictional Bank App** – user authentication, account management, transfers, and transaction history  
- **Mini Shop Project** – product browsing, cart operations, checkout flow, and order validation  

Each day introduces new tasks, enhancements, or refactoring steps to evolve the frameworks into production‑ready systems.

---

## 🧱 Project Structure  

```
30DaysToAutomation/
│
├── Bank-Project/
│   ├── tests/
│   ├── pages/
│   ├── utils/
│   ├── config/
│   └── README.md
│
├── Mini-Shop-Project/
│   ├── tests/
│   ├── pages/
│   ├── utils/
│   ├── config/
│   └── README.md
│
└── README.md  (this file)
```

---

## 🎯 Goals of the Challenge  
- Build two complete automation frameworks using modern tools  
- Practice clean architecture: Page Object Model, utilities, config management  
- Implement CI/CD‑ready test suites  
- Learn version control workflows (branching, rebasing, PRs)  
- Document progress daily  
- Produce portfolio‑ready automation projects

---

## 🛠️ Tech Stack  
### **Core Tools**
- **Playwright** or **Selenium** (depending on project)
- **Node.js / JavaScript** or **Python** (your chosen language)
- **Git & GitHub** for version control
- **Allure** or **HTML Reports** for test reporting

### **Framework Features**
- Page Object Model (POM)
- Environment‑based configuration
- Test data management
- Reusable utilities (API helpers, waits, selectors)
- CI‑friendly structure

---

## 📅 30‑Day Breakdown  
### **Week 1 – Foundations**
- Set up repo, folder structure, and tooling  
- Create basic smoke tests  
- Implement POM and environment configs  

### **Week 2 – Core Features**
- Add functional test coverage  
- Build utilities (API clients, data generators)  
- Introduce reporting and logging  

### **Week 3 – Advanced Automation**
- Add parallel execution  
- Add API + UI hybrid tests  
- Integrate mocks/stubs where needed  

### **Week 4 – Polish & CI/CD**
- Refactor for scalability  
- Add GitHub Actions workflows  
- Finalize documentation  
- Prepare demo videos or screenshots  

---

## 🏦 Banking App – Test Coverage  
- Login & authentication  
- Account overview  
- Fund transfers  
- Transaction history  
- Profile updates  
- Error handling & validation  

---

## 🛒 Mini Shop Project – Test Coverage  
- Product listing & filtering  
- Product detail pages  
- Add to cart  
- Cart updates  
- Checkout flow  
- Order confirmation  

---

## 📈 CI/CD Integration  
The project includes (or will include):  
- GitHub Actions workflows  
- Automated test runs on pull requests  
- Test reports uploaded as artifacts  
- Branch protection rules  

---

## 📚 Documentation  
Each project folder contains its own README with:  
- Setup instructions  
- How to run tests  
- Framework architecture  
- Example test cases  

- [Engineering challenges](docs/engineering-challenges.md) covers framework design decisions, trade-offs, and remaining work.
- [Troubleshooting and root cause analysis](docs/troubleshooting-and-rca.md) records historical CI and test repairs.

---
