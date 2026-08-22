# BUILD A PREMIUM IT STUDENT DEVELOPER PORTFOLIO — GOPIKA A.

Build a **single-page, premium, modern, dark/black-themed scrolling developer portfolio** for **Gopika A., a B.Tech Information Technology student**.

The website should feel like a real professional developer portfolio — polished enough for internships, placements, recruiters, college projects and LinkedIn sharing.

Do NOT make it look like a generic student template.

The design should communicate:

**IT Student + Developer + IoT Enthusiast + AI Learner + Team Leader**

Use only information explicitly provided in this prompt or the supplied resume. Do not invent achievements, companies, marks, technologies, certifications, links or personal information.

---

# 0. DESIGN DIRECTION

Create a premium black portfolio with:

* Base: `#000000` / `#05050A`
* Primary text: `#EDEFEA`
* Secondary text: muted gray
* Accent: green/teal such as `#3FBF8F`
* Rounded cards: approximately 20px
* Subtle dark borders
* Soft shadows
* Slight glass effect
* Clean typography using Inter, Poppins or Space Grotesk
* Large confident headings
* Thin accent underline below section headings
* Plenty of negative space
* Professional spacing
* Smooth but restrained animations

Overall feeling:

**Modern + Clean + Technical + Professional + Creative**

Do not make it childish.

Do not use excessive neon.

Do not use excessive glassmorphism.

Do not make every element glow.

---

# 1. INTRO ANIMATION

Create a short first-load hero intro.

Use a full-screen canvas with a black background and white/near-white particles moving outward from the center.

### Animation

* Exactly 3 bursts
* Approximately 700ms each
* Total approximately 2.1–2.4 seconds
* Each burst resets toward the center
* Quick flash-clear between bursts
* After the third burst:

  * Canvas fades from opacity 1 → 0
  * Hero fades in
  * Hero scale changes from 0.96 → 1
* Show small:
  **"Click to skip"**
* Clicking/tapping anywhere immediately skips
* Use `sessionStorage`
* Never use `localStorage`
* Intro plays once per browser session
* Returning to the page in the same session should use only a simple 300ms fade
* Use `requestAnimationFrame`
* Never use `setInterval`
* Fewer particles on mobile
* Remove canvas from DOM after completion

### Reduced Motion

When `prefers-reduced-motion` is enabled:

* Skip particle animation completely
* Use only a simple 300ms fade

Do not block scrolling or interaction.

---

# 2. NAVBAR

Create a clean sticky navbar.

Left:

**Gopika A.**

Right:

* About
* Skills
* Experience
* Projects
* Certifications
* Interests
* Contact

Also include small social icons for available profiles such as:

* GitHub
* LinkedIn
* Email

Only show links when actual URLs are available.

On mobile:

* Hamburger menu
* Smooth open/close animation
* Clear navigation

Do not use numbering.

Do not use sci-fi terminology.

---

# 3. HERO — MAIN FIRST SCREEN

Create a premium two-column hero.

## LEFT SIDE

Display:

# Gopika A.

Below:

**IT Student • Building Smart Tech Solutions**

Below that:

Small accent dot +:

**Available for opportunities**

Add a short professional introduction:

**"B.Tech Information Technology student passionate about IoT, AI, web development and building practical technology solutions."**

Only expand this statement with resume-supported information.

### Buttons

Primary:

**View My Work**

Secondary:

**Let's Connect**

Optional third button if a resume file/link is available:

**View Resume**

---

# 3.1 RIGHT SIDE — 3D IT MODEL

Create a large interactive 3D visual related specifically to **Information Technology**.

This should be the main visual element on the right side of the hero.

### 3D MODEL CONCEPT

Create a sophisticated 3D IT workspace/technology structure containing:

* Modern laptop or monitor
* Code editor window
* Database/server component
* Circuit board
* IoT sensor
* ESP32-style development board
* Small network nodes
* Cloud/server element
* AI/data visualization element
* Small connected components
* Thin connection lines

The overall model should communicate:

