# Upstream status

Windows changes are merged into a candidate branch and tested before a PR is opened.
Official Linux agent and Hub commits are tracked for manual protocol review.

| Source | Latest observed commit | Handling |
| --- | --- | --- |
| [Yeqingky/monitor-agent-win](https://github.com/Yeqingky/monitor-agent-win) | [571e457dfea7](https://github.com/Yeqingky/monitor-agent-win/commit/571e457dfea7353dcecb1a7f12f3d41c1a3fe27b) | merge blocked: resolve conflicts |
| [monitor-probe/agent](https://github.com/monitor-probe/agent) | [4fcf86b61ff8](https://github.com/monitor-probe/agent/commit/4fcf86b61ff88a2e7b1a0a60778c9f36a603b300) | tracking only; review protocol changes |
| [monitor-probe/monitor](https://github.com/monitor-probe/monitor) | [c08d61fa4631](https://github.com/monitor-probe/monitor/commit/c08d61fa46315cae33711016bbed194c213ba8f9) | tracking only; review protocol changes |

## Changes in this check

- [Yeqingky/monitor-agent-win: compare](https://github.com/Yeqingky/monitor-agent-win/compare/eb0d281d24be163e818c1905a0ba7a08c4b5e353...571e457dfea7353dcecb1a7f12f3d41c1a3fe27b)
- [monitor-probe/agent: compare](https://github.com/monitor-probe/agent/compare/d6f1f498d3c98b68a4794b736a65c2c334fd488a...4fcf86b61ff88a2e7b1a0a60778c9f36a603b300)
- [monitor-probe/monitor: compare](https://github.com/monitor-probe/monitor/compare/2840c7b07735771b043c5a824c31e6eb435d0f56...c08d61fa46315cae33711016bbed194c213ba8f9)

## Windows merge conflicts

Source changes were aborted. This is a draft tracking PR; do not merge it as an agent upgrade.

- `README.md`

Download conflicts.patch from the upstream-candidate workflow artifact,
or merge the Windows commit locally and resolve it before building.

ARM64 remains aarch64-pc-windows-msvc; retain the conditional CPUID handling.
The candidate runs the same ARM64, x64 MSVC and x64 GNU checks as normal CI.
Merging an observation-only update does not mean the Linux changes have been ported.
