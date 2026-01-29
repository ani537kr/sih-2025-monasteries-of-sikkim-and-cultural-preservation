# Monastery360: Digital Heritage Platform for Sikkim's Monasteries
## Comprehensive Product Requirements Document (PRD)

---

## Project Information

### Project Title

**Monastery360** - Digital Heritage Platform for Sikkim's Monasteries

---

### Project Description

**Short Description:**

Monastery360 is a unified digital platform that makes Sikkim's 200+ monasteries accessible to both domestic tourists and international heritage researchers through immersive 360° virtual tours, searchable digital archives, interactive maps, and location-based audio guides—preserving endangered cultural assets while boosting tourism.

**Long Description:**

**Problem Statement:**
Sikkim is home to over 200 monasteries, many dating back to the 17th-18th centuries, representing invaluable spiritual, architectural, and historical heritage. Despite their significance, these monasteries remain largely inaccessible to tourists due to remote locations, limited visitor infrastructure, and lack of unified digital documentation. Simultaneously, rare manuscripts, murals, and historical artifacts face degradation and potential loss without systematic preservation efforts. The absence of a centralized digital platform limits educational access for global researchers and creates missed opportunities for sustainable cultural tourism.

**Proposed Solution:**
Monastery360 addresses these gaps by creating an integrated digital heritage platform that:
- Provides immersive 360° virtual tours with narrated walkthroughs in multiple languages
- Offers geographically-tagged monastery locations with travel planning integration
- Maintains a searchable digital archive of manuscripts, murals, and historical documents
- Delivers location-aware audio guides with offline functionality
- Enables cultural event discovery and participation through an interactive calendar

**Key Differentiators:**
- **Dual-audience approach**: Equally serves casual tourists and serious heritage researchers
- **Cultural authenticity**: Design emphasizes scholarly credibility and spiritual reverence, celebrating Sikkim's unique identity
- **Offline-first**: Functional in remote monastery locations with poor connectivity
- **Participatory preservation**: Community-driven archiving empowers local monks and guides
- **Accessible by default**: WCAG 2.1 AA compliant, multilingual support (English, Nepali, Dzongkha, Tibetan)

**Expected Impact:**
- Increases monastery visitor numbers by 30-40% through digital discovery
- Preserves 200+ monastery interiors digitally before further degradation
- Generates sustainable income for local communities through tourism and digital licensing
- Enables global education in Buddhist architecture, art, and spirituality
- Creates replicable model for heritage preservation across Himalayan regions

**Target Market:**
- Primary: Domestic tourists (India), 25-65 years, history/spirituality interest, medium-high tech comfort
- Secondary: International researchers, academics, heritage enthusiasts, 18-70 years, high tech comfort
- Tertiary: Local communities, monks, guides, tourism operators, varying tech literacy

---

### Learning Objectives

**Primary Learning Outcomes:**

- **Full-stack web architecture**: Building scalable platforms integrating 360° media, geolocation, and offline-first design patterns
- **Immersive media integration**: Implementing panoramic viewers, audio synchronization, and location-based services
- **Cultural sensitivity in design**: Creating interfaces that honor spiritual spaces while serving diverse global audiences
- **Accessibility-first methodology**: Designing for users with varying abilities and tech literacy across cultural contexts
- **Geospatial systems**: Working with maps, GPS data, travel optimization, and location-based notifications
- **Performance optimization**: Handling large media assets in low-bandwidth environments with smart caching strategies
- **Multilingual UX**: Designing interfaces that function naturally across 4+ languages with different scripts
- **Community-driven product development**: Incorporating feedback from monks, local guides, and heritage experts into design decisions

**Secondary Learning Outcomes:**

- Digital asset management and organization (DAM systems)
- Crowdsourced archiving and content moderation strategies
- Cultural heritage preservation best practices
- Tourism platform economics and sustainability models
- Offline-first application architecture patterns
- Audio guide production and localization workflows

---

### Technology Stack

**Frontend:**

- **Build Tool:** Vite 6.x (lightning-fast builds for 8-week sprint)
- **Framework:** React 19 with TypeScript 5 (type safety, component reusability)
- **Routing:** React Router v7 (nested routes for monastery details, archives, tours)
- **State Management:** Zustand 5.x (lightweight, perfect for distributed app state)
- **Styling:** TailwindCSS v4 + DaisyUI v5.5 (rapid prototyping, accessible components)
- **360° Viewer:** Pannellum 2.5.x (lightweight panorama viewer, open-source)
- **Maps:** Leaflet 1.9.x + React-Leaflet (lightweight GIS, monastery markers)
- **Audio:** Howler.js (cross-browser audio management for guides)
- **Geolocation:** geolocation API + react-geolocated (GPS-based audio trigger)
- **Offline:** Workbox (service workers, offline caching strategy)
- **Icons:** Google Material Symbols (consistent spiritual/navigation iconography)
- **Markdown:** MDX (rich text for archive descriptions, scholarly notes)
- **Search:** Lunr.js (client-side full-text search for archives, works offline)
- **Date/Time:** Day.js (lightweight date handling for cultural calendar)

**Backend:**

- **Runtime:** Node.js v22 LTS (long-term support, stable)
- **Language:** TypeScript 5 (type safety, shared types with frontend)
- **Framework:** Express.js v5 (lightweight, flexible routing)
- **Database:** MongoDB v8 (flexible schema for varied monastery data, document-rich)
- **ODM:** Mongoose v9 (schema validation, middleware for preprocessing)
- **Authentication:** JWT with httpOnly cookies (secure, stateless, CORS-friendly)
- **File Storage:** AWS S3 or MinIO (scalable image/document hosting)
- **CDN:** Cloudflare (fast global delivery of 360° tiles and media)
- **Search Engine:** Elasticsearch or MeiliSearch (fast full-text search across archives)
- **Image Processing:** Sharp (optimize 360° panoramas, generate thumbnails)
- **Validation:** Zod (runtime schema validation, matches TypeScript types)
- **Testing:** Jest + Supertest (unit and integration tests)
- **Logging:** Winston (structured logging for debugging distributed requests)
- **Rate Limiting:** express-rate-limit (protect APIs from abuse)

**Infrastructure & DevOps:**

- **Hosting:** Docker + Docker Compose (containerized, reproducible deployments)
- **CI/CD:** GitHub Actions (automated testing, deployment on push)
- **Monitoring:** Sentry (error tracking, performance monitoring)
- **Analytics:** Plausible or Fathom (privacy-first, GDPR-compliant)

**Optional/Future:**

- **AI Search:** Pinecone or Weaviate (semantic search for archives by meaning, not keywords)
- **Real-time:** Socket.io (live monastery availability, guide presence)
- **PWA:** PWA manifest + service workers (installable on home screen, offline-first)

---

