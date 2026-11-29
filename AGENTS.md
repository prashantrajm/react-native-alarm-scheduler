# Agent Notes

## Project

`react-native-alarm-scheduler` is a published React Native/Expo native module for user-visible alarms.

- JS entry: `src/index.ts`
- Android module: `android/src/main/java/expo/modules/alarm/`
- iOS module: `ios/AlarmSchedulerModule.swift`
- Config plugin: `app.plugin.js`
- Example app: `example/`

The public npm package name is `react-native-alarm-scheduler`; the native module name is `AlarmScheduler`.

## Native Boundaries

- Android supports app-owned alarms through `AlarmManager.setAlarmClock`.
- Android system Clock integration uses `AlarmClock.ACTION_SET_ALARM` and `AlarmClock.ACTION_SHOW_ALARMS`.
- iOS scheduling uses AlarmKit only on iOS 26+ with an iOS 26 SDK build.
- iOS cannot create alarms in the system Clock app through public APIs.
- Runtime `soundUri` values must point to readable local audio. Scheduling imports the file into
  durable app-owned storage, so playback does not depend on a picker grant or source cache file.
- Android preserves the original audio in its private files directory and loops it through the
  foreground ring service. If Android falls back to a notification channel, it uses the system tone
  because that channel cannot read the private imported file.
- iOS transcodes the first 29 seconds into a PCM CAF file under `Library/Sounds` for AlarmKit.
  DRM-protected subscription tracks cannot be imported because the app cannot read their bytes.
- iOS Simulator must use the system sound for runtime AlarmKit audio; external sounds can crash
  SpringBoard inside ToneLibrary. Verify custom iOS playback on a physical iOS 26+ device.
- The iOS 27.2 Simulator denies AlarmKit authorization without showing a prompt (`mobiletimerd`
  lacks the `com.apple.springboard.CFUserNotification` entitlement), so no alarm can be scheduled
  there. Verify ringing behavior on a physical device; the example app's "Timestamp test" card
  checks that one-shot alarms honor `timestamp`.
- Web is unsupported except for explicit unavailable/no-op behavior.

Keep the README capability table honest when changing native behavior.

## Documentation

The docs site is Fumadocs on Astro, in `website/`, deployed to
<https://react-native-alarm-scheduler.vercel.app> on Vercel. It is a separate npm project with its
own lockfile and is excluded from the published package.

- Content: `website/content/docs/**/*.mdx`, ordered by `meta.json` in each folder.
- Sidebar/nav: `website/src/components/docs.tsx`.
- Build: `cd website && npm install && npm run build` (output in `website/dist`).
- LLM endpoints: `/llms.txt`, `/llms-full.txt` and per-page `.md` are generated from the same content
  by `website/src/lib/llms.ts` — no separate copies to keep in sync.
- Agent skill: `skills/react-native-alarm-scheduler/SKILL.md`, shipped in the npm tarball via the
  `files` array. Update it when native constraints change; it is the guidance agents act on.
The Vercel project's **Root Directory** must be `website`, not the repo root.

`website/scripts/ensure-parent-tsconfig.mjs` runs as a `prebuild`/`predev` hook and must stay wired
up. Vite walks up from `website/` and parses the repo-root `tsconfig.json`, which extends
`expo-module-scripts/tsconfig.base` — a devDependency of the npm package, not of the site. Any build
that installs only `website/`'s dependencies cannot resolve it, and `astro sync` fails with
`Tsconfig not found expo-module-scripts/tsconfig.base`. The script drops a minimal stand-in when the
real package is absent, and does nothing in a normal checkout.

Reproduce the failure locally with:

```sh
mv node_modules/expo-module-scripts /tmp/ems && cd website && npm run build
# restore afterwards: mv /tmp/ems ../node_modules/expo-module-scripts
```

Do not use `<Tabs>` or the `package-install` / `remarkCodeTab` code fences in MDX. Astro renders MDX
content server-side and passes it into the `<Docs>` React island as slot children, so React context
never reaches it and any context-dependent component throws at build time. `Callout`, `Steps` and
`Cards` are context-free and work.

When native behavior changes, update the affected pages under `website/content/docs/` as well as the
README capability table.

## Verification

Run before pushing meaningful changes:

```sh
npm run build
npm run lint
npm pack --dry-run
```

For native changes, also run:

```sh
cd example/android
./gradlew :app:assembleDebug
```

iOS validation:

```sh
xcodebuild -quiet -workspace example/ios/reactnativealarmschedulerexample.xcworkspace -scheme reactnativealarmschedulerexample -configuration Debug -sdk iphonesimulator -destination "generic/platform=iOS Simulator" build
```

The simulator build validates compilation only for runtime custom sounds. When changing sound
import or playback behavior, also schedule and hear a picker-selected file on a physical iOS 26+
device. On Android, verify both exact-alarm registration and custom-file playback on a device or
emulator; a successful Gradle build alone does not exercise the URI import or ring service.

## Release Notes

- Package metadata must point to `https://github.com/prashantrajm/react-native-alarm-scheduler`.
- After publishing a new version, verify with `npm view react-native-alarm-scheduler version`.
