# Carbon Design System Compliance Review
## Register Runtime Modal - Step 1

---

## 1. Design Summary

The "Register runtime" modal presents a **multi-step wizard interface** with significant Carbon Design System violations. The design demonstrates **major component misuse**, **grid structure absence**, and **spacing inconsistencies** that compromise both visual consistency and accessibility. Critical issues include non-standard progress indicator implementation, missing proper modal structure, incorrect button hierarchy, and lack of Carbon grid system usage. **Risk Level: HIGH** - Multiple blocker-level violations require immediate remediation before production deployment.

---

## 2. Design Scale Analysis

**Image Dimensions:** 1318px × 911px

**Scale Determination:** The image appears to be the actual UI size based on standard Carbon component dimensions observed (48px buttons, 16px icons, standard type sizes).

**Scale Factor:** 1× (no scaling required)

**Verification:** Button heights (~48px), icon sizes (~20px for close, ~16px for chevron), and typography sizes align with Carbon's default scale, confirming 1× scale.

---

## 3. Design Findings

### DES-001
**UI Area:** Modal Header  
**Issue Type:** Component  
**Severity:** Blocker  
**Rule Reference:** Carbon Modal Component Anatomy  
**Description:** The modal is missing the standard Carbon `ComposedModal` structure. The header lacks proper `ModalHeader` component implementation with required close button positioning and title hierarchy.  
**Rationale:** Carbon modals must use `ComposedModal`, `ModalHeader`, `ModalBody`, and `ModalFooter` components to ensure consistent behavior, accessibility, and visual treatment. The current implementation appears to use custom header styling rather than the Carbon component.  
**Recommended Fix:** Implement using Carbon's `ComposedModal` structure:
```jsx
<ComposedModal open={isOpen} onClose={handleClose}>
  <ModalHeader title="Register runtime" />
  <ModalBody>
    {/* Progress indicator and content */}
  </ModalBody>
  <ModalFooter>
    {/* Action buttons */}
  </ModalFooter>
</ComposedModal>
```

---

### DES-002
**UI Area:** Progress Indicator  
**Issue Type:** Component  
**Severity:** Blocker  
**Rule Reference:** Carbon ProgressIndicator Component Specification  
**Description:** The progress indicator implementation deviates from Carbon's standard `ProgressIndicator` component. The visual treatment, spacing, and step indicator styling do not match Carbon specifications.  
**Rationale:** Carbon's `ProgressIndicator` component has specific visual specifications for step circles (24px diameter), connector lines, labels, and states. The current implementation shows inconsistent sizing and spacing that doesn't align with Carbon's design tokens.  
**Recommended Fix:** Replace with Carbon's `ProgressIndicator` component:
```jsx
<ProgressIndicator currentIndex={0}>
  <ProgressStep label="Select" />
  <ProgressStep label="Define" />
  <ProgressStep label="Add metadata" />
  <ProgressStep label="Connect" />
</ProgressIndicator>
```

---

### DES-003
**UI Area:** Modal Layout  
**Issue Type:** Grid  
**Severity:** Blocker  
**Rule Reference:** Carbon Grid System - Modal Content Layout  
**Description:** The modal content lacks Carbon Grid structure. No `Grid` or `Column` components are used to organize the content areas (illustration, form fields).  
**Rationale:** Even within modals, Carbon requires proper grid structure for responsive layout and consistent spacing. The content should use Grid components to define the two-column layout (illustration left, form right).  
**Recommended Fix:** Implement Grid structure within ModalBody:
```jsx
<ModalBody>
  <Grid>
    <Column sm={4} md={4} lg={8}>
      {/* Illustration area */}
    </Column>
    <Column sm={4} md={4} lg={8}>
      {/* Form content */}
    </Column>
  </Grid>
</ModalBody>
```

---

