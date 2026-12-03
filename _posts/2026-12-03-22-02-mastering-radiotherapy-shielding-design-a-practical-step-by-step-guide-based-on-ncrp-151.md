---
layout: post
title: Mastering Radiotherapy Shielding Design – A Practical Step-by-Step Guide Based on NCRP 151
subtitle: From workload to verification – essential principles for medical physicists
cover-img: /assets/img/crag_chatbot_local_spc_agent_cover1.png
thumbnail-img: /assets/img/radiotherapy_vault_shielding_layout.png
share-img: /assets/img/radiotherapy_vault_shielding_layout.png
tags: [medical physics, radiotherapy shielding, NCRP 151, vault design, linac shielding, ABR certification, AERB guidelines]  
author: Kayhan Kaptan - Medical Physics, Quality Control, Data Science and Automation
---

[![](/assets/img/radiotherapy_vault_shielding_layout.png)](https://www.youtube.com/channel/UCWkX7E-ImVbf0O3ocAW51wg)

Every medical physicist involved in linac commissioning or facility planning must master shielding calculations. Whether you're preparing for the ABR certification or submitting a design to the AERB, the principles of NCRP 151 form the backbone of a safe, compliant vault. This article breaks down the entire process – from initial inputs to final verification – so you can approach any shielding problem with confidence.

## Step 1: Define the Design Goal (P)

Shielding begins with the person on the other side of the wall. NCRP 151 sets a **weekly dose equivalent** (P) that the barrier must not exceed. This is a planning value, usually set below regulatory limits.

- **Controlled area** (e.g., control room, engineer offices): P = 0.1 mSv/week = 5 mSv/year  
- **Uncontrolled area** (public spaces, corridors, parking lots): P = 0.02 mSv/week = 1 mSv/year  

In India, the AERB prescribes its own limits, which may differ slightly. Always check the local regulation.

## Step 2: Determine Occupancy (T)

The occupancy factor reflects the fraction of the week a person is present in the protected area. Typical values range from 1 (offices, reception) to 1/8 (restrooms, doors). Be diligent – a corridor next to the vault may have T = 1/5, but a nearby playground might be lower. The effective design goal becomes **P / T**.

## Step 3: Establish the Workload (W)

Workload is the total dose delivered at 1 m from the target in one week. NCRP uses 450 Gy/week as an example (30 patients × 3 Gy/fraction × 5 days), but **your facility must calculate its own figure**. Include everything: patient treatments, QA, physics checks, and engineering work. Be generous yet realistic. A higher workload means thicker walls, but underestimating can lead to costly retrofits.

## Step 4: Assign Use Factors (U)

Use factor is the fraction of beam time aimed at a given barrier. For a conventional linac, the four cardinal angles each have U ≈ 0.25. NCRP offers tables for other gantry angles. For leakage and patient scatter, U is always 1 because these sources reach the walls regardless of gantry position.

## Step 5: Measure Distance (d)

Dose falls as 1/d². For primary barriers, measure from the target to a point 0.3 m beyond the barrier. For leakage and scatter, measure from the isocenter to that same point. The extra 0.3 m accounts for the person’s depth inside the shielded area.

## Step 6: Calculate Required Transmission (B)

The fundamental shielding equation:

\[
B = \frac{P \cdot d^2}{W \cdot U \cdot T}
\]

This gives the fraction of radiation that must be transmitted through the barrier to meet the design goal.

## Step 7: Convert B to Thickness

Use **tenth‑value layers (TVL)**. Because the beam is not monoenergetic, employ both TVL₁ (first TVL) and TVLₑ (equilibrium TVL). For concrete, TVL values are tabulated in NCRP 151 for 6 MV, 10 MV, 15 MV, 18 MV, etc.

\[
\text{Thickness} = n \cdot \text{TVL}_1 + (\text{required number of TVLs beyond the first}) \cdot \text{TVL}_e
\]

where \( n = -\log_{10}(B) \).

## Step 8: Design Each Barrier Type

### Primary Barrier
The useful beam is most intense. Use full workload (W), appropriate use factor (usually 0.25), and occupancy of the area behind. The barrier must also be **wide enough**: take the diagonal of the largest field at the distance of the barrier, add 30 cm on each side at the far end.

### Secondary Barrier – Leakage
Assume head leakage is ≤ 0.1% of the useful beam. Use \( B = P \cdot d^2 / (10^{-3} \cdot W \cdot T) \). For IMRT treatments, multiply workload by an **IMRT factor** (typically 2–5) because the machine runs more MUs for the same patient dose. TBI also increases leakage workload.

### Secondary Barrier – Patient Scatter
Scatter depends on field size, scattering angle, and energy. Use the scatter fraction tables from NCRP 151. The key factor is the angle: at 90° the scatter is weak (mean energy ~0.2–0.3 MeV), but at small angles near the primary barrier it is more penetrating.

### Combining Leakage and Scatter (Two‑Source Rule)
If the thicknesses needed for leakage and scatter differ by more than a TVL, use the larger. If they are similar, add one half‑value layer to the larger.

## Step 9: Handle Neutrons and Capture Gammas (Above 10 MV)

Above 10 MV, photons can knock neutrons out of the head and walls. Neutrons travel down the maze, and when captured they produce capture gammas. The door must stop both.

- **Neutron fluence** at the inner maze entrance depends on machine neutron source strength (Qₙ) and room surface area.
- **Capture gamma** equation follows from neutron capture in the maze wall.
- Typical maze length is 5–8 m to allow neutrons to thermalize.
- Door construction: borated polyethylene (slows neutrons) + lead (attenuates capture gammas) + steel cladding.

## Step 10: Penetrations, Ducts, and Service Lines

Every vault needs openings for cables, cooling, air conditioning, etc. Never place a penetration through a primary barrier. Use bends or angles (20–45°) so no straight path exists. Conduits should be small (≤5 cm diameter) and shown on construction plans.

## Step 11: Consider Skyshine and Groundshine

If the roof is thin, radiation can scatter off the air back to ground level (skyshine). Similarly, radiation can leak under walls through the floor slab (groundshine). NCRP provides equations to estimate these contributions. A thin roof may require extra shielding if nearby buildings are tall.

## Step 12: Verification and Survey

During construction, check barrier locations, widths, concrete density, and embedded metals. After installation, test interlocks, survey head leakage, primary barriers (at highest energy and dose rate), and secondary barriers (with a phantom). Convert instantaneous dose rate to weekly time‑average using:

\[
\text{Weekly dose} = \text{Inst. dose rate} \times \frac{W \cdot U}{\text{Output at 1 m}}
\]

Compare with P. Write a final report for the regulatory body.

## Example: Putting It All Together

Consider an 18 MV primary wall facing an uncontrolled parking lot (T = 1/40, P = 0.02 mSv/week). With W = 450 Gy/week, U = 0.25, and d = 5 m, we find B ≈ 4.4×10⁻³. TVL₁ and TVLₑ for 18 MV concrete give a thickness of about 2.1 m. That matches typical designs.

For a secondary wall behind a staff office (controlled area, P = 0.1 mSv/week), leakage and scatter must be combined. The two‑source rule often shows that leakage dominates, especially with IMRT.

## Final Thoughts

Shielding design is a team effort – involve the physicist, architect, and shielding consultant early. Document every assumption (P, T, W, U, d, concrete density). Use NCRP 151 as your primary reference, but adapt to local regulations like AERB.

Mastering these steps will not only help you pass your certification exams (ABR, CMPI, etc.) but also ensure a safe, efficient radiotherapy vault that serves patients and staff for decades.

---

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kaptan Data Solutions</title>
    <style>
        .citation {
            background-color: #f3e8ff;
            border-left: 4px solid #8b5cf6;
            padding: 20px;
            margin: 20px 0;
            border-radius: 8px;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.6;
        }
        .citation h3 {
            color: #6b21a8;
            margin-top: 0;
        }
        .citation a {
            color: #7c3aed;
            text-decoration: none;
        }
        .citation a:hover {
            text-decoration: underline;
        }
        .expertise-list {
            margin: 15px 0;
        }
        .hashtags {
            font-weight: bold;
            color: #7c3aed;
            margin-top: 15px;
        }
    </style>
</head>
<body>
    <div class="citation">
        <h3>🔍 Discover Kaptan Data Solutions — your partner for medical-physics data science & QA!</h3>

    <p>We're a French startup dedicated to building innovative web applications for <strong>medical physics, and quality assurance (QA)</strong>.</p>

    <p>Our mission: provide hospitals, cancer centers and dosimetry labs with powerful, intuitive and compliant tools that streamline beam-data acquisition, analysis and reporting.</p>

    <p>
      <a href="https://kaptandatasolutions.github.io/">🌐 Explore all our medical-physics services and tech updates</a><br>
      <a href="https://kaptan-data-solutions.app/">💻 Test our ready-to-use QA dashboards online</a>
    </p>

    <p><strong>Our expertise covers:</strong></p>
    <div class="expertise-list">
      📊 Interactive dashboards for linac performance & trend analysis<br>
      🔬 Patient-specific dosimetry and image QA (EPID, portal dosimetry)<br>
      📈 Statistical Process Control (SPC) & anomaly detection for beam data<br>
      🤖 Automated QA workflows with n8n + AI agents (predictive maintenance)<br>
      📑 DICOM-RT / HL7 compliant reporting and audit trails
    </div>

    <p>Leveraging advanced Python analytics and n8n orchestration, we help physicists automate routine QA, detect drifts early and generate regulatory-ready PDFs in one click.</p>

    <p>Ready to boost treatment quality and uptime? Let’s discuss your linac challenges and design a tailor-made solution!</p>

    <div class="hashtags">
      #MedicalPhysics #Radiotherapy #LinacQA #DICOM #DataScience #Automation
    </div>

    <p><a href="https://kaptandatasolutions.github.io/submit-project/">Request a quote</a></p>
        
        <p>Get in touch to discuss your specific requirements and discover how our tailor-made solutions can help you unlock the value of your data, make informed decisions, and boost operational performance!</p>
        
        <div class="hashtags">
            #DataScience #Automation #Python #n8n #Streamlit #DataAnalysis #AI #Visualization
        </div>
        
        <p><a href="https://www.kaptan-data-solutions.app/contact/">Submit your project brief and receive a proposal</a></p>
    </div>
</body>
</html>