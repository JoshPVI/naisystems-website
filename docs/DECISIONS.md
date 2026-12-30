# Decisions

## 30 December 2026 — NAI branding

Use the approved charcoal/navy NAI logo on the corporate site. Use distinct asset names to refresh browser and social preview caches. Keep /favicon.ico and /apple-touch-icon.png identical to the corresponding named assets for clients that request those paths directly.

## 3 November 2026 — detailed Wake guide publication approved

Josh explicitly says “Yes you can publish” in Wake thread 01a19ed5-af85-7b51-a9e2-5a499af98283 after the prepared guide preview. This authorizes this guide/CSS publication and necessary website Git commit/main push through GitHub → Vercel. Canonical Wake ADR-047 / BUG-028/029/030. Publish from production baseline baf80e1 in an isolated checkout, preserving newer unapproved installer preparation in the original checkout. Windows 0.4.5, local Android 1.5.3/code 8, iPhone build 15 and all archives remain unchanged. Current guide includes Fast Startup versus BIOS Fast Boot, Windows sign-in options and unconfirmed command outcomes. Dan’s Ethernet Sleep → Wake works; shutdown Wake remains unresolved. No native build, credential/settings change or real power action. Require matching commit/READY domains, live page/mobile guide and binary-manifest continuity after push. See WAKE_SETUP_PUBLICATION.md.

## 3 November 2026 — scoped publication approval

Josh's “Just publish” authorizes committing/pushing the prepared combined tester update, including platform detection/card ordering, via the existing GitHub main → Vercel integration. This supersedes the preparation-only boundary for this candidate; it does not change access settings, beta/device gates or future publication requirements. Verify deployed source commit/READY state, full public installer bytes/hashes, archives, mobile selection/navigation and internal-file exclusions after deployment.

## 3 November 2026 — combined tester artifact handoff

Josh selected the existing-release-key-signed local Android 1.5.3/code 8 APK alongside Windows Nov build 004. Use its own immutable filename/bytes/hash; do not substitute the same-code cloud artifact or debug intermediate. Offer Windows setup EXE as primary and ZIP inside an optional disclosure. Preserve the complete iPhone identity/destination and all prior hosted archives. Record Windows and Android manifest provenance separately because the Android source/config batch remains Nov build 003. Keep recommendation selection derived from the primary card link. Add no publication authority, access expansion or native/physical acceptance claim; prepare/preview only.

## 3 November 2026 — advisory system detection

Josh also requests promoting the recommended platform's complete card. Move existing DOM nodes (rather than CSS order alone) to preserve consistent visual, reading and keyboard order and existing disclosure state. Keep the other cards in default relative order, resetting fully when no automatic match exists.

Use browser platform hints with user-agent fallback solely to recommend a download, never to redirect or start a download. Keep every package visible and provide a manual override because browser identities can be reduced or masked. Do not treat iPad as a provisioned iPhone or infer x64 compatibility/provisioning from detection. Copy the recommendation's link and attributes from the existing verified platform card rather than maintaining duplicate versioned targets. No detection telemetry, storage, dependency or server-side logic is needed. Prepare this change locally; the prior batch publication does not authorize a new deployment.

## 3 November 2026 — Nov build 002 handoff and archive retention

Josh requests the Nov build 002 update and reaffirms existing website publication authority without widening access. Source current versions, byte sizes and hashes from the canonical build manifest. Keep old hosted binaries in an explicit archive list so a new deployment preserves their URLs, while current page choices use only the corrected 0.4.4/1.5.2 batch. Do not expose the held 0.4.3 artifact or self-host the ad-hoc IPA; use the verified stable iPhone build page. Use Dawn + Wake in primary branding and retain secondary/legal attribution. Maintain explicit local-only beta power controls, encrypted internet status/history and router/ISP-dependent wake wording. No new Command documentation or public-release clearance.

## 27 October 2026 — Static Wake downloads

Prepare a dedicated Downloads page within the existing static site, with consistent links from all pages and a home-page callout. Use the existing stylesheet and approved Dawn geometry; no framework or additional runtime dependency is needed.

Keep product versions explicit. Stage the existing Windows ZIP byte-for-byte for review. Display Android's actual pending state until a completed APK is verified; build status is a secondary link, not a download substitute.

Josh's subsequent Windows handoff authorizes replacing the staged package with Agent 0.4.1, updating all release details together and removing the superseded archive. This resolves the earlier packaging discrepancies without changing Wake source or publishing the website.

Josh's Android handoff authorizes downloading the finished build 5 APK, checking its manifest identity/version and signature, and staging it as `Wake-1.5.0-android-build-5.apk`. Never overwrite that immutable filename with different bytes. Package verification permits replacing the pending-download UI; Android remains beta with physical-device testing pending.

Cloud access is separate from installer distribution and local pairing. Publish setup guidance only; all live codes and recovery material remain private. Preparation is authorized; publication remains a separate review step requested by the user.

## 27 October 2026 — publication preparation

Use the verified existing Vercel Git integration for publication after approval. Both installer files fit regular GitHub limits; the total site exceeds Hobby's CLI source-upload allowance, so direct CLI upload is not the prepared route. Package an explicit allowlist into `dist/` rather than serving the repository root. Verify installers and preserve beta/testing notices during packaging. Keep current production deployment identity as the rollback baseline. No remote settings or Git state changes are part of preparation.
