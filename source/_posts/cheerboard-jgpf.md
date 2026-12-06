---
title: JGPF加油站
date: 2026-12-07 12:00:00
top_img: false
---

{% raw %}
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
  .yihan-cheer-card {
    position: relative;
    background: linear-gradient(135deg, #f0f9ff 0%, #faf5ff 100%);
    border-radius: 16px;
    padding: 24px 18px;
    text-align: center;
    overflow: hidden;
    border: 1px solid #e0f2fe;
    margin: 10px 0;
  }
  /* 卡片内部弹幕轨道 */
  .yihan-danmaku-box {
    position: relative;
    width: 100%;
    height: 96px;
    overflow: hidden;
    margin-bottom: 14px;
    background: rgba(255, 255, 255, 0.55);
    border-radius: 12px;
  }
  .yihan-danmaku-item {
    position: absolute;
    white-space: nowrap;
    background: #ffffff;
    padding: 4px 12px;
    border-radius: 999px;
    font-size: 13px;
    color: #0f172a;
    box-shadow: 0 2px 8px rgba(14, 165, 233, 0.12);
    border: 1px solid #bae6fd;
    animation: yihanFlyLeft linear forwards;
  }
  .yihan-danmaku-item.mine {
    background: linear-gradient(135deg, #0ea5e9, #6366f1);
    color: #fff;
    border: none;
    font-weight: 600;
  }
  @keyframes yihanFlyLeft {
    from { left: 102%; transform: translateX(0); }
    to { left: 0%; transform: translateX(-105%); }
  }
  .yihan-count-title { font-size: 13px; color: #64748b; }
  .yihan-count-num {
    font-size: 34px;
    font-weight: 800;
    color: #0284c7;
    line-height: 1.2;
    margin: 4px 0;
  }
  .yihan-rank-badge {
    display: inline-block;
    margin-top: 6px;
    padding: 4px 12px;
    background: #e0f2fe;
    color: #0369a1;
    border-radius: 999px;
    font-size: 13px;
    font-weight: 600;
  }
  .yihan-input-row {
    max-width: 360px;
    margin: 14px auto 10px;
  }
  .yihan-input {
    width: 100%;
    padding: 10px 14px;
    border-radius: 999px;
    border: 1.5px solid #cbd5e1;
    font-size: 14px;
    outline: none;
    background: #fff;
    box-sizing: border-box;
  }
  .yihan-input:focus { border-color: #0ea5e9; }
  .yihan-btn {
    width: 100%;
    max-width: 360px;
    background: linear-gradient(135deg, #0ea5e9, #6366f1);
    color: #fff;
    border: none;
    padding: 12px 20px;
    font-size: 15px;
    font-weight: 600;
    border-radius: 999px;
    cursor: pointer;
    box-shadow: 0 6px 16px rgba(14, 165, 233, 0.25);
    transition: transform 0.1s;
  }
  .yihan-btn:active:not(:disabled) { transform: scale(0.97); }
  .yihan-btn:disabled { background: #94a3b8; box-shadow: none; cursor: default; }
</style>

<div class="yihan-cheer-card">
  <div class="yihan-danmaku-box" id="yihanDanmakuBox"></div>

  <div class="yihan-count-title">全网已集结应援人数</div>
  <div class="yihan-count-num" id="yihanTotalCount">加载中...</div>
  <div id="yihanRankArea"></div>

  <div class="yihan-input-row">
    <input type="text" id="yihanMsgInput" class="yihan-input" maxlength="30" placeholder="写一句祝福语给王一涵（最多30字）...">
  </div>

  <button class="yihan-btn" id="yihanCheerBtn">⛸️ 点击为王一涵加油</button>
</div>

<script>
  (function() {
    // 1. 计数接口配置
    const COUNTER_API = 'https://api.counterapi.dev/v1/yihan-wang-jgpf-2026/supporters';
    // 2. Supabase 配置（填入你的URL和KEY即可开启全网共享弹幕）
    const SUPABASE_URL = 'https://你的项目ID.supabase.co';
    const SUPABASE_KEY = '你的ANON_PUBLIC_KEY';

    const isSupabaseReady = SUPABASE_URL.startsWith('https://') && !SUPABASE_URL.includes('你的项目ID');
    const sb = isSupabaseReady ? window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY) : null;

    const countEl = document.getElementById('yihanTotalCount');
    const rankArea = document.getElementById('yihanRankArea');
    const btn = document.getElementById('yihanCheerBtn');
    const input = document.getElementById('yihanMsgInput');
    const box = document.getElementById('yihanDanmakuBox');
    const STORAGE_KEY = 'yihan_jgpf_cheered_v1';

    let pool = [
      '六六 JGPF 加油！享受冰面！✨',
      'Clean 滑完两套节目！⛸️',
      '跳跃稳稳落冰，旋转美到窒息 🌟',
      '一步一个脚印，永远支持王一涵 💙'
    ];

    function setCheeredUI(rank) {
      rankArea.innerHTML = `<span class="yihan-rank-badge">🎉 你是第 ${Number(rank).toLocaleString()} 位为她加油的人</span>`;
      btn.disabled = true;
      btn.textContent = '💙 已成功为她点亮应援';
      input.disabled = true;
      input.placeholder = '你的祝福已发送到上方弹幕墙啦~';
    }

    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) setCheeredUI(JSON.parse(saved).rank);

    async function initData() {
      try {
        const res = await fetch(`${COUNTER_API}/`);
        const data = await res.json();
        countEl.textContent = (data.count || 0).toLocaleString();
      } catch (e) { countEl.textContent = '0'; }

      if (sb) {
        const { data } = await sb.from('cheers').select('message').order('created_at', { ascending: false }).limit(30);
        if (data && data.length) pool = [...data.map(r => r.message), ...pool];
      }
    }

    function shoot(text, isMine = false) {
      const el = document.createElement('div');
      el.className = isMine ? 'yihan-danmaku-item mine' : 'yihan-danmaku-item';
      el.textContent = text;
      const tracks = [8, 38, 66];
      el.style.top = tracks[Math.floor(Math.random() * tracks.length)] + 'px';
      const dur = 7 + Math.random() * 3;
      el.style.animationDuration = dur + 's';
      box.appendChild(el);
      setTimeout(() => el.remove(), dur * 1000);
    }

    let idx = 0;
    setInterval(() => {
      if (pool.length) shoot(pool[idx++ % pool.length], false);
    }, 2000);

    btn.addEventListener('click', async () => {
      if (localStorage.getItem(STORAGE_KEY)) return;
      btn.disabled = true;
      btn.textContent = '正在传递祝福...';
      const msg = input.value.trim() || 'JGPF 加油！Clean 滑完！⛸️✨';

      try {
        const res = await fetch(`${COUNTER_API}/up`);
        const data = await res.json();
        const rank = data.count || 1;
        countEl.textContent = rank.toLocaleString();
        localStorage.setItem(STORAGE_KEY, JSON.stringify({ rank }));
        setCheeredUI(rank);

        const fullMsg = `#${rank}：${msg}`;
        shoot(fullMsg, true);
        pool.unshift(fullMsg);
        if (sb) await sb.from('cheers').insert([{ message: fullMsg }]);
      } catch (e) {
        alert('网络波动，请重试~');
        btn.disabled = false;
        btn.textContent = '⛸️ 点击为王一涵加油';
      }
    });

    initData();
  })();
</script>
{% endraw %}
