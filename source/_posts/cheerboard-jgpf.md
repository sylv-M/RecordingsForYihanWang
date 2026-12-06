---
title: JGPF加油站
date: 2026-12-07 12:00:00
top_img: false
---

{% raw %}
<style>
  .yh-stage {
    position: relative;
    background: #ffffff;
    border-radius: 18px;
    padding: 20px 16px 24px;
    margin: 8px 0 18px;
    box-shadow: 0 8px 24px rgba(149, 128, 255, 0.1);
    overflow: hidden;
    font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", sans-serif;
  }

  /* 顶部区域：左侧标题 + 右侧真实评论弹幕 */
  .yh-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 12px;
    margin-bottom: 14px;
    min-height: 68px;
  }
  .yh-title-group {
    flex-shrink: 0;
    z-index: 2;
  }
  .yh-main-title {
    font-size: 22px;
    font-weight: 800;
    color: #1e293b;
    line-height: 1.25;
  }
  .yh-sub-title {
    font-size: 13px;
    color: #64748b;
    margin-top: 6px;
  }

  /* 右侧真实评论弹幕区（无昵称、无初始假弹幕） */
  .yh-danmaku-zone {
    position: relative;
    flex: 1;
    height: 68px;
    overflow: hidden;
    mask-image: linear-gradient(to right, transparent, #000 12%, #000 92%, transparent);
    -webkit-mask-image: linear-gradient(to right, transparent, #000 12%, #000 92%, transparent);
  }
  .yh-dm-pill {
    position: absolute;
    white-space: nowrap;
    background: #f3e8ff;
    color: #581c87;
    border: 1px solid #d8b4fe;
    padding: 4px 12px;
    border-radius: 999px;
    font-size: 12.5px;
    box-shadow: 0 2px 6px rgba(168, 85, 247, 0.12);
    animation: yhSlideLeft linear forwards;
  }
  @keyframes yhSlideLeft {
    from { left: 100%; transform: translateX(0); }
    to { left: 0%; transform: translateX(-105%); }
  }

  /* 中央主视觉区：左右双拼照片背景 + 中心库洛米转盘按钮 */
  .yh-hero-box {
    position: relative;
    width: 100%;
    height: 250px;
    border-radius: 16px;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #f8fafc;
    border: 1px solid #e2e8f0;
  }
  .yh-bg-split {
    position: absolute;
    inset: 0;
    display: flex;
    z-index: 1;
  }
  .yh-bg-half {
    width: 50%;
    height: 100%;
    background-size: cover;
    background-position: center;
    opacity: 0.5; /* 50% 透明度 */
    transition: background-image 0.8s ease-in-out;
  }
  .yh-bg-half.left {
    border-right: 1px dashed rgba(255, 255, 255, 0.7);
  }

  /* 中心光环 + 浅紫色库洛米圆形按钮 */
  .yh-center-hub {
    position: relative;
    z-index: 5;
    width: 164px;
    height: 164px;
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
  }
  .yh-ring-seg {
    fill: none;
    stroke-width: 6;
    stroke-linecap: round;
    transition: stroke 0.25s ease, opacity 0.15s ease;
  }

  .yh-kuromi-btn {
    position: relative;
    width: 132px;
    height: 132px;
    border-radius: 50%;
    border: 3px solid #ffffff;
    background: linear-gradient(145deg, #f3e8ff, #e9d5ff); /* 浅紫色背景 */
    box-shadow: 0 10px 25px rgba(139, 92, 246, 0.28);
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 10px;
    text-align: center;
    transition: transform 0.65s cubic-bezier(0.34, 1.56, 0.64, 1);
    transform-style: preserve-3d;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
  }
  .yh-kuromi-btn:active {
    transform: scale(0.94);
  }
  .yh-kuromi-btn.flipped {
    transform: rotateY(360deg);
    background: linear-gradient(145deg, #e0f2fe, #ede9fe);
  }
  .yh-kuromi-sticker {
    width: 78px;
    height: 78px;
    object-fit: contain;
    pointer-events: none;
  }
  .yh-cheered-text {
    font-size: 13px;
    font-weight: 700;
    color: #3b0764;
    line-height: 1.4;
    padding: 0 4px;
  }
  .yh-cheered-text strong {
    display: block;
    font-size: 18px;
    color: #0284c7;
    margin: 2px 0;
  }

  /* 点击飞出的两个飞吻库洛米 */
  .yh-flying-kuromi {
    position: absolute;
    width: 56px;
    height: 56px;
    object-fit: contain;
    z-index: 20;
    pointer-events: none;
  }
  @keyframes flyKissLeft {
    0% { opacity: 1; transform: translate(0, 0) scale(0.6) rotate(0deg); }
    100% { opacity: 0; transform: translate(-115px, -85px) scale(1.25) rotate(-25deg); }
  }
  @keyframes flyKissRight {
    0% { opacity: 1; transform: translate(0, 0) scale(0.6) rotate(0deg); }
    100% { opacity: 0; transform: translate(115px, -85px) scale(1.25) rotate(25deg); }
  }

  /* 底部实时时间 + 累计人数 */
  .yh-footer-stat {
    margin-top: 16px;
    text-align: center;
    font-size: 14.5px;
    color: #334155;
    font-weight: 500;
    line-height: 1.6;
  }
  .yh-live-time {
    display: inline-block;
    background: #f1f5f9;
    padding: 2px 8px;
    border-radius: 6px;
    font-variant-numeric: tabular-nums;
    color: #0f172a;
    font-weight: 600;
    margin: 0 2px;
  }
  .yh-total-num {
    font-size: 19px;
    font-weight: 800;
    color: #7c3aed;
    margin: 0 4px;
    font-variant-numeric: tabular-nums;
  }
</style>

<div class="yh-stage" id="yhCheerStage">
  <!-- 顶部标题与纯真实评论弹幕 -->
  <div class="yh-header">
    <div class="yh-title-group">
      <div class="yh-main-title">JGPF应援站</div>
      <div class="yh-sub-title">点击按钮为六六加油吧！</div>
    </div>
    <div class="yh-danmaku-zone" id="yhDanmakuZone"></div>
  </div>

  <!-- 中间双拼背景 + 中心光环库洛米按钮 -->
  <div class="yh-hero-box" id="yhHeroBox">
    <div class="yh-bg-split">
      <div class="yh-bg-half left" id="yhBgLeft"></div>
      <div class="yh-bg-half right" id="yhBgRight"></div>
    </div>

  <div class="yh-center-hub" id="yhCenterHub">
      <!-- 12格分段跑马灯圆环 -->
      <svg class="yh-ring-svg" viewBox="0 0 164 164" id="yhRingSvg"></svg>

      <!-- 浅紫色库洛米按钮 -->
   <div class="yh-kuromi-btn" id="yhKuromiBtn" role="button" tabindex="0">
        <img class="yh-kuromi-sticker" id="yhMainSticker" alt="Kuromi">
      </div>
    </div>
  </div>

  <!-- 底部实时时间统计 -->
  <div class="yh-footer-stat">
    截至 <span class="yh-live-time" id="yhLiveTime">--</span> 共有<span class="yh-total-num" id="yhTotalNum">--</span>人为王一涵加油
  </div>
</div>

<script data-pjax>
(function() {
  // =========================================================================
  // 【图片配置区】请将下面的占位链接替换为你准备好的图片直链（图床或 /img/xxx.png）
  // =========================================================================
const ASSETS = {
    // 1. 左侧轮播：短节目照片列表（填入你的照片路径，如 '/img/sp1.jpg'）
    shortProgramPhotos: [
      '/img/gettyimages-2296267662-594x594.jpg',
      '/img/gettyimages-2296267728-594x594.jpg',
      '/img/gettyimages-2296267736-594x594.jpg',
      '/img/gettyimages-2291695705-594x594.jpg'
    ],
    // 2. 右侧轮播：自由滑照片列表（填入你的照片路径，如 '/img/fs1.jpg'）
    freeSkatePhotos: [
      '/img/gettyimages-2296703731-594x594.jpg',
      '/img/gettyimages-2296699888-594x594.jpg',
      '/img/gettyimages-2291899300-594x594.jpg',
      '/img/gettyimages-2296703656-594x594.jpg'
    ],
    // 3. 按钮中央默认显示的库洛米贴纸
    kuromiMain: '/img/kuromi5.png',
    // 4. 点击时往左飞和往右飞的两个飞吻库洛米贴纸
    kuromiKissLeft: '/img/kuromi6.png',
    kuromiKissRight: '/img/kuromi7.png'
  };
  // =========================================================================

  // 计数 API（使用 countapi 镜像与 localStorage 兜底，确保国内网络也能正常递增）
  const COUNT_GET_URL = 'https://api.counterapi.dev/v1/yihan-jgpf-2026/cheer-users/';
  const COUNT_UP_URL  = 'https://api.counterapi.dev/v1/yihan-jgpf-2026/cheer-users/up';
  const STORAGE_KEY   = 'yihan_jgpf_2026_cheered_rank';

  const bgLeft      = document.getElementById('yhBgLeft');
  const bgRight     = document.getElementById('yhBgRight');
  const ringSvg     = document.getElementById('yhRingSvg');
  const kuromiBtn   = document.getElementById('yhKuromiBtn');
  const mainSticker = document.getElementById('yhMainSticker');
  const centerHub   = document.getElementById('yhCenterHub');
  const liveTimeEl  = document.getElementById('yhLiveTime');
  const totalNumEl  = document.getElementById('yhTotalNum');
  const dmZone      = document.getElementById('yhDanmakuZone');

  // 1. 初始化图片与背景轮播（每 4 秒切换一张）
  mainSticker.src = ASSETS.kuromiMain;
  let spIdx = 0, fsIdx = 0;
  function updateBgPhotos() {
    if (ASSETS.shortProgramPhotos.length) {
      bgLeft.style.backgroundImage = `url("${ASSETS.shortProgramPhotos[spIdx % ASSETS.shortProgramPhotos.length]}")`;
      spIdx++;
    }
    if (ASSETS.freeSkatePhotos.length) {
      bgRight.style.backgroundImage = `url("${ASSETS.freeSkatePhotos[fsIdx % ASSETS.freeSkatePhotos.length]}")`;
      fsIdx++;
    }
  }
  updateBgPhotos();
  const bgTimer = setInterval(updateBgPhotos, 4000);

  // 2. 绘制 12 段环形跑马灯（初始：绿色顺时针 0.3s；点击后：蓝色逆时针 0.12s）
  const SEG_COUNT = 12;
  const segments = [];
  const cx = 82, cy = 82, r = 75;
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
    const activeColor = isCheered ? '#0ea5e9' : '#22c55e'; // 点击后变蓝，初始为绿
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
    if (!isCheered) {
      // 顺时针前进
      activeIndex = (activeIndex + 1) % SEG_COUNT;
    } else {
      // 逆时针前进
      activeIndex = (activeIndex - 1 + SEG_COUNT) % SEG_COUNT;
    }
  }

  function startRingLoop(speedMs) {
    if (ringInterval) clearInterval(ringInterval);
    renderRingStep();
    ringInterval = setInterval(renderRingStep, speedMs);
  }
  startRingLoop(300); // 初始每隔 0.3s 顺时针跳一格

  // 3. 底部实时时间每秒更新
  function updateClock() {
    const now = new Date();
    const pad = n => String(n).padStart(2, '0');
    liveTimeEl.textContent = `${now.getFullYear()}年${now.getMonth() + 1}月${now.getDate()}日 ${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
  }
  updateClock();
  const clockTimer = setInterval(updateClock, 1000);

  // 4. 切换到已应援 UI（按钮翻转显示第 XX 位 + 蓝环逆时针加速）
  function applyCheeredState(rank, withAnimation) {
    isCheered = true;
    startRingLoop(120); // 逆时针速度加快

    if (withAnimation) {
      kuromiBtn.classList.add('flipped');
      // 飞出两个飞吻库洛米
      const kiss1 = document.createElement('img');
      kiss1.src = ASSETS.kuromiKissLeft;
      kiss1.className = 'yh-flying-kuromi';
      kiss1.style.animation = 'flyKissLeft 1.2s ease-out forwards';

      const kiss2 = document.createElement('img');
      kiss2.src = ASSETS.kuromiKissRight;
      kiss2.className = 'yh-flying-kuromi';
      kiss2.style.animation = 'flyKissRight 1.2s ease-out forwards';

      centerHub.appendChild(kiss1);
      centerHub.appendChild(kiss2);
      setTimeout(() => { kiss1.remove(); kiss2.remove(); }, 1250);
    } else {
      kuromiBtn.style.background = 'linear-gradient(145deg, #e0f2fe, #ede9fe)';
    }

    setTimeout(() => {
      kuromiBtn.innerHTML = `<div class="yh-cheered-text">你是第<strong>${rank}</strong>位为王一涵加油的人</div>`;
    }, withAnimation ? 260 : 0);
  }

  // 检查是否已点过
  const savedRank = localStorage.getItem(STORAGE_KEY);
  if (savedRank) {
    applyCheeredState(savedRank, false);
  }

  // 拉取当前总人数
  let currentTotal = 0;
  fetch(COUNT_GET_URL)
    .then(r => r.json())
    .then(d => {
      currentTotal = d.count || (savedRank ? Number(savedRank) : 0);
      totalNumEl.textContent = currentTotal;
    })
    .catch(() => {
      currentTotal = savedRank ? Number(savedRank) : 0;
      totalNumEl.textContent = currentTotal;
    });

  // 点击库洛米按钮事件
  kuromiBtn.addEventListener('click', async () => {
    if (isCheered) return;
    isCheered = true; // 立即加锁防连点

    // 乐观更新人数与视觉动效
    const optimisticRank = currentTotal + 1;
    totalNumEl.textContent = optimisticRank;
    applyCheeredState(optimisticRank, true);

    try {
      const res = await fetch(COUNT_UP_URL);
      const data = await res.json();
      const realRank = data.count || optimisticRank;
      currentTotal = realRank;
      totalNumEl.textContent = realRank;
      localStorage.setItem(STORAGE_KEY, String(realRank));
      kuromiBtn.innerHTML = `<div class="yh-cheered-text">你是第<strong>${realRank}</strong>位为王一涵加油的人</div>`;
    } catch (e) {
      localStorage.setItem(STORAGE_KEY, String(optimisticRank));
    }
  });

  // 5. 自动抓取下方 Twikoo 评论区真实留言作为右侧弹幕（无昵称、无预设假弹幕）
  let realComments = [];
  let dmCursor = 0;

  function collectTwikooComments() {
    // Twikoo 评论正文容器类名通常为 .tk-content
    const nodes = document.querySelectorAll('#twikoo .tk-content, .tk-comments .tk-content');
    const texts = [];
    nodes.forEach(node => {
      // 克隆节点并移除引用回复块，只保留纯评论正文
      const clone = node.cloneNode(true);
      clone.querySelectorAll('blockquote, .tk-quote').forEach(el => el.remove());
      const cleanText = clone.textContent.replace(/\s+/g, ' ').trim();
      if (cleanText && cleanText.length <= 40) {
        texts.push(cleanText);
      }
    });
    if (texts.length > 0) {
      realComments = texts;
    }
  }

  function shootRealDanmaku() {
    collectTwikooComments();
    if (realComments.length === 0) return; // 没有真实评论时不发射任何假弹幕

    const text = realComments[dmCursor % realComments.length];
    dmCursor++;

    const pill = document.createElement('div');
    pill.className = 'yh-dm-pill';
    pill.textContent = text;
    pill.style.top = (dmCursor % 2 === 0 ? 6 : 36) + 'px';
    const dur = 6.5 + Math.random() * 2;
    pill.style.animationDuration = dur + 's';

    dmZone.appendChild(pill);
    setTimeout(() => pill.remove(), dur * 1000);
  }

  // 监听 Twikoo 评论区异步加载（用户新发评论后也会立刻被抓取进弹幕池）
  const dmTimer = setInterval(shootRealDanmaku, 2400);

  // PJAX 切换页面时清理定时器，避免内存泄漏
  document.addEventListener('pjax:send', () => {
    clearInterval(bgTimer);
    clearInterval(ringInterval);
    clearInterval(clockTimer);
    clearInterval(dmTimer);
  }, { once: true });
})();
</script>
{% endraw %}
