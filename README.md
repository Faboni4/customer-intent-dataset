# Customer Support Intent Classification Dataset

## Project Overview
A multi-class **Intent Classification** dataset of e-commerce and customer support messages annotated in **Label Studio**. Designed to simulate real-world support ticket routing. This dataset captures both single-intent queries and tricky multi-intent edge cases (such as combining a refund request with a delivery inquiry).

* **Annotation Tool:** Label Studio
* **Task Type:** Multi-Class Intent Classification (Customer Support Routing)
* **Export Format:** CSV
* **Intent Classes:** `ORDER_STATUS`, `TECH_ISSUE`, `REFUND`, `PRODUCT_QUESTION`, `OTHER`

---

## Annotation Preview
![Label Studio Intent Preview](examples/Intent-Screenshot)

---

## Intent Label Schema

| Intent Label | Definition | Dataset Example |
| :--- | :--- | :--- |
| **`ORDER_STATUS`** | Inquiries regarding shipping progress, delivery timelines, or missing packages. 
| **`TECH_ISSUE`** | Bug reports, app crashes, login/account errors, or system tracking discrepancies.
| **`REFUND`** | Requests for money back, returns, or compensation for damaged goods.
| **`PRODUCT_QUESTION`** | Pre-purchase questions about product specs, features, compatibility, or sizing.
| **`OTHER`** | General compliments, store location inquiries, or messages outside core support categories.

---

## Key Annotation Guidelines & Edge Cases
Full labeling standards are documented in [`docs/annotation_guide.md`](docs/annotation_guide.md). Key priority rules applied during annotation:
* **Multi-Intent Priority:** When a customer asks two questions in one message.
* **System Discrepancies as `TECH_ISSUE`:** Cases where automated tracking conflicts with reality. 
* **Store Inquiries vs. Product Specs:** Questions about physical branch locations. 

---

## Repository Structure
* `data/intent_annotations.csv` — Annotated support messages exported from Label Studio.
* `docs/annotation_guide.md` — Intent definitions, priority hierarchy, and edge-case rules.
* `examples/preview.png` — Visual screenshot of the labeling interface in Label Studio.
