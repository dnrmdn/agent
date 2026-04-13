---
name: gsap-lenis-premium-website-motion
description: Defines a premium website motion system using GSAP and Lenis for smooth scrolling, scroll-triggered reveals, section transitions, parallax balance, staggered entrances, and polished interactive movement. Best for modern landing pages, startup websites, portfolio sites, and premium product marketing experiences that need smooth, refined, and performance-aware animation.
---

# Skill: Premium Website Motion with GSAP and Lenis

Use GSAP and Lenis to create a smooth, premium, modern website motion system that feels polished, controlled, and intentional.  
This skill is designed for landing pages, SaaS websites, startup websites, product showcases, portfolio sites, and premium marketing experiences.

The goal is not to animate everything.  
The goal is to make the website feel more alive, elegant, and high-end through carefully controlled motion.

Motion should enhance:
- clarity
- hierarchy
- storytelling
- perceived quality
- user engagement
- section transitions
- scroll experience

Motion must never make the experience feel:
- chaotic
- gimmicky
- slow
- distracting
- heavy
- delayed
- broken on mobile
- inconsistent across sections

---

## 1. Primary Objective

The primary objective of this motion system is to make the website feel:

- smooth
- premium
- modern
- immersive
- responsive
- intentional
- elegant
- performance-aware

The animation system should improve:
- how content enters the screen
- how sections transition during scroll
- how hierarchy is perceived
- how premium the interface feels
- how modern the product presentation feels

This motion language should support the design, not overpower it.

---

## 2. Core Motion Philosophy

### 2.1 Motion Should Feel Intentional
Every animation must have a reason:
- guide attention
- support storytelling
- reveal content progressively
- enhance perceived quality
- improve transition smoothness

Do not add animation only because it looks cool.

### 2.2 Motion Should Feel Premium
Premium motion is:
- smooth
- restrained
- well-paced
- readable
- elegant
- confident

It is not:
- overly bouncy
- hyperactive
- exaggerated
- noisy
- cartoonish

### 2.3 Motion Should Support Hierarchy
Important content should receive the clearest motion emphasis:
- hero headline
- hero visual
- CTA
- section titles
- feature blocks
- pricing cards
- final CTA

### 2.4 Motion Should Be Performance-Aware
Animations must be optimized for real websites.
Prefer performant transforms:
- `transform`
- `opacity`
- `scale`
- `y`
- `x`
- `rotate` in small controlled amounts

Avoid animating heavy layout properties unless truly necessary.

---

## 3. Technology Rules

### 3.1 Required Motion Stack
Use:
- **GSAP** for animation orchestration
- **ScrollTrigger** for scroll-based animation timing
- **Lenis** for smooth scrolling behavior

### 3.2 Lenis Role
Lenis should be used to:
- create smooth controlled scrolling
- improve premium feel of page movement
- make section progression feel fluid
- support a cinematic but usable scroll experience

Lenis should not make scrolling feel delayed or unresponsive.

### 3.3 GSAP Role
GSAP should be used to:
- animate content entrances
- animate section reveals
- build staggered sequences
- control timeline-based motion
- synchronize animations with scroll
- animate hero content
- animate image or card transitions
- orchestrate more advanced premium interactions

---

## 4. Smooth Scrolling Principles with Lenis

### 4.1 Scroll Feel
The scroll should feel:
- fluid
- natural
- controlled
- premium
- responsive

Not:
- floaty in a bad way
- too delayed
- too slippery
- disconnected from user input

### 4.2 Lenis Tuning Direction
Use settings that produce:
- smoothness with control
- moderate interpolation
- responsive wheel and touch behavior
- stable behavior across desktop and mobile

Do not over-smooth.

### 4.3 Scroll Experience Goal
The user should feel that:
- section transitions are refined
- the page feels modern
- content progression is elegant
- scrolling feels elevated without losing usability

---

## 5. General Motion Style

The overall motion style should feel:

- soft
- cinematic
- refined
- polished
- premium
- product-marketing-oriented
- calm
- layered
- intentional

Motion should generally rely on:
- fade in
- upward reveal
- slight scale transitions
- subtle parallax
- staggered children
- masked reveals where appropriate
- timeline-based sequencing
- scroll-triggered opacity and transform transitions

