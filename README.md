# Containment-Gated Duty-Ramp Switchback for In-Service Water Innovation Rollout

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Water Treatment](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=water-treatment)

---

### Why We Invented This Technology
Docket: open problem #12275 from the problem list (no invention yet).

### The Innovation
## Abstract
A low-cost referee controller lets a water company put a switchable innovation (control strategy, dosing regime, side-stream unit, alert-driven dispatch) into live service from day one and scale it in time instead of in size. A machine-readable value stream map of the host asset supplies stage hold-ups, stock memory times and monitoring latencies. From these the controller computes a containment gate (can the existing asset absorb or divert a worst-credible fault before the compliance point?), sets randomised switchback blocks with burn-in, and ramps the innovation's duty fraction from 10% to 90% under pre-registered rules with hard-wired fallback to the incumbent. Evidence is stream-normalised, so later sites start higher on the ramp.

## Background & Prior Work
Water pilots are usually off-line rigs or before/after trials on one site. Results are confounded by weather and demand, reported in site-specific terms, and end with the kit removed while a business case waits for the next price-control cycle. Evidence-sharing schemes (ISO 14034 technology verification, innovation portals, shared test centres) transfer reports, not in-service proof.

The building blocks exist separately:
- **Switchback experiments** with burn-in after each switch are established for online marketplaces (Bojinov et al.; Hu & Wager).
- **Failure response time (FRT)** is used in direct potable reuse to size new engineered storage buffers (WateReuse 14-20; WRRF 12-06).
- **Simplex architectures** hand control to a baseline controller at a safety boundary.
- **Software canary releases** ramp exposure with automatic rollback.
- **Evolutionary Operation** (Box, 1957) learns from small perturbations in production.

None derives trial timing and permissible exposure from a value stream map of an existing water asset, or uses duty fraction as the scale-up variable.

## Competitive Landscape & Strategic Edge
Technology vendors, trial brokers, pay-on-success pilot schemes, national test centres and digital-twin suppliers all work to make a pilot more convincing, then leave adoption to a separate capital decision. Their blind spot is the hand-off itself. In value-stream terms the largest inventory sits between "pilot report" and "business as usual", where evidence waits and equipment is removed. The referee deletes that hand-off. It is vendor-neutral, sits beside existing SCADA without writing setpoints, and is cheap enough for an operations budget. Its edge is that regulatory caution becomes a computed margin (fault exposure versus existing buffer) that assurance teams can inspect instead of debate.

