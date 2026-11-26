# Escaloterapia — Prospect Context File

**Prepared for:** Pinnacle Life Group (Alexander Denten)
**Research date:** Nov 21, 2026
**Status:** Outreach message drafted (WhatsApp); prospect logged in Zoho CRM; next step = book 15-min call

---

## 1. Prospect snapshot

| Item | Detail |
|---|---|
| Brand | Escaloterapia — https://escaloterapia.com |
| Legal entity | Corporación Diablo Mudo E.I.R.L. ("CDM"), named in the site's legal notice |
| Business type | Rock-climbing school and mountain guiding (not a therapy practice, despite the name) |
| Location | Huaraz, Áncash, Peru (Cordillera Blanca); most trips start at Los Olivos crag |
| WhatsApp / phone | +51 942 074 268 (wa.link/0axnl9) |
| Social | Instagram @escaloterapia · TikTok @escaloterapia.com · Facebook icon is broken (links to facebook.com) |
| Sister site | diablomudo.com (not reviewed) |
| Site since | 2020 (footer still says © 2020); very actively edited (12+ pages updated Nov 2026) |
| Booking model | WhatsApp only; payment details sent on request; no online payment |

### Products and pricing (from the site)
- **Fin de Semana de Autonomía (2-day course):** USD 95 per person (minimum 2, maximum 6), Los Olivos, 08:00–16:00
- **La Trilogía de los Elementos (3 days / 2 nights, rock + Nevado Vallunaraju 5,686 m):** USD 460 per person (minimum 2, maximum 3)
- Other courses: Experiencia Vertical (1 day), Adrenalina en la Gran Pared, Roca & Hielo (2 days), Edición Expedicionaria (3 days), Nevado Mateo combo, Antacocha 180 m
- Remote courses: Primeros Auxilios, Lectura de Vías, Polipastos
- Workshops: rapel, autorescate, maniobras, nudos, reuniones, aseguramiento, polipastos
- Gear rental: S/5–100 per day (e.g., helmet S/12, harness S/15, rope S/50, climbing shoes S/20, drill S/100)
- **Exclusions listed on trip pages:** entry tickets, climbing shoes, food, **travel insurance ("seguro de viaje")**

### Competitors selling the same trips
- Expedia / Lokalee: Quechua Tours 3-day Los Olivos course (English option, free cancellation, instant booking)
- Explore-Share: Los Olivos/Monterrey day USD 55; Hatun Machay 3 days USD 220
- Civitatis, TourHQ: Hatun Machay trips
- Takeaway: competitors win foreign tourists with English pages, instant booking and online payment.

### Brand-search problem
Googling "escaloterapia" does not return his site. The results are a 2016 El Búho (Peru) magazine story about climbing as therapy for a child, plus unrelated physiotherapy pages.

---

## 2. Website audit findings

**Platform:** WordPress + Elementor / Pro Elements + Slider Revolution 6.5.9 + Popup Maker; custom "escaloterapia" theme (BeTheme-style, already has WPML styling); nginx; built by "CDM".

### Biggest problems
1. **Booking form broken on every page.** The "Reservar" popup shows raw code `[contact-form-7 id=»321″ title=»Reservar»]` instead of a form.
2. **Weak mobile first screen.** A full-screen photo with "TALLER DE RAPEL" and "VER MAS"; no WhatsApp button, price or location.
3. **No trust signals.** No reviews or testimonials, no guide names or certifications, no TripAdvisor or Google rating (critical for a high-risk activity).
4. **No online payment** (USD prices but "solicita las formas de pago" via WhatsApp).
5. **Smaller fixes:**
   - The homepage links to `/equipamiento/%20`, which returns 404.
   - The Facebook icon links to generic facebook.com.
   - The footer says © 2020.
   - The course calendar page lists month names only.
   - Typos: TRIOLOGIA → TRILOGÍA, Botiquìn → Botiquín, echo → hecho, VER MAS → VER MÁS, "profesionales internacional experimentado".
   - Prices mix USD (courses) and soles (rentals).
