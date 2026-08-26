# AI Workflow Comparison: Vague vs. Detailed Prompting

## Overview
This document evaluates the practical differences between building a User Settings Form feature using a deliberately vague AI prompt (Round 1) versus a highly detailed, constrained AI prompt (Round 2). 

## Comparison Summary

| Metric / Feature | Round 1 (Vague Prompt) | Round 2 (Detailed Prompt) |
| :--- | :--- | :--- |
| Prompt Used | "Build a settings form for my app." | Detailed specification detailing fields, state, validation, accessibility, UI state, and handling. |
| Form Completeness | Basic HTML structure, minimal unstyled components. | Fully styled card component with clear visual hierarchy. |
| Validation | Basic if (!name) alert checks; accepted invalid emails/phones. | Regex validation for email/phone, required field checks, password length enforcement. |
| Accessibility (a11y) | Generic <label> association without ARIA attributes. | Full htmlFor association, aria-invalid, aria-describedby, and inline role="alert". |
| User Experience | Instant submission triggering native browser alert(). | Async simulated submission (1s timeout), disabled button state, inline success banner. |
| Review & Fixing Effort | High manual effort needed to rewrite logic and apply styling. | Low manual effort; worked out of the box with production standards. |

## Key Findings

### 1. What Round 1 Got Wrong
The vague prompt generated a rudimentary form that lacked proper styling and input validation. It relied on basic browser alert() popups for error messaging, accepted invalid email structures, and provided no user feedback during form processing. While fast to generate, it produced code requiring substantial secondary developer intervention to make production-ready.

### 2. What Round 2 Got Right
The detailed prompt forced the AI to generate structured controlled state, field-level error messages directly under inputs, disabled button states during asynchronous operations, and clean accessibility attributes (aria-invalid and role="alert"). The layout was visually formatted using modern styling patterns out of the box.

### 3. Impact on Developer Velocity
Although drafting the detailed prompt took slightly longer initially, total development time (generation + review + debugging) was significantly lower in Round 2. Precision prompting eliminated the need for multi-pass refactoring and manual error handling setup.

## Conclusion
Contextual guidance, explicit constraints, and detailed requirements produce vastly superior initial AI code outputs. Specifying validation rules, user experience flow, and accessibility standards upfront prevents technical debt and drastically reduces developer review time.