**Coding + Software + IoT + AI + Data + Technology**

Do NOT create:

* Spaceship
* Galaxy
* Planet
* Astronaut
* Sci-fi weapon
* Futuristic city
* Random abstract blob

The model must clearly look related to IT.

### 3D STYLE

Use:

* Dark graphite materials
* Black glass
* Green/teal accent lighting
* Subtle circuit glow
* Soft realistic shadows
* Premium studio lighting
* Realistic depth
* Slight reflections
* Minimal ambient glow

Keep it elegant.

The model must not overpower the name.

### 3D INTERACTION

Allow subtle mouse movement:

* Maximum rotation: 8–10 degrees
* Smooth interpolation
* Very subtle parallax
* No automatic spinning
* No aggressive rotation
* Disable on touch devices
* Disable with reduced-motion preference

Prefer:

**Three.js / React Three Fiber**

if the environment supports it.

If WebGL is unavailable, create a convincing CSS 3D fallback.

Prevent horizontal overflow.

---

# 3.2 HERO RESPONSIVENESS

Desktop:

* Left approximately 50–55%
* Right approximately 45–50%

Tablet:

* Reduce 3D model size
* Maintain two columns if possible

Mobile:

* Text first
* Buttons next
* 3D IT model underneath
* Reduce model height
* Disable mouse interaction

Never allow the 3D model to overlap the name.

---

# 4. QUICK PROFILE HIGHLIGHTS

Immediately below or integrated into the hero, create 3–4 small highlight cards.

Use only resume-supported information.

Possible examples:

* B.Tech Information Technology
* IoT & AI Interest
* Backend Development Internship
* AWS Student Builder Group Coordinator

Do not invent information.

Cards should be compact and premium.

---

# 5. ABOUT — "Look Who's Here"

Create a strong About section.

Heading:

**Look Who's Here**

Include a concise professional introduction covering:

* Current degree
* IT background
* Interest in technology
* IoT
* AI
* Web development
* Innovation
* Career interests

Include college name from the resume if available.

Do not write a huge paragraph.

Keep it recruiter-friendly.

---

# 5.1 PERSONAL STRENGTHS

Create four visual cards:

### Fast Learner

### Adaptable

### Detail-Oriented

### Team Player

Use simple outline icons.

Use accent green/teal.

---

# 5.2 AWS STUDENT BUILDER GROUP

Make this a **major credibility highlight**, not a small bullet.

Create a visually distinct card:

**Active Coordinator**

**AWS Student Builder Group**

Include:

* Relevant icon
* Role
* Organization
* Short supporting description if supported by the resume

Give this card stronger visual emphasis than normal About cards.

---

# 6. EDUCATION

Create a dedicated Education section/card if education information exists in the resume.

Display:

* Degree
* Branch
* College
* Academic period
* Relevant academic information supported by the resume

Use a clean vertical timeline or large education card.

Do not invent CGPA/marks.

If academic scores are not provided, do not create fake numbers.

---

# 7. TECHNICAL SKILLS

Create a dedicated professional Skills section.

Organize skills into categories.

### Programming

Use resume-supported technologies such as:

* Python
* Java
* Other verified languages

### Web Development

Use verified technologies from the resume.

### IoT

Include:

* ESP32
* Sensors
* Other verified IoT technologies

### AI / Machine Learning

Include only technologies actually supported by the resume.

### Tools / Platforms

Include verified tools/platforms.

Do not add technologies simply because they are common for IT students.

---

# 7.1 SKILL VISUALIZATION

Create clean horizontal skill bars for:

* Python
* Java
* Web Development
* IoT / ESP32
* Machine Learning Basics

Only use percentages if the resume provides a meaningful basis.

Otherwise use qualitative levels such as:

**Familiar / Working Knowledge / Strong**

Do not exaggerate expertise.

---

# 8. EXPERIENCE

Create:

## Marma Fintech

**Backend Development Internship**

Present it as a professional internship card.

Include resume-supported:

* Dates
* Responsibilities
* Backend development
* Features built
* Technologies used
* Skills gained
* Key contribution

