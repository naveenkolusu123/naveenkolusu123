- Security Operations & SOC Management
# Hi there, I'm Naveen Sai Kumar Kolusu 👋

## 🎯 About Me

I'm an **MSc Cyber Security student** at De Montfort University with a **CEH certification** and hands-on experience in **SOC operations, malware analysis, and threat detection**. 

With background as a **Security Analyst Intern** at Cyberloop and experience as a **System Engineer**, I specialize in:
- 🔒 **Incident Detection & Response** - Triaging alerts, investigating security events
- 🦠 **Malware Analysis** - Static and behavioral analysis on Linux systems
- 📊 **SIEM & EDR Tools** - Microsoft Sentinel, Defender XDR, CrowdStrike Falcon, Rapid7
- 🤖 **Machine Learning** - Building detection models with Python, scikit-learn, XGBoost
- 🔍 **Threat Intelligence** - MITRE ATT&CK framework, cyber kill chain analysis

**Seeking:** SOC Analyst / Security Operations placement to apply academic knowledge in real-world client-facing environments.

---

## 🛠️ Technical Expertise

### 🔐 SOC & Security Tools
```
SIEM/XDR: Microsoft Sentinel • Defender XDR • CrowdStrike Falcon • Rapid7 • Splunk • IBM QRadar
Analysis: Wireshark • tcpdump • strace • Nmap • Metasploit • Burp Suite • Nessus
Automation: auditd • readelf • strings • Security Onion
```

### 🐍 Programming & Scripting
```
Languages: Python 🥇 • Bash • C • Java • SQL
ML/Data: scikit-learn • XGBoost • pandas • numpy • matplotlib
Tools: lief • capstone • PowerBI • Tableau
```

### 🖥️ Operating Systems & Infrastructure
```
Kali Linux • Ubuntu • Red Hat Enterprise Linux • Windows Server
VirtualBox • Docker • Git
```

### 📚 Security Frameworks & Methodologies
```
MITRE ATT&CK Framework • Cyber Kill Chain • NIST Incident Response
MDR/MSSP Operations • Alert Triage & Escalation Protocols
```

---

## 🚀 Featured Projects

### 1. 🦠 **SOC-Ready Malware Detection System** ⭐ PRIMARY PROJECT
**[→ Repository](https://github.com/naveenkolusu123/malware-detection-ml)** | **[→ Full Report](https://github.com/naveenkolusu123/malware-detection-ml)**

**The Challenge:** Organizations face 450,000+ new malware samples daily. Signature-based detection fails against variants. Need ML-based approach combining static + behavioral analysis.

**What I Built:**
- Complete **end-to-end malware detection pipeline** on Linux (ELF binaries)
- **Hybrid analysis approach:**
  - Static: entropy, file size, sections, imports (5 features)
  - Behavioral: syscall patterns via strace, network activity (12 features)
  - Total: 17 features extracted per binary
- **Two ML classifiers trained & evaluated:**
  - Random Forest: Interpretable, feature importance ranking
  - XGBoost: High-performance gradient boosting
- **100% test accuracy** with complete evaluation metrics
- **Production-ready code:** Reproducible, documented, version-controlled

**Key Results:**
- Feature importance revealed: **Entropy (24.5%)** and **syscall patterns (15%+)** are strongest malware indicators
- Clear separation between benign and malware samples
- Model confidence scoring for SOC analyst triage
- Methodology applicable to EDR/XDR alert classification

**Technology Stack:**
```python
Python 3 • scikit-learn • XGBoost • pandas • numpy
Linux tools: strace • readelf • strings • auditd
Feature extraction: lief • capstone • matplotlib
Version control: Git/GitHub
```

**Why This Matters for SOC:**
This project demonstrates the exact workflow SOC analysts face:
1. ✅ Collect suspicious binaries
2. ✅ Extract static + behavioral features
3. ✅ Feed to ML model
4. ✅ Get malware classification + confidence
5. ✅ Escalate high-confidence alerts

**Directly applicable to:**
- EDR/XDR alert triage
- Automated threat classification
- Incident response prioritization
- SOC workflow automation

---

### 2. 💓 **Heart Disease Classification using Machine Learning**

**Demonstrates ML expertise:**
- Applied 5 ML algorithms: SVM, KNN, ANN, Logistic Regression, Decision Trees
- Feature selection techniques: FCMIM, Relief, LASSO
- **Best result:** FCMIM-SVM achieved highest accuracy
- Shows analytical & pattern recognition skills **transferable to threat detection**

---

## 📊 GitHub Activity

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=naveenkolusu123&show_icons=true&theme=dark&hide_title=true)

