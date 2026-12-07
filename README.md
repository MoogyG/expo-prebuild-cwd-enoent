# `expo prebuild <dir>` fails with ENOENT when run outside the project

`app/` is a minimal Expo project whose `app.json` declares `icon` and `android.adaptiveIcon.foregroundImage` as `./assets/icon.png`.

## Steps

```sh
cd app && npm install && cd ..
npx --prefix app expo prebuild app --platform android --no-install
```

Actual:

```
✖ Prebuild failed
Error: [android.dangerous]: withAndroidDangerousBaseMod: ENOENT: no such file or directory, open './assets/icon.png'
```

The relative image path is resolved against the current working directory (the repository root) instead of the project root passed as argument.

Running the same command from the project root succeeds:

```sh
cd app
npx expo prebuild --platform android --no-install
```

## Versions

- expo 58.1.1
- @expo/cli 58.1.23
- @expo/prebuild-config 58.0.21
- @expo/image-utils 0.12.7
- Node 24.22.0, npm 11.19.1, Linux
