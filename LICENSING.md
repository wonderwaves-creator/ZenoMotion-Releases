# Licensing

ZenoMotion is built from AbsentMotion and adds its own code. The two kinds of code are licensed separately, and every
source code file that ZenoMotion added or changed says which one it is in its first lines.

## Upstream code: Apache License 2.0

ZenoMotion is based on AbsentMotion v5.6.0 and includes upstream updates through v5.7.1. The files that come from
AbsentMotion, and the parts of files that come from it, are Copyright 2026 The AbsentMotion authors and are licensed
under the Apache License 2.0 (`LICENSE`).

Every modified upstream source code file starts with:

    SPDX-FileCopyrightText: 2026 The AbsentMotion authors
    SPDX-License-Identifier: Apache-2.0
    Modified by Mahesh Kandakatla (ZenoMotion, wonderwaves-creator) in 2026; see NOTICE and MODIFICATIONS.md.

The upstream attribution is in `NOTICE`, the third-party notices are in `THIRD_PARTY_NOTICES.md`, and the app shows
the same texts under Settings → About → Open source licenses. The credit "Based on AbsentMotion by the AbsentMotion
authors, https://github.com/Comett1225/AbsentMotion" is kept there.

## ZenoMotion original code: proprietary

The original ZenoMotion code, the ZenoMotion changes and additions, and the ZenoMotion name, logo, splash screen, app
icon, website artwork and store artwork are Copyright 2026 Mahesh Kandakatla (wonderwaves-creator) and are
proprietary under `EULA.md`.

Original ZenoMotion source code files start with:

    SPDX-FileCopyrightText: 2026 Mahesh Kandakatla (wonderwaves-creator)
    SPDX-License-Identifier: LicenseRef-ZenoMotion-Proprietary

They include, among others:

- every original ZenoMotion feature and its files, not limited to the following areas:
  - accounts, sign-in, profile, connected devices and secret storage (`library/auth/`, `AndroidGoogleSignIn.kt`,
    `KeystoreAuthStore.kt`, `SecretStore.kt`, `LoginScreen.kt`, `ProfileScreen.kt`, `AppGate.kt`);
  - the Pro plan, entitlement, paywall, subscription screens, billing backend and Free-plan watermark (`pro/`,
    `ProScreens.kt`, `ProGate.kt`, `Watermark.kt`);
  - the MCP server, bridge, tools and editor commands (`mcp/`, `McpEditorHost.kt`, `EditorCommands.kt`,
    `AndroidMcp*.kt`, `DesktopMcpHost.kt`, the Android MCP service);
  - characters, rigs, poses, lip sync, model rig and mesh tools (`model/Character*.kt`, `Rig*.kt`, `ModelRig*.kt`,
    `ModelAction*.kt`, `Mesh*.kt`, `rig/`, `library/*Store.kt`, `CharactersScreen.kt`, `RigStudioScreen.kt`);
  - Sound Studio, SFX synthesis, audio FFT/DSP and voice isolation (`audio/SfxSynth.kt`, `audio/Fft.kt`,
    `SoundStudioScreen.kt`, `ai/Mdx.kt`, `android/.../OrtMdx.kt`);
  - drawing and motion additions: bucket fill, cel animation, text animators, trim paths, track mattes,
    component instances, stroke shaping, cutout save, AutoCut and text style gallery;
  - physics motion (`PhysicsEngine.kt`, `PhysicsMotion.kt`, `PhysicsDialog.kt`, the Box2D JNI bridge);
  - web scenes and web export (`Web*.kt`, `WebPanel.kt`, `WebSceneView.kt`);
  - additional AI tools: depth map, pose model and their native/desktop stand-ins;
  - the Studio home, Studio icons, Studio theme, splash animation, ZenoMotion wordmark and Hindi/other
    translation additions, design mockups and ZenoMotion artwork files;
- `tools/brand_icons.py` and the ZenoMotion artwork files.

## Third-party code and assets

`third_party/`, downloaded AI models, fonts, effect packs and the libraries listed in `THIRD_PARTY_NOTICES.md` keep
their own licences. Nothing in `EULA.md` changes them. This includes Box2D (MIT) and the Instrument Serif font
(SIL Open Font License 1.1), added by ZenoMotion and listed in `THIRD_PARTY_NOTICES.md`.

FFamp is vendored in `third_party/FFamp/` (not a git submodule) and is a fork of the upstream FFamp; its own code is
Apache-2.0, while some FFmpeg-derived files are LGPL-2.1-or-later and the codec libraries it links are LGPL. Anyone who
distributes a binary build must make the complete corresponding source of FFamp (`third_party/FFamp/`, also kept in the
project's `FFamp` repository) and the source archives of those LGPL libraries available to recipients; see the FFamp
entry in `THIRD_PARTY_NOTICES.md`.

## The app as a whole

A build of ZenoMotion is a derivative work that contains both kinds of code. A recipient of a build gets the
Apache-2.0 rights in the upstream parts and the rights in `EULA.md` in the ZenoMotion parts. Nothing in `EULA.md`
reduces, replaces or relicenses the upstream parts.