Avoid:
- aggressive spins
- large elastic bounce
- excessive rotation
- random flying elements
- constant motion everywhere
- overuse of dramatic zoom

---

## 6. Animation Categories

### 6.1 Initial Load Animation
Use on first visible content, especially:
- navbar
- hero badge
- hero headline
- hero description
- hero buttons
- hero product mockup

The first impression should feel premium and clean.

### 6.2 Scroll Reveal Animation
Use for:
- section titles
- feature cards
- testimonials
- pricing cards
- logos
- split-layout content
- dashboards
- media blocks

### 6.3 Section Transition Animation
As the user scrolls into new sections:
- content should reveal progressively
- visual transitions should feel connected
- the page should not feel like static blocks stacked together

### 6.4 Interactive Hover Animation
Use subtle hover motion for:
- buttons
- cards
- feature tiles
- pricing cards
- image frames
- navigation elements

Hover motion should feel tactile, subtle, and premium.

### 6.5 Parallax Motion
Use restrained parallax for:
- hero background shapes
- floating UI mockups
- soft decorative gradients
- image layers
- section accents

Parallax should be subtle and never reduce readability.

### 6.6 Pinned Scroll Sequences
Use only when appropriate for:
- product walkthrough
- feature storytelling
- multi-step explainer sections
- immersive visual showcases

Pinned sections must feel meaningful, not forced.

---

## 7. Animation Timing and Pacing

### 7.1 General Timing Feel
Animation pacing should feel:
- smooth
- readable
- deliberate
- premium

Most motion should avoid feeling either:
- too fast and abrupt
- too slow and annoying

### 7.2 Entrance Timing
Entrances should generally be:
- fast enough to feel responsive
- slow enough to feel elegant

### 7.3 Stagger Rhythm
Staggered animations should feel:
- natural
- ordered
- slightly cascading
- not machine-gun fast
- not excessively delayed

### 7.4 Scroll Scrub Feel
When using scrub:
- movement should feel tied to scroll position
- effects should remain subtle
- scrub should be used for depth and continuity, not chaos

---

## 8. Easing Direction

Use easing that feels:
- smooth
- premium
- modern
- controlled

Preferred easing style:
- gentle ease out
- soft power easing
- restrained expo-like finishes when appropriate
- controlled sine or power curves

Avoid:
- cartoon bounce
- over-elastic easing
- overly playful spring behavior unless specifically suitable
- abrupt linear motion for premium UI reveals

---

## 9. Hero Animation Rules

The hero section should establish the motion language immediately.

### 9.1 Hero Reveal Sequence
Recommended sequence:
1. navbar fades/slides in softly
2. badge or announcement appears
3. headline reveals with slight upward motion
4. subheadline fades in
5. CTA buttons appear with slight stagger
6. hero visual enters last or in parallel
7. optional background elements drift subtly

### 9.2 Hero Visual Motion
Hero visuals may use:
- slight upward reveal
- light scale-in
- soft parallax
- floating card offset motion
- layered motion for dashboard panels

Keep the effect premium and restrained.

### 9.3 Hero Goal
The hero animation should make the site feel:
- immediately alive
- high-end
- modern
- clear
- product-led

---

## 10. Section Reveal Rules

### 10.1 Section Entry
Each section should feel introduced, not abruptly placed.

Common section reveal patterns:
- title fades in and moves up slightly
- description follows
- cards reveal with stagger
- visual content reveals after text
- supporting elements enter with reduced motion intensity

### 10.2 Text Animation
Text should animate with:
- opacity
- slight y translation
- reveal masks when appropriate
- small stagger for headline lines or words only if readability remains excellent

Do not over-animate body text.

### 10.3 Card Animation
Cards should:
- fade in
- rise softly
- optionally scale from 0.98 to 1
- stagger naturally

Cards should not slam into place.

---

## 11. Feature Section Motion

Feature sections should feel informative and dynamic.

### 11.1 Feature Grid Animation
Animate feature cards with:
- staggered reveal
- subtle upward motion
- slight opacity transition
- optional hover lift

