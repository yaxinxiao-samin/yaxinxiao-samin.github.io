---
layout: about
title: About
permalink: /
subtitle: Machine Learning Privacy and Security Researcher

profile:
  align: right
  image: yaxin-profile-2026.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>ASTAPLE | EEE, <strong>HK PolyU</strong></p>
    <p><em>Yaxin Xiao</em></p>

selected_papers: false # rendered explicitly below, after news
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # rendered explicitly below, before publications
  scrollable: false
  limit: 3

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<link rel="stylesheet" href="{{ '/assets/css/updates.css' | relative_url }}?v=20261128-4">

<style>
  .post-title::after {
    content: "（肖 雅馨）";
    font-size: 0.7em;
    font-weight: 400;
    margin-left: 0.4rem;
    white-space: nowrap;
  }

  .post .profile.float-right {
    width: min(200px, 24vw);
    margin-left: 2rem;
  }

  .post .profile.float-right img {
    width: 100%;
    height: auto;
    object-fit: contain;
  }

  .post .social .contact-icons {
    font-size: 1.3rem;
  }

  .post .social .contact-icons a {
    margin-right: 0.35rem;
  }

  .post .profile .more-info p {
    margin-bottom: 0.2rem;
    line-height: 1.25;
    font-size: 0.94rem;
  }

  @media (max-width: 768px) {
    .post .profile.float-right {
      width: 100%;
      max-width: 260px;
      margin: 0 auto 1.5rem;
      float: none !important;
    }
  }
</style>

<p><strong>Yaxin Xiao</strong> is a Research Assistant Professor in the <a href="https://www.astaple.com/" target="_blank" rel="noopener noreferrer">ASTAPLE</a> group, Department of Electrical and Electronic Engineering (EEE), at <a href="https://www.polyu.edu.hk/" target="_blank" rel="noopener noreferrer"><strong>the Hong Kong Polytechnic University (HK PolyU)</strong></a>. Her research lies in <strong>privacy and security of machine learning</strong>, especially <strong>model extraction</strong>, <strong>membership inference attacks</strong>, <strong>machine unlearning</strong>, <strong>watermarking for intellectual property protection</strong>, and <strong>LLM-agent security</strong>.</p>

<p>Previously, she was a Postdoctoral Fellow at <a href="https://www.polyu.edu.hk/" target="_blank" rel="noopener noreferrer"><strong>HK PolyU</strong></a>, supervised by <a href="https://haibohu.org" target="_blank" rel="noopener noreferrer">Prof. Haibo Hu</a> and <a href="https://www.qingqingye.net/" target="_blank" rel="noopener noreferrer">Prof. Qingqing Ye</a>. She received her Ph.D. from <a href="https://www.polyu.edu.hk/" target="_blank" rel="noopener noreferrer"><strong>PolyU</strong></a> supervised by <a href="https://haibohu.org" target="_blank" rel="noopener noreferrer">Prof. Haibo Hu</a> under the support of the <strong>Hong Kong PhD Fellowship Scheme (HKPFS)</strong>, and earned both her B.Eng. and M.Eng. degrees from <a href="https://www.zju.edu.cn/english/main.htm" target="_blank" rel="noopener noreferrer"><strong>Zhejiang University</strong></a>.</p>

<p><strong>Recent venues:</strong> NeurIPS, ICCV, AAAI, IEEE TDSC, ACL, and ICDE. A fuller publication list is available on the <a href="{{ '/publications/' | relative_url }}">Publications</a> page, and a <a href="{{ '/assets/pdf/yaxin-xiao-cv-20261128-v2.pdf' | relative_url }}">CV (PDF)</a> is also available.</p>

<div class="home-sections">
  <section class="home-section" aria-labelledby="news-updates">
    <header class="section-heading">
      <h2 id="news-updates">News &amp; Updates</h2>
      <a class="section-link" href="{{ '/news/' | relative_url }}">All news <span aria-hidden="true">&rarr;</span></a>
    </header>
    {% include news.liquid limit=true %}
  </section>

  <section class="home-section" aria-labelledby="selected-publications">
    <header class="section-heading">
      <h2 id="selected-publications">Selected Publications</h2>
      <a class="section-link" href="{{ '/publications/' | relative_url }}">Full publication list <span aria-hidden="true">&rarr;</span></a>
    </header>
    {% include selected_papers.liquid %}
  </section>
</div>
