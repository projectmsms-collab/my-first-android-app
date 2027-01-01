# RealRoom Darts — Product Specification

## Product vision
A simple mixed-reality darts experience for Meta Quest. The player sees their real room through passthrough and places a virtual dartboard on a real wall. The board remains anchored in that room and is visible only when it is within the player's field of view.

## Core experience
1. Enter mixed-reality passthrough.
2. Scan/select a suitable real wall using Meta room/scene understanding.
3. Preview a virtual dartboard against the wall.
4. Move it, set its height, and confirm placement.
5. Offer two board-size choices:
   - Regulation: standard-size board, with clear guidance that the physical throwing distance and board height are the player's responsibility.
   - Custom: adjustable board size for casual play.
6. Pick up a virtual dart with the Quest controller.
7. Aim by moving and rotating the controller.
8. Release the controller grip/trigger to throw. Estimate launch velocity from tracked controller movement over a short, smoothed time window.
9. Simulate flight with gravity and collisions; detect the impact point and calculate the score.

## Version 1 scope
- Meta Quest standalone app.
- Mixed-reality passthrough.
- Wall placement and repositioning.
- Regulation and custom board sizing.
- One dart model.
- Controller-based pickup, aiming and throwing.
- Basic dart flight, board collision and scoring.
- Single-player practice mode.

## Not in Version 1
- Online multiplayer.
- Accounts, cloud saves or leaderboards.
- Ads, subscriptions or in-app purchases.
- Multiple venues or elaborate environments.
- Hand-tracking throwing.

## Product principles
- Keep the real room visible; do not create a virtual pub.
- The board should behave like an object mounted on a wall, not a HUD that follows the user's head.
- Throwing should be driven by controller motion, not a button-triggered canned animation.
- Prioritize comfort, safe play boundaries, clear setup instructions and stable frame rate.

## Important safety and usability
- Display a reminder to clear the physical throwing area and avoid throwing real objects.
- Do not encourage walking or throwing while the user is moving.
- Keep the board within the user's room boundary and provide a quick recenter/remove option.
- Do not claim regulation practice unless the board dimensions and setup guidance are accurate.

## Acceptance criteria for first playable
- User can enter passthrough.
- User can select a detected wall and place the board.
- Board remains at the chosen real-world location while the user turns their head.
- Board is not artificially kept visible when outside the field of view.
- User can grab and release a dart with a Quest controller.
- Dart flight is affected by launch velocity and gravity.
- Dart impact point maps to the correct scoring segment.
- No critical tracking, collision or comfort issue in headset testing.

## Known project constraint
The developer currently has no Meta Quest headset. Development can proceed through code review and automated builds, but real headset testing of passthrough, scene understanding, controller tracking, spatial placement and throwing feel is mandatory before store release.