## Core Concept
**1. Stream map descriptor (SMD).** A YAML/JSON file encodes the host asset as a value stream map.
- **Material stream:** ordered stages i from switch point S (where the innovation engages) to compliance point C. Each has hold-up V_i, flow Q and a tanks-in-series number N_i (1 = fully mixed, ≥20 ≈ plug flow), giving τ_i = V_i/Q.
- **Stocks with memory:** biomass, filter loading, chemical residual, stored sewage, unrepaired-leak backlog. Each is recorded as inventory I_k and turnover flux F_k, giving memory time M_k = I_k/F_k (Little's law, the relation that gives lead time on a value stream map).
- **Information stream:** for each guard monitor, sampling interval Δs, analyser or laboratory turnaround Δa, logic latency Δd and actuator stroke Δv.

**2. Containment gate.** FRT = Δs + Δa + Δd + Δv for the slowest guard parameter. Innovation blocks are permitted only if one test passes:
- **(a) Divert/hold:** FRT ≤ γ·t10(M,C), with γ = 0.5. Here t10 is the time for the first 10% of a tracer to travel from monitor M to the last divert, recycle or hold point before C.
- **(b) Attenuation:** C_base + f·ΔC_wc·(1 − e^(−FRT/τ_d)) ≤ C_lim − m. Here f is the flow fraction through the innovation, ΔC_wc the worst-credible excursion (default: total loss of that stage's removal), τ_d the time constant of the mixed volume downstream, and m a margin (default 20% of C_lim − C_base).

If neither passes, the referee refuses to enable and lists the smallest change that would pass (shorter Δs, lower f, monitor moved upstream). This is the map's "kaizen burst". Other harms use the same form in other units: spill risk uses storm-tank headroom as the buffer, and crew-hours wasted on false alerts use a per-block cap.

**3. Block timing from the map.**
- Hydraulic carryover per stage is t95_i ≈ τ_i(1 + 2/√N_i). This is an approximation: 3τ for a mixed tank, tending to τ for plug flow.
- Burn-in b = max(Σ t95_i between S and the outcome sensor, 3·max M_k over stocks the innovation alters).
- Block length L = 24 h × ceil(max(2b, b + 24 h)/24 h). Each block then holds at least one full diurnal cycle of measurement, and at least half of it is usable.
- Burn-in data are excluded from effect estimation but still guard-monitored.
- If b > 7 d, time-slicing is inefficient and the multi-unit embodiment below applies.

**4. Duty-ramp randomisation.** Duty fraction d ∈ {0.10, 0.25, 0.50, 0.75, 0.90}.
- **Assignment:** within each window of 20 blocks, round(20d) go to the innovation by a permuted-block draw stratified by weekday/weekend. The seed's SHA-256 hash is published beforehand, so schedules cannot be cherry-picked.
- **Outcome:** Y_b is expressed per unit of stream throughput in the regulator's units (kWh/m³, mg/L at outfall, spill m³ per mm rainfall, night flow L/property/h).
- **Effect:** δ comes from Y_b = α + δZ_b + βX_b + ε_b (Z = arm; X = flow, temperature, rainfall). Significance comes from a randomisation test that re-draws the actual assignment scheme, which remains valid under autocorrelation.
- **Promotion one rung:** at least 4 innovation blocks at the current rung, and the upper 95% bound of every guard-metric effect (all blocks to date) below its non-inferiority margin.
- **Graduation to business as usual:** at d ≥ 0.50, the lower 90% bound of δ exceeds the pre-declared minimum worthwhile effect.
- **Demotion and revert:** one rung down on a guard-bound breach; immediate revert on any trip.
- **Holdback:** a permanent 10% of blocks stays on the incumbent after graduation and keeps measuring.

With L = 48 h the ramp takes roughly five to seven months (estimate).

**5. Fail-to-incumbent hardware.** An industrial edge computer or small PLC in a DIN enclosure reads tags read-only (OPC UA or Modbus TCP). It drives one energise-to-enable permissive relay that the site's existing PLC reads as "innovation enabled". A 1 s watchdog drops the relay on power, communications or software failure. Trip threshold = P95_incumbent + 0.5(C_lim − P95_incumbent). The referee never writes setpoints, and the utility's alarms and interlocks stay untouched.

**6. Duty-ladder stream map (visualisation).** The ledger renders to one SVG containing:
- process boxes and inventory triangles scaled by τ_i and M_k;
- information arrows labelled with latencies;
- exposure drawn as a filled bar against the buffer at C, so the gate margin is visible;
- the timeline ladder split into burn-in (non-value-adding) and measurement time;
- a block calendar coloured by arm, with effect intervals and the current rung.

Small multiples of these maps make sites comparable across companies.

**7. Transfer rule.** Each graduated site publishes δ with its SMD descriptors as ratios (FRT/t10, b/L, loading ratio, f). A new site starts at d = 0.50 if its descriptors fall inside the range spanned by at least 3 graduated sites and it passes its own gate. Otherwise it starts at 0.10. Shared learning thus buys a concrete time saving.

**Optional multi-unit embodiment.** Where memory is long (leak backlog, slow biomass shifts), the units are parallel lanes or district metered areas. Each gets a staggered randomised switch date (stepped-wedge), and d is the fraction of units switched. The risk is that fewer independent units give weaker inference, so graduation takes longer.

## Physics & Logical Feasibility
The gate uses standard reactor hydraulics. A mixed volume's response to a step lasting T is 1 − e^(−T/τ), and t10 is the tracer measure already used for disinfection contact tanks. Memory time as stock over flux is a mass balance. No new sensing is needed, because guard metrics use installed analysers. Where a parameter has only laboratory turnaround (days), the gate fails honestly unless an online surrogate (turbidity, conductivity, UV254, ammonia) is accepted.

Illustrative example (not measured): Δs 15 min, Δa 5 min, Δd 1 min and Δv 2 min give FRT 23 min. With τ_d = 3 h the attenuation factor is 1 − e^(−0.128) ≈ 0.12, so a fault on f = 0.25 of flow reaches about 3% of ΔC_wc at C.

Assumptions: the innovation is switchable without damage, switching transients are tolerable, and hold-ups are known within roughly ±20%.

## Implementation Readiness & Key Constraints
1. Write the SMD schema, gate calculator, scheduler and SVG renderer in open-source Python (about three months).
2. Build three referee boxes from catalogue parts, estimated US$1,500–3,000 each.
3. Bench-test against a simulated PLC and replayed historian data.
4. Deploy at one low-consequence site (aeration control on one lane, or pump scheduling) with the host's operational-technology security team.
5. Publish the ledger and maps.

Estimated total is under US$50,000 including labour, and any panel shop can build the box. Under Ofwat's Innovation Fund a water company must lead with the inventor as partner; the scope fits the Catalyst stream.

Constraints are hold-up data quality, read-only tag access and operational-technology change control. Products in contact with drinking water still need existing approvals (Regulation 31 in England and Wales). Tracer confirmation of t10 is advisable before drinking-water use.

## Utility & Purpose
The referee targets the three stated barriers:
- **Scale-up cost** falls because there is no separate demonstration plant or second installation. The first install is the service install, and exposure grows by duty fraction.
- **Utility caution** is met by a bounded, inspectable fault exposure and a relay that fails to the incumbent.
- **Shared learning** gains a common unit: effect per unit of stream throughput with site descriptors, which rewards publication with a faster start elsewhere.

Beneficiaries are operations and assurance teams, small vendors who cannot fund repeated pilots, regulators wanting comparable evidence, and customers through earlier reductions in energy use, leakage and spills.

## Potential Applications & Impact
Near-term uses:
- ammonia-based or model-predictive aeration control;
- chemical dosing optimisation;
- pump scheduling against tariff;
- pressure-management regimes;
- real-time control of sewer storage;
- side-stream treatment units with changeover valves;
- sensor-driven leak or blockage dispatch, where "innovation on" means acting on alerts.

The multi-unit form covers district-metered-area programmes.

More broadly, a library of published stream maps and effects becomes a sector evidence base that can support price-control business cases with randomised, in-service data. The same gate-and-ramp logic could transfer to district heating, gas networks and industrial effluent plants. It also gives researchers a standard way to run randomised operational experiments on live infrastructure, which is currently rare.

## Market/Adoption Feasibility (If Applicable)
Hardware is commodity, the software is open, and no cloud service is required. Per-site cost is a few thousand dollars plus one or two days of process-engineer time to write the SMD (estimate). The main barriers are operational-technology change control and assurance sign-off of the gate method. Adoption is eased because the referee adds a permissive input instead of modifying control logic, uses data the historian already holds, and produces output in performance-commitment units finance teams already use. A sector body or lead utility hosting the public ledger would accelerate uptake.

## Risk & Counterarguments
- **Not everything is switchable.** Linings, new assets and long-memory biological changes need the multi-unit form or fall out of scope.
- **Switching can itself disturb a process.** Burn-in monitoring detects this but does not prevent it.
- **Wrong hold-ups or optimistic worst-credible excursions give false assurance.** Defaults are therefore conservative and tracer checks are advised.
- **Low rungs yield few innovation blocks.** Early promotion rests on non-inferiority, not proven benefit.
- **Surrogate monitors may miss slow or unmonitored harms.**
- **Regulators may not accept time-sliced exposure for drinking water** without case-by-case agreement.
- **Vendors may resist publishing effects.**

## Open Questions & Future Research Directions
- What block-length and random-duration designs suit strongly diurnal and rainfall-driven streams?
- How should always-valid sequential bounds replace the fixed thresholds?
- How well do descriptor ranges predict transfer, and when should a hierarchical model replace the range rule?
- How should microbiological parameters without online surrogates be gated?
- Can memory times M_k be estimated automatically from historian step responses instead of entered by hand?
- What minimum number of districts gives useful stepped-wedge inference for leakage?
- Could regulators recognise a graduated ledger as evidence in performance-commitment reporting?

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis whose elements are individually known. The closest prior art is switchback designs with burn-in ([Hu & Wager](https://arxiv.org/abs/2209.00197)) and FRT-sized engineered storage for potable reuse ([WateReuse 14-20](https://watereuse.org/wp-content/uploads/2015/09/14-20.pdf)), plus Simplex fallback and software canary ramps. The new elements are:
1. burn-in and block length computed from stock/flux memory times in a machine-readable value stream map;
2. FRT tested against buffers already in an existing asset as a go/no-go gate for trial exposure, not for sizing new storage;
3. duty fraction as the pre-registered scale-up variable;
4. descriptor-keyed starting rungs for later sites.

Three searches found no water-sector use of these; the search was not exhaustive.

## References & Prior Art Checks
- Hu & Wager, "Switchback Experiments under Geometric Mixing": https://arxiv.org/abs/2209.00197
- "Robust and efficient multiple-unit switchback experimentation": https://arxiv.org/pdf/2506.12654
- WateReuse, Framework for Direct Potable Reuse (14-20): https://watereuse.org/wp-content/uploads/2015/09/14-20.pdf
- Guidelines for Engineered Storage for DPR (WRRF 12-06): https://carollo.com/publications/guidelines-for-engineered-storage-for-direct-potable-reuse/
- Adaptive, provably correct Simplex architecture: https://tugraz.elsevierpure.com/ws/portalfiles/portal/107870733/s10009-025-00779-0_3_.pdf
- From recall: Bojinov, Simchi-Levi & Zhao, "Design and Analysis of Switchback Experiments", Management Science (2023); Box, "Evolutionary Operation", Applied Statistics (1957); Rother & Shook, Learning to See (1999); ISO 14034.

**Prior art searched:**
1. `switchback experiment OR "randomized on-off" OR "alternating on/off" full-scale wastewater treatment OR water distribution control strategy trial washout hydraulic residence time`. Used the arXiv switchback papers above; no water-sector trial was found.
2. `"canary deployment" OR "progressive rollout" OR "simplex architecture" water treatment plant process control automatic fallback to baseline controller in-service trial`. Used the TU Graz Simplex paper; the other hits were software-only, including a canary-instance patent (https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9712411).
3. `"failure response time" "engineered storage buffer" direct potable reuse off-spec water diversion monitoring`. Used WateReuse 14-20, WRRF 12-06 and the EPA 2017 Potable Reuse Compendium (https://www.epa.gov/sites/default/files/2018-01/documents/potablereusecompendium_3.pdf).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/containment-gated-duty-ramp-switchback-for-in-service-water-innovation-rollout)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-containment-gated-duty-ramp-switchback-for-in-service-water-innovation-rollout)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-containment-gated-duty-ramp-switchback-for-in-service-water-innovation-rollout)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Containment-Gated-Duty-Ramp-Switchback-for-In-Service-Water-Innovation-Rollout.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Containment-Gated-Duty-Ramp-Switchback-for-In-Service-Water-Innovation.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Containment-Gated-Duty-Ramp-Switchback-for-In-Service-Water-Innovati.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ZBmh5CcrDLYW2CpSxJK-7cozC-HLktG56AqBthHbQVg)
- [View Implementation Guide on Arweave](https://arweave.net/TPOfV-fRfLdLg7biubmdAIashVR6hYf1lA-ROmVH51w)

**Suggested Citation:**
> Unpatentable.org (2026). *Containment-Gated Duty-Ramp Switchback for In-Service Water Innovation Rollout.* Defensive Publication Series.
> https://unpatentable.org/innovation/containment-gated-duty-ramp-switchback-for-in-service-water-innovation-rollout

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Water Treatment",
  "published": "2026-12-10",
  "arweave_main_tx": "ZBmh5CcrDLYW2CpSxJK-7cozC-HLktG56AqBthHbQVg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "TPOfV-fRfLdLg7biubmdAIashVR6hYf1lA-ROmVH51w",
  "value_unlocked": "$64B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