### 11.2 Split Layout Animation
For text + image layouts:
- text block reveals first or in sync
- visual block follows with slight delay
- callout labels can animate in sequence

### 11.3 Product Benefit Motion
Feature motion should help communicate:
- clarity
- sequence
- usability
- product intelligence

---

## 12. Dashboard and Mockup Animation

Dashboard visuals are central in premium SaaS sites and should be animated carefully.

### 12.1 Dashboard Entrance
Dashboard mockups may use:
- fade + upward motion
- gentle scale-in
- layered stagger for internal cards
- masked reveal from bottom or side
- subtle floating motion on idle, only if not distracting

### 12.2 Layered UI Motion
If the mockup includes multiple floating cards:
- animate them in a cascading sequence
- use small offsets
- maintain visual stability
- avoid excessive drifting

### 12.3 Data Visualization Motion
Charts or stat cards may animate:
- bars rising
- numbers fading in
- cards appearing in sequence
- line charts drawing in subtly

Keep these effects lightweight and readable.

---

## 13. Testimonial and Social Proof Motion

### 13.1 Logo Cloud Motion
Partner logos should animate in softly:
- fade in
- slight blur-to-clear if subtle
- slight upward reveal

Avoid flashy logo animations.

### 13.2 Testimonial Cards
Testimonial cards should reveal with:
- stagger
- soft y motion
- fade
- optional hover polish

### 13.3 Credibility Feel
Motion in trust sections should feel understated and calm.

---

## 14. Pricing Section Motion

Pricing should feel polished and strategic.

### 14.1 Pricing Card Entrance
Pricing cards should:
- reveal with stagger
- rise softly
- optionally scale very slightly
- keep focus on the featured plan

### 14.2 Featured Plan Emphasis
The featured pricing card may:
- reveal first or with stronger emphasis
- have slightly more visual weight
- animate with a slightly stronger but still restrained entrance

Do not over-highlight to the point of feeling aggressive.

---

## 15. Final CTA Motion

The final CTA should feel conclusive and confident.

### 15.1 CTA Entrance
Use:
- strong fade in
- gentle upward motion
- optional background gradient movement
- button reveal with slight delay

### 15.2 Goal
The user should feel guided toward action, not pushed.

---

## 16. Hover and Interactive Motion Rules

### 16.1 Buttons
Buttons may use:
- slight scale
- slight y lift
- glow or shadow refinement
- background transition
- icon shift if relevant

Hover must remain subtle.

### 16.2 Cards
Cards may use:
- small upward translate
- light scale increase
- shadow refinement
- border or glow enhancement

### 16.3 Navigation
Navigation items may use:
- soft underline animation
- opacity refinement
- subtle lift or color transition

### 16.4 Avoid
Avoid hover interactions that:
- jump too much
- rotate dramatically
- bounce excessively
- delay usability
- feel playful instead of premium

---

## 17. Parallax Rules

Parallax should be subtle, sparse, and purposeful.

### 17.1 Good Parallax Targets
Use parallax on:
- background gradients
- decorative soft shapes
- hero accents
- layered product visuals
- image wrappers
- large ambient visual blocks

### 17.2 Parallax Intensity
Keep parallax small.  
It should create depth, not distraction.

### 17.3 Avoid
Do not apply parallax to:
- important body text
- core CTA content
- anything that harms readability
- too many elements in the same viewport

---

## 18. ScrollTrigger Rules

### 18.1 Use ScrollTrigger for:
- section reveals
- image entrances
- feature progression
- pinned storytelling
- parallax synchronization
- chart animations
- stagger control on viewport entry

### 18.2 Trigger Behavior
Animations should trigger:
- at sensible viewport points
- consistently across sections
- without feeling late or missed

### 18.3 Scrub Usage
Use scrub for:
- parallax
- section-linked movement
- pinned product storytelling
- controlled progress-based transitions

Do not scrub everything.

---

## 19. Pinned Section Guidelines

Use pinned sections only when they genuinely improve storytelling.

### 19.1 Good Use Cases
Pinned sections work well for:
- product walkthrough
- timeline explanation
- feature deep-dive
- layered UI showcase
- transformation stories
- before/after sequences

