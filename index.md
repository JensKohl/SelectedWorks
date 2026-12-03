---
title: Selected Works | Dr. Jens Kohl
layout: default
---

## Building large-scale AI agents and ML solutions at BMW Group

This page provides deeper technical context on selected AI, Generative AI, and cloud projects I’ve led and contributed to.

## About me

I am an engineering leader driving cloud platforms and large-scale AI and Generative AI systems. I have over two decades of industry experience, including more than a decade leading cross-functional teams on high-impact AI, cloud, and strategic initiatives. At the **BMW Group**, the machine learning teams I built and led developed features and models interacting with **millions of vehicles**.

My career has evolved from writing **real-time embedded C/C++** for the BMW Superbike racing team to architecting **enterprise-scale Generative AI** solutions. Currently, I lead teams building **LLM-based agents** at the BMW Group, using GenAI to optimize productivity for hundreds of software developers as well as the Connected Vehicle backend serving **24M vehicles**. I combine hands-on system design with end-to-end technical ownership.

I also enjoy teaching an introductory hands-on course on **Machine Learning, Generative AI, and LLM-based agents** at [Fresenius University Munich](https://www.hs-fresenius.com/location/munich/), which also covers **Data Science** and **Reinforcement Learning** for LLM and games ([**Course Materials & Notebooks**](https://github.com/JensKohl/Lecture_Materials_Technical_Applications_Data_Management)).

Additionally, I currently hold 9 professional certifications across AWS, Google Cloud, and agile leadership.

## 🏆 Featured Highlights

| **Strategic Pillar** | **Foundational AI Reliability** | **Enterprise Cloud Operations** |
| :--- | :--- | :--- |
| **Innovation Strategy** | [**Structural testing of LLM-based agents**](#structural-testing-for-llm-based-agents)<br>One of the first frameworks enabling unit- and integration-level testing of LLM-based agents, adopted within a BMW GenAI platform. <br>🏆 **BMW Connected Company Innovation Award (Q1 2025)** for this work.<br>Publication: [IEEE](https://ieeexplore.ieee.org/abstract/document/11401679) \| Open access: [arXiv](https://arxiv.org/abs/2601.18827) \| Source: [GitHub](https://github.com/awslabs/generative-ai-toolkit) | [**GenAI cloud optimization bot**](#generative-ai-based-cloud-assistant)<br>Optimizing cloud accounts at scale via LLM-based multi-agent system.<br>Case study: [AWS Case Study](https://aws.amazon.com/solutions/case-studies/bmw-generative-ai/) \| Video: [AWS re:Invent Innovation Talk](https://youtu.be/1Lat8dP7Eq0?si=V6DHfae2EGjnYsGt&t=2458) \| Publication: [AWS blog](https://aws.amazon.com/blogs/industries/bmw-group-develops-a-genai-assistant-to-accelerate-infrastructure-optimization-on-aws/) \| Additional reach: [Facebook post (~1.9M views)](https://www.facebook.com/amazonwebservices/videos/1126783061768882) |
| **Platform Engineering** | [**Generative AI toolkit**](#generative-ai-toolkit)<br>Lead architect for open-source LLM lifecycle automation.<br>Publication: [arXiv](https://arxiv.org/abs/2412.14215) \| Source: [GitHub](https://github.com/awslabs/generative-ai-toolkit) | [**Enterprise agent governance at scale**](#enterprise-agent-governance)<br>Architectural blueprint governing hundreds of agents across 12,500+ developers (MCP gateways, graduated autonomy, deterministic CI/CD guardrails).<br>Publication: [AWS Blog](https://aws.amazon.com/blogs/machine-learning/how-the-bmw-group-governs-hundreds-of-agents-across-thousands-of-developers/) |


<a id="-selected-projects"></a>
## 🛠 Selected Projects

<a id="structural-testing-for-llm-based-agents"></a>
### Structural testing for LLM-based agents
**2025** | Publication: [**IEEE**](https://ieeexplore.ieee.org/abstract/document/11401679) \| Open access: [**arXiv**](https://arxiv.org/abs/2601.18827) \| Source code: [**GitHub Repo**](https://github.com/awslabs/generative-ai-toolkit)
> Framework enabling unit- and integration-level testing of LLM-based agents beyond acceptance tests. 
Combines OpenTelemetry-based tracing, automated verification and component mocking (including LLM) to enable software engineering best practices (TDD, Regression testing) for GenAI.
**I ideated the overall approach and contributed to the core implementation.**

<a id="generative-ai-toolkit"></a>
### Generative AI toolkit
**2024** | Publication: [**arXiv**](https://arxiv.org/abs/2412.14215), Source code: [**GitHub Repo**](https://github.com/awslabs/generative-ai-toolkit)
> Open-source framework that automates core workflows across the lifecycle of LLM-based applications—configuration, testing, monitoring, and optimization. **I ideated and co-designed the toolkit and served as technical owner for its development.**

<a id="generative-ai-based-cloud-assistant"></a>
### Cloud Optimization Bot
**2023** | Publication: [**AWS Case Study**](https://aws.amazon.com/solutions/case-studies/bmw-generative-ai/), [**AWS blog**](https://aws.amazon.com/blogs/industries/bmw-group-develops-a-genai-assistant-to-accelerate-infrastructure-optimization-on-aws/), Video: [**AWS re:Invent Innovation Talk 2023**](https://youtu.be/1Lat8dP7Eq0?si=V6DHfae2EGjnYsGt&t=2458), additional reach: [**Facebook (~1.9M views)**](https://www.facebook.com/amazonwebservices/videos/1126783061768882)
> One of the earliest LLM-based multi-agent systems. Built on Amazon Bedrock to optimize cloud infrastructure, delivering eight-digit annual savings. **I ideated and co-designed the system and served as the technical owner leading the development.**

<a id="enterprise-agent-governance"></a>
### Enterprise agent governance at scale
**2026** | Publication: [**AWS Blog**](https://aws.amazon.com/blogs/machine-learning/how-the-bmw-group-governs-hundreds-of-agents-across-thousands-of-developers/)
> Architectural patterns and infrastructure-as-code blueprints for governing hundreds of autonomous agents across 12,500+ R&D developers without slowing delivery. Combines externalized MCP gateways, per-step graduated autonomy levels, deterministic CI/CD policy gates, and OpenTelemetry intent tracing. **I led the architectural design and served as lead author.**

### Proactive Care
**2022** | Video: [**AWS re:Invent 2022**](https://www.youtube.com/watch?v=SI2kk-4Jskk&t=250s)
> Led a cross-functional prototyping team delivering an end-to-end automotive diagnosis workflow at scale (1M vehicles). Later rolled out fleet-wide to 23M vehicles by BMW aftersales organization.

<details>
<summary>
<b>View more projects ...</b>
</summary>
<div markdown="1">

<a id="scaling-RCA"></a>
### Speeding up cloud incident root cause analysis
**2025** | Publication: [**AWS Blog**](https://aws.amazon.com/blogs/machine-learning/innovating-at-speed-bmws-generative-ai-solution-for-cloud-incident-analysis/)
> Designed and built an LLM-based agent with Amazon Bedrock to automate incident root-cause analysis across distributed cloud services. Reduces diagnosis time from hours to minutes with ~85% accuracy. **I ideated the solution and co-led its development.**

### Ticketron
**2024** | Video: [**AWS re:Invent 2024**](https://www.youtube.com/watch?v=ScTLkWMKfIs)
> Streamlining defect ticket workflows using ML for duplicate detection and automated routing. Reduced manual triage effort and accelerated the software development lifecycle. **I served as the technical lead for its development and integration.**

### Headunit in the cloud (vECU)
**2023** | Publication: [**AWS Blog**](https://aws.amazon.com/de/blogs/industries/how-bmw-uses-aws-to-scale-and-automate-sdv-with-virtual-ecus/)
> Virtualization of automotive Android control units on cloud instances to scale testing for 20M+ vehicles. **I led the responsible BMW team, providing strategic guidance and architectural oversight.**

### Scaling end-to-end cloud governance
**2023** | Publication: [**AWS Blog**](https://aws.amazon.com/de/blogs/mt/how-bmw-group-uses-automation-to-achieve-end-to-end-compliance-at-scale-on-aws/), Video: [**AWS re:Invent 2023**](https://youtu.be/nu69JLkc0G8?si=J4G4mUOVnV7qVtGq&t=2332)
> Automated compliance framework enforcing internal standards across hundreds of AWS accounts at scale. **I ideated the framework, co-led the project, and contributed directly to the development.**

### Cloud migration of BMW ConnectedDrive
**2023** | Publication: [**AWS Blog**](https://aws.amazon.com/de/blogs/migration-and-modernization/accelerating-to-the-cloud-bmw-connecteddrives-migration-to-aws-and-lessons-for-the-road-ahead/)
> One of the largest and earliest successful migrations of an automotive OEM to the cloud. For two years, **I led the team responsible for cloud architecture, architectural standards, and the migration initiative** covering over 1,300 microservices.

### Lecturer, Artificial Intelligence & Data Science
**2020 – Present** | [**Course Materials & Notebooks**](https://github.com/JensKohl/Lecture_Materials_Technical_Applications_Data_Management)
> Introductory hands-on Master’s course for economics students. Curriculum spans **Data Science** fundamentals, **Classical Machine Learning**, **Generative AI** for text and images, building **LLM-based agents** and exploring **Reinforcement Learning** for LLM and games.

### Superbike World Championship Racing Team
**2005**
> Developed real-time C++/RTEMS modules for high-frequency data logging (1kHz) in professional racing environments. **I contributed as an embedded software developer.**

### Software BMW S85 Engine for BMW M5 (E60/E61)
**2004**
> Developed a code-signing tool in C/C++ for the M5 ECU and designed a Hardware-in-the-Loop (HiL) test unit to validate electronic throttle control reliability. **I was a tool developer in this team.**

</div>
</details>

<br>

## 📜 Professional Certifications
<a id="-certifications"></a>

I hold several certifications across machine learning, cloud development, and agile methodologies.

<details>
<summary><b>View all certifications</b></summary>
<div markdown="1">

#### Amazon Web Services (AWS)
* **AWS Certified Machine Learning – Specialty**
* **AWS Certified Data Analytics – Specialty**
* **AWS Certified Data Engineer – Associate**
* **AWS Certified Developer – Associate**

#### Google Cloud (GCP)
* **Professional Data Engineer**
* **Generative AI Leader**
* **Professional Machine Learning Engineer** (inactive)

#### Agile & Leadership
* **Professional Scrum Master I (PSM I)**
* **Professional Scrum Product Owner I (PSPO I)**

*All credentials can be verified on my [**Credly Profile**](https://www.credly.com/users/jens-kohl/badges).*

</div>
</details>

<br>


## 📝 Publications
<a id="-selected-publications"></a>

You can also check my [Google Scholar account](https://scholar.google.com/citations?user=M3vi8zEAAAAJ&hl=de).

1. **J. Kohl, O. Kruse, Y. Mostafa, A. Luckow, K. Schroer, T. Riedl, R. French, D. Katz, M. Luitz, T. Takher, K. Friedl, C. Laurent-Winter**: Automated structural testing of LLM-based agents: methods, framework, and case studies. *Proceedings of the IEEE Big Data Conference 2025*, pp. 1847-1856, 2025. [IEEE](https://ieeexplore.ieee.org/abstract/document/11401679) \| [arXiv](https://arxiv.org/abs/2601.18827).
2. **I. Drave, B. Rumpe, A. Wortmann, J. Berroth, G. Hoepfner, G. Jacobs, K. Spuetz, T. Zerwas, C. Guist and J. Kohl**: Modeling mechanical functional architectures in SysML. In *Proceedings of the 23rd ACM/IEEE International Conference on Model Driven Engineering Languages and Systems*, pages 79–89, 2020. [Link](assets/docs/2020%20Modeling-Mechanical-Functional-Architectures-in-SysML.pdf).
3. **J. Wildgruber, J. Kohl, T. Bindel, L. Gloger, T. Takher, O. Kruse, H. Vu, A. Krisnan, S. Saxena, K. Robins**: Innovating at speed: BMW's Generative AI solution for cloud incident analysis, 2025. [Link](https://aws.amazon.com/blogs/machine-learning/innovating-at-speed-bmws-generative-ai-solution-for-cloud-incident-analysis/).

<details>
<summary><b>All publications</b></summary>
<div markdown="1">

### Peer-reviewed publications

1. **J. Kohl, O. Kruse, Y. Mostafa, A. Luckow, K. Schroer, T. Riedl, R. French, D. Katz, M. Luitz, T. Takher, K. Friedl, C. Laurent-Winter**: Automated structural testing of LLM-based agents: methods, framework, and case studies. *Proceedings of the IEEE Big Data Conference 2025*, pp. 1847-1856, 2025. [IEEE](assets/docs/2025%20Automated%20structural%20testing%20of%20LLM-based%20agents.pdf) \| [arXiv](https://arxiv.org/abs/2601.18827).
2. **T. Zerwas, G. Jacobs, L. Brand, S. Dehn, K. Spütz, G. Höpfner, C. Matz, C. Guist, J. Berroth, C. Konrad, J. Kohl**: Customer-centric and function-oriented development of mechatronic systems. In *Forschung im Ingenieurwesen*, 2023. [Link](https://link.springer.com/article/10.1007/s10010-023-00658-7).
3. **G. Höpfner, I. Nachmann, T. Zerwas, J. Berroth, J. Kohl, C. Guist, B. Rumpe, G. Jacobs**: Towards a Holistic and Functional Model-Based Design Method for Mechatronic Cyber-Physical Systems. In *Journal of Mechanical Design*, 2023. [Link](https://asmedigitalcollection.asme.org/computingengineering/article-abstract/doi/10.1115/1.4056807/1156489/Towards-a-Holistic-and-Functional-Model-Based).
4. **G. Höpfner, G. Jacobs, T. Zerwas, I. Drave, J. Berroth, C. Guist, B. Rumpe and J. Kohl**: Model-based design workflows for cyber-physical systems applied to an electric-mechanical coolant pump. In *IOP Conference Series: Materials Science and Engineering*, volume 1097, page 012004. IOP Publishing, 2021. [Link](assets/docs/2021%20Model-Based%20Design%20Workflows%20for%20Cyber-Physical%20Systems%20Applied%20to%20an%20Electric-Mechanical%20Coolant%20Pump.pdf).
5. **T. Zerwas, G. Jacobs, K. Spütz, G. Höpfner, I. Drave, J. Berroth, C. Guist, C. Konrad, B. Rumpe and J. Kohl**: Mechanical concept development using principle solution models. In *IOP Conference Series: Materials Science and Engineering*, volume 1097, page 012001. IOP Publishing, 2021. [Link](assets/docs/2021%20Mechanical%20concept%20development%20using%20principle%20solution%20models.pdf).
6. **I. Drave, B. Rumpe, A. Wortmann, J. Berroth, G. Hoepfner, G. Jacobs, K. Spuetz, T. Zerwas, C. Guist and J. Kohl**: Modeling mechanical functional architectures in SysML. In *Proceedings of the 23rd ACM/IEEE International Conference on Model Driven Engineering Languages and Systems*, pages 79–89, 2020. [Link](assets/docs/2020%20Modeling-Mechanical-Functional-Architectures-in-SysML.pdf).
7. **I. Krüger, M. Menarini, F. Seracini, M. Fuchs and J. Kohl**: Improving the development process for automotive diagnostics. In *2012 International Conference on Software and System Process (ICSSP)*, pages 63–67. IEEE, 2012. [Link](assets/docs/2012%20Improving%20Development%20Process%20for%20Automotive%20Diagnostics.pdf).
8. **J. Kohl**: Effiziente Diagnose von verteilten Funktionen automobiler Steuergeräte. *PhD thesis, Technische Universität München*, 2012. [Link](https://mediatum.ub.tum.de/doc/1080315/1080315.pdf).
9. **J. Kohl, A. Kotucz, J. Prenninger, A. Dorneich and S. Meinzer**: Using multivariate split analysis for an improved maintenance of automotive diagnosis functions. In *15th European Conference on Software Maintenance and Reengineering*, pages 305–308. IEEE, 2011. [Link](assets/docs/2011%20Using%20multivariate%20split%20analysis%20for%20an%20improved%20maintenance%20of%20automotive%20diagnosis%20functions.pdf).
10. **J. Kohl and A. Bauer**: Role-based diagnosis for distributed vehicle functions. In *Proceedings of the 21st International Workshop on the Principles of Diagnosis (DX)*, 2010. [Link](assets/docs/2010%20Role-Based%20Diagnosis%20for%20Distributed%20Vehicle%20Functions.pdf).

### Non-peer reviewed publications
1. **J. Kohl, L. Stappen, M. Haubold, V. Wenninger, B. Jones, V. Omeltchenko, A. Krishnan**: How the BMW Group Governs Hundreds of Agents across thousands of developers, 2026. [AWS Blog](https://aws.amazon.com/blogs/machine-learning/how-the-bmw-group-governs-hundreds-of-agents-across-thousands-of-developers/).
2. **M. Menzel, J. Kohl**: Small models, high quality: Inside BMW Group’s experiments evaluating domain-specific language models, 2026. [Google Blog](https://cloud.google.com/blog/topics/manufacturing/how-bmw-is-testing-slms-not-llms-for-in-vehicle-voice-commands).
3. **J. Wildgruber, J. Kohl, T. Bindel, L. Gloger, T. Takher, O. Kruse, H. Vu, A. Krisnan, S. Saxena, K. Robins**: Innovating at speed: BMW's Generative AI solution for cloud incident analysis, 2025. [AWS Blog](https://aws.amazon.com/blogs/machine-learning/innovating-at-speed-bmws-generative-ai-solution-for-cloud-incident-analysis/).
4. **P. Altmann, A. Gross, C. Müller, J. Kohl, J. Frielinghaus, L. Mödl, S. Marzani**: How BMW is using AWS as native development target to scale and automate embedded software development, 2025. [AWS Blog](https://aws.amazon.com/de/blogs/industries/how-bmw-uses-aws-to-scale-and-automate-sdv-with-virtual-ecus/).
5. **J. Kohl, L. Gloger, R. Costa, O. Kruse, M. Luitz, D. Katz, G. Barbeito, M. Schweier, R. French, J. Schroeder, T. Riedl, R. Perri, Y. Mostafa**: Generative AI Toolkit - a framework for increasing the quality of LLM-based applications over their whole life cycle, *arXiv preprint arXiv:2412.14215*, 2024. [arXiv](https://arxiv.org/abs/2412.14215).
6. **S. Kallin, S. Molau, J. Kohl, B. Jones, C. Müller**: How BMW Group migrated the BMW ConnectedDrive backend to AWS, 2024. [AWS Blog](https://aws.amazon.com/de/blogs/migration-and-modernization/accelerating-to-the-cloud-bmw-connecteddrives-migration-to-aws-and-lessons-for-the-road-ahead).
7. **J. Kohl, B. Jones, C. Müller, D. Engelhardt, L. Zinovyeva, N. Castro, S. Saxena, S. Khodjaev**: BMW Group develops a GenAI assistant to accelerate infrastructure optimization on AWS, 2024. [AWS Blog](https://aws.amazon.com/de/blogs/industries/bmw-group-develops-a-genai-assistant-to-accelerate-infrastructure-optimization-on-aws/).
8. **J. Kohl, B. Jones, C. Müller, D. Engelhardt, M. Arrais, S. Kallin**: How BMW Group use automation to achieve end-to-end compliance at scale on AWS, 2024. [AWS Blog](https://aws.amazon.com/de/blogs/mt/how-bmw-group-uses-automation-to-achieve-end-to-end-compliance-at-scale-on-aws/).
9. **N. Olivain, P. Tiefenbacher and J. Kohl**: Bayesian structural learning for an improved diagnosis of cyber-physical systems, *arXiv preprint arXiv:2104.00987*, 2021. [arXiv](https://arxiv.org/abs/2104.00987).

</div>
</details>

<br>

## 🎤 Public Talks
<a id="-public-talks"></a>

1. **J. Kohl**: Developing a GenAI assistant to accelerate cloud infrastructure optimization. *AWS re:Invent 2023*, 2023. [Video](https://youtu.be/1Lat8dP7Eq0?si=MHyavcQvHizv1Vy7&t=2453).
2. **J. Kohl**: Scaling end-to-end cloud governance. *AWS re:Invent 2023*, 2023. [Video](https://www.youtube.com/watch?v=nu69JLkc0G8&si=J4G4mUOVnV7qVtGq&t=2332).
3. **J. Kohl**: BMW Group's AI-based automotive Proactive Care Workflow. *AWS re:Invent 2022*, 2022. [Video](https://www.youtube.com/watch?v=SI2kk-4Jskk&t=250s).

<details>
<summary><b>Selected public talks</b>
</summary>
<div markdown="1">

1. **J. Kohl, T. Riedl**: Self-hosted models and Sovereign AI: Challenges, Lessons learned and outlook, *Capgemini Sovereign Cloud Night*, 2026.
2. **L. Boos, F. Musazade, J. Kohl, J. Wagner**: BMW Group's Multi-Agent Approach to Testing Embedded Devices on AWS. *AWS Deep Dive Days Generative AI 2026*, 2026.
3. **J. Kohl**: Optimizing automotive software development workflows with AI / GenAI. *Move MOBILITY RE-IMAGINED 2026*, 2026.
4. **J. Kohl**: Automated Structural / White-Box Testing of LLM-Based Agents. *EuroSTAR 2026*, 2026.
5. **J. Kohl**: Optimizing automotive software development workflows with AI / GenAI. *European AI and software-defined vehicle summit 2026*, 2026.
6. **J. Kohl**: Sports and artificial intelligence. *Professional Darts Corporation (PDC) Europe Poker Charity Turnier 2026*, 2026. [Slides](assets/docs/2026%20PDC%20Europe%20Darts%20Charity%20-%20Sports%20und%20AI.pdf).
7. **J. Kohl**: Automated structural testing of LLM-based agents. *Google 3 Minutes of AI IRL*, 2025.
8. **A. Krishnan, J. Kohl**: Accelerated Root Cause Analysis at BMW with Amazon Bedrock Agents. *AWS Deep Dive Days 2025*, 2025.
9. **J. Kohl, Y. Mostafa, M. Radulescu Kober**: Evaluating and testing customer-facing Generative AI systems at scale. *AWS Deep Dive Days 2025*, 2025.
10. **O. Schnaack, K. Robins, J. Kohl**: BMW speeds car development with a new app for defect ticket routing, *AWS re:Invent 2024*, 2024. [Video](https://www.youtube.com/watch?v=ScTLkWMKfIs).
11. **J. Kohl, L. Gloger, O. Kruse**: Increasing the quality of LLM-based agents by accelerating the feedback loop. *AWS Deep Dive Days October 2024*, 2024.
12. **J. Kohl, M. Tava**: Using Generative AI To Optimize Cloud Rooms Performance and Costs. *InfoQ Dev Summit*, 2024.
13. **J. Kohl, C. Müller**: How BMW scales the software-defined vehicle using cloud-native tools. *AWS Summit 2024*, 2024.
14. **J. Kohl, C. Müller**: BMW Group accelerates cloud optimization using Amazon Bedrock. *AWS Deep Dive Days 2024*, 2024. [Slides](https://d1ybtq23qyanx7.cloudfront.net/_assets/local/slides/GenAIDeepDive2024_SES201_BMW_Group_accelerates_cloud_optimization_using_Amazon_Bedrock.pdf).
15. **J. Kohl**: Developing GenAI assistant to accelerate cloud infrastructure optimization. *AWS re:Invent 2023*, 2023. [Video](https://youtu.be/1Lat8dP7Eq0?si=MHyavcQvHizv1Vy7&t=2453).
16. **J. Kohl**: Scaling end-to-end cloud governance. *AWS re:Invent 2023*, 2023. [Video](https://www.youtube.com/watch?v=nu69JLkc0G8?si=J4G4mUOVnV7qVtGq&t=2332).
17. **J. Kohl**: BMW Group's AI-based automotive Proactive Care Workflow. *AWS re:Invent 2022*, 2022. [Video](https://www.youtube.com/watch?v=SI2kk-4Jskk&t=250s).
18. **J. Kohl**: Vision for Engineering Workplace 2025. *4th International IPS Cable Simulation Conference 2019*, 2019.

</div>
</details>

<br>

## 📜 Patents
<a id="-patents"></a>

1. **M. Luitz, L. Gloger, J. Kohl**: Verfahren und Vorrichtung zur Übertragung von Testszenarien zwischen Software-Agenten, 2026. Link: [German Patent Office](https://register.dpma.de/DPMAregister/pat/register?AKZ=1020251075026).
2. **L. Gloger, J. Kohl, M. Luitz**: Verfahren zum Testen einer Large-Language-Model-Anwendung, Computerprogramm, Vorrichtung und Fahrzeug, 2026. Link: [German Patent Office](https://register.dpma.de/DPMAregister/pat/register?AKZ=1020251075328).
3. **J. Kohl, L. Gloger, M. Luitz**: Verfahren zur Fehlererkennung eines Fehlers einer Large-Language-Model-Anwendung, Computerprogramm, Vorrichtung und Fahrzeug, 2026. Link: [German Patent Office](https://register.dpma.de/DPMAregister/pat/register?AKZ=1020251075417).
4. **A. Ganser, J. Kohl**: Method and System for Migrating Software / Software-Codes between cloud systems, 2025. Link: [German Patent Office](https://register.dpma.de/DPMAregister/pat/register?AKZ=1020241132183).
5. **P. Tiefenbacher, J. Kohl, T. Billinger**: Method for operating a motor vehicle having an internal combustion engine, control unit and motor vehicle (with reinforcement learning), 2021. Link: [German Patent Office](https://register.dpma.de/DPMAregister/pat/register?AKZ=1020211139821).
6. **C. Guist, J. Kohl**: Process for the provision of a component by means of additive manufacturing / Verfahren zur Bereitstellung eines Bauteils mittels additiver Fertigung, 2019. Link: [German Patent Office](https://register.dpma.de/DPMAregister/pat/register?AKZ=1020191344468).

*Note: 11 patents on artificial intelligence / Generative AI topics pending.*