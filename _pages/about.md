---
layout: about
title: About
permalink: /
subtitle: Ph.D. Candidate in Computer Science and Engineering, Pennsylvania State University

job_market:
  enabled: true
  message: "I am on the academic job market for tenure-track faculty positions starting in Fall 2027."

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false

selected_papers: true
social: false

announcements:
  enabled: true
  scrollable: false
  limit: 5

latest_posts:
  enabled: false
---

I am a Ph.D. candidate in Computer Science and Engineering at Pennsylvania State University, advised by Dr. Shagufta Mehnaz. My research focuses on **privacy and security in machine learning**, with particular emphasis on understanding and mitigating privacy leakage and securing federated learning.

A central question in my research is **who is most vulnerable to privacy leakage from machine learning models?** An attack that appears ineffective on average can be highly successful against certain individuals. My research has shown that adversaries can exploit [differences in vulnerability across demographic groups](https://www.usenix.org/conference/usenixsecurity25/presentation/kabir) to infer sensitive information about targeted individuals. Building on this work, I have developed techniques to estimate the [vulnerability of individual training records](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_kabir.pdf) and use these estimates to reduce privacy leakage while preserving model utility.

I also investigate the security and privacy of **federated learning**, where multiple participants collaboratively train a model without directly sharing their data. In [FLShield](https://doi.org/10.1109/SP54263.2024.00141), we developed a defense against malicious participants who attempt to compromise the jointly trained model through poisoning attacks. My ongoing research examines how adversaries can manipulate collaborative training to infer sensitive information about individual participants.

Looking ahead, I plan to develop defenses that jointly address privacy and security threats in federated learning, mitigate privacy leakage in AI agent interactions, and enable resource-constrained devices to privately query cloud-based models.

Before Penn State, I was a research assistant at Dartmouth College, a lecturer at BRAC University, and a software engineer at Samsung R&D Institute Bangladesh. I earned my M.S. in Computer Science and Engineering from Penn State in 2024 and my B.S. in Computer Science and Engineering from Bangladesh University of Engineering and Technology (BUET) in 2018.
