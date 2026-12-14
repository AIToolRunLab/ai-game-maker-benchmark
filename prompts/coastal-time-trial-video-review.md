# Short-video review prompt for Coastal Time Trial

Use the same prompt and recording for each reviewer model. Attach the video, paste the block below, and append the matching build-ID message from the [external review tracker](../results/coastal-time-trial/external-reviews.md).

```text
Review the supplied Coastal Time Trial recording using the exact rubric below. Use the recorded game viewport as evidence. Screens outside the viewport can establish whether a playable build was produced. The build URL is for readers.

1. Check whether the clip shows a playable build
- Playable: the recording shows an active race viewport with the vehicle driving. Continue to scoring.
- Blocked before build: a visible paywall or build error prevents launch and no playable game follows. Give the timestamp and reason. Mark the gameplay score N/A.
- Insufficient footage: the recording cannot be inspected, shows no active driving and no visible blocker, or contains less than 12 seconds of usable driving footage. Report the limitation and mark the gameplay score N/A.

2. Select the scored window
Use a 12-second window starting at the first whole video second at or after sustained driving begins. Count visible vehicle movement relative to the track, rather than a title animation, countdown, or menu. Keep that window fixed for all checks. Report its start and end using video playback timestamps.

3. Score the same 12 checks out of 100
Award the listed points when the check is clearly demonstrated. Award zero when a legible view shows the requested feature is absent in that window. Use N/A when the relevant view is cropped, illegible, or missing and the check cannot be judged. Use the point values as written. Treat cover art, trailers, editor descriptions, and menu graphics as separate from the active game.

Visible driving (20 points)
- 10: The vehicle makes sustained forward progress relative to the track.
- 10: The vehicle changes heading while driving, as seen during a turn or course correction.

Chase camera and road visibility (20 points)
- 10: The in-game camera follows the active vehicle from behind and keeps it visible.
- 10: While the car is on the road, the player can see the road ahead and read its edges or direction.

Visual fidelity to the brief (30 points)
- 10: Open water is visible next to the road in the game scene.
- 5: Pale rock formations or cliffs are visible in the game scene.
- 5: The game uses a bright low-poly 3D style.
- 10: The car being driven is primarily orange.

In-race HUD (30 points)
- 7.5: A readable elapsed race timer is visible.
- 7.5: A readable speed display is visible.
- 7.5: A readable current lap or lap-progress display is visible.
- 7.5: A readable HUD indicator identifies the next checkpoint. A track minimap alone does not earn this item.

Use only visible behavior. Exact key bindings, input latency, full laps, finish screens, replay, saved records, and audio are outside this score. When a check is N/A, report raw verified points and their maximum separately and leave the /100 score N/A.

4. Return a Markdown review
- Build ID, reviewer model and version if known, and delivery status.
- For a playable build, the 12-second scoring window and a 12-row table with check, points, timestamp, and evidence.
- Four category subtotals and the score out of 100 when all checks can be graded.
- One sentence on the strongest visible feature and one on the most visible gap. For a blocked run, give the blocker and timestamp instead.

Use the build ID supplied with the attached gameplay recording.
```
