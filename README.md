<!--
  PROFILE README — lives in the special repo YOUR-HANDLE/YOUR-HANDLE (repo name must match your username exactly, public, with this README.md at the root).
  Find-and-replace before publishing:  YOUR-HANDLE · YOUR-LINKEDIN
  Lines marked ✍️ are the ones the rubric's "authentic voice" criterion cares about — rewrite them in your own words.
  MINDEF/SAF lines are kept to what is already on your CV. Check that public descriptions fit your scholarship/service obligations.
-->

<p align="center">
  <img src="./assets/banner.svg" alt="Loon Wei Foo — conflict data, political economy, defence and security policy" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/loon-wei-foo-631308330/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:"><img src="https://img.shields.io/badge/Email-1F2937?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/New_York_·_London_·_Singapore-14304D?style=flat-square" alt="New York, London, Singapore">
  <img src="https://img.shields.io/badge/English_·_Mandarin_·_Indonesian_·_French_(beginner)-555?style=flat-square" alt="Languages">
</p>

### Hi, I'm Loon Wei Foo 👋

I'm doing an MA in Quantitative Methods in the Social Sciences at **Columbia**, after a BSc in PPE with Social Data Science at **UCL**, service as an officer in the Singapore Armed Forces, and an internship at Singapore's **Ministry of Defence**.

---

## 🔭 Research: measuring conflict and accountability where data is thin

> I build reproducible data pipelines and statistical tests for questions in defence, security and political economy, with a focus on Southeast and East Asia, where data is scarce, biased or politically contested.

<!-- ✍️ The five paragraphs below follow the problem → set-up → approach → what I've done → what's next structure.
     They are drafted from your projects. Read them aloud and rewrite any sentence that doesn't sound like you. -->

Governments decide where to send patrols, how to read a neighbour's intentions and whether voters will tolerate hard times on the basis of data. In defence and security, that data is often the weakest link. Conflict events are reported unevenly, so violence in remote or censored places goes uncounted. Opinion surveys are rarely connected to the conditions respondents actually live in. And much of what shapes regional security, such as informal networks and quiet coordination between states, never appears in a dataset at all. Weak inputs produce confident but wrong conclusions, and in this field wrong conclusions are costly.

Existing work tends to fall into two camps. Qualitative policy analysis captures nuance but is hard to test or reproduce. Quantitative studies often borrow theories built on Western democracies and rely on one-off scripts nobody else can rerun. I try to keep the strengths of both. I link independent sources (event data, surveys, official statistics) through code anyone can rerun. I test established theories in places where they have rarely been tested. And I report what fails to hold up as clearly as what does.

Three methods run through this work. The first is **deterministic data engineering**: API clients that pull conflict event data from the Uppsala Conflict Data Program (UCDP) and join it to World Bank indicators using transparent arithmetic rather than model-based classification, so every figure traces back to a source record. The second is **survey–administrative linkage**: matching survey respondents to the economic conditions of the state they live in, then estimating fixed-effects logit models with standard errors clustered by state, including corrections for having few clusters. The third is **privacy by design**: keeping sensitive data, such as a user's location, on paths that no AI component can see.

My UCL dissertation linked World Values Survey and Asian Barometer respondents to state-level unemployment in Malaysia. Rising unemployment lowers support for the incumbent, but two effects the literature leads you to expect do not appear once the test is specified correctly: losses outweighing gains, as Prospect Theory predicts, and ethnic moderation under the New Economic Policy.<sup>[1]</sup> I built `ucdp-toolkit`, a Python client for the UCDP API, which had none. Its analysis layer produces monthly fatality series, population-adjusted rates and distance-based exposure measures.<sup>[2]</sup> With co-authors, I am writing a paper arguing that East Asian cooperation runs through issue-specific networks anchored by outside powers, not region-wide institutions. I co-wrote its Southeast Asia section on CPTPP, RCEP and the Chiang Mai Initiative.<sup>[3]</sup> I also built paired IoT keychains with a Gemini-powered companion, whose SOS alerts never pass through the language model.<sup>[4]</sup>

Together, this work shows that careful linkage and honest testing can turn thin, contested data into evidence that survives scrutiny, including evidence that a popular theory does not travel. Next, I am reusing the UCDP pipeline to study whether exposure to political violence shapes political attitudes, starting with Kenya and Afrobarometer survey data before scaling to the rest of Africa. With classmates at Columbia, I am also modelling maritime patrol allocation as a multi-armed bandit problem, using reports of piracy and attacks on shipping. The aim throughout is analysis a defence policymaker could act on and defend.

<!-- Figure: once you've run examples/kenya_monthly_fatalities.py in ucdp-toolkit, uncomment:
<p align="center">
  <img src="https://raw.githubusercontent.com/YOUR-HANDLE/ucdp-toolkit/main/docs/img/kenya_monthly_fatalities.png" alt="Monthly conflict fatalities in Kenya by type of violence" width="80%"><br>
  <sub><i>Monthly conflict fatalities in Kenya by type of violence, built with ucdp-toolkit from UCDP event data.</i></sub>
</p>
-->