6. **Performance on mobile:** ~5.9 MB, 76 requests, ~4.8 s load, FCP ~2.5 s (headless test). Desktop ~9.5 MB, 83 requests.

### SEO (crawl of all 46 pages in wp-sitemap.xml)
| Problem | Result | Fix |
|---|---|---|
| Meta descriptions | 0 of 46 pages | Install Rank Math or Yoast; write descriptions |
| H1 heading | 45 pages have none; homepage has 3 | One keyword H1 per page (e.g., "Curso de Escalada en Huaraz – 2 Días") |
| Open Graph | Missing everywhere | No link previews on WhatsApp/FB/IG, which hurts since they sell via WhatsApp |
| Structured data | None | LocalBusiness / TouristTrip / Course schema with prices |
| Titles | No location keywords | Add "Huaraz", "Cordillera Blanca" |
| Thin content | Most pages 150–300 words; knot pages 15–99 | Expand course pages (itinerary, FAQ, safety, what to bring) |
| Image alt text | Missing on most images | Descriptive alt text with location and activity |
| URL slugs | `/encordamiento-2/`, `/nudos-dinamicos-2/` | Rename + 301 redirects |
| Google Business Profile | Not linked; no address or map on site | Claim/optimize; embed map (biggest local win) |
| Brand ambiguity | Google treats "escaloterapia" as therapy | Lead with "Escuela de Escalada en Huaraz" |
| Content asset | Technical guides (knots, rappel, fall factor) | Expand to rank for searches like "nudos de escalada" |

**Security:** the admin username ("admin") is exposed via `/wp-sitemap-users-1.xml` (`/author/admin/`) and `/wp-json/wp/v2/users`. Change the username and hide author archives.

