# Game Workshop — Design System

## 1. Design intent
Create a distinctive, premium-feeling 3D creation environment: precise, calm, technical, tactile, and cinematic. It should feel like a purpose-built creative instrument, not a generic admin dashboard and not a clone of Blender, Unreal Editor, or a template marketplace.

## 2. Visual direction
- Base: layered graphite and charcoal surfaces, with enough tonal separation to read panels clearly. Avoid an almost-black wall of indistinguishable surfaces.
- Accent: one restrained warm-metallic or mineral accent for primary actions and selection; use a second semantic accent only for status.
- Avoid high-saturation neon, rainbow gradients, glass effects everywhere, and decorative glow.
- Use subtle borders, controlled shadows, precise spacing, and clear active/selected states.
- Use texture and depth sparingly; the 3D scene itself should provide most of the visual richness.

## 3. Layout principles
- The 3D viewport is the main workspace and should receive the largest share of available space.
- On phones, use a compact top bar, a full-width viewport, and contextual bottom/tool drawers. Do not squeeze a desktop multi-column editor into a narrow screen.
- Keep the primary action reachable by thumb. Use bottom sheets or collapsible panels for secondary tools.
- On wider screens, progressively reveal side panels without changing the product's visual language.
- Preserve safe areas and support portrait first; landscape can provide an expanded workspace.
- Never let decorative chrome compete with the scene.

## 4. Persian and RTL
- Default language: Persian, with correct RTL layout and typography.
- Choose a high-quality Persian-capable sans-serif font with clear numerals and punctuation. Bundle or load fonts responsibly; provide a robust system fallback.
- Mirror navigation and reading order where appropriate, but do not mirror 3D gizmos, axis conventions, icons, or controls whose meaning is direction-independent.
- Keep technical identifiers, file extensions, code, and Latin terms legible in mixed-direction text.
- Test real Persian labels; do not judge RTL using placeholder English.

## 5. Component language
- Buttons: clear hierarchy (primary, secondary, quiet, destructive); compact but touch-friendly.
- Tool buttons: icon plus tooltip/accessible label; selected state must be unmistakable without relying on color alone.
- Panels: restrained surfaces, strong section hierarchy, minimal nesting.
- Inputs: explicit labels, units where relevant, validation, and sensible defaults.
- Dialogs and sheets: focused, short, dismissible where safe; never hide critical export warnings.
- Empty, loading, error, success, and disabled states must be designed, not improvised.
- Use consistent icon family and stroke weight. Avoid mixing emoji with interface icons.

## 6. 3D viewport behavior
- Make selection, hover/press, transform mode, snapping, and gizmo state visually clear.
- Support touch gestures carefully: orbit, pan, pinch zoom, and object selection must not conflict.
- Provide visible camera reset and view presets.
- Use a subtle ground grid and axis helper only when they improve orientation.
- Show a clear selected-object outline or equivalent; do not rely on tiny handles.
- Keep viewport overlays minimal and legible over both bright and dark scenes.

## 7. Motion and feedback
- Motion should explain state changes, panel transitions, selection, and tool activation.
- Prefer short, purposeful transitions. Respect reduced-motion preferences.
- Use haptics only when supported and genuinely useful.
- Every long operation needs truthful progress, cancellation when feasible, and recoverable failure handling.

## 8. Quality and consistency checks
Before calling a screen complete, verify:
- Persian RTL alignment and mixed-direction text.
- Layout at narrow Android widths and larger screens.
- Touch target size and reachability.
- Contrast in both viewport and panels.
- All controls have real behavior.
- Loading, empty, error, and success states exist.
- No overflow, clipped labels, or accidental horizontal scrolling.
- Visual consistency with the editor shell and other screens.

## 9. Avoid
- Generic dashboard hero cards and repetitive rounded rectangles.
- Huge headings that waste mobile workspace.
- Random gradients, neon borders, excessive blur, and decorative animations.
- Tiny desktop-style toolbars and hover-only interactions.
- Fake 3D previews, placeholder export buttons, and nonfunctional controls.
- Designing only a screenshot without implementing the interaction model.
