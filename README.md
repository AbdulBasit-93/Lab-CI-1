# Lab 1 - CI pipeline (GitHub Actions)

## Upload these to a NEW PUBLIC repo (Add file > Upload files):
- app.js
- app.test.js
- package.json
- .github/workflows/ci.yml   (create the folders when uploading: type ".github/workflows/ci.yml" as the name)

## What happens
On every push, GitHub builds and runs the test automatically.
Open the **Actions** tab to watch it.  Expected: a green tick.

## Break it on purpose (Part B)
Edit app.js: change `return a + b;` to `return a - b;`  -> push -> pipeline turns RED.
Fix it back to `+` -> push -> GREEN again.
