---
title: JGPF加油站
date: 2026-12-07 12:00:00
top_img: false
---

{% raw %}
<style>
  /* 1. 删掉顶部“原创/标题/时间/浏览量”和底部“404 ERROR上一篇卡片” */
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
    padding: 24px 18px 28px;
    margin: 0 auto 18px;
    box-shadow: 0 10px 30px rgba(149, 128, 255, 0.12);
    overflow: hidden;
    font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", sans-serif;
  }

  /* 顶部区域：左侧标题 + 右侧真实评论弹幕 */
  .yh-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 12px;
    margin-bottom: 18px;
    min-height: 76px;
  }
  .yh-title-group {
    flex-shrink: 0;
    z-index: 2;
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
    margin-top: 6px;
  }

  /* 右侧真实评论弹幕区 */
  .yh-danmaku-zone {
    position: relative;
    flex: 1;
    height: 76px;
    overflow: hidden;
    mask-image: linear-gradient(to right, transparent, #000 10%, #000 92%, transparent);
    -webkit-mask-image: linear-gradient(to right, transparent, #000 10%, #000 92%, transparent);
  }
  .yh-dm-pill {
    position: absolute;
    white-space: nowrap;
    background: #f3e8ff;
    color: #581c87;
    border: 1px solid #d8b4fe;
    padding: 5px 14px;
    border-radius: 999px;
    font-size: 13.5px;
    box-shadow: 0 2px 6px rgba(168, 85, 247, 0.12);
    animation: yhSlideLeft linear forwards;
  }
  @keyframes yhSlideLeft {
    from { left: 100%; transform: translateX(0); }
    to { left: 0%; transform: translateX(-105%); }
  }

  /* 2. 放大后的中央主视觉区（高度 350px） */
  .yh-hero-box {
    position: relative;
    width: 100%;
    height: 350px;
    border-radius: 18px;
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
    background-position: center top;
    background-repeat: no-repeat;
    opacity: 0.5;
    transition: background-image 0.8s ease-in-out;
  }
  .yh-bg-half.left {
    border-right: 1px dashed rgba(255, 255, 255, 0.8);
  }

  /* 3. 放大后的中心光环 + 按钮（加入 z-index: 10 彻底挡住背后中缝线） */
  .yh-center-hub {
    position: relative;
    z-index: 10;
    width: 212px;
    height: 212px;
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
    z-index: 2;
  }
  .yh-ring-seg {
    fill: none;
    stroke-width: 7;
    stroke-linecap: round;
    transition: stroke 0.25s ease, opacity 0.15s ease;
  }

  .yh-kuromi-btn {
    position: relative;
    z-index: 10;
    width: 172px;
    height: 172px;
    border-radius: 50%;
    border: 4px solid #ffffff;
    background: linear-gradient(145deg, #f3e8ff, #e9d5ff);
    box-shadow: 0 12px 28px rgba(139, 92, 246, 0.32);
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 12px;
    text-align: center;
    transition: transform 0.65s cubic-bezier(0.34, 1.56, 0.64, 1);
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
  /* 改用 div background-image，绕开 Anzhiyu 主题 img 懒加载劫持 */
  .yh-kuromi-sticker {
    width: 112px;
    height: 112px;
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
    pointer-events: none;
  }
  .yh-cheered-text {
    font-size: 14.5px;
    font-weight: 700;
    color: #3b0764;
    line-height: 1.45;
    padding: 0 6px;
  }
  .yh-cheered-text strong {
    display: block;
    font-size: 22px;
    color: #0284c7;
    margin: 2px 0;
  }

  /* 飞出的两个飞吻库洛米（同样用 div 背景图避免懒加载拦截） */
  .yh-flying-kuromi {
    position: absolute;
    width: 76px;
    height: 76px;
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
    z-index: 25;
    pointer-events: none;
  }
  @keyframes flyKissLeft {
    0% { opacity: 1; transform: translate(0, 0) scale(0.6) rotate(0deg); }
    100% { opacity: 0; transform: translate(-135px, -100px) scale(1.25) rotate(-25deg); }
  }
  @keyframes flyKissRight {
    0% { opacity: 1; transform: translate(0, 0) scale(0.6) rotate(0deg); }
    100% { opacity: 0; transform: translate(135px, -100px) scale(1.25) rotate(25deg); }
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
    background: #f1f5f9;
    padding: 3px 10px;
    border-radius: 6px;
    font-variant-numeric: tabular-nums;
    color: #0f172a;
    font-weight: 600;
    margin: 0 2px;
  }
  .yh-total-num {
    font-size: 21px;
    font-weight: 800;
    color: #7c3aed;
    margin: 0 4px;
    font-variant-numeric: tabular-nums;
  }
</style>

<div class="yh-stage" id="yhCheerStage">
  <div class="yh-header">
    <div class="yh-title-group">
      <div class="yh-main-title">JGPF应援站</div>
      <div class="yh-sub-title">点击按钮为六六加油吧！</div>
    </div>
    <div class="yh-danmaku-zone" id="yhDanmakuZone"></div>
  </div>

  <div class="yh-hero-box" id="yhHeroBox">
    <div class="yh-bg-split">
      <div class="yh-bg-half left" id="yhBgLeft"></div>
      <div class="yh-bg-half right" id="yhBgRight"></div>
    </div>

    <div class="yh-center-hub" id="yhCenterHub">
      <svg class="yh-ring-svg" viewBox="0 0 212 212" id="yhRingSvg"></svg>
      <div class="yh-kuromi-btn" id="yhKuromiBtn" role="button" tabindex="0">
        <div class="yh-kuromi-sticker" id="yhMainSticker"></div>
      </div>
    </div>
  </div>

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

  mainSticker.style.backgroundImage = `url("${ASSETS.kuromiMain}")`;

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

  const SEG_COUNT = 12;
  const segments = [];
  const cx = 106, cy = 106, r = 98;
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
    if (!isCheered) {
      activeIndex = (activeIndex + 1) % SEG_COUNT;
    } else {
      activeIndex = (activeIndex - 1 + SEG_COUNT) % SEG_COUNT;
    }
  }

  function startRingLoop(speedMs) {
    if (ringInterval) clearInterval(ringInterval);
    renderRingStep();
    ringInterval = setInterval(renderRingStep, speedMs);
  }
  startRingLoop(300);

  function updateClock() {
    const now = new Date();
    const pad = n => String(n).padStart(2, '0');
    liveTimeEl.textContent = `${now.getFullYear()}年${now.getMonth() + 1}月${now.getDate()}日 ${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
  }
  updateClock();
  const clockTimer = setInterval(updateClock, 1000);

  function applyCheeredState(rank, withAnimation) {
    isCheered = true;
    startRingLoop(120);

    if (withAnimation) {
      kuromiBtn.classList.add('flipped');
      const kiss1 = document.createElement('div');
      kiss1.style.backgroundImage = `url("${ASSETS.kuromiKissLeft}")`;
      kiss1.className = 'yh-flying-kuromi';
      kiss1.style.animation = 'flyKissLeft 1.2s ease-out forwards';

      const kiss2 = document.createElement('div');
      kiss2.style.backgroundImage = `url("${ASSETS.kuromiKissRight}")`;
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

  const savedRank = localStorage.getItem(STORAGE_KEY);
  if (savedRank) {
    applyCheeredState(savedRank, false);
  }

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

  kuromiBtn.addEventListener('click', async () => {
    if (isCheered) return;
    isCheered = true;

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

  let realComments = [];
  let dmCursor = 0;

  function collectTwikooComments() {
    const nodes = document.querySelectorAll('#twikoo .tk-content, .tk-comments .tk-content');
    const texts = [];
    nodes.forEach(node => {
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
    if (realComments.length === 0) return;

    const text = realComments[dmCursor % realComments.length];
    dmCursor++;

    const pill = document.createElement('div');
    pill.className = 'yh-dm-pill';
    pill.textContent = text;
    pill.style.top = (dmCursor % 2 === 0 ? 6 : 40) + 'px';
    const dur = 6.5 + Math.random() * 2;
    pill.style.animationDuration = dur + 's';

    dmZone.appendChild(pill);
    setTimeout(() => pill.remove(), dur * 1000);
  }

  const dmTimer = setInterval(shootRealDanmaku, 2400);

  document.addEventListener('pjax:send', () => {
    clearInterval(bgTimer);
    clearInterval(ringInterval);
    clearInterval(clockTimer);
    clearInterval(dmTimer);
  }, { once: true });
})();
</script>
{% endraw %}
