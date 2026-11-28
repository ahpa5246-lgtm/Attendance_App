# Hader UX milestone

Reviewed 2026-11-28: [QRaten](https://www.qraten.com/en) for offline QR and report workflow; [Acadly](https://www.acadly.com/attendance) for attendance-first interaction and fraud awareness; [Carbon](https://www.carbondesignsystem.com/building-blocks/core/components/data-table/accessibility) for readable administrative tables and keyboard interaction. Official feature documentation reviewed, not full visual benchmarking or live product trials.

Compared a single scrolling workspace with role-specific destinations. Chose separate lecture, student enrollment, records, check-in, history, account views. Student primary action is QR scan; teacher primary action is session creation. Search and empty states on reports; pending vs received history. System Arabic font stack, semantic colors, 16px base text, 46px buttons, responsive layout, no new runtime dependencies or external fonts. Original functional scan icon; no third-party assets copied.

Scope: frontend only, preserves existing API. Existing security limitations in RUN.md remain. Static ID/reference check is not a browser test. Actual screenshots, full keyboard/reflow, integration tests, competitive visual review and framework visual_quality_gate execution are pending; no release-ready claim. Roll back by returning to offline-mvp. No deployment or merge performed.
