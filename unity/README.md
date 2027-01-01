# Unity project setup — RealRoom Darts

This folder is reserved for the Unity 6 standalone Meta Quest application. The current repository still contains the original Kotlin Android test app; that app is not the Quest game.

## Verified target stack

- Unity Editor 6000.0.66f2 or newer, as specified by Meta's current Unity development requirements.
- Android Build Support, OpenJDK, and Android SDK & NDK Tools.
- For Unity 6.1 and later, use Unity's Meta Quest build platform/profile. For earlier supported Unity 6 versions, follow Meta's Android build-target instructions.
- Meta XR SDK and Mixed Reality Utility Kit (MRUK).
- MRUK Scene API data for detected walls, floors, and room geometry.
- Passthrough for the real-room view.
- C# for placement, controller interaction, dart flight, and scoring.

Official setup references:
- Meta Unity development requirements: https://developers.meta.com/vr/documentation/unity/unity-development-requirements/
- Meta MRUK getting started: https://developers.meta.com/vr/documentation/unity/unity-mr-utility-kit-gs/
- Meta MRUK scene data and world locking: https://developers.meta.com/vr/documentation/unity/unity-mr-utility-kit-manage-scene-data/
- Unity Meta Quest build profile: https://docs.unity.com/en-us/engine/6000.3/manual/xr/configuring-project-for/meta-quest-develop/build-profile

## First milestone: wall-mounted board

1. Start the app in passthrough.
2. Load the user's scanned room through MRUK.
3. Find and validate a wall anchor with enough clear area for the board.
4. Let the player preview, move, resize (regulation or custom), and confirm the board.
5. Keep the board at its world-space location; do not parent it to the headset camera.
6. Add a remove/reposition control and a clear-room safety reminder.

MRUK requires room data from the device's Space Setup flow for real-room placement. During development, MRUK prefab/JSON room data can help with editor-side logic, but it does not replace headset testing.

## Planned project structure

Once a compatible Unity Editor project is generated:
- Assets/Scenes — setup and gameplay scenes.
- Assets/Scripts/Placement — wall selection, board placement, size controls, and persistence.
- Assets/Scripts/Darts — controller pickup, launch-velocity sampling, flight, and collisions.
- Assets/Scripts/Scoring — scoring geometry and game rules.
- Assets/Prefabs — dartboard, darts, and interaction prefabs.
- Packages/manifest.json — pinned package dependencies.
- ProjectSettings — Unity and Android/Quest settings.

## Cloud build decision

Do not add a Unity build workflow until the project files and license route are ready.

Two possible routes have been identified:

1. **Unity Build Automation** — official Unity cloud build service. It requires a Unity Cloud organization/project, a repository connection, a service account for CI, and Android signing credentials if producing a signed release APK.
   - Guide: https://docs.unity.com/en-us/unity-cli/cli-build-automation/get-started
2. **GitHub Actions with GameCI** — possible, but Unity licensing/activation must be configured correctly and kept in GitHub Secrets. Personal-license activation has extra constraints; do not store license files or credentials in the repository.
   - Guide: https://game.ci/docs/github/getting-started/

We will choose the route after confirming the Unity account/license situation. Do not commit Unity license files, passwords, keystores, signing credentials, or service-account secrets.

## Testing limitation

A successful cloud build only proves that the project compiled in that build environment. It does not prove passthrough, room scanning, wall alignment, spatial stability, controller tracking, dart physics, or comfort work correctly. Those require testing on a compatible Meta Quest headset before release.
