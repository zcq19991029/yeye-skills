---
name: quiz-pages-release
description: Release updates for the local GitHub Pages qualification-quiz app with an accurate local timestamp, cache version, deployment check, and visible version verification.
---

# Quiz Pages Release

Use for building, extending, repairing, or releasing browser-based practice sites. The current reference project is `C:\Users\25466\Desktop\codex项目\出卷子`.

For product architecture, interaction design, local-data boundaries, AI behavior, question-bank imports, and prior failure modes, read [the project playbook](references/qualification-quiz-playbook.md) before editing a related practice site. Apply its patterns when they fit the new product; adapt the subject matter, visual language, and data model to the actual request.

When a release, repair, or feature upgrade yields a reusable, verified lesson, update this skill or its playbook in the same working session. Record the concrete invariant and verification that prevent the observed failure; do not add speculative rules for one-off preferences.

Immediately before committing, run `rtk node scripts/stamp-release.mjs`. It reads the computer's local time at that moment and updates the visible version, asset cache keys, and data cache key together. Do not invent, reuse, or hand-edit a release time.

After stamping, run `rtk git status --short` and stage every file changed by the stamp script together with the feature files. In this project, the visible right-corner version is in `app.js` and cache-busted asset references are in `index.html`; do not stage only selected UI files and leave either stamped file uncommitted. Before reporting completion, wait for the Pages workflow, then fetch the site with a unique query parameter and verify both the index cache key and the visible `app.js` version match the stamped time.

Before pushing, run JavaScript syntax checks for changed JS files and `rtk git diff --check`. Push only after those checks pass. Then wait for the GitHub Pages workflow to complete successfully.

In the final report, give the stamped version printed by the script. Ask the user to use the sidebar's “检查更新” action only if their page still shows a different version. Browser refreshes must preserve localStorage, so no study progress is cleared.
