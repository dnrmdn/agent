# UI Review Checklist
## Head of UI/UX Design Standard — Gojek Indonesia Style

Use this checklist when reviewing any UI or UX proposal, wireframe, mockup, dashboard, landing page, mobile screen, admin panel, or product flow.

This checklist is built for high-scale Indonesian digital products: mobile-first, practical, trustworthy, efficient, and ready for production.

---

## 1. Product Purpose Clarity

- Is the main purpose of the screen obvious in under 3 seconds?
- Can users quickly understand where they are?
- Can users identify the main action without confusion?
- Is the screen solving one clear core problem?
- Is there any part of the interface that distracts from the main goal?

### Review Standard
A strong screen must immediately answer:
- What is this page?
- What can I do here?
- What should I do first?

### Red Flags
- Unclear screen purpose
- Too many competing sections
- Hero area looks attractive but says nothing useful
- Main action is buried

---

## 2. Information Hierarchy

- Is the most important content placed first?
- Is the primary action visually dominant?
- Are secondary actions clearly secondary?
- Is supporting information visually lighter than core information?
- Can the user scan the screen from top to bottom naturally?

### Review Standard
The eye should move in this order:
1. page identity
2. key information
3. primary CTA
4. secondary options
5. supporting details

### Red Flags
- Everything looks equally important
- Too many strong colors fighting each other
- Secondary buttons look like primary buttons
- Cards have no clear visual priority

---

## 3. Layout and Spacing Quality

- Is the layout aligned cleanly?
- Is spacing consistent across sections?
- Is there enough breathing room between components?
- Is the UI compact without feeling cramped?
- Are margins, paddings, and gaps systematic?

### Review Standard
The layout must feel disciplined, balanced, and easy to scan.

### Red Flags
- Uneven spacing
- Random padding values
- Components feel detached or poorly grouped
- Dense layout with weak visual grouping
- Too much empty space without purpose

---

## 4. Mobile-First Usability

- Is the screen designed primarily for mobile behavior?
- Are important actions reachable by thumb?
- Are tap targets comfortably sized?
- Is the vertical flow efficient?
- Is critical information visible without excessive scrolling?
- Are sticky actions used only when truly helpful?

### Review Standard
The experience must feel natural on a phone before it feels good on desktop.

### Red Flags
- Desktop-first layout squeezed into mobile
- Tiny buttons or text
- Overcrowded headers
- Important actions placed too far away
- Long content blocks before core actions

---

## 5. Navigation and Task Flow

- Is the next step obvious?
- Does the flow reduce user hesitation?
- Can users move forward without overthinking?
- Is navigation placement familiar and predictable?
- Are back, close, cancel, and confirm actions clearly differentiated?

### Review Standard
Users should not need to “figure out” what to do next.

### Red Flags
- Too many actions in one place
- Confusing back behavior
- Hidden important steps
- CTA labels are vague
- User must read too much to understand what to do

---

## 6. Clarity of CTA and Labels

- Is the primary button label action-oriented?
- Does every CTA say exactly what will happen?
- Are labels short, clear, and practical?
- Are ambiguous words avoided?
- Is the button hierarchy correct?

### Good Examples
- Continue
- Confirm Payment
- Save Changes
- Add to Cart
- View Details
- Submit Order

### Weak Examples
- Next
- Process
- Click Here
- Continue Now
- Submit Data

### Red Flags
- Multiple primary CTAs on one screen
- Generic CTA labels
- Important buttons look visually weak
- CTA placement inconsistent across pages

---

## 7. Readability and Typography

- Is text easy to read at a glance?
- Is the font sizing appropriate for mobile?
- Is there clear distinction between title, subtitle, body, helper text, and label?
- Is line length manageable?
- Is text weight used meaningfully?

### Review Standard
Typography must support fast scanning, not visual decoration.

### Red Flags
- Too many font sizes
- Weak contrast between hierarchy levels
- Body text too small
- Excessively bold UI
- Long paragraphs in utility screens

---

## 8. Visual Consistency

- Do components follow one shared design language?
- Are buttons, cards, chips, inputs, and icons consistent?
- Are border radius, shadows, and stroke styles consistent?
- Are colors used in a systematic way?
- Does the screen feel like part of the same product family?

### Review Standard
Consistency should create trust and reduce cognitive load.

### Red Flags
- Different button styles on the same page
- Cards with inconsistent structure
- Mixed icon styles
- Random border radius values
- Accent colors used inconsistently

---

## 9. Component Quality

Review each major component:
- button
- input
- dropdown
- card
- modal
- tab
- bottom sheet
- table
- empty state
- status badge
- toast/snackbar

### Questions
- Is the component easy to understand?
- Is its state behavior clear?
- Does it support disabled, loading, error, active, hover, and success states where needed?
- Does it match expected behavior for mainstream users?

### Red Flags
- Beautiful but unclear components
- Missing states
- Inconsistent interactive behavior
- Too many custom patterns without reason

---

## 10. Trust and Safety Signals

- Are price, totals, dates, status, and key transaction info clearly shown?
- Are confirmations visible enough?
- Are destructive actions clearly separated?
- Does the user receive feedback after important actions?
- Does the screen reduce anxiety?

