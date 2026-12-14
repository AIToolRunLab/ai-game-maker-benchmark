# AI Game Maker Benchmark

A hands-on benchmark for game developers. See what different AI game creation tools build from the same prompt, try the available builds, and compare the recorded outcomes and model reviews.

Start with the [racing case](#coastal-time-trial) or jump to the [comparison results](#comparison-results).

## Coastal Time Trial

**Tested December 13, 2026.** The six runs capture what each tool delivered on that date. Build availability, pricing, and tool behavior may change over time.

The first case is a desktop-browser 3D arcade racer in which the player drives an orange car around a coastal circuit.

### Test protocol

Each tool received the same racing prompt. The [first-attempt protocol](#how-the-benchmark-works) calls for recording retries and manual edits separately.

The same 12 checks worth 100 points apply to every scorable recording. The 12-second window starts at the first whole second at or after sustained driving begins. The score covers visible driving, the chase camera and road visibility, visual fidelity to the prompt, and the in-race HUD. Full race completion and replay are outside this score.

Each row represents one recorded run of this case. Platform branding can be visible in the recordings. The [video review](results/coastal-time-trial/README.md) provides the scoring windows and timestamped evidence.

### Shared game prompt

<details>
<summary>Show the full racing prompt (v1)</summary>

```text
Build an original 3D arcade racing game called Coastal Time Trial that runs in a desktop browser. The player drives an orange race car around a sunny coastal circuit and tries to finish two laps as quickly as possible. Support keyboard controls and include a start screen, a complete race, a results screen, and a replay option.

Track and presentation
- Use a third-person chase camera with the car near the lower center of the frame and enough road visible to read the next turn. Keep the horizon steady and smooth out camera turns.
- Use a bright, low-poly art style. Set the blue sea and a guardrail on one side of the road and pale cliffs and signs on the other. Keep the orange car, road edges, hairpin signs, and checkpoint markers easy to see from the driving camera.
- Create one closed circuit with a start/finish straight, a sweeping turn, and a hairpin. Place two numbered checkpoints in order along the forward route. Mark the edges of the circuit with visible shoulders or guardrails.

Driving
- Use W or Up Arrow to accelerate, S or Down Arrow to brake, A/D or Left/Right Arrow to steer, and R to reset to the last valid checkpoint. Reset to the starting line if the player has yet to reach a checkpoint.
- Give the car gradual acceleration and braking and continuous steering. Make tight turns easier at low speed. Driving onto the shoulder or hitting a guardrail should slow the car, and the guardrail should block it.
- After a reset, point the car in the forward direction. Preserve the timer, completed laps, and valid checkpoint progress. Any missed checkpoint must still be driven through.

Race rules
- Show the title, controls, and a Start button. After the player presses Start, count down 3, 2, 1. Enable driving and start the race timer at zero when the countdown ends.
- Count a lap only after the car passes both checkpoints in order and crosses the finish line in the forward direction. Missed checkpoints and reverse crossings leave the lap count unchanged. Stop the timer and show the results as soon as the second lap is complete.
- Show the current lap (1/2 or 2/2), elapsed time, speed, and next checkpoint during the race. If the player crosses the finish line after missing a checkpoint, show a message asking them to go back through it.
- Show the current race time, the best completed time in this browser, and a Replay button on the results screen. Replay starts a fresh race from the starting line with a new countdown. Preserve the best time across replays and page reloads.

Feedback and delivery
- Give clear visual feedback for the countdown, valid checkpoint crossings, collisions, and the finish. Add engine audio and a checkpoint sound with a mute control.
- Deliver a game that can be launched in the tool's preview or from a share link. Players should be able to launch it without third-party sign-in or an API key. Use original designs and scenery and avoid real manufacturer logos or assets from commercial games.
```

</details>

### Comparison results

Five recordings show driving. [Tesana](https://tesana.com/) reached a paid build prompt during the test.

| AI game maker | Playable build or plan | Screenshot | Video | Recorded outcome | Codex short-video score | ChatGPT review score |
| --- | --- | --- | --- | --- | ---: | ---: |
| [Astrocade](https://www.astrocade.com/) | [Play build](https://www.astrocade.com/s/46AUnGI2Oc) | [<img src="results/coastal-time-trial/screenshots/astrocade.jpg" alt="Astrocade drivable studio preview" width="240">](results/coastal-time-trial/screenshots/astrocade.jpg) | [Watch MP4](results/coastal-time-trial/videos/compressed/astrocade-car.mp4) | Drivable studio preview | **55/100** | [55/100](https://chatgpt.com/share/6b1ec7af-e30c-83ec-8307-e09099f297f8) |
| [Mindblown](https://mindblown.ai/) | [Play build](https://coastal-time-trial.mindblown.ai/) | [<img src="results/coastal-time-trial/screenshots/mindblown.jpg" alt="Mindblown prototype approaching a bend" width="240">](results/coastal-time-trial/screenshots/mindblown.jpg) | [Watch MP4](results/coastal-time-trial/videos/compressed/mindblown-car.mp4) | Drivable prototype preview | **77.5/100** | [77.5/100](https://chatgpt.com/c/6b1ecc51-77c4-83ec-bb55-cd2f6642930b) |
| [Playdrop](https://www.playdrop.ai/) | [Play build](https://www.playdrop.ai/@wenwuchen1948/coastal-time-trial?from=AHbJQbL9uU36) | [<img src="results/coastal-time-trial/screenshots/playdrop.jpg" alt="Playdrop car entering a seaside bend" width="240">](results/coastal-time-trial/screenshots/playdrop.jpg) | [Watch MP4](results/coastal-time-trial/videos/compressed/playdrop-car.mp4) | Playable | **77.5/100** | [77.5/100](https://chatgpt.com/share/6b1ec7c3-88d8-83ec-b212-487e80072230) |
| [Rosebud](https://rosebud.ai/) | [Play build](https://rosebud.ai/play/coastal-time-trial-copy) | [<img src="results/coastal-time-trial/screenshots/rosebud.jpg" alt="Rosebud race preview with a checkpoint ahead" width="240">](results/coastal-time-trial/screenshots/rosebud.jpg) | [Watch MP4](results/coastal-time-trial/videos/compressed/rosebud-car.mp4) | Playable | **90/100** | [90/100](https://chatgpt.com/share/6b1ec7ca-a4ec-83ec-a68a-df9d8e814126) |
| [SEELE AI](https://www.seeles.ai/features/create/ai-game-maker-free) | [Play build](https://www.seeles.ai/play/f6d00586-72ba-496f-a169-2266827f8998?fromShare=true&ref=share) | [<img src="results/coastal-time-trial/screenshots/seele.jpg" alt="SEELE AI driving on the coastal circuit" width="240">](results/coastal-time-trial/screenshots/seele.jpg) | [Watch MP4](results/coastal-time-trial/videos/compressed/seele-car.mp4) | Playable | **100/100** | [100/100](https://chatgpt.com/share/6b1ec7e5-1458-83ec-8e36-004fceaba725) |
| [Tesana](https://tesana.com/) | [Open plan](https://tesana.com/plan/b5e92cbe-8d5d-46cb-be2d-780b2d8eed05) | [<img src="results/coastal-time-trial/screenshots/tesana.jpg" alt="Tesana paid build prompt" width="240">](results/coastal-time-trial/screenshots/tesana.jpg) | [Watch MP4](results/coastal-time-trial/videos/compressed/tesana-car.mp4) | Paid prompt before build | **N/A** | — |

A dash means that reviewer has no reported score. N/A means a gameplay score could not be assigned under the rubric. The [external review tracker](results/coastal-time-trial/external-reviews.md) links to the separate ChatGPT review sessions.

## How the benchmark works

1. **Generate from the same prompt.** Submit the case prompt verbatim to each tool in a fresh project, with the same attachments when a case uses them. Log the plan, generation model or mode, time to a playable build, and credits where these details are available.
2. **Save the first result.** We keep the build the tool produces on its first attempt, including launch failures. Follow-up prompts, retries, and manual edits are recorded as separate runs.
3. **Record early gameplay.** We capture at least 12 seconds of active driving with the game viewport, road, vehicle, and HUD visible. If a paywall or build error prevents play, we record the blocker.
4. **Review the recording.** Use the recording and [short-video review prompt](prompts/coastal-time-trial-video-review.md) for each review. The [external review instructions](results/coastal-time-trial/external-reviews.md#send-each-recording) call for fresh sessions and neutral build IDs. Platform branding may remain visible in the footage.

## How scoring works

The short-video rubric has 12 fixed checks worth 100 points. The scoring window starts at the first whole video second at or after sustained driving begins. Each check has a fixed point value and uses only the gameplay shown in that window.

| Category | Checks | Points |
| --- | ---: | ---: |
| Visible driving | 2 | 20 |
| Chase camera and road visibility | 2 | 20 |
| Visual fidelity to the brief | 4 | 30 |
| In-race HUD | 4 | 30 |
| **Total** | **12** | **100** |

A score is reported out of 100 when all 12 checks can be evaluated. An unplayable or blocked run keeps its delivery status and has no gameplay score. The benchmark covers early driving and presentation. Full laps, results screens, replay, and persistence are outside its scope.
