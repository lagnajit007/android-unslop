# Android UI Anti-Pattern Checklist
Use this reference during the audit phase. These are warning signs, not absolute prohibitions. Judge each pattern in its product context.
## 1. Layout and spacing
- Inconsistent horizontal screen margins.
- Random spacing between related components.
- Excessive vertical gaps without hierarchy.
- Every content group wrapped in a separate card.
- Repeated nested cards.
- Inconsistent corner radii.
- Unbalanced content density.
- Elements that do not align to a shared grid.
- Fixed heights that clip text or content.
- Layouts that fail on smaller devices.
## 2. Typography
- Too many font sizes.
- Too many competing font weights.
- Oversized headings without a clear purpose.
- Tiny secondary labels.
- Unnecessary uppercase labels.
- Excessive letter spacing.
- Important information visually buried.
- Truncated content without a clear alternative.
- Poor handling of large system font settings.
## 3. Color and effects
- Purple or blue gradients used without product justification.
- Neon glows and decorative blurred backgrounds.
- Too many accent colors.
- Poor text-to-background contrast.
- Random colored cards.
- Excessive tonal surface variations.
- Shadows used to separate every element.
- Light and dark themes that feel like separate products.
- Dynamic colors that compromise brand identity or readability.
## 4. Components
- Buttons with inconsistent heights.
- Excessively rounded components.
- Too many button styles.
- Unnecessary outlined containers.
- Decorative icons inside every section heading.
- Emoji replacing meaningful interface icons.
- Inconsistent icon sizes.
- Repeated cards that should be lists.
- Custom controls duplicating native functionality.
- Unclear disabled states.
## 5. Navigation
- Too many bottom navigation destinations.
- Bottom navigation used for temporary actions.
- Unclear selected destination.
- Navigation labels that are ambiguous.
- Incorrect back navigation.
- Navigation items that behave like buttons without explanation.
- Excessive tabs.
- Floating action buttons without a clear primary task.
- Web-style navigation patterns forced into Android.
## 6. Interaction
- Touch targets smaller than 48dp.
- Important actions hidden behind gestures.
- No feedback after important actions.
- Destructive actions without safeguards.
- Ambiguous loading states.
- Forms without validation feedback.
- Unclear selected states.
- Buttons that look interactive but do nothing.
- Excessive confirmation dialogs.
- Keyboard covering important input fields.
## 7. Android platform behavior
- Content overlapping the status bar.
- Incorrect navigation bar handling.
- Hardcoded system bar dimensions.
- Broken edge-to-edge layout.
- Missing IME insets handling.
- Poor handling of gesture navigation.
- Incorrect system back behavior.
- Layouts that break with display cutouts.
- Assumptions that every device has the same dimensions.
- Inappropriate use of web interaction patterns.
## 8. Accessibility
- Missing meaningful content descriptions.
- Decorative images announced unnecessarily.
- Insufficient color contrast.
- Small interactive targets.
- Poor TalkBack reading order.
- Missing semantic roles.
- Text clipped at larger font scales.
- Color as the only indicator of state.
- Focus indicators missing where applicable.
- Important information conveyed only through animation.
## 9. Missing screen states
Check whether the screen handles:
- Initial state.
- Loading state.
- Empty state.
- Success state.
- Error state.
- Offline state where relevant.
- Permission denied state.
- Disabled state.
- Partial data.
- Long content.
- Unexpected user input.
## Audit severity
Classify each issue:
### Critical
Breaks usability, navigation, accessibility, or core functionality.
### High
Creates major confusion, poor hierarchy, or significant visual inconsistency.
### Medium
Weakens visual quality, readability, or interaction clarity.
### Low
Minor polish opportunities that do not materially affect usability.
## Audit output
For each issue, report:
1. What is wrong.
2. Why it matters.
3. Where it occurs.
4. Recommended correction.
5. Severity.
Prioritize functional and usability problems before cosmetic details.
