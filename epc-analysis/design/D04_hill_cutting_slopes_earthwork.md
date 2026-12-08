# D04 – Hill Cutting, Slope Stability & Earthwork Design
Changmachan–Tso–Tsogsalu, Km 12.000–52.350 (40.35 km), EPC lump-sum, BRO/Project Himank. Analyst note, Dec 2026.

Legend. [C] = verified in the contract PDFs (DCA page cited). [W] = verified by web search (URL given). [M] = from memory, verify in the code book. Cost ideas are marked (a) within contract freedom, (b) needs AE approval / deviation, (c) needs Change of Scope or Authority concurrence.

Limits of this note. The code books themselves (IRC:SP:48-2023, IRC:SP:106, IRC:36, MoRTH 5th Rev text) could not be opened. The proxy blocked law.resource.org, which holds the public copies. So no table number or slope-angle value from those books is quoted as fact. Everything not tagged [C] or [W] must be checked against the book before it goes into a design basis report (DBR).

---
## 1. What the contract says (verified text)

### 1.1 Scope and standards
| Item | Contract text | Ref |
|---|---|---|
| Design responsibility | Contractor does surveys, investigation, detailed design and working drawings. AE approves before execution. Proof Consultant (appointed from a 3-firm panel) must certify the designs. | Sch-B Annex-I Cl.2.1 p.158; Cl.10.2(ii)-(iv) pp.59-60 [C] |
| Embankment & cut | Cl.5.1: new embankments/cuttings must conform to "section 4 of IRC:SP:73:2018, IRC:52-2019 and section 7 of hill road manual IRC-SP:48-2023" and the specified cross-sections. Deficiencies in plan/profile are to be corrected. | Sch-B p.161-162 [C] |
| Slope protection | Cl.7.2: "as per section 11 of IRC-SP:48-2023 & IRC:52-2019". Breast/retaining walls "as per section 9 of IRC-SP:48-2023 and IS:14458". | p.164 [C] |
| Contractor must assess slope protection | Note 1 and Cl.14.3: the Contractor is "responsible for accurate assessment of the actual requirement as per site situation", designs slope protection and stabilisation to Sch-D, and submits to AE "through the proof consultant". | pp.165, 174 [C] |
| Slide mitigation | Cl.14.4: "All hill slopes having tendency for future slides needs to be arrested by special slope protection measures." No quantity, no payment line. | p.174 [C] |
| Quantity risk | Note 2: any increase over the minimum quantity or change in specification "will not be considered as change of scope". The Contractor must "make thorough investigation at site and assess the requirement of slope protection and slide prone zone and other safety features at his own before submission of bid". | p.165 [C] |
| Gravity structures | Note 4: bidder may design gravity structures appropriate to site "without compromising the design life and without any change of scope". | p.166 [C] |
| Berm | Cl.3.5: 1.50 m berm on hill side plus 1.50 m on valley side "of compacted layer of excavated earth available". | p.159 [C] |
| Fixed parameters | Cl.21(c): formation level in the P&P "shall not be reduced/lowered" unless there are errors in the DPR and the Contractor demonstrates a sound, durable design. Cl.21(i): slopes with embankment height over 1.0 m must be protected. Cl.21(k): Reinforced Earth / RCC retaining walls "shall be liberally provided" in high fill areas; reinforcing elements must have a 100-year design life. Cl.21(l): riprap on valley side. | pp.176-177 [C] |
| Vulnerability Atlas | Cl.21(n): the bidder must refer to the Vulnerability Atlas of India (seismic zone, landslide incidence, rainfall) when planning and designing. | p.177 [C] |

### 1.2 Walls and drains (minimum quantities)
- Breast wall PCC 1:4:8: min 2,888 Rm, 2–6 m high, min 7,220 sqm (361 units of 8 m × 2.5 m). [C p.164]
- Retaining wall PCC 1:3:6: min 3,848 Rm, min "5,068 sqm" (27/110/173/111/60 units of 8 m at heights 2.0/2.5/3.0/3.5/4.0 m). [C p.165]
  - **Discrepancy.** The unit table gives 27×8×2.0 + 110×8×2.5 + 173×8×3.0 + 111×8×3.5 + 60×8×4.0 = 11,812 sqm. The stated minimum is 5,068 sqm. Lengths agree (481 units × 8 m = 3,848 m). Raise this as an RFI/pre-design query; it decides whether wall quantity is a floor or a ceiling.
- Toe wall min 368 Rm (1–2 m). Parapet wall about 3,120 m aggregate on valley side. Gabion NIL.
- All wall lines carry "No Deviation wrt height of the proposed structure will be accepted". Walls may be built "with any other better material" if the minimum quantity is kept. [C p.164-165]
- Lined hill-side drain 39,334 Rm, open L-shaped, 1H:1V for unlined. [C p.163-164]
- W-beam crash barrier min 14,867 m. [C p.174]