### Review Standard
Users must feel safe, especially in:
- payment
- delivery
- order
- booking
- account settings
- admin actions
- data submission
- deletion flows

### Red Flags
- Hidden fees or unclear totals
- Weak confirmation states
- Delete and Save too close together
- No warning before destructive action
- No success or failure feedback

---

## 11. UX Copy and Language

- Is the copy concise and natural?
- Does the wording match Indonesian user expectations?
- Is the tone practical rather than overly technical?
- Are helper texts useful?
- Are errors written in a way that helps users recover?

### Review Standard
Copy should reduce confusion, not add personality at the expense of clarity.

### Good Error Copy
- Email format is invalid
- Password must contain at least 8 characters
- Connection lost. Please try again
- This field cannot be empty

### Red Flags
- Robotic wording
- Long instructional text
- Vague error messages
- Overly formal or unnatural wording
- Unhelpful helper text

---

## 12. Accessibility Basics

- Is text contrast sufficient?
- Are interactive elements large enough?
- Is color the only indicator of status?
- Are icons supported by labels where needed?
- Can users recover from mistakes easily?

### Review Standard
Accessibility is not optional. Basic clarity and reachability must always be met.

### Red Flags
- Light gray text on white background
- Tiny links or buttons
- Status indicated only by color
- No error recovery path
- Overly dense forms without guidance

---

## 13. Density and Scanability

- Is the interface information-rich but still readable?
- Are similar items grouped logically?
- Is scanning easier than reading line by line?
- Are cards and sections structured consistently?
- Can the user find key info quickly?

### Review Standard
Dense is acceptable. Cluttered is not.

### Red Flags
- Too much text without grouping
- Repetitive visual blocks
- Long unstructured cards
- Crowded rows with poor alignment
- Overloaded dashboard tiles

---

## 14. Real-World Product Logic

- Does this UI reflect realistic user behavior?
- Does the flow match the product’s operational reality?
- Are there edge cases considered?
- Does the interface support task completion efficiently?
- Does it help reduce support tickets and user mistakes?

### Review Standard
The best UI is operationally correct, not just visually polished.

### Red Flags
- Beautiful flow that fails in real scenarios
- Important user states ignored
- Missing empty, loading, and error states
- No handling for partial completion or failed actions

---

## 15. Responsiveness

- Does the layout adapt properly to mobile, tablet, and desktop?
- Is content restructured intelligently across breakpoints?
- Does the hierarchy remain consistent on all screen sizes?
- Are tables, filters, and action bars responsive?
- Does desktop feel like an extension of the same product, not a different design?

### Review Standard
Responsive design must preserve product logic, not only resize boxes.

### Red Flags
- Broken card stacking
- Desktop-only components forced into mobile
- Filters and actions wrap awkwardly
- Inconsistent layout logic between breakpoints

---

## 16. Empty, Loading, and Error States

- Is there a proper empty state?
- Is loading feedback visible and useful?
- Are error states actionable?
- Does the UI guide users on what to do next?
- Is the tone reassuring and practical?

### Review Standard
State design is part of core UX, not an afterthought.

### Red Flags
- Blank screens
- Infinite spinners
- Technical error messages
- Empty states with no next action
- No retry path

---

## 17. Conversion and Business Effectiveness

- Does the screen help users complete the intended action?
- Is friction minimized at key conversion moments?
- Are distractions reduced before important decisions?
- Are support actions and trust signals present where needed?
- Does the design help both users and business goals?

### Review Standard
A good design should improve both clarity and completion rate.

### Red Flags
- Too many decisions before checkout or confirmation
- Upsell sections interrupt the main task
- Important details hidden too late
- Excessive visual noise before CTA

---

## 18. Gojek-Style Design Fit

Use this final test:
- Does this feel practical?
- Does this feel fast?
- Does this feel familiar?
- Does this feel trustworthy?
- Does this feel scalable?
- Does this feel useful for Indonesian mass-market users?
- Does this feel like a product team shipped it, not a portfolio designer?

### If the answer is no:
The design is not ready.

---

# Scoring Framework

Use this score after review:

## 5 — Excellent
Production-ready, clear, scalable, and highly usable.

## 4 — Strong
Good overall, with only a few refinements needed.

## 3 — Average
Usable but has noticeable hierarchy, layout, or UX issues.

## 2 — Weak
Confusing, inconsistent, or inefficient in important areas.

## 1 — Poor
Not ready. Major clarity, usability, and design system issues.

---

# Review Output Template

When reviewing a design, use this format:

## Design Assessment
Brief summary of the overall quality and product readiness.

## Strengths
- ...
- ...
- ...

## Main UI Problems
- ...
- ...
- ...

## Main UX Problems
- ...
- ...
- ...

## Priority Fixes
1. ...
2. ...
3. ...

## Recommended Redesign Direction
Explain the better direction clearly and practically.

## Final Score
UI: X/5  
UX: X/5  
Production Readiness: X/5

---

# Final Rule

Do not give vague feedback.

Avoid comments like:
- make it cleaner
- improve spacing
- make it more modern
- improve UX

Instead, say exactly:
- what is wrong
- why it is wrong
- what should change
- why that change matters