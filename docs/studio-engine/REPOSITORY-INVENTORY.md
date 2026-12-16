# Stage One — Connected GitHub repository inventory

> Audit checkpoint: 2026-12-16. This is a triage record, not a claim that any selected integration has been implemented. “Used” means selected as an integration source; “Merged” means its relevant capability is intended to be incorporated as a workflow rather than shipped as a standalone engine. Every excluded repository remains listed.

## Scope and retrieval

- Connected-account repositories returned by authenticated owner search: **141**.
- Public: **136**; private: **5**; archived reported: **0**.
- Search was paginated (100 + 41); page 3 returned zero.
- The separate user-supplied link document contains 75 URLs / 73 normalized repository roots. Those external sources are not conflated with account-owned repositories and require their own source-by-source audit.
- No external repository code has been copied into this branch at this checkpoint.

## Verdict rules

- **Used**: permissively licensed source with a clear pipeline role and sufficient evidence to select for integration. This is not yet a completed conversion.
- **Merged**: useful artist/agent workflow material that belongs inside the application workflow rather than as a separate runtime engine.
- **Excluded**: unrelated, empty, non-permissively licensed, superseded, or not yet verified to meet the production/legal bar. The reason is recorded per row.

## Complete account inventory

| Repository | Visibility | Verdict | Reason |
|---|---|---|---|
| `veora-sizen-dev/.-00-aakash-00-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/.-mattpocock-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/3d-gen` | public | excluded | Excluded — repository has no usable source content (reported size 0). |
| `veora-sizen-dev/actionmesh` | public | excluded | Excluded — FAIR Noncommercial Research License; not eligible for commercial production integration. |
| `veora-sizen-dev/afd-app-frontend` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/agency-agents` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/agent-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/agentic-council` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/ai-plugins` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/ai-saas-starter` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/ai-toolkit` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/android-dev` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/android-development` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/android-expert` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/android-kotlin` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/android-testing-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/anthropic-cybersecurity-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/anthropic-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Audio2Face-3D` | public | excluded | Excluded as a repository module — aggregator documents multiple components with different licenses; the separately distributed MIT SDK must be audited independently. |
| `veora-sizen-dev/awesome-copilot` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/azure-aigateway` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/azure-enterprise-infra-planner` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/backend-architect` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/backend-data` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/backend-security` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/BLA` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Blender-AI-Bridge` | public | excluded | Excluded — repository has no usable source content (reported size 0). |
| `veora-sizen-dev/blender-skills` | public | merged | MIT-licensed Blender artist/technical-art skill workflows; merge selected workflows into artist-facing production tasks, not as a renderer. |
| `veora-sizen-dev/blvck-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Capasitor` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/cc-skills-golang` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Chess-Titans-Pro-app-Legal-Documents` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/cinestudio` | public | excluded | Excluded — repository has no usable source content (reported size 0). |
| `veora-sizen-dev/cinestudio-1` | public | excluded | Excluded — repository has no usable source content (reported size 0). |
| `veora-sizen-dev/claude-android-ninja` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/claude-android-skill-android-development` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/claude-code` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/claude-code-guide` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/claude-conde-main` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/claude-plugins-registry` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/claude-supercode-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/claw-fullstack-developer` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/clerk-android` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/clerk-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/cloud_cmd_code` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/cloud-command-code` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/codex-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/ComfyUI` | public | excluded | Excluded — account copy has no usable source content (reported size 0); upstream public project is a separate source. |
| `veora-sizen-dev/cortex-claude-code-plugins` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Designarena-project` | private | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Development-skill` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/devops-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/dublyo-pocketbase` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Expo` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/facebook-react-native` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Flutter-flutter` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/FreeHand` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/full-stack-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/gci-agp-community-portal` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/george-plugins-backend-data` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Global-Academics-Articles-Researcher-Engine-` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/global-ai-saas-nextjs-resources` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Global-SaaS-Website-Better-Infrastructure-Parts` | private | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Global-SaaS-Website-Platform-Components-parts` | private | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Globalization-Healthcare` | private | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Google-AI-Studio-Android-Build-Mode-System-Instructions-v1` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/google-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Graphify` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Hunyuan3D-1` | public | excluded | Excluded — custom Tencent model license; legal review required. |
| `veora-sizen-dev/Hunyuan3D-2` | public | excluded | Excluded — custom Tencent model license; legal review required. |
| `veora-sizen-dev/Hunyuan3D-2.1` | public | excluded | Excluded — custom Tencent model license with territorial restrictions; legal review required. |
| `veora-sizen-dev/HunyuanVideo` | public | excluded | Excluded — Tencent Hunyuan community license; not an OSI-style permissive license. |
| `veora-sizen-dev/HunyuanVideo-1.5` | public | excluded | Excluded — Tencent Hunyuan community license; not an OSI-style permissive license. |
| `veora-sizen-dev/HunyuanVideo-Avatar` | public | excluded | Excluded — Tencent Hunyuan community license; not an OSI-style permissive license. |
| `veora-sizen-dev/HunyuanWorld-1.0` | public | excluded | Excluded — custom Tencent model license; legal review required. |
| `veora-sizen-dev/HunyuanWorld-Voyager` | public | excluded | Excluded — custom model license not approved for integration. |
| `veora-sizen-dev/HY-Motion-1.0` | public | excluded | Excluded — no permissive license verified in this audit. |
| `veora-sizen-dev/HY-World-2.0` | public | excluded | Excluded — custom model license not approved for integration. |
| `veora-sizen-dev/HY-WorldPlay` | public | excluded | Excluded — custom model license not approved for integration. |
| `veora-sizen-dev/Imported-LTX-Video` | public | excluded | Excluded — repository has no usable source content (reported size 0). |
| `veora-sizen-dev/instant-ngp` | public | excluded | Excluded from initial production integration; neural reconstruction research tool, separate license/performance audit required. |
| `veora-sizen-dev/Ionic-framework` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/ios-to-android` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/jd-aipay-skill` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/khaam-reminder` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Kotlin` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Legals-Documentations-of-QR-Code-Pro` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/lemo-opuscar` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/LTX-Video` | public | excluded | Excluded from the new core — Apache-2.0 codebase is explicitly legacy and no longer under active development. |
| `veora-sizen-dev/maison-valmont-85MB` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Maison-Valmont-Enterprise-Hospitality` | private | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Maison-Valmont-Enterprise-Hospitality-2` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/mapbox-android-maps-v10-to-v11-migration` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Master-QR-Pro-Legal-Compliance-Intelligence` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Master-QR-Pro-Legal-Documentations` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Master-QR-Pro-Legals-Documentations` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/MaterialX` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/Maui` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Microsoft-Skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/NativeScript` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/neuralangelo` | public | excluded | Excluded pending license and production-readiness verification; research-oriented neural reconstruction. |
| `veora-sizen-dev/nvdiffrast` | public | excluded | Excluded — NVIDIA Source Code License (1-Way Commercial), not approved as a permissive redistributable module. |
| `veora-sizen-dev/nvdiffrec` | public | excluded | Excluded pending license and production-readiness verification; research-oriented differentiable reconstruction. |
| `veora-sizen-dev/nvidia-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Official-imported-openAI-plugins` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Official-openAI-plugins` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/one-wave` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Open-Sora` | public | excluded | Excluded from the 3D core — generative-video research component; model/weight terms and operational fit require separate validation. |
| `veora-sizen-dev/openAI-plugins` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/openai-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/OpenColorIO` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/OpenCue` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/openexr` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/OpenImageIO` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/OpenRV` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/OpenSubdiv` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/OpenTimelineIO` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/orcheskit` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/owasp-security-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/pentest-agents` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/Personal-Ideas` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/phaya` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/pokayokay` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/ponytail` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/pytorch3d` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |
| `veora-sizen-dev/React` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/sam-3d-body` | public | excluded | Excluded — FAIR non-commercial research license; not eligible for commercial production integration. |
| `veora-sizen-dev/skill-mcp` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/skills-for-antigravity` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/skills-using-chrisbanes-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/specweave` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/spellbook` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/swift` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/swift-ios-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/swift-security-skill` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/trainwithshubham-skills` | public | excluded | No evidenced 3D-animation production capability established from this repository's current inventory metadata; retained here rather than silently discarded. |
| `veora-sizen-dev/TRELLIS` | public | excluded | Excluded pending model-weight license and production-readiness verification. |
| `veora-sizen-dev/Wan-2.2` | public | excluded | Excluded from the 3D core — video-generation model rather than a 3D scene/animation system; model terms require separate validation. |
| `veora-sizen-dev/Wan2.1` | public | excluded | Excluded from the 3D core — video-generation model rather than a 3D scene/animation system; model terms require separate validation. |
| `veora-sizen-dev/warp` | public | used | Selected permissive production-pipeline component; adapter and UI integration still pending. |