### 1.3 Conflicts that move earthwork quantity (raise as RFIs now)
1. **Formation width.** The title and Sch-B say 7.45 m. Sch-D Annex-I item 6 says "Formation width shall be 10.00 m", and item 8 says a 1.25 m hard shoulder, against the 1.5 m earth berm in Sch-B Cl.3.5. [C pp.156, 184] Cutting volume on a hill slope grows faster than linearly with width, so this is the single largest earthwork variable. Get written AE/BRO confirmation of the TCS to be used. Note that Sch-D Annex-I item 6 lists IRC:SP:73-2018 clause 2.16 as the clause being modified, and the DCA's own TCS drawings (Drawing Volume) were not in the PDFs reviewed.
2. **Alignment.** Sch-B Cl.3.3 says the highway "shall follow the existing alignment unless otherwise specified". The brief says green-field. Where existing track is narrow or absent, the cut is full-bench. Confirm in Sch-A Annex-III drawings.
3. **FRL.** Sch-A Annex-III says FRL "shall not be less than" the alignment plan [C p.150]. Sch-B Cl.3.12 says final FRL is "finalized as per site conditions in consultation with Authority Engineer". Cl.21(c) says lowering needs justification. So raising FRL is easy, lowering is hard.
4. **Code mislabel.** Sch-D Annex-II lists IRC:SP:102-2014 as a "Manual for Single-lane". Search shows IRC:SP:102-2014 is "Guidelines for Design and Construction of Reinforced Soil Walls" [W: https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.102.2014.pdf]. This is useful: it is the RE-wall code for Cl.21(k). The sub-clause hierarchy of Sch-D Annex-I item 1 applies: Manual, then IRC:SP:48-1998, then Good Industry Practice to AE's satisfaction. [C p.183]
5. **Edition.** The contract mandates IRC:SP:48-2023 in Sch-B but falls back to IRC:SP:48-1998 in Sch-D. IRC:SP:73-2018, IRC:52-2019, IRC:37-2018 and MoRTH 5th Revision are the mandated editions. A catalogue listing shows IRC:SP:48-2023 as First Revision [W: natpaclibrary1.blogspot.com, secondary]. I found no evidence of a newer SP:48 or IRC:52 in 2025–26. Check the IRC Updated Catalogue 2026 at irc.nic.in for any newer edition; if one exists it is not binding unless the Authority issues it. The contract text governs (Sch-D item 1; Sch-A Annex-III footnote 1: in case of a typographical error in an IRC reference, "the original IRC in existence for any particular ref will be prevailed").

### 1.4 Risk allocation
- Cl.4.8: Contractor takes "complete responsibility for having foreseen all difficulties and costs"; price is not adjusted for unforeseen difficulties. [C p.36]
- Cl.4.11: Contractor deemed to have inspected the site, including "surface and sub-surface conditions and geo-technical factors". [C p.43]
- Cl.6.1: disclaimer; Contractor accepts risk of "physical qualities of ground, subsoil and geology". No price or time adjustment. [C p.44]
- Cl.8.4: site is handed over free of encumbrances, but the Contractor "accepts and undertakes to bear any and all risks arising out of the inadequacy or physical condition of the Site". [C p.52]
- Cl.8.6: Contractor bears all cost of any temporary ROW and facilities outside the Site. This includes spoil dump sites and haul roads outside ROW. [C p.53]
- Cl.8.8: mining and geological rights stay with the Authority/Government. Only expenses of protecting finds are reimbursed. [C pp.53-54]
- Cl.10.1(i)(d): Contractor arranges quarrying "under and in accordance with Applicable Laws and Permits". [C p.57]
- Sch-F: Contractor obtains permission for boulder extraction, crusher consent, **licence for use of explosives**, water drawing, borrow earth. Environmental permits are the Authority's. [C p.222-223]
- Sch-A Annex-IV: EC not required for border roads per MoEFCC letter of 28 Aug 2020; wildlife sanctuary clearance has been accorded and NPV deposited (UT Ladakh). Forest conditions of the 2014/2015 FC Division letters "shall be strictly complied with". [C pp.152-155] The conditions themselves are not in the PDF. Ask the Authority for the wildlife/forest clearance conditions, because they may restrict muck dumping, blasting windows and quarry sites.
- Cl.21.2(a): landslide, extremely adverse weather, earthquake are Non-Political Force Majeure events. [C p.~110, line 5122] Check Art.21 for the relief available.

---
## 2. Payment architecture that drives earthwork strategy (Sch-H pp.230–236, 250)

Weightages in Sch-H are applied to the Contract Price. Sch-H text quotes ₹257.97 Cr. The bid is ₹187 Cr. The figures below assume weightages are applied to the bid price (assumption; confirm with Billing). All figures are derived by me by multiplying Sch-H weightages.

| Stage | Share of Contract Price | At ₹187 Cr |
|---|---|---|
| Road works (B.1 new flexible) 31.84% × 91.95% = 29.28% | 29.28% | ₹54.7 Cr |
| of which "Earthwork up to top of embankment" (55.01% of B.1) | **16.11%** | **₹30.1 Cr (₹0.75 Cr/km)** |
| Retaining wall incl. toe & parapet (28.70% × 53.41% × 48.30%) | 7.40% | ₹13.8 Cr |
| Breast wall | 5.78% | ₹10.8 Cr |
| Crash barrier | 2.15% | ₹4.0 Cr |
| Lined drains (28.70% × 21.15%) | 6.07% | ₹11.4 Cr |
| Berm filling (aa) (≤1.5 m high, ordinary soil, in hill roads) | 0.19% | ₹0.36 Cr |

How each is paid:
- Earthwork is paid by linear length: "completion of a stage in full length or 500 m length, whichever is less" (Table 1.3.1 p.235). The stage is not defined beyond "up to top of embankment". Agree with AE in writing what "complete" means for cut (to formation level, with cut slopes trimmed and protection in place?). Pending that, it is safest to treat a 500 m block as complete only when cutting, drains, walls to that block are finished and cleared.
- Interim monthly payments (Sch-H note 3, p.250): the Authority pays 90% of the value of work done in the month for an incomplete stage, measured in length/number/area and valued at the stage weightage; reconciled on completion. This keeps cashflow positive even if a rock-heavy block takes months.
- Retaining, breast wall and crash barrier are paid on "not less than 10% of total length and 100 m whichever is less" (p.250). Pro rata to length, not volume.
- **There is no separate payment line for rock bolts, mesh, shotcrete, rockfall barriers, soil nails, catch ditches, RE walls, benching, or spoil disposal.** They sit inside the earthwork and wall stages. This is the key commercial point: every such measure is unpaid cost unless it replaces an item that was bid, so choose the cheapest code-compliant solution.
- Payment per linear metre means a 1 km block of hard rock side-hill cutting earns the same as a 1 km block of easy ground. Cost-optimise block by block. Cutting costs differ by 3–5× between blocks while income per km is flat.

