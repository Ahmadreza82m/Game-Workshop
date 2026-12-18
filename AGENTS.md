# Game Workshop — Agent Instructions

## Product mission
Build Game Workshop: a mobile-first, Persian-first 3D game-world creation workshop for beginners. It helps users design, assemble, inspect, and export assets and environments for Godot. It is NOT a game engine, NOT a 2D game maker, and NOT a thin launcher for existing tools.

## Non-negotiable product requirements
- The primary workflow is real 3D modeling and 3D environment construction.
- An optional top-down 2D layout editor may generate a 3D blockout; it must never turn the product into a 2D game editor.
- Target Android phones first, including mid-range devices. Keep touch interaction, memory use, loading, and rendering performance in mind.
- Persian RTL is the default experience. Plan localization so English can be added without redesign.
- Make the product understandable to a complete beginner without hiding powerful controls from advanced users.
- Deliver complete, coherent features. Do not label unfinished mockups as working functionality.
- Keep the core workflow usable without AI or paid services. AI assistance is optional.
- Godot export is a core product outcome, not a decorative button.

## Required working method
1. Inspect the existing repository and current implementation before changing anything.
2. Read this file and `docs/DESIGN_SYSTEM.md` before UI work. Read the project specification if present.
3. Work in small, verifiable increments. After each increment run available checks, inspect errors, and fix regressions.
4. Prefer proven, maintained libraries and browser-native capabilities. Avoid adding dependencies without a concrete need.
5. Keep architecture modular: editor shell, viewport, scene/document model, tools, asset library, persistence, import/export.
6. Never overwrite user work or delete files without a clear reason. Do not expose secrets or API keys.
7. Do not claim a feature works until it has been run and tested. Record limitations honestly.
8. When blocked, investigate alternatives and continue with independent tasks; do not repeatedly ask the user to make technical decisions that can be safely decided from the project goals.

## Technical direction
The initial delivery should be a mobile-first web application/PWA unless repository evidence proves a better approach. A likely stack is TypeScript + React + Three.js/WebGL2, with IndexedDB for local projects and glTF/GLB plus documented JSON for interchange. Confirm compatibility and performance before locking dependencies. Do not prematurely build a native APK wrapper.

## 3D and export correctness
- Use physically meaningful scene data: transforms, hierarchy, geometry, materials, textures, lights, collision metadata, spawn markers, and supported animation data.
- Prefer glTF 2.0 / GLB for 3D interchange.
- Export must preserve supported transforms, materials, textures, hierarchy, and metadata. Document anything that cannot be represented directly.
- Validate generated files and test an actual import into Godot when the environment permits. Never assume a ZIP export is correct merely because it was created.

## UI quality bar
- Follow `docs/DESIGN_SYSTEM.md` consistently.
- Do not use generic AI-dashboard layouts, random gradients, excessive rounded cards, neon accents, or placeholder-looking controls.
- Design the whole product system, not just the landing screen: editor shell, tool panels, viewport, dialogs, asset browser, settings, onboarding, empty/error/loading states.
- The 3D viewport must remain the visual and functional focus.
- Touch targets must be comfortable; avoid desktop-only hover interactions.
- Every visible control must have a defined behavior. No dead buttons or fake progress.

## Accessibility and resilience
- Support RTL correctly, including mixed Latin technical terms.
- Use readable contrast, scalable text, keyboard accessibility where relevant, and clear focus states.
- Provide autosave status, recovery after reload, undo/redo foundations, and clear error messages.
- Avoid blocking the main thread with expensive geometry or asset operations; use workers where appropriate.

## First milestone: prove feasibility before expanding
Build and verify a thin vertical slice:
1. A polished responsive editor shell with a usable 3D viewport.
2. Create/select/move/rotate/scale a primitive mesh by touch.
3. Save and reopen a local project.
4. Export a small scene to GLB.
5. Import that GLB into Godot and verify its appearance and transforms.

Do not start a large feature catalogue until this slice works on a real Android device or a representative mobile browser test.

## Communication
At the end of each work session, report: files changed, features actually implemented, checks run and results, known issues, and the next concrete task. Be concise and factual.
