# Showroom engineering notes

## Photography

Ten real S800 photographs live in `assets/car/`. They drive the hero, the
gallery, and the configurator.

**The configurator swaps real photography.** Each `PaintOption` and
`InteriorOption` in `car_data.dart` carries an `asset` - a picture of the car
actually wearing that finish - so choosing "Pearl over Bronze" cross-fades to
the pearl car rather than tinting one image.

| File | Used for |
|---|---|
| `exterior-front.webp` | Hero, and Obsidian over Champagne |
| `exterior-cutaway.webp` | Champagne over Obsidian, dimensions section |
| `exterior-pearl.webp` | Pearl over Bronze |
| `exterior-doors.webp` | Onyx over Gold |
| `exterior-rear.webp` | Gallery |
| `cabin-cognac.webp` | Cognac cabin |
| `cabin-cream-wood.webp` | Porcelain & Walnut cabin |
| `cabin-starlight.webp` | Porcelain Starlight cabin |
| `detail-console.webp`, `audio-topdown.webp` | Gallery details |

**To add more:** drop the file in `assets/car/`, add a `GalleryPhoto` entry to
`photos` in `car_data.dart`, and run `flutter run`. To add a new finish, add a
`PaintOption` pointing at its photograph.

Where to get more images you are cleared to use:

1. **Your own photographs** of the actual cars - on arrival, at the port, in
   the showroom. Best option commercially and legally, and it is what
   separates you from every other listing.
2. **The official Maextro / HIMA dealer media kit.** As an importer you can
   request the press and retail asset pack with written permission to use it.
   Ask for it when you set up the supply channel.
3. **Your supplier's photography**, with written permission.

### Image resolution

The supplied photographs are **860 px wide**. A desktop hero is 1600–1920 px,
so they were being upscaled roughly 2×, which is what made the hero look
pixelated.

Mitigated, not cured:

- Resampled 2× with Lanczos plus a restrained unsharp mask, which removes the
  stair-stepped edges that read as "pixelated".
- `FilterQuality.high` (bicubic) on every scaled photo; Flutter's default
  medium filtering is visibly softer when upscaling.

**None of this invents detail.** The hero is the one place it still shows. The
actual fix is 2000 px+ originals - ask your supplier for the Maextro dealer
media pack, drop them into `assets/car/` under the same filenames, and the
hero becomes genuinely sharp with no code change.

Nothing is scraped from the web here. For a commercial sales site that is a
copyright exposure for the business, and licensed dealer imagery is both safer
and higher resolution.

---

## Responsive behaviour

One codebase, three layout tiers (`lib/theme/responsive.dart`):

| Tier | Width | Layout |
|---|---|---|
| compact | < 760 | Bottom tab bar, single column, portrait hero |
| medium | 760 – 1139 | Top navigation, 3-column gallery |
| expanded | ≥ 1140 | Top navigation, cinematic hero, 4-column gallery, two-column configurator and dimensions |

`flutter test` exercises every tab at phone, tablet and desktop sizes and fails
on any overflow, which is what keeps the desktop layout honest.

---

## Design

**"Obsidian & Champagne."** Warm near-black - never blue-black, which reads as
consumer tech - lit by a single champagne metallic that appears roughly once
per screen. Type does the work: **Bodoni Moda** pinned to optical size 72 for
the hairline-serif display, **Jost** for everything else. Surfaces are
separated by hairlines rather than shadow or blur, radii are square, motion is
slow and long-eased.

Both fonts are instanced locally from the variable originals into static cuts
in `assets/fonts/` - nothing is fetched at runtime.

---

## Code map

```
lib/
├── main.dart               ← app entry; sets theme + text-scale clamp
├── data/car_data.dart      ← the only file you normally edit (all content)
├── models/car.dart         ← the types: Variant, ImportCosting, Quote, …
├── state/selection.dart    ← the buyer's build + live rates (a ChangeNotifier)
├── services/rates.dart     ← fetches live exchange rates from a CDN
├── theme/
│   ├── app_theme.dart      ← palette, type scale, one place for all styling
│   └── responsive.dart     ← breakpoints (compact/medium/expanded) + shells
├── widgets/
│   ├── kit.dart            ← the component library: Panel, Ledger, Figure,
│   │                          GoldButton, Rule, Caps, Meter, Reveal, …
│   └── photo.dart          ← asset photos with a graceful missing-file plate
├── utils/actions.dart      ← call / WhatsApp / email / share / the brochure
└── screens/
    ├── shell.dart          ← tab host: bottom bar on phone, top nav on desktop
    ├── showcase_screen.dart
    ├── gallery_screen.dart
    ├── specs_screen.dart
    ├── configure_screen.dart
    └── order_screen.dart

assets/
├── car/                    ← the 10 real photographs
├── brand/                  ← Mega Trust logo (+ dark-ground variant)
└── fonts/                  ← Bodoni Moda + Jost, statically instanced
```

