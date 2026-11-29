# Accessibility Statement for FlowTube

## Commitment
FlowTube is committed to making audio management and metadata tagging accessible to as many Windows users as possible, including people with disabilities. We welcome feedback from users and assistive technology testers to help us identify and remove barriers.

## Current Status & Conformance
FlowTube is an independently developed Windows desktop application and has **not yet undergone a formal accessibility audit** against standards such as **WCAG 2.1 Level AA** or **EN 301 549**. While we aim for clear layout organization and keyboard convenience (such as `Ctrl + V` clipboard support), some interface elements may not yet be fully accessible.

## Supported Environments
* **Operating System:** Windows 10 / Windows 11
* **Supported Browsers (Controlled Window):** Chrome, Brave, Firefox, Edge, and Safari (configured via `app_config.ini`)
* **Assistive Technologies:** Not yet formally tested with screen readers (such as Windows Narrator, NVDA, or JAWS).

## Known Limitations
Based on the current interface design (v1.5), users may encounter the following limitations:
1. **Icon-Only Action Buttons:** The **Tag Search**, **Cover Art**, and **Download** buttons in each of the 3 download slots rely on visual icons without visible text labels, which may lack descriptive announcements in screen readers.
2. **Color-Based Status Indicators:** Button states (such as the Tag Search success state) and slot headers rely heavily on color changes and background graphics, which may reduce contrast or be difficult to distinguish for users with color vision deficiencies or low vision.
3. **No Keyboard-Only Navigation:** Full `Tab`-order navigation and visible keyboard focus outlines across all 3 slots and toolbar buttons does currently not support action buttons(`REPLAY`, `CONFIG`, ...).

## Accessibility Features Currently Available
* **Keyboard Shortcut Support:** Press `Ctrl + V` while FlowTube is focused to paste cover art directly from the clipboard without using a mouse.
* **Plain-Text Configuration:** Advanced settings (output format, browser selection, file paths) can be edited directly in `app_config.ini` using any accessible text editor.
* **Audio Feedback:** Includes startup audio feedback (customizable/replaceable in `data/static_media/`).

## Feedback & Reporting Barriers
If you encounter an accessibility barrier while using FlowTube, please let us know so we can prioritize improvements in future releases:
* **GitHub Issues:** [Open an accessibility issue](https://github.com) and include `accessibility` in the title or labels.
* **Email:** Contact the author directly at [Florian.Knecht.Software@outlook.com](mailto:Florian.Knecht.Software@outlook.com).

When reporting an issue, please include your Windows version, any assistive technology you are using (e.g., NVDA, Narrator, High Contrast mode), and a brief description of the barrier.
