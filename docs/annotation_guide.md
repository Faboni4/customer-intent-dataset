# Customer Support Intent Annotation Guidelines

## 1. Objective
Classify incoming customer support messages into five mutually exclusive intent categories to enable automated ticket routing.

---

## 2. Intent Definitions
### `ORDER_STATUS`
* **Criteria:** Customer is asking about the location, transit status, or expected arrival time of an existing order.

### `TECH_ISSUE`
* **Criteria:** Customer reports software bugs, app crashes, authentication/password failures, or system tracking anomalies.

### `REFUND`
* **Criteria:** Customer explicitly requests a refund, return, or reimbursement for a defective or unwanted item.

### `PRODUCT_QUESTION`
* **Criteria:** Customer asks about specific item attributes such as hardware specs, sizing, availability, or features.

### `OTHER`
* **Criteria:** General feedback, gratitude, or non-product inquiries (such as physical store locations).

---

## 3. Multi-Intent Priority Hierarchy
If there are two requests, label the one stated first.

