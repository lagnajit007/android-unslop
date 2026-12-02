# Android Material 3 Design Reference
This document provides practical design guidance for Material 3 Android applications.
Always verify token availability against the Material 3 version installed in the project.
## 1. Spacing system
Use a 4dp base grid.
| Token | Value | Typical use |
|---|---:|---|
| xxs | 4dp | Tight icon and text spacing |
| xs | 8dp | Compact component spacing |
| sm | 12dp | Related content |
| md | 16dp | Standard screen padding |
| lg | 24dp | Section spacing |
| xl | 32dp | Major content separation |
| 2xl | 40dp | Large visual separation |
| 3xl | 48dp | Major layout spacing |
Guidelines:
- Use 16dp as a practical default screen margin.
- Use 24dp for major section separation where appropriate.
- Avoid arbitrary spacing values.
- Use consistent spacing within repeated components.
- Do not force every layout into identical dimensions.
## 2. Typography
Prefer Material 3 typography roles.
| Role | Typical purpose |
|---|---|
| displayLarge | Exceptional large visual values |
| displayMedium | Large visual emphasis |
| displaySmall | Prominent screen-level values |
| headlineLarge | Major screen heading |
| headlineMedium | Section heading |
| headlineSmall | Compact section heading |
| titleLarge | Main component titles |
| titleMedium | List and card titles |
| titleSmall | Compact titles |
| bodyLarge | Primary reading content |
| bodyMedium | Standard interface text |
| bodySmall | Secondary information |
| labelLarge | Primary button labels |
| labelMedium | Supporting labels |
| labelSmall | Compact metadata |
Use typography hierarchy intentionally.
Do not use every role on one screen.
Support system font scaling. Avoid fixed-height text containers that cause clipping.
## 3. Material 3 color roles
Use semantic color roles instead of arbitrary color values.
### Primary
- primary
- onPrimary
- primaryContainer
- onPrimaryContainer
Use for primary actions and important brand expression.
### Secondary
- secondary
- onSecondary
- secondaryContainer
- onSecondaryContainer
Use for supporting emphasis.
### Tertiary
- tertiary
- onTertiary
- tertiaryContainer
- onTertiaryContainer
Use selectively for additional differentiation.
### Surface
- surface
- onSurface
- surfaceVariant where supported by the project version
- onSurfaceVariant
- surfaceTint where applicable
Use surfaces to establish content hierarchy without unnecessary cards.
### Outline
- outline
- outlineVariant
Use for meaningful boundaries and component separation.
### Error
- error
- onError
- errorContainer
- onErrorContainer
Use consistently for error and destructive states.
### Inverse
- inverseSurface
- inverseOnSurface
- inversePrimary
Use where appropriate for inverse surfaces and transient UI.
Do not assume that every role must appear on every screen.
## 4. Shapes
Material 3 provides shape roles such as:
- extraSmall
- small
- medium
- large
- extraLarge
- full
Use shape tokens consistently.
Guidelines:
- Small controls should not automatically use pill shapes.
- Large cards should have a deliberate radius.
- Avoid excessively rounded containers everywhere.
- Use full rounding for components where it makes sense.
- Maintain consistency across similar component types.
## 5. Elevation
Material 3 supports surface elevation and tonal elevation.
Use elevation to communicate hierarchy where necessary.
- Prefer surface and tonal differentiation for subtle separation.
- Use shadows selectively.
- Avoid floating every component.
- Preserve clear visual grouping without unnecessary containers.
## 6. Component guidance
### Top app bar
- Use a clear title.
- Keep actions relevant to the current destination.
- Respect status bar and edge-to-edge behavior.
- Avoid overcrowding.
### Navigation bar
- Use for primary top-level destinations.
- Keep destinations limited and recognizable.
- Use clear selected states.
- Respect system navigation insets.
- Avoid placing temporary actions in navigation.
### Navigation rail
- Consider for wider layouts and larger screens.
- Preserve destination hierarchy.
- Adapt content layout rather than simply stretching a phone layout.
### Cards
- Use cards when content benefits from grouping or independent interaction.
- Avoid wrapping every section in a card.
- Keep card content hierarchy clear.
### Buttons
- Establish a clear primary action.
- Use secondary actions sparingly.
- Provide disabled and loading states.
- Maintain adequate touch targets.
### Text fields
- Use meaningful labels.
- Show validation close to the relevant field.
- Preserve entered data when practical.
- Handle keyboard and IME insets.
- Avoid relying only on placeholder text.
### Dialogs and bottom sheets
- Reserve dialogs for decisions requiring focused attention.
- Use sheets for contextual or supplementary tasks.
- Avoid unnecessary interruptions.
## 7. Android dimensions and accessibility
| Requirement | Guideline |
|---|---|
| Minimum interactive target | 48dp x 48dp |
| Layout dimensions | dp |
| Text dimensions | sp |
| Icon dimensions | Usually 24dp, depending on context |
| Touch spacing | Provide sufficient separation |
| Contrast | Follow WCAG guidance appropriate to text size and content |
Remember:
- dp is density-independent.
- sp respects user font scaling.
- Do not hardcode physical pixel dimensions.
- Add meaningful content descriptions.
- Preserve TalkBack reading order.
- Use semantic roles and state descriptions.
- Never communicate status through color alone.
## 8. Window insets and system UI
Respect:
- statusBars
- navigationBars
- systemBars
- displayCutout
- ime
- safeDrawing
- safeGestures
Use APIs appropriate to the project's Compose and Android versions.
Do not manually add system bar heights when using inset-aware layouts.
Verify edge-to-edge behavior and keyboard interactions.
## 9. Dynamic color and themes
Support deliberate light and dark themes.
Dynamic color can be appropriate when:
- The product benefits from system personalization.
- Brand identity is not compromised.
- Contrast remains sufficient.
- Semantic colors remain meaningful.
Use fixed brand colors where product identity requires them.
Never assume a dark theme is simply a light theme with inverted colors.
## 10. Responsive layouts
Consider:
- Compact phone layouts.
- Expanded phone layouts.
- Tablets.
- Foldables.
- Landscape orientation.
- Split-screen usage.
- Large font settings.
Use window size classes and adaptive layouts where appropriate.
Do not rely solely on device model or physical screen size.
## 11. Version compatibility
Material 3 APIs and component behavior change over time.
Before implementing:
1. Inspect Gradle dependencies.
2. Identify Compose and Material 3 versions.
3. Check API availability.
4. Avoid copying APIs from a newer version without verification.
5. Prefer the project's existing conventions.
This document is a design reference, not a substitute for API compatibility checks.
