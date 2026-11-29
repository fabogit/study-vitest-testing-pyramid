# vitest-testing-pyramid

> A comprehensive testing laboratory and pedagogical monorepo deconstructing unit, integration, asynchronous, mock, and headless DOM testing using Vitest and Jest.

**Inception (First Commit):** `2022-06-20` • **Batch / Horizon:** `batch-2021-2022` • **Architecture Domain:** `Automated Testing Pyramid / Vitest & Jest`

---

## 📌 Architecture & Overview

`vitest-testing-pyramid` is structured as a progressive curriculum and benchmarking suite designed to master modern automated testing methodologies in the JavaScript and TypeScript ecosystems. Built during the initial emergence of Vite-native testing, it contrasts legacy Jest paradigms with Vitest's instant HMR-driven test execution.

The codebase is partitioned into 7 modular testing laboratories that isolate specific levels of the automated testing pyramid:

```
vitest-testing-pyramid/
├── 03_testing-basics              # Unit test mechanics, AAA pattern, input validation
│   ├── basic-testing-frontend     # Browser vanilla JS calculation testing
│   ├── basic-testing-nodejs       # CommonJS Node runtime unit testing
│   └── basic-testing-nodejs-esm   # Native ECMAScript Modules (ESM) unit testing
├── 04_good-tests                  # Clean test design, deterministic boundary assertions
├── 05_integration-tests           # Component integration pipelines & cross-module flow
├── 06_advanced-testing-concepts   # Asynchronous promises, callbacks & lifecycle hooks
├── 07_spies-mocks                 # Function spies, mock implementations & side-effect verification
├── 08_more-mocking                # Module-level mocking, filesystem abstraction & side-effects
└── 09_testing-the-DOM             # Headless browser testing using Happy DOM virtual environment
```

* **Context:** Engineering reference laboratory created to benchmark Vitest against Jest across frontend, backend, and headless DOM environments.
* **Key Patterns:**
  * **Arrange-Act-Assert (AAA):** Standardized three-phase test execution structure ensuring clean separation of setup, execution, and verification.
  * **Test Doubles Hierarchy:** Systemic application of Spies, Stubs, and Mocks (`vi.fn()`, `vi.spyOn()`, `vi.mock()`).
  * **Headless Virtual DOM Simulation:** Evaluating browser UI mutations in a Node.js process using `happy-dom` without heavy browser binary overhead.
  * **Asynchronous Lifecycle Orchestration:** Deterministic test state reset via `beforeEach`, `afterEach`, `beforeAll`, and `afterAll` hooks.

---

## 🛠 Tech Stack

* **Test Runners & Frameworks:** Vitest 0.15.x, Jest paradigms
* **DOM Emulation:** `happy-dom` 5.3.1
* **Runtime Environments:** Node.js (>= 16), ECMAScript Modules (ESM), CommonJS
* **Utilities & Tooling:** `jsonwebtoken` 8.5.1, `http-server` 14.1.1

---

## ✨ Features & Endpoints

* **Unit Testing Foundations:** Rigorous testing of pure math functions, string parsers, and defensive validation assertions.
* **Asynchronous Testing Patterns:** Promise resolution, rejection assertion (`rejects.toThrow()`), and callback verification.
* **Mocking & Spy Infrastructure:** Interception of filesystem I/O (`fs.promises`), authentication token generation (`jwt.sign`), and network fetches.
* **DOM Component Testing:** Simulating user clicks, modal dialog visibility, form submissions, and DOM error message injections.

### Modular Test Suites

| Module Directory | Testing Scope | Environment |
|---|---|---|
| `03_testing-basics` | Unit tests, input transformations, boundary exceptions | Node.js |
| `04_good-tests` | Isolated behavior testing, single-assertion validation | Node.js |
| `05_integration-tests` | Multi-unit data flows, parser-to-validator pipelines | Node.js |
| `06_advanced-testing-concepts` | Async promises, async/await errors, lifecycle hooks | Node.js |
| `07_spies-mocks` | Function spying, argument inspection, JWT generation | Node.js (ESM) |
| `08_more-mocking` | Deep module interception, filesystem mocking | Node.js (ESM) |
| `09_testing-the-DOM` | HTML DOM tree inspection, event listeners, UI assertions | `happy-dom` |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 16.0.0`
* npm `>= 8.0.0`

### Installation & Execution

Because each laboratory is an independent workspace module, install dependencies and execute tests within the target module:

```bash
# Clone the repository
git clone https://github.com/fabogit/study-vitest-testing-pyramid.git
cd study-vitest-testing-pyramid

# Example 1: Run unit testing basics
cd 03_testing-basics/basic-testing-frontend
npm install
npm test

# Example 2: Run DOM integration tests with Happy DOM
cd ../../09_testing-the-DOM
npm install
npm test
```

### Running in Watch Mode

```bash
# Launch interactive watch mode with instant HMR test updates
npm run test:watch
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
