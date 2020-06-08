Steps required before deploying
1. Delete folders `dist` and `.cache`
2. Change `config.js` to use the proper environment MODE: DEV or PROD
3. `$ npm run build`
4. `firebase serve`(to test everything is as expected before the release)
5. `Ctrl + C` to stop
6. `firebase deploy --only hosting:<target>`

Where target can be `prod` or `stage`

References:
- Documentation: https://firebase.google.com/docs/hosting/deploying#deploy
- Targets: https://fireship.io/lessons/deploy-multiple-sites-to-firebase-hosting/