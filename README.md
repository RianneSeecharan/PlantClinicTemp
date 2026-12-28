# Plant Clinic Closed Loop — Complete prototype package

This contains the updated, interactive prototype from the farmer-interview revisions.

## Option A — Run immediately (recommended for presenting)

1. Extract the ZIP completely.
2. Double-click **Plant_Clinic_Closed_Loop.html**.
3. If prompted, open it with Chrome, Edge, or another modern browser.

No Node.js, npm, server, API key, or internet connection is needed for the simulated interface. Published external contact links may need internet or a phone/email application.

## Option B — Edit and run the React project

1. Install the LTS version of Node.js from https://nodejs.org/ (npm is included).
2. Open the **plant-clinic-closed-loop** folder in VS Code (it contains package.json).
3. Open Terminal > New Terminal and run:

    npm install
    npm run dev

4. Open the displayed local URL (usually http://127.0.0.1:5173/).

On Windows PowerShell, if npm.ps1 is blocked, use npm.cmd install and npm.cmd run dev. If npm is not recognized, install Node.js and completely restart VS Code.
For a production build, run npm run build. To preview it locally, run npm run preview.

## Demo flow

- Farmer: Check a plant > Try yellow vines example > Check and send.
- Observe the preliminary assessment, possible causes, priority, and proposed response target.
- Officer: Review queue > open a case > choose a comparison outcome, enter a mock finding and advice > record a demo approval.
- Farmer: My cases > open that case to see the feedback.
- Officer: AI feedback > see the comparison between original and reviewed findings; Case trends > see submitted case counts.
- Offline mode: click Online demo to simulate lost connectivity; enter a case; switch back online and send the saved cases.

## Files

- Plant_Clinic_Closed_Loop.html — self-contained browser demo.
- plant-clinic-closed-loop/src/main.jsx — React components, demo data and simulated workflow.
- plant-clinic-closed-loop/src/styles.css — responsive visual styling.
- plant-clinic-closed-loop/index.html — React/Vite entry point.
- package.json and package-lock.json — dependencies and scripts.
- LICENSE — Apache 2.0.
- .gitignore — ignores generated files and environment files.

## Limitations

This is a front-end mockup. There is no real model, backend, authentication, database, transmission, or retraining. Photos are previewed in memory, and case state resets on refresh. Offline and officer review operations are simulated. Proposed response targets are not Ministry service commitments. Only demo assessments and generic next steps are included; there are no verified diagnosis or treatment recommendations. The research and extension contacts in the interface are published contact routes, not an established dedicated hotline. The role switch demonstrates two user views and is not a real access control mechanism.