![Most Used Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=naveenkolusu123&layout=compact&theme=dark)

---

## 💼 Professional Experience

### 🔍 **Security Analyst Intern** @ Cyberloop, Hyderabad, India
**Sep 2022 – Jan 2023**

**Responsibilities:**
- ✅ **Alert Triage:** Monitored & triaged real-time security alerts on SIEM platforms
- ✅ **Incident Investigation:** Analyzed logs, network traffic, and alert patterns to detect intrusions
- ✅ **Correlation Analysis:** Identified trends and attack patterns aligned with MITRE ATT&CK techniques
- ✅ **Escalation:** Documented investigation steps and escalated confirmed incidents
- ✅ **Reporting:** Created detailed incident reports and threat intelligence summaries
- ✅ **Visualization:** Designed security dashboards for stakeholder reporting

**Key Achievement:** Directly contributed to SOC operations in real-world environment

---

### ⚙️ **System Engineer** @ HIGH FLOWS IT Solutions Pvt Ltd, India
**Feb 2023 – Nov 2024**

**Responsibilities:**
- ✅ **Architecture Design:** Defined security-first system architecture for enterprise deployments
- ✅ **System Hardening:** Configured & secured 10+ enterprise environments
- ✅ **Compliance:** Ensured adherence to security policies across infrastructure
- ✅ **Cross-team Collaboration:** Coordinated between software, hardware, and network teams
- ✅ **Documentation:** Maintained detailed technical and security documentation

**Key Achievement:** Enterprise-level infrastructure security experience

---

## 🎓 Education & Certifications

### 📚 **MSc Cyber Security**
**De Montfort University, Leicester, UK** | Jan 2025 – Present

**Relevant Modules:**
- Malware Analysis & Detection
- Penetration Testing & Incident Response
- Digital Forensics

**Dissertation:** Machine Learning-Based Malware Detection using Static and Behavioral Analysis on Linux systems

---

### 📜 **Certifications**
- 🏆 **Certified Ethical Hacker (CEH)** — EC-Council | Cert: ECC7918064352
- 🎯 **Learn Ethical Hacking from Scratch** — Udemy | Cert: UC-92950a65-c8e1-4313-9912-c1824900d474
- 🔴 **Red Hat System Administration (RH124)** — Red Hat Academy
- 🛡️ **Introduction to IT & Cybersecurity** — Cybrary | Cert: CC-cd5af909-639d-4a51-9915-ceefbc4f831e

---

### 🎓 **B.Tech Computer Science**
**Usha Rama College of Engineering & Technology, India** | Jun 2018 – May 2022

**Relevant Coursework:** AI • Machine Learning • Data Structures • Computer Networks • Python • Java

---

## 🎓 Additional Training

### **Data Science & Machine Learning Bootcamp**
**Sep 2022 – Mar 2023**

Comprehensive training in:
- Model building & optimization
- Feature selection & engineering
- Classification & regression techniques
- NLP & sentiment analysis
- CNN/RNN architectures

---

## 📈 Skills Breakdown

### SOC Analyst Ready
| Category | Skills |
|----------|--------|
| **Alert Triage** | SIEM analysis • EDR/XDR alert investigation • False positive filtering |
| **Threat Detection** | Log analysis • Network traffic inspection • Anomaly detection |
| **Incident Response** | Event correlation • Evidence collection • Documentation |
| **Tools** | Microsoft Sentinel • Defender XDR • CrowdStrike • Rapid7 |
| **Analysis** | Wireshark • tcpdump • strace • auditd • System logs |

