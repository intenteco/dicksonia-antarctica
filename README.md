# *Dicksonia antarctica* Labill. — Soft Tree Fern

**Organization / Repository:** `https://github.com/intenteco/dicksonia-antarctica`  
**Taxon Concept URIs:** `urn:qualia:taxon:dicksonia_antarctica` · `did:q42:taxon:dicksonia_antarctica`  
**Work-Packet Status:** `ECO-WP-10A` (Species Research, Taxonomic/Anatomical/Allometric Ontology, Sealed `.q42` Volumes & Claim Ledger) & `ECO-WP-10B` (3D CAD `.vibe` / `.hmc`, `.m64`, `.emf`, PBR, XPBD & Native `.10d` Previews) completed; `ECO-WP-GATE` (Visual & Domain Gate Review) pending.  
**Commons Governance:** Social Permissive Commons (`SPC`) · CC-BY-4.0 dataset metadata · Local Contexts TK/BC provenance notices.

---

## 1. Taxonomic Concept & Authoritative Identifiers

| Field | Value / Identifier |
|---|---|
| **Scientific Name** | *Dicksonia antarctica* Labill. (*Nov. Holl. Pl.* 2: 100, t. 249, 1807) |
| **Ecological Role** | Cool-temperate rainforest & wet-sclerophyll gully microclimate keystone tree fern & vascular epiphyte host |
| **Classification** | Plantae · Tracheophyta · Polypodiopsida · Cyatheales · Dicksoniaceae · *Dicksonia* |
| **Vernacular Names** | Soft Tree Fern, Soft Tree-fern, Brown Tree-fern, Man Fern, Tasmanian Tree Fern, Woolly Tree Fern; *Komba'derk* / *Combadik* / *Garag* (Woiwurrung/Wurundjeri ethnobotanical records) |
| **APNI Name** | `https://id.biodiversity.org.au/name/apni/102139` |
| **APNI / APC Node** | `https://id.biodiversity.org.au/node/apni/2914933` |
| **GBIF Backbone** | `GBIF:2652676` (`https://www.gbif.org/species/2652676`) |
| **PlantNET NSW** | [`Dicksonia antarctica`](https://plantnet.rbgsyd.nsw.gov.au/cgi-bin/NSWfl.pl?lvl=sp&name=Dicksonia~antarctica&page=nswfl) |
| **VicFlora** | [`9c9ecf70-9027-490a-b26e-add18d163bf7`](https://vicflora.rbg.vic.gov.au/flora/taxon/9c9ecf70-9027-490a-b26e-add18d163bf7) |
| **Flora of Australia** | [`Dicksonia antarctica`](https://profiles.ala.org.au/opus/foa/profile/Dicksonia%20antarctica) |
| **ALA Taxon Page** | [`bie.ala.org.au`](https://bie.ala.org.au/species/https%3A/id.biodiversity.org.au/node/apni/2914933) |

### Non-Substitution Taxonomic Boundaries (`TREE-01`)
- Do **not** substitute *Cyathea australis* (Rough Tree Fern, Cyatheaceae — hard spiny/tubercled trunk, shiny red-brown **scales** rather than hairs on stipe bases, and dorsal round sori along veins rather than marginal bivalved sori).
- Do **not** substitute *Dicksonia youngiae* (Bristly Tree Fern — slender trunk with dark stiff bristles on stipes, northern NSW / SE QLD).
- Do **not** substitute *Todea barbara* (King Fern, Osmundaceae — massive broad mounding caudex, bipinnate fronds, naked sporangia covering basal pinnules).
- **Working Locality Scope:** Victorian Central Highlands / Yarra Ranges & Otway Ranges, Gippsland, Tasmania & Bass Strait Islands, NSW tablelands/escarpment gullies, ACT, and SE QLD; exact site and individual occurrence specimen remain pending field resolution.

---

## 2. Pteridophyte Anatomical Subsystems (`PO:*`)

1. **Adventitious Fibrous Root-Mantle Columnar Caudex (`PO:0025025`, `PO:0025004`, `PO:0000042`, `PO:0005707`):**  
   Columnar erect rhizome caudex (`1.5–12.0 m` tall, extreme `15.0 m`; `0.35–0.80 m` basal diameter) lacking true secondary xylem/wood: a central dictyostelic vascular core embedded in starchy parenchyma and sclerenchyma, sheathed in a thick, spongy, moisture-retaining mantle of interlocking dark reddish-brown adventitious aerial rootlets and persistent crumbly stipe bases. Channels funnel-directed stemflow, insulates against fire, and hosts epiphytic mosses, filmy ferns (*Hymenophyllum*), fork ferns (*Tmesipteris*), and fungi.
2. **Rufous-Hairy Crozier Fiddleheads & Apical Crown (`PO:0000035`, `PO:0025034`, `PO:0020148`):**  
   Central apical rosette of coiled **circinate vernation** crozier fiddleheads densely clothed in soft, silky rufous to golden-chestnut multicellular hairs (`2.0–4.5 cm` long; scales strictly absent—key diagnostic distinguishing *Dicksonia* from scaly *Cyathea australis*). Deeply recessed apical meristem survives wildfire beneath the insulating root-mantle collar.
3. **Tripinnate Arching Frond Rosette (`PO:0025034`, `PO:0009006`, `PO:0020100`, `PO:0000014`, `PO:0000032`):**  
   Spreading fountain-like umbrella/funnel rosette of `20–36` large arching **2–3-pinnate (tripinnate)** fronds (`2.0–4.0 m` long, `3.0–6.0 m` crown spread): stout rufous-hairy basal stipe (`10–30 cm`), grooved central rachis, ascending primary pinnae (central pinnae `30–40 cm`), secondary pinnules, and finely lobed coriaceous tertiary pinnule segments; glossy dark green adaxially, paler abaxially.
4. **Abaxial Marginal Bivalved Sori & Marcescent Skirt (`PO:0025300`, `PO:0025034`):**  
   Numerous globose marginal **bivalved** (two-lipped) sori (`1.0–2.0 mm` diameter) on abaxial fertile pinnule lobe margins (outer valve formed by reflexed lamina edge, inner valve membranous indusium), releasing trilete tetrahedral spores; upper caudex retains a lower hanging skirt of golden-brown marcescent dead fronds.

---

## 3. Biophysical, Allometric & Fire-Ecology Reference Parameters

| Parameter | Value / Range | Unit | Notes / Evidence Status |
|---|---|---|---|
| Rachis–pinna vascular exponent ($n$) | `2.00` | dimensionless | $r_{\text{parent}}^2 = \sum r_{\text{child}}^2$ (modeled pteridophyte vascular area conservation) |
| Caudex root-mantle taper | $d(z) = d_{\text{apex}} + k(H - z)^{0.5}$ | m | Non-cambial aerial root-mantle accretion (modeled) |
| Rosette golden angle / pinna divergence | `2.399963` / `55.0–78.0` | rad / deg | Fibonacci phyllotaxis; primary pinna divergence (`66°` nominal) |
| Mature caudex height / extreme | `1.5–12.0` (`15.0` extreme) | m | Sourced (VicFlora / Flora of Australia) |
| Root-mantle caudex diameter | `0.35–0.80` | m | Sourced basal fibrous mantle diameter (VicFlora / PlantNET) |
| Tripinnate frond length / crown count | `2.0–4.0` / `20–36` fronds | m / count | Sourced (VicFlora / Flora of Australia) |
| Specific Leaf Area (SLA) | `8.6` | m²/kg | Sourced ecophysiology (cf. *Cyathea australis* ~10.4 m²/kg) |
| Hydrated fibrous caudex bulk density | `450–750` (nominal `580`) | kg/m³ | True wood absent; modeled non-woody root-mantle capacitance |
| Rachis / caudex mantle Young's modulus | `3.5–6.0` / `1.4` | GPa | Modeled sclerenchyma-sheathed rachis vs fibrous mantle |
| Caudex height increment | `0.015–0.050` | m/yr | Non-linear slow growth ($^{14}\text{C}$ & Central Highlands studies) |
| Fire survival strategy | Apical crozier survival | — | Moist root mantle insulates apical meristem for post-fire reflush |

---

## 4. `InstanceState64` Ontogenetic Stages

Individual tree ferns are parameterized deterministically via a 64-byte `InstanceState64` descriptor (`seed`, `ontogenetic_age_norm`, `height_scale [0.75..1.35]`, `site_vigor [0.35..1.25]`, `environmental_stress [gully_wind_sway, vapour_pressure_deficit_droop, fire_caudex_char_survival, crozier_flush_factor]`):

- **`0.00–0.15` Gametophyte & Juvenile Acaulescent Rosette:** Spore-derived prothallus transitioning to acaulescent sporophyte rosette (`0.15–1.20 m`) on moist gully soil or nurse logs prior to erect caudex emergence.
- **`0.15–0.45` Short Emergent Caudex Fern:** Emergent fibrous caudex (`0.50–2.50 m` tall, `0.25–0.45 m` diameter) with `12–22` arching fronds and seasonal rufous crozier flushes.
- **`0.45–0.80` Mature Gully Tree Fern:** Reproductive columnar tree fern (`2.50–7.50 m` tall, `0.35–0.65 m` diameter) with `20–36` (`2.0–4.0 m`) tripinnate fronds, marginal bivalved sori, and marcescent skirt.
- **`0.80–1.00` Ancient Epiphyte-Cloaked Veteran:** Monumental multi-century gully veteran (`6.00–12.00+ m` tall, `0.50–0.80 m` flared caudex) cloaked in bryophytes, filmy ferns (*Hymenophyllum*), fork ferns (*Tmesipteris*), and fungi, retaining historical fire-char scars beneath living apical reflush.

*(Note: `ontogenetic_age_norm` is a procedural developmental stage index, not an asserted chronological age.)*

---

## 5. Biocultural Custodianship & Country Provenance

*Dicksonia antarctica* spans cool-temperate rainforest and wet-sclerophyll gully Countries across South-Eastern Australia including **Wurundjeri**, **Taungurung**, **Gunai/Kurnai**, and **Gadubanud** Country in Victoria, **Palawa / Lutruwita** Country in Tasmania, and **Yuin**, **Dharawal**, and **Bundjalung** Country across New South Wales and the Queensland border ranges.

This repository records Country attribution under **Social Permissive Commons (`SPC`)** with **Local Contexts TK/BC notice placeholders** (`TK_Notice_Open_To_Collaborate`, `BC_Notice_Biocultural_Provenance`) acknowledging Indigenous Cultural and Intellectual Property (ICIP)—including documented traditional food use of the starchy apical pith (*Komba'derk* / *Combadik* / *Garag* in Woiwurrung/Wurundjeri records)—without asserting community-authored TK labels absent direct First Nations co-design.

---

## 6. Repository Artifacts, Sealed Digests & Production Metrics (`ECO-WP-10A` + `ECO-WP-10B`)

| Artifact | Status | SHA-256 / Details |
|---|---|---|
| `synth.project.json`, `.gitignore` | Authored | Synth `synth.project/v1` descriptor |
| `.synth/bookmarks.json`, `.synth/jobs.json` | Authored | 12 biodiversity endpoints; 2 `.q42` compile jobs |
| `ontology/taxon.ttl` | Authored | `341c38cca3f28bcacc76c66207e7e5a1ec6d875d3c0b03660f392f21a0b9a065` (`29,105` bytes) |
| `ontology/index.ttl` | Authored | `84f47c76df8672c6049f8ef970538a7ce8445dff2c6a9d5f9b81acc736493dd4` (`7,041` bytes) |
| `dist/taxon.q42` | Sealed & SPARQL-verified | `0432c9d8951a3371b137779da61d2440845b4096f19e8bbd7f3fc6d357e4e92f` (`392` quins, `393` lex terms, `35,166` bytes) |
| `dist/index.q42` | Sealed & SPARQL-verified | `e59a480460bcc0d85cbeaaf135c1b9b8bf10faeb03b91fd79d942c4aee0acf38` (`100` quins, `93` lex terms, `8,852` bytes) |
| `source/dicksonia-antarctica.vibe` | Authored (`ECO-WP-10B`) | `38b7af5229d597fd6ebc21243d6796f61bdc60dc47efc7d860b8f52899b8d94d` (`528,505` bytes; `260` semantic parts) |
| `source/actuation.vibe` | Authored (`ECO-WP-10B`) | `9c0b6d45b96669cd7e5a19842e5bb76faba28a6c4a6dca95c80b814de515d0fc` (`12,674` bytes; `InstanceState64`, gully wind, VPD/fire, rhizosphere EMF/chemistry) |
| `dist/dicksonia-antarctica.hmc` | Sealed & Strict-Reopened | `58aa5fff40f0fb6ae84f5fdcfda2b39f4c7492bec0b069bb58699d3aff454b9c` (`38,861,088` bytes; `strict_replay_verified: true`) |
| `dist/dicksonia-antarctica.10d` | Exported (`production16`) | `cd90153a7aab6a5ebf04e3089fb847a87c720dda568e01222d6c492d3fe648d2` (`4,483,208` bytes; `121,662` verts, `221,064` tris) |
| `dist/dicksonia-antarctica-pbr.10d` | Exported (`production16`) | `4a75be532b21ce4771f571908c1053a4f7763a9846d93f2efee997eb09e43942` (`31,664,208` bytes) |
| `dist/dicksonia-antarctica-substrate.m64` | Exported (`strata`) | `8260ccee887c29a975376efa5ba6825125b5e58f4d3d8db7eeae306ee9fedbb0` (`16,512` bytes; `16×16` rhizosphere humic/phosphorus strata @ `-37.70, 145.65, 480 m`) |
| `dist/dicksonia-antarctica-field.emf` | Exported (`EMF v4`) | `4ef8207a8f28307189b5ee7cd5bab26d3fd7083006c9d84c627b0c1ce3238c27` (`1,777,088` bytes; rhizosphere `12.5/38 Hz` + PAR/NIR/RF `3×3×3` bricks) |
| `dist/receipt.json` | Authored (`ECO-WP-10B`) | Full production + strict reopen + native review receipt (`d41030f8e261e747ff750ca99e662529fd4fc704db4cadc4a8c04a4c372d3dab`, `7,156` bytes) |
| `previews/front-view-assumed.png` | Rendered (`2048×2048`) | `772137eafa5a37bd1957c730d2c22e040e3e28c84411b6e8c6f8ea9b74e70ced` (`466,984` bytes) |
| `previews/side-view-assumed.png` | Rendered (`2048×2048`) | `9cf090af4d07177dc907e4b8aeb6965063276de94e81a022e8767fe532dd92b8` (`450,248` bytes) |
| `previews/three-quarter-view-assumed.png` | Rendered (`2048×2048`) | `92ed7041701446cf1792dd5d8f1369e6ee03aec5921354a5dd22b6d040344022` (`492,336` bytes) |
| `previews/turnaround.png` | Rendered | `12783a585c2e866471549e460a4db5aa167902a920495da32f82fb9bfa6a778e` (`126,552` bytes) |
| `previews/blueprint.svg` | Rendered | `9f6dcce65d779d7de0fc5d254abb73b5a07f74e53db9b3a8173eb6f9e7a12eb2` (`88,661` bytes) |
| `previews/spectral-slice.png` | Rendered (`256×256`) | `901dd2708ad9348a3095a387e44b10ec9b6026dae83d96ce6569e74913e7c408` (`3,580` bytes) |
| `previews/caudex-albedo.png` | Synthesized (`256×256`) | `eb3884f73380f06c20b77378a232d02fc012e3f5cc4ad76b3a89dda85318d97b` (`39,969` bytes) |
| `previews/caudex-normal.png` | Synthesized (`256×256`) | `b34ecbe42554bf6862fc3231e0bc0f2b45eb56c696422fc2ac4a51f16b6ed1cb` (`60,473` bytes) |
| `previews/caudex-orm.png` | Synthesized (`256×256`) | `d2a67119e805ba194f0ed9405dedbe7b9dec916246d74f232bfb1b9d36644332` (`16,971` bytes) |
| `previews/review-receipt.json` | Sealed (`native-10d-preview/v1`) | `ad007e2504e91d610dbb158139efd418415105a77874c249c2321d76ac6e301c` (`3,540` bytes) |
| `dossier/claims.json` | Updated (`incomplete`) | `working-eco-wp-10b`; `TREE-09` passed, `TREE-03..08,10,11` partial; pending `ECO-WP-GATE` |

### 3D CAD Specimen Metrics (`dist/dicksonia-antarctica.10d`, Run `intenteco-dant-10b-r3`)
- **Bounds (`min` .. `max`, m):** `[-2.9554, -2.1180, -3.1679]` .. `[3.2745, 5.4627, 3.0761]` (`7.58 m` total vertical span including `-2.12 m` central anchoring root bundle, `5.46 m` above ground, `6.23 × 6.24 m` horizontal root-and-crown span)
- **Mesh Complexity:** `121,662` vertices, `221,064` triangles, `260` semantic `PO:*` / `ENVO:00005749` parts (`smooth` shading)
- **Organ Breakdown:**
  - **Subterranean Root-Base (`Order 0..4`):** Order 0 flared fibrous buttress skirt + `6` basal buttress lobes (`-0.35 m`); Order 1 central anchoring root bundle (`-2.12 m`) + `10` wide-spreading primary lateral cords (`r = 2.25–2.88 m`); Order 2 `24` bifurcating secondary lateral fans + `14` vertical sinker bundles (`-1.15` to `-1.90 m`); Order 3/4 `36` tertiary feeder rootlets (`y = -0.10..-1.22 m`).
  - **Mycorrhizal / Mycelial Network:** `16` interlocking cream-gold (`[0.93, 0.89, 0.76]`) and pale amber-ochre (`[0.84, 0.72, 0.48]`) mycelial hyphal cords (`y = -0.12..-1.35 m`, `r = 0.5–2.7 m`) + instanced arbuscular mycorrhizal vesicle/nodule clusters along feeder roots.
  - **Caudex, Crown & Reproductive Organs:** `2` internal non-woody core layers (`Dictyostele PO:0005707`, `SclerenchymaSheath PO:0005417`), `1` `4.2 m` spongy dark reddish-brown adventitious root-mantle caudex (`PO:0025004`) with `140` spirally arranged broken stipe stubs and `6` clinging emerald-olive bryophyte moss patches, `14` hanging golden-brown marcescent dead skirt fronds with `336` withered pinnae (`y = 2.25–4.02 m`), `8` central apical coiled rufous-hairy circinate crozier fiddleheads (`PO:0000035`, `y = 4.12–4.80 m`), `30` arching tripinnate frond rachises across `3` Fibonacci tiers (`1,800` sculpted serrated pinna blades), and `440` abaxial marginal bivalved sori (`PO:0025300`) along the outer fertile fronds.
