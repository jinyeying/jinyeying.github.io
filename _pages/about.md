---
permalink: /
title: ""
excerpt: "About me"
description: "Staff Researcher at Tencent and Adjunct Faculty at NUS, leading research on game world models, agentic AI, and AIGC for games."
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
{% assign hurl = gsDataBaseUrl | append: "google-scholar-stats/gs_hindex_shieldsio.json" %}
<span class='anchor' id='about-me'></span>

I am a Staff Researcher at [Tencent](https://www.tencent.com/en-us/about.html), where I serve as Research Lead for World Models, Agentic AI, and AIGC for Games. I am also Adjunct Faculty at the <img src="/files/NUS.png" alt="NUS" width="42.5" height="20"> [National University of Singapore (NUS), Department of Electrical and Computer Engineering (ECE)](https://cde.nus.edu.sg/ece/).

I lead [Yeying Lab](https://github.com/YeyingLab), with <a href="https://github.com/YeyingLab" target="_blank"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/orgstars-yeyinglab.svg" alt="Yeying Lab GitHub stars"></a> <a href="https://github.com/YeyingLab" target="_blank"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/sumhfdl-data-yeyinglab.svg" alt="Yeying Lab Hugging Face dataset downloads"></a> <a href="https://github.com/YeyingLab" target="_blank"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/sumhfpaper-yeyinglab.svg" alt="Yeying Lab Hugging Face paper upvotes"></a>.

I received my Ph.D. from NUS ECE, supervised by [Prof. Robby T. Tan](http://tanrobby.github.io/), and previously interned at <img src="/files/adobe.png" alt="Adobe" width="20" height="20"> [Adobe Research](https://research.adobe.com/), mentored by [Dr. Connelly Barnes](http://www.connellybarnes.com/work/) and [Dr. Eli Shechtman](https://scholar.google.com/citations?user=B_FTboQAAAAJ). I hold an M.Sc. from NUS ECE and a B.Eng. from <img src="/files/UESTC.png" alt="UESTC" width="20.842" height="20"> [UESTC](https://en.uestc.edu.cn/).

I have published papers at top international venues including SIGGRAPH Asia, CVPR, ICCV, ECCV, ICML, NeurIPS, ICLR and ACL, with <a href='https://scholar.google.com/citations?user=Z8PYhA4AAAAJ' target="_blank"><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations" alt="Google Scholar citations"></a> <a href='https://scholar.google.com/citations?user=Z8PYhA4AAAAJ' target="_blank"><img src="https://img.shields.io/endpoint?url={{ hurl | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=h-index" alt="Google Scholar h-index"></a>.
I have organized **5 workshops**, **1 tutorial** and **2 NTIRE challenges** at CVPR, ECCV and AAAI, and given **31 invited talks**, 9 of them at CVPR, ICCV, ICLR and AAAI, with 1 more upcoming.
📢 I'm hiring 6-month research interns in [world models](https://www.linkedin.com/jobs/view/4471500956/) and [coding agents](https://www.linkedin.com/jobs/view/4486774656/) in Singapore, and through [Tencent campus recruiting](https://join.qq.com/post_detail.html?postid=1210646470286783493) in China ([details](https://zhuanlan.zhihu.com/p/2070315664162689467)).

# Research {#research}
1. Game World Models: Persistent State, Mechanics Consistency, and Controllable Agents
2. Agentic AI: Coding Agents, Agentic VLMs, and Video Generation
3. AIGC for Games
4. Multimodal Learning & VLMs


# Projects {#projects}
<div class="pub-filters" id="proj-topic-filters">
  <button class="pub-filter-btn proj-filter-btn active" data-cat="all" onclick="filterProjects('all')">All</button>
  <button class="pub-filter-btn proj-filter-btn" data-cat="world-model" onclick="filterProjects('world-model')">World Models</button>
  <button class="pub-filter-btn proj-filter-btn" data-cat="gen-vision" onclick="filterProjects('gen-vision')">Generation & Vision</button>
</div>
<div class="pub-filters" style="margin-top:4px;">
  <button class="role-filter-btn proj-role-btn active" data-role="all" onclick="filterProjRole('all')">All Roles</button>
  <button class="role-filter-btn proj-role-btn" data-role="first-author" onclick="filterProjRole('first-author')">First Author</button>
  <button class="role-filter-btn proj-role-btn" data-role="corr-author" onclick="filterProjRole('corr-author')"><sup class="corr-lead">†</sup> Corresponding Author</button>
  <button class="role-filter-btn proj-role-btn" data-role="proj-lead" onclick="filterProjRole('proj-lead')"><sup class="corr-lead">‡</sup> Project Lead</button>
</div>
<script>
var _projTopic = 'all', _projRole = 'all';
function filterProjects(cat) {
  _projTopic = cat;
  _applyProjFilter();
  document.querySelectorAll('.proj-filter-btn').forEach(function(btn) {
    btn.classList.toggle('active', btn.dataset.cat === cat);
  });
}
function filterProjRole(role) {
  _projRole = (_projRole === role) ? 'all' : role;
  _applyProjFilter();
  document.querySelectorAll('.proj-role-btn').forEach(function(btn) {
    btn.classList.toggle('active', btn.dataset.role === _projRole);
  });
}
function _applyProjFilter() {
  document.querySelectorAll('tr.project-row[data-proj-cat]').forEach(function(tr) {
    var topicOk = _projTopic === 'all' || tr.getAttribute('data-proj-cat') === _projTopic;
    var roleOk  = _projRole  === 'all' || (tr.getAttribute('data-proj-role') || '').split(' ').indexOf(_projRole) !== -1;
    tr.style.display = (topicOk && roleOk) ? '' : 'none';
  });
}
</script>
<style>
  .project-table { width: 100%; border-collapse: collapse; table-layout: fixed; }
  .project-row td { vertical-align: top; }
  .project-row .thumb { width: 280px; overflow: hidden; }
  .project-row .info  { padding-left: 12px; }
  .venue-badge {
    position: absolute; top: 6px; left: 6px; z-index: 3;
    background: rgba(0,0,0,0.62); color: #fff;
    font-size: 11px; font-weight: 600; line-height: 1;
    padding: 4px 8px; border-radius: 4px; letter-spacing: 0.02em;
    pointer-events: none;
  }

  /* side by side 图片容器 */
  .side-by-side { display: flex; gap: 6px; width: 100%; }
  .side-by-side img {
    flex: 1; display: block; min-width: 0; height: auto;
    border-radius: 0;
  }

  /* 标题 / 副标题 / KPI：让 Demo 更贴近、更紧凑 */
  .papertitle_just {
    font-weight: 700;
    font-size: 1.05em;
    display: inline-block;
    margin-bottom: 2px;
    line-height: 1.25;
  }
  .sub {
    color:#667085;
    margin: 0 0 4px;      /* 原来 8px -> 更紧凑 */
    display: block;       /* 比 inline-block 更稳定 */
    line-height: 1.3;
  }
  .kpis {
    margin: 2px 0 4px;    /* 原来 6px 0 -> 压缩 KPI 与 Demo 的距离 */
    line-height: 1.35;    /* 原来 1.5 -> 更紧凑 */
  }
  /* 去掉 <p> 默认 margin，避免把 Demo 顶下去（关键） */
  .project-row .info p { margin-block-start: 0; margin-block-end: 0; }

  /* 链接 pill */
  .links { display:flex; align-items:center; gap:8px; margin-top: 4px; flex-wrap: wrap; }
  .links .label { color:#667085; }
  .pill {
    display:inline-block; padding:4px 10px; border-radius:999px;
    background:#f2f4f7; text-decoration:none; font-size:14px;
  }
  .pill:hover { background:#e6e9ef; }

  /* ===== 缩略图宽高比统一 =====
     Projects 一律 16:9，Publications 一律 1:1（与既有图片缩略图一致）。
     内联 style 优先级高于此处，故对尺寸相关属性使用 !important。 */
  .project-row .thumb .video-wrap,
  .project-row .thumb .side-by-side {
    aspect-ratio: 16 / 9;
    overflow: hidden;
  }
  .project-row .thumb video {
    width: 100% !important;
    height: 100% !important;
    object-fit: cover;
    display: block;
  }
  .project-row .thumb .side-by-side img {
    height: 100% !important;
    object-fit: cover;
  }
  tr[data-category] td[width="20%"] video {
    width: 100% !important;
    height: auto !important;
    aspect-ratio: 1 / 1;
    object-fit: cover;
    display: block;
  }
  /* 例外：加 class="native-ar" 的视频保持素材原始比例，不做 1:1 裁切 */
  tr[data-category] td[width="20%"] video.native-ar {
    aspect-ratio: auto !important;
    object-fit: fill;
  }

  /* 移动端 */
  @media (max-width: 600px) {
    .project-table { display:block; width:100% !important; overflow-x:hidden; }
    .project-table colgroup { display:none; }
    .project-table tbody { display:block; width:100%; }
    .project-row { display:block; width:100%; margin-bottom:16px; }
    .project-row td { display:block; width:100% !important; box-sizing:border-box; }
    .project-row .thumb { width:100% !important; margin-bottom:8px; padding:0; }
    .side-by-side { flex-direction: row; width:100%; }
    .side-by-side img { width: calc(50% - 3px); flex: none; }
    .project-row .info { padding-left: 0; padding-top:0; font-size: 0.9em; }
  }
</style>

<table class="project-table" cellspacing="0" cellpadding="10">
  <colgroup>
    <col style="width:280px"><col>
  </colgroup>
  <tbody>


    <!-- UnboundRun -->
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">arXiv 2026</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="https://yeyinglab.github.io/UnboundRun/assets/media/oil-memory.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://yeyinglab.github.io/UnboundRun/">
          <span class="papertitle_just">UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory</span>
        </a><br>
        Xiyao Deng, Zhiyang Deng, Xingyi Yang<sup class="corr-lead">†</sup>, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://yeyinglab.github.io/UnboundRun/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2612.02942">arXiv</a>
          <a href="https://github.com/YeyingLab/UnboundRun"><img src="https://img.shields.io/github/stars/YeyingLab/UnboundRun?style=social&label=%E2%98%85" alt="GitHub stars"></a>
          <a class="pill" href="https://huggingface.co/YeyingLab/UnboundRun">Model</a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">Run an endless parkour course that keeps growing, at 40 FPS on three GPUs; 3D visibility-guided memory cuts revisit LPIPS from 0.380 to 0.314.</span>
      </td>
    </tr>

    <!-- MaLiang -->
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">Open Source 2026</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/maliang_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://yeyinglab.github.io/MaLiang/">
          <span class="papertitle_just">MaLiang: Painting Playable Game Worlds from Numbers</span>
        </a><br>
        Zhiyang Deng<sup class="eq-contrib">*</sup>, Shushan Xu<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://yeyinglab.github.io/MaLiang/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2611.35782">arXiv</a>
          <a href="https://github.com/YeyingLab/MaLiang"><img src="https://img.shields.io/github/stars/YeyingLab/MaLiang?style=social&label=%E2%98%85" alt="GitHub stars"></a>
          <a class="pill" href="https://huggingface.co/YeyingLab/MaLiang">Model</a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">Paint a map, and the world follows: the game writes one number per pixel, and a 5B video model paints it live at 22 FPS on one GPU.</span>
      </td>
    </tr>

    <!-- Wizard -->
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">arXiv 2026</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/wizard_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://wyzardwu.github.io/wizard/">
          <span class="papertitle_just">Wizard: Manipulate Any World in Real Time via Agentic Control</span>
        </a><br>
        Yuzhe Wu<sup class="eq-contrib">*</sup>, Zijun Lin<sup class="eq-contrib">*</sup>, Cheston Tan, Bihan Wen, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://wyzardwu.github.io/wizard/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2610.40339">arXiv</a>
          <a href="https://github.com/YeyingLab/Wizard"><img src="https://img.shields.io/github/stars/YeyingLab/Wizard?style=social&label=%E2%98%85" alt="GitHub stars"></a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">Reshape any world in plain language: agents build proxies that a video model renders at 20 FPS in 2 steps.</span>
      </td>
    </tr>

    <!-- GameCrafter -->
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">Preprint 2026</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/gamecrafter_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://yeyinglab.github.io/GameCrafter/">
          <span class="papertitle_just">GameCrafter: An Agentic Framework for Multi-Gameplay Game World Generation</span>
        </a><br>
        Zhiyang Deng<sup class="eq-contrib">*</sup>, Xiyao Deng<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://yeyinglab.github.io/GameCrafter/">Project</a>
          <a class="pill" href="https://github.com/YeyingLab/GameCrafter/blob/main/paper/GameCrafter.pdf">Paper</a>
          <a href="https://github.com/YeyingLab/GameCrafter"><img src="https://img.shields.io/github/stars/YeyingLab/GameCrafter?style=social&label=%E2%98%85" alt="GitHub stars"></a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">One prompt builds a multi-gameplay 3D game world; best overall score (87.77) on a ten-task benchmark.</span>
      </td>
    </tr>

    <!-- ActionRoPE -->
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">ICLR 2027</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/actionrope_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://yeyinglab.github.io/ActionRoPE/">
          <span class="papertitle_just">ActionRoPE: Action as Coordinates for Spatially Consistent Control in Planar-Camera Game World Models</span>
        </a><br>
        Zhiyang Deng, Yuzhe Wu, Zijun Lin, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://yeyinglab.github.io/ActionRoPE/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2610.25861">arXiv</a>
          <a href="https://github.com/YeyingLab/ActionRoPE"><img src="https://img.shields.io/github/stars/YeyingLab/ActionRoPE?style=social&label=%E2%98%85" alt="GitHub stars"></a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">Encodes actions as world-coordinate rotary positions: 66% less revisit drift than the best baseline, on 1.3B–33B backbones.</span>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">ICLR 2027</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/gamedirector_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://jimntu.github.io/gamedirector/">
          <span class="papertitle_just">GameDirector: Decoupling Gameplay Logic from Rendering for Player-Configurable Game World Models</span>
        </a><br>
        Zijun Lin<sup class="eq-contrib">*</sup>, Zhiyang Deng<sup class="eq-contrib">*</sup>, Yuzhe Wu, Bihan Wen, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://jimntu.github.io/gamedirector/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2609.25652">arXiv</a>
          <a href="https://github.com/YeyingLab/GameDirector"><img src="https://img.shields.io/github/stars/YeyingLab/GameDirector?style=social&label=%E2%98%85" alt="GitHub stars"></a>
          <a class="pill" href="https://huggingface.co/YeyingLab/GameDirector">Model</a>
          <a class="pill" href="https://huggingface.co/datasets/YeyingLab/GameDirector-Training-Data">Dataset</a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">An agent runs game rules, states and NPC tactics; a video world model renders them, raising boss action quality by 39.9%+.</span>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">ICLR 2027</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/h3world_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://danzer1xxxxchan.github.io/H3-World/">
          <span class="papertitle_just">H3-World: Turning Language Understanding into World Control</span>
        </a><br>
        Danze Chen<sup class="eq-contrib">*</sup>, Zeqing Wang<sup class="eq-contrib">*</sup>, Ziyue Lin, Xingyi Yang<sup class="corr-lead">†</sup>, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://danzer1xxxxchan.github.io/H3-World/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2609.01560">arXiv</a>
          <a href="https://github.com/YeyingLab/H3-World"><img src="https://img.shields.io/github/stars/YeyingLab/H3-World?style=social&label=%E2%98%85" alt="GitHub stars"></a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">Turns a video generator's language understanding into character and camera control with only 0.199% trainable parameters.</span>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">AAAI 2027</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/worldmind_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://yeyinglab.github.io/WorldMind/">
          <span class="papertitle_just">WorldMind: Decoupled Game World Model for State-Aware NPC Behavior</span>
        </a><br>
        Zhiyang Deng, Boran Zhang, Danze Chen, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://yeyinglab.github.io/WorldMind/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2608.21439">arXiv</a>
          <a href="https://github.com/YeyingLab/WorldMind"><img src="https://img.shields.io/github/stars/YeyingLab/WorldMind?style=social&label=%E2%98%85" alt="GitHub stars"></a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">The first decoupled game world model, closing the loop from understanding to generation; preferred in ~70% of comparisons.</span>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">arXiv 2026</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/stateplay_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://jimntu.github.io/stateplay_page/">
          <span class="papertitle_just">StatePlay: State-Aware Game World Models for Mechanics-Consistent Generation</span>
        </a><br>
        Zijun Lin, Zeqing Wang, Cheston Tan, Bihan Wen, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://jimntu.github.io/stateplay_page/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2607.26754">arXiv</a>
          <a href="https://github.com/YeyingLab/StatePlay"><img src="https://img.shields.io/github/stars/YeyingLab/StatePlay?style=social&label=%E2%98%85" alt="GitHub stars"></a>
          <a class="pill" href="https://huggingface.co/YeyingLab/StatePlay">Model</a>
          <a class="pill" href="https://huggingface.co/datasets/YeyingLab/StatePlay-Dataset">Dataset</a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">Jointly generates frames and internal game states (health, meters, timers), improving mechanics fidelity by 18.6%.</span>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">ICLR 2027</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/reactivegwm_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://yeyinglab.github.io/ReactiveGWM/">
          <span class="papertitle_just">ReactiveGWM: Flexible Control and NPC Reactivity in Game World Models</span>
        </a><br>
        Zeqing Wang, Danze Chen, Zhaohu Xing, Zizhao Tong, Yinhan Zhang, Xingyi Yang<sup class="corr-lead">†</sup>, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup><br>
        <div class="links">
          <a class="pill" href="https://yeyinglab.github.io/ReactiveGWM/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2605.15256">arXiv</a>
          <a href="https://github.com/YeyingLab/ReactiveGWM"><img src="https://img.shields.io/github/stars/YeyingLab/ReactiveGWM?style=social&label=%E2%98%85" alt="GitHub stars"></a>
          <a class="pill" href="https://huggingface.co/YeyingLab/ReactiveGWM-v2-Models">Model</a>
          <a class="pill" href="https://huggingface.co/datasets/YeyingLab/ReactiveGWM-v2-Datasets">Dataset</a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">Assign player or NPC roles to any character at start, and one model simulates both player-controlled moves and reactive NPC responses.</span>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="corr-author proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">arXiv 2026</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/scope_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://yeyinglab.github.io/SCOPE/">
          <span class="papertitle_just">SCOPE: Simulating Cross-game Operations in Playable Environments for FPS World Models</span>
        </a><br>
        Zizhao Tong, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup>, Hongfeng Lai, Zeqing Wang, Zhaohu Xing, Kexu Cheng, Haoran Xu, Zhao Pu, Shangwen Zhu, Ruili Feng, Jian Zhao, Yan Zhang, Hao Tang, Ling Shao<sup class="corr-lead">†</sup><br>
        <div class="links">
          <a class="pill" href="https://yeyinglab.github.io/SCOPE/">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2605.23345">arXiv</a>
          <a href="https://github.com/YeyingLab/SCOPE"><img src="https://img.shields.io/github/stars/YeyingLab/SCOPE?style=social&label=%E2%98%85" alt="GitHub stars"></a>
          <a class="pill" href="https://huggingface.co/YeyingLab/SCOPE">Model</a>
          <a class="pill" href="https://huggingface.co/datasets/YeyingLab/CrossFPS-train">Dataset</a>
          <a class="pill" href="https://mp.weixin.qq.com/s/G-MkB84-rH8rEVT3m4UPTw">Link</a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">An interactive FPS world model trained on CrossFPS, the first multi-game FPS dataset: 69K clips, 7 titles, 10-DoF controls.</span>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="world-model" data-proj-role="proj-lead">
      <td class="thumb">
        <div class="video-wrap" style="position:relative;">
          <span class="venue-badge">arXiv 2026</span>
          <video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
            <source src="./files/incantation_demo.mp4" type="video/mp4" />
          </video>
        </div>
      </td>
      <td class="info">
        <a href="https://matrixteam-ai.github.io/pages/Incanation">
          <span class="papertitle_just">Incantation: Natural Language as the Action Interface for Multi-Entity Video World Models</span>
        </a><br>
        Shangwen Zhu<sup class="eq-contrib">*</sup>, Qianyu Peng<sup class="eq-contrib">*</sup>, Zhao Pu<sup class="eq-contrib">*</sup>, Zhilei Shu, Xiangrui Ke, Zhaohu Xing, Zizhao Tong, Zeqing Wang, Xinyu Cui, Zian Zheng, Huangji Wang, Jian Zhao, <strong>Yeying Jin</strong><sup class="corr-lead">‡</sup>, Fan Cheng<sup class="corr-lead">†</sup>, Ruili Feng<sup class="corr-lead">†</sup><br>
        <div class="links">
          <a class="pill" href="https://matrixteam-ai.github.io/pages/Incanation">Project</a>
          <a class="pill" href="https://arxiv.org/abs/2605.18601">arXiv</a>
          <a href="https://github.com/zhushangwen/Incantation"><img src="https://img.shields.io/badge/%E2%98%85-34-blue?style=social&logo=github" alt="GitHub stars"></a>
          <a class="pill" href="https://www.reactor.inc/incantation">Play</a>
          <a class="pill" href="https://huggingface.co/MatrixTeam/Incantation_preview_margit">Model</a>
          <a class="pill" href="https://huggingface.co/datasets/MatrixTeam/incantation-elden-ring-scenes">Dataset</a>
        </div>
        <span class="sub" style="display:block; margin-top:8px; line-height:1.5;">A natural-language action interface for multi-entity control: 89% cross-entity transfer success vs. 43% for action-ID baselines.</span>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="gen-vision" data-proj-role="first-author">
      <td class="thumb">
        <div class="side-by-side">
          <img src="./files/HOK_Poster_before.png" alt="HOK poster before">
          <img src="./files/HOK_Poster_after.png"  alt="HOK poster after">
        </div>
      </td>
      <td class="info">
        <a href="https://camp.honorofkings.com/h5/app/index.html#/poster-design/home">
          <span class="papertitle_just">Honor of Kings (HOK) &mdash; AI Portrait, Detective &amp; Esports Posters</span>
        </a><br>
        <span class="sub"><em>HOK Flowborn Dimensional Editor</em> &bull; Jun 2025 &ndash; Present</span>
        <p class="kpis">
          <span class="kpi-n">22.5K</span> players &middot; <span class="kpi-n">2.1M</span> posters generated<br>
          Shipped in-game &mdash; Battle Loading, In-Game Hero, In-Game Popup &middot; <span class="kpi-n">80%</span> in-game display<br>
          <span class="kpi-n">99%</span> positive sentiment &middot; one-click sharing to HOK Camp, X, Instagram, Facebook
        </p>
        <div class="links">
          <span class="label">Demo:</span>
          <a class="pill" href="https://camp.honorofkings.com/h5/app/index.html#/poster-design/home">Online Generation</a>
          <a class="pill" href="https://www.douyin.com/video/7523274499287518523">Video (CN)</a>
          <a class="pill" href="https://youtu.be/BKT8AuaVNB8?si=GqO5OWlHhu5jNIL5">Video (EN)</a>
        </div>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="gen-vision" data-proj-role="first-author">
      <td class="thumb">
        <div class="side-by-side">
          <img src="./files/HOK_Creator_before.png" alt="HOK Creator before">
          <img src="./files/HOK_Creator_after.png"  alt="HOK Creator after">
        </div>
      </td>
      <td class="info">
        <a href="https://camp.honorofkings.com/studio?creator-tools=%2Fout%2Fhok-tools#/create-tools">
          <span class="papertitle_just">Honor of Kings &mdash; AIUGC Online Hero Generation</span>
        </a><br>
        <span class="sub"><em>HOK Creator Studio</em> • Dec 2024 – Present</span>
        <p class="kpis">
          <span class="kpi-n">58K</span> AI images generated · <span class="kpi-n">22%</span> save rate<br>
          <span class="kpi-n">35K+</span> active users<br>
          <span class="kpi-n">98</span> heroes · <span class="kpi-n">12</span> styles · <span class="kpi-n">13s</span> generation time
        </p>
        <div class="links">
          <span class="label">Demo:</span>
          <a class="pill" href="https://camp.honorofkings.com/studio?creator-tools=%2Fout%2Fhok-tools#/create-tools">Online Generation</a>
          <a class="pill" href="https://www.bilibili.com/video/BV1vDXhY9EDG/?share_source=copy_web&vd_source=2da049ce4677af057256ebc4a00a8292">Video (CN)</a>
          <a class="pill" href="https://youtu.be/yEi3F9aZaaU?si=2nJls3ACbN7gsabV">Video (EN)</a>
        </div>
      </td>
    </tr>
    <tr class="project-row" data-proj-cat="gen-vision" data-proj-role="first-author">
      <td class="thumb">
        <div class="side-by-side">
          <img src="./files/HOK_PGC_before.png" alt="HOK PGC before">
          <img src="./files/HOK_PGC_after.png"  alt="HOK PGC after">
        </div>
      </td>
      <td class="info">
        <a href="https://camp.honorofkings.com/studio?creator-tools=%2Fout%2Fhok-tools#/library?oneLevelTabs=51">
          <span class="papertitle_just">Honor of Kings &mdash; AIPGC Avatars &amp; Stickers</span>
        </a><br>
        <span class="sub"><em>HOK Avatar Center</em> • Jul 2024 – Nov 2024</span>
        <p class="kpis">
          <span class="kpi-n">12</span> launches · <span class="kpi-n">98</span> heroes · <span class="kpi-n">2</span> styles · <span class="kpi-n">2</span> Halloween themes<br>
          <span class="kpi-n">600K+</span> impressions · <span class="kpi-n">60K</span> engagements<br>
          Shared as avatars and sticker packs on HOK Camp, VK, X, Instagram, Facebook, WhatsApp and Discord
        </p>
        <div class="links">
          <span class="label">Demo:</span>
          <a class="pill" href="https://camp.honorofkings.com/studio?creator-tools=%2Fout%2Fhok-tools#/library?oneLevelTabs=51">Avatar Center</a>
          <a class="pill" href="https://www.bilibili.com/video/BV1eHe5zPEVk/?share_source=copy_web&vd_source=2da049ce4677af057256ebc4a00a8292">Video (CN)</a>
          <a class="pill" href="https://youtu.be/vdVQxsIBEes">Video (EN)</a>
        </div>
      </td>
    </tr>
  </tbody>
</table>



# Publications {#publications}
<style type="text/css">
    /* Color scheme stolen from Sergey Karayev */
    a {
    color: #1772d0;
    text-decoration:none !important;
    }
    a:focus, a:hover {
    color: #f09228;
    text-decoration:none !important;
    }
    table,td,th,tr{
    	border:none !important;
    }
    body,td,th,tr,p,a {
    font-family: 'Lato', Verdana, Helvetica, sans-serif;
    font-size: 14px;
    }
    strong {
    font-family: 'Lato', Verdana, Helvetica, sans-serif;
    font-size: 14px;
    }
    heading {
    font-family: 'Lato', Verdana, Helvetica, sans-serif;
    font-size: 22px;
    }
    papertitle {
    font-family: 'Lato', Verdana, Helvetica, sans-serif;
    font-size: 14px;
    font-weight: 700;
    }
    papertitle_just {
    font-family: 'Lato', Verdana, Helvetica, sans-serif;
    font-size: 14px;
    font-weight: 700;
    text-align: justify;
    }
    name {
    font-family: 'Lato', Verdana, Helvetica, sans-serif;
    font-size: 32px;
    }
    .one
    {
    width: 160px;
    height: 160px;
    position: relative;
    }
    .two
    {
    width: 160px;
    height: 160px;
    position: absolute;
    transition: opacity .2s ease-in-out;
    -moz-transition: opacity .2s ease-in-out;
    -webkit-transition: opacity .2s ease-in-out;
    }
    .fade {
     transition: opacity .2s ease-in-out;
     -moz-transition: opacity .2s ease-in-out;
     -webkit-transition: opacity .2s ease-in-out;
    }
    span.highlight {
        background-color: #ffffd0;
    }
    table td em { color: #555; }
    .pub-filters { margin: 8px 0 12px 0; }
    .pub-filter-btn {
        display: inline-block; margin: 3px 4px 3px 0;
        padding: 4px 14px; border-radius: 20px; font-size: 13px;
        cursor: pointer; border: 1.5px solid #ccc;
        background: #f8f8f8; color: #444; font-weight: 500;
        transition: all .15s;
    }
    .pub-filter-btn:hover { border-color: #1772d0; color: #1772d0; background: #eef3fb; }
    .pub-filter-btn.active { background: #1772d0; color: #fff; border-color: #1772d0; }
    sup.eq-contrib { color: #f09228; font-weight: bold; }
    sup.corr-lead  { color: #1772d0; }
    .role-filter-btn {
        display: inline-block; margin: 2px 3px 2px 0;
        padding: 2px 10px; border-radius: 20px; font-size: 12px;
        cursor: pointer; border: 1px solid #ddd;
        background: #fafafa; color: #666; font-weight: 500;
        transition: all .15s;
    }
    .role-filter-btn:hover { border-color: #888; color: #333; }
    .role-filter-btn.active { background: #eef3fb; color: #1772d0; border-color: #1772d0; font-weight: 600; }
    .pub-views { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; margin-bottom: 6px; }
    .pub-view-btn {
      border: 1px solid #d0d5dd; background: #fff; color: #475467;
      border-radius: 999px; padding: 4px 13px; font-size: 13px; font-weight: 600;
      cursor: pointer; line-height: 1.5;
    }
    .pub-view-btn:hover { border-color: #1772d0; color: #1772d0; }
    .pub-view-btn.active { background: #1772d0; border-color: #1772d0; color: #fff; }
    .pub-views-label { margin-left: auto; color: #98a2b3; font-size: 12px; letter-spacing: 0.04em; }
    @media (max-width: 600px) { .pub-views-label { margin-left: 0; width: 100%; } }
    /* 默认只显示 Selected；JS 接管后移除 pubs-initial，无 JS 时也有合理回退 */
    table.pubs-initial tr[data-category]:not([data-category~="selected"]) { display: none; }
    .pub-note { margin: 2px 0 10px; padding: 8px 12px; border-radius: 8px; background: #f5f8fc; color: #475467; font-size: 13px; line-height: 1.5; }
    .pub-note[hidden] { display: none; }
    .pub-note button { margin-left: 8px; border: 1px solid #1772d0; background: #fff; color: #1772d0; border-radius: 999px; padding: 2px 12px; font-size: 12px; font-weight: 600; cursor: pointer; }
    .pub-note button:hover { background: #eef3fb; }
    .publication-authors { margin: 0; }
    .publication-authors summary { display: block; list-style: none; cursor: pointer; }
    .publication-authors summary::-webkit-details-marker { display: none; }
    .publication-authors summary:focus-visible { outline: 2px solid #1772d0; outline-offset: 3px; }
    .publication-authors .authors-show,
    .publication-authors .authors-hide { color: #1772d0; font-size: 12px; }
    .publication-authors .authors-show { display: block; margin-top: 3px; }
    .publication-authors .authors-hide { display: none; }
    .publication-authors[open] .authors-preview,
    .publication-authors[open] .authors-show { display: none; }
    .publication-authors[open] .authors-hide { display: inline; }
    .publication-authors .authors-full { margin-top: 4px; overflow-wrap: anywhere; }
</style>
<!-- ################################  CONTENT START  ##################################################-->
<div class="pub-views" id="pub-view-filters">
  <button class="pub-view-btn active" data-view="selected" onclick="filterPubView('selected')">Selected</button>
  <button class="pub-view-btn" data-view="all" onclick="filterPubView('all')">All Publications</button>
  <button class="pub-view-btn" data-view="surveys-challenges" onclick="filterPubView('surveys-challenges')">Surveys, Benchmarks &amp; Challenges</button>
  <span class="pub-views-label">Filters</span>
</div>
<div class="pub-filters" id="pub-topic-filters">
  <button class="pub-filter-btn active" data-cat="all" onclick="filterPubs('all')">All Topics</button>
  <button class="pub-filter-btn" data-cat="world-model" onclick="filterPubs('world-model')">World Models</button>
  <button class="pub-filter-btn" data-cat="agentic-ai" onclick="filterPubs('agentic-ai')">Agentic AI</button>
  <button class="pub-filter-btn" data-cat="gen-vision" onclick="filterPubs('gen-vision')">Generation &amp; Vision</button>
  <button class="pub-filter-btn" data-cat="multimodal" onclick="filterPubs('multimodal')">Multimodal Learning</button>
  <button class="pub-filter-btn" data-cat="security" onclick="filterPubs('security')">Security</button>
</div>
<div class="pub-filters" style="margin-top:4px;">
  <button class="role-filter-btn pub-role-btn active" data-role="all" onclick="filterPubRole('all')">All Roles</button>
  <button class="role-filter-btn pub-role-btn" data-role="first-author" onclick="filterPubRole('first-author')">First Author</button>
  <button class="role-filter-btn pub-role-btn" data-role="eq-contrib" onclick="filterPubRole('eq-contrib')"><sup class="eq-contrib">*</sup> Equal Contribution</button>
  <button class="role-filter-btn pub-role-btn" data-role="corr-author" onclick="filterPubRole('corr-author')"><sup class="corr-lead">&dagger;</sup> Corresponding Author</button>
  <button class="role-filter-btn pub-role-btn" data-role="proj-lead" onclick="filterPubRole('proj-lead')"><sup class="corr-lead">&Dagger;</sup> Project Lead</button>
</div>
<script>
var _pubView = 'selected', _pubTopic = 'all', _pubRole = 'all';
function filterPubView(v) {
  _pubView = v;
  _applyPubFilter();
  document.querySelectorAll('#pub-view-filters .pub-view-btn').forEach(function(btn) {
    btn.classList.toggle('active', btn.dataset.view === v);
  });
}
function filterPubs(cat) {
  _pubTopic = cat;
  _applyPubFilter();
  document.querySelectorAll('#pub-topic-filters .pub-filter-btn').forEach(function(btn) {
    btn.classList.toggle('active', btn.dataset.cat === cat);
  });
}
function filterPubRole(role) {
  _pubRole = (_pubRole === role) ? 'all' : role;
  _applyPubFilter();
  document.querySelectorAll('.pub-role-btn').forEach(function(btn) {
    btn.classList.toggle('active', btn.dataset.role === _pubRole);
  });
}
function _applyPubFilter() {
  var tbl = document.getElementById('pub-table');
  if (tbl) { tbl.classList.remove('pubs-initial'); }
  var shown = 0;
  document.querySelectorAll('tr[data-category]').forEach(function(tr) {
    var cats    = (tr.dataset.category || '').split(' ');
    var viewOk  = _pubView === 'all'
      || (_pubView === 'surveys-challenges'
            ? (cats.indexOf('survey') !== -1 || cats.indexOf('benchmark') !== -1 || cats.indexOf('workshop') !== -1)
            : cats.indexOf(_pubView) !== -1);
    var topicOk = _pubTopic === 'all' || cats.indexOf(_pubTopic) !== -1;
    var roleOk  = _pubRole  === 'all' || (tr.dataset.role || '').split(' ').indexOf(_pubRole) !== -1;
    var show = viewOk && topicOk && roleOk;
    tr.style.display = show ? '' : 'none';
    if (show) { shown++; }
  });
  var empty = document.getElementById('pub-empty');
  if (empty) { empty.hidden = shown > 0; }
  var wm = document.getElementById('pub-wm-note');
  if (wm) { wm.hidden = _pubTopic !== 'world-model'; }
}
function resetPubFilters() {
  _pubRole = 'all';
  document.querySelectorAll('.pub-role-btn').forEach(function(btn) {
    btn.classList.toggle('active', btn.dataset.role === 'all');
  });
  _pubTopic = 'all';
  document.querySelectorAll('#pub-topic-filters .pub-filter-btn').forEach(function(btn) {
    btn.classList.toggle('active', btn.dataset.cat === 'all');
  });
  filterPubView('all');
}
</script>
<p class="pub-note" id="pub-wm-note" hidden>Game world model papers (Wizard, GameCrafter, GameDirector, WorldMind, StatePlay and more) are listed in <a href="#projects">Projects</a>.</p>
<p class="pub-note" id="pub-empty" hidden>No papers match these filters.<button type="button" onclick="resetPubFilters()">Reset filters</button></p>
<table id="pub-table" class="pubs-initial" width="100%" align="center" border="0" cellspacing="0" cellpadding="10">
<tbody>
<!-- ############################ Put your publications below this! ####################################-->

<!-- ###################################################################################################-->
<!-- Paper SIGGRAPH26 LatentDance -->
<tr data-category="selected gen-vision" data-role="eq-contrib" >
<td width="20%">
<div style="position:relative;">
<span class="venue-badge">SIGGRAPH Asia 2026</span>
<video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
  <source src="./files/latentdance_demo.mp4" type="video/mp4">
</video>
</div>
</td>
<td valign="top" width="80%">
  <a href="https://yyang181.github.io/LatentDance">
    <papertitle_just>LatentDance: Towards Realistic and Dynamic Character Animation via Identity-Aware Motion Representation</papertitle_just>
  </a>
  <br>
  Yixin Yang<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="eq-contrib">*</sup>, Jiawei Zhang, Long Sun, Xu Cheng<sup class="corr-lead">‡</sup>, Jinshan Pan<sup class="corr-lead">†</sup>
  <br>
  <em>SIGGRAPH Asia</em>, 2026, Kuala Lumpur, Malaysia <br>
<a href="https://github.com/yyang181/LatentDance/blob/main/assets/paper/LatentDance_paper.pdf">Paper</a>
|
<a href="https://github.com/yyang181/LatentDance"><img src="https://img.shields.io/badge/%E2%98%85-5-blue?style=social&logo=github"></a>
|
<a href="https://yyang181.github.io/LatentDance">Project</a>
<p></p>
<p>Warps the reference character's own latents along the skeleton, not sparse-to-dense pose alignment; best FVD on TikTok.</p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper ACMMM26 BooM-VVT -->
<tr data-category="gen-vision selected" data-role="corr-author proj-lead" >
<td width="20%">
<div style="position:relative;">
<span class="venue-badge">ACM MM 2026</span>
<video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
  <source src="./files/acmmm26_boomvvt_demo.mp4" type="video/mp4">
</video>
</div>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2609.04120">
    <papertitle_just>BooM-VVT: Boosting Mask-Free Video Virtual Try-On with Image-Level Pseudo Data</papertitle_just>
  </a>
  <br>
  Wei Zhang, Xin Li, Peishu Shi, Jialin Gao, Xuekang Peng, Zhichao Lian<sup class="corr-lead">†</sup>, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup>
  <br>
  <em>ACM MM</em>, 2026, Rio de Janeiro, Brazil <br>
<a href="https://arxiv.org/abs/2609.04120">arXiv</a>
|
<a href="https://github.com/YeyingLab/BooM-VVT"><img src="https://img.shields.io/github/stars/YeyingLab/BooM-VVT?style=social&label=%E2%98%85"></a>
|
<a href="https://yeyinglab.github.io/BooM-VVT/">Project</a>
<p></p>
<p>Mask-free video try-on learned from image-level pseudo data; released with the OmniView dataset.</p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper StoryEngine -->
<tr data-category="agentic-ai gen-vision selected" data-role="corr-author proj-lead" >
<td width="20%">
<div style="position:relative;">
<span class="venue-badge">arXiv 2026</span>
<video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
  <source src="./files/storyengine_demo.mp4" type="video/mp4">
</video>
</div>
</td>
<td valign="top" width="80%">
  <a href="https://yeyinglab.github.io/StoryEngine/">
    <papertitle_just>StoryEngine: A State-Grounded Agentic Framework for Video Storytelling</papertitle_just>
  </a>
  <br>
  Yingrui Wang<sup class="eq-contrib">*</sup>, Zeqing Wang<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup>
  <br>
  <em>arXiv preprint</em>, 2026<br>
<a href="https://arxiv.org/abs/2609.33627">arXiv</a>
|
<a href="https://github.com/YeyingLab/StoryEngine"><img src="https://img.shields.io/github/stars/YeyingLab/StoryEngine?style=social&label=%E2%98%85"></a>
|
<a href="https://yeyinglab.github.io/StoryEngine/">Project</a>
<p></p>
<p>Tracks story state across shots so each event carries forward, keeping long multi-shot videos causally coherent.</p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper WorldFoundry -->
<tr data-category="world-model benchmark" >
<td width="20%">
<div style="position:relative;">
<span class="venue-badge">arXiv 2026</span>
<img src="./files/worldfoundry.jpg" alt="WorldFoundry" style="width:100%; height:auto; display:block;">
</div>
</td>
<td valign="top" width="80%">
  <a href="https://openenvision.org/WorldFoundry">
    <papertitle_just>WorldFoundry: Towards Unified Infrastructure for World Intelligence</papertitle_just>
  </a>
  <br>
<details class="publication-authors" id="worldfoundry-authors">
    <summary>
      <span class="authors-preview">Juanxi Tian, Jiadong Hou, Baiang Li, &hellip;, <strong>Yeying Jin</strong>, &hellip;, Wei Xiong, Enze Xie, Wanhua Li</span>
      <span class="authors-show">Show All Authors</span>
      <span class="authors-hide">Show Fewer</span>
    </summary>
    <div class="authors-full">Juanxi Tian, Jiadong Hou, Baiang Li, Xin Lin, Zhengbo Jiao, Weijia Zhang, <strong>Yeying Jin</strong>, Truong Nguyen, Haitian Zheng, Zhifei Zhang, Jianfei Yang, Ming-Hsuan Yang, Felix Heide, Wei Xiong, Enze Xie, Wanhua Li</div>
  </details>
  <br>
  <em>arXiv preprint</em>, 2026<br>
<a href="https://arxiv.org/abs/2611.10771">arXiv</a>
|
<a href="https://github.com/OpenEnvision/WorldFoundry"><img src="https://img.shields.io/github/stars/OpenEnvision/WorldFoundry?style=social&label=%E2%98%85"></a>
|
<a href="https://openenvision.org/WorldFoundry">Project</a>
<p></p>
<p>One framework to run and evaluate world models: 270 models, 74 benchmarks and 62 metrics across video, 3D, 4D, interactive and embodied worlds.</p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper Agentic World Modeling -->
<tr data-category="world-model agentic-ai survey" onmouseout="arxiv26_AgenticWM_stop()" onmouseover="arxiv26_AgenticWM_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">arXiv 2026</span>
<div class="two" id='arxiv26_AgenticWM_image'>
<img src="./files/arxiv26_AgenticWM.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/arxiv26_AgenticWM.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
<script type="text/javascript">
function arxiv26_AgenticWM_start() {
document.getElementById('arxiv26_AgenticWM_image').style.opacity = "1";
}
function arxiv26_AgenticWM_stop() {
document.getElementById('arxiv26_AgenticWM_image').style.opacity = "0";
}
arxiv26_AgenticWM_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2604.22748">
    <papertitle_just>Agentic World Modeling: Foundations, Capabilities, Laws, and Beyond</papertitle_just>
  </a>
  <br>
<details class="publication-authors" id="agentic-wm-authors">
    <summary>
      <span class="authors-preview">Meng Chu<sup class="eq-contrib">*</sup>, Xuan Billy Zhang<sup class="eq-contrib">*</sup>, Kevin Qinghong Lin<sup class="eq-contrib">*</sup>, &hellip;, <strong>Yeying Jin</strong>, &hellip;, Ziwei Liu<sup class="corr-lead">†</sup>, Philip Torr<sup class="corr-lead">†</sup>, Jiaya Jia<sup class="corr-lead">†</sup></span>
      <span class="authors-show">Show All Authors</span>
      <span class="authors-hide">Show Fewer</span>
    </summary>
    <div class="authors-full">Meng Chu<sup class="eq-contrib">*</sup>, Xuan Billy Zhang<sup class="eq-contrib">*</sup>, Kevin Qinghong Lin<sup class="eq-contrib">*</sup>, Lingdong Kong<sup class="eq-contrib">*</sup>, Jize Zhang<sup class="eq-contrib">*</sup>, Teng Tu<sup class="eq-contrib">*</sup>, Weijian Ma<sup class="eq-contrib">*</sup>, Ziqi Huang, Senqiao Yang, Wei Huang, <strong>Yeying Jin</strong>, Zhefan Rao, Jinhui Ye, Xinyu Lin, Xichen Zhang, Qisheng Hu, Shuai Yang, Leyang Shen, Wei Chow, Yifei Dong, Fengyi Wu, Quanyu Long, Bin Xia, Shaozuo Yu, Mingkang Zhu, Wenhu Zhang, Jiehui Huang, Haokun Gui, Haoxuan Che<sup class="corr-lead">†</sup>, Long Chen<sup class="corr-lead">†</sup>, Qifeng Chen<sup class="corr-lead">†</sup>, Wenxuan Zhang<sup class="corr-lead">†</sup>, Wenya Wang<sup class="corr-lead">†</sup>, Xiaojuan Qi<sup class="corr-lead">†</sup>, Yang Deng<sup class="corr-lead">†</sup>, Yanwei Li<sup class="corr-lead">†</sup>, Mike Zheng Shou<sup class="corr-lead">†</sup>, Zhi-Qi Cheng<sup class="corr-lead">†</sup>, See-Kiong Ng<sup class="corr-lead">†</sup>, Ziwei Liu<sup class="corr-lead">†</sup>, Philip Torr<sup class="corr-lead">†</sup>, Jiaya Jia<sup class="corr-lead">†</sup></div>
  </details>
  <br>
  <em>arXiv preprint</em>, 2026<br>
<a href="https://arxiv.org/abs/2604.22748">arXiv</a>
|
<a href="https://github.com/matrix-agent/awesome-agentic-world-modeling"><img src="https://img.shields.io/badge/%E2%98%85-337-blue?style=social&logo=github"></a>
|
<a href="https://agentic-world-modeling.xyz/">Project</a>
<p></p>
</td>
</tr>
<tr data-category="survey world-model" >
<td width="20%">
<div style="position:relative;">
<span class="venue-badge">arXiv 2026</span>
<video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
  <source src="./files/aiforgames_demo.mp4" type="video/mp4">
</video>
</div>
</td>
<td valign="top" width="80%">
  <a href="https://eurekaleo.github.io/awesome-ai-for-games/">
    <papertitle_just>AI for Games in the Foundation Model Era</papertitle_just>
  </a>
  <br>
  Meng Luo, Yanlin Li, Hao Li, Hongzhan Lin, Pengfei Zhou, Tianjie Ju, Ran Zhang, <strong>Yeying Jin</strong>, Mong-Li Lee, Wynne Hsu
  <br>
  <em>arXiv preprint</em>, 2026<br>
<a href="https://arxiv.org/abs/2609.16679">arXiv</a>
|
<a href="https://github.com/Eurekaleo/awesome-ai-for-games"><img src="https://img.shields.io/github/stars/Eurekaleo/awesome-ai-for-games?style=social&label=%E2%98%85"></a>
|
<a href="https://eurekaleo.github.io/awesome-ai-for-games/">Project</a>
<p></p>
<p>Organizes AI across the game lifecycle into six roles, and maps how outputs transfer between them.</p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper ECCV26 MagicPrompt -->
<tr data-category="gen-vision selected" data-role="corr-author" >
<td width="20%">
<div style="position:relative;">
<span class="venue-badge">ECCV 2026</span>
<video autoplay loop muted playsinline class="native-ar" style="width:100%; height:auto; display:block;">
  <source src="./files/magicprompt_demo.mp4" type="video/mp4">
</video>
</div>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2607.14595">
    <papertitle_just>MagicPrompt: Ultra-Lightweight Prompt Tuning for Video Generation</papertitle_just>
  </a>
  <br>
  Yinhan Zhang<sup class="eq-contrib">*</sup>, Dingwei Tan<sup class="eq-contrib">*</sup>, Xianghao Kong, Yue Ma<sup class="corr-lead">‡</sup>, <strong>Yeying Jin</strong><sup class="corr-lead">†</sup>, Anyi Rao<sup class="corr-lead">†</sup>
  <br>
  <em>ECCV</em>, 2026, Malmö, Sweden <br>
<a href="https://arxiv.org/abs/2607.14595">arXiv</a>
|
<a href="https://github.com/YinHan-Zhang/MagicPrompt"><img src="https://img.shields.io/badge/%E2%98%85-11-blue?style=social&logo=github"></a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper CameraNoise -->
<tr data-category="gen-vision" >
<td width="20%">
<div style="position:relative;">
<span class="venue-badge">ICML 2026</span>
<video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
  <source src="./files/cameranoise_demo.mp4" type="video/mp4">
</video>
</div>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2605.30774">
    <papertitle_just>CameraNoise: Enabling Faithful Camera Control in Video Diffusion through Geometry-Flow-Guided Noise Warping</papertitle_just>
  </a>
  <br>
  Haoyu Zhao, Jiaxi Gu, Haoran Chen, Qingping Zheng, <strong>Yeying Jin</strong>, Hongyi Yang, Junqi Cheng, Yuang Zhang, Zenghui Lu, Huan Yu, Jie Jiang, Peng Shu, Zuxuan Wu<sup class="corr-lead">†</sup>, Yu-Gang Jiang<sup class="corr-lead">†</sup>
  <br>
  <em>ICML</em>, 2026, Seoul, South Korea<br>
  <a href="https://arxiv.org/abs/2605.30774">arXiv</a>
  |
  <a href="https://github.com/gulucaptain/CameraNoise"><img src="https://img.shields.io/badge/%E2%98%85-221-blue?style=social&logo=github"></a>
  |
  <a href="https://gulucaptain.github.io/CameraNoise/">Project</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper CT-1 -->
<tr data-category="gen-vision" >
<td width="20%">
<div style="position:relative;">
<span class="venue-badge">ACM MM 2026</span>
<video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
  <source src="./files/ct1_demo.mp4" type="video/mp4">
</video>
</div>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2604.09201">
    <papertitle_just>CT-1: Vision-Language-Camera Models Transfer Spatial Reasoning Knowledge to Camera-Controllable Video Generation</papertitle_just>
  </a>
  <br>
  Haoyu Zhao, Zihao Zhang, Jiaxi Gu, Haoran Chen, Qingping Zheng, Pin Tang, <strong>Yeying Jin</strong>, Yuang Zhang, Junqi Cheng, Zenghui Lu, Peng Shu, Zuxuan Wu<sup class="corr-lead">†</sup>, Yu-Gang Jiang<sup class="corr-lead">†</sup>
  <br>
  <em>ACM MM</em>, 2026, Rio de Janeiro, Brazil<br>
  <a href="https://arxiv.org/abs/2604.09201">arXiv</a>
  |
  <a href="https://github.com/gulucaptain/Camera-Transformer-1"><img src="https://img.shields.io/badge/%E2%98%85-314-blue?style=social&logo=github"></a>
  |
  <a href="https://gulucaptain.github.io/Camera-Transformer-1/">Project</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper InstanceAnimator -->
<tr data-category="gen-vision" data-role="proj-lead" onmouseout="arxiv25_InstanceAnimator_stop()" onmouseover="arxiv25_InstanceAnimator_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">arXiv 2026</span>
<div class="two" id='arxiv25_InstanceAnimator_image'>
<img src="./files/arxiv25_InstanceAnimator_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/arxiv25_InstanceAnimator_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
<script type="text/javascript">
function arxiv25_InstanceAnimator_start() {
document.getElementById('arxiv25_InstanceAnimator_image').style.opacity = "1";
}
function arxiv25_InstanceAnimator_stop() {
document.getElementById('arxiv25_InstanceAnimator_image').style.opacity = "0";
}
arxiv25_InstanceAnimator_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2603.25357">
    <papertitle_just>InstanceAnimator: Multi-Instance Sketch Video Colorization</papertitle_just>
  </a>
  <br>
  Yinhan Zhang<sup class="eq-contrib">*</sup>, Yue Ma<sup class="eq-contrib">*</sup>, Bingyuan Wang, Kunyu Feng, <strong>Yeying Jin</strong><sup class="corr-lead">‡</sup>, Qifeng Chen, Anyi Rao, Zeyu Wang<sup class="corr-lead">†</sup>
  <br>
  <em>arXiv preprint</em>, 2026<br>
  <a href="https://arxiv.org/abs/2603.25357">arXiv</a> |
  <a href="https://github.com/YinHan-Zhang/InstanceAnimator"><img src="https://img.shields.io/badge/%E2%98%85-12-blue?style=social&logo=github"></a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper Z-Erase -->
<tr data-category="gen-vision security" data-role="proj-lead" onmouseout="icml26_zerase_stop()" onmouseover="icml26_zerase_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ICML 2026</span>
<div class="two" id='icml26_zerase_image'>
<img src="./files/icml26_zerase_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/icml26_zerase_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
<script type="text/javascript">
function icml26_zerase_start() {
document.getElementById('icml26_zerase_image').style.opacity = "1";
}
function icml26_zerase_stop() {
document.getElementById('icml26_zerase_image').style.opacity = "0";
}
icml26_zerase_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2603.25074">
    <papertitle_just>Z-Erase: Enabling Concept Erasure in Single-Stream Diffusion Transformers</papertitle_just>
  </a>
  <br>
  Nanxiang Jiang, Zhaoxin Fan<sup class="corr-lead">†</sup>, Baisen Wang, Daiheng Gao, Junhang Cheng, Jifeng Guo, Yalan Qin, <strong>Yeying Jin</strong><sup class="corr-lead">‡</sup>, Hongwei Zheng, Faguo Wu<sup class="corr-lead">†</sup>, Wenjun Wu
  <br>
  <em>ICML</em>, 2026, Seoul, South Korea<br>
  <a href="https://arxiv.org/abs/2603.25074">arXiv</a> |
  <a href="https://github.com/nxjiang-jnx/Z-Erase"><img src="https://img.shields.io/badge/%E2%98%85-38-blue?style=social&logo=github"></a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper ReFlux -->
<tr data-category="gen-vision security" onmouseout="cvpr26_ReFlux_stop()" onmouseover="cvpr26_ReFlux_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">CVPR Findings 2026</span>
<div class="two" id='cvpr26_ReFlux_image'>
<img src="./files/cvpr26_ReFlux_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/cvpr26_ReFlux_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
<script type="text/javascript">
function cvpr26_ReFlux_start() {
document.getElementById('cvpr26_ReFlux_image').style.opacity = "1";
}
function cvpr26_ReFlux_stop() {
document.getElementById('cvpr26_ReFlux_image').style.opacity = "0";
}
cvpr26_ReFlux_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2510.00635">
    <papertitle_just>Erased, But Not Forgotten: Erased Rectified Flow Transformers Still Remain Unsafe Under Concept Attack</papertitle_just>
  </a>
  <br>
  Nanxiang Jiang, Zhaoxin Fan<sup class="corr-lead">†</sup>, Enhan Kang, Daiheng Gao, Yun Zhou, Yanxia Chang, Zheng Zhu, <strong>Yeying Jin</strong>, Wenjun Wu
  <br>
  <em>CVPR Findings</em>, 2026, Denver, USA<br>
<a href="https://arxiv.org/abs/2510.00635">arXiv</a> |
<a href="https://github.com/nxjiang-jnx/ReFlux"><img src="https://img.shields.io/badge/%E2%98%85-17-blue?style=social&logo=github"></a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper VLM-IMI -->
<tr data-category="gen-vision" data-role="proj-lead" onmouseout="cvpr26_VLM_stop()" onmouseover="cvpr26_VLM_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">CVPR Findings 2026</span>
<div class="two" id='cvpr26_VLM_image'>
<img src="./files/cvpr26_VLM_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/cvpr26_VLM_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
<script type="text/javascript">
function cvpr26_VLM_start() {
document.getElementById('cvpr26_VLM_image').style.opacity = "1";
}
function cvpr26_VLM_stop() {
document.getElementById('cvpr26_VLM_image').style.opacity = "0";
}
cvpr26_VLM_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2507.18064">
    <papertitle_just>Adapting Large VLMs with Iterative and Manual Instructions for Generative Low-light Enhancement</papertitle_just>
  </a>
  <br>
  Xiaoran Sun<sup class="eq-contrib">*</sup>, Liyan Wang<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="corr-lead">‡</sup>, Kin-man Lam, Zhixun Su<sup class="corr-lead">†</sup>, Yang Yang, Jinshan Pan, Cong Wang<sup class="corr-lead">‡</sup>
  <br>
  <em>CVPR Findings</em>, 2026, Denver, USA<br>
<a href="https://arxiv.org/abs/2507.18064">arXiv</a> |
<a href="https://github.com/sunxiaoran01/VLM-IMI"><img src="https://img.shields.io/badge/%E2%98%85-5-blue?style=social&logo=github"></a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper ECCV26 W-Crafter (Weather Video Synthesis) -->
<tr data-category="gen-vision" >
<td width="20%">
<div style="position:relative;">
<span class="venue-badge">ECCV 2026</span>
<video autoplay loop muted playsinline style="width:100%; height:auto; display:block;">
  <source src="./files/wcrafter_demo.mp4" type="video/mp4">
</video>
</div>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2606.29020">
    <papertitle_just>Semantic-Aware, Physics-Informed, Geometry-Grounded Weather Video Synthesis</papertitle_just>
  </a>
  <br>
  Chenghao Qian, Nedko Savov, Lingdong Kong, <strong>Yeying Jin</strong>, Rui Song, Wenjing Li, Zhun Zhong, Jiaqi Ma, Gustav Markkula, Luc Van Gool
  <br>
  <em>ECCV</em>, 2026, Malmö, Sweden <br>
<a href="https://arxiv.org/abs/2606.29020">arXiv</a>
|
<a href="https://github.com/Jumponthemoon/WeatherCrafter"><img src="https://img.shields.io/badge/%E2%98%85-42-blue?style=social&logo=github"></a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper UniFit -->
<tr data-category="gen-vision" data-role="eq-contrib" onmouseout="aaai26_UniFit_stop()" onmouseover="aaai26_UniFit_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">AAAI 2026</span>
<div class="two" id = 'aaai26_UniFit_image'>
<img src="./files/aaai26_UniFit_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/aaai26_UniFit_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
<script type="text/javascript">
function aaai26_UniFit_start() {
document.getElementById('aaai26_UniFit_image').style.opacity = "1";
}
function aaai26_UniFit_stop() {
document.getElementById('aaai26_UniFit_image').style.opacity = "0";
}
aaai26_UniFit_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2511.15831">
    <papertitle_just>UniFit: Towards Universal Virtual Try-on with MLLM-Guided Semantic Alignment</papertitle_just>     
  </a>
  <br>
  Wei Zhang<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="eq-contrib">*</sup>, Xin Li, Yan Zhang, Xiaofeng Cong, Cong Wang, Fengcai Qiao, Zhichao Lian<sup class="corr-lead">†</sup>
  <br>
<em>AAAI</em>, 2026, Singapore <br>
<a href="https://arxiv.org/abs/2511.15831">arXiv</a>
|
<a href="https://github.com/YeyingLab/UniFit"><img src="https://img.shields.io/github/stars/YeyingLab/UniFit?style=social&label=%E2%98%85"></a>
| 
<a href="./files/aaai26_UniFit_bibtex.txt">BibTeX</a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper MMGT -->
<tr data-category="gen-vision" onmouseout="tcsvt25_MMGT_stop()" onmouseover="tcsvt25_MMGT_start()" >
<td width="20%">
<div class="one">
<span class="venue-badge">TCSVT 2025</span>
<div class="two" id = 'tcsvt25_MMGT_image'>
<img src="./files/tcsvt25_MMGT_after.gif" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/tcsvt25_MMGT_before.gif" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
<script type="text/javascript">
function tcsvt25_MMGT_start() {
document.getElementById('tcsvt25_MMGT_image').style.opacity = "1";
}
function tcsvt25_MMGT_stop() {
document.getElementById('tcsvt25_MMGT_image').style.opacity = "0";
}
tcsvt25_MMGT_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2505.23120">
    <papertitle_just>MMGT: Motion Mask Guided Two-Stage Network for Co-Speech Gesture Video Generation</papertitle_just>     
  </a>
  <br>
  Siyuan Wang<sup class="eq-contrib">*</sup>, Jiawei Liu<sup class="eq-contrib">*</sup>, Wei Wang<sup class="corr-lead">†</sup>, <strong>Yeying Jin</strong>, Jinsong Du, Zhi Han
  <br>
<em>IEEE Transactions on Circuits and Systems for Video Technology (TCSVT)</em>, 2025 <br>
<a href="https://arxiv.org/abs/2505.23120">arXiv</a>
|
<a href="https://github.com/SIA-IDE/MMGT"><img src="https://img.shields.io/badge/%E2%98%85-15-blue?style=social&logo=github"></a> 
| 
<a href="./files/tcsvt25_MMGT_bibtex.txt">BibTeX</a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 23 PosterCraft -->
<tr data-category="gen-vision" onmouseout="arxiv25_PosterCraft_stop()" onmouseover="arxiv25_PosterCraft_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ICLR 2026</span>
<div class="two" id = 'arxiv25_PosterCraft_image'>
<img src="./files/arxiv25_PosterCraft_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/arxiv25_PosterCraft_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
<script type="text/javascript">
function arxiv25_PosterCraft_start() {
document.getElementById('arxiv25_PosterCraft_image').style.opacity = "1";
}
function arxiv25_PosterCraft_stop() {
document.getElementById('arxiv25_PosterCraft_image').style.opacity = "0";
}
arxiv25_PosterCraft_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2506.10741">
    <papertitle_just>PosterCraft: Rethinking High-Quality Aesthetic Poster Generation in a Unified Framework</papertitle_just>     
  </a>
  <br>
  Sixiang Chen<sup class="eq-contrib">*</sup>, Jianyu Lai<sup class="eq-contrib">*</sup>, Jialin Gao<sup class="eq-contrib">*</sup>, Tian Ye, Haoyu Chen, Hengyu Shi, Shitong Shao, Yunlong Lin, Song Fei, Zhaohu Xing, <strong>Yeying Jin</strong>, Junfeng Luo, Xiaoming Wei, Lei Zhu<sup class="corr-lead">†</sup>
  <br>
<em>ICLR</em>, 2026, Rio de Janeiro, Brazil <br>
<a href="https://arxiv.org/abs/2506.10741">arXiv</a>
|
<a href="https://github.com/Ephemeral182/PosterCraft"><img src="https://img.shields.io/badge/%E2%98%85-546-blue?style=social&logo=github"></a>
| 
<a href="./files/arxiv25_PosterCraft_bibtex.txt">BibTeX</a>
|
<a href="https://ephemeral182.github.io/PosterCraft/">Project</a>  
|
<a href="https://huggingface.co/spaces/Ephemeral182/PosterCraft">Demo</a>    
|
<a href="https://www.youtube.com/watch?v=92wMU4D7qx0">Video</a>
|
<a href="https://mp.weixin.qq.com/s/gq6DwohKP0z333OSDRe7Xw">Link</a>  
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->


<!-- Paper Security: Adversarial Attacks -->
<tr data-category="security" data-role="eq-contrib" >
<td width="20%">
<div class="one"><span class="venue-badge">PR 2025</span>
<img src="./files/pr25_Attacks.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2504.17457">
    <papertitle_just>Unveiling Hidden Vulnerabilities in Digital Human Generation via Adversarial Attacks</papertitle_just>     
  </a>
  <br>
  Zhiying Li<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="eq-contrib">*</sup>, Fan Shen, Zhi Liu, Weibin Chen, Pengju Zhang, Xiaomei Zhang, Boyu Chen, Michael Shen, Kejian Wu, Zhaoxin Fan<sup class="corr-lead">†</sup>, Jin Dong<sup class="corr-lead">†</sup>
  <br>
<em>Pattern Recognition (PR)</em>, 2025 <br>
<a href="https://arxiv.org/abs/2504.17457">arXiv</a>
| 
<a href="./files/pr25_Attacks_bibtex.txt">BibTeX</a>  
|
<a href="https://mp.weixin.qq.com/s/xviRfqXDHGhBUOHhYuiy9A">Link</a> 
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper CVPR26 Deraining -->
<tr data-category="gen-vision" data-role="corr-author proj-lead" onmouseout="cvpr26_Deraining_stop()" onmouseover="cvpr26_Deraining_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">CVPR 2026</span>
<div class="two" id='cvpr26_Deraining_image'>
<img src="./files/cvpr26_Deraining_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/cvpr26_Deraining_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;">
</div>
<script type="text/javascript">
function cvpr26_Deraining_start() {
document.getElementById('cvpr26_Deraining_image').style.opacity = "1";
}
function cvpr26_Deraining_stop() {
document.getElementById('cvpr26_Deraining_image').style.opacity = "0";
}
cvpr26_Deraining_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2605.00719">
    <papertitle_just>Unpaired Image Deraining Using Reward-Guided Self-Reinforcement Strategy</papertitle_just>
  </a>
  <br>
  Yinghao Chen, <strong>Yeying Jin</strong><sup class="corr-lead">†‡</sup>, Xiang Chen, Yanyan Wei<sup class="corr-lead">†</sup>, Ziyang Yan, Yaowen Fu
  <br>
  <em>CVPR</em>, 2026, Denver, USA<br>
<a href="https://arxiv.org/abs/2605.00719">arXiv</a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 20 GenHaze -->
<tr data-category="gen-vision" onmouseout="iccv25_GenHaze_stop()" onmouseover="iccv25_GenHaze_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ICCV 2025</span>
<div class="two" id = 'iccv25_GenHaze_image'>
<img src="./files/iccv25_GenHaze_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/iccv25_GenHaze_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<script type="text/javascript">
function iccv25_GenHaze_start() {
document.getElementById('iccv25_GenHaze_image').style.opacity = "1";
}
function iccv25_GenHaze_stop() {
document.getElementById('iccv25_GenHaze_image').style.opacity = "0";
}
iccv25_GenHaze_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://openaccess.thecvf.com/content/ICCV2025/papers/Chen_GenHaze_Pioneering_Controllable_One-Step_Realistic_Haze_Generation_for_Real-World_Dehazing_ICCV_2025_paper.pdf">
    <papertitle_just>GenHaze: Pioneering Controllable One-Step Realistic Haze Generation for Real-World Dehazing</papertitle_just>     
  </a>
  <br>
 Sixiang Chen, Tian Ye, Yunlong Lin, <strong>Yeying Jin</strong>, Yijun Yang, Haoyu Chen, Jianyu Lai, Song Fei, Zhaohu Xing, Fugee Tsung, Lei Zhu<sup class="corr-lead">†</sup>
  <br>
<em>ICCV</em>, 2025, Honolulu, USA <br>
<a href="https://openaccess.thecvf.com/content/ICCV2025/papers/Chen_GenHaze_Pioneering_Controllable_One-Step_Realistic_Haze_Generation_for_Real-World_Dehazing_ICCV_2025_paper.pdf">Paper</a>
| 
<a href="./files/iccv25_GenHaze_bibtex.txt">BibTeX</a>  
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 22 DSDNet -->
<tr data-category="gen-vision" onmouseout="acm25_DSDNet_stop()" onmouseover="acm25_DSDNet_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ACM MM 2025</span>
<div class="two" id = 'acm25_DSDNet_image'><img src='./files/acm25_DSDNet_after.png'></div>
<img src='./files/acm25_DSDNet_before.png'>
</div>
<script type="text/javascript">
function acm25_DSDNet_start() {
document.getElementById('acm25_DSDNet_image').style.opacity = "1";
}
function acm25_DSDNet_stop() {
document.getElementById('acm25_DSDNet_image').style.opacity = "0";
}
acm25_DSDNet_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2504.15756">
    <papertitle_just>DSDNet: Raw Domain Demoiréing via Dual Color-Space Synergy</papertitle_just>     
  </a>
  <br>
  Qirui Yang<sup class="eq-contrib">*</sup>, Fangpu Zhang<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong>, Qihua Cheng, Pengtao Jiang, Huanjing Yue<sup class="corr-lead">†</sup>, Jingyu Yang<sup class="corr-lead">†</sup>
  <br>
<em>ACM MM</em>, 2025, Dublin, Ireland <br>
<a href="https://arxiv.org/abs/2504.15756">arXiv</a>
|
<a href="https://github.com/FangpuZhang/DSDNet-official"><img src="https://img.shields.io/badge/%E2%98%85-3-blue?style=social&logo=github"></a>
|
<a href="./files/acm25_DSDNet_bibtex.txt">BibTeX</a>   
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->


<!-- ###################################################################################################-->
<!-- Paper 19 JarvisIR -->
<tr data-category="agentic-ai" onmouseout="cvpr25_JarvisIR_stop()" onmouseover="cvpr25_JarvisIR_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">CVPR 2025</span>
<div class="two" id = 'cvpr25_JarvisIR_image'><img src='./files/cvpr25_JarvisIR_after.png'></div>
<img src='./files/cvpr25_JarvisIR_before.png'>
</div>
<script type="text/javascript">
function cvpr25_JarvisIR_start() {
document.getElementById('cvpr25_JarvisIR_image').style.opacity = "1";
}
function cvpr25_JarvisIR_stop() {
document.getElementById('cvpr25_JarvisIR_image').style.opacity = "0";
}
cvpr25_JarvisIR_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2504.04158">
    <papertitle_just>JarvisIR: Elevating Autonomous Driving Perception with Intelligent Image Restoration</papertitle_just>     
  </a>
  <br>
  Yunlong Lin<sup class="eq-contrib">*</sup>, Zixu Lin<sup class="eq-contrib">*</sup>, Haoyu Chen<sup class="eq-contrib">*</sup>, Panwang Pan<sup class="eq-contrib">*</sup>, Chenxin Li, Sixiang Chen, <strong>Yeying Jin</strong>, Wenbo Li<sup class="corr-lead">†</sup>, Xinghao Ding<sup class="corr-lead">†</sup>
  <br>
<em>CVPR</em>, 2025, Nashville, USA <br>
<a href="https://arxiv.org/abs/2504.04158">arXiv</a>
|
<a href="https://github.com/LYL1015/JarvisIR"><img src="https://img.shields.io/badge/%E2%98%85-247-blue?style=social&logo=github"></a>
| 
<a href="./files/cvpr25_JarvisIR_bibtex.txt">BibTeX</a>
|
<a href="https://cvpr2025-jarvisir.github.io/">Project</a>  
|
<a href="https://huggingface.co/spaces/LYL1015/JarvisIR">Demo</a>  
|
<a href="https://mp.weixin.qq.com/s/zYhqjMfThwwTK9nhXwYu4g">Link</a>    
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper LoViF 2026 Challenge -->
<tr data-category="workshop" data-role="corr-author" onmouseout="cvpr26_lovif_stop()" onmouseover="cvpr26_lovif_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">CVPRW 2026</span>
<div class="two" id='cvpr26_lovif_image'><img src='./files/cvpr26_LoViF_after.png' style="width:100%;aspect-ratio:1/1;object-fit:cover;"></div>
<img src='./files/cvpr26_LoViF_before.png' style="width:100%;aspect-ratio:1/1;object-fit:cover;">
</div>
<script type="text/javascript">
function cvpr26_lovif_start() {
document.getElementById('cvpr26_lovif_image').style.opacity = "1";
}
function cvpr26_lovif_stop() {
document.getElementById('cvpr26_lovif_image').style.opacity = "0";
}
cvpr26_lovif_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2604.10655">
    <papertitle_just>LoViF 2026: The First Challenge on Weather Removal in Videos</papertitle_just>
  </a>
  <br>
  Chenghao Qian, Xin Li, <strong>Yeying Jin</strong><sup class="corr-lead">†</sup>, Shangquan Sun, Yilian Zhong, et al. <span style="color:#888;font-size:0.92em;">(Organizer & Corresponding Author)</span>
  <br>
  <em>CVPR Workshops (CVPRW)</em>, 2026, Denver, USA <br>
  <a href="https://arxiv.org/abs/2604.10655">arXiv</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper NTIRE 2026 -->
<tr data-category="workshop" data-role="corr-author" onmouseout="ntire26_rd_stop()" onmouseover="ntire26_rd_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">CVPRW 2026</span>
<div class="two" id='ntire26_rd_image'><img src='./files/ntire26_raindropclarify_after.png'></div>
<img src='./files/ntire26_raindropclarify_before.png'>
</div>
<script type="text/javascript">
function ntire26_rd_start() {
document.getElementById('ntire26_rd_image').style.opacity = "1";
}
function ntire26_rd_stop() {
document.getElementById('ntire26_rd_image').style.opacity = "0";
}
ntire26_rd_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2604.10634">
    <papertitle_just>NTIRE 2026 The Second Challenge on Day and Night Raindrop Removal for Dual-Focused Images: Methods and Results</papertitle_just>
  </a>
  <br>
  Xin Li, <strong>Yeying Jin</strong><sup class="corr-lead">†</sup>, Suhang Yao, et al. <span style="color:#888;font-size:0.92em;">(Organizer & Corresponding Author)</span>
  <br>
  <em>CVPR Workshops (CVPRW)</em>, 2026, Denver, USA <br>
  <a href="https://arxiv.org/abs/2604.10634">arXiv</a>
  |
  <a href="https://github.com/YeyingLab/RaindropClarity"><img src="https://img.shields.io/github/stars/YeyingLab/RaindropClarity?style=social&label=%E2%98%85"></a>
  |
  <a href="https://www.codabench.org/competitions/12808/">Competition</a>
  |
  <a href="https://lixinustc.github.io/CVPR-NTIRE2026-RainDrop-Competition.github.io/">Challenge</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 18 ntire -->
<tr data-category="workshop" data-role="corr-author" onmouseout="ntire25_rd_stop()" onmouseover="ntire25_rd_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">CVPRW 2025</span>
<div class="two" id = 'ntire25_rd_image'><img src='./files/ntire25_raindropclarify_after.png'></div>
<img src='./files/ntire25_raindropclarify_before.png'>
</div>
<script type="text/javascript">
function ntire25_rd_start() {
document.getElementById('ntire25_rd_image').style.opacity = "1";
}
function ntire25_rd_stop() {
document.getElementById('ntire25_rd_image').style.opacity = "0";
}
ntire25_rd_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2504.12711">
    <papertitle_just>NTIRE 2025 Challenge on Day and Night Raindrop Removal for Dual-Focused Images: Methods and Results</papertitle_just>
  </a>
  <br>
  Xin Li, <strong>Yeying Jin</strong><sup class="corr-lead">†</sup>, Xin Jin, et al. <span style="color:#888;font-size:0.92em;">(Organizer & Corresponding Author)</span>
  <br>
  <em>CVPR Workshops (CVPRW)</em>, 2025, Nashville, USA <br>
  <a href="https://arxiv.org/abs/2504.12711">arXiv</a>
  |
  <a href="https://github.com/YeyingLab/RaindropClarity"><img src="https://img.shields.io/github/stars/YeyingLab/RaindropClarity?style=social&label=%E2%98%85"></a>
  |
  <a href="./files/ntire25_raindropclarify_bibtex.txt">BibTeX</a>
  |
  <a href="https://github.com/YeyingLab/RaindropClarity/blob/main/poster_slides/RaindropClarity_PPT.pdf">Slides</a>
  |
  <a href="https://youtu.be/YaPL0dI5l0U?si=pVniAaheEXsf5CNW">Video</a>
  |
  <a href="https://codalab.lisn.upsaclay.fr/competitions/21345">Competition</a>
  |
  <a href="https://lixinustc.github.io/CVPR-NTIRE2025-RainDrop-Competition.github.io/">Challenge</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 17 RaindropClarity -->
<tr data-category="gen-vision" data-role="first-author" onmouseout="eccv24_rd_stop()" onmouseover="eccv24_rd_start()" >  
<td width="20%">
<div class="one"><span class="venue-badge">ECCV 2024</span>
<div class="two" id = 'eccv24_rd_image'><img src='./files/eccv24_raindropclarify_after.png'></div>
<img src='./files/eccv24_raindropclarify_before.png'>
</div>
<script type="text/javascript">
function eccv24_rd_start() {
document.getElementById('eccv24_rd_image').style.opacity = "1";
}
function eccv24_rd_stop() {
document.getElementById('eccv24_rd_image').style.opacity = "0";
}
eccv24_rd_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2407.16957">
    <papertitle_just>Raindrop Clarity: A Dual-Focused Dataset for Day and Night Raindrop Removal</papertitle_just>
  </a>
  <br>
  <strong>Yeying Jin</strong>, Xin Li, Jiadong Wang, Yan Zhang, Malu Zhang
  <br>
  <em>ECCV</em>, 2024, Milan, Italy <br>
  <a href="https://arxiv.org/abs/2407.16957">arXiv</a>
  |
  <a href="https://github.com/YeyingLab/RaindropClarity"><img src="https://img.shields.io/github/stars/YeyingLab/RaindropClarity?style=social&label=%E2%98%85"></a>
  |
  <a href="./files/eccv24_raindropclarify_bibtex.txt">BibTeX</a>
  |
  <a href="https://github.com/YeyingLab/RaindropClarity/blob/main/poster_slides/RaindropClarity_poster.pdf">Poster</a>
  |
  <a href="https://github.com/YeyingLab/RaindropClarity/blob/main/poster_slides/RaindropClarity_PPT.pdf">Slides</a>
  |
  <a href="https://www.youtube.com/watch?v=LSGvCuT46XU">Video</a>
  |
  <a href="https://codalab.lisn.upsaclay.fr/competitions/21345">Competition</a>
  |
  <a href="https://lixinustc.github.io/CVPR-NTIRE2025-RainDrop-Competition.github.io/">Challenge</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 16 HSCR -->
<tr data-category="multimodal" onmouseout="acl25_hscr_stop()" onmouseover="acl25_hscr_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ACL 2025</span>
<div class="two" id = 'acl25_hscr_image'>
<img src='./files/HSCR_after.png' style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src='./files/HSCR_before.png' style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<script type="text/javascript">
function acl25_hscr_start() {
document.getElementById('acl25_hscr_image').style.opacity = "1";
}
function acl25_hscr_stop() {
document.getElementById('acl25_hscr_image').style.opacity = "0";
}
acl25_hscr_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2506.00805">
    <papertitle_just>HSCR: Hierarchical Self-Contrastive Rewarding for Aligning Medical Vision Language Models</papertitle_just>
  </a>
  <br>
  Songtao Jiang, Yan Zhang, <strong>Yeying Jin</strong>, Zhihang Tang, Yangyang Wu, Yang Feng, Jian Wu, Zuozhu Liu<sup class="corr-lead">†</sup>
  <br>
  <em>ACL</em>, 2025, Vienna, Austria <br>
  <a href="https://arxiv.org/abs/2506.00805">arXiv</a>
  |
  <a href="./files/HSCR25_bibtex.txt">BibTeX</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 15 VQA -->
<tr data-category="multimodal" onmouseout="acl25_vqa_stop()" onmouseover="acl25_vqa_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ACL 2025</span>
<div class="two" id = 'acl25_vqa_image'>
<img src="./files/VQA_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/VQA_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<script type="text/javascript">
function acl25_vqa_start() {
document.getElementById('acl25_vqa_image').style.opacity = "1";
}
function acl25_vqa_stop() {
document.getElementById('acl25_vqa_image').style.opacity = "0";
}
acl25_vqa_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2506.00806">
    <papertitle_just>Fast or Slow? Integrating Fast Intuition and Deliberate Thinking for Enhancing Visual Question Answering</papertitle_just>
  </a>
  <br>
  Songtao Jiang<sup class="eq-contrib">*</sup>, Chenyi Zhou<sup class="eq-contrib">*</sup>, Yan Zhang, <strong>Yeying Jin</strong>, Zuozhu Liu<sup class="corr-lead">†</sup>
  <br>
  <em>ACL</em>, 2025, Vienna, Austria <br>
  <a href="https://arxiv.org/abs/2506.00806">arXiv</a>
  |
  <a href="./files/VQA25_bibtex.txt">BibTeX</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 14 MFDPO -->
<tr data-category="multimodal" onmouseout="arxiv24_dpo_stop()" onmouseover="arxiv24_dpo_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">IJCAI 2025</span>
<div class="two" id = 'arxiv24_dpo_image'>
<img src="./files/MFDPO_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/MFDPO_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<script type="text/javascript">
function arxiv24_dpo_start() {
document.getElementById('arxiv24_dpo_image').style.opacity = "1";
}
function arxiv24_dpo_stop() {
document.getElementById('arxiv24_dpo_image').style.opacity = "0";
}
arxiv24_dpo_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2410.15334">
    <papertitle_just>Modality-Fair Preference Optimization for Trustworthy MLLM Alignment</papertitle_just>
  </a>
  <br>
  Songtao Jiang, Yan Zhang, Ruizhe Chen, Tianxiang Hu, <strong>Yeying Jin</strong>, Qinglin He, Yang Feng, Jian Wu, Zuozhu Liu<sup class="corr-lead">†</sup>
  <br>
  <em>IJCAI</em>, 2025, Montreal, Canada <br>
  <a href="https://arxiv.org/abs/2410.15334">arXiv</a>
  |
  <a href="./files/MFDPO24_bibtex.txt">BibTeX</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 13 CGSAM -->
<tr data-category="multimodal" onmouseout="arxiv24_CGSAM_stop()" onmouseover="arxiv24_CGSAM_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ADHIP 2024</span>
<div class="two" id = 'arxiv24_CGSAM_image'>
<img src="./files/CGSAM_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/CGSAM_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<script type="text/javascript">
function arxiv24_CGSAM_start() {
document.getElementById('arxiv24_CGSAM_image').style.opacity = "1";
}
function arxiv24_CGSAM_stop() {
document.getElementById('arxiv24_CGSAM_image').style.opacity = "0";
}
arxiv24_CGSAM_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2404.04514">
    <papertitle_just>Joint Visual and Text Prompting for Improved Object-Centric Perception with Multimodal Large Language Models</papertitle_just>
  </a>
  <br>
  Songtao Jiang<sup class="eq-contrib">*</sup>, Yan Zhang<sup class="eq-contrib">*</sup>, Chenyi Zhou, <strong>Yeying Jin</strong>, Yang Feng, Jian Wu, Zuozhu Liu<sup class="corr-lead">†</sup>
  <br>
  <em>ADHIP</em>, 2024, Jiaxing, China, <strong>Best Paper Award</strong> <br>
  <a href="https://arxiv.org/abs/2404.04514">arXiv</a>
  |
  <a href="https://github.com/jiangsongtao/VTprompt"><img src="https://img.shields.io/badge/%E2%98%85-4-blue?style=social&logo=github"></a>
  |
  <a href="./files/CGSAM24_bibtex.txt">BibTeX</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 12 Med-MoE -->
<tr data-category="multimodal" onmouseout="emnlp24_moe_stop()" onmouseover="emnlp24_moe_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">EMNLP Findings 2024</span>
<div class="two" id = 'emnlp24_moe_image'>
<img src="./files/emnlp24_moe_after.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<img src="./files/emnlp24_moe_before.png" style="width: 100%; aspect-ratio: 1 / 1; object-fit: cover;"></div>
<script type="text/javascript">
function emnlp24_moe_start() {
document.getElementById('emnlp24_moe_image').style.opacity = "1";
}
function emnlp24_moe_stop() {
document.getElementById('emnlp24_moe_image').style.opacity = "0";
}
emnlp24_moe_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2404.10237">
    <papertitle_just>Med-MoE: Mixture of Domain-Specific Experts for Lightweight Medical Vision-Language Models</papertitle_just>
  </a>
  <br>
  Songtao Jiang<sup class="eq-contrib">*</sup>, Tuo Zheng<sup class="eq-contrib">*</sup>, Yan Zhang, <strong>Yeying Jin</strong>, Li Yuan, Zuozhu Liu<sup class="corr-lead">†</sup>
  <br>
  <em>EMNLP Findings</em>, 2024, Miami, USA <br>
  <a href="https://arxiv.org/abs/2404.10237">arXiv</a>
  |
  <a href="https://github.com/jiangsongtao/Med-MoE"><img src="https://img.shields.io/badge/%E2%98%85-158-blue?style=social&logo=github"></a>
  |
  <a href="./files/emnlp24_moe_bibtex.txt">BibTeX</a>
  <p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 11 Dualrain -->
<tr data-category="gen-vision" data-role="eq-contrib" onmouseout="eccv24_dualrain_stop()" onmouseover="eccv24_dualrain_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ECCV 2024</span>
<div class="two" id = 'eccv24_dualrain_image'><img src='./files/eccv24_dualrain_after.png'></div>
<img src='./files/eccv24_dualrain_before.png'>
</div>
<script type="text/javascript">
function eccv24_dualrain_start() {
document.getElementById('eccv24_dualrain_image').style.opacity = "1";
}
function eccv24_dualrain_stop() {
document.getElementById('eccv24_dualrain_image').style.opacity = "0";
}
eccv24_dualrain_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/08521.pdf">
    <papertitle_just>Dual-Rain: Video Rain Removal using Assertive and Gentle Teachers</papertitle_just>     
  </a>
  <br>
  Tingting Chen<sup class="eq-contrib">*</sup>, Beibei Lin<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="eq-contrib">*</sup>, Wending Yan, Wei Ye, Yuan Yuan, Robby T. Tan
  <br>
<em>ECCV</em>, 2024, Milan, Italy <br>
<a href="https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/08521.pdf">Paper</a>
|
<a href="./files/eccv24_dualrain_bibtex.txt">BibTeX</a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 10 Super-resolution -->
<tr data-category="gen-vision" onmouseout="eccv24_sr_stop()" onmouseover="eccv24_sr_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ECCV 2024</span>
<div class="two" id = 'eccv24_sr_image'><img src='./files/eccv24_ucip_after.png'></div>
<img src='./files/eccv24_ucip_before.png'>
</div>
<script type="text/javascript">
function eccv24_sr_start() {
document.getElementById('eccv24_sr_image').style.opacity = "1";
}
function eccv24_sr_stop() {
document.getElementById('eccv24_sr_image').style.opacity = "0";
}
eccv24_sr_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2407.13108">
    <papertitle_just>UCIP: A Universal Framework for Compressed Image Super-Resolution using Dynamic Prompt</papertitle_just>     
  </a>
  <br>
  Xin Li<sup class="eq-contrib">*</sup>, Bingchen Li<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong>, Cuiling Lan, Hanxin Zhu, Yulin Ren, Zhibo Chen<sup class="corr-lead">†</sup>
  <br>
<em>ECCV</em>, 2024, Milan, Italy <br>
<a href="https://arxiv.org/abs/2407.13108">arXiv</a>
|
<a href="https://github.com/lixinustc/UCIP_MLP_source_code/tree/main"><img src="https://img.shields.io/badge/%E2%98%85-5-blue?style=social&logo=github"></a>
|
<a href="./files/eccv24_ucip_bibtex.txt">BibTeX</a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 9 NightHaze -->
<tr data-category="gen-vision" data-role="eq-contrib" onmouseout="submit24_nighthaze_stop()" onmouseover="submit24_nighthaze_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">AAAI 2025</span>
<div class="two" id = 'submit24_nighthaze_image'><img src='./files/submit24_after.png'></div>
<img src='./files/submit24_before.png'>
</div>
<script type="text/javascript">
function submit24_nighthaze_start() {
document.getElementById('submit24_nighthaze_image').style.opacity = "1";
}
function submit24_nighthaze_stop() {
document.getElementById('submit24_nighthaze_image').style.opacity = "0";
}
submit24_nighthaze_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2403.07408">
    <papertitle_just>NightHaze: Nighttime Image Dehazing via Self-Prior Learning</papertitle_just>     
  </a>
  <br>
  Beibei Lin<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="eq-contrib">*</sup>, Wending Yan, Wei Ye, Yuan Yuan, Robby T. Tan
  <br>
<em>AAAI</em>, 2025, Philadelphia, USA <br>
<a href="https://arxiv.org/abs/2403.07408">arXiv</a>
|
<a href="https://github.com/bb12346/nighthaze_codes"><img src="https://img.shields.io/badge/%E2%98%85-10-blue?style=social&logo=github"></a> 
|
<a href="./files/submit24_nighthaze_bibtex.txt">BibTeX</a> 
|
<a href="https://bb12346.github.io/NightHaze/">Project</a>  
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 8 Super-resolution -->
<tr data-category="gen-vision" onmouseout="cvpr24_sr_stop()" onmouseover="cvpr24_sr_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">CVPR 2024</span>
<div class="two" id = 'cvpr24_sr_image'><img src='./files/cvpr24_after.png'></div>
<img src='./files/cvpr24_before.png'>
</div>
<script type="text/javascript">
function cvpr24_sr_start() {
document.getElementById('cvpr24_sr_image').style.opacity = "1";
}
function cvpr24_sr_stop() {
document.getElementById('cvpr24_sr_image').style.opacity = "0";
}
cvpr24_sr_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2402.19387">
    <papertitle_just>SeD: Semantic-Aware Discriminator for Image Super-Resolution</papertitle_just>     
  </a>
  <br>
  Bingchen Li<sup class="eq-contrib">*</sup>, Xin Li<sup class="eq-contrib">*</sup>, Hanxin Zhu, <strong>Yeying Jin</strong>, Ruoyu Feng, Zhizheng Zhang, Zhibo Chen<sup class="corr-lead">†</sup>
  <br>
<em>CVPR</em>, 2024, Seattle, USA <br>
<a href="https://arxiv.org/abs/2402.19387">arXiv</a>
|
<a href="https://github.com/lbc12345/SeD"><img src="https://img.shields.io/badge/%E2%98%85-163-blue?style=social&logo=github"></a>
|
<a href="./files/cvpr24_sr_bibtex.txt">BibTeX</a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 7 DeS3 -->
<tr data-category="gen-vision" data-role="first-author" onmouseout="aaai24_des3_stop()" onmouseover="aaai24_des3_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">AAAI 2024</span>
<div class="two" id = 'submit23_shadowdiffusion_image'><img src='./files/submit23_after.png'></div>
<img src='./files/submit23_before.png'>
</div>
<script type="text/javascript">
function aaai24_des3_start() {
document.getElementById('submit23_shadowdiffusion_image').style.opacity = "1";
}
function aaai24_des3_stop() {
document.getElementById('submit23_shadowdiffusion_image').style.opacity = "0";
}
aaai24_des3_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2211.08089">
    <papertitle_just>DeS3: Adaptive Attention-driven Self and Soft Shadow Removal using ViT Similarity</papertitle_just>     
  </a>
  <br>
  <strong>Yeying Jin</strong>, Wei Ye, Wenhan Yang, Yuan Yuan, Robby T. Tan
  <br>
<em>AAAI</em>, 2024, Vancouver, Canada <br>
<a href="https://arxiv.org/abs/2211.08089">arXiv</a>
|
<a href="https://github.com/YeyingLab/DeS3_Deshadow"><img src="https://img.shields.io/github/stars/YeyingLab/DeS3_Deshadow?style=social&label=%E2%98%85"></a>
|
<a href="./files/submit23_shadowdiffusion_bibtex.txt">BibTeX</a>
|
<a href="https://ojs.aaai.org/index.php/AAAI/article/view/28041">Paper</a>
|
<a href="https://www.dropbox.com/scl/fi/tutat8lsd2qc172tvq0ak/DeS3_poster.pdf?rlkey=71arx5ph6cnqez6yclqtmolay&dl=0">Poster</a>
|  
<a href="https://www.dropbox.com/scl/fi/x0hup1n9veohk6olc8j5e/DeS3_slides.pdf?rlkey=kquyhmx67lrs2st52324283o5&dl=0">Slides</a>
<p></p>
<p>The first diffusion-based shadow removal method, robust to hard, soft and self shadows.</p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 6 NightRain -->
<tr data-category="gen-vision" data-role="eq-contrib" onmouseout="aaai24_nightrain_stop()" onmouseover="aaai24_nightrain_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">AAAI 2024</span>
<div class="two" id = 'aaai24_nightrain_image'><img src='./files/nightrain_after.png'></div>
<img src='./files/nightrain_before.png'>
</div>
<script type="text/javascript">
function aaai24_nightrain_start() {
document.getElementById('aaai24_nightrain_image').style.opacity = "1";
}
function aaai24_nightrain_stop() {
document.getElementById('aaai24_nightrain_image').style.opacity = "0";
}
aaai24_nightrain_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2401.00729">
    <papertitle_just>NightRain: Nighttime Video Deraining via Adaptive-Rain-Removal and Adaptive-Correction</papertitle_just>     
  </a>
  <br>
  Beibei Lin<sup class="eq-contrib">*</sup>, <strong>Yeying Jin</strong><sup class="eq-contrib">*</sup>, Wending Yan, Wei Ye, Yuan Yuan, Shunli Zhang, Robby T. Tan
  <br>
<em>AAAI</em>, 2024, Vancouver, Canada <br>
<a href="https://arxiv.org/abs/2401.00729">arXiv</a>
|
<a href="./files/aaai24_nightrain_bibtex.txt">BibTeX</a>
|
<a href="https://www.dropbox.com/scl/fi/pe8qn2cw9lb90shfxhxp5/nightrain_poster.pdf?rlkey=dzr1wtdyxc9aq4wlc1pnucr3y&dl=0">Poster</a>
<p></p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 5 NightEnhance, ECCV'22 -->
<tr data-category="selected gen-vision" data-role="first-author" onmouseout="eccv22_nightenhance_stop()" onmouseover="eccv22_nightenhance_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ECCV 2022</span>
<div class="two" id = 'eccv22_nightenhance_image'><img src='./files/eccv22_after.jpg'></div>
<img src='./files/eccv22_before.jpg'>
</div>
<script type="text/javascript">
function eccv22_nightenhance_start() {
document.getElementById('eccv22_nightenhance_image').style.opacity = "1";
}
function eccv22_nightenhance_stop() {
document.getElementById('eccv22_nightenhance_image').style.opacity = "0";
}
eccv22_nightenhance_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2207.10564">
    <papertitle_just>Unsupervised Night Image Enhancement: When Layer Decomposition Meets Light-Effects Suppression</papertitle_just>     
  </a>
  <br>
  <strong>Yeying Jin</strong>, Wenhan Yang, Robby T. Tan
  <br>
<em>ECCV</em>, 2022, Tel Aviv, Israel <br>
<a href="https://arxiv.org/abs/2207.10564">arXiv</a>
|
<a href="https://github.com/YeyingLab/night-enhancement"><img src="https://img.shields.io/github/stars/YeyingLab/night-enhancement?style=social&label=%E2%98%85"></a>
|
<a href="./files/eccv22_nightenhance_bibtex.txt">BibTeX</a>
|  
<a href="https://www.ecva.net/papers/eccv_2022/papers_ECCV/papers/136970396.pdf">Paper</a>
|
<a href="https://www.ecva.net/papers/eccv_2022/papers_ECCV/papers/136970396-supp.pdf">Supp</a>  
|
<a href="https://github.com/YeyingLab/night-enhancement/blob/main/poster_slides/0982_poster.pdf">Poster</a>
|
<a href="https://github.com/YeyingLab/night-enhancement/blob/main/poster_slides/0982_slides.pdf">Slides</a>
|
<a href="https://www.youtube.com/watch?v=0_3RiwQ8u20">Video</a>
|
<a href="https://www.dropbox.com/sh/ro8fs629ldebzc2/AAD1BnNSR51_tCq7DVaLSC3Fa/light-effects?dl=0&subfolder_nav_tracking=1">Data</a>
|
<a href="https://mp.weixin.qq.com/s/5wjV6R95SrQHXxqMnENAAw">Link</a> 
|
<a href="https://replicate.com/cjwbw/night-enhancement">Demo</a> 
<p></p>
<p>Unsupervised night image enhancement that boosts low-light regions while suppressing glare and glow.</p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- ###################################################################################################-->
<!-- Paper 4 DC-ShadowNet, ICCV'21 -->
<tr data-category="selected gen-vision" data-role="first-author" onmouseout="iccv21_dcshadownet_stop()" onmouseover="iccv21_dcshadownet_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ICCV 2021</span>
<div class="two" id = 'iccv21_dcshadownet_image'><img src='./files/iccv21_after.png'></div>
<img src='./files/iccv21_before.png'>
</div>
<script type="text/javascript">
function iccv21_dcshadownet_start() {
document.getElementById('iccv21_dcshadownet_image').style.opacity = "1";
}
function iccv21_dcshadownet_stop() {
document.getElementById('iccv21_dcshadownet_image').style.opacity = "0";
}
iccv21_dcshadownet_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2207.10434">
    <papertitle_just>DC-ShadowNet: Single-Image Hard and Soft Shadow Removal Using Unsupervised Domain-Classifier Guided Network</papertitle_just>     
  </a>
  <br>
  <strong>Yeying Jin</strong>, Aashish Sharma, Robby T. Tan
  <br>
<em>ICCV</em>, 2021, Montreal, Canada <br>
<a href="https://arxiv.org/abs/2207.10434">arXiv</a>
|  
<a href="https://github.com/YeyingLab/DC-ShadowNet-Hard-and-Soft-Shadow-Removal"><img src="https://img.shields.io/github/stars/YeyingLab/DC-ShadowNet-Hard-and-Soft-Shadow-Removal?style=social&label=%E2%98%85"></a>
|  
<a href="./files/iccv21_shadow_bibtex.txt">BibTeX</a>
|
<a href="https://openaccess.thecvf.com/content/ICCV2021/papers/Jin_DC-ShadowNet_Single-Image_Hard_and_Soft_Shadow_Removal_Using_Unsupervised_Domain-Classifier_ICCV_2021_paper.pdf">Paper</a>
|
<a href="https://openaccess.thecvf.com/content/ICCV2021/supplemental/Jin_DC-ShadowNet_Single-Image_Hard_ICCV_2021_supplemental.pdf">Supp</a>
|
<a href="https://github.com/YeyingLab/DC-ShadowNet-Hard-and-Soft-Shadow-Removal/blob/main/poster_slides/DC-ShadowNet_poster.pdf">Poster</a>
|
<a href="https://github.com/YeyingLab/DC-ShadowNet-Hard-and-Soft-Shadow-Removal/blob/main/poster_slides/DC-ShadowNet_slides.pdf">Slides</a>
|
<a href="https://www.youtube.com/watch?v=NGftPijWLGA">Video</a>
<p></p>
<p>The first unsupervised method to remove both hard and soft shadows from a single image.</p>
</td>
</tr>
<!-- ###################################################################################################-->

<!-- Paper 3 NightFog-->
<tr data-category="gen-vision" data-role="first-author eq-contrib" onmouseout="acmmm23_nightdehaze_stop()" onmouseover="acmmm23_nightdehaze_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ACM MM 2023</span>
<div class="two" id = 'acmmm23_nightdehaze_image'><img src='./files/acmmm23_after.png'></div>
<img src='./files/acmmm23_before.png'>
</div>
<script type="text/javascript">
function acmmm23_nightdehaze_start() {
document.getElementById('acmmm23_nightdehaze_image').style.opacity = "1";
}
function acmmm23_nightdehaze_stop() {
document.getElementById('acmmm23_nightdehaze_image').style.opacity = "0";
}
acmmm23_nightdehaze_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2308.01738">
    <papertitle_just>Enhancing Visibility in Nighttime Haze Images Using Guided APSF and Gradient Adaptive Convolution</papertitle_just>     
  </a>
  <br>
  <strong>Yeying Jin</strong><sup class="eq-contrib">*</sup>, Beibei Lin<sup class="eq-contrib">*</sup>, Wending Yan, Yuan Yuan, Wei Ye, Robby T. Tan
  <br>
<em>ACM MM</em>, 2023, Ottawa, Canada <br>
<a href="https://arxiv.org/abs/2308.01738">arXiv</a>
|
<a href="https://github.com/YeyingLab/nighttime_dehaze"><img src="https://img.shields.io/github/stars/YeyingLab/nighttime_dehaze?style=social&label=%E2%98%85"></a>
|
<a href="./files/acmmm23_nightdehaze_bibtex.txt">BibTeX</a>
|
<a href="https://dl.acm.org/doi/10.1145/3581783.3611884">Paper</a>
|  
<a href="https://www.dropbox.com/scl/fi/2wo8q4y2la58a3f2kvum0/0859_poster.pdf?rlkey=7x8jbdh0o550r8pvzqugt4szs&dl=0">Poster</a>
|
<a href="https://www.dropbox.com/scl/fi/z0jn6qvr1yo8snlctg67g/0859_slides.pdf?rlkey=5g9j15xz180ayw8u3f0rwb6d2&st=y78ih372&dl=0">Slides</a>
| 
<a href="https://www.dropbox.com/sh/7qzmb3y9akejape/AABYf2ZAqn_5vmPsOPg7KqoMa?dl=0">Data</a>  
<p></p>
<p>The first learning-based method to remove nighttime haze and glow jointly, guided by the APSF.</p>
</td>
</tr>
<!-- ###################################################################################################-->
  
<!-- ###################################################################################################-->
<!-- Paper 2 Reflectance, AAAI'23 -->
<tr data-category="gen-vision" data-role="first-author" onmouseout="aaai23_reflectance_stop()" onmouseover="aaai23_reflectance_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">AAAI 2023</span>
<div class="two" id = 'aaai23_reflectance_image'><img src='./files/aaai23_after.jpg'></div>
<img src='./files/aaai23_before.jpg'>
</div>
<script type="text/javascript">
function aaai23_reflectance_start() {
document.getElementById('aaai23_reflectance_image').style.opacity = "1";
}
function aaai23_reflectance_stop() {
document.getElementById('aaai23_reflectance_image').style.opacity = "0";
}
aaai23_reflectance_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2211.14751">
    <papertitle_just>Estimating Reflectance Layer from A Single Image: Integrating Reflectance Guidance and Shadow/Specular Aware Learning</papertitle_just>     
  </a>
  <br>
  <strong>Yeying Jin</strong>, Ruoteng Li, Wenhan Yang, Robby T. Tan
  <br>
<em>AAAI</em>, 2023, Washington, DC, USA <br>
<a href="https://arxiv.org/abs/2211.14751">arXiv</a>
|
<a href="https://github.com/YeyingLab/S-Aware-network"><img src="https://img.shields.io/github/stars/YeyingLab/S-Aware-network?style=social&label=%E2%98%85"></a>
|
<a href="./files/aaai23_reflectance_bibtex.txt">BibTeX</a> 
|
<a href="https://ojs.aaai.org/index.php/AAAI/article/view/25188">Paper</a> 
|  
<a href="https://www.dropbox.com/s/epc69nk2aqsdi7v/SAware_poster.pdf?dl=0">Poster</a>
|
<a href="https://www.dropbox.com/s/7f3j2d5ugifpftv/SAware_ppt.pdf?dl=0">Slides</a> 
<p></p>
<p>The first single-image reflectance estimation that stays robust under shadows and specular highlights.</p>
</td>
</tr>
<!-- ###################################################################################################-->
  
  
<!-- ###################################################################################################-->
<!-- Paper 1 defog, ACCV'22 -->
<tr data-category="gen-vision" data-role="first-author" onmouseout="accv22_defog_stop()" onmouseover="accv22_defog_start()" >
<td width="20%">
<div class="one"><span class="venue-badge">ACCV 2022</span>
<div class="two" id = 'accv22_defog_image'><img src='./files/accv22_after.png'></div>
<img src='./files/accv22_before.png'>
</div>
<script type="text/javascript">
function accv22_defog_start() {
document.getElementById('accv22_defog_image').style.opacity = "1";
}
function accv22_defog_stop() {
document.getElementById('accv22_defog_image').style.opacity = "0";
}
accv22_defog_stop()
</script>
</td>
<td valign="top" width="80%">
  <a href="https://arxiv.org/abs/2210.03061">
    <papertitle_just>Structure Representation Network and Uncertainty Feedback Learning for Dense Non-Uniform Fog Removal</papertitle_just>     
  </a>
  <br>
  <strong>Yeying Jin</strong>, Wending Yan, Wenhan Yang, Robby T. Tan
  <br>
<em>ACCV</em>, 2022, Macao, China <br>
<a href="https://arxiv.org/abs/2210.03061">arXiv</a>
|
<a href="https://github.com/YeyingLab/FogRemoval"><img src="https://img.shields.io/github/stars/YeyingLab/FogRemoval?style=social&label=%E2%98%85"></a>
|
<a href="./files/accv22_defog_bibtex.txt">BibTeX</a>
|  
<a href="https://openaccess.thecvf.com/content/ACCV2022/papers/Jin_Structure_Representation_Network_and_Uncertainty_Feedback_Learning_for_Dense_Non-Uniform_ACCV_2022_paper.pdf">Paper</a>
|
<a href="https://openaccess.thecvf.com/content/ACCV2022/supplemental/Jin_Structure_Representation_Network_ACCV_2022_supplemental.pdf">Supp</a>
|  
<a href="https://www.dropbox.com/s/f3qjxx9jf3o7b6j/0393_poster.pdf?dl=0">Poster</a>
|
<a href="https://www.dropbox.com/s/fowkes8wnyr6rb1/0393_release.pdf?dl=0">Slides</a>
|  
<a href="https://www.dropbox.com/home/badweather/ACCV2022_defog/Dataset_day/Smoke">Data</a>
<p></p>
<p>Removes dense, non-uniform fog using structure representation and uncertainty feedback learning.</p>
</td>
</tr>
<!-- ###################################################################################################-->
    

<!-- ############################ Put your publications above this! ####################################-->
</tbody></table>

# Organizer {#organizer}
<style>
  .section-count {
    margin: -2px 0 10px; color: #667085; font-size: 0.92em; line-height: 1.45;
  }
  .section-count strong { color: #1772d0; font-weight: 700; }
</style>
<p class="section-count"><strong>5</strong> workshops, <strong>1</strong> tutorial and <strong>2</strong> NTIRE challenges at CVPR, ECCV and AAAI.</p>
<style>
  .talks-table {
    width: 100%;
    border-collapse: collapse;
    table-layout: fixed;
    font-size: 0.88em;
    line-height: 1.28;
  }
  .talks-table th {
    background: #f5f6fa;
    padding: 5px 4px;
    text-align: left;
    font-size: 0.85em;
    letter-spacing: 0.02em;
    white-space: nowrap;
  }
  .talks-table td {
    padding: 3px 4px;
    vertical-align: top;
    border-bottom: 1px solid #f0f0f0;
  }
  .talks-table td:last-child {
    color: #667085;
    font-size: 0.88em;
    line-height: 1.32;
  }
  .talks-table tr:hover td { background: #fafbff; }

  /* 年份分组标题 */
  .talks-table tr.year-row td {
    background: #fff; border-bottom: 1px solid #e4e7ec;
    padding: 12px 4px 3px; font-weight: 700; font-size: 0.9em;
    color: #1772d0; letter-spacing: 0.04em;
  }
  .talks-table tr.year-row:hover td { background: #fff; }
  /* 隔行浅灰，便于横向扫读 */
  .talks-table tr[data-talk-cat]:nth-of-type(even) td,
  .organizer-table tr:nth-of-type(even) td { background: #fcfcfd; }
  /* 日期为主、地点为次 */
  .tag-upcoming { display: inline-block; margin-left: 4px; padding: 1px 6px; border-radius: 4px; background: #eef3fb; color: #1772d0; font-size: 0.78em; font-weight: 600; line-height: 1.4; vertical-align: 1px; white-space: nowrap; }
  .talks-table .dt, .organizer-table .dt { font-weight: 600; color: #344054; }
  .talks-table .vn, .organizer-table .vn { display: inline-block; margin-top: 1px; }
  .talks-table .vn, .organizer-table .vn { color: #98a2b3; font-size: 0.92em; }
  .talks-table .inv { color: #98a2b3; font-size: 0.9em; }
  /* 少数早期场次暂无确认的地点。与其填入未经核实的文字，不如用样式补一条
     等高的空行，让整张表的行节奏一致，早期报告不会显得比近期的“薄”。
     :has() 不支持时自动退回原样，不影响内容。 */
  .talks-table tr[data-talk-cat] td:last-child:not(:has(.vn))::after {
    content: "";
    display: block;
    height: 1.62em;
  }
  .kpis .kpi-n { font-weight: 600; color: #344054; }

  /* 窄屏：三列挤不下，改成每行一张小卡片（名称 / 题目 / 日期 · 地点），不再把单词拆成单个字母 */
  @media (max-width: 600px) {
    .talks-table, .talks-table tbody, .talks-table tr, .talks-table td { display: block; width: 100% !important; box-sizing: border-box; }
    .talks-table colgroup, .talks-table th { display: none; }
    .talks-table tr:has(> th) { display: none; }
    .talks-table tr { padding: 7px 0; border-bottom: 1px solid #f0f0f0; }
    .talks-table tr.year-row { padding: 0; border-bottom: none; }
    .talks-table td { padding: 1px 0; border-bottom: none; background: transparent !important; overflow-wrap: break-word; }
    .talks-table td:first-child { font-weight: 600; }
    .talks-table td:first-child .inv { font-weight: 400; }
    .talks-table td:last-child br { display: none; }
    .talks-table td:last-child .vn::before { content: "\00B7\00A0"; }
    .talks-table td:last-child .vn { margin-left: 4px; }
    .talks-table tr[data-talk-cat] td:last-child:not(:has(.vn))::after { display: none; }
  }
</style>
<table class="organizer-table talks-table">
  <colgroup>
    <col style="width:24%">
    <col style="width:62%">
    <col style="width:14%">
  </colgroup>
  <tr>
    <th>Event</th>
    <th>Title</th>
    <th>Date & Venue</th>
  </tr>

  <tr>
    <td><a href="https://lovif-eccv2026-workshop.github.io/" target="_blank">ECCV 2026 LoViF Workshop</a></td>
    <td>The 2nd Workshop on Low‑Level Vision Frontiers (Generative AI, Preference Optimization, and Agentic Systems)</td>
    <td><span class="dt">Sep 2026</span><br><span class="vn">Malmö, Sweden</span></td>
  </tr>

  <tr>
    <td><a href="https://lovif-cvpr2026-workshop.github.io/" target="_blank">CVPR 2026 LoViF Workshop</a></td>
    <td>The 1st Workshop on Low‑Level Vision Frontiers (Generative AI, Preference Optimization, and Agentic Systems)</td>
    <td><span class="dt">Jun 4, 2026</span><br><span class="vn">Denver, USA</span></td>
  </tr>

  <tr>
    <td><a href="https://agentic-visual-media.insait.ai/" target="_blank">CVPR 2026 AGENTIC Workshop</a></td>
    <td>Workshop on Agentic AI for Visual Media</td>
    <td><span class="dt">Jun 3, 2026</span><br><span class="vn">Denver, USA</span></td>
  </tr>

  <tr>
    <td><a href="https://urvis-workshop.github.io/" target="_blank">CVPR 2026 URVIS Workshop</a></td>
    <td>Unified Robotic Vision with Cross-Modal Sensing and Alignment</td>
    <td><span class="dt">Jun 4, 2026</span><br><span class="vn">Denver, USA</span></td>
  </tr>

  <tr>
    <td><a href="https://ai4streaming-workshop.github.io/" target="_blank">CVPR 2026 AIGENS Workshop</a></td>
    <td>The 3rd Workshop on AI for Content Generation, Quality Enhancement and Streaming</td>
    <td><span class="dt">Jun 3, 2026</span><br><span class="vn">Denver, USA</span></td>
  </tr>

  <tr>
    <td><a href="https://www.codabench.org/competitions/12808/" target="_blank">CVPR 2026 NTIRE Challenge</a></td>
    <td><a href="https://lixinustc.github.io/CVPR-NTIRE2026-RainDrop-Competition.github.io/" target="_blank">The 2nd Challenge on Day and Night Raindrop Removal for Dual-Focused Images</a></td>
    <td><span class="dt">Jun 4, 2026</span><br><span class="vn">Denver, USA</span></td>
  </tr>

  <tr>
    <td><a href="https://aaai.org/conference/aaai/aaai-26/tutorial-and-lab-list/" target="_blank">AAAI 2026 Tutorial</a></td>
    <td><a href="https://lixinustc.github.io/GenAI-Agents-for-Low-level-Vision.github.io/" target="_blank">The Application of Generative AI and Intelligent Agents in Low-level Vision</a></td>
    <td><span class="dt">Jan 2026</span><br><span class="vn">Singapore</span></td>
  </tr>

  <tr>
    <td><a href="https://codalab.lisn.upsaclay.fr/competitions/21345" target="_blank">CVPR 2025 NTIRE Challenge</a></td>
    <td><a href="https://lixinustc.github.io/CVPR-NTIRE2025-RainDrop-Competition.github.io" target="_blank">The 1st Challenge on Day and Night Raindrop Removal for Dual-Focused Images</a></td>
    <td><span class="dt">Jun 2025</span><br><span class="vn">Nashville, USA</span></td>
  </tr>
</table>

# Invited Talks {#invited-talks}
<p class="section-count"><strong>9</strong> talks at CVPR, ICCV, ICLR and AAAI, among <strong>31</strong> invited talks given, plus <strong>1</strong> upcoming.</p>
<div class="pub-filters">
  <button class="pub-filter-btn talk-filter-btn active" data-cat="all" onclick="filterTalks('all')">All</button>
  <button class="pub-filter-btn talk-filter-btn" data-cat="world-model" onclick="filterTalks('world-model')">World Models</button>
  <button class="pub-filter-btn talk-filter-btn" data-cat="gen-vision" onclick="filterTalks('gen-vision')">Generation & Vision</button>
</div>
<script>
function filterTalks(cat) {
  document.querySelectorAll('#talks-main-table tr[data-talk-cat]').forEach(function(tr) {
      tr.style.display = (cat === 'all' || tr.getAttribute('data-talk-cat') === cat) ? '' : 'none';
    });
    document.querySelectorAll('#talks-main-table tr.year-row').forEach(function(hr) {
      var any = false;
      for (var n = hr.nextElementSibling; n && !n.classList.contains('year-row'); n = n.nextElementSibling) {
        if (n.style.display !== 'none') { any = true; break; }
      }
      hr.style.display = any ? '' : 'none';
    });
  document.querySelectorAll('.talk-filter-btn').forEach(function(btn) {
    btn.classList.toggle('active', btn.dataset.cat === cat);
  });
}
</script>
<table class="talks-table" id="talks-main-table">
  <colgroup>
    <col style="width:33%">
    <col style="width:53%">
    <col style="width:14%">
  </colgroup>
    <tr>
    <th>Host</th>
    <th>Topic</th>
    <th>Date & Venue</th>
  </tr>
   <tr class="year-row" data-year="2027"><td colspan="3">2027</td></tr>
 <tr data-talk-cat="world-model">
    <td>NUS AI4S Seminar <span class="tag-upcoming">Upcoming</span><br><span class="inv">invited by <a href="https://www.physics.nus.edu.sg/faculty/yang-bing/">Bing Yang</a></span></td>
    <td>Code World Model for Gaming</td>
    <td><span class="dt">Apr</span><br><span class="vn">Singapore</span></td>
 </tr>
   <tr class="year-row" data-year="2026"><td colspan="3">2026</td></tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://asia.siggraph.org/2026/">SIGGRAPH Asia 2026</a> Workshop</td>
    <td>Toward Playable Generative Worlds: Consistent Mechanics and Controllable Interaction</td>
    <td><span class="dt">Dec 2</span><br><span class="vn">Kuala Lumpur, Malaysia</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td>NUS CEG5304 Deep Learning Guest Lecture<br><span class="inv">invited by <a href="https://xuyu0010.wixsite.com/xuyu0010">Yuecong Xu</a></span></td>
    <td>World Model and Agentic Video Generation</td>
    <td><span class="dt">Nov</span><br><span class="vn">Singapore</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://www.ntu.edu.sg/">NTU</a> PhD Course: Deep Learning for Data Science, Guest Lecture<br><span class="inv">invited by <a href="https://liuziwei7.github.io/">Ziwei Liu</a></span></td>
    <td>Game World Model</td>
    <td><span class="dt">Oct 15</span><br><span class="vn">Singapore</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://cde.nus.edu.sg/ece/">NUS ECE SAMI Seminar</a><br><span class="inv">invited by <a href="https://xuyu0010.wixsite.com/xuyu0010">Yuecong Xu</a></span></td>
    <td>Game World Model and Coding Agents</td>
    <td><span class="dt">Oct 14</span><br><span class="vn">Singapore</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://runwayml.com/">Runway</a><br><span class="inv">invited by <a href="https://www.linkedin.com/in/robin-kahlow/">Robin Kahlow</a></span></td>
    <td>Game World Model</td>
    <td><span class="dt">Jun 26</span><br><span class="vn">Singapore</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://www.jiqizhixin.com/">CVPR 机器之心</a></td>
    <td>Invited Talk (w/ <a href="https://liuziwei7.github.io/">Ziwei Liu</a><sup style="color:#888;font-size:0.75em;"> NTU</sup>, <a href="https://sites.google.com/view/showlab">Mike Zheng Shou</a><sup style="color:#888;font-size:0.75em;"> NUS</sup>, <a href="https://ruoshiliu.github.io/">Ruoshi Liu</a><sup style="color:#888;font-size:0.75em;"> UMD</sup>)</td>
    <td><span class="dt">Jun 6</span><br><span class="vn">Denver, USA</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://urvis-workshop.github.io/">CVPR 2026 URVIS</a><br><span class="inv">invited by <a href="https://sites.google.com/view/zwwu/accueil">Zongwei Wu</a></span></td>
    <td>World Model</td>
    <td><span class="dt">Jun 4</span><br><span class="vn">Denver, USA</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://agentic-visual-media.insait.ai/">CVPR 2026 AGENTIC</a><br><span class="inv">invited by <a href="https://www.jasongt.com/">Jinjin Gu</a></span></td>
    <td>Game World Model</td>
    <td><span class="dt">Jun 3</span><br><span class="vn">Denver, USA</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://ai4streaming-workshop.github.io/">CVPR 2026 AIGENS</a><br><span class="inv">invited by <a href="https://mv-lab.github.io/">Marcos V. Conde</a></span></td>
    <td>Game World Model for Video Generation</td>
    <td><span class="dt">Jun 3</span><br><span class="vn">Denver, USA</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://cvlai.net/ntire/2026/">CVPR 2026 NTIRE</a><br><span class="inv">invited by <a href="https://sites.google.com/view/zwwu/accueil">Zongwei Wu</a></span></td>
    <td>Game World Model</td>
    <td><span class="dt">Jun 3</span><br><span class="vn">Denver, USA</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td>Tencent SPARK Share</td>
    <td>From Video Generation to World Model</td>
    <td><span class="dt">May 22</span><br><span class="vn">Singapore</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td><a href="https://singaporevisionday.github.io/svd2026/">Singapore Vision Day</a><br><span class="inv">invited by <a href="https://www.comp.nus.edu.sg/~leegh/">Gim Hee Lee</a></span></td>
    <td><a href="https://singaporevisionday.github.io/svd2026/">Game World Model</a><br>World Model Panel Discussion (w/ <a href="https://v3alab.github.io/#about">Qi Wu</a><sup style="color:#888;font-size:0.75em;"> U Adelaide</sup>, <a href="https://www.3dunderstanding.org/">Angela Dai</a><sup style="color:#888;font-size:0.75em;"> TUM</sup>, <a href="https://xingangpan.github.io/">Xingang Pan</a><sup style="color:#888;font-size:0.75em;"> NTU</sup>)</td>
    <td><span class="dt">May 16</span><br><span class="vn">Singapore</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td>Tencent ICLR Booth Talk<br>Tencent Game Session Talk</td>
    <td><a href="https://www.linkedin.com/posts/jinyeying_iclr-2026-sharing-our-work-on-world-activity-7454451566251765760-pHR1?utm_source=share&utm_medium=member_desktop&rcm=ACoAACNosSgBI_KUO4Duouy2mfHXSwk8Ap0YHFE">From AIGC to World Model</a></td>
    <td><span class="dt">Apr 25</span><br><span class="vn">Rio de Janeiro, Brazil</span></td>
 </tr>
 <tr data-talk-cat="world-model">
    <td>NUS EE6934 Emerging Topics in AI and Deep Learning Guest Lecture<br><span class="inv">invited by <a href="https://sites.google.com/site/sitexinchaowang/">Xinchao Wang</a></span></td>
    <td>From AIGC to World Model</td>
    <td><span class="dt">Mar 17</span><br><span class="vn">Singapore</span></td>
 </tr>
 <tr data-talk-cat="gen-vision">
    <td>AAAI<br><span class="inv">invited by <a href="https://lixinustc.github.io/">Xin Li</a></span></td>
    <td><a href="https://lixinustc.github.io/GenAI-Agents-for-Low-level-Vision.github.io/">From Creation to Perception: Generative AI for Content Generation</a></td>
    <td><span class="dt">Jan</span><br><span class="vn">Singapore</span></td>
 </tr>
 <tr data-talk-cat="gen-vision">
    <td>Low-level Community<br><span class="inv">invited by <a href="https://cschenxiang.github.io/">Xiang Chen</a></span></td>
    <td><a href="https://mp.weixin.qq.com/s/4hsDsLlJG-JAacAwvlm4XA">AIGC-Powered Game Marketing: From Generation to Deployment</a></td>
    <td><span class="dt">Jan</span><br><span class="vn">Singapore</span></td>
 </tr>
   <tr class="year-row" data-year="2025"><td colspan="3">2025</td></tr>
 <tr data-talk-cat="gen-vision">
    <td>Tencent Programmers Video</td>
    <td>Exploring Sora: Unlocking the Core of AI Video Creation
      [<a href="https://www.bilibili.com/video/BV1Ymy7BJEmy/?share_source=copy_web&vd_source=2da049ce4677af057256ebc4a00a8292" target="_blank">Video</a>]</td>
    <td><span class="dt">Nov</span><br><span class="vn">Singapore</span></td>
 </tr>
 <tr data-talk-cat="gen-vision">
    <td><a href="https://ai4streaming-workshop.github.io/">ICCV AIGENS</a><br><span class="inv">invited by <a href="https://mv-lab.github.io/">Marcos V. Conde</a></span></td>
    <td><a href="https://ai4streaming-workshop.github.io/">From Creation to Perception: Generative AI for Content Generation</a></td>
    <td><span class="dt">Oct</span><br><span class="vn">Honolulu, USA</span></td>
 </tr>
  <tr data-talk-cat="gen-vision">
    <td>Tencent</td>
    <td>AI Video Gen | When Wukong Meets Yayoi Kusama</td>
    <td><span class="dt">May</span><br><span class="vn">Singapore</span></td>
  </tr>
  <tr data-talk-cat="gen-vision">
    <td>ICLR<br><span class="inv">invited by <a href="https://qhlin.me/">Kevin Qinghong Lin</a></span></td>
    <td><a href="https://showlab.github.io/omg/">AI × Gaming: Creative Applications of AIGC</a>
      [<a href="https://www.bilibili.com/video/BV1dzJfzbEmh/?share_source=copy_web&vd_source=2da049ce4677af057256ebc4a00a8292" target="_blank">Video</a>]</td>
    <td><span class="dt">Apr</span><br><span class="vn">Singapore</span></td>
  </tr>
  <tr data-talk-cat="gen-vision">
    <td>Tencent</td>
    <td>AI Generation: Inspiring Game Marketing and Development</td>
    <td><span class="dt">Feb</span><br><span class="vn">Singapore</span></td>
  </tr>
   <tr class="year-row" data-year="2024"><td colspan="3">2024</td></tr>
  <tr data-talk-cat="gen-vision">
    <td>AI TIME</td>
    <td><a href="https://www.bilibili.com/video/BV1p5bFevEgP/?spm_id_from=333.999.0.0&vd_source=8ae1cd92e40b380c0296eb6843da79a4">Raindrop Clarity: Dual-Focused, Day and Night</a></td>
    <td><span class="dt">Sep</span></td>
  </tr>
  <tr data-talk-cat="gen-vision">
    <td>AI TIME</td>
    <td><a href="https://www.bilibili.com/video/BV1wc411v7zf/?spm_id_from=333.999.0.0&vd_source=8ae1cd92e40b380c0296eb6843da79a4">Shadow Removal using Diffusion Model</a></td>
    <td><span class="dt">Jan</span></td>
  </tr>
   <tr class="year-row" data-year="2023"><td colspan="3">2023</td></tr>
  <tr data-talk-cat="gen-vision">
    <td>Tencent</td>
    <td>Applications of Generative AI</td>
    <td><span class="dt">Nov</span><br><span class="vn">Singapore</span></td>
  </tr>
  <tr data-talk-cat="gen-vision">
    <td>Huawei</td>
    <td>Visibility Enhancement using Generative Model</td>
    <td><span class="dt">Jul</span></td>
  </tr>
  <tr data-talk-cat="gen-vision">
    <td>Adobe<br><span class="inv">invited by <a href="https://www.erickee.com/">Eric Kee</a></span></td>
    <td>NextCam Reading Group: Light-effects Suppression</td>
    <td><span class="dt">Jul</span><br><span class="vn">USA</span></td>
  </tr>
  <tr data-talk-cat="gen-vision">
    <td>Huawei</td>
    <td>Image/Video Restoration and Generation</td>
    <td><span class="dt">Mar</span></td>
  </tr>
  <tr data-talk-cat="gen-vision">
    <td>AI TIME</td>
    <td><a href="https://www.bilibili.com/video/BV1Ca4y1C7xi/?spm_id_from=333.999.0.0&vd_source=8ae1cd92e40b380c0296eb6843da79a4">Intrinsic Image Decomposition</a></td>
    <td><span class="dt">Feb</span></td>
  </tr>
  <tr data-talk-cat="gen-vision">
    <td>ByteDance<br><span class="inv">invited by <a href="https://hanshuyan.github.io/">Hanshu Yan</a></span></td>
    <td>Diffusion Model in Image Processing</td>
    <td><span class="dt">Jan</span></td>
  </tr>
   <tr class="year-row" data-year="2022"><td colspan="3">2022</td></tr>
  <tr data-talk-cat="gen-vision">
    <td>Huawei</td>
    <td>Visibility Enhancement in Nighttime</td>
    <td><span class="dt">Dec</span><br><span class="vn">Singapore</span></td>
  </tr>
  <tr data-talk-cat="gen-vision">
    <td>AI TIME</td>
    <td><a href="https://www.bilibili.com/video/BV1Ec411s7at/?spm_id_from=333.999.0.0&vd_source=8ae1cd92e40b380c0296eb6843da79a4">Unsupervised Image Restoration and Generation</a></td>
    <td><span class="dt">Nov</span></td>
  </tr>
</table>

<table class="talks-table" style="margin-top:6px;">
  <colgroup>
    <col style="width:68%">
    <col style="width:32%">
  </colgroup>
  <tr>
    <th>Presented at</th>
    <th>Date & Venue</th>
  </tr>
  <tr>
    <td><a href="https://valser.org/2024/#/poster">VALSE</a></td>
    <td>May 2024, Chongqing, China</td>
  </tr>
  <tr>
    <td><a href="https://www.comp.nus.edu.sg/~leegh/svd/">Singapore Vision Day</a></td>
    <td>May 2023, Singapore</td>
  </tr>
  <tr>
    <td><a href="https://aisingapore.org/ai-governance/aisg-ai-governance-research-symposium-2023/">AI Research Symposium</a></td>
    <td>Jan 2023, Singapore</td>
  </tr>
</table>

# Blogs {#blogs}
<div class="pub-filters" id="blog-topic-filters">
  <button class="pub-filter-btn blog-filter-btn active" data-cat="all" onclick="filterBlogs('all')">All</button>
  <button class="pub-filter-btn blog-filter-btn" data-cat="world-model" onclick="filterBlogs('world-model')">World Models</button>
  <button class="pub-filter-btn blog-filter-btn" data-cat="gen-vision" onclick="filterBlogs('gen-vision')">Generation & Vision</button>
</div>
<script>
function filterBlogs(cat) {
  document.querySelectorAll('tr.blog-row').forEach(function(tr) {
    tr.style.display = (cat === 'all' || tr.getAttribute('data-blog-cat') === cat) ? '' : 'none';
  });
  document.querySelectorAll('.blog-filter-btn').forEach(function(btn) {
    btn.classList.toggle('active', btn.dataset.cat === cat);
  });
}
</script>
<table class="talks-table" id="blogs-table">
  <colgroup>
    <col style="width:78%">
    <col style="width:22%">
  </colgroup>
  <tr>
    <th>Title</th>
    <th>Date</th>
  </tr>
  <tr class="blog-row" data-blog-cat="world-model">
    <td><a href="https://zhuanlan.zhihu.com/p/2048576625860670425">Google 又放大招：Gemini Omni 和 Gemini 3.5 同日登场，文生视频屠榜</a></td>
    <td>May 2026</td>
  </tr>
  <tr class="blog-row" data-blog-cat="world-model">
    <td><a href="https://zhuanlan.zhihu.com/p/2049628105157895122">一图胜千言！GPT Image 2 联手 HappyOyster 秒出世界模型，再战 Nano Banana 2 谁更能打？</a></td>
    <td>Apr 2026</td>
  </tr>
  <tr class="blog-row" data-blog-cat="world-model">
    <td><a href="https://zhuanlan.zhihu.com/p/2035741904558634682">一键创世，遥遥领先？快乐生蚝HappyOyster到底有多快乐</a></td>
    <td>Apr 2026</td>
  </tr>
  <tr class="blog-row" data-blog-cat="world-model">
    <td><a href="https://zhuanlan.zhihu.com/p/2027169068495456204">世界模型再添王炸，Marble 1.1一手测评来了！</a></td>
    <td>Apr 2026</td>
  </tr>
  <tr class="blog-row" data-blog-cat="world-model">
    <td><a href="https://zhuanlan.zhihu.com/p/2004490330423174448">AI视频的大结局？Seedance 2.0掀桌子了! 下一站在哪?</a></td>
    <td>Feb 2026</td>
  </tr>
  <tr class="blog-row" data-blog-cat="world-model">
    <td><a href="https://zhuanlan.zhihu.com/p/1957164727273784702">Sora2：视频生成一年半的变化与展望</a></td>
    <td>Oct 2025</td>
  </tr>
  <tr class="blog-row" data-blog-cat="gen-vision">
    <td><a href="https://zhuanlan.zhihu.com/p/24492948611">CVPR 2025 NTIRE赛事 | 首届多场景雨滴去除挑战赛</a></td>
    <td>Jun 2025</td>
  </tr>
  <tr class="blog-row" data-blog-cat="gen-vision">
    <td><a href="https://zhuanlan.zhihu.com/p/1925607245346996265">AI赋能UGC | 点亮每一位玩家的英雄梦</a></td>
    <td>May 2025</td>
  </tr>
  <tr class="blog-row" data-blog-cat="world-model">
    <td><a href="https://zhuanlan.zhihu.com/p/686681635">Sora揭秘: OpenAI文生视频模型, Diffusion+Transformer带来的思考</a></td>
    <td>Feb 2024</td>
  </tr>
  <tr class="blog-row" data-blog-cat="gen-vision">
    <td><a href="https://zhuanlan.zhihu.com/p/595440529">ECCV 2022 | 夜间图像增强: 层分解遇到光效应抑制网络</a></td>
    <td>Oct 2022</td>
  </tr>
</table>

# Education {#education}
- Jan 2020 – Jan 2024: Ph.D. (AI and Deep Learning), <img src="/files/NUS.png" alt="" width="42.5" height="20"> NUS, Singapore (CAP: 4.75/5.00)
- Aug 2017 – Aug 2018: M.Sc. (Electrical and Computer Engineering), <img src="/files/NUS.png" alt="" width="42.5" height="20"> NUS, Singapore
- Sep 2013 – Jul 2017: B.Eng. (Electronic Information Engineering), <img src="/files/UESTC.png" alt="" width="20.842" height="20"> UESTC, China (GPA: 3.93/4.00)

# Work and Internship Experience {#work}
- Nov 2023 – Present: Staff Researcher and Research Lead for World Models, Agentic AI, and AIGC at <img src="/files/tencent.png" alt="Tencent" width="85" height="20"> IEG Global, Singapore.
- Jun 2023 – Sep 2023: <img src="/files/adobe.png" alt="Adobe" width="20" height="20"> [Adobe Research Intern](https://www.adobe.com/), Creative Intelligence Lab, mentored by [Dr. Connelly Barnes](http://www.connellybarnes.com/work/), [Dr. Eli Shechtman](https://research.adobe.com/person/eli-shechtman/), worked with [Yuqian Zhou](https://yzhouas.github.io/), [Lingzhi Zhang](https://owenzlz.github.io/), [Sohrab Amirghodsi](https://www.linkedin.com/in/sohrab-amirghodsi-a89548a3/), [Eric Kee](https://www.erickee.com/).
- Jan 2019 – Jan 2020: Machine Learning Researcher at <img src="/files/biomind.png" alt="Biomind" width="80" height="20">, Singapore, advised by [Prof. Jiashi Feng](https://sites.google.com/site/jshfeng/), worked on Biomedical Image Synthesis, Super-resolution, Tumor Segmentation and Classification, [NeurIPS 2019 Expo demo](https://media.neurips.cc/Conferences/NeurIPS2019/NeurIPS_Expo_Book_2019.pdf).

# Honors and Awards {#awards}
- [“Yayoi Kusama × Wukong”](https://modelscope.cn/brand/view/game-wan?branch=0&tree=4), *ModelScope Wan 2.1 Video Generation Challenge* — 2nd Place  
- Tencent Project Up (青云计划) Talent Programme
- Tencent [Knowledge](https://zhuanlan.zhihu.com/p/686681635), [Excellent R&D](https://www.dropbox.com/scl/fi/h32jdvfrftrdls3rwjesi/Tencent_Excellent_R-D_Award.jpg?rlkey=xw5225oazo9kkoziuznsnhtpz&st=apklpn9u&dl=0), [Outstanding Mentor](https://www.dropbox.com/scl/fi/kcszrth49835tfvcirjot/Mentor.jpg?rlkey=mf4zo301alayou3tvr7yaedpk&st=je6i1qgd&dl=0) and Outstanding Contributor Awards
- ICML 2026 Gold Reviewer Award
- Best Paper Award, ADHIP 2024
- [AI Singapore (AISG) Ph.D. Fellowship](https://aisingapore.org/research/phd-fellowship-programme/) — Theme: Continuous Learning AI, Self-supervised Learning

# Professional Services {#services}
- CVPR Student Mentor (Doctoral Consortium)
- Journal Reviewer: TPAMI, IJCV, TIP, TNNLS, TMM, TCSVT, TVCJ, NEUCOM, CVIU, etc.
- Conference Reviewer: ICML, NeurIPS, ICLR, CVPR, ICCV, ECCV, AAAI, ACM MM, ACL, MICCAI, ACCV, IJCAI, IJCNN, etc.
- Teaching Assistant: [EE5731 Visual Computing](https://tanrobby.github.io/teaching/ece_visual/index.html), EE5904 Neural Networks (NUS ECE)

<div style="padding-bottom: 60vh;"></div>