## Selected integration sources — initial evidence

| Source | Verified license/evidence | Intended role | Conversion status |
|---|---|---|---|
| `lemo-opuscar` | Code MIT; docs CC BY-NC 4.0; media and bundled assets have per-file terms | Existing deterministic film renderer, style library, audio, TTS, subtitle and export foundation | Audit only; no new adapter committed |
| `MaterialX` | Apache-2.0 | Cross-renderer material/look-development interchange | Selected; not converted |
| `OpenTimelineIO` | Apache-2.0 | Editorial timeline interchange | Selected; not converted |
| `OpenCue` | Apache-2.0 | Render-farm job scheduling | Selected; not converted |
| `OpenColorIO` | BSD-3-Clause | Color management | Selected; not converted |
| `OpenImageIO` | Apache-2.0 per upstream README; exact license file still needs path-level verification | Image I/O and processing | Selected provisionally; not converted |
| `openexr` | BSD-style three-clause license | HDR frame interchange | Selected; not converted |
| `OpenRV` | Apache-2.0 except components listed in `Notice.txt` | Review/playback | Selected; notice audit pending; not converted |
| `OpenSubdiv` | Tomorrow Open Source Technology License 1.0, differing from Apache-2.0 in trademark section | Subdivision surfaces | Selected provisionally; notice/compatibility review pending; not converted |
| `warp` | Apache-2.0 | GPU compute / simulation kernels | Selected; not converted |
| `pytorch3d` | BSD-style license | Geometry processing and 3D operators | Selected; not converted |
| `blender-skills` | MIT | Artist-facing modeling and technical-art workflows | Workflow merge selected; not converted |

