---
---

# Understanding Cell Fate with Single-cell and Regulatory Genomics

We aim to understand how cell fate is determined and how gene regulatory mechanisms operate in development and disease. Using single-cell and spatial multi-omics as core technology platforms, we integrate functional perturbation experiments, epigenomic profiling, bioinformatics, and machine learning to systematically map regulatory networks underlying cell-state transitions, tissue and organ formation, and disease progression.

Embryonic development and cancer progression are deeply interconnected. Tumour cells often recapitulate developmental programs of cellular plasticity, lineage transition, and epigenetic regulation, while also hijacking regulatory mechanisms that normally operate during development to drive disease progression. To address these questions, we combine wet-lab and dry-lab approaches to develop new omics technologies and computational methods. Our goal is to reveal the key regulatory logic of development and cancer at genome-wide scale and single-cell resolution, providing a mechanistic foundation for precision tumour stratification, personalised therapy, and the discovery of new therapeutic targets.

我们课题组的工作希望能解析发育与疾病中的细胞命运决定及其基因调控机制。以单细胞与空间多组学为核心技术平台，结合功能扰动实验、表观基因组测序、生物信息学和机器学习方法，系统描绘细胞状态转变、组织器官形成以及疾病进展中的调控网络。

胚胎发育与癌症发生发展存在深层联系。肿瘤细胞常常重现胚胎发育过程中的细胞可塑性、谱系转换和表观遗传程序，并劫持正常发育中的调控机制以促进疾病进展。围绕这一核心问题，我们通过“湿实验—干实验”紧密结合的研究体系，发展新的组学技术与计算方法，在全基因组层面和单细胞分辨率揭示发育和癌症中的关键调控逻辑，为肿瘤精准分层、个体化治疗和新靶点发现提供机制基础。

{%
  include button.html
  text="Explore Research"
  link="research"
%}
{%
  include button.html
  text="Join the Lab"
  link="contact"
%}

{% capture group_photo_caption %}
<small>Hu Lab · Wuhan University · 2026</small><br>
[Meet the team →]({{ "/team/" | relative_url }})
{% endcapture %}

{%
  include figure.html
  image="images/home/hu-lab-group.jpg"
  width="100%"
  alt="Hu Lab group photo"
  caption=group_photo_caption
%}

{% include section.html %}

## Highlights

{% capture text %}

RegVelo connects single-cell dynamics with gene regulatory networks to predict how cells choose their future states and which genes drive those transitions. By simulating regulatory perturbations, it helps prioritize experimentally testable drivers of cell fate.

{%
  include button.html
  link="projects"
  text="RegVelo"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/highlights/regvelo.png"
  link="projects"
  title="RegVelo"
  text=text
%}

{% capture text %}

By integrating time-resolved single-cell multi-omics, spatial transcriptomics, and systematic Perturb-seq, this work maps the regulatory programs that guide cranial neural crest migration and fate decisions. It reveals how regulatory circuits control cell plasticity during development.

{%
  include button.html
  link="projects"
  text="Neural crest"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/highlights/neural-crest.png"
  link="projects"
  title="Cranial neural crest regulatory circuits"
  flip=true
  style="bare"
  text=text
%}

{% capture text %}

We develop low-input methylome technologies for samples that are challenging to profile with conventional methods. TEMPT enables whole-genome EV-DNA methylation profiling for liquid biopsy studies, while FINE-EM-seq supports rapid, high-coverage methylome analysis of early embryos.

{%
  include button.html
  link="projects"
  text="Methylome methods"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/highlights/methylome-methods.png"
  link="projects"
  title="Low-input methylome methods"
  text=text
%}

{% if site.posts.size > 0 %}

{% include section.html %}

## Latest news / 最新动态

<ul>
  {% for news_post in site.posts limit:3 %}
    <li>
      <time datetime="{{ news_post.date | date_to_xmlschema }}">{{ news_post.date | date: "%d %b %Y" }}</time>
      &mdash;
      <a href="{{ news_post.url | relative_url }}">{{ news_post.title | xml_escape }}</a>
    </li>
  {% endfor %}
</ul>

{% include button.html link="/blog/" text="All news / 全部新闻" icon="fa-solid fa-arrow-right" %}

{% endif %}