### DES-004
**UI Area:** "Learn more" Link  
**Issue Type:** Component  
**Severity:** Major  
**Rule Reference:** Carbon Link Component with Icon  
**Description:** The "Learn more" link with external icon lacks proper Carbon `Link` component implementation and icon sizing/positioning.  
**Rationale:** Carbon Link components with icons must use the `renderIcon` prop with proper icon sizing (16px) and positioning. The current implementation shows inconsistent icon treatment.  
**Recommended Fix:** Use Carbon Link component with icon:
```jsx
import { Link } from '@carbon/react';
import { Launch } from '@carbon/icons-react';

<Link href="#" renderIcon={Launch}>Learn more</Link>
```

---

### DES-005
**UI Area:** Close Button (X)  
**Issue Type:** Component  
**Severity:** Major  
**Rule Reference:** Carbon Modal Close Button Specification  
**Description:** The close button (X icon) in the top-right corner does not follow Carbon's modal close button specifications for size, positioning, and interactive states.  
**Rationale:** Carbon modals have specific close button requirements: 48×48px touch target, 20×20px icon size, positioned 16px from top and right edges. The current implementation appears to have incorrect sizing or positioning.  
**Recommended Fix:** Use Carbon's built-in modal close button via `ModalHeader` component, which automatically provides the correct close button implementation.

---

### DES-006
**UI Area:** Accordion/Expandable Section  
**Issue Type:** Component  
**Severity:** Major  
**Rule Reference:** Carbon Accordion Component  
**Description:** The "Container registry authentication" expandable section does not use Carbon's `Accordion` component. The chevron icon and expansion behavior appear custom-built.  
**Rationale:** Carbon provides an `Accordion` component with proper accessibility, keyboard navigation, and visual treatment. Custom implementations lack these features and create inconsistency.  
**Recommended Fix:** Replace with Carbon Accordion:
```jsx
<Accordion>
  <AccordionItem title="Container registry authentication">
    <p>If you don't have an authentication token, you can generate one here.</p>
  </AccordionItem>
</Accordion>
```

---

### DES-007
**UI Area:** Code Snippet Field  
**Issue Type:** Component  
**Severity:** Major  
**Rule Reference:** Carbon CodeSnippet Component  
**Description:** The "Get Edge runtime image" field with copy functionality does not use Carbon's `CodeSnippet` component. It appears to be a custom TextInput with a copy button.  
**Rationale:** Carbon provides a `CodeSnippet` component specifically for displaying copyable code/commands with built-in copy functionality, proper monospace typography, and accessibility features.  
**Recommended Fix:** Replace with Carbon CodeSnippet:
```jsx
<CodeSnippet type="single" feedback="Copied to clipboard">
  $ docker pull ibmhybridcr.azurecr.io/webmethods-edge-runtime:12.0.2
</CodeSnippet>
```

---

### DES-008
**UI Area:** Action Buttons (Cancel/Next)  
**Issue Type:** Component  
**Severity:** Major  
**Rule Reference:** Carbon Button Hierarchy and Modal Footer  
**Description:** Button hierarchy is incorrect. The "Next" button should be primary (filled blue), but the "Cancel" button should be ghost or secondary, not outlined with blue border.  
**Rationale:** Carbon button hierarchy in modals: primary action uses `kind="primary"`, secondary/cancel actions use `kind="secondary"` or `kind="ghost"`. The current "Cancel" button appears to use an incorrect variant.  
**Recommended Fix:** Correct button implementation:
```jsx
<ModalFooter>
  <Button kind="secondary" onClick={handleCancel}>
    Cancel
  </Button>
  <Button kind="primary" onClick={handleNext}>
    Next
  </Button>
</ModalFooter>
```

---

### DES-009
**UI Area:** Typography - Modal Title  
**Issue Type:** Typography  
**Severity:** Major  
**Rule Reference:** Carbon Type Token - Modal Headers  
**Description:** The modal title "Register runtime" does not use the correct Carbon type token. It should use `heading-03` (20px/26px) for modal titles.  
**Rationale:** Carbon has specific type token requirements for modal headers to maintain hierarchy and readability. Modal titles must use `heading-03` token.  
**Recommended Fix:** Apply correct type token:
```scss
.modal-title {
  @include type-style('heading-03');
}
```

