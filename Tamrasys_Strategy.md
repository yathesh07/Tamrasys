# Tamrasys Website Redesign — Strategy Doc (Phases 1–6)

## 1. Business Snapshot
Cross-border training/talent/tech partner (MY + India + UK). 16 HRD Corp-claimable courses across AI, Python, Leadership, Cloud/IT. Also: staff augmentation, cloud consulting, AI automation, broadcast/OTT. 10+ years, MSC Status, HRD Corp, MOF, ePerolehan registered.

**Primary goal:** qualified leads via WhatsApp enquiry.
**Success metrics:** WhatsApp click-through rate per course card, catalogue → enquiry conversion, time-to-first-CTA, organic search traffic for "HRD Corp claimable [course] Malaysia" terms.

## 2. Market & Competitor Landscape
3,700+ HRD Corp registered providers in Malaysia (source: hrdcorp.gov.my/training-providers). Notable direct competitors: Comfori, Talent Pro, Knowledge Hub Asia, AIGC Malaysia, Oxydata, AITraining2U, Pertama Partners, Edstellar.

**Gaps observed in competitor sites:**
- Most bury "HRD Corp Claimable" in a badge, not in body copy — Tamrasys brief explicitly requires it stated in prose, which is a differentiation opportunity for SEO + trust.
- Few competitors show cross-border delivery bench (MY + India + UK) — a real differentiator to foreground.
- Most catalogues are flat lists, not grouped by category with consistent badges — Tamrasys's 4-category grouping is clearer.
- Compliance signals (MOF, ePerolehan, MSC) are rarely bundled visually — Tamrasys's compliance ribbon is a trust-building edge for GLC procurement buyers.

**Sources:** [HRD Corp Training Providers](https://hrdcorp.gov.my/training-providers), [Corporate Training Malaysia](https://corporatetrainingmalaysia.com/), [Edstellar](https://www.edstellar.com/blog/corporate-training-companies-malaysia)

## 3. Personas
| Persona | Cares About | Decision Trigger | Objection |
|---|---|---|---|
| HR Manager / L&D | HRD Corp claimability, certification | Needs proof of claimability + certificate sample | "Is this really 100% claimable?" |
| IT Head | Cloud/Cybersecurity/Azure content depth, staff aug bench | Technical curriculum credibility | "Do trainers have real cloud experience?" |
| GLC Procurement Officer | MOF/ePerolehan docs, formal quotation | Compliance paperwork readiness | "Can you issue a formal quote fast?" |

**Conversion journey:** Land on hero → scan trust bar/compliance ribbon → find course in catalogue → check badges → WhatsApp enquire (pre-filled message) → receive quote/HRD Corp claim guidance.

## 4. Product Strategy
**Value prop:** "Malaysia's cross-border HRD Corp training partner — claim it back, upskill your team, in-house or public intake."
**Functional requirements:** WhatsApp deep-link CTAs (course-specific prefilled text) in nav/hero/cards/banner/floating button; email CTA; 16-course catalogue grouped by category; compliance ribbon site-wide; footer with 3 offices.
**Non-functional requirements:** mobile-first (majority of MY corporate buyers browse on mobile first before desktop follow-up), fast load (no heavy stock imagery), WCAG AA contrast on dark navy background, semantic HTML for SEO.

## 5. Information Architecture
```
/ (Homepage: Hero, Trust Bar, Catalogue, Services+Why, CTA+Footer)
/training/ai
/training/python
/training/leadership
/training/cloud-it
/services (staff augmentation, cloud consulting, AI automation, broadcast/OTT)
/about
/contact
```
For this build: single-page homepage per brief (5 sections), course category anchors (#ai, #python, #leadership, #cloud) in nav — full sub-pages are a Phase 2 expansion, not required for MVP homepage.

## 6. Content & CTA Strategy
- Every training section states "HRD Corp Claimable" in sentence copy, not just badge.
- WhatsApp CTA text pattern: `https://wa.me/60166636748?text=Hi%20Tamrasys%2C%20I%27m%20interested%20in%20[Course%20Name]`
- Tone: plain, confident, active voice, Malaysian corporate context.
- SEO targets: "HRD Corp claimable [course] Malaysia", "MSC Status training provider Kuala Lumpur", "staff augmentation Malaysia semiconductor".
