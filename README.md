Portfolio: https://atulkrohatgi.github.io  |  Play Cool Catch: https://atulkrohatgi.github.io/#play

<h1 align="center"> Atul Kumar Rohatgi 👋</h1>

<p align="center">
  <b>Senior HVAC &amp; Mechanical Engineer · Cleanroom &amp; Pharma HVAC Specialist · Python for Engineering Automation</b>
</p>

<p align="center">
  <a href="mailto:atulkrohatgi@yahoo.com">
    <img alt="Email" src="https://img.shields.io/badge/Email-atulkrohatgi%40yahoo.com-D14836?style=flat-square&logo=yahoo&logoColor=white">
  </a>
  <a href="https://www.linkedin.com/in/atul-kumar-rohatgi/">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Atul%20Kumar%20Rohatgi-0A66C2?style=flat-square&logo=linkedin&logoColor=white">
  </a>
  <a href="https://github.com/atulkrohatgi">
    <img alt="GitHub" src="https://img.shields.io/badge/GitHub-atulkrohatgi-181717?style=flat-square&logo=github&logoColor=white">
  </a>
</p>

---

## 🧊 About Me

I'm a Senior HVAC / Mechanical Engineer with **40+ years** of hands-on experience designing and commissioning HVAC, refrigeration, and cleanroom systems for commercial, industrial, and pharmaceutical facilities. I focus on **heat-load estimation, chilled-water plant design, AHU and duct sizing, and ISO 14644 / GMP cleanroom validation**, working to ASHRAE and ISHRAE standards.

Beyond drawings and spec sheets, I'm increasingly interested in **engineering automation** — building small, focused Python tools that take repetitive HVAC calculations off the engineer's plate. This GitHub profile is where those tools live.

> **Background:** HVAC design + refrigeration + cleanroom (pharma)
> **Stack:** Python · Streamlit · NumPy · matplotlib · pandas · AutoCAD · Revit MEP
> **Open to:** senior design-lead, project-management, and technical-tooling roles

---

## 🛠️ Tech &amp; Tools

**HVAC / Mechanical**
`Heat-load estimation` · `Psychrometrics` · `Chilled-water plants` · `VRV / VRF` · `DX & Refrigeration` · `Cleanroom design (ISO 14644)` · `Pharma GMP HVAC` · `IQ / OQ / PQ` · `Energy efficiency`

**Software**
![AutoCAD](https://img.shields.io/badge/AutoCAD-E51E25?style=flat-square&logo=autodesk&logoColor=white)
![Revit MEP](https://img.shields.io/badge/Revit%20MEP-005AAA?style=flat-square&logo=autodesk&logoColor=white)
![Carrier HAP](https://img.shields.io/badge/Carrier%20HAP-Load%20Calc-1B5E20?style=flat-square)
![MS Project](https://img.shields.io/badge/MS%20Project-217346?style=flat-square&logo=microsoft&logoColor=white)
![Primavera P6](https://img.shields.io/badge/Primavera%20P6-FA8334?style=flat-square&logo=oracle&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-modelling-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

**Programming**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-11557C?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

**Standards I work to**
`ASHRAE 55 / 62.1 / 90.1` · `ISHRAE` · `ISO 14644` · `WHO TRS` · `SMACNA` · `NBC` · `NFPA / IS Fire Codes`

---

## 🚀 Featured Project

### 📊 [Psychrometric Chart Calculator](https://github.com/atulkrohatgi/Psychrometric_chart)

A **web-based psychrometric calculator** built with Streamlit that computes moist-air properties and analyses **8 standard psychrometric processes**, plotting results on a full ASHRAE-style SI psychrometric chart.

**What it does**

Enter the dry-bulb temperature plus any **one** of: wet-bulb temperature, dew-point temperature, relative humidity, humidity ratio, or specific volume — the app returns all 9 air properties and a process arrow on the chart.

**Processes supported**

| # | Process | # | Process |
|---|---|---|---|
| 1 | Sensible Heating | 5 | Cooling &amp; Dehumidification |
| 2 | Sensible Cooling | 6 | Heating &amp; Humidification |
| 3 | Humidification | 7 | Evaporative Cooling |
| 4 | Dehumidification | 8 | Adiabatic Mixing |

**Chart features**

Saturation curve, constant RH lines (10 % – 90 %), constant WBT lines (5 °C – 30 °C), constant enthalpy lines (20 – 90 kJ/kg), constant specific-volume lines (0.78 – 0.94 m³/kg), SHF scale, alignment circle at 24 °C / 50 % RH, state-point markers, and process arrows.

**Tech stack**

`Python 3.11+` · `Streamlit ≥ 1.32` · `psychrolib ≥ 2.5` · `matplotlib ≥ 3.8` · `NumPy ≥ 1.26` · `pandas ≥ 2.1` · deployed via `Render`

**Repository structure**

```
Psychrometric_chart/
├── app.py            # Streamlit UI — two tabs, all inputs & validation
├── psychro_calc.py   # Core psychrometric calculations (psychrolib wrappers)
├── processes.py      # 8 process functions
├── psychro_chart.py  # Matplotlib chart with all background lines & SHF scale
├── requirements.txt  # Python dependencies
└── render.yaml       # Render deployment configuration
```

[![Repo](https://img.shields.io/badge/Repo-Psychrometric__chart-181717?style=for-the-badge&logo=github)](https://github.com/atulkrohatgi/Psychrometric_chart)
[![Made with Python](https://img.shields.io/badge/Made%20with-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Built%20with-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

## 🧭 What I'm Working On

- 🔧 Expanding the psychrometric tool with **multi-state process chaining** (e.g., AHU schematic → coil sizing → fan power) and report export to PDF.
- 📐 Building small **load-estimation utilities** that translate hand-calculation worksheets into validated Python notebooks.
- 📚 Studying **building simulation** (energy modelling workflows) to bring code-driven analysis into HVAC consulting.

---

## 📫 Get in Touch

Open to collaboration on **HVAC design tools, energy-modelling, and engineering-automation** projects.

- **Email:** [atulkrohatgi@yahoo.com](mailto:atulkrohatgi@yahoo.com)
- **LinkedIn:** [linkedin.com/in/atul-kumar-rohatgi](https://www.linkedin.com/in/atul-kumar-rohatgi/)
- **GitHub:** [github.com/atulkrohatgi](https://github.com/atulkrohatgi)

---

<p align="center">
  <i>“Engineering is the art of making things work — and the discipline of proving they will.”</i>
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=atulkrohatgi&show_icons=true&theme=default&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub stats" height="160">
  &nbsp;
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=atulkrohatgi&layout=compact&theme=default&hide_border=true" alt="Top languages" height="160">
</p>
