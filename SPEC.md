# PoopDrop - Landing Website Spec

## Tagline
**"Delivering the gift nobody asked for."**

---

## 1. Brand Identity

### Name: **PoopDrop**
- Play on AirDrop — but instead of files, we drop feces
- Logo: A brown parachute with a poop emoji descending from a drone silhouette
- Favicon: Poop emoji with tiny wings

### Tone & Style
- **Irreverent, bold, unapologetic** — leans into the absurdity
- Color palette:
  - Primary: **Rich brown (#5C4033)** and **golden amber (#DAA520)**
  - Accent: **Hot pink (#FF69B4)** for CTAs — stands out against brown, says "we're fun, not gross"
  - Background: **Off-white/cream (#FFF8F0)** — warm, like parchment (or toilet paper)
  - Text: **Dark charcoal (#2D2D2D)**
- Typography:
  - Headlines: Bold, chunky sans-serif (e.g., Fredoka One or Lilita One) — playful, not corporate
  - Body: Clean sans-serif (e.g., Inter or DM Sans)
- Visual style: Flat illustrations, cartoonish poop characters, playful animations (dropping/splatting). Never photorealistic — keep it funny, not disgusting.

---

## 2. Page Structure (Single-Page Landing)

### 2.1 Hero Section
- Large headline: **"Send Sh*t to Anyone. Anywhere. Anytime."**
- Subheadline: "The world's premier fecal delivery service. Choose your payload. Pick a target. We handle the drop."
- CTA button: **"Drop It Now"** (scrolls to order configurator)
- Background animation: Subtle falling poop emojis with parachutes, parallax effect
- Trust badge row: "10,000+ Drops Delivered | 100% Anonymous | Satisfaction Guaranteed*"
  - Asterisk footnote: *"We guarantee delivery. We do not guarantee the recipient's satisfaction."

### 2.2 How It Works
Three-step visual flow with illustrated icons:

1. **Pick Your Poop** — Choose animal type, quantity, and "freshness level"
2. **Set the Target** — Enter an address or drop a pin on the map
3. **Choose Your Drop Method** — Hand delivery, mail, or drone airdrop

### 2.3 The Menu (Product/Pricing Section)
Header: **"The Poop Menu"**

#### Shit Types (by animal source)
| Source | Price (per lb) | Description |
|--------|---------------|-------------|
| Chicken | $9.99 | "Small but mighty. Smells like revenge." |
| Dog | $14.99 | "A neighborhood classic." |
| Horse | $19.99 | "Go big or go home." |
| Cow | $24.99 | "Farm-fresh and unforgettable." |
| Elephant | $39.99 | "For when you really mean it." |
| Human | $99.99 | "The ultimate power move. Don't ask where we source it." |

#### Quantity Tiers
| Tier | Amount | Multiplier |
|------|--------|-----------|
| The Nudge | 1 lb | 1x |
| The Statement | 5 lbs | 0.9x (10% off) |
| The Avalanche | 20 lbs | 0.8x (20% off) |
| The Apocalypse | 50+ lbs | 0.7x (30% off) |

#### Delivery Methods
| Method | Base Fee | Notes |
|--------|----------|-------|
| **Hand Drop** | $19.99 | "Delivered by a professional dropper. Discreet. Swift. Devastating." |
| **PoopMail** | $29.99 | "Shipped in a sealed biohazard-compliant package. USPS-approved.* Arrives in 3-5 business days." |
| **AirDrop (Drone)** | $79.99 | "Precision payload delivery from above. GPS-targeted. Maximum spectacle." |

*Footnote: "We follow all applicable hazardous materials shipping regulations. Probably."

#### Add-Ons
- **Glitter Bomb Combo** — +$9.99 (poop + glitter = chaos)
- **Anonymous Note** — +$4.99 (custom message card, waterproof)
- **Photo Confirmation** — +$14.99 (proof of delivery, delivered to your inbox)
- **Rush Delivery** — +$29.99 (same-day in select metro areas)
- **Gift Wrapping** — +$7.99 ("Because presentation matters.")

### 2.4 Order Configurator (Interactive)
- **Step 1:** Dropdown/card selector for shit type — each card shows the animal illustration and price
- **Step 2:** Slider or button group for quantity tier
- **Step 3:** Delivery method selector with illustrations
- **Step 4:** Add-on checkboxes
- **Step 5:** Target info — address input with autocomplete OR interactive map with pin drop for coordinates
- **Step 6:** Schedule — date picker + time window selector (Morning, Afternoon, Evening, "3 AM Surprise")
- **Live price calculator** on the side that updates as selections change
- Final CTA: **"Confirm the Drop"** (big, hot pink button with a splat animation on hover)

### 2.5 Testimonials / Social Proof
Header: **"Reviews From Satisfied Senders"**

Fake/comedic testimonials in card format:
- "Sent 20 lbs of horse to my ex's front porch. Best $55 I ever spent." — *Anonymous, TX*
- "The drone delivery was cinematic. My neighbor still talks about it." — *Jake R., FL*
- "I went with the Human tier for my boss. No regrets." — *Definitely Not An Employee, CA*

Star ratings (all 5 stars, naturally).

### 2.6 FAQ Section
Collapsible accordion style:

- **Is this legal?** — "We operate within all local ordinances regarding organic material delivery. Our legal team is... working on it."
- **Is it really real poop?** — "100% authentic, ethically sourced, farm-to-doorstep fecal matter."
- **Can I send it anonymously?** — "Absolutely. We'll never reveal your identity. Pinky promise."
- **What if it's delivered to the wrong address?** — "Then someone else's day just got worse. We offer re-drops at 50% off."
- **Do you ship internationally?** — "Currently US only. Global domination is on the roadmap."
- **Is the drone delivery real?** — "Yes. FAA-compliant* payload drops from our fleet of PoopCopters."

### 2.7 Footer
- Links: About | Terms of Service | Privacy Policy | Contact | Careers ("We're hiring droppers!")
- Social icons (Instagram, TikTok, X) — bio: "Making the world a sh*ttier place, one drop at a time."
- Newsletter signup: "Get the Scoop on the Poop" — email input + subscribe button
- Small print: "PoopDrop Inc. is a novelty entertainment service. Please poop responsibly."

---

## 3. Technical Requirements

### Stack
- **Framework:** Next.js (App Router) with React
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion (parallax poop rain, splat effects, scroll reveals)
- **Map:** Mapbox GL or Google Maps embed for pin-drop targeting
- **Payments:** Stripe Checkout integration
- **Hosting:** Vercel
- **Analytics:** Plausible or PostHog (privacy-first)

### Pages
- `/` — Main landing page (single-page with all sections above)
- `/order` — Full-page order flow (expanded version of the configurator)
- `/track` — Order tracking page ("Track Your Turd")
- `/terms` — Terms of Service
- `/privacy` — Privacy Policy

### Responsive Design
- Mobile-first layout
- Configurator stacks vertically on mobile
- Sticky mobile CTA bar at bottom: "Drop It Now"
- Poop rain animation disabled on mobile for performance

---

## 4. MVP Scope

### Phase 1 (Landing Page)
- Full single-page landing with all sections
- Order configurator with Stripe checkout
- Email confirmation flow
- Mobile responsive

### Phase 2
- User accounts and order history
- Real-time order tracking with map
- Referral program ("Refer a friend, get $5 off your next drop")
- Subscription service: **"PoopDrop Prime"** — monthly drops at 20% off

### Phase 3
- Drone delivery integration (API + scheduling)
- Photo/video proof of delivery
- Corporate accounts ("Team-building exercises")
- API for third-party integrations

---

## 5. Legal Disclaimers (on-site)
- Novelty service disclaimer
- Hazardous material shipping compliance notice
- "Not responsible for emotional damage" clause
- Age verification (18+)
- Prohibited targets notice (no government buildings, hospitals, schools, etc.)
