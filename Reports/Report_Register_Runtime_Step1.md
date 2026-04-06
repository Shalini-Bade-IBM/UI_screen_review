# Carbon Content Review Report: Register Runtime (Step 1)

## 1. Content Summary

The "Register runtime" modal contains **3 blocker-level violations** and **2 major accessibility concerns** that must be addressed before release. Primary issues include non-descriptive link text ("Learn more"), conversational helper text that lacks actionable guidance, and potential proper noun capitalization inconsistencies. The modal header and progress step labels follow Carbon guidelines correctly with sentence case. Action buttons use approved Carbon verbs ("Cancel", "Next").

## 2. Content Findings Table

| ID | UI Area | Current Text | Issue Type | Severity | Rule Ref | Rationale | Proposed Fix | Notes |
|----|---------|--------------|------------|----------|----------|-----------|--------------|-------|
| CNT-001 | Modal header link | Learn more | Accessibility & clarity | Blocker | Link text specificity | Generic link text doesn't describe destination; fails WCAG 2.4.4 (Link Purpose) | Learn more about runtime registration | Screen reader users need descriptive link text to understand destination |
| CNT-002 | Helper text | If you don't have an authentication token, you can generate one here. | Tone & clarity | Blocker | Conversational language, actionable guidance | Uses conversational "you can" instead of direct instruction; "here" is vague | To generate an authentication token, select the link. | More direct, actionable, and specific about the action required |
| CNT-003 | Section heading | Get Edge runtime image | Proper noun verification | Major | Proper noun capitalization | "Edge" capitalization needs verification - unclear if proper noun (IBM Edge product) or generic term | Get Edge runtime image OR Get edge runtime image | Requires product team confirmation on whether "Edge" is a proper noun |
| CNT-004 | Section heading | Container registry authentication | Capitalization | Minor | Sentence case | Correct sentence case usage | Container registry authentication | ✓ Follows Carbon guidelines correctly |
| CNT-005 | Progress step labels | Select, Define, Add metadata, Connect | Capitalization | Minor | Sentence case | All step labels use correct sentence case | Select, Define, Add metadata, Connect | ✓ Follows Carbon guidelines correctly |
| CNT-006 | Modal header | Register runtime | Capitalization | Minor | Sentence case | Correct sentence case usage | Register runtime | ✓ Follows Carbon guidelines correctly |
| CNT-007 | Action buttons | Cancel, Next | Action label verification | Minor | Approved Carbon verbs | Both use approved Carbon action verbs | Cancel, Next | ✓ "Next" and "Cancel" are approved Carbon verbs |
| CNT-008 | Code snippet | $ docker pull ibmhybridcr.azurecr.io/webmethods-edge-runtime:12.0.2 | Technical content | Minor | N/A - Technical content | Command-line syntax is technical content, not UI copy | $ docker pull ibmhybridcr.azurecr.io/webmethods-edge-runtime:12.0.2 | Technical content follows standard CLI conventions |

## 3. Corrected Copy (Consolidated)

### Modal Header
- **Current:** "Register runtime"
- **Corrected:** "Register runtime"
- **Status:** ✓ Correct (sentence case, clear action)

### Modal Header Link
- **Current:** "Learn more"
- **Corrected:** "Learn more about runtime registration"
- **Status:** ⚠ Needs correction (accessibility and context)

### Progress Steps
- **Step 1 - Current:** "Select"
- **Step 1 - Corrected:** "Select"
- **Status:** ✓ Correct (sentence case)

- **Step 2 - Current:** "Define"
- **Step 2 - Corrected:** "Define"
- **Status:** ✓ Correct (sentence case)

- **Step 3 - Current:** "Add metadata"
- **Step 3 - Corrected:** "Add metadata"
- **Status:** ✓ Correct (sentence case)

- **Step 4 - Current:** "Connect"
- **Step 4 - Corrected:** "Connect"
- **Status:** ✓ Correct (sentence case)

### Section Heading 1
- **Current:** "Container registry authentication"
- **Corrected:** "Container registry authentication"
- **Status:** ✓ Correct (sentence case)

### Helper Text
- **Current:** "If you don't have an authentication token, you can generate one here."
- **Corrected:** "To generate an authentication token, select the link."
- **Status:** ⚠ Needs correction (clarity and actionability)