### How it fits together - read it in this order

1. **`data/car_data.dart`** is one big `CarListing` value. Everything visible
   - prices, specs, finishes, copy, contact details - is a field on it. No UI
   file hard-codes content; they all read `car.…`.
2. **`models/car.dart`** defines the shapes those fields take, plus the money
   maths: `ImportCosting.quote()` turns an RMB price into the EGP line-item
   breakdown you see on the Order screen.
3. **`state/selection.dart`** is the single source of truth for what the buyer
   has chosen and which exchange rates are in force. It is a `ChangeNotifier`
   shared through `SelectionScope`, so Build and Order are two windows onto the
   same object - change a finish on one and the price updates on the other.
4. **`theme/`** holds every colour, font and breakpoint. If a screen needs a
   style, it comes from here - no ad-hoc colours in the screens.
5. **`widgets/kit.dart`** is the vocabulary the screens are written in. Learn
   these dozen widgets and the screens read like plain English.
6. **`screens/`** just arranges kit widgets and reads from `car` and
   `Selection`. They hold layout, not content or styling.

The rule the whole app follows: **content lives in `data`, style lives in
`theme`, state lives in `state`, and screens only arrange.** That separation is
why one person can re-price the car or swap a photo without touching UI code.

---

## Fact-check log

Every figure was re-verified against two independent sources before the first
deployment. What that caught:

| Was | Now | Why |
|---|---|---|
| Height 1,536 mm | **1,542 mm** | CarNewsChina's database gives 1,542 for both 2025 and 2026. Wikipedia's 1,536 is the outlier. |
| "Wheelbase longer than a Maybach S-Class" | **"Within 26 mm of a Maybach S 680"** | **False claim.** The S 680's wheelbase is 3,396 mm - *longer* than the S800's 3,370 mm. The on-screen comparison chart would have contradicted the prose. The S800 does win on overall length (5,480 vs 5,469) and width (2,000 vs 1,920). |
| BEV 4-seat: tri-motor, 852 hp, 4.3 s | **Dual-motor, 523 hp, 4.5 s** | The 4-seat BEV is not the tri-motor car. |
| EREV electric range 340–400 km | **258–311 km CLTC** | Per-trim database figures; the 340–400 range was not trim-specific. |
| Tri-motor 4-seat total range 1,200 km | **1,155 km** | Per-trim figure. |
| Tri-motor 5-seat 0–100 in 4.7 s | **4.6 s** | Per-trim figure. |
| 5 trims | **6 trims** | The EREV dual-motor 4-seat (Xinghui Executive) was missing. |
| Generic trim names | **Starlight / Xinghui / Xingyao, Premium & Executive** | The manufacturer's actual names. |
| 2025 prices (¥708k–1,018k) | **2026 prices (¥728k–838k+)** | 2026 is the model year being imported. |
| EREV battery 65 kWh | **63.3 kWh** | Changed at the 2026 refresh. |
| "first Chinese car engineered without a price ceiling" | "among the most expensive cars China has put into production" | Unverifiable superlative. |
| "longest legs of any version" | "level with the five-seat Xinghui" | Two trims share 1,333 km; it was not unique. |

The top trim (Xingyao Executive) has **no published 2026 list price**. The 2025
figure stands in, flagged `priceProvisional: true`, and both the range list and
the Order screen label it so it cannot be quoted as final.

Performance and range are manufacturer-claimed on the **CLTC** cycle, which is
optimistic relative to WLTP or EPA. The app says so on the Spec screen.

---

## Specification sources

Figures in `car_data.dart` come from public reference material:

- [Maextro S800 - Wikipedia](https://en.wikipedia.org/wiki/Maextro_S800)
- [CarNewsChina - S800 2026 refresh](https://carnewschina.com/2026/02/07/huaweis-updated-maextro-s800-luxury-sedan-features-upgraded-range-extender-with-three-motors/)
- [CnEVPost - S800 Grand Design](https://cnevpost.com/2026/06/25/maextro-launches-s800-grand-design/)

**Confirm every figure against the official Maextro order sheet for the exact
model year and build you are importing before you quote a customer.** The 2026
refresh changed the EREV battery (65 → 63.3 kWh) and the LiDAR.