---
## 3. Investigation and design of cuts

### 3.1 Investigation scope (what the AE will expect; Cl.4.11 makes it the Contractor's risk) [M unless stated]
1. Desk study. Geological maps (GSI), published landslide hazard maps (BIS landslide hazard zonation guidance is IS:14496 Part 2 [M]), Vulnerability Atlas landslide layer (required by Sch-B Cl.21(n) [C]), aerial/satellite imagery, DPR drawings, local (BRO/Army) records of failures.
2. Alignment-level engineering geological mapping at about 1:2,000 along the whole 40.35 km corridor, with structural data: joint set orientation (dip/dip direction), spacing, persistence, aperture, infill, roughness, seepage, weathering, and the intact rock strength field estimate. Photograph every cut face section.
3. Cut-by-cut drilling for deep cuts. A practical rule I would use as an assumption, not a code value: core holes at every cut above about 10–12 m face height or where mapping shows adverse structure. Sample soil-slope cuts by test pits and DCPT/SPT [IS:2131 for SPT, M]. Add geophysics (seismic refraction/ERT) to estimate depth to rock and rippability, and to find buried ice or frozen ground (see 7).
4. Lab tests: UCS and point load (IS:9143 [M]), direct shear on joints/tilt test (JRC/JCS), slake durability for shales and mudstones, grading/Atterberg/compaction/CBR for reuse of soil and excavated rock (IS:2720 series [M]), aggregate tests for crushed-rock reuse (LA abrasion, AIV, soundness, flakiness, water absorption per IS:2386 / MoRTH Sec 400/900 [M]).
5. Groundwater, spring and snow-melt mapping (seepage causes failure).
6. Seismic: Ladakh is high seismic zone. Contract points to the Vulnerability Atlas. Use IS:1893 values for pseudo-static checks [M]. Confirm zone with the Atlas.
7. Rockfall/avalanche source-area mapping above the road, because road cuts may sit in avalanche or debris-flow paths. Snow avalanche tracks need a separate hazard assessment; IRC:SP:48 and IRC:SP:106 do not make this unnecessary.

### 3.2 Rock mass classification and stability checks [M]
- RMR (Bieniawski) and **SMR (Romana)** are the standard for road slopes: SMR = RMR + (F1·F2·F3) + F4, where F1–F3 depend on joint/slope orientation and F4 on excavation method. Presplit blasting gives a favourable F4, mechanical excavation neutral, poor blasting unfavourable. This is how blasting method turns into a design number.
- Q-system and GSI for weak or heavily jointed masses (use Hoek-Brown strength with GSI). Q-slope exists for cut slopes [M, Bar and Barton]. The contract does not require a specific system. IS:13365 Part 1 covers rock mass classification [M]. The AE and proof consultant will want at least RMR plus SMR with a kinematic check.
- Kinematic analysis: stereonet (Markland test) for plane, wedge and toppling. Where kinematics are adverse, run limit-equilibrium (planar, wedge) with measured joint shear strength and water.
- Soil/overburden/debris slopes: limit equilibrium (Bishop/Janbu/Morgenstern-Price) for static FoS and pseudo-static for seismic. Typical acceptance factors of safety are about 1.3–1.5 static and about 1.0–1.1 pseudo-static for permanent slopes [M — confirm the numbers in IRC:SP:48/IRC:SP:106 or IS:14680].
- Rockfall simulation (e.g., trajectory modelling) to size catch ditch and barrier energy class.

### 3.3 Cut slope angles by material
The contract gives no angles. Sch-B Cl.5.1 points to IRC:SP:48-2023 section 7 and Sch-B Cl.7.2 to its section 11 [C]. The old IRC:SP:48-1998 contains a table of recommended slopes by material [W says its contents include rock slope protection and slope stability, https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.048.1998.pdf listed in search results]. I could not open it.

Typical engineering practice ranges for orientation only [M — verify in the code book before use]:
| Material | Common cut slope (H:V) |
|---|---|
| Massive sound rock, favourable joints | near-vertical to about 0.25:1, with pre-split face |
| Jointed/moderately weathered rock | about 0.25:1 to 0.5:1 (benches if >about 10 m) |
| Weathered/soft rock, shale | about 0.5:1 to 1:1 |
| Dense cemented gravel/boulder-clay (moraine) | about 1:1 to 1.5:1 |
| Loose soil/scree/colluvium | about 1.5:1 to 2:1 or flatter, or retained |

The design angle comes from the stability analysis (SMR/kinematics/LE). The code table is a starting value. If designed angles are steeper than the code table, that is a design deviation needing AE approval (b), backed by analysis and protection. If flatter, you will usually be inside the contract but cut volume rises sharply.

