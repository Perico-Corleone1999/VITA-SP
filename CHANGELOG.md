# Development previews and public release history

## v0.6.0 | Precision & Flow (Unreleased development preview)

December 30, 2026. Public VPK distribution remains paused; this preview is not an approved public release.

- Grid 2.0: full-screen eight-lane sequencer, independent zoom, bar and timing readouts, selection and editing tools.
- Fine timing: single-tick nudge with visible signed offset and selected note velocity.
- Dedicated velocity editor; separate click mode and recording count-in.
- Project templates retain pads, samples and project settings, not sequenced notes.
- Integrated trim controls, colored slice markers, mixer peak clearing and unity gain reset.
- Full-screen bus effects with pad audition. Existing processors remain bypassed by default.

Host regression and native compilation checks are documented for the candidate. Physical Vita QA and release approval are pending.

[Explore the latest preview](https://perico-corleone1999.github.io/VITA-SP/#latest)

## v0.5.5 | The Golden Two (Public Alpha)

December 27, 2026. First official public alpha.

**Public VPK distribution paused.** [Instruction booklet](https://github.com/Perico-Corleone1999/VITA-SP/releases/download/v0.5.5-alpha/VITA_SP_v0.5.5_Instruction_Booklet.pdf) · [Release notes and checksums](https://github.com/Perico-Corleone1999/VITA-SP/releases/tag/v0.5.5-alpha)

### What's new
- Independent stereo insert buses A, B, C, D and MASTER, each with LX-950Q and GLS EQ 12. Every processor starts bypassed.
- LX-950Q drive, virtual bandwidth and output. GLS EQ 12 with three bands, filters, preamp/output and selectable pre/post DRIVE routing.
- Bus FX access from MIXER and Sample.
- Recording count-in OFF, 1 BAR or 2 BARS for stopped REC/ODUB.
- Bus settings included in saved projects and undo/redo.
- Updated 32-page PDF and LiveArea manuals.

### Compatibility and known limitations
- Back up projects and samples before upgrading. Nondefault bus settings require v0.5.5 or a compatible later reader.
- Native ARM build, VPK integrity and host regression tests passed per build documentation. Physical Vita installation, listening, performance, touch and suspend/resume remain unverified for this build.
- No hidden limiter; existing pad algorithms are unchanged.

Earlier closed-alpha builds were not public releases.
