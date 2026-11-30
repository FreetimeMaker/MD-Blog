# Update from the 30.11.2026

## **Released on <t:1796033400:F> (<t:1796033400:R>)**

## **Categories: Releases, Blog, Websites, Docs, Apps, License Generator, Freetime Core, Linux, XMRiGUI**

## ****Update from the 30.11.2026****

### ****What's new in XMRiGUI v2.1.0?****

#### ****Added****

- **XMRiGUI now looks for an executable XMRig binary under /opt/xmrigui, alongside the application, in its miner/ subdirectory, and in the user's XDG data directory.**
- **If no miner is found, Diagnostics → Download official XMRig… can install the latest stable Linux x86-64 build from the official XMRig GitHub repository after confirmation. The installer checks the archive size and SHA-256 digest before installing without administrator privileges. It does not overwrite an existing binary.**

#### ****Changed****

- **Opening XMRiGUI no longer starts mining, even if profiles were active when the application last closed. Start mining manually or pass the explicit start command. Downloading XMRig does not start it either.**

### ****What's new in License Generator v1.2.0?****

#### ****Added****

- **Combine multiple licenses in one editable document. In the GUI, append templates to the existing text; in the CLI, repeat --license or enter a comma-separated selection, and use --edit to open the draft in your editor.**
- **Added a PNG app icon for the GUI window and Linux application menu.**
- **Added make install and make uninstall for direct installation from source. Debian and RPM builds can install missing packaging tools automatically.**

#### ****Changed****

- **The CLI and GUI fetch selected license texts from the SPDX API first and fall back to bundled templates if no valid online text is available.**
- **Interactive CLI generation asks for the project name and author. The CLI and GUI default the copyright year to the first Git commit's author year, or the current year if there is no commit.**
- **The GUI shows the destination before saving. Inside a Git working tree, it always targets LICENSE at the repository root; elsewhere, the project name suggests an editable filename.**

### ****What's new in Freetime Core v4.0.2?****

#### ****Version consistency****

- **Bumped the shared release version, Android/desktop SDK constants, SDK identity test and current dependency examples to `4.0.2`.**
- **Increased the Android sample version code to `7`; its version name remains derived from the shared release version.**

#### ****Tagged build compatibility****

- **Kept the publication consolidator compatible with legacy Python 3 runtimes on JitPack by replacing f-strings, newer string helpers and newer `pathlib` APIs without weakening metadata, checksum or path-boundary validation.**
- **Normalized a leading `v` in the shared release version before staging artifacts and invoking strict SemVer validation.**
- **Restricted Maven-local publishing to unified publications so native root/target publications cannot collide with them, and added an optional `pythonExecutable` Gradle property.**
- **Added regression coverage for compatibility helpers and publication configuration. Existing release tags are not moved; remote JitPack hosting remains unverified.**