<sub>
[1] <a href="https://github.com/LoonWeiFoo/malaysia-economic-voting">Retrospective Economic Voting in Malaysia</a>, UCL undergraduate dissertation (POLS0102) ·
[2] <a href="https://github.com/LoonWeiFoo/ucdp-toolkit">ucdp-toolkit</a>, Python package ·
[3] <a href="./writing/east-asia-regionalism.md">Reordering East Asian Governance</a>, co-authored, in preparation ·
[4] <a href="https://github.com/LoonWeiFoo/LDRSharedPet">Shared LDR Pet</a>, Columbia AIoT course project
</sub>

---

## 📌 Projects

**[ucdp-toolkit: Python access to the Uppsala Conflict Data Program](https://github.com/YOUR-HANDLE/ucdp-toolkit)**<br>
A Python client for UCDP's conflict event API, which had none, plus an analysis layer that turns raw events into monthly series, population-adjusted fatality rates and local exposure measures.<br>
`Python` `pandas` `requests` `pytest` `GitHub Actions`

**[Retrospective Economic Voting in Malaysia](https://github.com/LoonWeiFoo/malaysia-economic-voting)**<br>
Do Malaysian voters punish incumbents for hard times? Linking survey respondents to state unemployment, I find they do, but losses don't outweigh gains and ethnicity doesn't change the effect.<br>
`R` `fixest` `marginaleffects` `clubSandwich`

**[Reordering East Asian Governance](./writing/east-asia-regionalism.md)**<br>
A co-authored paper arguing that East Asian cooperation runs through issue-specific networks anchored by outside powers, not region-wide institutions. I co-wrote the Southeast Asia section.<br>
`International political economy` `Comparative regionalism`

**[Shared LDR Pet: keychains for long-distance relationships](https://github.com/LoonWeiFoo/LDRSharedPet)**<br>
Paired ESP32-S3 keychains that share mood and presence through one AI pet, built so that SOS alerts and location data never pass through the language model.<br>
`ESP32-S3` `MicroPython` `Firebase` `Gemini API` `BLE`

---

## 💼 Experience

| | Role | |
|---|---|---|
| 🇸🇬 | **Project Officer (Intern), Ministry of Defence, Singapore** · Jun–Aug 2025 | Researched military drone proliferation and typology in Southeast Asia, including an industry-wide survey of emerging defence technology at Echelon 2025. Wrote safety and risk assessments for drone experimentation, and research on long-term strategic planning. |
| 🎖️ | **Officer, Singapore Armed Forces** · 2022–2023 | Commissioned officer, 1st Commando Battalion. Organised the SAFTI International Cadets' Conference: 96 delegates from 17 countries over 5 days. |
| 🥾 | **Vice-President, UCL Hiking Club** · 2025– | Grew membership 250% to 2,100 and trained a core group of 100 walk leaders |

<sub>Singapore Armed Forces Merit Scholar</sub>

---

## 🎓 Education

- **Columbia University**: MA, Quantitative Methods in the Social Sciences (Data Science focus) · 2026–
- **University College London**: BSc PPE with Social Data Science · 2023–2026 · First Class in Years 1 and 2
- **MIT**: MicroMasters in Data, Economics and Design of Policy (International Development) · 2025. Covers randomised evaluations, data analysis for social scientists, and political economy of development.
- **Stanford University**: Summer visiting student · 2024 · CS106A Programming Methodology

---

## 🧰 Toolkit

**Analysis**&nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4B8BBE?style=flat-square)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![fixest](https://img.shields.io/badge/fixest-276DC3?style=flat-square)

**Building**&nbsp;
![Espressif](https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Methods**&nbsp; causal inference and randomised evaluation design · fixed-effects and logit models · multilevel regression and post-stratification (MRP) · cluster-robust inference (incl. CR2 small-cluster corrections) · average marginal effects · survey sampling · survey–administrative data linkage · machine learning in Python · API design

---

## ✍️ Other writing

- **"Striving for a world without Nuclear Weapons"**: co-authored as a student representative at Student/Youth Pugwash. <!-- TODO: link if published online -->
- **Selected essays (UCL):** *Japan's 1% Policy: why Japan pursued rapid remilitarisation* · *Estimating support for redistribution in British local authority areas* (data report) · *Safeguards against financial exploitation in Singapore's Vulnerable Adults Act*
- [Career reflections](./writing/): short pieces on events and what I took from them.

---

## 🏔️ Beyond the screen

Ultra-trail runner (Ultra Trail de Marão, 62.5 km and 4,100 m of climbing), triathlete (BUCS Sprint Triathlon 2025), Budapest Marathon finisher, judoka, and a travel sketchbook that comes on every trip. ✍️ *[Optional: one line on what endurance sport has taught you about long, uncertain projects.]*

---

## 📫 Get in touch

I'm interested in research-analyst roles in defence, security and conflict analysis. ✍️ *[Name the kinds of organisations, e.g. think tanks, government research units, risk consultancies.]* The best way to reach me is [LinkedIn](https://www.linkedin.com/in/loon-wei-foo-631308330/) or [email](mailto:).

<details>
<summary>📊 GitHub activity</summary>
<br>

<!-- github-readme-stats public instance can rate-limit; if cards fail to load, self-host it (Vercel) per the project's README -->
<img height="150" src="https://github-readme-stats.vercel.app/api?username=YOUR-HANDLE&show_icons=true&hide_border=true&theme=transparent" alt="GitHub stats">
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR-HANDLE&layout=compact&hide_border=true&theme=transparent" alt="Top languages">

</details>

