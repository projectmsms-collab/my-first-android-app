# RealRoom Darts

A mixed-reality darts game for Meta Quest. Players place a virtual dartboard on a real wall in their room, then throw virtual darts using Quest controllers.

## Current status
- Product concept and Version 1 scope documented.
- Unity project setup plan documented.
- Existing Kotlin Android test app is retained for reference; it is not the Quest game.
- No Quest headset is currently available for hands-on validation.

## Start here
- [Product specification](docs/PRODUCT_SPEC.md)
- [Unity setup and build notes](unity/README.md)

## Planned first milestone
Place a correctly scaled virtual dartboard on a detected real wall in passthrough, save its spatial position, and verify that it stays fixed in the room as the player turns their head.

## Development approach
Unity 6 + C# + Meta XR SDK/MRUK, targeting standalone Meta Quest. GitHub Actions may automate builds after Unity licensing and Android build modules are configured.

## Important
A successful cloud build does not prove the game works in a headset. Real Quest testing is required before release.
