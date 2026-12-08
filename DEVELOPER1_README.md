# PlacementManager — Developer 1

This folder contains **only Developer 1's deliverables** for the PlacementManager team project.

## Included files

- `DEVELOPER1_index.html` — Placement Analytics Dashboard page
- `DEVELOPER1_dashboard.css` — shared design system and dashboard styling
- `DEVELOPER1_dashboard.js` — shared storage, eligibility, scoring, ranking, shortlist contracts, common navbar/footer and dashboard renderer

## Run locally

1. Extract the ZIP.
2. Open the extracted `PlacementManager_Developer1` folder in VS Code.
3. Install/use the VS Code **Live Server** extension.
4. Right-click `DEVELOPER1_index.html` and choose **Open with Live Server**.
5. Bootstrap is loaded from its CDN, so an internet connection is required.

## Expected sample output

- Total students: 6
- Eligible: 4
- Not eligible: 2
- Ranking: Sneha 92.00, Rahul 82.50, Priya 71.00, Meena 66.00

The six sample records are seeded only when `placementmanager_students` does not exist in localStorage.

## Team integration contract

Developers 2 and 3 should copy their own page and page-specific JS/CSS files into the same project root and `css/` / `js/` folders. Their HTML pages must:

- Load Bootstrap 5.3.3 CSS.
- Load `DEVELOPER1_dashboard.css` before their page-specific CSS.
- Set `data-page="students"` or `data-page="shortlist"` on the body.
- Include `<div id="commonNavbar"></div>`, `<div id="pageMessage"></div>` and `<div id="commonFooter"></div>`.
- Load `DEVELOPER1_dashboard.js` before their page-specific JavaScript.
- Use the shared localStorage keys and shared functions in `DEVELOPER1_dashboard.js`; do not redefine them.

All pages must be served from the same Live Server origin for localStorage to be shared.

## Shared functions available to teammates

`initStorage`, `getStudents`, `saveStudents`, `getShortlistedIds`, `saveShortlistedIds`, `getShortlistLimit`, `getEligibility`, `calculateScore`, `getRankedStudents`, `getIneligibleStudents`, `getDepartmentStats`, `searchStudents`, `getRankedShortlist`, `reconcileShortlist`, `toggleShortlist`, `setShortlistLimit`, `appendTextRow`, and `showMessage`.

Storage keys are defined in `KEYS`:
- `placementmanager_students`
- `placementmanager_shortlisted`
- `placementmanager_shortlist_limit`

Do not use `localStorage.clear()` as part of application startup.
