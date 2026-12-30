# Changelog

## v1.1.0 - 2026-12-29

- Quick Start: first scenario from a blank slate (no autoreg.md), with upgrade to autoreg.md (#16) (eca738f)
- Document cloud services, accounts and billing (#17) (877fd35)
- fix(deps): update @vitejs/plugin-react to 5.2.0 for Vite 8 (#15) (8d4aaa2)
- Credits: show Pro vs bought credits in the credit chip tooltip (#14) (a66c68b)
- Merge pull request #13 from autoreg-ai/fix/restore-firebase-11 (5601acf)
- fix(deps): restore firebase to ^11.10.0 (53d3a68)
- Merge pull request #11 from autoreg-ai/feature/stripe-billing (4b6411c)
- feat(billing): exactly-once credit flush, billing links, Firestore rules (5c03409)
- chore: update dependencies to latest versions (2815589)
- fix: add repository metadata to package.json (421129b)

## v1.0.0 - 2026-11-06

- Merge pull request #10 from autoreg-ai/deltas (f2092ad)
- fix: honour PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD in postinstall (c4696e9)
- fix: enhance defect command options with project context and default behavior (7d8bf07)
- feat: implement pending spec delta handling and user notifications (f2b915f)
- Add repair validation and restoration mechanisms for test scenarios (d9a67ef)
- delta generation issue fix (7d099e1)
- Refactor project structure to remove .autoreg prefix from defect and fix paths (9aedace)
- feat: add electron output verification and clean build process (27d28ce)
- feat: enhance project creation and logging functionality with autoreg.md integration (a09ba6b)
- feat: implement API scenario flow component and related functionality (db41c19)
- feat: add voice input functionality with transcription support (f2d43e9)
- feat: add autoreg.md path resolution and project scaffold (7f109e3)

# Changelog

## v0.3.39 - 2026-09-15

- Merge pull request #9 from autoreg-ai/firebase_1 (3b64f08)
- feat: implement password reset functionality and update localization strings (05275ee)
- feat: add legacy Supabase schema for content reports and user devices (f548d43)
- fix: clear context chip after sending message to prevent lingering state (4d5c601)

# Changelog

## v0.3.38 - 2026-07-23

- feat: rename AR Agent to Reggie across documentation and localization files (5082c2e)
- Add localization for application strings (45f0fdc)
- feat: extend OAuth timeout and enhance loading state handling in LoginScreen (594a8d4)

## v0.3.37 - 2026-07-17

- feat: implement reporting features for AI-generated content and contact support (9363177)
- feat: add machine_id tracking and enhance public IP logging during startup (7b25d91)

## v0.3.36 - 2026-07-15

- fix: implement single test run restriction and enhance user prompts for active runs (8999a19)
- fix: update GitHub Actions to use latest versions of checkout and setup-node (492c308)
- fix: correct changelog entry for device tracking enhancement (eb6f432)

# Changelog

## v0.3.35 - 2026-07-15

- fix: refactor MCP command handling and enhance error reporting in ToolStatus component (b84a9cb)

## v0.3.34 - 2026-07-14

- fix: enhance device tracking and improving device recording logic (a126ab7)
- fix: update auto-organize tool to modify the project's single plan file and improve JSON handling in Markdown rendering (bac026f)

## v0.3.33 - 2026-07-13

- fix: refactor MCP CLI path resolution to use resolvePackagedAtPlaywrightPath for consistency (cda1344)

## v0.3.32 - 2026-07-13

- fix: remove unnecessary environment variable and ensure browser preparation step is included for Windows and macOS builds (a8a504b)

## v0.3.31 - 2026-07-12

- 0.3.30 (abb2f5b)
- fix: revert version number to 0.3.29 in package.json (d647775)
- 0.3.30 (411919e)
- feat: enhance OpenAI integration with improved error handling and message structure refactor: streamline spec context packing and scenario message generation fix: update App component to reference autoreg spec from disk instead of embedding (6efd151)
- Test generation logic fixes (5c3d7fb)
- package.json updated with correct version (06a5dba)
- log correction (f36789f)
- feat: add update-docs command to sync changelog and version to docs project (c75ab68)

## v0.3.30 - 2026-07-12

- fix: revert version number to 0.3.29 in package.json (d647775)
- 0.3.30 (411919e)
- feat: enhance OpenAI integration with improved error handling and message structure refactor: streamline spec context packing and scenario message generation fix: update App component to reference autoreg spec from disk instead of embedding (6efd151)
- Test generation logic fixes (5c3d7fb)
- package.json updated with correct version (06a5dba)
- log correction (f36789f)
- feat: add update-docs command to sync changelog and version to docs project (c75ab68)

## v0.3.30 - 2026-07-12

- feat: enhance OpenAI integration with improved error handling and message structure refactor: streamline spec context packing and scenario message generation fix: update App component to reference autoreg spec from disk instead of embedding (6efd151)
- Test generation logic fixes (5c3d7fb)
- package.json updated with correct version (06a5dba)
- log correction (f36789f)
- feat: add update-docs command to sync changelog and version to docs project (c75ab68)

# Changelog

## v0.3.30 - 2026-07-10

- No changes recorded

## v0.3.29 - 2026-07-10

- Merge pull request #8 from autoreg-ai/SIT-1 (9166ef7)
- feat: add missing appx manifest assets for Windows build support (b0f6850)
- feat: enhance scenario generation with authored steps and spec context packing (1eb800c)

## v0.3.28 - 2026-07-10

- feat: update external link for upgrade pricing in CreditChip component (7c2e409)
- feat: refactor cloud logger initialization and enhance device ID handling (46b191e)
- feat: refactor environment handling and improve default environment name derivation (7b99edc)

## v0.3.27 - 2026-07-10

- feat: add external link for generating specifications in New Project Dialog (6e87cf8)

## v0.3.26 - 2026-07-08

- feat: update Microsoft Store package identity and improve Edge browser handling in Playwright executor (65cbe65)

## v0.3.25 - 2026-07-08

- feat: update Microsoft Store packaging to use .appx format and improve upload process (bdcf9f4)

## v0.3.24 - 2026-07-08

- feat: add Microsoft Store packaging and improve Playwright browser readiness checks (5cc601e)

## v0.3.23 - 2026-07-08

- feat: enhance Playwright browser provisioning and management (337692b)
- feat: Implement Playwright browser provisioning and OAuth enhancements (223fadd)

## v0.3.22 - 2026-07-06

- feat: implement device tracking and registration for signed-in users (fd0648f)
- feat: add test parameter environments management (6c21747)
- feat: propagate and display OAuth provider errors in the login UI (aa2e56d)
- refactor: update cloud verification to use CF_PROXY_URL and enhance logging for verification processes (306f09e)
- fix: update pinned public key for spec verification (c1d5a60)
- refactor: remove unused MCP client placeholder and clean up selector validation logic (628bf34)
- refactor: remove unused MCP client placeholder and related components; simplify test plan generation instructions (a7e0662)
- docs: rewrite project documentation to reflect new Electron-based architecture, updated build scripts, and proprietary licensing (1a1dc86)
- feat: implement cryptographic verification for autoreg.md files to detect tampered or forged specifications during project import. (442e2d3)
- feat: add dismiss buttons to error and canceled state notifications in AutoRegThread (6db08b5)
- feat: enhance report export functionality and add insights feature (5d8d690)

## v0.3.21 - 2026-07-03

- feat: implement drag-and-drop functionality for scenario reordering in plans (9a4d97a)
- ci: remove S3 CORS workflow (4883a11)
- ci: add workflow to apply CORS policy to binaries bucket (6da95f9)

## v0.3.20 - 2026-07-03

- fix: improve DMG build reliability by disabling Spotlight and XProtect during packaging refactor: remove local IP retrieval from machine info telemetry (9528caa)

## v0.3.19 - 2026-07-03

- feat: add machine info telemetry and record device on user during authentication (44ef43b)
- feat: upload release manifest to stable S3 URL for client access (aed2187)

## v0.3.18 - 2026-07-03

- fix: disable Spotlight indexing to prevent flaky hdiutil detach during macOS build (d544b46)

## v0.3.17 - 2026-07-03

- chore: update AutoReg icon asset (3e7f08b)

## v0.3.16 - 2026-07-03

- refactor: streamline S3 upload process and update release manifest generation (c2bbb10)

## v0.3.15 - 2026-07-03

- Merge pull request #7 from autoreg-ai/SIT (a5506c6)
- Merge branch 'main' into SIT (0c3212c)
- 0.3.7 (0348e09)
- feat: add AWS S3 upload for release binaries and manifest generation (87c8d07)
- feat: add dark mode support with new logo and patch dangling tool calls in chat graph (a98cb12)
- feat: enhance ScenarioPreview with relative time and duration formatting, add keyboard navigation, and improve UI feedback (5f7351b)
- feat: add model selector and action bar for message interactions (d666c17)
- Refactor plan management and scenario handling (72c9a89)
- feat: implement ask_user_question tool and integrate approval prompt in UI (18ac481)

# Changelog

## v0.3.14 - 2026-07-02

- No changes recorded

## v0.3.13 - 2026-07-01

- ci: upload Windows/macOS installers to S3 as a public download CDN (09f3c8f)
- ci: remove publish-to-docs-repo job from release workflow (f3a756c)

## v0.3.12 - 2026-07-01

- ci: publish changelog/version to autoreg-ai/autoreg, drop binary hosting (09a26ed)
- ci: disable broken publish-to-docs-repo job (982f4d4)

## v0.3.11 - 2026-07-01

- feat: add changelog update script and modify release workflow to include changelog (350bbae)
- ci: fix release version step and stop publishing GitHub Releases to autoreg (fde4ca2)

## v0.3.10 - 2026-07-01

- ci: fix release version step and stop publishing GitHub Releases to autoreg (fde4ca2)

