# Core Life Foods – Plant HMI

A static, browser-based plant HMI interface recreated from the supplied `core-life-app-v4.html` source. The original interface is preserved in `index.html`.

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Deploy with GitHub Pages
This repository includes a GitHub Actions workflow at `.github/workflows/deploy.yml`.

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **GitHub Actions** as the source.
3. Push to the `main` branch (or run the workflow manually from **Actions**).
4. After the workflow succeeds, the site will be available at:

   https://Jerush12.github.io/Auraliss_1/

## Important scope note
This is a front-end demonstration/prototype. Any displayed process values, trends, alarms, or equipment states are simulated in the browser. It is not connected to a real PLC, OPC UA server, historian, plant network, or physical equipment. The sign-in screen is not production-grade authentication, and UI controls must not be used to operate real machinery.
