---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hello! I am currently a Ph.D. student at the <a href="http://www.cs.zju.edu.cn/" target="_blank">College of Computer Science and Technology, Zhejiang University</a>, supervised by Prof. <a href="https://person.zju.edu.cn/en/jkzhu" target="_blank">Jianke Zhu</a>. Prior to this, I received my B.Eng. (with Honors) from the <a href="https://cs.whu.edu.cn/" target="_blank">School of Computer Science, Wuhan University</a>, supervised by Prof. <a href="https://wangzwhu.github.io/home/" target="_blank">Zheng Wang </a>. I used to be a summer research intern at the <a href="https://www.cs.mcgill.ca/" target="_blank">School of Computer Science, McGill University</a> and <a href="https://mila.quebec/en/" target="_blank">Mila-Quebec AI Institute</a> in Montreal, Canada, advised by Prof. <a href="https://www.cs.toronto.edu/~six/" target="_blank">Xujie Si</a>. Prior to that, I was a visiting student at the <a href="https://ee.kaist.ac.kr/en/" target="_blank">School of Electrical Engineering, KAIST</a> in Daejeon, Korea, advised by Prof. <a href="https://sanctusfactory.com/family.php" target="_blank">Chang D. Yoo</a>.

My research interests include *2D/3D Multimodal LLMs*, *Visual/Scene Understanding*, and *Spatial Intelligence*, particularly in:

**_1.Native multimodal foundation models_**, including unified 2D and 3D understanding within a single backbone.

**_2.Spatial-temporal understanding with MLLMs_**, including streaming interaction and embodied scene understanding.

**_3.Efficient and effective MLLMs_**, including visual token compression and lightweight MLLM design.

If you are interested in any form of academic cooperation with me, please feel free to email at <a href="mailto:hanxun.yu@zju.edu.cn" target="_blank">hanxun.yu@zju.edu.cn</a>.

<!-- <a href="../assets/CV_CN_hanxun.pdf" target="_blank"><strong>Curriculum Vitae</strong></a> -->
<!-- My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DruMxKYAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DruMxKYAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


# 🔥 News
<div style="max-height: 165px; overflow-y: auto; border: 1px solid rgba(225, 228, 232, 0.8); background-color: rgba(225, 228, 232, 0.1); border-radius: 10px; padding: 10px; margin-bottom: 30px;">
<ul>
  <li><em>2026.12</em>: &nbsp;🎉🎉 One paper is accepted by AAAI 2027.</li>
  <li><em>2026.06</em>: &nbsp;🎉🎉 One paper is accepted by ECCV 2026.</li>
  <li><em>2026.01</em>: &nbsp;🎉🎉 One paper is accepted by ICLR 2026.</li>
  <li><em>2025.02</em>: &nbsp;🎉🎉 One paper is accepted by CVPR 2025 <strong>Highlight</strong>. (2.9%, 387/13008)</li>
  <li><em>2024.07</em>: &nbsp;🎉🎉 One paper is accepted by IEEE TPAMI 2024.</li>
  <li><em>2023.07</em>: &nbsp;🎉🎉 One paper is accepted by ACM MM 2023.</li>
  <li><em>2023.06</em>: &nbsp;🎉🎉 I won the National Scholarship at Wuhan University. (<strong>Top 0.2%</strong>)</li>
  <li><em>2022.06</em>: &nbsp;🎉🎉 Accepted to the Mitacs Globalink Research Internship 2022 program. (<strong>200/year Nationwide</strong>)</li>
</ul>
</div>
<!-- , &dagger;: corresponding authors -->

# 📝 Selected Publications
<div style="margin-bottom: -10px">* indicates equal contribution</div>
<br>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><video src='images/depthvlm.mp4' poster='images/depthvlm.png' width="85%" autoplay loop muted playsinline preload="metadata"></video></div></div>
<div class='paper-box-text' markdown="1">