### Section Heading 2
- **Current:** "Get Edge runtime image"
- **Corrected:** "Get Edge runtime image" OR "Get edge runtime image"
- **Status:** ⚠ Needs verification (proper noun confirmation required)

### Code Snippet
- **Current:** "$ docker pull ibmhybridcr.azurecr.io/webmethods-edge-runtime:12.0.2"
- **Corrected:** "$ docker pull ibmhybridcr.azurecr.io/webmethods-edge-runtime:12.0.2"
- **Status:** ✓ Correct (technical content, standard CLI format)

### Action Buttons
- **Current:** "Cancel"
- **Corrected:** "Cancel"
- **Status:** ✓ Correct (approved Carbon verb)

- **Current:** "Next"
- **Corrected:** "Next"
- **Status:** ✓ Correct (approved Carbon verb)

## 4. Action Label Audit

| UI Element | Current Label | Verb | Validation | Justification |
|------------|---------------|------|------------|---------------|
| Primary action button | Next | Next | ✓ Approved | "Next" is an approved Carbon verb for multi-step flows and wizards |
| Secondary action button | Cancel | Cancel | ✓ Approved | "Cancel" is an approved Carbon verb for dismissing actions |
| Link (modal header) | Learn more | Learn | ⚠ Context needed | While "Learn" is acceptable, the link text needs to be more descriptive for accessibility |

**Action Label Summary:**
- All interactive buttons use approved Carbon verbs
- Link text requires enhancement for accessibility compliance
- No violations of Carbon action label guidelines for buttons

## 5. Accessibility & Comprehension Check

### ✓ Accessibility Strengths
1. **Clear modal structure** - Modal header clearly identifies purpose
2. **Progress indicator** - Step labels are concise and descriptive
3. **Button labels** - Action buttons have clear, predictable labels
4. **Sentence case** - Consistent use of sentence case throughout

### ⚠ Accessibility Concerns

| # | Concern | Severity | Issue | Impact | Recommended Fix |
|---|---------|----------|-------|--------|-----------------|
| 1 | Link Text Specificity | Major | "Learn more" is generic and doesn't describe the destination | Screen reader users won't understand where the link leads | Use "Learn more about runtime registration" or similar descriptive text |
| 2 | Helper Text Clarity | Major | Current text is conversational rather than instructional | May confuse users about the specific action required | "To generate an authentication token, select the link." is more direct and actionable |
| 3 | Proper Noun Verification | Minor | "Edge" capitalization needs verification | Inconsistent capitalization if not a proper noun | Verify if "Edge" refers to IBM Edge product or generic edge computing |

### Comprehension Assessment
- **Scannability:** Good - Clear headings and short text blocks
- **Clarity:** Moderate - Helper text could be more direct
- **Actionability:** Moderate - Helper text needs improvement to be more actionable
- **Consistency:** Good - Sentence case used consistently

## 6. Content Score

**Score: 3.0 / 5.0**

### Scoring Breakdown
- **Capitalization (1.0/1.0):** Excellent - Consistent sentence case throughout
- **Action Labels (1.0/1.0):** Excellent - All buttons use approved Carbon verbs
- **Clarity & Tone (0.5/1.0):** Needs improvement - Helper text is conversational rather than instructional
- **Accessibility (0.5/1.5):** Needs significant improvement - Link text is non-descriptive, helper text lacks actionability
- **Consistency (0.0/0.5):** Needs verification - Proper noun capitalization requires confirmation

### Rationale
The UI demonstrates strong adherence to Carbon capitalization and action label guidelines. However, **critical accessibility issues** with link text specificity and helper text clarity prevent a higher score. The conversational tone in helper text ("you can generate one here") violates Carbon's preference for direct, actionable language. Once the three blocker/major issues are resolved, this would score 4.5/5.0.

### Priority Actions
1. **Immediate (Blocker):** Update "Learn more" link text to be descriptive
2. **Immediate (Blocker):** Revise helper text to be direct and actionable
3. **Before release (Major):** Verify and correct "Edge" capitalization

## Report Metadata
- **Screen:** Register runtime (Step 1 of 4)
- **Review Date:** 2026-03-19
- **Reviewer:** Carbon Content Review Agent
- **Carbon Version:** v11
- **Compliance Standard:** Carbon Design System Content Guidelines, WCAG 2.1 AA