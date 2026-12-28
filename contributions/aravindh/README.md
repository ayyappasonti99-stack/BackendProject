# Aravindh — source and integration manifest

The original project's [team contribution table](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace#team-members-and-individual-contributions) credits Aravindh with the Phase 1 contracts, milestones, reviews, file handling, and reports. The original Git commits were uploaded under Manikanta's account. This import does not reassign or rewrite those commits.

Source commits (in order):

- [6e9f473](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace/commit/6e9f473) — Module 5
- [a021f30](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace/commit/a021f30) — Module 6
- [88b9f6c](https://github.com/maninaidupspk27-cell/freelance-gig-marketplace/commit/88b9f6c) — Module 7

Files newly introduced by these modules are copied at their original paths at the end of Module 7. Subsequent changes by other contributors are intentionally excluded.

Integration: first assemble the earlier Phase 1 base through Module 4 (original base commit eda3e99). Then run git apply --check contributions/aravindh/shared-files.patch, followed by git apply contributions/aravindh/shared-files.patch, or reconcile with intervening changes manually. Do not re-apply newly added files; they are already present. Original README changes are left upstream because this repository has its own README. Run the Phase 1 test suite only after the required database, auth, configuration, and routes are integrated. The later team fix c18227c is not included here.

## New files
- phase-1-sqlite/src/controllers/contract.controller.js
- phase-1-sqlite/src/controllers/file.controller.js
- phase-1-sqlite/src/controllers/milestone.controller.js
- phase-1-sqlite/src/controllers/report.controller.js
- phase-1-sqlite/src/controllers/review.controller.js
- phase-1-sqlite/src/middleware/upload.middleware.js
- phase-1-sqlite/src/routes/contract.routes.js
- phase-1-sqlite/src/routes/milestone.routes.js
- phase-1-sqlite/src/routes/report.routes.js
- phase-1-sqlite/src/routes/review.routes.js
- phase-1-sqlite/src/utils/csvStream.util.js
- phase-1-sqlite/src/utils/file.util.js
- phase-1-sqlite/tests/module5.test.js
- phase-1-sqlite/tests/module6.test.js
- phase-1-sqlite/tests/module7.test.js

## Shared files (patch only)
- phase-1-sqlite/package-lock.json
- phase-1-sqlite/package.json
- phase-1-sqlite/postman/LG7-Phase1.postman_collection.json
- phase-1-sqlite/src/app.js
- phase-1-sqlite/src/routes/gig.routes.js
- phase-1-sqlite/src/utils/validation.util.js
