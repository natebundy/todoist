## Building Todoist from Scratch Using React (Custom Hooks, Context), Firebase & React Testing Library (http://bit.ly/CognitiveSurge)

This application (a Todoist clone) was built using create-react-app as a base, and the technologies used were React (Custom Hooks, Context), Firebase & React Testing Library. I'm hoping this gives people a better understanding of React, and I've also included SCSS in this tutorial, but the main focus is to build a real application using React! If you clone this application, click the Pizza icon on the top right, it enables dark mode!

Subscribe to my YouTube channel here: http://bit.ly/CognitiveSurge where I build projects like this! And don't forget, you can contribute to this project (highly encouraged!). One thing I didn't get time to do was incorporate accessibility into this application, so I'd love to see that added!

Before running the app, copy `src/firebase.js.example` to `src/firebase.js` and fill in your Firebase config.

To run the test suite, use `yarn test` (or `npm test`).

### Health file

A static health file lives at `public/health.json` and is served at `/health.json`. Run `node scripts/smoke-health.js` to check that it reports `{"status":"ok"}`; the script exits with code 0 on success and 1 on failure. It uses only Node built-ins and is separate from `yarn test`.

To start the development server, use `yarn start` (or `npm start`).

To create a production build in the `build/` folder, use `yarn build` (or `npm run build`).

This is a test.

![Preview](todoist-preview.png?raw=true)
