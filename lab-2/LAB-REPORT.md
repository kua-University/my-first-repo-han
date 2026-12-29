
# Lab 3: Agile Methodology (Scrum Sprint Simulation)

- **Student:** Hanan Reshad Jemal
- **Repository:** https://github.com/kua-University/my-first-repo-han
- **Branch:** main
- **Trello Board:** https://trello.com/b/sBQj1umF/mock-agile-sprint-lab3

## Board & Workflow Setup
- **Lists:** `Product Backlog`, `Sprint Backlog`, `In Progress`, `Review/QA`, `Done`
- **User Stories:**
  - `US-01`: Student login (email/password + error on invalid login)
  - `US-02`: To-do add, filter, and completion persistence
  - `US-03`: Library catalog search & borrow status
  - `US-04`: Run `eslint.config.mjs` checks on `greet.js` before merge

## Solo Role Rotation Notes
- **Product Owner (PO):** Prioritized `US-01` and `US-04` for the sprint.
- **Scrum Master (SM):** Scoped commitment for a solo sprint and tracked flow across columns.
- **Developer (Dev):** Moved `US-04` through to `Done` and documented the role-rotation comment on the card.
# Lab 3: Agile Methodology (Scrum Sprint Simulation)

- **Student:** Hanan Reshad Jemal
- **Repository:** https://github.com/kua-University/my-first-repo-han
- **Branch:** main
- **Trello Board:** https://trello.com/b/sBQj1umF/mock-agile-sprint-lab3

## Scenario Setup (E-Commerce Project)
- **Scope:** User authentication (login/signup), product listing and search, shopping cart functionality, and order placement and confirmation.

## User Stories (6 Stories, `As a [user], I want [goal], so that [benefit]`)
1. **US-E1 (Must — 5 pts):** As a customer, I want to create an account, so that I can save my preferences and order history.
2. **US-E2 (Must — 3 pts):** As a customer, I want to log in securely, so that I can access my cart and account.
3. **US-E3 (Must — 5 pts):** As a customer, I want to search for products by name, so that I can quickly find what I need.
4. **US-E4 (Must — 5 pts):** As a customer, I want to add and remove items in my shopping cart, so that I can review my purchases before checkout.
5. **US-E5 (Should — 8 pts):** As a customer, I want to place an order and receive confirmation, so that I know my purchase succeeded.
6. **US-E6 (Could — 3 pts):** As a customer, I want to filter search results by category and price, so that I can narrow down options.

## Sprint Planning & Task Breakdown (MoSCoW + Estimates)
- **Prioritization:** Focused Sprint 1 on Must-have stories (`US-E1`–`US-E4`), keeping `US-E5` and `US-E6` queued for the next sprint.
- **Task Breakdown & Estimates (Solo Rotation — PO / SM / Dev):**
  - **US-E1 (5 pts / ~6h):** Design signup form (1h), implement validation (1.5h), connect database (2h), test signup (1.5h).
  - **US-E2 (3 pts / ~3.5h):** Build login endpoint/UI (1.5h), handle invalid-login errors (1h), verify session state (1h).
  - **US-E3 (5 pts / ~5h):** Create product query/search UI (2h), add empty-state handling (1h), test search accuracy (2h).
  - **US-E4 (5 pts / ~5.5h):** Cart state/persistence (2h), quantity/remove controls (1.5h), checkout handoff check (2h).

## Board & Workflow Setup
- **Lists:** `Product Backlog`, `Sprint Backlog`, `In Progress`, `Review/QA`, `Done`
- **Existing Lab Board Stories:** `US-01` (Student login), `US-02` (To-do add, filter, and completion persistence), `US-03` (Library catalog search & borrow status), `US-04` (Run `eslint.config.mjs` checks on `greet.js` before merge — moved to `Done` with role-rotation comment).

## Sprint Review
- **Prioritized Scope & Breakdown:** Defined 6 e-commerce user stories, split the top 4 into actionable tasks with story-point and hour estimates, and mapped board columns.
- **Tracking Tool:** Trello (`https://trello.com/b/sBQj1umF/mock-agile-sprint-lab3`).
- **Challenges Faced:** Context-switching across PO, SM, and Dev responsibilities solo, keeping list names consistent, and avoiding duplicate/stray cards in `Product Backlog`.

## Sprint Retrospective
- **What Went Well:** Clear story formatting, realistic task splits, and getting `LAB-REPORT.md` committed cleanly to `main`.
- **What Could Be Improved:** Estimating QA/edge-case testing earlier and keeping card naming/cleanup disciplined during planning.
- **Action Items for Next Sprint:**
  - Archive any stray `Product Backlog` card on the Trello board before final grading.
  - Add acceptance-criteria checklists to `US-E1`–`US-E4` cards.
  - Carry `US-E5` (order placement & confirmation) and `US-E6` (filtering) into Sprint 2.