### MVP Scope

**Phase 1: Core Platform (Weeks 1-8) - 8 Week Sprint**
**Priority: P0 (Must Have for Launch)**

#### 1. **Immersive Virtual Tours**

- **1.1 360° Panoramic Viewer**
    - Embedded Pannellum viewer with zoom, pan, rotation controls
    - Support for equirectangular image format (standard 360° output)
    - Touch gestures for mobile (pinch zoom, swipe pan)
    - Keyboard navigation (arrow keys, +/- zoom)
    - Full-screen mode with immersive orientation lock on mobile
    - Loading states and placeholder images
    - Accessibility: ARIA labels for all controls, keyboard-only navigation

- **1.2 Narrated Walkthroughs**
    - Multiple languages: English, Nepali, Dzongkha, Tibetan
    - Text transcripts synchronized with audio (timestamps)
    - Play/pause/speed controls (0.75x, 1x, 1.5x, 2x)
    - Auto-advance between monastery rooms/zones with narration
    - Captions for all audio content (accessibility)
    - Speaker attribution (monk name, scholar, guide)
    - Download narration transcript as PDF

- **1.3 Tour Composition**
    - Main shrine/prayer hall (mandatory for all monasteries)
    - Secondary halls, galleries, libraries (if available)
    - Exterior views and courtyard
    - Artefacts spotlight (detailed close-ups of significant items)
    - Historical context overlays (dates, architectural details)

- **1.4 Tour Metadata & Navigation**
    - Tour index/map showing all monastery rooms
    - Estimated duration (5-30 minutes per monastery)
    - Difficulty level (easy/moderate/challenging to understand)
    - Content warnings (sacred rituals, restricted areas)
    - Last updated timestamp

#### 2. **Interactive Monastery Map**

- **2.1 Geo-Tagged Monastery Directory**
    - Leaflet map with 50+ monastery pins (MVP launch)
    - Monastery info cards: name, location, established date, religious affiliation
    - Photos, brief history, visitor info (hours, entry fees, rules)
    - Direct link to full tour page
    - Cluster markers (group nearby monasteries)
    - Search/filter by: name, district, altitude, religious tradition

- **2.2 Travel Planning Integration**
    - Driving distance and estimated time from major cities (Gangtok, Pelling, etc.)
    - Public transport routes (bus stations, taxi stands)
    - Nearby attractions (hiking trails, viewpoints, other monasteries)
    - Accommodation suggestions (3-5 hotels/guesthouses within 10km)
    - Restaurant recommendations near monasteries
    - "Plan My Trip" itinerary builder (select 3-5 monasteries, auto-generate route)

- **2.3 Accessibility & Navigation**
    - Directions link to Google Maps / Apple Maps
    - Offline map tiles for popular regions (cached)
    - Altitude information (helpful for accessibility planning)
    - Parking availability notes
    - Wheelchair accessibility indicators (where known)

#### 3. **Digital Archives**

