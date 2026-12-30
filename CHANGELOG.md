# Changelog

## 30 December 2026 — NAI branding

Updated the site header, favicon, Apple touch icon and social preview with the approved charcoal/navy logo. Retained the published pages and Wake downloads.

## 3 November 2026 — detailed Wake guide publication approved

Josh explicitly says “Yes you can publish” in Wake thread 01a19ed5-af85-7b51-a9e2-5a499af98283 after the prepared guide preview. This authorizes this guide/CSS publication and necessary website Git commit/main push through GitHub → Vercel. Canonical Wake ADR-047 / BUG-028/029/030. Publish from production baseline baf80e1 in an isolated checkout, preserving newer unapproved installer preparation in the original checkout. Windows 0.4.5, local Android 1.5.3/code 8, iPhone build 15 and all archives remain unchanged. Current guide includes Fast Startup versus BIOS Fast Boot, Windows sign-in options and unconfirmed command outcomes. Dan’s Ethernet Sleep → Wake works; shutdown Wake remains unresolved. No native build, credential/settings change or real power action. Require matching commit/READY domains, live page/mobile guide and binary-manifest continuity after push. See WAKE_SETUP_PUBLICATION.md.

## 3 November 2026 — combined tester update (prepared locally)

- Stage Windows Agent 0.4.5 setup EXE as primary, with optional 0.4.5 ZIP, and the selected release-signed local Android 1.5.3/code 8 APK. Update links, versions, exact bytes and SHA-256 together.
- Update setup/Overview/pairing and Android data-preserving upgrade guidance; retain unsigned/internal-beta, Windows interactive and Pixel Android 17 acceptance limits.
- Preserve platform detection, recommended-card order, manual selection, iPhone build 15 and all older hosted files. Verify full loopback transfers and APK identity/signature. No publication.

## 3 November 2026 — download device detection (prepared locally)

- Move the detected or manually selected platform's full card first on desktop/mobile, with matching reading/keyboard order; unknown-device automatic mode restores the default order.

- Recommend the current Windows, Android or provisioned-iPhone beta from browser device hints, with a manual selector and all packages still visible.
- Reuse verified card links and retain beta/testing/platform restrictions. Unknown devices and disabled JavaScript keep the full download list; detection stays in the browser. Not yet published.

## 3 November 2026 — Nov build 002

- Update current downloads to verified Windows Agent 0.4.4 and Android Wake 1.5.2/code 7, with matching immutable filenames, sizes and SHA-256 values.
- Add iPhone Wake 1.5.2/build 15 metadata and stable provisioned-device ad-hoc installation page; no App Store or expiring binary link.
- Use Wake + Dawn without the main corporate byline; retain footer attribution.
- Clarify router/ISP-dependent internet wake, local-only beta power controls and encrypted internet status/history. Keep internal/beta/physical-acceptance gates.
- Preserve older hosted archives and hashes through the release build. No binary rebuild/repack, held 0.4.3 distribution, access change or new Command documentation.

## 27 October 2026 — Wake Downloads

- Add Wake by NAI Systems Downloads page, site-wide navigation/footer links and a home-page callout.
- Stage corrected Windows Agent 0.4.1 beta ZIP with its matching version, exact byte size and checksum; remove the superseded ZIP and stale-instructions notice.
- Stage verified Android beta 1.5.0 / version code 5 APK under an immutable versioned filename, with exact size, SHA-256 and installation help. Retain pending physical-device testing notices.
- Add installation, pairing, invitation privacy and known-beta-limit help with responsive layouts and keyboard-accessible disclosures.
- Prepare a verified public-only static output, installer manifest, Vercel build/download headers and publication/rollback review instructions; no remote deployment performed.
- Published through the approved GitHub → Vercel route; both complete public installer downloads match recorded sizes/SHA-256 and mobile navigation passed. Beta and pending physical-testing notices remain. Live verification results are recorded in CURRENT_STATUS.md.