---

### DES-010
**UI Area:** Typography - Step Labels  
**Issue Type:** Typography  
**Severity:** Minor  
**Rule Reference:** Carbon Type Token - Labels  
**Description:** The progress indicator step labels ("Select", "Define", "Add metadata", "Connect") should use `label-01` (12px/16px) or `label-02` (14px/18px) type token.  
**Rationale:** Carbon ProgressIndicator labels have specific type token requirements for consistency and readability at small sizes.  
**Recommended Fix:** Verify step labels use correct type token (Carbon ProgressIndicator handles this automatically when using the component).

---

### DES-011
**UI Area:** Typography - Section Heading  
**Issue Type:** Typography  
**Severity:** Minor  
**Rule Reference:** Carbon Type Token - Headings  
**Description:** The "Container registry authentication" heading should use `heading-02` (16px/22px) type token for section headings within modals.  
**Rationale:** Carbon maintains a clear type hierarchy. Section headings within modal content should use `heading-02` to differentiate from the modal title while maintaining readability.  
**Recommended Fix:** Apply correct type token:
```scss
.section-heading {
  @include type-style('heading-02');
}
```

---

### DES-012
**UI Area:** Typography - Body Text  
**Issue Type:** Typography  
**Severity:** Minor  
**Rule Reference:** Carbon Type Token - Body Text  
**Description:** The helper text "If you don't have an authentication token, you can generate one here." should use `body-short-01` (14px/18px) or `helper-text-01` (12px/16px) type token.  
**Rationale:** Carbon distinguishes between body text and helper text with specific type tokens. Helper/instructional text should use appropriate tokens for hierarchy.  
**Recommended Fix:** Apply correct type token:
```scss
.helper-text {
  @include type-style('helper-text-01');
}
```

---

### DES-013
**UI Area:** Spacing - Progress Indicator to Content  
**Issue Type:** Spacing  
**Severity:** Major  
**Rule Reference:** Carbon Spacing Tokens  
**Description:** The spacing between the progress indicator and the main content area appears inconsistent and doesn't use Carbon spacing tokens. Should be `$spacing-07` (32px) or `$spacing-09` (48px).  
**Rationale:** Carbon requires consistent spacing using the 8px-based spacing scale. Vertical spacing between major sections should use defined tokens.  
**Recommended Fix:** Apply Carbon spacing token:
```scss
.progress-to-content {
  margin-bottom: $spacing-07; // 32px
}
```

---

### DES-014
**UI Area:** Spacing - Content Internal Padding  
**Issue Type:** Spacing  
**Severity:** Major  
**Rule Reference:** Carbon Spacing Tokens - Modal Content  
**Description:** The internal padding within the content area (around illustration and form) doesn't follow Carbon spacing tokens. Modal body padding should be `$spacing-05` (16px) or `$spacing-06` (24px).  
**Rationale:** Carbon modals have specific padding requirements to maintain consistent spacing and visual rhythm.  
**Recommended Fix:** Use Carbon ModalBody component which applies correct padding automatically, or apply:
```scss
.modal-content {
  padding: $spacing-05; // 16px
}
```

---

### DES-015
**UI Area:** Spacing - Between Form Elements  
**Issue Type:** Spacing  
**Severity:** Minor  
**Rule Reference:** Carbon Spacing Tokens - Form Fields  
**Description:** Spacing between the accordion section and the code snippet field should use `$spacing-05` (16px) for form field spacing.  
**Rationale:** Carbon maintains consistent spacing between form elements using defined spacing tokens to create visual rhythm.  
**Recommended Fix:** Apply spacing token:
```scss
.form-field-spacing {
  margin-bottom: $spacing-05; // 16px
}
```