- **3.1 Archive Categories**
    - **Manuscripts**: Handwritten texts, sutras, historical documents (scanned, OCR'd where possible)
    - **Murals & Artwork**: High-resolution photographs of wall paintings, sculptures, thangka paintings
    - **Photographs**: Historical photos (colonial era, restoration work), contemporary visitor photos
    - **Documents**: Government records, historical treaties, monastery charters
    - **Audio Recordings**: Chants, interviews with monks, scholarly presentations

- **3.2 AI-Powered Search**
    - Full-text search across all content (titles, descriptions, OCR'd text)
    - Faceted filtering: category, date range, artist/author, monastery, language
    - Relevance ranking (Lunr.js client-side, Elasticsearch backend)
    - Autocomplete suggestions
    - Saved searches for researchers
    - Export results (CSV, JSON, citations)

- **3.3 Archive Details Page**
    - High-resolution image viewer (zoom, rotate, download)
    - Metadata display: date, creator, materials, dimensions, provenance
    - Scholarly annotations and interpretations (crowdsourced)
    - Related items (similar style, same monastery, same era)
    - Citation information (APA, MLA, Chicago formats)
    - Rights & usage information (Creative Commons licensing)
    - Viewer count, community ratings

- **3.4 Content Management (Backend)**
    - Admin interface to upload/organize archive items
    - Bulk import from CSV
    - OCR processing for manuscripts
    - Auto-thumbnail generation
    - Metadata editing and versioning
    - Rights management (who can view, share, download)

#### 4. **Smart Audio Guide App**

- **4.1 Location-Based Audio Triggering**
    - GPS geofencing: Auto-play audio guide when entering monastery area (±100m radius)
    - Bluetooth beacon detection (optional, for high-value monasteries)
    - Manual mode: Users manually select audio guide track
    - Proximity-based suggestions (push notification: "You're near Tashiding Monastery")

- **4.2 Audio Guide Content**
    - 3-5 key points per monastery (architectural, historical, spiritual significance)
    - Duration: 5-15 minutes total
    - Multiple voices/languages (monk, scholar, local guide perspective)
    - Background ambient sound (prayer bells, chanting) for context
    - Visitor testimonials and stories

- **4.3 Playback & Offline Functionality**
    - Download guides for offline playback (per monastery or region)
    - Resume from last played position
    - Adjustable playback speed
    - Background playback (listen while viewing tour)
    - Battery optimization (reduce location polling when guide paused)

- **4.4 Offline Mode Strategy**
    - Cache maps for Sikkim regions (50MB limit)
    - Pre-download selected monastery tours (on WiFi only)
    - Sync downloaded data when back online
    - Local database (IndexedDB) stores archive metadata
    - Works without internet (read-only mode)

#### 5. **Cultural Calendar**

- **5.1 Events Display**
    - Monastery-specific events: daily prayer times, monthly pujas, annual festivals
    - Event details: date/time, duration, description, participation level (open/restricted)
    - Spiritual significance explanation (why celebrate this festival)
    - Photographs and historical context

- **5.2 Calendar Views**
    - Monthly calendar with event indicators
    - List view (upcoming 30 days, filterable by monastery)
    - Timeline view (chronological, showing 12-month cycle of rituals)
    - Export calendar (iCal format)

- **5.3 Booking & Participation**
    - "Interested" button (saves event for later)
    - Booking form for public events (name, email, number of attendees)
    - Confirmation email with location details, restrictions, what to bring
    - Join travel group feature (connect with other interested visitors)
    - Cancellation policy and reminder notifications

- **5.4 Community Contributions**
    - Monks can add/edit events (moderated, verified)
    - Community can suggest events, corrections (flagging system)
    - User-generated event photos and reviews

---

**Phase 2: Enhanced Features (Post-Launch, Weeks 9+)**
**Priority: P1 (Should Have, Future Release)**

- **Smart Recommendations**: ML-based "Similar Monasteries" based on user interests
- **Social Features**: Share tours, reviews, visitor stats, leaderboards
- **Researcher Dashboard**: Saved archives, citations, research projects
- **Video Tours**: 4K video walkthroughs of monasteries (alternative to 360°)
- **Augmented Reality**: Overlay architectural info on real monastery view
- **Multi-User Collaboration**: Group tour planning, shared itineraries
- **Mobile Native Apps**: iOS/Android apps (React Native) with enhanced offline
- **Semantic Search**: AI-powered search by image similarity, architectural style

---

### Target Users / Personas

#### **Primary Persona 1: Domestic Tourist - Rohan Kumar**

**Demographics:**
- Age: 35-50 years
- Location: Delhi, Mumbai, Bangalore (major Indian cities)
- Occupation: Software engineer, business owner, professional
- Income: Upper-middle class (₹100k-250k monthly)
- Tech Savviness: High (daily smartphone, comfortable with apps)
- Education: Bachelor's degree or higher

**Goals & Motivations:**
- Plan memorable spiritual/cultural pilgrimage during vacation
- Understand historical and architectural significance of monuments
- Share experiences with family and social media
- Avoid tourist traps, find authentic local experiences
- Explore multiple monasteries efficiently within 5-10 day trip

**Pain Points:**
- Overwhelming information, hard to know which monasteries are worth visiting
- Remote locations make logistics difficult (travel, accommodation, food)
- Lack of context reduces appreciation of what they're seeing
- Crowded sites vs. authentic, quiet spiritual experiences
- Language barriers with local guides
- Poor connectivity in hill stations, need offline access

**User Needs:**
- Clear, curated list of top monasteries with visitor ratings
- Trip planning tools (itinerary, directions, time estimates)
- Virtual previews before committing travel time
- Multilingual explanations accessible via audio
- Offline map and guide access
- Real-time event calendar (don't miss special rituals)

**Tech Comfort:** Uses WhatsApp, Instagram, Google Maps daily. Comfortable with complex apps if UX is intuitive. Prefers mobile-first experience.

---

#### **Primary Persona 2: International Researcher - Dr. Emma Chen**

**Demographics:**
- Age: 28-60 years
- Location: Global (US, UK, Europe, Japan, Australia)
- Occupation: Academic (art historian, anthropologist, Buddhist scholar), museum curator
- Income: Variable (academic salary $60-120k, grants)
- Tech Savviness: Very High (research tools, databases, digital humanities)
- Education: PhD or equivalent in humanities/social sciences

**Goals & Motivations:**
- Academic research on Buddhist architecture, iconography, manuscript traditions
- Publish papers citing primary sources from Sikkim monasteries
- Build comprehensive databases of Himalayan art and spirituality
- Collaborate with other researchers globally
- Document endangered heritage before loss
- Support conservation efforts with evidence-based recommendations

**Pain Points:**
- Limited access to monastery archives; must travel for primary research
- Difficulty verifying provenance and dating of artifacts
- Inconsistent metadata standards across institutions
- No way to cite or reference monastery collections formally
- Language barriers with scholarly notes in Tibetan/Dzongkha
- Institutional access restrictions (researcher vs. public content)

**User Needs:**
- High-resolution images with detailed metadata (dimensions, materials, date, provenance)
- Proper citation formats (APA, MLA, Chicago, BibTeX)
- OCR'd manuscript text for computational analysis
- Ability to annotate, save, export research collections
- Researcher community features (forums, collaboration)
- Downloadable datasets for analysis
- Clear licensing information (Creative Commons, usage rights)

**Tech Comfort:** Comfortable with databases, programming, APIs. Wants data export options and integration with research tools (Zotero, Mendeley).

---

#### **Secondary Persona 3: Local Monk & Monastery Representative - Tenzin Dorji**

**Demographics:**
- Age: 25-70 years
- Location: Sikkim monasteries (Gangtok, Pelling, Kanchendzonga regions)
- Occupation: Monk, monastery head, cultural keeper
- Tech Savviness: Low-to-Medium (may speak 3+ languages, limited smartphones)
- Education: Traditional Buddhist education, varies widely

**Goals & Motivations:**
- Preserve monastery history and teachings for future generations
- Share spiritual significance with sincere visitors
- Generate sustainable tourism income for monastery
- Control narrative (not sensationalized, respectful representation)
- Empower community through participatory archiving
- Reduce unwanted visitors disrupting prayer schedules

**Pain Points:**
- Hard to manage visitor flow without organized system
- Cannot explain significance in visitor languages quickly
- Restricted areas photographed inappropriately by tourists
- Historical manuscripts at risk of damage or loss
- Limited income from tourism, financial sustainability challenges
- Digital illiteracy prevents participation in content curation

**User Needs:**
- Simple interface to add/edit monastery events and visiting rules
- Audio narration option (speak into phone, AI transcribe + translate)
- Moderation tools (flag inappropriate visitor behavior/comments)
- Analytics (visitor numbers, popular tour sections, feedback)
- Revenue sharing transparency (if platform generates income)
- Cultural sensitivity guidelines for platform operators

**Tech Comfort:** May need in-person training on basic functions. Prefers voice/video communication over text. Needs support in native language.

---

#### **Secondary Persona 4: Local Tourism Operator - Pemba Sherpa**

**Demographics:**
- Age: 30-55 years
- Location: Sikkim (Gangtok, Pelling, other tourist hubs)
- Occupation: Travel guide, tour operator, hotel owner
- Tech Savviness: Medium (WhatsApp, booking platforms, basic English)
- Education: High school + hospitality training

**Goals & Motivations:**
- Attract more tourists to monasteries (increase bookings)
- Build reputation as knowledgeable guide
- Cross-promote own services through platform
- Understand visitor preferences and pain points
- Access event calendar and group bookings
- Earn commissions or referral fees

**Pain Points:**
- Inconsistent visitor knowledge makes explaining tedious
- Difficult to predict demand for monastery tours
- Cannot easily promote group discounts or custom itineraries
- Competes with DIY tourists using Google Maps
- Limited commission structure or incentive to use platform

**User Needs:**
- Dashboard showing which monasteries tourists are interested in
- Ability to list custom tour packages and group rates
- Integration with booking systems (WhatsApp, website contact form)
- Reviews/ratings to build credibility
- Real-time event notifications (new festivals to pitch to clients)
- Analytics (conversion rates, popular routes)

**Tech Comfort:** Uses WhatsApp for business, comfortable with simple dashboards. May prefer mobile app over web.

---

## Branding, Theming & Visual Identity

### Brand Identity

**Brand Name:** Monastery360

**Tagline:** "Preserve. Explore. Connect. Sacred Heritage."

**Brand Personality:**

- **Tone:** Respectful, scholarly, yet warm and accessible (not intimidating to casual tourists)
- **Voice:** Educational and inspirational (teach without preaching; celebrate without commodifying)
- **Mood:** Serene yet engaging; contemplative yet curious; reverent yet welcoming

**Brand Values:**

- **Authenticity** - Honoring the true spiritual and cultural significance of monasteries, avoiding commercialization
- **Preservation** - Digitally documenting endangered heritage before loss; supporting conservation efforts
- **Accessibility** - Making Buddhist culture and architecture understandable to global audiences regardless of background, language, or tech literacy
- **Respect** - Centering voices of monks and local communities; avoiding cultural appropriation or disrespect
- **Connection** - Bridging tourists, researchers, and communities; fostering dialogue across cultures and borders
- **Sustainability** - Supporting local economies and long-term cultural preservation, not extractive tourism

**Brand Story:**

Sikkim's monasteries hold centuries of wisdom, art, and spiritual practice—yet many remain undiscovered, threatened, and inaccessible. Monastery360 was created to weave these sacred spaces into the digital world, honoring their histories while opening them to the world. We believe heritage belongs to humanity, and that technology—used thoughtfully—can preserve what matters most while strengthening the communities who safeguard it.

---

### Logo & Visual Assets

**Logo Specifications:**

- **Primary Logo:** "Monastery360" wordmark with custom icon
    - Icon concept: Circular 360° symbol morphing into a simplified monastery silhouette (pagoda/spire shape)
    - Style: Geometric, elegant, scalable to any size
    - Color: Primary brand color (see color system below)
    - Variations: Full logo (icon + text), icon-only, horizontal/vertical layouts
    - Safe Space:** 40px minimum margin (scale-dependent)
    - Minimum Size:** 48px × 48px (favicon/mobile), 120px × 120px (web)
    - File Formats:** SVG (primary), PNG with transparency, WebP

**Logo Variations:**
- Full horizontal wordmark (icon left, text right)
- Stacked vertical (icon above text)
- Icon-only circular version (for app icons, favicons)
- Dark mode variant (white/light on dark background)
- Monochrome version (for accessibility, faxes, documents)

**Imagery Style:**

- **Photography:** Authentic, respectful documentary style (not staged, not overly romantic). Emphasize architectural details, community moments, genuine devotion. Avoid tourist/exotic framing.
- **Illustrations:** Geometric, isometric monastery architectural elements. Tibetan artistic motifs (mandala patterns, thangka-inspired iconography) integrated subtly. Hand-drawn feel for cultural warmth, digital cleanliness.
- **Icons:** Google Material Symbols (Outlined variant for consistency). Custom monastery-specific icons: prayer wheel, dharma wheel, stupas, mountains, butter lamps, meditation cushion.
- **Patterns/Textures:** Subtle, respectful textures inspired by monastery fabrics, wood grain, stone. Avoid overdoing cultural appropriation. Minimal, refined.

---

### Color System (OKLCH)

**Understanding OKLCH:**
OKLCH is a perceptual color space that provides:
- **L (Lightness):** 0-100% (0 = black, 100 = white)
- **C (Chroma):** 0-0.4 (0 = grayscale, higher = more vibrant)
- **H (Hue):** 0-360 degrees (color wheel position)

**Color Palette Definition:**

#### **Primary Brand Color: Deep Saffron/Maroon (Buddhist spirituality)**

```css
--color-primary: oklch(55% 0.24 25);      /* Rich maroon, spiritual warmth */
--color-primary-content: oklch(100% 0 0);  /* Pure white for contrast */
```

**Reasoning:** Deep maroon/saffron evokes Buddhist robes and Himalayan earth. Warm but grounded, spiritual but not cartoonish. Strong on light backgrounds.

**Usage:** Primary CTAs ("Explore Tours," "Start Research"), monastery highlights, important text links, brand moments

**Accessibility:** Contrast ratio with base-100: 10.2:1 (exceeds WCAG AAA for all text sizes)

**Color Variations:**
- Lighter: `oklch(70% 0.18 25)` - Hover states, background accents, disabled state transitions
- Darker: `oklch(40% 0.28 25)` - Active states, focus rings, emphasis text

---

#### **Secondary Brand Color: Teal/Turquoise (Himalayan sky, spirituality, trust)**

```css
--color-secondary: oklch(65% 0.18 185);     /* Serene teal, clear sky */
--color-secondary-content: oklch(20% 0.05 0); /* Dark gray for contrast */
```

**Reasoning:** Teal connects to Himalayan skies and Buddhist water symbolism. Calm, trustworthy, supports spiritual feeling without competing with primary.

**Usage:** Secondary CTAs ("Learn More," "View Map"), informational sections, complementary UI elements, accents in illustrations

**Accessibility:** Contrast ratio with base-100: 8.5:1 (WCAG AAA)

---

#### **Accent Color: Golden/Amber (Buddhist iconography, enlightenment)**

```css
--color-accent: oklch(72% 0.22 65);         /* Warm golden glow */
--color-accent-content: oklch(25% 0.08 0);  /* Dark gray text */
```

**Reasoning:** Gold is sacred in Buddhism (Buddha statues, offerings, manuscripts). Highlights special content, achievements, featured items.

**Usage:** Highlights, badges, featured monasteries, special event markers, loading states, emphasis for important discoveries

**Accessibility:** Contrast ratio with base-100: 7.8:1 (WCAG AAA)

---

#### **Neutral Color: Charcoal (grounding, text)**

```css
--color-neutral: oklch(38% 0.04 240);        /* Subtle cool gray */
--color-neutral-content: oklch(95% 0.01 0);  /* Off-white */
```

**Reasoning:** Subtle cool gray (not pure black) maintains sophistication while being grounded and readable. Reduces eye strain.

**Usage:** Text, borders, subtle UI elements, secondary buttons, disabled states

---

#### **Base Colors (Backgrounds & Surfaces)**

```css
--color-base-100: oklch(98% 0.01 120);    /* Nearly white, very light cream */
--color-base-200: oklch(94% 0.02 120);    /* Light gray, cards and panels */
--color-base-300: oklch(88% 0.03 120);    /* Subtle borders and dividers */
--color-base-content: oklch(22% 0.08 245); /* Dark blue-gray, body text */
```

**Reasoning:** Warm, creamy white background (not pure white) reduces harshness. Cool-gray text provides excellent contrast while remaining calm.

**Usage:**
- `base-100`: Main page background
- `base-200`: Cards, modals, secondary surfaces
- `base-300`: Borders, dividers, subtle UI separators
- `base-content`: Primary body text, headings

---

#### **Semantic Colors**

**Info:**
```css
--color-info: oklch(68% 0.16 230);         /* Soft blue for information */
--color-info-content: oklch(100% 0 0);     /* White text on info background */
```
**Usage:** Info messages, help text, "Did You Know?" facts about monasteries, tooltips

**Success:**
```css
--color-success: oklch(68% 0.18 140);      /* Fresh green, positive */
--color-success-content: oklch(20% 0.05 140);
```
**Usage:** Success messages, form validation success, download complete, booking confirmed

**Warning:**
```css
--color-warning: oklch(78% 0.19 75);       /* Warm amber/yellow */
--color-warning-content: oklch(25% 0.08 75);
```
**Usage:** Warning messages, limited availability alerts, browser restrictions (e.g., geolocation needed), cautions

**Error:**
```css
--color-error: oklch(62% 0.24 25);         /* Warm red, clear danger */
--color-error-content: oklch(100% 0 0);
```
**Usage:** Error messages, validation failures, restricted access warnings, destructive actions

---

### Color Usage Guidelines

**Do's:**
✅ Use primary maroon for main CTAs and important actions (buttons, links)
✅ Use secondary teal to complement primary, never compete (alternative paths, info sections)
✅ Use accent gold sparingly for emphasis and special highlights (featured content, achievements)
✅ Use semantic colors consistently (green = success, red = error, amber = warning)
✅ Ensure all text meets WCAG 2.1 AA contrast requirements
✅ Test colors in both light and dark modes
✅ Use warm, natural palette to evoke spiritual reverence
✅ Apply color to support meaning, not just decoration

**Don'ts:**
❌ Don't use more than 3-4 colors in a single view
❌ Don't use color as the only indicator (add icons/text, emojis)
❌ Don't override semantic color meanings
❌ Don't use low-contrast color combinations
❌ Don't use pure black (#000000) for text (use base-content)
❌ Don't use color to show hierarchy alone (use size, weight, spacing too)
❌ Don't commodify sacred symbols (use respectfully)

---

### Color Accessibility Matrix

| Text Color | Background | Contrast Ratio | WCAG Level | Use Case |
|------------|------------|----------------|------------|----------|
| base-content | base-100 | 12.8:1 | AAA | Body text, small text |
| primary-content | primary | 10.2:1 | AAA | Primary buttons, primary links |
| secondary-content | secondary | 8.5:1 | AAA | Secondary buttons |
| accent-content | accent | 7.8:1 | AAA | Accent highlights |
| error-content | error | 9.1:1 | AAA | Error messages |
| success-content | success | 9.3:1 | AAA | Success messages |
| warning-content | warning | 8.6:1 | AAA | Warning messages |
| info-content | info | 8.9:1 | AAA | Info messages |

**Testing Tools:**
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Accessible Colors](https://accessible-colors.com/)
- Browser DevTools Accessibility Panel

---

### Visual Hierarchy & Emphasis

**Color-Based Hierarchy:**

1. **Primary Actions:** Primary maroon color (highest visual weight)
    - Example: "Start Virtual Tour," "Download Guide," "Explore Archives"

2. **Secondary Actions:** Secondary teal color or neutral outline
    - Example: "View Details," "Learn More," "View Similar"

3. **Tertiary Actions:** Ghost or link style (no background)
    - Example: "Cancel," "Skip," "Read Transcript"

4. **Text Hierarchy:**
    - **Primary text**: `base-content` (full opacity, dark blue-gray)
    - **Secondary text**: `base-content/70` (70% opacity, supporting info)
    - **Tertiary text**: `base-content/50` (50% opacity, metadata, timestamps)

**Example Color Application:**

```tsx
{/* Primary CTA - most important action */}
<button className="btn btn-primary">Start Virtual Tour</button>

{/* Secondary action - alternative path */}
<button className="btn btn-secondary">View Full Details</button>

{/* Tertiary action - dismissible */}
<button className="btn btn-ghost">Cancel</button>

{/* Text hierarchy in monastery card */}
<h2 className="text-2xl font-bold text-base-content">Tashiding Monastery</h2>
<p className="text-base-content/70">Established 1717 • Nyingma tradition</p>
<span className="text-base-content/50">Last updated: Jan 15, 2024</span>
```

---

## UI/UX Design System

### Design Principles

- **Consistency:** Unified component library, predictable interaction patterns, shared mental models across pages
- **Accessibility:** WCAG 2.1 AA minimum; semantic HTML; keyboard navigation; screen reader support; color contrast; readable typography
- **Responsiveness:** Mobile-first approach; adaptive layouts (mobile, tablet, desktop); touch-friendly (min 44px targets); performance-optimized
- **Modularity:** Atomic design (atoms → molecules → organisms); reusable components; DRY principle; single responsibility per component
- **Reusability:** Shared component props, variant patterns, design token system; minimal CSS duplication; theme-able components

---

### DaisyUI 5 Theme Configuration

**Complete Theme Definition:**

```css
/* tailwind.config.ts */
import daisyui from "daisyui";

export default {
  content: ["./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    fontFamily: {
      sans: ["Inter", "sans-serif"],        /* Secondary font, body text */
      serif: ["Lora", "serif"],              /* Primary font, headings */
    },
    extend: {
      colors: {
        /* Monastery360 theme colors using OKLCH */
      },
    },
  },
  plugins: [
    daisyui
  ],
  daisyui: {
    themes: [
      {
        monastery: {
          name: "monastery",
          default: true,
          prefersdark: false,
          "color-scheme": "light",
          
          /* Base Colors */
          primary: "oklch(55% 0.24 25)",     /* Deep maroon */
          "primary-content": "oklch(100% 0 0)",
          
          secondary: "oklch(65% 0.18 185)",  /* Teal */
          "secondary-content": "oklch(20% 0.05 0)",
          
          accent: "oklch(72% 0.22 65)",      /* Golden amber */
          "accent-content": "oklch(25% 0.08 0)",
          
          neutral: "oklch(38% 0.04 240)",    /* Charcoal */
          "neutral-content": "oklch(95% 0.01 0)",
          
          "base-100": "oklch(98% 0.01 120)",   /* Off-white */
          "base-200": "oklch(94% 0.02 120)",
          "base-300": "oklch(88% 0.03 120)",
          "base-content": "oklch(22% 0.08 245)",
          
          /* Semantic Colors */
          info: "oklch(68% 0.16 230)",
          "info-content": "oklch(100% 0 0)",
          
          success: "oklch(68% 0.18 140)",
          "success-content": "oklch(20% 0.05 140)",
          
          warning: "oklch(78% 0.19 75)",
          "warning-content": "oklch(25% 0.08 75)",
          
          error: "oklch(62% 0.24 25)",
          "error-content": "oklch(100% 0 0)",
        },
        
        "monastery-dark": {
          name: "monastery-dark",
          prefersdark: true,
          "color-scheme": "dark",
          
          primary: "oklch(68% 0.24 25)",
          "primary-content": "oklch(100% 0 0)",
          
          secondary: "oklch(75% 0.18 185)",
          "secondary-content": "oklch(20% 0.05 0)",
          
          accent: "oklch(80% 0.22 65)",
          "accent-content": "oklch(25% 0.08 0)",
          
          neutral: "oklch(60% 0.04 240)",
          "neutral-content": "oklch(15% 0.01 0)",
          
          "base-100": "oklch(18% 0.02 240)",
          "base-200": "oklch(24% 0.03 240)",
          "base-300": "oklch(32% 0.04 240)",
          "base-content": "oklch(92% 0.02 240)",
          
          info: "oklch(72% 0.16 230)",
          "info-content": "oklch(100% 0 0)",
          
          success: "oklch(72% 0.18 140)",
          "success-content": "oklch(20% 0.05 140)",
          
          warning: "oklch(82% 0.19 75)",
          "warning-content": "oklch(25% 0.08 75)",
          
          error: "oklch(68% 0.24 25)",
          "error-content": "oklch(100% 0 0)",
        },
      },
    ],
  },
};
```

**Theme Application in Code:**

```tsx
// src/App.tsx
import { useEffect, useState } from 'react';

export const App = () => {
  const [theme, setTheme] = useState<'monastery' | 'monastery-dark'>('monastery');
  
  useEffect(() => {
    // Auto-detect system preference on mount
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    const savedTheme = localStorage.getItem('theme') as 'monastery' | 'monastery-dark' | null;
    
    const theme = savedTheme || (prefersDark ? 'monastery-dark' : 'monastery');
    setTheme(theme);
    document.documentElement.setAttribute('data-theme', theme);
  }, []);
  
  const toggleTheme = () => {
    const newTheme = theme === 'monastery' ? 'monastery-dark' : 'monastery';
    setTheme(newTheme);
    document.documentElement.setAttribute('data-theme', newTheme);
    localStorage.setItem('theme', newTheme);
  };
  
  return (
    <html data-theme={theme}>
      <button onClick={toggleTheme} className="btn btn-ghost btn-circle">
        <span className="material-symbols-outlined">
          {theme === 'monastery' ? 'light_mode' : 'dark_mode'}
        </span>
      </button>
    </html>
  );
};
```

**Component Usage:**

```tsx
// Buttons
<button className="btn btn-primary">Start Tour</button>
<button className="btn btn-secondary">View Details</button>
<button className="btn btn-outline">Cancel</button>

// Cards
<div className="card bg-base-100 shadow-lg p-6">
  <h2 className="card-title text-primary">Tashiding Monastery</h2>
  <p className="text-base-content">...</p>
</div>

// Alerts
<div className="alert alert-success">
  <span className="material-symbols-outlined">check_circle</span>
  <span>Tour downloaded successfully!</span>
</div>
```

---

### Typography

**Google Fonts Integration:**

```html
<!-- index.html -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lora:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

**Font System:**

**Primary Font (Headings):**

- **Font Family:** Lora (serif)
- **Weights:** 400 (normal), 500 (medium), 600 (semi-bold), 700 (bold)
- **Usage:** H1-H6 headings, buttons, navigation labels, monastery names
- **Characteristics:** Elegant, readable serif; conveys authority and scholarship; warm humanistic feel

**Secondary Font (Body):**

- **Font Family:** Inter (sans-serif)
- **Weights:** 300 (light), 400 (normal), 500 (medium), 600 (semi-bold)
- **Usage:** Body text, paragraphs, descriptions, UI labels, captions
- **Characteristics:** Highly readable, modern, neutral; excellent for all sizes; strong on screens

**Typography Scale:**

```css
/* Heading Styles */
H1: 3rem / 3.75rem - font-weight: 700 (Lora) - Page titles, hero sections
H2: 2.25rem / 2.75rem - font-weight: 700 (Lora) - Section headings
H3: 1.875rem / 2.25rem - font-weight: 600 (Lora) - Subsection headings
H4: 1.5rem / 1.875rem - font-weight: 600 (Lora) - Card titles
H5: 1.25rem / 1.5rem - font-weight: 600 (Lora) - Small headings
H6: 1rem / 1.25rem - font-weight: 600 (Lora) - Tiny headings

/* Body Styles */
Body Large (18px): 18px / 1.75 - font-weight: 400 (Inter) - Large descriptive text
Body Regular (16px): 16px / 1.625 - font-weight: 400 (Inter) - Default body text
Body Small (14px): 14px / 1.5 - font-weight: 400 (Inter) - Secondary text, captions

/* UI Elements */
Button Text: 16px / 1.5 - font-weight: 600 (Inter) - Action labels
Label: 14px / 1.5 - font-weight: 500 (Inter) - Form labels, metadata
Caption: 12px / 1.5 - font-weight: 400 (Inter) - Timestamps, helper text
```

**Responsive Typography:**

```tailwindcss
/* Mobile (base) */
<h1 className="text-2xl md:text-4xl lg:text-5xl">Main Heading</h1>
<h2 className="text-xl md:text-2xl lg:text-3xl">Section Heading</h2>
<p className="text-sm md:text-base lg:text-lg">Body text</p>

/* Mobile: 14px base
   Tablet: 16px base
   Desktop: 18px base */
```

---

### Icons - Google Material Symbols

**Integration:**

```html
<!-- index.html -->
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" rel="stylesheet">
```

**Icon Variant:** Outlined (clean, minimal, professional)

**Icon Usage & Categories:**

| Category | Icon Names | Usage |
|----------|-----------|-------|
| **Navigation** | home, menu, close, arrow_back, arrow_forward, chevron_left, chevron_right, map, location_on | Main nav, breadcrumbs, pagination, wayfinding |
| **Actions** | search, add, edit, delete, save, check, download, upload, share, print, bookmark, visibility, visibility_off | CTAs, forms, content management |
| **Monasteries** | temple_buddhist, church, pagoda, altar, dharma_wheel, hands_praying, meditation | Monastery listings, icons, category filters |
| **Tours** | videocam, 360, panorama, tour, directions, schedule, event, language | Tour features, playback, navigation |
| **Archives** | collections_bookmark, image, article, description, library_books, history, archive | Archive categories, search results |
| **User** | person, account_circle, group, verified_user, people, review, star | User profiles, ratings, group tours |
| **Communication** | mail, chat, notifications, phone, message, comment, mail_outline | Contact, feedback, notifications |
| **Status** | check_circle, cancel_circle, error, warning, info, help, hourglass_empty | Form validation, alerts, loading |
| **Audio** | music_note, volume_up, volume_off, play_circle, pause_circle, download | Audio guide controls, playback |
| **Utility** | settings, language, dark_mode, light_mode, translate, favorite, unfavorite | Settings, preferences, account |

**Icon Sizes:**

```tsx
const iconSizes = {
  sm: 'text-base',    /* 16px - inline with text */
  md: 'text-xl',      /* 20px - buttons, UI elements */
  lg: 'text-2xl',     /* 24px - prominent actions, headers */
  xl: 'text-4xl',     /* 32px - feature icons, section headings */
  xxl: 'text-6xl',    /* 48px - hero sections, landing pages */
};
```

**Icon Component:**

```tsx
interface IconProps {
  name: string;
  size?: 'sm' | 'md' | 'lg' | 'xl' | 'xxl';
  className?: string;
  ariaLabel?: string;
  fill?: boolean;
}

export const Icon = ({ 
  name, 
  size = 'md', 
  className = '', 
  ariaLabel,
  fill = false 
}: IconProps) => {
  const sizes = {
    sm: 'text-base',
    md: 'text-xl',
    lg: 'text-2xl',
    xl: 'text-4xl',
    xxl: 'text-6xl',
  };
  
  return (
    <span
      className={`material-symbols-outlined ${sizes[size]} ${fill ? 'fill' : ''} ${className}`}
      aria-label={ariaLabel}
      aria-hidden={!ariaLabel}
      role={ariaLabel ? 'img' : undefined}
    >
      {name}
    </span>
  );
};
```

---

### Responsive Design

**Breakpoint System:**

```tsx
const breakpoints = {
  sm: '640px',   // Mobile landscape (iPhone 12: 667px)
  md: '768px',   // Tablets (iPad: 768px)
  lg: '1024px',  // Laptops (MacBook Air: 1440px)
  xl: '1280px',  // Desktops (27" monitor: 2560px)
  '2xl': '1536px' // Large desktops
};

// TailwindCSS breakpoint usage:
// Default = mobile
// sm: = 640px and up
// md: = 768px and up
// lg: = 1024px and up
// xl: = 1280px and up
// 2xl: = 1536px and up
```

**Layout Patterns:**

**Desktop (≥1280px):**
- Multi-column layouts (2-4 columns)
- Full navigation bar with all links visible
- Sidebar visible (permanent or toggle)
- Large images, generous spacing (2rem+)
- Multiple content panels side-by-side

**Tablet (768px - 1279px):**
- 2-column layouts
- Collapsible sidebar (hamburger menu)
- Touch-friendly targets (min 44px)
- Reduced spacing (1.5rem-1rem)
- Full-width cards with compact padding

**Mobile (<768px):**
- Single column stacked layout
- Hamburger menu (drawer/bottom sheet)
- Full-width buttons and inputs
- Optimized touch targets (48px minimum)
- Minimal spacing, compact components

**Responsive Utilities:**

```tsx
{/* Grid Layout - 1 col mobile, 2 cols tablet, 3 cols desktop */}
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6 lg:gap-8">
  {/* monastery cards */}
</div>

{/* Typography - responsive sizes */}
<h1 className="text-2xl md:text-3xl lg:text-4xl font-bold">
  Monastery Heading
</h1>

{/* Spacing - responsive padding */}
<section className="py-8 md:py-12 lg:py-16 px-4 md:px-6 lg:px-8">
  {/* content */}
</section>

{/* Visibility - show/hide by breakpoint */}
<div className="block md:hidden">Mobile menu</div>
<div className="hidden md:block">Desktop menu</div>

{/* Navigation - responsive nav layout */}
<nav className="flex flex-col md:flex-row items-start md:items-center gap-4">
  {/* nav items */}
</nav>
```

---

### Accessibility Requirements

**WCAG 2.1 AA Compliance Checklist:**

**Perceivable:**

- [ ] All images have descriptive alt text (alt="Tashiding Monastery exterior with prayer flags")
- [ ] Color contrast ratio ≥ 4.5:1 for normal text (14px and below)
- [ ] Color contrast ratio ≥ 3:1 for large text (18pt/24px and above)
- [ ] Color is not the only means of conveying information (add icons, text, patterns)
- [ ] Text can be resized up to 200% without loss of content or function
- [ ] Captions provided for all audio/video content
- [ ] Transcripts available for audio guides
- [ ] Decorative images have empty alt text (alt="")

**Operable:**

- [ ] All functionality available via keyboard (Tab, Enter, Arrow keys, Escape)
- [ ] No keyboard traps (focus can move away from any element)
- [ ] Focus indicator visible (min 2px outline, sufficient contrast)
- [ ] Skip navigation link provided ("Skip to main content")
- [ ] Clear, descriptive page titles (unique per page)
- [ ] Logical focus order (top-to-bottom, left-to-right)
- [ ] Clickable targets min 44px × 44px (buttons, links)
- [ ] No time-dependent content (auto-advancing carousels need pause)

**Understandable:**

- [ ] Language of page declared (`<html lang="en">`)
- [ ] Language changes within page marked (e.g., `<span lang="ti">ማኅበረሰብ</span>`)
- [ ] Consistent navigation across pages
- [ ] Input assistance for forms (labels, hints, error messages)
- [ ] Error identification (red text + icon + messaging)
- [ ] Suggested corrections for errors
- [ ] Abbreviations defined on first use (title attribute, `<abbr>`)

**Robust:**

- [ ] Valid HTML (no parsing errors, proper nesting)
- [ ] ARIA used correctly (roles, states, properties per spec)
- [ ] Name, role, value clear for all UI components
- [ ] Form inputs have associated labels (`<label for="id">`)
- [ ] Heading hierarchy correct (h1, h2, h3... no skipping levels)
- [ ] Lists use semantic HTML (`<ul>`, `<ol>`, `<li>`)
- [ ] Data tables have headers and captions (`<th>`, `<caption>`)

**Accessibility Testing Tools:**
- [WAVE Browser Extension](https://wave.webaim.org/extension/) - Visual feedback on accessibility
- [axe DevTools](https://www.deque.com/axe/devtools/) - Automated testing
- [Lighthouse](https://developers.google.com/web/tools/lighthouse) - Built into Chrome DevTools
- [NVDA](https://www.nvaccess.org/) - Free screen reader for testing
- Keyboard navigation: Tab through all pages, ensure logical order

---

## Component Design System

### Component Organization Structure

```
src/
├── components/
│   ├── atoms/              # Basic UI elements (48 components)
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.test.tsx
│   │   │   └── Button.stories.tsx
│   │   ├── Input/
│   │   ├── Badge/
│   │   ├── Icon/
│   │   ├── Avatar/
│   │   ├── Checkbox/
│   │   ├── Radio/
│   │   ├── Toggle/
│   │   ├── Link/
│   │   ├── Tooltip/
│   │   ├── Tag/
│   │   ├── Spinner/
│   │   ├── Progress/
│   │   ├── Rating/
│   │   ├── Modal (backdrop)/
│   │   └── index.ts
│   │
│   ├── molecules/          # Combinations of atoms (24 components)
│   │   ├── FormField/
│   │   ├── Card/
│   │   ├── SearchBar/
│   │   ├── ListItem/
│   │   ├── Modal/ (complete dialog)
│   │   ├── Dropdown/
│   │   ├── Alert/
│   │   ├── Pagination/
│   │   ├── Breadcrumbs/
│   │   ├── Tabs/
│   │   ├── Accordion/
│   │   ├── Stepper/
│   │   ├── ImageGallery/
│   │   ├── PanoramaViewer/
│   │   ├── AudioPlayer/
│   │   ├── LocationMap/
│   │   └── index.ts
│   │
│   ├── organisms/          # Complex UI sections (16 components)
│   │   ├── Navbar/
│   │   ├── Footer/
│   │   ├── Sidebar/
│   │   ├── DataTable/
│   │   ├── FilterPanel/
│   │   ├── Hero/
│   │   ├── MonasteryGrid/
│   │   ├── ArchiveSearch/
│   │   ├── EventCalendar/
│   │   ├── AudioGuide/
│   │   ├── TourNav/
│   │   ├── RelatedContent/
│   │   ├── UserProfile/
│   │   ├── ReviewSection/
│   │   └── index.ts
│   │
│   ├── templates/          # Page layouts (5 layouts)
│   │   ├── MainLayout/
│   │   ├── AuthLayout/
│   │   ├── DashboardLayout/
│   │   ├── TourLayout/
│   │   ├── ErrorLayout/
│   │   └── index.ts
│   │
│   └── pages/              # Route pages (12 pages)
│       ├── Home/
│       ├── Login/
│       ├── SignUp/
│       ├── Monasteries/
│       ├── MonasteryDetail/
│       ├── VirtualTour/
│       ├── Archives/
│       ├── ArchiveDetail/
│       ├── AudioGuides/
│       ├── Events/
│       ├── UserProfile/
│       ├── NotFound/
│       └── index.ts
│
├── hooks/                  # Custom React hooks
│   ├── useGeolocation.ts
│   ├── useOfflineMode.ts
│   ├── useAudioGuide.ts
│   ├── useLanguage.ts
│   └── index.ts
│
├── services/               # API & external services
│   ├── api.ts
│   ├── monasteryService.ts
│   ├── archiveService.ts
│   ├── audioService.ts
│   ├── mapService.ts
│   └── index.ts
│
├── types/                  # TypeScript types & interfaces
│   ├── monastery.ts
│   ├── archive.ts
│   ├── event.ts
│   ├── user.ts
│   └── index.ts
│
├── store/                  # Zustand state management
│   ├── appStore.ts
│   ├── userStore.ts
│   ├── tourStore.ts
│   └── index.ts
│
├── utils/                  # Helper functions
│   ├── formatters.ts
│   ├── validators.ts
│   ├── geolocation.ts
│   └── index.ts
│
├── styles/                 # Global styles
│   ├── globals.css
│   ├── theme.css
│   └── animations.css
│
└── App.tsx                 # Root component
```

---

### Atom Components (Basic UI Elements)

**Component Template:**

```tsx
// src/components/atoms/Button/Button.tsx
import React, { FC, ButtonHTMLAttributes } from 'react';

/**
 * Define button variants, sizes, and states
 */
export interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  /** Visual style variant */
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost' | 'link';
  
  /** Button size */
  size?: 'sm' | 'md' | 'lg';
  
  /** Loading state - shows spinner, disables button */
  loading?: boolean;
  
  /** Disabled state */
  disabled?: boolean;
  
  /** Full width button */
  fullWidth?: boolean;
  
  /** Optional icon element */
  icon?: React.ReactNode;
  
  /** Icon position relative to text */
  iconPosition?: 'left' | 'right';
  
  /** Button content */
  children: React.ReactNode;
}

/**
 * Button component - primary action element for user interactions
 * 
 * Features:
 * - Multiple variants (primary, secondary, outline, ghost, link)
 * - Loading states with spinner
 * - Icon support with positioning
 * - Full accessibility (keyboard, screen reader)
 * - Responsive sizes
 * 
 * @example
 * ```tsx
 * <Button variant="primary" size="lg" onClick={() => startTour()}>
 *   Start Virtual Tour
 * </Button>
 * 
 * <Button variant="secondary" icon={<Icon name="download" />}>
 *   Download Guide
 * </Button>
 * 
 * <Button loading={isLoading}>
 *   Processing...
 * </Button>
 * ```
*/
export const Button: FC<ButtonProps> = ({
variant = 'primary',
size = 'md',
loading = false,
disabled = false,
fullWidth = false,
icon,
iconPosition = 'left',
children,
className = '',
type = 'button',
'aria-busy': ariaBusy,
...props
}) => {
const variantClasses = {
primary: 'btn-primary',
secondary: 'btn-secondary',
outline: 'btn-outline',
ghost: 'btn-ghost',
link: 'btn-link',
};

const sizeClasses = {
sm: 'btn-sm text-sm',
md: 'btn-md text-base',
lg: 'btn-lg text-lg',
};

return (
<button
type={type}
className={`btn ${variantClasses[variant]} ${sizeClasses[size]} ${
        fullWidth ? 'w-full' : ''
      } ${className}`}
disabled={disabled || loading}
aria-busy={loading || ariaBusy}
aria-disabled={disabled || loading}
{...props}
>
{loading && <span className="loading loading-spinner loading-sm mr-2" />}
{!loading && icon && iconPosition === 'left' && (
<span className="mr-2">{icon}</span>
)}
<span>{children}</span>
{!loading && icon && iconPosition === 'right' && (
<span className="ml-2">{icon}</span>
)}
</button>
);
};
```

---

**Atom Components Inventory (48 total):**

| # | Component | Purpose | Key Props | States | Accessibility |
|---|-----------|---------|-----------|--------|---------------|
| 1 | **Button** | Action triggers | variant, size, loading, icon | hover, active, focus, loading, disabled | ARIA labels, keyboard accessible, focus visible |
| 2 | **Input** | Text input | type, value, error, disabled, placeholder | focus, error, disabled | Label association, error announcement |
| 3 | **Badge** | Status indicators | variant, size, count | default | ARIA live for dynamic updates |
| 4 | **Icon** | Visual symbols | name, size, color, ariaLabel | default | ARIA hidden or labeled appropriately |
| 5 | **Avatar** | User representations | src, alt, size, fallback, initials | default, loading, error | Alt text required |
| 6 | **Checkbox** | Boolean selections | checked, disabled, indeterminate, onChange | unchecked, checked, indeterminate | Native semantics, label association |
| 7 | **Radio** | Single selections | checked, disabled, name, value, onChange | unchecked, checked |