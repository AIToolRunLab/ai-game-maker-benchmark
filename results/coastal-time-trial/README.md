# Coastal Time Trial Short-Video Review

**Builds tested December 13, 2026.** The same 12 checks and 100-point scale apply to every scorable recording. The window starts at the first whole second at or after sustained driving begins and runs for 12 seconds.

Delivery outcomes describe what the test recordings show. The play links point to builds readers can open separately from those recordings.

## Results

| Tool | Game or plan | Screenshot | Video | Scored window | Delivery result | Codex short-video score | ChatGPT review score |
| --- | --- | --- | --- | --- | --- | ---: | ---: |
| [Astrocade](https://www.astrocade.com/) | [Play build](https://www.astrocade.com/s/46AUnGI2Oc) | [<img src="screenshots/astrocade.jpg" alt="Astrocade drivable studio preview" width="240">](screenshots/astrocade.jpg)<br><sub>00:11</sub> | [Watch MP4](videos/compressed/astrocade-car.mp4) | 00:10–00:22 | Drivable studio preview | **55/100** | [55/100](https://chatgpt.com/share/6b1ec7af-e30c-83ec-8307-e09099f297f8) |
| [Mindblown](https://mindblown.ai/) | [Play build](https://coastal-time-trial.mindblown.ai/) | [<img src="screenshots/mindblown.jpg" alt="Mindblown prototype approaching a bend" width="240">](screenshots/mindblown.jpg)<br><sub>00:08.700</sub> | [Watch MP4](videos/compressed/mindblown-car.mp4) | 00:02–00:14 | Drivable prototype preview | **77.5/100** | [77.5/100](https://chatgpt.com/c/6b1ecc51-77c4-83ec-bb55-cd2f6642930b) |
| [Playdrop](https://www.playdrop.ai/) | [Play build](https://www.playdrop.ai/@wenwuchen1948/coastal-time-trial?from=AHbJQbL9uU36) | [<img src="screenshots/playdrop.jpg" alt="Playdrop car entering a seaside bend" width="240">](screenshots/playdrop.jpg)<br><sub>00:14</sub> | [Watch MP4](videos/compressed/playdrop-car.mp4) | 00:08–00:20 | Playable | **77.5/100** | [77.5/100](https://chatgpt.com/share/6b1ec7c3-88d8-83ec-b212-487e80072230) |
| [Rosebud](https://rosebud.ai/) | [Play build](https://rosebud.ai/play/coastal-time-trial-copy) | [<img src="screenshots/rosebud.jpg" alt="Rosebud race preview with a checkpoint ahead" width="240">](screenshots/rosebud.jpg)<br><sub>00:20</sub> | [Watch MP4](videos/compressed/rosebud-car.mp4) | 00:10–00:22 | Playable | **90/100** | [90/100](https://chatgpt.com/share/6b1ec7ca-a4ec-83ec-a68a-df9d8e814126) |
| [SEELE AI](https://www.seeles.ai/features/create/ai-game-maker-free) | [Play build](https://www.seeles.ai/play/f6d00586-72ba-496f-a169-2266827f8998?fromShare=true&ref=share) | [<img src="screenshots/seele.jpg" alt="SEELE AI driving on the coastal circuit" width="240">](screenshots/seele.jpg)<br><sub>00:22</sub> | [Watch MP4](videos/compressed/seele-car.mp4) | 00:19–00:31 | Playable | **100/100** | [100/100](https://chatgpt.com/share/6b1ec7e5-1458-83ec-8e36-004fceaba725) |
| [Tesana](https://tesana.com/) | [Open plan](https://tesana.com/plan/b5e92cbe-8d5d-46cb-be2d-780b2d8eed05) | [<img src="screenshots/tesana.jpg" alt="Tesana paid build prompt" width="240">](screenshots/tesana.jpg)<br><sub>00:14.500</sub> | [Watch MP4](videos/compressed/tesana-car.mp4) | — | Paid build prompt at 00:14 | **N/A** | — |

A dash in a review column means no score is reported for that reviewer. [Tesana](https://tesana.com/) reached a paid build prompt and received no gameplay score.

## Codex scores by check

The [short-video review prompt](../../prompts/coastal-time-trial-video-review.md) defines all twelve checks. A zero indicates that a legible gameplay window does not show the requested feature. The scoring used timestamped frames from the recordings, including locally extracted [SEELE AI](https://www.seeles.ai/features/create/ai-game-maker-free) frames after its video inspection upload timed out.

| Check | Max | [SEELE AI](https://www.seeles.ai/features/create/ai-game-maker-free) | [Rosebud](https://rosebud.ai/) | [Playdrop](https://www.playdrop.ai/) | [Mindblown](https://mindblown.ai/) | [Astrocade](https://www.astrocade.com/) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Forward progress | 10 | 10 | 10 | 10 | 10 | 10 |
| Direction changes while driving | 10 | 10 | 10 | 10 | 10 | 10 |
| **Visible driving** | **20** | **20** | **20** | **20** | **20** | **20** |
| Rear follow camera keeps the car in view | 10 | 10 | 10 | 10 | 10 | 10 |
| Road ahead is legible while on track | 10 | 10 | 10 | 10 | 10 | 10 |
| **Chase camera and road visibility** | **20** | **20** | **20** | **20** | **20** | **20** |
| Open water next to the road | 10 | 10 | 0 | 10 | 0 | 0 |
| Pale rocks or cliffs | 5 | 5 | 5 | 0 | 5 | 0 |
| Bright low-poly 3D style | 5 | 5 | 5 | 5 | 0 | 5 |
| Orange player car during driving | 10 | 10 | 10 | 0 | 10 | 10 |
| **Visual fidelity** | **30** | **30** | **20** | **15** | **15** | **15** |
| Elapsed race timer | 7.5 | 7.5 | 7.5 | 7.5 | 7.5 | 0 |
| Speed readout | 7.5 | 7.5 | 7.5 | 7.5 | 7.5 | 0 |
| Lap indicator | 7.5 | 7.5 | 7.5 | 7.5 | 7.5 | 0 |
| Next-checkpoint indicator | 7.5 | 7.5 | 7.5 | 0 | 0 | 0 |
| **In-race HUD** | **30** | **30** | **30** | **22.5** | **22.5** | **0** |
| **Short-video score** | **100** | **100** | **90** | **77.5** | **77.5** | **55** |

## Timestamped evidence

- **[SEELE AI](https://www.seeles.ai/features/create/ai-game-maker-free), 00:19–00:31.** From **00:19–00:25**, the rear camera stays with the orange car through a bend next to blue water and pale angular rock. The overlay shows an increasing race time, speed, lap 1/2, and “Checkpoint 1” as the next target. The “Back on track” notice around **00:25** is visible, but it does not affect the short-video score.
- **[Rosebud](https://rosebud.ai/), 00:10–00:22.** The orange car progresses through a series of bends with a clear rear view. Around **00:13–00:20** the HUD shows all four requested readouts. Pale rocky peaks and bright green terrain are visible, with no open water in the scored scene. Later in the recording, the in-race HUD confirms checkpoint 1 at **00:23** and checkpoint 2 at **00:30–00:31**.
- **[Playdrop](https://www.playdrop.ai/), 00:08–00:20.** The rear camera follows the red race car from the start line into a seaside bend around **00:08–00:14**. The active race view shows low-poly scenery, water, elapsed time, lap, and speed. The land is mostly flat sand in the scored window. The minimap shows track position without identifying the next checkpoint.
- **[Mindblown](https://mindblown.ai/), 00:02–00:14.** The rear camera follows the orange car across the start line around **00:03** and into the approach to a left bend from **00:10**. The HUD shows lap, elapsed time, and speed. The minimap marks track position without identifying the next checkpoint. A pale rock face is visible to the left at **00:13.8**. The detailed foliage and textured road fall outside the low-poly check, and the roadside is dry throughout the window. The Codex score is **77.5/100**. The earlier ChatGPT review reports the same total. [Original review chat](https://chatgpt.com/c/6b1ecc51-77c4-83ec-bb55-cd2f6642930b)
- **[Astrocade](https://www.astrocade.com/), 00:10–00:22.** The orange car drives along a gray road, leaves it around **00:14**, and returns around **00:17**. The active preview shows a bright low-poly road and terrain, with no coast or pale rock in view. The editable sliders sit outside the game viewport. The active race view has no time, speed, lap, or next-checkpoint HUD.
- **[Tesana](https://tesana.com/), 00:12–00:15.** Selecting Start building around **00:12–00:13** opens a paid offer around **00:14**. The plan and concept art are visible, without a playable build of this case in the recording.

The short-video score covers early driving and presentation. Two-lap completion, results screens, replay, saving, exact keyboard behavior, and audio are outside this rubric. Screenshots come from the original recordings. The table links to 30 fps MP4s at the original resolution. The source recordings are stored in `videos/`.