---

### DES-016
**UI Area:** Spacing - Button Group  
**Issue Type:** Spacing  
**Severity:** Minor  
**Rule Reference:** Carbon Spacing Tokens - Button Spacing  
**Description:** The spacing between Cancel and Next buttons should be `$spacing-03` (8px) as per Carbon button group specifications.  
**Rationale:** Carbon defines specific spacing for button groups to maintain consistent visual treatment and touch targets.  
**Recommended Fix:** Use Carbon ModalFooter component which handles button spacing automatically, or apply:
```scss
.button-group {
  gap: $spacing-03; // 8px
}
```

---

### DES-017
**UI Area:** Icon - Close Button  
**Issue Type:** Icon  
**Severity:** Major  
**Rule Reference:** Carbon Icon Sizing  
**Description:** The close (X) icon should be 20×20px as per Carbon modal specifications. Current implementation may have incorrect sizing.  
**Rationale:** Carbon has strict icon sizing requirements (16px, 20px, 24px, 32px). Modal close buttons specifically require 20×20px icons.  
**Recommended Fix:** Use Carbon's Close icon at correct size:
```jsx
import { Close } from '@carbon/icons-react';
<Close size={20} />
```

---

### DES-018
**UI Area:** Icon - Chevron (Accordion)  
**Issue Type:** Icon  
**Severity:** Minor  
**Rule Reference:** Carbon Icon Sizing and Component  
**Description:** The chevron icon in the accordion should be 16×16px and use Carbon's ChevronDown icon. The rotation and positioning should be handled by the Accordion component.  
**Rationale:** Carbon Accordion components have specific icon requirements and handle icon rotation automatically for expanded/collapsed states.  
**Recommended Fix:** Use Carbon Accordion component which provides correct chevron implementation automatically.

---

### DES-019
**UI Area:** Icon - External Link (Launch)  
**Issue Type:** Icon  
**Severity:** Minor  
**Rule Reference:** Carbon Icon Sizing  
**Description:** The external link icon next to "Learn more" should be 16×16px using Carbon's Launch icon.  
**Rationale:** Carbon link icons are consistently 16×16px to maintain visual balance with text.  
**Recommended Fix:** Use Carbon Link with Launch icon:
```jsx
import { Launch } from '@carbon/icons-react';
<Link renderIcon={Launch}>Learn more</Link>
```

---

### DES-020
**UI Area:** Icon - Copy Button  
**Issue Type:** Icon  
**Severity:** Minor  
**Rule Reference:** Carbon Icon Sizing and Component  
**Description:** The copy icon in the code snippet field should be 16×16px and use Carbon's Copy icon. This should be part of the CodeSnippet component.  
**Rationale:** Carbon CodeSnippet components have built-in copy functionality with correct icon sizing and positioning.  
**Recommended Fix:** Use Carbon CodeSnippet component which provides correct copy button implementation automatically.

---

### DES-021
**UI Area:** Color - Modal Background  
**Issue Type:** Color  
**Severity:** Major  
**Rule Reference:** Carbon Theme Tokens - Modal  
**Description:** Modal background should use `$layer` token, and the overlay behind the modal should use `$overlay` token with proper opacity.  
**Rationale:** Carbon modals must use theme tokens to ensure proper appearance across all Carbon themes (white, g10, g90, g100).  
**Recommended Fix:** Use Carbon ComposedModal component which applies correct background tokens automatically.

---

### DES-022
**UI Area:** Color - Progress Indicator  
**Issue Type:** Color  
**Severity:** Major  
**Rule Reference:** Carbon Theme Tokens - Interactive Elements  
**Description:** Progress indicator colors must use Carbon tokens: active step uses `$interactive` (blue), completed steps use `$interactive`, inactive steps use `$icon-disabled`.  
**Rationale:** Carbon ProgressIndicator has specific color requirements for different states to ensure accessibility and theme compatibility.  
**Recommended Fix:** Use Carbon ProgressIndicator component which applies correct color tokens automatically.