Use normal professional bullet points.

Do NOT use terminal/log-line styling.

Add a subtle company/internship visual.

---

# 9. PROJECTS — "Stuff I've Worked On"

Show exactly **TWO projects**.

## IMPORTANT

**KPIT Sparkle must NOT appear anywhere.**

No hidden card.

No filter result.

No text.

No mention.

Completely remove it.

---

# 9.1 PROJECT 1 — FEATURED

## Kids Learning Web App

Tag:

**Team Leader · Live Deployment**

Make this the largest and most visually important project.

Emphasize:

* Led the team
* Worked on the product
* Successfully live deployed
* Practical real-world application

Add:

**View Live Project**

Use actual project URL if provided.

If URL is not provided, use a clear placeholder rather than inventing a URL.

### Visual

Create a premium browser/device mockup showing the application.

Use:

* Rounded browser window
* Dark frame
* Soft shadow
* Accent highlights
* Clean UI preview

---

# 9.2 PROJECT 2

## Automated Hydroponic System

Tag:

**IoT · Agriculture**

Description:

An IoT-based smart agriculture project using:

* ESP32
* Sensors
* Automated monitoring
* Smart hydroponic management

Only include additional technologies if supported by the resume.

Use a realistic IoT/device visual.

---

# 9.3 PROJECT FILTERS

Add:

* All
* Web
* IoT

Filtering should work smoothly.

Only the two approved projects should exist.

---

# 9.4 PROJECT ANIMATIONS

On entering viewport:

* Scale 0.85 → 1
* Fade in
* Subtle glow intensification

On hover:

* Slight lift
* Slightly brighter border
* Very subtle scale

Do not make cards jump excessively.

---

# 10. CERTIFICATIONS

Heading:

**Certifications**

Display 2026 certifications supported by the resume.

Known categories:

* Python
* Interpersonal Skills
* AI

For each certification show:

* Certification name
* Issuing organization if available
* Year
* Small icon

Do not invent issuing organizations.

---

# 10.1 CERTIFICATION ANIMATION

Create a horizontal/vertical visual sequence.

Each certification:

* Pops in sequentially
* Scale 0 → 1
* Small bounce

Connect them with a thin line.

Use SVG stroke-dashoffset animation.

Keep the copy completely normal.

Do not call it:

* Star Map
* Constellation
* Nodes
* Mission
* Trajectory

Only use:

**Certifications**

---

# 11. SOFT SKILLS

Create a clean section containing:

* Communication
* Teamwork
* Adaptability
* Leadership

Highlight leadership using the Kids Learning Web App team experience.

Use simple icons.

Do not make these look like fake percentage scores.

---

# 12. ACHIEVEMENTS / LEADERSHIP

If the resume contains achievements, leadership positions, events, competitions, workshops or other verified accomplishments, create a dedicated section.

Use compact achievement cards.

For each:

* Title
* Organization/event
* Year
* One-line explanation

Only show resume-supported achievements.

If no additional achievement information is available, do not create fake achievements.

---

# 13. INTERESTS

Heading:

**Interests**

Create elegant cards for verified interests.

Known interests include:

* IoT
* Artificial Intelligence
* Web Development
* Innovation
* Smart Technology

Keep this section visually lighter than Projects.

---

# 14. RESUME / PROFILE CTA

Create a premium full-width callout before Contact.

Heading:

**Interested in my work?**

Text:

**"Explore my projects, skills and experience, or get in touch for an opportunity to work together."**

Buttons:

**View Resume**

**Contact Me**

Only enable View Resume if a valid resume file/link is available.

---

# 15. SCROLL ANIMATIONS

Apply animations to sections.

Each section should animate **once** when approximately 25–30% into the viewport.

Do not replay when scrolling back.

Use different animation styles for consecutive sections:

About:

* Tilt-straighten

Education:

* Rise-in

Skills:

* Staggered rise

Experience:

* Panel slide

Projects:

* Scale emerge

Certifications:

* Sequential pop

Interests:

* Gentle fade-up

