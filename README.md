# Hyderabad Weather Dashboard

This React component requests current weather from Open-Meteo at latitude 17.38 and longitude 78.48.

## Explore the interface

Open `components/Weather.jsx` inside the week folder. Follow the request from the loading state to the weather display. Try reloading offline to inspect error handling.

## Run locally

With Node.js and npm installed, start from the repository root and open the URL printed by Vite.

```sh
cd "week 8"
npm install
npm run dev
```

## Deploy with AWS Amplify Hosting

The Vite project lives inside `week 8`. From the repository root, test the production build with `npm --prefix "week 8" ci` and `npm --prefix "week 8" run build`. Start a local preview with `npm --prefix "week 8" run start`.

In Amplify Hosting, connect this repository and select the main branch. Use the repository root as the working directory. Enter the following build settings in the console.

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - npm --prefix "week 8" ci
    build:
      commands:
        - npm --prefix "week 8" run build
  artifacts:
    baseDirectory: "week 8/dist"
    files:
      - "**/*"
```

After deployment, open the public URL in a private window. Confirm that Hyderabad temperature, wind speed and wind direction load. The browser requests weather data directly from [Open-Meteo](https://open-meteo.com/).

[Amplify build settings reference](https://docs.aws.amazon.com/amplify/latest/userguide/yml-specification-syntax.html)