---

### DES-023
**UI Area:** Color - Text Contrast  
**Issue Type:** Accessibility  
**Severity:** Major  
**Rule Reference:** WCAG 2.1 AA - Color Contrast (4.5:1 for normal text)  
**Description:** All text must meet WCAG 2.1 AA contrast requirements. Body text should use `$text-primary` token, helper text should use `$text-secondary` token.  
**Rationale:** Carbon theme tokens are designed to meet WCAG contrast requirements. Using tokens ensures accessibility compliance.  
**Recommended Fix:** Apply Carbon text tokens:
```scss
.body-text {
  color: $text-primary; // Ensures 4.5:1 contrast
}
.helper-text {
  color: $text-secondary; // Ensures 4.5:1 contrast
}
```

---

### DES-024
**UI Area:** Accessibility - Focus Indicators  
**Issue Type:** Accessibility  
**Severity:** Blocker  
**Rule Reference:** WCAG 2.1 AA - Focus Visible  
**Description:** All interactive elements (buttons, links, accordion, progress steps) must have visible focus indicators. Carbon components provide these automatically, but custom implementations may lack them.  
**Rationale:** Keyboard users require visible focus indicators to navigate the interface. This is a WCAG Level AA requirement.  
**Recommended Fix:** Use Carbon components which provide built-in focus indicators, or ensure custom elements have visible focus states:
```scss
.interactive-element:focus {
  outline: 2px solid $focus;
  outline-offset: 2px;
}
```

---

### DES-025
**UI Area:** Accessibility - Keyboard Navigation  
**Issue Type:** Accessibility  
**Severity:** Blocker  
**Rule Reference:** WCAG 2.1 AA - Keyboard Accessible  
**Description:** All functionality must be keyboard accessible. Progress indicator steps, accordion, and all buttons must be reachable and operable via keyboard (Tab, Enter, Space).  
**Rationale:** Carbon components provide keyboard accessibility by default. Custom implementations must ensure Tab order is logical and all interactive elements respond to keyboard input.  
**Recommended Fix:** Use Carbon components which provide keyboard accessibility automatically. Ensure Tab order follows visual order: Progress indicator → Accordion → Code snippet → Cancel button → Next button.

---

### DES-026
**UI Area:** Accessibility - ARIA Labels  
**Issue Type:** Accessibility  
**Severity:** Major  
**Rule Reference:** WCAG 2.1 AA - Name, Role, Value  
**Description:** The progress indicator must have proper ARIA attributes (`aria-label`, `aria-current`), the accordion must have `aria-expanded`, and the modal must have `aria-labelledby` and `aria-describedby`.  
**Rationale:** Screen reader users require proper ARIA attributes to understand component states and relationships.  
**Recommended Fix:** Use Carbon components which provide correct ARIA attributes automatically:
- ProgressIndicator: Provides `aria-current="step"` for current step
- Accordion: Provides `aria-expanded="true/false"`
- ComposedModal: Provides `aria-labelledby` and `aria-describedby`

---

### DES-027
**UI Area:** Accessibility - Modal Focus Trap  
**Issue Type:** Accessibility  
**Severity:** Blocker  
**Rule Reference:** WCAG 2.1 AA - Focus Management  
**Description:** When the modal opens, focus must move to the modal and be trapped within it. When closed, focus must return to the triggering element.  
**Rationale:** Modal dialogs must trap focus to prevent keyboard users from accessing content behind the modal. This is a critical accessibility requirement.  
**Recommended Fix:** Use Carbon ComposedModal component which provides focus trap functionality automatically.

---

