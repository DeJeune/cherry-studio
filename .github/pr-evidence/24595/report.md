# PR #24595 — Linux end-to-end verification

Date: 2026-11-16 (Asia/Shanghai)

Result: **6/6 checks passed** against the working tree subsequently committed as `1751df0f9c` (parent `ffdab80003356e69755a07d0e74a9035550a73a0`).

## Environment and method

Real Linux Electron 45.2.2, driven with Playwright over CDP. Isolated profile suffix: `PR-24595-linux-e2e`. No platform, IPC, or preference storage mocks. Navigation: Set up later → Settings → Built-in Tools → Computer Use.

The first Wayland launch stalled during click actionability checks and screenshots. The owned instance was gracefully restarted using `--ozone-platform=x11 --disable-gpu`; all results and screenshots below are from that X11 software-rendered instance.

## Results

| Check | Result |
| --- | --- |
| Desktop control enabled: global input is visible on Linux and initially off | PASS |
| Enable global input, reload renderer: choice remains enabled | PASS |
| Disable desktop control, reload renderer: global input remains hidden | PASS |
| Re-enable desktop control: saved global input choice is restored | PASS |
| Disable global input, reload renderer: choice remains disabled | PASS |
| No renderer pageerror during the test | PASS — zero exceptions |

Main-process PreferenceService logs recorded changes to both `app.computer_use.agent_control.enabled` and `app.computer_use.agent_control.global_input`, including notifications to renderer windows. [Machine-readable results](e2e-results.json).

## Screenshots

Linux: visible, initially off.

![Linux global input initially off](linux-global-input-off.png)

Enabled and retained after renderer reload.

![Enabled after reload](linux-global-input-on-reloaded.png)

Hidden when desktop control is disabled, retained after reload.

![Hidden with desktop control off](linux-desktop-control-off.png)

Saved enabled choice restored when desktop control is re-enabled.

![Saved choice restored](linux-choice-restored.png)

## Scope and limitations

This verifies Linux settings visibility, real preference writes, and recovery after renderer reload. Windows/macOS visibility is covered by the focused component tests (8/8 passed), not native end-to-end runs. No actual system pointer/keyboard actions, OS permission grants, or full application restart persistence were tested. The UI reported GNOME desktop control unavailable and remote keyboard input not confirmed.

Both owned test instances were gracefully stopped (Wayland PID 22735; successful X11 PID 23486, CDP port 9222). No borrowed/user instance was closed. Screenshots and results are stored in a separate evidence branch, outside the PR source diff.