Contact:

* Soft panel reveal

Rules:

* Duration: 0.8–1.4 seconds
* Text readable within first ~0.3 seconds
* Animate only:

  * transform
  * opacity
  * filter
* Never animate layout properties
* Respect `prefers-reduced-motion`

---

# 16. CONTACT

Heading label:

**GET IN TOUCH**

Main heading:

# Let's Work Together.

Subtext:

**"Have a project or opportunity in mind? Let's create something meaningful, modern and memorable together."**

Create a two-column layout.

---

## LEFT — CONNECT

Create premium bordered boxes for:

### Email

### LinkedIn

### Phone

Use actual information from the resume only.

If information is unavailable, use replaceable placeholders.

Each box:

* Icon
* Label
* Contact value
* Hover lift
* Accent border on hover

---

## RIGHT — SEND A MESSAGE

Create:

* Name input
* Email input
* Message textarea
* Send Message → button

Dark inputs.

Accent focus glow.

Clear labels.

Accessible form.

If no backend is configured, show a front-end success state rather than pretending the message was actually sent.

---

# 17. FOOTER

Add thin divider.

Display:

**© 2026 Gopika A. All rights reserved.**

**Designed & built with passion.**

**Back to top ↑**

Back to top should smoothly scroll to hero.

---

# 18. SOCIAL LINKS

Where appropriate, integrate verified:

* LinkedIn
* GitHub
* Email

Use actual URLs from the resume.

Do not invent usernames or URLs.

---

# 19. RESPONSIVE DESIGN

Fully optimize for:

* Desktop
* Laptop
* Tablet
* Mobile

Requirements:

* No horizontal scrolling
* No overlapping
* Responsive typography
* Responsive spacing
* Responsive cards
* Mobile navigation
* Hero stacks correctly
* 3D model scales correctly
* Contact columns stack vertically
* Buttons remain accessible
* No text clipping

---

# 20. ACCESSIBILITY

Use:

* Semantic HTML
* Proper heading hierarchy
* Keyboard navigation
* Visible focus states
* Accessible buttons
* Accessible form labels
* Good contrast
* Alt text for meaningful images
* Reduced-motion support

---

# 21. PERFORMANCE

* Optimize 3D scene
* Avoid unnecessarily heavy models
* Lazy-load non-critical assets
* Use requestAnimationFrame
* Avoid setInterval
* Avoid unnecessary JavaScript
* Keep animations GPU-friendly
* Animate only transform, opacity and filter
* Prevent 3D scene from hurting page performance

---

# 22. IMPORTANT CONTENT RULES

The portfolio should feel **personal**, not AI-generated.

Use natural professional English.

Avoid generic phrases such as:

* "Passionate technology enthusiast" repeated everywhere
* "Innovative solutions" in every section
* "Cutting-edge technology"
* "Revolutionary"
* "Next-generation"
* "Future-ready"

Use specific information instead.

Make the content concise and recruiter-friendly.

---

# 23. STRICTLY FORBIDDEN

Do NOT include:

* KPIT Sparkle
* Trajectory
* Modules
* Mission Log
* Launch
* Star Map
* Ground
* Re-Entry
* Other sci-fi jargon
* Spaceship visuals
* Galaxy visuals
* Planet visuals
* Excessive neon
* Fake achievements
* Fake certifications
* Fake statistics
* Fake company information
* Fake project links
* Fake social media links
* Invented academic scores
* Invented job experience

---

# FINAL QUALITY REQUIREMENT

The finished website should look like a **premium IT student portfolio that could realistically be shown to recruiters**.

The first screen must immediately communicate:

**Gopika A.
IT Student
Developer / IoT / AI Learner
Building Smart Tech Solutions**

with:

**Professional content on the LEFT**

and

**A premium 3D IT technology structure on the RIGHT.**

The portfolio should feel:

**Clean • Professional • Modern • Technical • Personal • Recruiter-Friendly**

Do not sacrifice readability for visual effects.

The 3D model and animations should support the portfolio content, not distract from it.