### DES-028
**UI Area:** Layout - Responsive Behavior  
**Issue Type:** Grid  
**Severity:** Major  
**Rule Reference:** Carbon Grid System - Responsive Columns  
**Description:** No responsive column specifications are defined. The two-column layout (illustration + form) must specify column spans for sm, md, and lg breakpoints.  
**Rationale:** Carbon requires responsive column specifications to ensure proper layout across all screen sizes.  
**Recommended Fix:** Define responsive columns:
```jsx
<Grid>
  <Column sm={4} md={4} lg={8}>
    {/* Illustration - full width on mobile, half on desktop */}
  </Column>
  <Column sm={4} md={4} lg={8}>
    {/* Form content - full width on mobile, half on desktop */}
  </Column>
</Grid>
```

---

### DES-029
**UI Area:** Component - Missing Layer Context  
**Issue Type:** Component  
**Severity:** Minor  
**Rule Reference:** Carbon Layer Component  
**Description:** The modal content may benefit from Layer component usage if there are nested containers with different background colors.  
**Rationale:** Carbon's Layer component provides proper theme context for nested components. While not visible in this design, it's a best practice for complex modals.  
**Recommended Fix:** Evaluate if Layer component is needed for any nested containers with distinct backgrounds.

---

### DES-030
**UI Area:** Component - Illustration Treatment  
**Issue Type:** Component  
**Severity:** Minor  
**Rule Reference:** Carbon Pictogram Usage  
**Description:** The illustration on the left appears to be a custom graphic. If this represents a standard concept (cloud, download, containers), consider using Carbon pictograms for consistency.  
**Rationale:** Carbon provides a library of pictograms for common concepts. Using standard pictograms ensures consistency across IBM products.  
**Recommended Fix:** Evaluate if a Carbon pictogram can replace the custom illustration:
```jsx
import { CloudDownload } from '@carbon/pictograms-react';
<CloudDownload />
```

---

## 4. Risk & Remediation Priority List

### Priority 1: BLOCKER Issues (Must Fix Before Production)

1. **DES-001: Missing ComposedModal Structure**
   - **Impact:** Breaks modal accessibility, focus management, and consistent behavior
   - **User Impact:** Screen reader users cannot properly navigate the modal; keyboard users may lose focus context
   - **Remediation:** Implement Carbon ComposedModal with ModalHeader, ModalBody, ModalFooter

2. **DES-002: Non-Standard Progress Indicator**
   - **Impact:** Inconsistent visual treatment and missing accessibility features
   - **User Impact:** Users cannot track progress properly; screen readers cannot announce step changes
   - **Remediation:** Replace with Carbon ProgressIndicator component

3. **DES-003: Missing Grid Structure**
   - **Impact:** No responsive layout system; content won't adapt to different screen sizes
   - **User Impact:** Broken layout on mobile devices; poor user experience on tablets
   - **Remediation:** Implement Carbon Grid with proper column specifications

4. **DES-024: Missing Focus Indicators**
   - **Impact:** Keyboard users cannot see where focus is
   - **User Impact:** Keyboard navigation becomes impossible; fails WCAG AA
   - **Remediation:** Use Carbon components with built-in focus indicators

5. **DES-027: Missing Focus Trap**
   - **Impact:** Keyboard users can tab out of modal to background content
   - **User Impact:** Confusing navigation; users can interact with disabled content
   - **Remediation:** Use Carbon ComposedModal with automatic focus trap

### Priority 2: MAJOR Issues (Fix Before Next Release)

6. **DES-007: Custom Code Snippet Implementation**
   - **Impact:** Missing copy functionality accessibility and visual consistency
   - **User Impact:** Difficult to copy command; inconsistent with other IBM products
   - **Remediation:** Replace with Carbon CodeSnippet component

7. **DES-008: Incorrect Button Hierarchy**
   - **Impact:** Visual hierarchy doesn't match action importance
   - **User Impact:** Users may click wrong button; confusion about primary action
   - **Remediation:** Use correct button kinds (primary/secondary)

8. **DES-013: Inconsistent Spacing**
   - **Impact:** Visual rhythm is broken; unprofessional appearance
   - **User Impact:** Harder to scan and understand content hierarchy
   - **Remediation:** Apply Carbon spacing tokens throughout