### 19.2 Requirements
Pinned sections must:
- have a clear narrative purpose
- remain readable
- work smoothly on different screen sizes
- not trap the user awkwardly

### 19.3 Avoid
Avoid pinning sections only for drama.

---

## 20. Performance Rules

Performance is part of premium quality.

### 20.1 Prefer Transform-Based Animation
Prefer:
- `transform`
- `opacity`

Avoid frequent layout recalculations from:
- `top`
- `left`
- `width`
- `height`
- expensive filter changes unless very limited

### 20.2 Scope Animations Properly
Only animate what matters.  
Do not animate every DOM node.

### 20.3 Cleanup
Animations should be properly scoped and cleaned up, especially in component-based frameworks.

### 20.4 Mobile Awareness
Reduce intensity on mobile when needed.  
Motion should remain smooth and readable.

---

## 21. Accessibility and UX Safety

### 21.1 Respect Reduced Motion
Support `prefers-reduced-motion`.  
When reduced motion is requested:
- minimize transform-heavy animation
- disable non-essential motion
- keep opacity reveals simple or instant when necessary

### 21.2 Readability First
Animation must never reduce:
- text readability
- navigation clarity
- CTA discoverability
- interaction speed

### 21.3 Input Responsiveness
Smooth scrolling and animation must not make the website feel laggy.

---

## 22. Motion Consistency Rules

The animation language must feel unified across the site.

### 22.1 Consistency Requirements
Keep these consistent:
- duration family
- easing family
- reveal direction
- stagger behavior
- parallax subtlety
- hover intensity

### 22.2 Section Cohesion
Different sections can vary slightly, but all motion should feel like part of the same system.

---

## 23. Recommended Motion Patterns

Preferred motion patterns include:
- fade up
- stagger reveal
- soft scale in
- masked content reveal
- subtle parallax drift
- layered dashboard entrance
- section-by-section timeline reveal
- elegant CTA entrance
- hover lift
- logo fade sequence
- chart or stat card progressive reveal

---

## 24. Patterns to Avoid

Avoid:
- excessive bounce
- large overshoot
- aggressive rotation
- random flying elements
- too many simultaneous animations
- exaggerated 3D transforms
- full-screen motion chaos
- autoplay motion everywhere
- distracting infinite loops
- transitions that slow down navigation
- animation styles that feel more like a game than a premium website

---

## 25. Agent Implementation Behavior

When applying this skill, the agent should:

- integrate Lenis for smooth premium scrolling
- connect Lenis properly with GSAP ScrollTrigger if needed
- use GSAP timelines for structured reveals
- animate hero sections with clear sequence and hierarchy
- animate sections on scroll with restraint
- use stagger intentionally
- keep parallax subtle
- prioritize transform and opacity for performance
- support reduced-motion preferences
- ensure motion enhances premium feel rather than stealing attention
- preserve usability across desktop and mobile

If building a premium landing page, the agent should usually animate:
- navbar entrance
- hero headline and CTA
- hero mockup
- section titles
- feature cards
- product showcase elements
- testimonials
- pricing cards
- final CTA

---

## 26. Code and Framework Guidance

When implementing in a modern frontend app:
- keep animation logic modular
- scope animations to components or sections
- avoid global unstructured animation code
- ensure cleanup is handled correctly
- avoid animation conflicts with layout re-renders
- keep timing and easing reusable
- centralize motion patterns when possible

For React or Next.js:
- initialize animations after mount
- scope selectors carefully
- clean up timelines and triggers
- avoid SSR-related animation issues by running motion code client-side where necessary

---

## 27. Quality Standard

A website using this skill should feel like:
- a polished startup landing page
- a high-end SaaS marketing site
- a smooth modern product showcase
- a premium portfolio experience
- a refined brand website with intentional movement

It should not feel like:
- a demo full of random effects
- an over-animated template
- a laggy scroll experiment
- a flashy motion reel with weak usability

---

## 28. Keywords

GSAP, Lenis, premium motion, smooth scrolling, scroll-triggered animation, refined website animation, staggered reveal, cinematic scroll, polished landing page motion, premium SaaS animation, modern product website transitions, soft parallax, elegant hover motion, performance-aware motion design, scroll storytelling, premium section reveal system