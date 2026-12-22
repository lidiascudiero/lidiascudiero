# Hi there, I'm Lidia! 👋 🧠

### **Neuro-Data Scientist | Bridging Human & Machine Intelligence**

I am a **Data Scientist** with a unique background in **Cognitive Neuroscience**. My approach to **AI** is deeply rooted in the study of **complex systems**: I don't just see rows of data; I see **behavioral patterns**.I treat **data** as a dynamic signal to be decoded and make it **actionable**.

---

##  The "Neuro" edge
Leveraging my background in **Cognitive Neuroscience**, I treat data as a dynamic signal with a rigorous experimental mindset:
- **Behavioral profiling:** Treating machine telemetry as a proxy for system "health behavior."
- **Pattern recognition:** Identifying hidden "rhythms" in noisy, high-volume datasets.
- **Explainability (XAI):** Making complex models transparent and actionable for human stakeholders.
- **End-to-end ML pipelines** From raw, noisy data preprocessing to modeling, tuning, explainability and interactive visualization
- **Applied AI and prototyping:** Translating AI models and research concepts into functional prototypes, interactive demos, and practical applications.

[![HOW DID I MOVE FROM NEUROSCIENCE TO AI?](https://img.shields.io/badge/HOW_DID_I_MOVE_FROM_NEUROSCIENCE_TO_AI%3F-6A5ACD?style=for-the-badge&logo=readme&logoColor=white)](https://lidiascudiero.github.io/research-journey.html)

##  Featured projects

| Project | Challenge and data | Tech stack (algorithms and tools) | Impact and knowledge discovery |
| :--- | :--- | :--- | :--- |
| **[Predictive Maintenance for Urban Mobility](https://github.com/lidiascudiero/predictive-maintenance-afcs-case-study)** | **7.5M Telemetry Logs.** Transitioning  gates from "fail-and-fix" to proactive maintenance. | **ML:** XGBoost, CatBoost, LightGBM, RF. <br> **DL/TS:** LSTM, MiniRocket, sktime. <br> **XAI:** SHAP. | Built a **Stakeholder Dashboard** (Streamlit/Plotly). Isolated **maintenance noise** from operational stress for **Root-Cause Analysis**. |
| **[Normative Graph-RAG for Aerospace Compliance](https://github.com/lidiascudiero/normative_graph_rag_aerospace)** | **Aerospace Standards (ECSS).** Overcoming semantic ambiguity and deontic rigidity (SHALL/SHOULD) in complex regulatory frameworks. | **Data Engine:** NetworkX, ChromaDB.<br>**ML/LLM:** LangChain, Hugging Face (Qwen2.5), Sentence-Transformers.<br>**Visuals:** Streamlit, Pyvis. | Developed a **Hybrid RAG Pipeline** merging semantic vector search with a **Normative Document Graph**. Built an interactive **Sub-graph Explorer** ensuring **grounded retrieval** and resolving topological normative cross-references. |
| **[Wearable stress and affect: interpretable physiological ML](https://github.com/lidiascudiero/stress_physio_predictions)** | **WESAD multimodal recordings from 15 participants.** Classifying baseline, stress, and amusement from wrist and chest signals while investigating individual variability and subjective experience. | **Signal Processing:** NumPy, Pandas, SciPy. <br> **ML:** Logistic Regression, Random Forest, XGBoost, LightGBM, MLP; nested LOSO validation. <br> **Interpretability:** Monte Carlo Shapley, beeswarm/waterfall plots, PDP, ALE. <br> **Statistics and visuals:** Spearman, paired bootstrap, Matplotlib, Seaborn. | Built a **subject-independent benchmarking pipeline** connecting physiological features, **self-reports**, and model reliability. Exploratory **late fusion reached 73.3% balanced accuracy** on the three-class task; wrist logistic regression reached **90.3% on stress/non-stress**. Investigated **feature redundancy, modality contributions, and prediction abstention**, distinguishing laboratory performance from real-world validity. |
| **[NeuroVision MRI](https://github.com/lidiascudiero/NeuroVision-MRI)** | **Multimodal Brain MRI** (Medical Segmentation Decathlon Task01). **Automated glioma segmentation**, **radiomic analysis** and **neuroanatomical mapping**. | **Deep Learning**: PyTorch, MONAI. Neuroimaging: NiBabel, SimpleITK, SRI24. Radiomics: PyRadiomics. 3D **Visualisation**: NiiVue, Three.js, React. **Deployment**: Cloudflare Pages. | Developed an end-to-end **3D MRI research pipeline** with **interactive anatomical visualisation** and **quantitative evaluation**. Achieved **88.5% mean whole-tumour Dice** across 72 internal test scans, with **exploratory radiomic and segmentation analyses**. |
| **[EU Diagnostic Imaging Market Analysis](https://github.com/lidiascudiero/powerbi_imaging)** | **Eurostat Healthcare Data (CT, MRI, PET).** Analyzing examination volumes across 8 European markets to guide contrast agent portfolio strategy. | **Data Engine:** Python (Pandas, SciPy). <br> **BI & AI:** Power BI (DAX, Key Influencers). <br> **Forecasting:** Exponential Smoothing. | Delivered an interactive **Executive Intercative Report**. Applied **Z-score anomaly detection** to isolate COVID-19 reporting noise. Identified the **Italian penetration gap** and structural shifts toward **MRI/PET diagnostics** for strategic commercial planning. |
| **[Alzheimer’s Clinical Support System](https://github.com/lidiascudiero/neurodiagnostics_clinical_support_system_for_alzheimer_s_prediction)** | **Medical Diagnostics.** Early detection of dementia using clinical and lifestyle datasets. Addressing **class imbalance** and **demographic biases**. | **ML:** LightGBM (Baseline vs Fin-etuned), CatBoost, XGBoost, Random Forest. <br> **XAI:** SHAP (Waterfall Plots). <br> **Visuals:** Streamlit, Plotly (Radar Charts). | Developed a **Diagnostic Support Dashboard**. Prioritized **Clinical Integrity** by selecting  baseline LightGBM over fine-tuned variant and reducing overfitting for **superior generalizability**. Visualized **Patient Profile vs. Population Benchmarks** to facilitate evidence-based clinical decisions. |
| **[Motor Imagery BCI: Decoding Neural Intentions](https://github.com/lidiascudiero/motor_imagery_BCI_decoding-_neural_intentions)** | **Brain-Computer Interface.** Decoding motor imagery from EEG signals using the BCI Competition IV-2a dataset. | **Neuroscience & Signal Processing:** MNE-Python, ICA, CAR, band-pass filtering. <br> **ML:** CSP, LDA, scikit-learn,Riemannian Geometry. <br> **Deep Learning:** EEGNet, Braindecode, TensorFlow/Keras, PyTorch. <br> **Deployment:** Streamlit, PyLSL. | Developed an **EEG-based BCI pipeline** integrating  **signal preprocessing, artifact mitigation**, classical machine learning, deep learning, and Riemannian geometry. Implemented **binary and four-class motor imagery decoding**, cross-subject and cross-session evaluation, and interactive Streamlit **demos**. Visualized  **CSP spatial patterns and EEG topographies ** to investigate the **physiological plausibility** of learned features around sensorimotor regions (C3/C4). |
| **[Shelter Intelligence: Adoption Optimization](https://github.com/lidiascudiero/dog_shelter_outcomes)** | **Social AI.** Identifying demographic and intake factors influencing animal adoptability. | **Clustering:** K-Means,DBSCAN,Hierarchical . <br> **Classification and Regression:** Random Forest, Decision Trees, KNN, SVM, LinearRegression. | Analyzed factors impacting **stay duration** and **adoption outcomes** to optimize resource allocation in shelters. |
| **[NeuroPsy-Research Archive](https://github.com/lidiascudiero/neuropsy-research-archive)** | **Behavioral Data Modeling and Experimental Design.** Mapping clinical traits to cognitive and perceptual performance and body perception. | **PsyToolkit**, SPSS, Excel. <br> **Paradigms:** Posner Task, Memory Task, Shelf Task, ECR- 12, AST, STA-Y2,LCSQ, BDS | Engineered **automated scoring** for **clinical scales** and **biometrics**. Validated **"Healthy is Up"** metaphor via **spatial categorization and BMI correlations**. Mapped **attachment style-driven biases** in attention (Posner), memory (Old-New), and social interpretation (AST) |
---

## Currently developing

[![Fitness Analytics Project](https://img.shields.io/badge/FITNESS_ANALYTICS_PROJECT-2E8B57?style=for-the-badge&logo=python&logoColor=white)](https://lidiascudiero.github.io/project-fitness-analytics.html)

---

##  Tech stack and libraries

### **Programming and core Data Science**
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![R](https://img.shields.io/badge/r-%23276DC3.svg?style=for-the-badge&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CC0000?style=for-the-badge&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=white)

### **ML, AI and NLP**
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![sktime](https://img.shields.io/badge/sktime-blue?style=for-the-badge&logo=python&logoColor=white)
![SpaCy](https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-green?style=for-the-badge&logo=python&logoColor=white)

### **Generative AI and LLM Orchestration**
![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-FFD21E?style=for-the-badge&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6A00?style=for-the-badge&logo=database&logoColor=white)
![Mistral](https://img.shields.io/badge/Mistral-orange?style=for-the-badge&logo=mistralai&logoColor=white)
![Cohere](https://img.shields.io/badge/Cohere-30312E?style=for-the-badge&logo=cohere&logoColor=white)

### **Geospatial and Network analysis**
![Folium](https://img.shields.io/badge/Folium-77B829?style=for-the-badge&logo=python&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-white?style=for-the-badge&logo=python&logoColor=black)
![OSMnx](https://img.shields.io/badge/OSMnx-black?style=for-the-badge&logo=openstreetmap&logoColor=white)
![Shapely](https://img.shields.io/badge/Shapely-blue?style=for-the-badge&logo=python&logoColor=white)
![skmobility](https://img.shields.io/badge/scikit--mobility-orange?style=for-the-badge&logo=python&logoColor=white)

### **BI, Data Analysis and Crawling**
![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power BI](https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![SPSS](https://img.shields.io/badge/SPSS-%23E71D32.svg?style=for-the-badge&logo=ibm&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-grey?style=for-the-badge&logo=python&logoColor=white)

### **Neuroscience and Signal processing**
![MNE-Python](https://img.shields.io/badge/MNE--Python-3E8E41?style=for-the-badge&logo=python&logoColor=white)
![PyRiemann](https://img.shields.io/badge/pyRiemann-6A5ACD?style=for-the-badge&logo=python&logoColor=white)
![Braindecode](https://img.shields.io/badge/Braindecode-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![PyLSL](https://img.shields.io/badge/PyLSL-005C94?style=for-the-badge&logo=python&logoColor=white)
![Lab Streaming Layer](https://img.shields.io/badge/LSL-black?style=for-the-badge&logo=google-chrome&logoColor=white)
![The Virtual Brain](https://img.shields.io/badge/The_Virtual_Brain-7B2CBF?style=for-the-badge&logo=python&logoColor=white)

### **Visualization and Design**
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-%233F4F75.svg?style=for-the-badge&logo=Plotly&logoColor=white)
![Pyvis](https://img.shields.io/badge/Pyvis-9B59B6?style=for-the-badge&logo=python&logoColor=white)
![Altair](https://img.shields.io/badge/Altair-666666?style=for-the-badge&logo=python&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Seaborn](https://img.shields.io/badge/Seaborn-blue?style=for-the-badge&logo=python&logoColor=white)


### **Collaboration and Specialized tools**
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Visual Studio Code](https://img.shields.io/badge/Visual_Studio_Code-0078d4?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white)
![Inkscape](https://img.shields.io/badge/Inkscape-000000?style=for-the-badge&logo=inkscape&logoColor=white)
![PsyToolkit](https://img.shields.io/badge/PsyToolkit-blue?style=for-the-badge&logo=psychology&logoColor=white)

---


##  Education
- **Master in Big Data Analytics and AI for Society** | University of Pisa
- **MSc in Cognitive Neuroscience and Clinical Neuropsychology** | University of Campania

---
### Additional Training

- **Digital Brain Twins in Clinical Research – Fall/Winter School 2026** | Charité – Universitätsmedizin Berlin

## Let's keep in touch

[![Interactive Portfolio](https://img.shields.io/badge/Visit_My_Interactive_Portfolio-000000?style=for-the-badge&logo=google-chrome&logoColor=white)](https://lidiascudiero.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lidia-scudiero-413372354/)

---
<p align="center">
  <i>"Treating data not just as numbers, but as the behavior of a complex system."</i>
</p>