### Multi-language plan
- The site is Spanish-only despite USD pricing and copy aimed at "viajeros".
- **Language priority:** English first, then French and German (major Cordillera Blanca climbing markets). Portuguese is optional (Brazilian travelers; judgment call, not researched).
- **Plugin:** WPML (paid; theme already styled for it) or Polylang (free). Use subdirectories (`/en/`, `/fr/`), hreflang tags and translated slugs. **No Google Translate widget** (Google doesn't index those translations).
- **Translate first:** ~12 course/workshop pages, the homepage and the booking form (AI draft + human review). Leave the technical guides in Spanish for now.
- **Also:** dual USD/PEN pricing, a multilingual WhatsApp click-to-chat CTA with pre-filled message, online payment (PayPal/Stripe).

### Fastest wins, in order
1. Fix the booking form
2. Add a floating WhatsApp button
3. SEO plugin + titles and descriptions for all 46 pages
4. Google Business Profile + review collection
5. English versions of the course pages
6. Guide credentials + testimonials

### Pinnacle angle
Trip pages state "No incluye: seguro de viaje" (travel insurance not included). This is a possible insurance referral partnership.

---

## 3. Outreach messages (WhatsApp, teaser style: problems + outcomes, no how-to)

### English (version chosen)
> Hi 👋 How are you?
>
> I took a close look at the *Escaloterapia* website and the work you do in Huaraz. Your programs look great and your technical content is excellent 🧗‍♂️🏔️
>
> I did a full analysis of the site and found several issues that are *costing you bookings right now*, especially from international travelers:
>
> ⚠️ The *"Reservar"* (Book) button isn't working, so visitors can't send a booking request from the site.
> ⚠️ Your site doesn't show up on Google when people search "Escaloterapia", or for key searches like "rock climbing Huaraz".
> ⚠️ The site is Spanish-only, but your prices are in USD and your ideal customers are foreign travelers. Right now they end up booking through Expedia and other agencies instead.
> ⚠️ On mobile the site loads slowly and doesn't encourage people to message you or book.
> ⚠️ It's missing the trust signals foreign customers look for before paying for a high-risk activity.
>
> I've put together a plan to:
> ✅ Fix the booking form and send more inquiries straight to your WhatsApp
> ✅ Get you ranking on Google for Huaraz and the Cordillera Blanca
> ✅ Offer the site in *English and other languages* to reach international tourists
> ✅ Accept online payments
>
> Could we set up a quick 15-minute call this week so I can walk you through the analysis and what's possible? 📲

### Spanish (alternate)
> Hola 👋 ¿Cómo estás?
>
> Estuve revisando a fondo la web de *Escaloterapia* y el trabajo que hacen en Huaraz. Se ve que tienen muy buenos programas y contenido técnico de calidad 🧗‍♂️🏔️
>
> Hice un análisis completo del sitio y encontré varios puntos que hoy les están *haciendo perder reservas*, sobre todo de turistas extranjeros:
>
> ⚠️ El botón de *"Reservar"* no está funcionando: los visitantes no pueden enviar su solicitud desde la web.
> ⚠️ En Google la marca no aparece cuando alguien busca "Escaloterapia", y tampoco aparecen en búsquedas clave como "escalada en Huaraz".
> ⚠️ La web está solo en español, pero los precios están en dólares y su público ideal son viajeros extranjeros. Ese cliente hoy termina reservando en Expedia o en otras agencias.
> ⚠️ En celular la web carga lenta y no invita a escribir ni a reservar.
> ⚠️ Faltan elementos de confianza que el cliente extranjero busca antes de pagar una actividad de riesgo.
>
> Preparé un plan para:
> ✅ Arreglar la reserva y llevar más consultas directo a su WhatsApp
> ✅ Posicionarlos en Google para Huaraz y la Cordillera Blanca
> ✅ Tener la web en *inglés y otros idiomas* para captar turistas internacionales
> ✅ Recibir pagos en línea
>
> ¿Te parece si coordinamos una llamada de 15 minutos esta semana para mostrarte el análisis y lo que se puede lograr? 📲

**Notes:** the broken booking button is the hook (he can verify it in 10 seconds). Fixes, tools, page counts and SEO specifics are held back for the call or a paid proposal.

---

## 4. CRM record (Zoho)

- **Account:** "Cdm" (existing; created Nov 21, 2026). Record ID `6875833000001304189`. Phone +51942074268.
- **Updated:** Website field set to https://escaloterapia.com.
- **Note added:** "Escaloterapia website review + WhatsApp outreach (Nov 21, 2026)". Note ID `6875833000001314312`.
- **Not done yet (options):** rename the account to "Escaloterapia (Corporación Diablo Mudo)"; create a follow-up task to book the call; add a Contact once the owner's name is known.

---

## 5. Open items / next steps
- [ ] Send the WhatsApp message (add your name and company if he doesn't know you)
- [ ] Book the 15-minute call; bring the full analysis or a one-page proposal
- [ ] Optional deliverables offered: titles and meta descriptions for all 46 pages (spreadsheet); EN/FR translations of the course pages; shareable review page
- [ ] Explore the travel-insurance referral partnership
- [ ] Learn the owner's name; add as a Zoho Contact

## 6. Session housekeeping
- escaloterapia.com, www.escaloterapia.com and elbuho.pe were added to the allowed hosts of the Claude cloud environment "lobbypms-mcp" (affects future sessions there; remove if not wanted).

## 7. Sources
- https://escaloterapia.com/ (plus all 46 pages in /wp-sitemap.xml)
- https://elbuho.pe/archivo/2016/06/19/escaloterapia-cuando-se-trepa-en-el-miedo-para-vencerlo/index.html
- https://explore-share.com/trip/rock-climbing-in-cordillera-blanca-for-all-levels
- https://www.expedia.com.my/things-to-do/huaraz-3-day-rock-climbing-course-in-los-olivos.a52767616.activity-details
- https://lokalee.app/en/tours/3-days-rock-climbing-course-in-huaraz-peru
- https://www.civitatis.com/en/huaraz/2-day-hatun-machay-hiking/
- https://mountainproject.com/area/110733664/los-olivos
