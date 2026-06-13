# PRD: Mavenclass Landing Page

## 1. Overview
A single-page marketing site for **Mavenclass**, a product that helps software engineers and PMs practice behavioral interview questions for tech jobs. The landing page's job is to convert a visitor into a signup (email or account).

## 2. Goals
- Communicate the value prop in under 5 seconds of scroll
- Convert visitors to waitlist / free trial signup
- Establish credibility (testimonials, company logos, sample questions)

## 3. Non-goals
- No in-app product experience on this page (no live practice tool)
- No pricing page, blog, or auth flow — those are separate routes
- No mobile app download — web-first

## 4. Target audience
- **Primary:** Mid-level SWEs and PMs prepping for FAANG / high-bar tech interviews
- **Secondary:** New grads anxious about behavioral rounds
- **Tertiary:** Career switchers from non-tech industries

## 5. Page structure

| Section | Purpose | Content |
|---|---|---|
| Hero | Hook + primary CTA | Headline ("Nail the behavioral round"), subhead, email capture, demo screenshot |
| Social proof | Trust | "Practiced by engineers at Google, Stripe, Airbnb" + logos |
| Problem | Resonate | "STAR framework is hard under pressure. Generic answers get rejected." |
| How it works | Show product | 3-step flow: pick a question → record/type → get AI feedback |
| Sample questions | Tangible value | Carousel of 5–8 real behavioral prompts |
| Features | Differentiation | AI-personalized feedback, FAANG-tagged question bank, mock interview mode |
| Testimonials | Credibility | 3 short quotes with name/role/company |
| FAQ | Objection handling | Pricing, privacy, "is this just ChatGPT?" |
| Footer CTA | Last conversion shot | Repeat email capture |

## 6. Primary CTA
**"Start practicing free"** → email capture → confirmation → (later: onboarding)

## 7. Success metrics
- Landing → signup conversion ≥ 8%
- Bounce rate < 55%
- Time on page > 45s median
- 30% of signups complete first practice session within 24h

## 8. Tech / design notes
- Static site, Next.js App Router, deploy on Vercel
- Tailwind CSS for styling
- Mobile-first, dark mode default
- Single CTA color used only for conversion buttons
- Page weight < 200KB JS

## 9. Open questions
- Waitlist vs. open signup at launch?
- Free tier scope vs. paid?
- Specific company logos we're allowed to display?