### 3.4 Benches, drains and protection
- Benches/berms: typically for rock cuts above about 10 m and soil/weathered rock cuts above about 6–8 m, with bench width about 3–4 m for rock [M]; benches also act as rock catch and a drainage path. Verify bench height/width in SP:48 section 7/11.
- Catch ditch at toe: sized from rockfall simulation. Contract already pays a hill-side L-shaped drain (39,334 m), so the ditch can double as that drain only where the L-drain section is adequate for rockfall energy. Otherwise widen the ditch within ROW.
- Crest/interceptor drain above the cut, lined, outfalling to culverts/natural channels (Sch-B Cl.7.1: drains outfall to watercourses, culverts or bridges [C]). Add sub-surface (horizontal) drains for seepage.
- Protection menu by problem (all unpaid per 2, so choose the lightest sufficient):
  - Surface erosion/ravelling in soil: grading to stable angle, vegetation or erosion-control matting (IRC:56-2011, "Recommended Practices for Treatment of Embankment and Roadside Slopes for Erosion Control" [W: https://law.resource.org/pub/in/bis/irc/irc.gov.in.056.2011.pdf]). Vegetation is weak at 3,600–4,800 m in the cold desert, so rely on mechanical measures.
  - Small loose blocks: draped wire mesh (with or without anchors), rock scaling, spot bolts.
  - Fractured but kinematically stable rock: fibre-reinforced shotcrete with weep holes, plus rock bolts.
  - Adverse wedge/plane: rock bolts or anchors, buttress, or re-profile.
  - Rockfall from above: rockfall barriers, catch fences, embankments/ditch, rock shed only for severe sites (Ladakh administration and BRO use rockfall embankments, high-energy barriers, rock sheds, soil nailing, rock bolting [W: https://ladakh.gov.in/l-g-vk-saxena-reviews-preparedness-to-mitigate-landslides-and-rockfalls-in-ladakh/]).
  - Debris/colluvium: toe wall, breast wall, soil nailing, gabions, drainage.
- IRC:SP:106-2015, "Engineering Guidelines on Landslide Mitigation Measures for Indian Roads", is the landslide-specific guideline. It is cited with SP:48 in MoRTH documents for rock slope, debris/soil slope and talus slope mitigation [W: https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.106.2015.pdf and MoRTH circular 29-NH-OM, 24 Jul 2024, search results]. **It is not named in Sch-D**, but it supports Cl.14.4 "Slide Mitigation" and the proof consultant and AE are likely to rely on it, so cite it in the DBR as supporting Good Industry Practice.
- IS:14458 Parts 1–3 (retaining/breast walls for hill areas) is named in Sch-B Cl.7.2 [C]. IS:14680 (landslide control guidelines) and IS:14496 (landslide hazard zonation) exist [M]. They are not named in the contract.

### 3.5 Landslide-prone zones (Cl.14.4)
1. Identify from mapping (old slide scars, tension cracks, springs, hummocky ground, undercut toes).
2. Prefer avoidance by shifting alignment to a stable bench or valley side (check ROW and Authority permission; FRL rules in 1.3).
3. If not avoidable: drainage first (cheapest, most effective), then re-profiling/unloading the head, then toe support (breast wall, gabion/RE wall), then deep measures (anchors, piles) only where analysis demands.
4. Instrumentation (survey pillars, crack gauges, inclinometers) for the larger slides during construction and defect liability, since Sch-E demands wall damage repair within 7 days and landslide clearance within 12 hours [C pp.219-221]. Hillside failures after handover are the Contractor's cost in the O&M period.

---
## 4. Blasting and excavation methods

### 4.1 Classification and specification (MoRTH 5th Revision, mandated by Sch-D)
Section 300 structure per secondary copies: 301 Excavation for roadway and drains; 302 Blasting operations; 303 Presplitting rock excavation slopes; 304 Excavation for structures [W: https://morth.nic.in/sites/default/files/Section%20300.docx, https://law.resource.org/pub/in/bis/irc/mort.250.2013.pdf]. Check the clause numbers in your copy. Excavated material classes: soil; ordinary rock (not requiring blasting, e.g., laterite, shale, conglomerate); hard rock (requiring blasting); hard rock (blasting prohibited, to be removed by chiselling/wedging/other agreed method) [W, secondary copies disagree on sub-lettering and distance thresholds, so verify the thresholds in the official text]. Lump-sum EPC does not pay by class, but the class defines method and cost (see 8).

### 4.2 Methods and cost effect (qualitative)
| Method | Use | Effect on cost/quality |
|---|---|---|
| Heavy ripping (D8/D9) | soft/weathered rock, SMR-friendly | cheapest where it works; no vibration; slower in strong rock. At high altitude engine derating (about 25-30% power loss at 4,000 m [M]) lowers production, so allow for it. |
| Hydraulic breaker/excavator | trimming, near structures and villages, blasting-prohibited zones | slow; costly for bulk. |
| Production blasting (bench) | bulk hard rock | cheapest per m3 in strong rock, but uncontrolled blasting damages the back-slope and raises later protection cost. |
| Controlled blasting: presplit (MoRTH 303 [W]) or smooth-wall (cushion/line drilling) | final slope face in rock | extra drilling cost per sqm of face, but cuts overbreak, scaling, mesh and bolt demand and later rockfall maintenance; improves SMR F4. BRO has adopted controlled/sequential blasting with CSIR-CIMFR, including in Ladakh [W: https://www.tribuneindia.com/news/nation/bro-adopts-new-techniques-for-controlled-blasting-in-road-construction-181083, https://cimfr.res.in/admin/ckeditor/ckfinder/userfiles/files/BRO%20work%20on%20website.pdf]. |
| Non-explosive (expansive grout, rock splitters) | where blasting banned, or magazines/permits unavailable | slow, expensive per m3. Use only for trimming. |

Practical points:
- Use presplit on all cuts with face height above about 6–8 m in rock, plus in any block where the SMR class is "partially stable" or worse. Use smooth-wall or trim blasting at lower heights. (a) within contract freedom, provided the MoRTH specification is met.
- Drill-and-blast pattern trials on the first 50–100 m of each rock type, with vibration monitoring and face mapping, then freeze the pattern with AE's approval.
- Avoid blasting over exposed moving traffic and live structures, and keep blast times fixed (road closure plan, Sch-B Cl.1.1 traffic safety obligations [C p.157]).
- Drill in winter inside-day windows: Sch-H pays no extra for season, so plan the rock blocks in the Jun–Oct window and soft cutting/embankment in shoulder months [M season window].

### 4.3 Explosives permits (contractor obligation under Sch-F(c))
- Explosives Rules 2008 under the Explosives Act 1884, administered by PESO. Sch-F makes the Contractor obtain the licence for use of explosives. [C p.222]
- Blasting needs: storage/magazine licence, a transport permit/licence for explosives, and a shot-firer certificate for each blaster. The shot-firer certificate for blasting outside Mines Act areas is in Form LE-10 per search results, application Form AE-10 [W: https://peso.gov.in/web/forms-and-certificates-list, https://peso.gov.in/sites/default/files/2025-01/Explosives%20Rules%202008%20-%20SOP.pdf]. I could not confirm the exact form for a road-construction storage/use licence; the PESO SOP linked here is the place to confirm.
- Lead time is long; start at mobilisation. Ladakh has local District Authority and Army/BRO procedures for magazine siting [M].
- Safety code for blasting: IS:4081 [M]. Ground vibration limits are commonly taken from DGMS Technical Circular 7 of 1997 [M] even though DGMS governs mines. Agree the limit with the AE for the structures you protect (bridges, existing culverts, villages).

---
## 5. Muck and spoil management

### 5.1 Principle
Cut generates large volume of rock fragment and soil; a hill road has very limited ground outside ROW. Every cubic metre that is reused costs a haul, whereas every cubic metre dumped costs a haul plus a dump site plus slope risk. Balance cut and fill along the profile before choosing FRL. Mass-haul diagram per 500 m block.

### 5.2 Uses (and approval class)
| Use | Contract hook | Class |
|---|---|---|
| Embankment fill from cut | MoRTH Section 300 embankment clauses; IRC:36 (Recommended Practice for the Construction of Earth Embankments and Subgrades for Road Works; one list gives IRC:36-2010 [W: scribd code list, unconfirmed]) | (a) if material meets the specification |
| Rockfill embankment (sound rock, graded, placed in layers) in valley-side fills | MoRTH/IRC:36 provisions [M — verify if rockfill is allowed as embankment and what layer thickness and fines rules apply] | (a)/(b): AE approves trial |
| Berm filling, 1.5 m both sides | Sch-B Cl.3.5 "compacted layer of excavated earth available"; Sch-H (aa) "earth ... in ordinary soil in hill roads ≤1.5 m" [C]. Paid at 0.19% only. | (a), but the berm must be earth/soil-like. Sound rock berm needs AE acceptance (b). |
| Backfill behind retaining/breast walls and toe | free-draining granular from crushed cut rock | (a) |
| Filling behind valley-side RE or gabion walls | IRC:SP:102-2014 reinforced soil wall guideline (Sch-D list) [W]; select granular fill with specified gradation and electro-chemical limits [M] | (a)/(b) |
| Crushed aggregate for GSB, WMM, drainage layer, concrete | Sch-F(a)/(b) permits: boulders, crusher; Cl.10.1(i)(d) own quarry arrangement [C] | see 5.3 |
| Lining/pitching stone, gabion fill, riprap (Cl.21(l) [C]) | | (a) |
| Rockfall catch embankment or barrier foundation berm | IRC:SP:106 style protection [W] | (a) |
| Pavement shoulders / widening in low-fill zones | | (a) |

### 5.3 Crushed aggregate from the cut, in a region with scarce quarries
- Sch-F item (a): "permission of the State Government for extraction of boulders from quarry" [C]. Cl.8.8: mining/mineral rights vest in the Authority or Government Instrumentality. [C] So using road-cut rock as aggregate may attract mineral-rules (royalty/permit) in UT Ladakh. **Get written confirmation from the Authority/UT Geology & Mining department that excavated rock within the ROW may be used on the project without royalty or separate lease** (b/c: an Authority letter).
- Suitability: sound igneous/metamorphic rock (granite, gneiss, basalt) is typically good; schist, shale, weathered or sheared rock fails soundness and abrasion. Test the cut in blocks (LA abrasion, AIV, soundness, flakiness, water absorption per IS:2386 and MoRTH Sections 400/900 [M]).
- Mobile crushing plant and a screening/stockpile yard next to rock-cut blocks reduces haul. Crusher consent is the Contractor's (Sch-F(b) [C]). Plant at above 3,600 m has derating; plan feed size.
- This is the largest single saving lever: a quarry-sourced aggregate haul across Ladakh is costly. Assumption: pavement GSB 200 + WMM 150 + DBM 75 + BC 40 over 40.35 km × formation about 6.75–7.45 m needs roughly 90,000–110,000 m3 of granular/aggregate (my arithmetic: 0.35 m × ~6.5 m × 40,350 m ≈ 92,000 m3 loose compacted GSB+WMM). Concrete and masonry aggregates for walls/culverts add to this. Confirm against the final TCS.

### 5.4 Spoil disposal sites
- The contract has no designated dump sites and no Authority-provided land. Dump/temporary land is Contractor's cost and arrangement under Cl.8.6 [C]. The border-road clearance applies to the road; dumping outside ROW may need Forest/wildlife or revenue permission. Obtain the wildlife and forest clearance conditions (Sch-A Annex-IV [C]).
- Design principles [M, check IRC:SP:48 section on disposal and IRC:SP:106]: never dump on the valley side where it can bury drainage, a stream, or a lower road; choose gentle ground, away from springs and watercourses; build a toe retaining/gabion wall or crate toe; place in compacted lifts with outer face slope not steeper than the angle of repose or lower; provide surface drains and, where needed, sub-drain; grade and revegetate or stone-pitch; keep out of flood/avalanche paths; record volume and location; do not dump into rivers or glacial streams (Ladakh wetlands and wildlife, Sch-A Annex-IV).
- Treat dump sites as designed structures and submit slope-stability checks to the AE. Failure of a muck pile causes third-party and environmental liability under Cl.4.10 [C].
- Avoid depositing muck over lined drains, culvert inlets and catch pits.

---
## 6. Cut vs wall vs viaduct (qualitative)

| Option | When it wins | Cost drivers | Contract fit |
|---|---|---|---|
| Deeper cut, flatter slope | stable, ripping-grade rock; soil slopes with room above | volume × class × haul and dumping (dump is the hidden cost); more ROW; more catch/erosion work | within freedom (a). Payment is flat per km so extra volume is unpaid. |
| Steeper rock slope with presplit and bolts/mesh | sound rock with favourable structure | drilling for presplit; bolts/mesh; analysis cost | (a) if within code; (b) if steeper than the code table needs analysis approval |
| Breast wall at toe of cut | soil/colluvium/weathered rock where slope would be unstable or too tall | wall cost/m (paid per Sch-H at about ₹10.8 Cr total for breast walls); excavation behind wall is small; needs foundation on good strata | minimum 2,888 m and heights fixed [C]; quantity increases are not paid (Note 2 [C]); more walls are cost to the Contractor |
| Retaining wall on valley side (full bench into slope) | steep cross slope where fill would slide; narrow ROW | wall cost per m height²; foundation; RE walls (IRC:SP:102 [W]) or gabions can be cheaper than PCC gravity above about 4–5 m [M] | min 3,848 m [C]. Cl.21(k) says RE/RCC walls "liberally" in high fill [C]. RE wall reinforcement must have 100-yr life [C]. |
| Half-cut / half-fill | moderate cross slopes (roughly 15°-30° [M]) | balances cut and fill so haul and dump fall; toe wall (368 m minimum [C]) holds fill | best default (a) |
| Viaduct / bridged section | very steep or unstable slopes, short length | high; not in scope and Sch-H has no payment stage | (c). Not advisable unless the Authority asks. |

Rules of thumb for the team:
- On a steep side-hill, cutting depth rises very quickly with formation width, so confirm the formation width first (see 1.3). If Sch-D's 10 m applies, quantities for rock cut and walls rise materially.
- Retain rather than cut when the cut would exceed about 10–12 m of unstable soil/debris, or when the wall is less than the cost of cutting plus dumping plus protecting the extra face.
- Keep valley-side fill heights low, since each metre above 1.0 m needs slope protection (Cl.21(i) [C]) and heights above about 3–6 m typically trigger retaining/RE walls.
- Wall height is fixed by the schedule ("No Deviation wrt height" [C]). If a wall needs to be taller than scheduled, it is the Contractor's cost.

---
## 7. Embankment design at altitude: frost, permafrost, snow, compaction

All of this is [M] unless tagged; the contract only says IRC:37-2018 "special consideration of section 13 ... being a high-altitude area and Snow Bound Area" [C p.162]. I did not find or open the IRC:37-2018 text, so verify its section 13 content.

- **Seasonal frost.** At 3,600–4,800 m in Ladakh, deep seasonal freezing is certain. Discontinuous permafrost is possible near the upper end and in shaded north-facing slopes; ground-ice may occur in valley bottoms and moraines. Check with geophysics/test pits in the investigation (3.1).
- Frost heave needs three things: frost-susceptible soil (silt and fine sand, say more than about 10-15% fines passing 75 µm [M]), water supply, and freezing. Remove any one. Practical design: use non-frost-susceptible granular fill (gravel/crushed rock, low fines) in the top 0.6–1.0 m of embankment and in cut subgrade (capping layer) [M thickness: verify against IRC:37 section 13]; keep the water table and seepage away through side drains, sub-drains and drain-outlet slopes; avoid ponding in cut sections; insulation is rarely economic on a low-volume road.
- Thermal: do not excavate or fill so as to expose ice-rich ground in summer (thaw settlement); do not bury snow or ice in fill; do not compact frozen or snow-laden material. In suspect zones, take cores, test ice content, and keep the new fill thick enough to preserve the frost table (specialist input, AE approval (b)).
- Culverts: precast culverts (78 in the contract) need frost-proof bedding and outlet aprons, and thaw-flood capacity for snow-melt (also consider culvert sizing in snow-melt, Cl.21(d) says number/size of culverts "shall not be reduced" [C]).
- **Compaction at altitude.** Moisture control is difficult because the soil is dry and water is scarce, and temperatures at night are near freezing. Set a compaction window (e.g., May/June–Sept/Oct). Determine MDD/OMC by IS:2720 Part 7 (light) or Part 8 (heavy) [M]. Field density by IS:2720 Part 28 (sand replacement) or Part 29 (core cutter), with water content by Part 2 [M]. MoRTH 5th Rev embankment and subgrade density limits (commonly 95% and 97% of MDD [M — verify in Table in Section 300/ 900]). Rock-fill or gravelly material often has no meaningful OMC, so use method specification (roller passes, lift thickness) proved in a trial section. Check roller capacity de-rating and vibratory-roller availability at altitude.
- Keep lifts thin and of controlled thickness near the OMC; the AE will want density test frequencies per MoRTH Section 900/ QAP [M].
- **Snow.** Contract requires snow markers per IRC:SP:48-2023 clause 12.5 and pavement design for a snow-bound area [C pp.162, 173]. The design must keep cut slopes and drains snow-clearable, include wide enough ditch for plough-stored snow, and sloped (not vertical) benches that do not trap snow load onto the road. Sch-E demands snow clearance within 24 hours [C p.220]. Avalanche paths affect where walls and barriers can be placed.
- Settling and erosion in snowmelt: protect slopes with stone pitching and aprons (Cl.21(i)(l) [C]).

---
## 8. Rock/soil classification and payment; proving it

### 8.1 What the contract allows
- Payment is lump-sum, by Sch-H stage and length, not by quantity or class. Sch-H stage "Earthwork up to top of the embankment" pays the same whether the material is soil, ordinary rock or hard rock (pp.235, 250) [C].
- Cl.4.8, 4.11, 6.1, 8.4 and Sch-B Note 2 push ground risk to the Contractor [C]. A claim that "the rock was harder than expected" has **no contractual basis for a price adjustment**. I would not plan on it.
- Change of Scope under Art.13 [C pp.79-82]:
  - Only the Authority may require it, and generally within 6 months of the Appointed Date (13.1(i)), or until 50% of the Scheduled Construction Period for non-major-structure changes with no prolongation claims (13.1(ii)).
  - A Contractor-initiated Change of Scope Request had to be made "not later than 90 days from the Appointed Date" (13.2(ii)). Check whether the date has passed.
  - Total cap: 10% of the Contract Price (13.4(ii)).
  - Pricing: SOR of the state PWD scaled by the bid-to-estimate ratio, then MoRTH Standard Data Book (13.2(iv)). So a ₹187 Cr bid against ₹257.97 Cr estimate scales rates by about 0.72 (my arithmetic, assuming the estimate is "Estimated Project Cost as per RFP").
  - Design charges 1% on new items only.
  - Work without a Change of Scope Order is at the Contractor's cost, except emergencies (13.4(i)).
- Where classification may still matter:
  1. A Change of Scope the Authority itself initiates (e.g., if the AE/BRO insists on the Sch-D 10 m formation against the 7.45 m title). This is the most realistic claim; classification evidence then supports unit pricing of the extra cut.
  2. Force Majeure (landslide, extremely adverse weather) under Cl.21.2(a) [C]: need before/after survey, dates, weather data, and proof the event was beyond due diligence. Read Art.21 for what relief (time/cost) applies.
  3. Cl.8.8 finds of geological or archaeological interest: reasonable expenses reimbursed [C].
  4. Authority default items (late ROW, Cl.8.3 delay damages [C]) where cut cannot start.
  5. Back-to-back payment with the earthwork sub-contractor, who will bill by class (soil/ordinary rock/hard rock) under MoRTH classification. Your own records protect you there.
  6. Internal cost control, claims for AE-ordered variations, and a defence to the AE if AE alleges poor or over-excavation.

### 8.2 Documentation pack ("proof of rock class and method")
Build this per 500 m block from day one:
- Pre-excavation levelled cross-sections and survey (total station/drone) at 10–20 m, with joint-signed AE measurement sheets.
- Strata log per cut: test pits, core logs with RQD and recovery, geophysics sections; UCS/point-load results.
- Face maps and photographs with scale, date, chainage, GPS; joint-set measurements (dip/dip direction, spacing).
- Ripper trial record. The tool for "ordinary rock" evidence is a ripping attempt log: machine model, power, pass count, production m3/h. A rock that cannot be ripped by a specified dozer at the specified rate is conventionally "hard rock" [M — verify the contract/SOR definition; MoRTH defines ordinary rock as not requiring blasting [W]].
- Drilling and blasting records: drill logs (penetration rate per hole), pattern, explosive quantity (powder factor), blast-by-blast log with shot-firer signature, vibration/airblast monitoring. Photographs before and after.
- AE/BRO daily joint inspection sheets and written approvals, and the classification agreed per block (in writing before excavation, not after).
- Monthly volume reconciliation: cut volume vs embankment placed vs spoil dumped vs aggregate produced, with dump site location and survey.
- Weather, snow and slide event register with photos (supports FM).
- Notice letters, within contract time limits, whenever a condition differs from the investigation report.

---
## 9. Design submissions and tests checklist (with governing codes)

| # | Submission / test | Code basis (contract-named unless marked) |
|---|---|---|
| 1 | Geological and geotechnical investigation report, per cut and per fill/wall/structure | Cl.4.11, Cl.10.2, Sch-F para 4 (AE approves geotech data) [C pp.43,59,~225]; IS:1892 subsurface investigation [M] |
| 2 | Rock mass classification (RMR/SMR/Q/GSI) and kinematic analysis | not named; IS:13365 [M]; supports IRC:SP:48-2023 s.7/s.11 [C] |
| 3 | Cut slope stability calcs (LE and pseudo-static), slope angle selection, bench layout | IRC:SP:48-2023 s.7, s.11; IRC:52-2019 [C]; IRC:SP:106 as supporting guide [W] |
| 4 | Rockfall hazard assessment, catch ditch/barrier design | IRC:SP:106 [W]; IRC:SP:48 |
| 5 | Landslide zone treatment designs, drainage and monitoring plan (Cl.14.4) | IRC:SP:48, IRC:SP:106; IS:14680 [M] |
| 6 | Breast/retaining/toe wall designs; heights per Sch-B; foundation check; global stability | IRC:SP:48-2023 s.9; IS:14458 [C]; IRC:6 loads and IRC:78 foundations [M] |
| 7 | RE wall designs, 100-year reinforcement design life | IRC:SP:102-2014 [W]; Sch-B Cl.21(k) [C] |
| 8 | Embankment design (height, fill classes, slope, protection >1.0 m, foundation treatment, frost/thaw) | MoRTH Sec.300 [C]; IRC:36 [W, edition to confirm]; IRC:SP:73 s.4 [C]; IRC:56-2011 for slope protection [W] |
| 9 | Berm design (1.5 m + 1.5 m compacted excavated earth) | Sch-B Cl.3.5 [C] |
| 10 | Pavement (subgrade CBR 8–10% soaked, 5 msa, high-altitude and snow bound) | IRC:37-2018 s.13, SP:48-2023 s.10.22 [C pp.162-163] |
| 11 | Hill-side drain, catch pit, culvert and cross-drainage design incl. snow-melt | IRC:SP:48 s.8, IRC:52, IRC:SP:73 s.6 [C] |
| 12 | Blast design report, trial blasts, vibration plan, controlled blasting method statement | MoRTH Sec.302/303 [W]; IS:4081 [M]; Explosives Rules 2008 [W] |
| 13 | Explosives licence/storage/shot-firer certificates | Sch-F(c) [C]; PESO [W] |
| 14 | Spoil disposal plan with dump-site stability and drainage design; muck management plan | Cl.8.6, Cl.4.10 [C]; Environmental Management Plan in Programme Part I (Cl.10.1(iii)) [C p.58] |
| 15 | Quarry/crusher/borrow permits; aggregate source tests | Sch-F(a),(b),(h) [C] |
| 16 | Materials tests: soil classification, Atterberg, compaction (IS:2720 Pt 7/8), CBR (Pt 16), density (Pt 28/29), moisture (Pt 2); aggregate tests (IS:2386) | MoRTH Sec.300, 400, 900 [W/M]; IS:2720 series [M] |
| 17 | Trial embankment/compaction trial; trial blast; trial presplit | MoRTH / QAP [M] |
| 18 | Safety audit report incorporated in design | Cl.10.1(v)-(vi) [C p.59] |
| 19 | Proof-check certificate on every drawing set | Cl.10.2(ii)-(iv) [C] |
| 20 | Quality Assurance Plan, survey-before/after, as-built | Sch-B Cl.6.3.4 (QAP) [C]; Sch-I milestones |
| 21 | Vulnerability Atlas hazard note (seismic zone, landslide, rainfall) | Sch-B Cl.21(n) [C p.177] |

Timeline: AE has 15 days (30 for major bridges and structures) to approve drawings, 10 days for revisions (Cl.10.2(iv)(c), Sch-P [C pp.60, ~225]). Design delay is a critical-path risk for rock blocks, so submit the cut-slope design by block, not as one package.

---
## 10. Ideas to cut cost (code-compliant), with approval class

| # | Idea | Class | Notes and relative effect (assumptions: costs in index terms; soil cut = 1.0; ripped soft rock ≈ 1.5–2; blasted hard rock ≈ 2.5–4. These are my planning indices, not SOR numbers; replace with your own rate analysis) |
|---|---|---|---|
| 1 | Block-by-block cut/fill balancing with mass-haul; raise FRL to reduce cut where geometry allows | (a); (b) if FRL deviates from P&P | Largest lever; cutting plus dumping avoided is more than haul saved. Lowering FRL is restricted (Cl.21(c)). |
| 2 | Use cut rock as embankment, wall backfill, GSB/WMM and concrete aggregate by on-site crushing | (a) for use; (b/c) for mining permission letter | Avoids imported aggregate. Needs sound rock and test proof. |
| 3 | Half-cut/half-fill instead of full bench | (a) | Lower rock volume, shorter dump; adds toe wall. |
| 4 | Presplit/smooth blasting on rock faces | (a) | Higher drilling cost per sqm, lower overbreak and lower mesh/bolt/shotcrete demand later. Net positive in jointed rock. |
| 5 | Ripping or breakers where rippable, instead of blasting (and to avoid explosives logistics) | (a) | Lower unit cost where the rock is rippable. At altitude check machine derating. |
| 6 | Re-profile and drain rather than build walls or anchors | (a) | Drainage solves most slides cheaply. |
| 7 | Substitute RE wall or gabion for PCC gravity wall for tall valley-side structures | (b) AE approval; keep minimum quantity and heights [C]; 100-yr reinforcement life [C] | May cut cost above about 4–5 m wall height [M]; site-specific. |
| 8 | Shotcrete + bolt on selected fractured cuts instead of wall | (b) | Not paid separately; only choose if cheaper than the PCC wall that the minimum quantity already requires. Note: the Sch-B minimum wall quantities must still be built (replacing a wall by another measure reduces quantity below the floor, which needs AE/Authority consent as it is below contract minimum, class (c)). |
| 9 | Reduce formation width to 7.45 m where Sch-D says 10 m | (c) | Only if Authority confirms in writing; do not assume. |
| 10 | Locate dump sites near each rock block and design them as structures | (a)/(b) | Reduces haul and permit cost. |
| 11 | Rockfall: use catch ditch plus embankment instead of barriers where room exists | (a) | Cheap if ROW and material available. |
| 12 | Design cut slopes by SMR with controlled blasting to get steeper approved slopes | (b) | Fewer m3, but demands analysis and monitoring. |

Do not:
- Do not cut below contract minimums (wall length/height, culvert numbers/spans, drain length, W-beam length). [C]
- Do not omit slope protection above 1.0 m embankment (Cl.21(i) [C]).
- Do not dump muck on valley slopes, in streams, or in drainage lines.
- Do not use frost-susceptible fines in the top of the embankment/subgrade.
- Do not begin excavation of a block before AE has approved that block's slope design. Unapproved work is at your risk.
- Do not rely on "rock class" to claim extra payment under lump-sum without a Change of Scope Order (Cl.13.4(i)).

Do:
- Raise the formation-width, wall-quantity (5,068 vs 11,812 sqm) and code-mislabel (SP:102) RFIs now.
- Ask the Authority for the Annex-IV wildlife/forest clearance conditions and for letter on use of cut rock and borrow earth.
- Agree in writing with the AE the meaning of "Earthwork up to top of the embankment" stage completion and the block lengths.
- Build the evidence pack in section 8.2 from the first excavation.

---
## 11. Open verification items (checked nothing yet in the code books)
1. Open IRC:SP:48-2023 (or IRC:SP:48-1998 fallback): section 7 (cut/embankment), section 9 (walls), section 11 (slope protection): extract slope table, bench rules, factor-of-safety criteria, disposal guidance.
2. IRC:SP:106-2015: rockfall, bolt/mesh/shotcrete guidance and any slope-angle table.
3. IRC:37-2018 section 13: frost/snow-bound subgrade provisions.
4. MoRTH 5th Rev Sections 300 and 900: classification definitions, density clauses, rockfill provision, clause numbers for blasting/presplitting.
5. IRC:36 edition and whether rockfill is permitted.
6. Explosives Rules 2008: exact licence forms for road-construction use and storage; UT Ladakh procedure.
7. Contract: Sch-A Annex-IV forest-clearance conditions; Drawing Volume TCS (formation 7.45 m vs 10 m); Art.21 relief for landslide FM; Sch-I/P design submission timelines.
8. Whether a newer IRC edition exists for SP:48, IRC:52, IRC:36, IRC:56, IRC:37 (IRC Updated Catalogue 2026 appears in search results: https://www.irc.nic.in/WriteReadData/LINKS/Updated%20Catalogue,%202026(1)ed1ad28e-67a2-4bfe-82c1-4c3b75fa9107.pdf; not opened). Contract-mandated editions govern regardless.
