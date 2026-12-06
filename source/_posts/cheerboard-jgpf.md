---
title: JGPF加油站
date: 2026-12-07 12:00:00
top_img: false
---

{% raw %}
<style>
  /* 隐藏多余的文章元信息和底部上一篇卡片 */
  #post-info,
  #pagination,
  .post-copyright,
  .tag_share {
    display: none !important;
  }

  #post {
    padding: 14px 12px !important;
  }

  .yh-stage {
    position: relative;
    background: #ffffff;
    border-radius: 20px;
    padding: 22px 18px 26px;
    margin: 0 auto 18px;
    box-shadow: 0 10px 30px rgba(244, 114, 182, 0.12);
    overflow: hidden;
    font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", sans-serif;
  }

  /* 顶部标题区（独占一行） */
  .yh-header {
    margin-bottom: 10px;
  }
  .yh-main-title {
    font-size: 26px;
    font-weight: 800;
    color: #1e293b;
    line-height: 1.25;
  }
  .yh-sub-title {
    font-size: 14px;
    color: #64748b;
    margin-top: 4px;
  }

  /* 独立成行的全宽弹幕轨道 */
  .yh-danmaku-row {
    position: relative;
    width: 100%;
    height: 76px;
    margin-bottom: 14px;
    overflow: hidden;
    background: linear-gradient(90deg, rgba(253, 242, 248, 0.4), rgba(243, 232, 255, 0.4));
    border-radius: 12px;
  }
  .yh-dm-pill {
    position: absolute;
    white-space: nowrap;
    background: #fdf2f8;
    color: #831843;
    border: 1px solid #fbcfe8;
    padding: 5px 14px;
    border-radius: 999px;
    font-size: 13.5px;
    box-shadow: 0 2px 6px rgba(236, 72, 153, 0.12);
    animation: yhSlideFullWidth linear forwards;
  }
  @keyframes yhSlideFullWidth {
    from { left: 100%; transform: translateX(0); }
    to { left: 0%; transform: translateX(-105%); }
  }

  /* 中央主视觉区：双层交叉淡入淡出背景 + 中心光环按钮 */
  .yh-hero-box {
    position: relative;
    width: 100%;
    height: 360px;
    border-radius: 18px;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #fff5f7;
    border: 1px solid #fce7f3;
  }
  .yh-bg-split {
    position: absolute;
    inset: 0;
    display: flex;
    z-index: 0;
  }
  .yh-bg-half {
    position: relative;
    width: 50%;
    height: 100%;
    overflow: hidden;
  }
  .yh-bg-half.left {
    border-right: 1px dashed rgba(255, 255, 255, 0.85);
  }
  /* 双缓冲交叉淡入淡出图层，实现极柔和切换 */
  .yh-bg-layer {
    position: absolute;
    inset: 0;
    background-size: cover;
    background-position: center top;
    background-repeat: no-repeat;
    opacity: 0;
    transition: opacity 1.4s ease-in-out;
  }
  .yh-bg-layer.active {
    opacity: 0.52;
  }

  /* 中心光环 + 浅粉色库洛米圆形按钮（直径 172px） */
  .yh-center-hub {
    position: relative;
    z-index: 10;
    width: 214px;
    height: 214px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .yh-ring-svg {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 5;
  }
  .yh-ring-seg {
    fill: none;
    stroke-width: 7;
    stroke-linecap: round;
    transition: stroke 0.25s ease, opacity 0.15s ease;
  }

  .yh-kuromi-btn {
    position: relative;
    z-index: 20;
    width: 172px;
    height: 172px;
    border-radius: 50%;
    border: 4px solid #ffffff;
    /* 浅粉色实心背景，彻底遮住背后分界线 */
    background: linear-gradient(145deg, #fce7f3, #fbcfe8);
    box-shadow: 0 12px 28px rgba(236, 72, 153, 0.28);
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 10px;
    text-align: center;
    transition: transform 0.65s cubic-bezier(0.34, 1.56, 0.64, 1), background 0.4s ease;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
    overflow: hidden;
  }
  .yh-kuromi-btn:active {
    transform: scale(0.94);
  }
  .yh-kuromi-btn.flipped {
    transform: rotateY(360deg);
    background: linear-gradient(145deg, #fce7f3, #e0f2fe);
  }

  /* 初始库洛米贴纸：放大至 130px，且向右移动圆圈直径(172px)的 10% (即 +17px) */
  .yh-kuromi-sticker {
    width: 130px;
    height: 130px;
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
    transform: translateX(17px);
    pointer-events: none;
  }

  .yh-cheered-text {
    font-size: 14.5px;
    font-weight: 700;
    color: #831843;
    line-height: 1.45;
    padding: 0 6px;
  }
  .yh-cheered-text strong {
    display: block;
    font-size: 24px;
    color: #0284c7;
    margin: 2px 0;
  }

  /* 飞出的两只大号库洛米：尺寸 94px，持续 2 秒，放大且全程不透明 */
  .yh-flying-kuromi {
    position: absolute;
    width: 94px;
    height: 94px;
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
    z-index: 30;
    pointer-events: none;
    opacity: 1;
  }
  @keyframes flyKissLeft {
    0% {
      opacity: 1;
      transform: translate(0, 0) scale(0.85) rotate(0deg);
    }
    85% {
      opacity: 1;
      transform: translate(-145px, -110px) scale(1.45) rotate(-18deg);
    }
    100% {
      opacity: 1;
      transform: translate(-155px, -118px) scale(1.48) rotate(-20deg);
    }
  }
  @keyframes flyKissRight {
    0% {
      opacity: 1;
      transform: translate(0, 0) scale(0.85) rotate(0deg);
    }
    85% {
      opacity: 1;
      transform: translate(145px, -110px) scale(1.45) rotate(18deg);
    }
    100% {
      opacity: 1;
      transform: translate(155px, -118px) scale(1.48) rotate(20deg);
    }
  }

  /* 底部实时时间 + 累计人数 */
  .yh-footer-stat {
    margin-top: 18px;
    text-align: center;
    font-size: 15.5px;
    color: #334155;
    font-weight: 500;
    line-height: 1.6;
  }
  .yh-live-time {
    display: inline-block;
    background: #fdf2f8;
    padding: 3px 10px;
    border-radius: 6px;
    font-variant-numeric: tabular-nums;
    color: #831843;
    font-weight: 600;
    margin: 0 2px;
  }
  .yh-total-num {
    font-size: 21px;
    font-weight: 800;
    color: #db2777;
    margin: 0 4px;
    font-variant-numeric: tabular-nums;
  }
</style>

<div class="yh-stage" id="yhCheerStage">
  <!-- 1. 顶部标题区 -->
  <div class="yh-header">
    <div class="yh-main-title">JGPF应援站</div>
    <div class="yh-sub-title">点击按钮为六六加油吧！</div>
  </div>

  <!-- 2. 独立成行的全宽弹幕区 -->
  <div class="yh-danmaku-row" id="yhDanmakuZone"></div>

  <!-- 3. 双拼柔和交叉淡入背景 + 浅粉库洛米按钮 -->
  <div class="yh-hero-box" id="yhHeroBox">
    <div class="yh-bg-split">
      <div class="yh-bg-half left">
        <div class="yh-bg-layer active" id="yhLeftLayerA"></div>
        <div class="yh-bg-layer" id="yhLeftLayerB"></div>
      </div>
      <div class="yh-bg-half right">
        <div class="yh-bg-layer active" id="yhRightLayerA"></div>
        <div class="yh-bg-layer" id="yhRightLayerB"></div>
      </div>
    </div>

    <div class="yh-center-hub" id="yhCenterHub">
      <svg class="yh-ring-svg" viewBox="0 0 214 214" id="yhRingSvg"></svg>
      <div class="yh-kuromi-btn" id="yhKuromiBtn" role="button" tabindex="0">
        <div class="yh-kuromi-sticker" id="yhMainSticker"></div>
      </div>
    </div>
  </div>

  <!-- 4. 底部实时时间统计 -->
  <div class="yh-footer-stat">
    截至 <span class="yh-live-time" id="yhLiveTime">--</span> 共有<span class="yh-total-num" id="yhTotalNum">--</span>人为王一涵加油
  </div>
</div>

<script data-pjax>
(function() {
  const ASSETS = {
    shortProgramPhotos: [
      '/RecordingsForYihanWang/img/gettyimages-2296267662-594x594.jpg',
      '/RecordingsForYihanWang/img/gettyimages-2296267728-594x594.jpg',
      '/RecordingsForYihanWang/img/gettyimages-2296267736-594x594.jpg',
      '/RecordingsForYihanWang/img/gettyimages-2291695705-594x594.jpg'
    ],
    freeSkatePhotos: [
      '/RecordingsForYihanWang/img/gettyimages-2296703731-594x594.jpg',
      '/RecordingsForYihanWang/img/gettyimages-2296699888-594x594.jpg',
      '/RecordingsForYihanWang/img/gettyimages-2291899300-594x594.jpg',
      '/RecordingsForYihanWang/img/gettyimages-2296703656-594x594.jpg'
    ],
    kuromiMain: '/RecordingsForYihanWang/img/kuromi5.png',
    kuromiKissLeft: '/RecordingsForYihanWang/img/kuromi6.png',
    kuromiKissRight: '/RecordingsForYihanWang/img/kuromi7.png'
  };

  // 使用跨设备稳定同步的 Abacus 计数服务（GET 查询当前值，HIT 原子加一）
  const COUNT_NAMESPACE = 'yihan-wang-jgpf-2026';
  const COUNT_KEY       = 'supporters-v2';
  const COUNT_GET_URL   = `https://abacus.jasoncameron.dev/get/${COUNT_NAMESPACE}/${COUNT_KEY}`;
  const COUNT_HIT_URL   = `https://abacus.jasoncameron.dev/hit/${COUNT_NAMESPACE}/${COUNT_KEY}`;
  const STORAGE_KEY     = 'yihan_jgpf_2026_cheered_rank_v2';

  const leftA       = document.getElementById('yhLeftLayerA');
  const leftB       = document.getElementById('yhLeftLayerB');
  const rightA      = document.getElementById('yhRightLayerA');
  const rightB      = document.getElementById('yhRightLayerB');
  const ringSvg     = document.getElementById('yhRingSvg');
  const kuromiBtn   = document.getElementById('yhKuromiBtn');
  const mainSticker = document.getElementById('yhMainSticker');
  const centerHub   = document.getElementById('yhCenterHub');
  const liveTimeEl  = document.getElementById('yhLiveTime');
  const totalNumEl  = document.getElementById('yhTotalNum');
  const dmZone      = document.getElementById('yhDanmakuZone');

  mainSticker.style.backgroundImage = `url("${ASSETS.kuromiMain}")`;

  // 1. 双缓冲柔和交叉淡入淡出 + 左右错峰切换
  function createCrossfadeSlider(photos, layerA, layerB) {
    if (!photos.length) return () => {};
    let idx = 0;
    let useA = true;
    layerA.style.backgroundImage = `url("${photos[0]}")`;
    layerA.classList.add('active');

    return function nextSlide() {
      idx = (idx + 1) % photos.length;
      const nextUrl = `url("${photos[idx]}")`;
      if (useA) {
        layerB.style.backgroundImage = nextUrl;
        layerB.classList.add('active');
        layerA.classList.remove('active');
      } else {
        layerA.style.backgroundImage = nextUrl;
        layerA.classList.add('active');
        layerB.classList.remove('active');
      }
      useA = !useA;
    };
  }

  const nextLeft  = createCrossfadeSlider(ASSETS.shortProgramPhotos, leftA, leftB);
  const nextRight = createCrossfadeSlider(ASSETS.freeSkatePhotos, rightA, rightB);

  // 左侧每 4.6 秒柔和切换；右侧延迟 2.3 秒后也每 4.6 秒切换，实现异步错峰
  const leftTimer = setInterval(nextLeft, 4600);
  let rightTimer = null;
  const rightDelayTimer = setTimeout(() => {
    nextRight();
    rightTimer = setInterval(nextRight, 4600);
  }, 2300);

  // 2. 绘制 12 段环形跑马灯（初始绿环顺时针 0.3s，点击后蓝环逆时针 0.12s）
  const SEG_COUNT = 12;
  const segments = [];
  const cx = 107, cy = 107, r = 99;
  for (let i = 0; i < SEG_COUNT; i++) {
    const startAngle = (i * 360 / SEG_COUNT - 84) * Math.PI / 180;
    const endAngle   = ((i + 1) * 360 / SEG_COUNT - 96) * Math.PI / 180;
    const x1 = cx + r * Math.cos(startAngle);
    const y1 = cy + r * Math.sin(startAngle);
    const x2 = cx + r * Math.cos(endAngle);
    const y2 = cy + r * Math.sin(endAngle);

    const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
    path.setAttribute('d', `M ${x1} ${y1} A ${r} ${r} 0 0 1 ${x2} ${y2}`);
    path.setAttribute('class', 'yh-ring-seg');
    ringSvg.appendChild(path);
    segments.push(path);
  }

  let activeIndex = 0;
  let isCheered = false;
  let ringInterval = null;

  function renderRingStep() {
    const activeColor = isCheered ? '#0ea5e9' : '#22c55e';
    const dimColor    = isCheered ? '#bae6fd' : '#bbf7d0';
    segments.forEach((seg, idx) => {
      if (idx === activeIndex) {
        seg.style.stroke = activeColor;
        seg.style.opacity = '1';
      } else {
        seg.style.stroke = dimColor;
        seg.style.opacity = '0.45';
      }
    });
    activeIndex = !isCheered
      ? (activeIndex + 1) % SEG_COUNT
      : (activeIndex - 1 + SEG_COUNT) % SEG_COUNT;
  }

  function startRingLoop(speedMs) {
    if (ringInterval) clearInterval(ringInterval);
    renderRingStep();
    ringInterval = setInterval(renderRingStep, speedMs);
  }
  startRingLoop(300);

  // 3. 底部实时时间每秒更新
  function updateClock() {
    const now = new Date();
    const pad = n => String(n).padStart(2, '0');
    liveTimeEl.textContent = `${now.getFullYear()}年${now.getMonth() + 1}月${now.getDate()}日 ${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
  }
  updateClock();
  const clockTimer = setInterval(updateClock, 1000);

  // 4. 切换到已应援状态 + 错峰飞吻库洛米（左先飞、右后飞，各 2 秒且不透明）
  function applyCheeredState(rank, withAnimation) {
    isCheered = true;
    startRingLoop(120);

    if (withAnimation) {
      kuromiBtn.classList.add('flipped');

      // 左边库洛米先飞（持续 2 秒，全程不透明）
      const kiss1 = document.createElement('div');
      kiss1.style.backgroundImage = `url("${ASSETS.kuromiKissLeft}")`;
      kiss1.className = 'yh-flying-kuromi';
      kiss1.style.animation = 'flyKissLeft 2s cubic-bezier(0.22, 1, 0.36, 1) forwards';
      centerHub.appendChild(kiss1);
      setTimeout(() => kiss1.remove(), 2000);

      // 右边库洛米延迟 0.45 秒后再飞（同样持续 2 秒，全程不透明）
      setTimeout(() => {
        const kiss2 = document.createElement('div');
        kiss2.style.backgroundImage = `url("${ASSETS.kuromiKissRight}")`;
        kiss2.className = 'yh-flying-kuromi';
        kiss2.style.animation = 'flyKissRight 2s cubic-bezier(0.22, 1, 0.36, 1) forwards';
        centerHub.appendChild(kiss2);
        setTimeout(() => kiss2.remove(), 2000);
      }, 450);
    } else {
      kuromiBtn.style.background = 'linear-gradient(145deg, #fce7f3, #e0f2fe)';
    }

    setTimeout(() => {
      kuromiBtn.innerHTML = `<div class="yh-cheered-text">你是第<strong>${rank}</strong>位为王一涵加油的人</div>`;
    }, withAnimation ? 260 : 0);
  }

  const savedRank = localStorage.getItem(STORAGE_KEY);
  if (savedRank) {
    applyCheeredState(savedRank, false);
  }

  // 从 Abacus 获取真实全网总人数
  let currentTotal = 0;
  fetch(COUNT_GET_URL, { cache: 'no-store' })
    .then(r => r.json())
    .then(d => {
      // Abacus 返回格式为 { value: number }；若 key 尚未初始化则可能返回 404 或 value 为 null
      const remoteVal = typeof d.value === 'number' ? d.value : 0;
      currentTotal = Math.max(remoteVal, savedRank ? Number(savedRank) : 0);
      totalNumEl.textContent = currentTotal;
    })
    .catch(() => {
      currentTotal = savedRank ? Number(savedRank) : 0;
      totalNumEl.textContent = currentTotal;
    });

  // 点击按钮触发全网原子计数 +1
  kuromiBtn.addEventListener('click', async () => {
    if (isCheered) return;
    isCheered = true;

    const optimisticRank = currentTotal + 1;
    totalNumEl.textContent = optimisticRank;
    applyCheeredState(optimisticRank, true);

    try {
      const res = await fetch(COUNT_HIT_URL, { cache: 'no-store' });
      const data = await res.json();
      const realRank = typeof data.value === 'number' ? data.value : optimisticRank;
      currentTotal = realRank;
      totalNumEl.textContent = realRank;
      localStorage.setItem(STORAGE_KEY, String(realRank));
      kuromiBtn.innerHTML = `<div class="yh-cheered-text">你是第<strong>${realRank}</strong>位为王一涵加油的人</div>`;
    } catch (e) {
      localStorage.setItem(STORAGE_KEY, String(optimisticRank));
    }
  });

  // 5. 自动抓取下方 Twikoo 评论区真实留言作为全宽横向弹幕
  let realComments = [];
  let dmCursor = 0;

  function collectTwikooComments() {
    const nodes = document.querySelectorAll('#twikoo .tk-content, .tk-comments .tk-content');
    const texts = [];
    nodes.forEach(node => {
      const clone = node.cloneNode(true);
      clone.querySelectorAll('blockquote, .tk-quote').forEach(el => el.remove());
      const cleanText = clone.textContent.replace(/\s+/g, ' ').trim();
      if (cleanText && cleanText.length <= 45) {
        texts.push(cleanText);
      }
    });
    if (texts.length > 0) {
      realComments = texts;
    }
  }

  function shootRealDanmaku() {
    collectTwikooComments();
    if (realComments.length === 0) return;

    const text = realComments[dmCursor % realComments.length];
    dmCursor++;

    const pill = document.createElement('div');
    pill.className = 'yh-dm-pill';
    pill.textContent = text;
    pill.style.top = (dmCursor % 2 === 0 ? 8 : 42) + 'px';
    const dur = 8.5 + Math.random() * 2;
    pill.style.animationDuration = dur + 's';

    dmZone.appendChild(pill);
    setTimeout(() => pill.remove(), dur * 1000);
  }

  const dmTimer = setInterval(shootRealDanmaku, 2600);

  document.addEventListener('pjax:send', () => {
    clearInterval(leftTimer);
    clearTimeout(rightDelayTimer);
    if (rightTimer) clearInterval(rightTimer);
    clearInterval(ringInterval);
    clearInterval(clockTimer);
    clearInterval(dmTimer);
  }, { once: true });
})();
</script>
{% endraw %}