## Confirmed exclusions with material legal/technical blockers

- `ActionMesh` — its repository contains a FAIR Noncommercial Research License; exclude from a commercial studio product.
- `sam-3d-body` — FAIR non-commercial research license; exclude from a commercial studio product.
- `nvdiffrast` — NVIDIA Source Code License (1-Way Commercial); not accepted as a permissive redistributable module.
- Tencent Hunyuan repositories — custom community licenses, including territorial limitations in some versions; exclude until legal approval, not silently treated as Apache/MIT.
- `HY-Motion-1.0` — no permissive license verified in the inspected root paths.
- `LTX-Video` — Apache-2.0 source but explicitly marked by its README as legacy and no longer actively developed.
- `Audio2Face-3D` — central collection README lists separately licensed SDK, training framework, model weights and datasets; only the separate MIT SDK is a possible future candidate after its own repository is audited.

## Current checkpoint

- Stage One account discovery and preliminary classification: complete for the 141 returned account repositories.
- The external 73-root source list: not yet individually audited or reconciled against the account inventory.
- Stage Two: initial Lemo Opuscar architecture, license and local static checks completed; per-repository deep audits and module conversions remain outstanding.
- Stage Three and Stage Four: not started. No user-facing features, plugin modules, or production pipeline changes are claimed as complete.
- No sample short has been rendered in this environment; see execution report for dependency and hardware blockers.