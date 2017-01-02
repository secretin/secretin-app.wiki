Ensure you are on the electron branch (waiting for merge on master)

### Installing yarn

Follow the official yarn documentation : https://yarnpkg.com/en/docs/install

### Installing secretin-app
```
yarn install
REACT_APP_API_SECRETIN=https://api.your-secret-in.me yarn electron
```

REACT_APP_API_SECRETIN should define your secretin api server (default is http://devapi.secret-in.me:3000)

This will create `secretin-app-<OS>-<ARCH>` directory with secretin-app binary inside.