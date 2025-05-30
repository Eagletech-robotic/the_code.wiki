## 28/5 - before match 2

- [x] Add a waypoint in the middle of the field when going to backstage (PR #37)
- [x] Go to backstage at 85s instead of 87s (PR #37)
- [x] Just cross the backstage line (target y = 1.60m instead of 1.85m) (PR #37)
- [x] Rotate just before releasing bleacher
- [x] Move backward after picking up a bleacher (PR #32)

## 29/5 - before match 3

- [x] Assume the opponent robot is out of the field if it's not detected for 10 consecutive frames (PR #43)
- [x] Ne pas s'arrêter si le robot n'est pas en direction de l'adversaire
- [x] FPS -> 6
- [x] v_max: 1.5 -> 1.3
- [x] Bug camera positioning (throw bad positions)
- [x] Reduce eagle packet size
- [x] Measure the rotation span over 250ms instead of 1s
- [x] Use Thibault's PC
- [ ] Stop on lost connection (PR #46)

## 30/5 - before match 3

- [x] Decrease log quantity
- [x] Our empty building areas are no longer obstacles
- [x] Safety state to avoid blinking

## 30/5 - before match 4

- [x] Go to backstage at 81 instead of 85s, with no min rotation radius
- [x] Obstacles use rectangles with bevels instead of rounded corners
- [x] Debounced is_safe status
- [x] Increase safe distance 0.43m -> 0.45m 
- [x] Carefully avoid infinite zones

## 30/5 - before match 5

- [x] Revert strict avoidance of infinite zone (shaky robot)
- [x] Don't update robot position more than once per second (shaky robot)
- [x] Stay on our side of the field
- [x] Move backstage waypoint 7cm away
- [ ] Fix hold 500ms on start
- [x] More precise rotation when dropping bleachers and at backstage wait point.
- [x] Extend shovel 0.105 -> 0.130
- [x] Use 2 slots instead of 3 on large building areas
- [x] After releasing a bleacher, wait for shovel retraction before moving backward
- [x] Wait for camera positioning for 1s in front of bleacher before grabbing it
- [x] Move forward for 0.5s after picking up a bleacher