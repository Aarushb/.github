# Accessibility Statement

## Commitment

Inclusive design is a core architectural requirement across my repositories, built around **WOE (Write Once, for Everyone)**: one application designed so blind, low-vision, keyboard-only, and sighted users can use the same tool without separate isolating workarounds or half-baked retrofitted wrappers.

My primary accessibility target is **blind and low-vision screen-reader and keyboard-first usability**, because that is what I have firsthand experience with; while other accessibility improvements (motor, cognitive, color/contrast, captions) are always welcome when well explained.

## Supported Environments & Standards

- Desktop & Native Applications: Using native UI libraries such as [wxWidgets](https://wxwidgets.org/) or those that support [AccessKit](https://github.com/AccessKit/accesskit) such as [egui](https://github.com/emilk/egui).
  - For dynamic state changes: screen reader abstraction libraries such as [Prism](https://github.com/ethindp/prism "Prism cross-platform screen-reader abstraction library") can be used.
- Web Projects & Documentation:
  - Standard: [Web Content Accessibility Guidelines (WCAG) 2.2 Level AA](https://www.w3.org/TR/WCAG22/ "W3C WCAG 2.2 specification").
  - Structure & Visuals: Clean heading hierarchies (`h1` -> `h2` -> `h3`), semantic landmarks, descriptive link/button labels, automatic light/dark contrast, and descriptive `alt` text on images and diagrams.
  - For dynamic state changes: ARIA live regions.
- Screen Readers: NVDA, JAWS, Windows Narrator, Apple VoiceOver, and Orca.
- Input: Full keyboard-only navigation without focus traps or mouse-only controls, plus Braille display output via supported screen readers.

## Known Limitations

- Platform support and verification depth vary by project (for example, some native desktop tools target Windows UIA first before macOS/Linux).
- Check each repository's `README.md` or `docs/` directory (such as `docs/SR-CHECKLIST.md` in `riscfree`) for project-specific support matrices and tested screen readers.

## Reporting Accessibility Barriers

If you use a screen reader, Braille display, or keyboard-only workflow and hit a barrier in any of my projects, please report it—accessibility regressions are treated as first-class bugs:

- **Preferred**: Open an issue using the repository's **Bug Report** form, which includes dropdowns for OS and screen reader plus instructions for capturing speech logs.
- **Direct Contact**: Email `aarush.bhat04@gmail.com` or see [SUPPORT.md](./SUPPORT.md) for troubleshooting and escalation steps.