### Malware Analysis Specialist
| Category | Skills |
|----------|--------|
| **Static Analysis** | Entropy calculation • ELF parsing • Import analysis • String extraction |
| **Dynamic Analysis** | System call monitoring (strace) • Network monitoring (tcpdump) • File operations |
| **Frameworks** | MITRE ATT&CK • Cyber Kill Chain • Behavioral indicators |
| **Tools** | readelf • strings • lief • capstone • auditd |

### Machine Learning Engineer
| Category | Skills |
|----------|--------|
| **ML Algorithms** | Random Forest • XGBoost • SVM • Neural Networks • Decision Trees |
| **Data Pipeline** | Feature extraction • Data preprocessing • Model training • Evaluation |
| **Libraries** | scikit-learn • XGBoost • pandas • numpy • matplotlib |
| **Optimization** | Hyperparameter tuning • Cross-validation • Feature selection |

---

## 🎯 Career Goals

**Immediate (Next 6 months):**
- Secure SOC Analyst / Security Operations placement
- Contribute to real-world threat detection projects
- Develop expertise with industry-standard SIEM/XDR tools
- Build incident response portfolio

**Short-term (6-12 months):**
- Transition to full-time SOC Analyst role
- Earn additional security certifications (CCSK, GIAC)
- Contribute to open-source security projects
- Develop automation/scripting skills for SOC workflow

**Long-term (1-2 years):**
- Senior SOC Analyst / Threat Hunter role
- Lead incident response initiatives
- Build security automation frameworks
- Transition to Security Engineering

---

## 🔗 Connect With Me

📧 **Email:** naveenkolusu123@gmail.com  
📱 **Phone:** 07887834002  
🔗 **LinkedIn:** [linkedin.com/in/naveenkolusu0587](https://linkedin.com/in/naveenkolusu0587)  
💻 **GitHub:** [@naveenkolusu123](https://github.com/naveenkolusu123)  
📍 **Location:** Leicester, UK

---

## 🌟 Open To

- ✅ **SOC Analyst Placements** - Full-time, internship, or contract
- ✅ **Security Operations** - Client-facing or corporate SOC
- ✅ **Threat Detection** - MDR/MSSP or in-house security operations
- ✅ **Collaboration** - Contributing to security projects & tools
- ✅ **Mentorship** - Learning from experienced security professionals

**Timezone:** UTC/GMT (Flexible for UK-based roles)

---

## 📚 Latest Activity

🔨 Building: Malware Detection ML System  
📖 Learning: Advanced Threat Intelligence & Forensics  
🤝 Contributing to: Open-source security projects  
📝 Writing: Technical blog posts on malware analysis  

---

## 💡 Key Strengths

- ✅ **Hands-on SOC experience** from internship at Cyberloop
- ✅ **Strong ML/AI background** with practical implementation experience
- ✅ **Security certifications** including CEH
- ✅ **Real-world systems knowledge** from System Engineer role
- ✅ **Current student** at top UK cybersecurity program
- ✅ **Proactive learner** with continuous upskilling mindset
- ✅ **Production-ready code** with proper documentation & version control

---

## 🎯 Why Hire Me?

1. **SOC-Ready:** Real SOC intern experience + formal training
2. **ML-Capable:** Can build detection models, not just run tools
3. **Secure Coder:** Understand security implications in development
4. **Fast Learner:** Master new tools & frameworks quickly
5. **Documentation:** Clear communication & technical writing
6. **Proactive:** Self-taught, continuous learning, open source contributor
7. **Reliability:** CEH certified, professional background, formal education

---

## 📄 Resume & Additional Resources

- 📋 Full Resume: [Available upon request]
- 📊 Project Portfolio: [See featured projects above]
- 🎓 Certifications: [Listed in Education section]
- 📚 Blog: [Coming soon - technical articles on security]

---

## ⭐ Support My Work

If you find my projects helpful:
- ⭐ **Star** my repositories
- 🔄 **Fork** and improve projects
- 🤝 **Collaborate** on security initiatives
- 💬 **Provide feedback** via issues & discussions
- 📢 **Share** with your network

---

<div align="center">

**Building secure systems. One detection at a time.** 🛡️

*Last Updated: May 2026*

*"Security is not a destination, it's a journey of continuous improvement."*

</div>
## Hi there 👋

<!--
**naveenkolusu123/naveenkolusu123** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
