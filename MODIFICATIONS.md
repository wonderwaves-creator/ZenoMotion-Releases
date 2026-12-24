# Modifications

ZenoMotion is a modified version of AbsentMotion. The base is **AbsentMotion v5.6.0**, which is published under the
Apache License 2.0. ZenoMotion also includes updates ported from the Apache-2.0 AbsentMotion releases v5.6.1, v5.6.2,
v5.6.3, v5.6.4, v5.6.5, v5.7.0 and v5.7.1.

## What changed

- The app was renamed from AbsentMotion to ZenoMotion and the package changed from `app.absentmotion` to
  `app.zenomotion`.
- Updates from AbsentMotion v5.6.3 and v5.6.4 were ported and rebranded: the six new effects (Volumetric Clouds,
  Pixel Sort, Sprite Corruption, Code Disintegration, Bitwise Corruption and Vaporize), zoomed effects sharp rendering,
  Move pad XYZ rotation, the rotation dial improvements, Speed > Remap time graph, Replace missing files, DaFont search
  in the font browser, the Allow unsigned tools setting, path point easing and the related Android, 3D and effect fixes.
  Upstream contributors for those updates include Hada45 (XYZ rotation on the Move pad) and Mandrusian (rotation dial
  improvements); their contributions are credited in `NOTICE`.
- Updates from AbsentMotion v5.6.5, v5.7.0 and v5.7.1 were ported and rebranded: the Home Presets tab with preset
  backup, load and preview, the Time Slice (slit-scan) effect, the Text Physics effect on the dyn4j 5.0.2 rigid-body
  solver (new `org.dyn4j:dyn4j` dependency in `android/build.gradle.kts` and `pc/build.gradle.kts`, used by
  `shared/kotlin/app/zenomotion/physics/TextPhysics.kt`), 2D Collider as a wall for Text Physics, selective Paste Style
  options, the Hot Color colour wheel, custom Emoji Style, recording pause/resume and take playback, background
  downloads and imports with a progress notification, the Android computer layout and hardware keyboard/mouse
  shortcuts, Preview Quality settings with Auto, Export Group inside a group, Media Missing "Don't show again",
  effect pack size up to 200 effects, the Linux encoder guard and encoder probe in a child process, the group trim and
  preview fixes, and the related export, playback, memory and import fixes. ZenoMotion keeps its own advanced keyframed
  Speed Curve and theme. Upstream contributors for these updates include Mandrusian (rotation dial and group fixes),
  sanzydev (Linux encoder probe), skybord32222 (Text Physics physics code) and dexkaua (selective Paste Style basis);
  their contributions are credited in `NOTICE`.
- The interface, icons, splash, website, store listing, help pages and translations were rebranded.
- New ZenoMotion features and additions were added on top of the upstream code:
  - MCP server for Android and desktop (`shared/kotlin/app/zenomotion/mcp/`, `McpEditorHost.kt`,
    `EditorCommands.kt`, `AndroidMcp*.kt`, `DesktopMcpHost.kt` and the Android MCP foreground service),
    including the editor command layer and MCP tools.
  - ZenoMotion accounts and profile: email OTP and Google sign-in, profile and connected devices,
    30-day account deletion, and secret storage (Android Keystore, Keychain, permission-restricted key file).
  - ZenoMotion Pro plan: `ProState` entitlement checks, the `ProGate` paywall, subscription management UI,
    Razorpay billing backend (Supabase Edge Functions), gating for Pro fonts, effect packs, AI tools,
    captions, resolutions above 1080p, AI Smooth interpolation and MCP, and the Free-plan export watermark.
  - Character and rig animation: character library, cel-based character clips, rigs, poses, lip sync,
    expression and animator dialogs, rig runtime and native bridge, Characters and Rig Studio screens.
  - 3D model rig and mesh tools: model rig, IK, auto-rig, model actions and presets, GLB import/export,
    mesh generators, mesh sculpt and Mesh panel, sound and VFX presets.
  - Sound Studio and the SFX synthesizer.
  - Drawing and motion tools: bucket fill, cel animation and cel sheets, clip actions, text animators,
    trim paths, track mattes, component instances and stroke shaping.
  - Physics motion with the bundled Box2D engine, physics dialog and actions.
  - Web scenes and web export: web scene layers, keyframed web parameters, Web panel and export capture.
  - Extra AI and audio tools: Depth Anything V2 Small depth map, MDX voice separation over ONNX Runtime,
    FFT/DSP voice isolation, pose model, cutout save, AutoCut, the TextStyles gallery and the Studio home,
    Studio icons and Studio theme.
  - ZenoMotion splash animation and brand mark, redesigned login, profile, paywall, home and settings
    screens, added or updated translations (including Hindi), design mockups and store/website artwork,
    additional tests and brand tooling.
- Existing features, effects, assets and texts were modified or extended. ZenoMotion-added features that
  extend upstream files (for example AI tools, export, settings and editor screens) keep the upstream
  Apache-2.0 header on those files; the original ZenoMotion-only files listed above carry the proprietary
  header described below.
- The upstream community and support links (the Discord server and the Google Forms for bug reports, feature
  requests and Community submissions) were removed, along with the README link discovery that fed them; the
  remaining report button opens the project's own issue tracker.
- The update check, APK downloads and AI model packs are served from the `ZenoMotion-Releases` repository, community
  data from the public `ZenoMotion-Community` repository, and the website and guide from Cloudflare Pages
  (`https://zenomotion.pages.dev`).
  The RIFE smooth-motion models and the Whisper caption models, previously fetched from the rife-ncnn-vulkan
  project and Hugging Face, are mirrored there too, so every model the app downloads comes from the project's own
  repositories. The source repository stays private.

## Where the notices are

- Every modified source code file starts with an SPDX header that names the AbsentMotion authors, the Apache License
  2.0 and the fact that ZenoMotion changed the file.
- Every new ZenoMotion source code file starts with an SPDX header that names wonderwaves-creator and the
  proprietary licence reference:

      SPDX-FileCopyrightText: 2026 Mahesh Kandakatla (wonderwaves-creator)
      SPDX-License-Identifier: LicenseRef-ZenoMotion-Proprietary

  This covers all original ZenoMotion code, including the accounts, profile, secret storage, Pro plan,
  billing, paywall, watermark, MCP, character and rig animation, model rig and mesh, Sound Studio and SFX,
  drawing and text animation, physics, web scenes and web export, the additional AI tools and their tests.
- Help pages, translations (including the ZenoMotion additions to the Hindi and other languages), artwork,
  design mockups and other data files are covered by the same notices in `NOTICE` and by this file and
  `EULA.md`; they are not code.
- Added third-party components not present in upstream AbsentMotion (for example Box2D and the Instrument
  Serif font) are listed in `THIRD_PARTY_NOTICES.md` under their own licences.
- The upstream attribution is in `NOTICE`; the licence split is explained in `LICENSING.md`.
- The full diff is `git diff v5.6.0..HEAD`. The repository is private, so authorised contributors can see it.

Nothing in this file changes the licence of any file; it only records what was modified.
