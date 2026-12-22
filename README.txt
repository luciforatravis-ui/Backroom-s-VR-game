JUNGLE TAG: BACKROOMS — VR PHYSICS UPDATE

Files: index.html, player.glb, backrooms_map.glb

Upload/replace all three files together in the ROOT of your GitHub Pages repository. Keep the filenames exactly as shown. The update aligns the map floor, detects hand contact along the hand path, limits push speed, damps momentum, and adds basic player wall blocking.

Open the HTTPS GitHub Pages site in Meta Quest Browser. This is still an experimental single-player WebXR prototype; collisions are approximate and may need tuning for this particular map.


HEIGHT FIX:
The virtual level is raised by 0.60 metres so the floor is easier to reach
with the VR controllers. This does not change or fake the Quest headset's
tracking height. If the floor is still too low, change FLOOR_LIFT in index.html
from 0.60 to 0.75. If it becomes too high, try 0.45.


ADDITIONAL FLOOR CONTACT FIX:
- Raised the virtual level by 1.00 metre to make the floor reachable while standing.
- Added upward and downward hand contact checks.
- Corrected contact normals so reversed GLB floor-face winding does not make the
  hand pass through without generating a push.
This is still a prototype: it uses hand-contact impulses for movement rather
than physically stopping the virtual hands at surfaces.


FALL / MOVEMENT BALANCE UPDATE:
- Increased hand push strength so floor pushes should move the player more noticeably.
- Increased gravity to 9.81 m/s².
- Reduced excessive movement damping (from 0.90 to 0.995 per 1/60-second step)
  so the player can fall naturally instead of feeling suspended.
- Increased the speed cap modestly.
If movement becomes too strong, the push impulse can be tuned down.


JOYSTICK MOVEMENT UPDATE:
- Removed arm-push locomotion completely.
- Left controller thumbstick now moves the player relative to the direction
  the headset is facing. Right stick is not used.
- Added a subtle, uneven head-bob while walking to suggest footsteps.
- Added quiet electrical-light ambience (soft 60 Hz hum and faint filtered static).
  Audio begins after pressing the start/check button because browsers require
  a user gesture before playing sound.
- Existing map, player model, floor alignment, and body/wall collision remain.
