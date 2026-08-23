---
name: desktop
description: Design and implement desktop applications using native, Electron, Tauri, Flutter, or other appropriate technology selected from OS integration, performance, security, distribution, update, resource, and maintenance requirements.
---

# Desktop

Use this skill for Windows, macOS, Linux, or cross-platform desktop applications and substantial desktop-specific features.

## Principles
- Choose the desktop stack from OS integration, product requirements, performance, security, distribution, and maintenance.
- Respect desktop interaction conventions: keyboard, mouse/trackpad, windows, menus, shortcuts, drag/drop, files, and focus.
- Minimize unnecessary filesystem, shell, network, and OS privileges.
- Treat local files and IPC boundaries as security-sensitive.
- Prefer simple update/distribution architecture appropriate to the product.
- Validate important behavior on representative target operating systems when tooling permits.

## Workflow
1. Identify target operating systems, minimum versions, distribution channel, and existing stack.
2. Identify required native integrations: filesystem, tray/menu bar, global shortcuts, notifications, media, hardware, shell, protocol handlers, auto-start, etc.
3. Compare credible native/cross-platform approaches only when stack choice is open.
4. Define process architecture, IPC boundaries, local persistence, permissions, update model, and failure behavior.
5. Implement with least privilege and platform-appropriate UX.
6. Validate keyboard/focus/window behavior, accessibility, files, offline/network behavior, and native integrations.
7. Review packaging/signing/update requirements relevant to release.
8. Validate on representative OS environments when available and report unverified platforms.

## Security
For webview/multi-process frameworks, keep privileged capabilities behind narrow validated IPC/tool boundaries. Do not expose shell/filesystem execution broadly to renderer or untrusted content.

## References
Load `references/desktop-platform-decision.md` when choosing a desktop stack.
Load `references/desktop-quality-checklist.md` for substantial desktop features.

Follow `references/shared/engineering-principles.md`, `references/shared/security-baseline.md`, `references/shared/approval-gates.md`, `references/shared/quality-gates.md`, and `references/shared/completion-policy.md`.

## Completion
Complete when platform integrations, privileges, interaction conventions, packaging implications, and OS-level verification are handled to the available evidence.
