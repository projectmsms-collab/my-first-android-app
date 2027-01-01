# Unity project setup — RealRoom Darts

This folder is reserved for the Unity 6 standalone Meta Quest application.

## Target stack
- Unity 6 (6000.0.66f2 or a newer compatible Unity 6 patch).
- Android build target.
- Meta XR All-in-One SDK / Meta XR Interaction SDK as appropriate.
- Meta Mixed Reality Utility Kit (MRUK) for room/scene understanding and wall placement.
- OpenXR / Meta Quest platform configuration.
- C# gameplay and dart physics.

## Build constraint
The existing repository's GitHub Actions workflow builds the old Kotlin Android test app. It does **not** build a Unity Quest application.

A Unity build runner needs a licensed Unity Editor installation and Android Build Support modules. Before adding a Unity CI workflow, configure a legitimate Unity Personal/Plus/Pro license activation method and verify the selected runner supports the required Unity version and Android modules. Never commit Unity license files, passwords, keystores or signing credentials.

## Planned structure
Once the Unity project is generated with a compatible Unity Editor:
- Assets/Scenes — setup and gameplay scenes.
- Assets/Scripts/Placement — wall selection, board placement and anchors.
- Assets/Scripts/Darts — controller grip, launch sampling, flight and collisions.
- Assets/Scripts/Scoring — scoring geometry and game rules.
- Assets/Prefabs — dartboard, darts and interaction prefabs.
- Packages/manifest.json — pinned package dependencies.
- ProjectSettings — Unity and Android/Quest settings.

Do not invent or pin Meta SDK package versions until they are checked against the current Meta Unity documentation and the chosen Unity Editor version.