[Unlocking Dense Metric Depth Estimation in VLMs](https://arxiv.org/abs/2605.15876)

**Hanxun Yu\***, Xuan Qu\*, Yuxin Wang, Jianke Zhu, Lei Ke

**_arXiv_ 2026**

<a href="https://depthvlm.github.io/" target="_blank"> [<strong>Project Page</strong>] </a><a href="https://arxiv.org/abs/2605.15876" target="_blank"> [<strong>Paper</strong>] </a>  <a href="https://github.com/hanxunyu/DepthVLM" target="_blank"> [<strong>Code</strong>] </a> <img src="https://img.shields.io/github/stars/hanxunyu/DepthVLM?style=social" />

- A unified foundation model for both low-level dense geometry prediction and high-level multimodal understanding, while achieving substantially faster inference than existing VLM-based approaches such as DepthLM and Youtu-VL.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='images/N3D-VLM.png' alt="sym" width="85%"></div></div>
<div class='paper-box-text' markdown="1">

[N3D-VLM: Native 3D Grounding Enables Accurate Spatial Reasoning in Vision-Language Models](https://n3d-vlm.github.io/)

<!-- <span style="color:red;">Highlight, 2.9% (Rating Score: 5/5/4)</span> -->

Yuxin Wang, Lei Ke, Boqiang Zhang, Tianyuan Qu, **Hanxun Yu**, Zhenpeng Huang, Meng Yu, Dan Xu, Dong Yu

**AAAI 2027**

<a href="https://n3d-vlm.github.io/" target="_blank"> [<strong>Project Page</strong>] </a><a href="https://arxiv.org/abs/2512.16561" target="_blank"> [<strong>Paper</strong>] </a>  <a href="https://github.com/W-Ted/N3D-VLM" target="_blank"> [<strong>Code</strong>] </a> <img src="https://img.shields.io/github/stars/W-Ted/N3D-VLM?style=social" />

- A unified framework that empowers native 3D grounding to enable accurate spatial reasoning in Vision-Language Models.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026</div><video src='images/stream3d-vlm.mp4' poster='images/stream3d-vlm.png' width="85%" autoplay loop muted playsinline preload="metadata"></video></div></div>
<div class='paper-box-text' markdown="1">

[Stream3D-VLM: Online 3D Spatial Understanding with Incremental Geometry Priors](https://arxiv.org/abs/2606.06891)

**Hanxun Yu\***, Xuan Qu\*, Lei Ke, Boqiang Zhang, Yuxin Wang, Jianke Zhu, Dong Yu

**ECCV 2026**

<a href="https://stream3d-vlm.github.io/" target="_blank"> [<strong>Project Page</strong>] </a><a href="https://arxiv.org/abs/2606.06891" target="_blank"> [<strong>Paper</strong>] </a>  <a href="https://github.com/hanxunyu/Stream3D-VLM" target="_blank"> [<strong>Code</strong>] </a> <img src="https://img.shields.io/github/stars/hanxunyu/Stream3D-VLM?style=social" />

- The first online 3D vision-language model that supports real-time spatial understanding directly from streaming video, enabling efficient and continuous 3D scene comprehension through incremental geometry integration and geometry-adaptive voxel compression.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/ICLR26_pipeline.png' alt="sym" width="85%"></div></div>
<div class='paper-box-text' markdown="1">

[VisionTrim: Unified Vision Token Compression for Training-free MLLM Acceleration](https://arxiv.org/abs/2601.22674)

**Hanxun Yu\***, Wentong Li\*, Xuan Qu\*, Song Wang, Junbo Chen, Jianke Zhu

**_ICLR_ 2026**

<a href="https://arxiv.org/abs/2601.22674" target="_blank"> [<strong>Paper</strong>] </a>  <a href="https://github.com/hanxunyu/VisionTrim" target="_blank"> [<strong>Code</strong>] </a> <img src="https://img.shields.io/github/stars/hanxunyu/VisionTrim?style=social" />

- An efficient vision token compression framework with two modules, Dominant Vision Token Selection (DVTS) and Text-Guided Vision Complement (TGVC). 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2025 (Highlight)</div><img src='images/CVPR25_pipeline.png' alt="sym" width="85%"></div></div>
<div class='paper-box-text' markdown="1">

[Inst3D-LMM: Instance-Aware 3D Scene Understanding with Multi-modal Instruction Tuning](https://arxiv.org/abs/2503.00513)

<!-- <span style="color:red;">Highlight, 2.9% (Rating Score: 5/5/4)</span> -->

**Hanxun Yu\***, Wentong Li\*, Song Wang, Junbo Chen, Jianke Zhu

**_CVPR_ 2025** <strong><span style="color:red;">(Highlight, Top 2.9%)</span></strong>

<a href="https://arxiv.org/abs/2503.00513" target="_blank"> [<strong>Paper</strong>] </a>  <a href="https://github.com/hanxunyu/Inst3D-LMM" target="_blank"> [<strong>Code</strong>] </a> <img src="https://img.shields.io/github/stars/hanxunyu/Inst3D-LMM?style=social" />

- A unified and effective instance-aware 3D Large Multi-modal Model for multi-task 3D scene understanding through coupled 2D-3D modality encoding.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACM MM 2023</div><img src='images/MM23_pipeline.png' alt="sym" width="85%"></div></div>
<div class='paper-box-text' markdown="1">

[Moiré Backdoor Attack (MBA): A Novel Trigger for Pedestrian Detectors in the Physical World](https://dl.acm.org/doi/abs/10.1145/3581783.3611910)

Hui Wei*, <strong>Hanxun Yu*</strong>, Kewei Zhang, Zhixiang Wang, Jianke Zhu, Zheng Wang

**_ACM MM_ 2023**

<a href="https://dl.acm.org/doi/abs/10.1145/3581783.3611910" target="_blank"> [<strong>Paper</strong>] </a>  <a href="https://github.com/weihui1308/Moire-Backdoor-Attack" target="_blank"> [<strong>Code</strong>] </a> <img src="https://img.shields.io/github/stars/weihui1308/Moire-Backdoor-Attack?style=social" />
<!-- [**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong> -->

- This paper focuses on AI safety-critical tasks and innovatively proposes moiré-based backdoor attack triggers into pedestrian detection models.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2024</div><img src='images/TPAMI24_pipeline.png' alt="sym" width="85%"></div></div>
<div class='paper-box-text' markdown="1">

[Physical Adversarial Attack meets Computer Vision: A Decade Survey](https://arxiv.org/abs/2209.15179)

Hui Wei, Hao Tang, Xuemei Jia, Zhixiang Wang, <strong>Hanxun Yu</strong>, Zhubo Li, Shin'ichi Satoh, Luc Van Gool, Zheng Wang

**_IEEE TPAMI_ 2024**

<a href="https://arxiv.org/abs/2209.15179" target="_blank">[<strong>Paper</strong>]</a> <a href="https://github.com/weihui1308/PAA" target="_blank">[<strong>Code</strong>]</a> <img src="https://img.shields.io/github/stars/weihui1308/PAA?style=social" />

- This survey aims to summarize existing physical adversarial attack methods, providing insights toward the development of trustworthy AI systems.
</div>
</div>

# 📚 Other Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='images/streamingassistant.png' alt="sym" width="85%"></div></div>
<div class='paper-box-text' markdown="1">

[StreamingAssistant: Efficient Visual Token Pruning for Accelerating Online Video Understanding](https://arxiv.org/abs/2512.12560)

<!-- <span style="color:red;">Highlight, 2.9% (Rating Score: 5/5/4)</span> -->

Xinqi Jin\*, **Hanxun Yu\***, Bohan Yu, Kebin Liu, Jian Liu, Keda Tao, Yixuan Pei, Huan Wang, Fan Dang, Jiangchuan Liu, Weiqiang Wang

**arXiv 2025**

<a href="https://arxiv.org/abs/2512.12560" target="_blank"> [<strong>Paper</strong>] </a> <a href="" target="_blank"> [<strong>Code</strong>] </a>

- A token pruning method designed to reduce both spatial and temporal redundancy in online video understanding.
</div>
</div>

# 🎖 Honors and Awards
- *2024* &nbsp;The Chiang Chen Scholarship, China. 
- *2024,2025* &nbsp;The First Prize of Excellent Graduate Scholarship, Zhejiang University. 
- *2023* &nbsp;The National Scholarship, China. (**Top 2%**) 
- *2023* &nbsp;Outstanding Undergraduate Dissertation Award, Wuhan University. 
- *2023* &nbsp;Outstanding Graduate, Wuhan University. 
- *2022* &nbsp;Mitacs-CSC Globalink Research Internship Scholarship, China. (**200/year Nationwide**) 
- *2020,2021,2022* &nbsp;The First Prize of Excellent Undergraduate Scholarship, Wuhan University.

# 📖 Educations
- <img src='images/zju.png' style='width: 5em;'> *2023.09 - now*, Ph.D., Zhejiang University. 
- <img src='images/whu.png' style='width: 5em;'> *2019.09 - 2023.06*, B.Eng. (with Honors), Wuhan University. 

# 💻 Industry Internships

- *2026.07 - Present*, [Super Intelligence Team, Xiaohongshu](https://fireredteam.github.io/) <img src='images/xhs.png' style='width: 4.5em;'>, Hangzhou, China.<br>Research Intern (Ph.D.)
- *2025.09 - 2026.06*, [Tencent Hunyuan LLM](https://hunyuan.tencent.com/) <img src='images/hunyuan.png' style='width: 6em;'>, Shenzhen, China.<br>Mentor: [Lei Ke](https://www.kelei.site/#publications)<br>Research Intern (Ph.D.)
- *2025.04 - 2025.09*, [AntGroup](https://www.antgroup.com/) <img src='images/antgroup.png' style='width: 6em;'>, Hangzhou, China.<br>Mentor: [Jian Liu](https://openreview.net/profile?id=~Jian_liu8)<br>Research Intern (Ph.D.)

# 🎓 Academic Exchanges

- *2022.06 - 2022.10*, [McGill University](https://www.mcgill.ca/) <img src='images/mcgill.png' style='width: 6em;'> and [Mila-Quebec AI Institute](https://mila.quebec/en/) <img src='images/mila.png' style='width: 5em;'>, Montreal, Canada. <a href="../assets/Certificate_Mitacs.pdf" target="_blank">[<strong>Certificate</strong>]</a><br>Supervisor: Prof. [Xujie Si](https://www.cs.toronto.edu/~six/)<br>Research Intern (Undergraduate)
- *2021.12 - 2022.02*, [Korea Advanced Institute of Science and Technology (KAIST)](https://www.kaist.ac.kr/en/) <img src='images/kaist.png' style='width: 6em;'>, Daejeon, Korea. <a href="../assets/Certificate_iURP.pdf" target="_blank">[<strong>Certificate</strong>]</a><br>Supervisor: Prof. [Chang D. Yoo](https://sanctusfactory.com/family.php)<br>Research Intern (Undergraduate)

# 💬 Academic Services
- Journal Reviewer: IEEE TPAMI, Pattern Recognition
- Conference Reviewer: CVPR 2026/2027, ECCV 2026, ICLR 2026/2027, ICML 2026/2027, NeurIPS 2026, ACL 2026
