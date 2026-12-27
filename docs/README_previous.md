<p align="center"><img src="../docs/banner.svg" alt="Renovation Savings" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"></p>

<p align="center">
<img src="../docs/media/House-energy-saving-dummy-model.png" width="70%" alt="Running locally" title="Running locally">
<br><sub>Running locally</sub></p>

## At a glance

```mermaid
flowchart LR
n0["Cost and savings sliders"] --> n1["Yearly saving with price rise"]
n1["Yearly saving with price rise"] --> n2["Break-even year"]
classDef s fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#111827
class n0,n1,n2 s
```

**Sliders for renovation cost and savings, showing when a renovation pays for itself.**

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Limits

A simple demo, not an energy simulation.

---

The earlier, longer notes are kept in [docs/README_original.md](../docs/README_original.md).
