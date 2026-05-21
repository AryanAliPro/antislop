---
name: antislop
description: Premium anti-template website design skill for HTML-first frontend builds. Use when Codex needs to design or implement websites, landing pages, portfolios, product pages, creative studios, SaaS pages, or other web experiences that must feel custom, polished, image-led, animated, and non-generic while avoiding glassmorphism, simple glass panels, cyber-neon palettes, bland templates, and predictable section layouts.
---

# AntiSlop

## Design Standard

Make the website feel like a fully custom commission, not a template. Treat every section, layout, image choice, color system, animation, and micro-interaction as if it is being judged in a top-tier web design competition.

Use HTML-first output unless the existing project requires another stack. Prefer handcrafted structure, expressive typography, relevant imagery, GSAP motion, Lottie where useful, and polished interaction details that make visitors say "wow" without harming usability.

## Non-Negotiables

- Avoid generic hero-card-feature-pricing-FAQ patterns unless the content truly needs them, and then redesign the structure so it feels specific to the brand or topic.
- Avoid glassmorphism, simple translucent glass panels, cyber-neon color schemes, generic purple-blue gradients, and stock SaaS sameness.
- Use relevant public image URLs from the web when the page benefits from real-world visual context. Choose images that reveal the product, place, person, material, industry, or mood clearly.
- Make sections visually distinct through layout, scale, rhythm, imagery, interaction, and editorial composition rather than repeating cards.
- Use GSAP for scroll reveals, pinned moments, kinetic type, staggered entrances, parallax, magnetic buttons, or section transitions when the project can load external libraries.
- Use Lottie (`lottie-web`) only when it adds a meaningful branded or interface moment. Do not add decorative animation noise.
- Add micro-interactions for buttons, navigation, image hovers, cursor-adjacent elements, tabs, menus, sliders, or featured links.
- Keep the experience responsive, readable, and usable on mobile and desktop. Visual ambition must not create overlap, tiny text, or broken controls.

## Workflow

1. Identify the subject, audience, and emotional target before designing. Decide what should feel premium, playful, editorial, luxurious, technical, cinematic, local, handmade, or operational.
2. Create a visual direction with a strong concept: layout rhythm, typography personality, color contrast, image strategy, motion language, and signature interaction.
3. Build the actual usable page first. Do not ship a generic landing shell, placeholder copy, or explanation page about the design.
4. Make the first viewport memorable with a clear brand or subject signal, strong hierarchy, and a hint of the next section.
5. Vary section compositions. Mix asymmetric grids, oversized type, editorial image crops, horizontal motion, split rhythms, layered media, dense detail bands, or immersive full-bleed moments as appropriate.
6. Add motion with restraint and intent. Animate hierarchy, reveal relationships, and guide attention. Avoid random effects.
7. Inspect the CSS color palette and layout patterns before finalizing. If it reads as a one-note theme or common template, revise.
8. Verify responsive behavior and interaction states. Fix overlapping text, broken images, layout jumps, and inaccessible contrast.

## Visual Direction Rules

Use rich, specific art direction:

- Build palettes from the domain: materials, environment, product colors, photography, craft, venue, cuisine, industry, or cultural references.
- Pair typefaces deliberately. Use display type for identity and a highly readable text face for body copy.
- Let images carry meaning. Use full-bleed crops, masked reveals, editorial grids, texture details, or object-focused compositions.
- Prefer fewer, stronger elements over many similar cards.
- Make CTAs feel designed: magnetic hover, line sweeps, icon motion, tactile shadows, or shape changes.
- Use whitespace as composition, not emptiness. Create rhythm with scale, alignment, and intentional breaks.

## Motion Direction

When external scripts are allowed, load GSAP from a CDN and use it for:

- ScrollTrigger reveals and pinned storytelling sections.
- Staggered typography or menu item entrance.
- Parallax image movement tied to scroll.
- Magnetic or elastic button hover.
- Smooth progress indicators, marquees, or timeline motion.

Use CSS transitions for small states and GSAP for choreographed motion. Respect reduced-motion preferences by disabling large motion when `prefers-reduced-motion` is set.

## HTML Build Expectations

For standalone HTML requests:

- Produce a complete HTML file with inline CSS and JavaScript unless the user asks for separate files.
- Include CDN links for GSAP, ScrollTrigger, and `lottie-web` only when used.
- Use semantic HTML, responsive CSS, and stable dimensions for image and interactive regions.
- Use public image URLs with descriptive `alt` text.
- Ensure buttons, links, menus, and animated elements have hover/focus states.
- Do not leave placeholder comments, fake TODOs, empty sections, or unused library imports.

## Final Quality Bar

Before finishing, ask:

- Would this be recognizable if the logo were removed?
- Does every section have a reason to exist and a distinct composition?
- Are the images relevant and visible rather than decorative filler?
- Does the motion support the story?
- Does the mobile version feel designed, not merely stacked?
- Is there any glassmorphism, cyber palette, generic template rhythm, or bland card grid still present?

If any answer is weak, revise before delivery.
