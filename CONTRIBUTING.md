# Contributing to Nexus

Thanks for helping out! Bug reports, fixes and docs are all welcome.

## How to send a change

1. Fork this repo and create a branch from `main` (for example `fix/macos-signing`).
2. Keep the change focused: one fix or feature per pull request.
3. Run what you can locally: `pnpm install`, `pnpm run typecheck`, `pnpm run build`, and the tests that touch your change.
4. Open a pull request against `ysunyang4/Nexus:main`. Say what was broken, what you changed, and how you checked it (OS, version, steps).

For bigger changes, open an issue or a Discussion first so we can agree on the approach.

## Contributor License Agreement (CLA)

Nexus is dual-licensed: AGPL-3.0 for everyone, plus a separate commercial license. To keep that possible, every contributor signs the short [CLA](CLA.md) once. When you open your first pull request, the CLA bot will comment on it. Read the CLA and reply on the pull request with this exact sentence:

> I have read the CLA Document and I hereby sign the CLA

That's it, you only do this once. Pull requests can't be merged until the CLA is signed.

## Security issues

Please don't report security problems in public issues. Use GitHub's "Report a vulnerability" (Security tab) instead.

---

中文说明：欢迎提 Issue 和 PR。流程是 fork → 新建分支 → 向 `main` 提 PR，并写清楚问题、改动和验证方式。由于 Nexus 采用 AGPL-3.0 + 商业许可的双许可，首次提 PR 时 CLA 机器人会留言，阅读 [CLA](CLA.md) 后在 PR 下回复上面那句英文即可签署（只需一次），签署后才能合并。安全问题请通过 Security 页的 "Report a vulnerability" 私下报告。
