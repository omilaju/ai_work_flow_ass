# Project Development Rules

## Form Validation & State
1. Every form input must enforce explicit client-side validation rules (e.g., regex checks for emails and phone numbers) before processing submission.
2. All form submit buttons must enter a disabled visual loading state during active submission to prevent duplicate network calls.

## Accessibility Standards
3. Every form field must pair an explicit id with a <label htmlFor="..."> and use aria-invalid and aria-describedby whenever validation errors are active.

## Testing & Verification
4. Any new form feature must include tests covering valid submission, required empty field errors, invalid email formats, and asynchronous submission states.