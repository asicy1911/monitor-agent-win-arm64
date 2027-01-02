# Upstream status

Windows changes are merged into a candidate branch and tested before a PR is opened.
Official Linux agent and Hub commits are tracked for manual protocol review.

| Source | Latest observed commit | Handling |
| --- | --- | --- |
| [Yeqingky/monitor-agent-win](https://github.com/Yeqingky/monitor-agent-win) | [d089b99b9e15](https://github.com/Yeqingky/monitor-agent-win/commit/d089b99b9e1575feb8902645f0b28c68269ab17f) | merge blocked: resolve conflicts |
| [monitor-probe/agent](https://github.com/monitor-probe/agent) | [9f632a5f25de](https://github.com/monitor-probe/agent/commit/9f632a5f25de02057f5c3300679ff4105af44b7a) | tracking only; review protocol changes |
| [monitor-probe/monitor](https://github.com/monitor-probe/monitor) | [0d55ea20354c](https://github.com/monitor-probe/monitor/commit/0d55ea20354ccb913dfba9a8b854b37123856315) | tracking only; review protocol changes |

## Changes in this check

- [Yeqingky/monitor-agent-win: compare](https://github.com/Yeqingky/monitor-agent-win/compare/eb0d281d24be163e818c1905a0ba7a08c4b5e353...d089b99b9e1575feb8902645f0b28c68269ab17f)
- [monitor-probe/agent: compare](https://github.com/monitor-probe/agent/compare/d6f1f498d3c98b68a4794b736a65c2c334fd488a...9f632a5f25de02057f5c3300679ff4105af44b7a)
- [monitor-probe/monitor: compare](https://github.com/monitor-probe/monitor/compare/2840c7b07735771b043c5a824c31e6eb435d0f56...0d55ea20354ccb913dfba9a8b854b37123856315)

## Windows merge conflicts

Source changes were aborted. This is a draft tracking PR; do not merge it as an agent upgrade.

- `.github/workflows/ci.yml`
- `.github/workflows/release.yml`
- `README.md`
- `src/main.rs`

Download conflicts.patch from the upstream-candidate workflow artifact,
or merge the Windows commit locally and resolve it before building.

ARM64 remains aarch64-pc-windows-msvc; retain the conditional CPUID handling.
The candidate runs the same ARM64, x64 MSVC and x64 GNU checks as normal CI.
Merging an observation-only update does not mean the Linux changes have been ported.