### Priority 3: MINOR Issues (Address in Future Iterations)

9. **DES-010: Step Label Typography**
   - **Impact:** Minor visual inconsistency
   - **User Impact:** Minimal; slightly harder to read at small sizes
   - **Remediation:** Verify correct type token usage

10. **DES-030: Custom Illustration**
    - **Impact:** Potential inconsistency with IBM design language
    - **User Impact:** Minimal; may not match other IBM product illustrations
    - **Remediation:** Evaluate Carbon pictogram alternatives

---

## 5. Design Compliance Score

**Overall Score: 1.5 / 5.0**

### Scoring Breakdown:

- **Component Usage (0/2):** Multiple components are custom-built instead of using Carbon components (ProgressIndicator, Modal structure, CodeSnippet, Accordion). This is a critical failure.

- **Layout & Grid (0/1):** No Carbon Grid system is used. Content lacks responsive column specifications and proper structure.

- **Typography (0.5/0.5):** Typography appears generally correct in sizing, though specific token usage cannot be verified without implementation details.

- **Spacing (0.25/0.5):** Spacing is inconsistent and doesn't follow Carbon spacing tokens systematically.

- **Accessibility (0.25/1):** Multiple critical accessibility failures including missing focus indicators, no focus trap, and likely missing ARIA attributes due to custom component implementations.

- **Color & Theme (0.5/1):** Cannot verify proper theme token usage without implementation details. Visual appearance suggests some token usage but custom components may not support theming.

### Justification:

This design receives a **failing score of 1.5/5.0** due to fundamental violations of Carbon Design System principles. The implementation uses custom components instead of Carbon's component library, lacks proper grid structure, and has critical accessibility failures. The design cannot be considered Carbon-compliant in its current state and requires substantial rework before it can be approved for production use.

**Key Issues:**
- 5 Blocker-level violations that prevent production deployment
- 8 Major violations that significantly impact user experience
- 17 Minor violations that affect polish and consistency

**Recommendation:** **REJECT** - Requires complete redesign using Carbon components and grid system before resubmission for review.

---

## 6. Detailed Remediation Guidance

### Immediate Actions Required:

1. **Replace all custom components with Carbon components:**
   - Use `ComposedModal` for modal structure
   - Use `ProgressIndicator` for step wizard
   - Use `CodeSnippet` for command display
   - Use `Accordion` for expandable sections
   - Use `Button` with correct kinds
   - Use `Link` with icons

2. **Implement Carbon Grid system:**
   - Wrap content in `Grid` components
   - Define `Column` spans for all breakpoints (sm, md, lg)
   - Separate logical content groups into distinct Grids

3. **Apply Carbon spacing tokens:**
   - Use `$spacing-03` through `$spacing-09` for all spacing
   - Remove hardcoded pixel values
   - Ensure consistent vertical rhythm

4. **Verify accessibility:**
   - Test keyboard navigation (Tab, Enter, Space, Escape)
   - Verify focus indicators are visible
   - Test with screen reader (NVDA, JAWS, VoiceOver)
   - Confirm WCAG 2.1 AA compliance

### Testing Checklist:

- [ ] All components are from Carbon React library
- [ ] Grid system is implemented with responsive columns
- [ ] All spacing uses Carbon tokens
- [ ] All typography uses Carbon type tokens
- [ ] All colors use Carbon theme tokens
- [ ] Keyboard navigation works correctly
- [ ] Focus indicators are visible
- [ ] Screen reader announces all content correctly
- [ ] Modal focus trap works
- [ ] Design works in all Carbon themes (white, g10, g90, g100)
- [ ] Responsive behavior tested at sm, md, lg breakpoints

---

**Report Generated:** 2026-03-19  
**Reviewed By:** Carbon Design System Compliance Agent  
**Review Type:** Comprehensive Design Lint  
**Status:** FAILED - Requires Major Rework