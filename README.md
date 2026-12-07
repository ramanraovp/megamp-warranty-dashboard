# Megamp Battery Warranty Claims Dashboard

A self-contained warranty operations dashboard and one-page backend architecture proposal for **Megamp Industries**.

**Live Site:** https://ramanraovp.github.io/megamp-warranty-dashboard/

## Deliverables

| File | Description |
| --- | --- |
| [`index.html`](index.html) | Single-page HTML/CSS/JS dashboard opening directly in a browser |
| [`proposal.pdf`](proposal.pdf) | One-page backend & data design proposal (PostgreSQL, Azure hosting, flow diagram, schema, RBAC) |
| [`notes.txt`](notes.txt) | Future improvements and AI tools used |

## Dashboard Features

- **15 Sample Claims:** Preloaded in-memory warranty claims (`WC-1001` through `WC-1015`) with serial, model, city, date, and status.
- **Live Summary Cards:** Real-time counts for **Total Claims**, **New**, **Inspection**, **Approved**, and **Rejected**.
- **Search & Status Filter:** Filter simultaneously by claim number or battery serial and status (`All Statuses`, `New`, `Inspection`, `Approved`, `Rejected`), with a `Reset Filters` action on empty results.
- **Stage Workflow:** Enforces valid transitions (`New` -> `Inspection` -> `Approved` / `Rejected`) and updates summary cards and table rows immediately.
- **Responsive Design:** Adapts cleanly across desktop and mobile viewports.

## Running Locally

Open `index.html` directly in any modern web browser — no build step or backend server required.
