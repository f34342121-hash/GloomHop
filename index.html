<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🎮 Аллея выживших — Игра и Сообщество</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
    body {
      min-height: 100vh;
      background: radial-gradient(circle at center, #1b1b26 0%, #0d0d12 100%);
      color: #fff;
      display: flex; flex-direction: column; align-items: center;
      padding: 30px 0 50px; overflow-x: hidden;
    }

    /* ---------- УНИВЕРСАЛЬНЫЙ CTA ---------- */
    .cta-hero {
      width: 92%; max-width: 720px;
      text-align: center;
      padding: 34px 22px;
      margin-bottom: 24px;
      background: linear-gradient(145deg, #1e1e2e 0%, #12121c 100%);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 24px;
      box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
    }
    .cta-badge {
      display: inline-block;
      font-size: 0.75rem; letter-spacing: 1.5px; text-transform: uppercase;
      padding: 4px 12px; margin-bottom: 14px;
      background: rgba(255, 152, 0, 0.15);
      border: 1px solid rgba(255, 152, 0, 0.5);
      border-radius: 20px;
      color: #ffb74d; font-weight: bold;
    }
    .cta-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 800; margin-bottom: 8px;
      background: linear-gradient(45deg, #ffe082, #ff9800);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    }
    .cta-subtitle { color: #b8c6d8; font-size: 1rem; margin-bottom: 22px; }
    .cta-buttons { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
    .cta-btn {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 14px 28px;
      font-weight: 800; font-size: 1rem;
      border-radius: 12px; text-decoration: none; color: #fff;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .cta-btn:hover { transform: translateY(-3px); }
    .cta-btn.github { background: linear-gradient(45deg, #2ea043, #56d364); box-shadow: 0 6px 20px rgba(46, 160, 67, 0.35); }
    .cta-btn.github:hover { box-shadow: 0 10px 28px rgba(46, 160, 67, 0.5); }
    .cta-btn.discord { background: linear-gradient(45deg, #5865F2, #7c85ff); box-shadow: 0 6px 20px rgba(88, 101, 242, 0.45); }
    .cta-btn.discord:hover { box-shadow: 0 10px 28px rgba(88, 101, 242, 0.6); }
    .cta-note { font-size: 0.8rem; color: #888; margin-top: 16px; }

    /* ---------- АЛЛЕЯ ---------- */
    .alley-section { width: 100%; margin-bottom: 24px; text-align: center; }
    .alley-title {
      font-size: clamp(1.3rem, 3.5vw, 1.9rem);
      background: linear-gradient(45deg, #ffe082, #ff9800);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      text-transform: uppercase; letter-spacing: 2px; margin-bottom: 12px;
    }
    .marquee-wrapper {
      width: 100%; overflow: hidden; padding: 14px 0;
      background: rgba(18, 18, 26, 0.75);
      border-top: 1px solid rgba(255, 152, 0, 0.35);
      border-bottom: 1px solid rgba(255, 152, 0, 0.35);
    }
    .marquee-track {
      display: flex; gap: 20px; width: max-content;
      animation: scrollLeft 28s linear infinite; padding-left: 20px;
    }
    .marquee-wrapper:hover .marquee-track { animation-play-state: paused; }
    @keyframes scrollLeft { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }
    .hero-card {
      width: 200px; flex-shrink: 0;
      background: linear-gradient(145deg, #1d1d29, #14141d);
      border: 1px solid #353548; border-radius: 18px; padding: 14px 12px;
      text-align: center; cursor: pointer; position: relative;
      transition: transform 0.25s, border-color 0.25s;
    }
    .hero-card:hover { transform: translateY(-6px) scale(1.03); border-color: #ff9800; }
    .hero-card.god-tier { border: 2px solid #ffd700; box-shadow: 0 0 20px rgba(255, 215, 0, 0.25); }
    .hero-card.burn-tier { border: 1px solid #ff3d00; box-shadow: 0 0 15px rgba(255, 61, 0, 0.2); }
    .card-crown {
      position: absolute; top: -10px; right: 10px;
      background: #232332; border: 1px solid #ff9800;
      padding: 2px 8px; border-radius: 10px;
      font-size: 0.7rem; font-weight: bold; color: #ffe082;
    }
    .avatar-box { width: 60px; height: 60px; margin: 0 auto 8px; }
    .avatar-img { width: 100%; height: 100%; border-radius: 50%; object-fit: cover; border: 2px solid #5865F2; background: #2b2b3d; }
    .hero-name { font-weight: 800; font-size: 0.95rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; margin-bottom: 3px; }
    .hero-deaths { font-size: 0.8rem; font-weight: bold; color: #ff5722; margin-bottom: 4px; }
    .hero-link-hint { font-size: 0.7rem; color: #8ea1e1; }

    /* ---------- КОНТЕЙНЕР ---------- */
    .container {
      width: 92%; max-width: 720px; text-align: center;
      padding: 26px 20px;
      background: rgba(25, 25, 35, 0.88);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 24px;
      box-shadow: 0 10px 40px rgba(0, 0, 0, 0.4);
      backdrop-filter: blur(10px);
    }
    .win-box { margin-bottom: 22px; padding-bottom: 22px; border-bottom: 1px solid rgba(255, 255, 255, 0.1); }
    .win-form { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; margin-top: 12px; }
    .win-form input {
      width: 320px; max-width: 100%; padding: 11px 14px;
      border-radius: 10px; border: 1px solid #3c3c4e;
      background: #16161f; color: #fff; font-size: 0.9rem; outline: none; text-align: center;
    }
    .win-form input:focus { border-color: #ff9800; }
    .win-btn {
      padding: 11px 22px; border-radius: 10px; border: none;
      background: linear-gradient(45deg, #ff9800, #ff5722);
      color: #fff; font-weight: bold; font-size: 0.9rem; cursor: pointer;
    }
    #win-msg { font-size: 0.85rem; min-height: 18px; margin-top: 8px; }

    /* ---------- РЕЙТИНГ ---------- */
    .rating-box { margin: 10px 0 22px; }
    #stars-row { display: flex; justify-content: center; gap: 6px; font-size: 2rem; cursor: pointer; user-select: none; margin-bottom: 10px; }
    #rating-summary { font-size: 0.95rem; color: #bbb; font-weight: bold; }

    /* ---------- ВИДЖЕТ ---------- */
    .widget-section { margin: 0 0 20px; padding: 22px 0; border-top: 1px solid rgba(255, 255, 255, 0.1); border-bottom: 1px solid rgba(255, 255, 255, 0.1); }
    .widget-title {
      font-size: 1.3rem; margin-bottom: 16px;
      background: linear-gradient(45deg, #a5b1ff, #5865F2);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      letter-spacing: 1px;
    }
    .widget-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 14px; }
    @media (max-width: 560px) { .widget-grid { grid-template-columns: 1fr; } }
    .widget-card {
      background: linear-gradient(145deg, #1d1d29, #14141d);
      border: 1px solid #353548; border-radius: 16px; padding: 14px; text-align: center;
    }
    .widget-label { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 1px; color: #8a8aa0; margin-bottom: 6px; }
    .widget-big {
      font-size: 2rem; font-weight: 800;
      background: linear-gradient(45deg, #a5b1ff, #5865F2);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent; line-height: 1.1;
    }
    .widget-server { font-size: 0.82rem; color: #cfcfe6; font-weight: bold; margin-top: 4px; }
    .widget-avatars { display: flex; flex-wrap: wrap; gap: 6px; justify-content: center; margin-top: 10px; }
    .widget-avatars img { width: 28px; height: 28px; border-radius: 50%; border: 2px solid #5865F2; background: #2b2b3d; }
    .widget-voice { font-size: 0.82rem; color: #cfcfe6; text-align: left; max-height: 130px; overflow-y: auto; }
    .widget-voice .row { padding: 4px 0; border-bottom: 1px dashed rgba(255,255,255,0.06); }
    .widget-voice .row:last-child { border-bottom: none; }
    .widget-voice .vc-name { color: #8ea1e1; font-weight: bold; }
    .discord-frame {
      width: 100%; height: 340px; border: none;
      border-radius: 16px; background: #12121a; margin-bottom: 12px;
    }
    .widget-btn {
      text-decoration: none; color: #fff;
      background: linear-gradient(45deg, #5865F2, #7c85ff);
      padding: 10px 22px; border-radius: 10px; font-weight: bold;
      border: none; cursor: pointer; font-size: 0.9rem;
      transition: opacity 0.2s, transform 0.2s;
    }
    .widget-btn.ghost { background: #2b2b3b; }
    .widget-btn:hover { opacity: 0.9; transform: translateY(-2px); }
    .widget-note { font-size: 0.75rem; color: #777; margin-top: 10px; }
    .widget-err { color: #ff5722; font-size: 0.82rem; }

    /* ---------- ДОНАТ ---------- */
    .donate-section {
      margin-top: 24px;
      padding: 28px 20px 24px;
      background: linear-gradient(145deg, #1a1524 0%, #12101a 100%);
      border: 1px solid rgba(255, 152, 0, 0.35);
      border-radius: 24px;
      box-shadow: 0 10px 40px rgba(255, 152, 0, 0.12);
      position: relative;
      overflow: hidden;
    }
    .donate-section::before {
      content: '';
      position: absolute;
      top: -50%; left: -50%;
      width: 200%; height: 200%;
      background: radial-gradient(circle, rgba(255, 152, 0, 0.08) 0%, transparent 60%);
      pointer-events: none;
      animation: donateGlow 8s ease-in-out infinite alternate;
    }
    @keyframes donateGlow {
      0% { transform: translate(0, 0); opacity: 0.5; }
      100% { transform: translate(10%, 10%); opacity: 1; }
    }
    .donate-inner { position: relative; z-index: 1; text-align: center; }
    .donate-title {
      font-size: clamp(1.4rem, 3.5vw, 1.9rem);
      font-weight: 800; margin-bottom: 8px;
      background: linear-gradient(45deg, #ffd54f, #ff9800);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      letter-spacing: 1px;
    }
    .donate-subtitle { color: #b8c6d8; font-size: 0.92rem; margin-bottom: 22px; max-width: 480px; margin-left: auto; margin-right: auto; line-height: 1.5; }
    .donate-buttons { display: flex; gap: 14px; justify-content: center; flex-wrap: wrap; margin-bottom: 14px; }
    .donate-btn {
      display: inline-flex; flex-direction: column; align-items: center; justify-content: center;
      gap: 4px;
      padding: 18px 32px;
      min-width: 200px;
      font-weight: 800; font-size: 1.05rem;
      border-radius: 14px; text-decoration: none; color: #fff;
      border: none; cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s, opacity 0.2s;
      position: relative;
    }
    .donate-btn .cur { font-size: 0.7rem; letter-spacing: 1.5px; opacity: 0.85; font-weight: 600; text-transform: uppercase; }
    .donate-btn .label { font-size: 1.05rem; }
    .donate-btn.rub {
      background: linear-gradient(45deg, #7e57c2, #5e35b1);
      box-shadow: 0 6px 22px rgba(126, 87, 194, 0.45);
    }
    .donate-btn.rub:hover { transform: translateY(-3px); box-shadow: 0 12px 30px rgba(126, 87, 194, 0.6); }
    .donate-btn.usd {
      background: linear-gradient(45deg, #2ea043, #56d364);
      box-shadow: 0 6px 22px rgba(46, 160, 67, 0.45);
    }
    .donate-btn.usd:hover { transform: translateY(-3px); box-shadow: 0 12px 30px rgba(46, 160, 67, 0.6); }
    .donate-btn.usd.disabled {
      background: #2b2b3b;
      box-shadow: none;
      opacity: 0.6;
      cursor: not-allowed;
      pointer-events: none;
    }
    .donate-btn.usd.disabled:hover { transform: none; box-shadow: none; }
    .donate-platform {
      font-size: 0.78rem; color: #8a8aa0; margin-top: 6px;
      display: flex; align-items: center; justify-content: center; gap: 6px; flex-wrap: wrap;
    }
    .donate-platform b { color: #ffb74d; font-weight: bold; }
    .donate-note {
      font-size: 0.78rem; color: #6a6a80; margin-top: 16px;
      font-style: italic;
    }
    .donate-thanks {
      margin-top: 18px;
      padding-top: 16px;
      border-top: 1px dashed rgba(255, 152, 0, 0.25);
      font-size: 0.82rem;
      color: #ffb74d;
    }

    .links { display: flex; justify-content: center; gap: 12px; flex-wrap: wrap; margin-top: 22px; }
    .links a { text-decoration: none; color: #fff; background: #2b2b3b; padding: 9px 18px; border-radius: 8px; font-weight: bold; transition: background 0.2s; font-size: 0.9rem; }
    .links a:hover { background: #5865F2; }

    .modal-overlay {
      position: fixed; inset: 0; background: rgba(0, 0, 0, 0.8);
      display: flex; align-items: center; justify-content: center;
      z-index: 10000; opacity: 0; pointer-events: none; transition: opacity 0.25s ease;
    }
    .modal-overlay.active { opacity: 1; pointer-events: all; }
    .profile-box { background: #1c1c26; border: 1px solid #5865F2; border-radius: 20px; padding: 24px; width: 90%; max-width: 380px; text-align: center; }
    .btn-secondary { width: 100%; background: #5865F2; color: #fff; padding: 10px; border-radius: 10px; border: none; cursor: pointer; font-weight: bold; margin-bottom: 8px; }
  </style>
</head>
<body>

  <!-- ===== МОДАЛКА ПРОФИЛЯ ===== -->
  <div class="modal-overlay" id="profile-modal" onclick="if(event.target===this) closeProfile()">
    <div class="profile-box">
      <div class="avatar-box"><img id="prof-img" class="avatar-img" src="" alt=""></div>
      <h2 id="prof-nick" style="margin-bottom: 6px;">Player</h2>
      <p id="prof-stats" style="color: #ff9800; font-weight: bold; margin-bottom: 16px;"></p>
      <div id="prof-actions"></div>
    </div>
  </div>

  <!-- ===== УНИВЕРСАЛЬНЫЙ CTA ===== -->
  <section class="cta-hero">
    <div class="cta-badge">✨ Игра + Сообщество</div>
    <h1 class="cta-title">Аллея выживших</h1>
    <p class="cta-subtitle">Скачай игру и присоединяйся к сообществу — всё в одном месте</p>
    <div class="cta-buttons">
      <a class="cta-btn github" id="github-hero-btn" href="#" target="_blank" rel="noopener">📥 Скачать с GitHub</a>
      <a class="cta-btn discord" id="discord-hero-btn" href="#" target="_blank" rel="noopener">🚀 Вступить в Discord</a>
    </div>
    <div class="cta-note">Игра бесплатна • Открытый исходный код • Активное сообщество</div>
  </section>

  <!-- ===== АЛЛЕЯ ===== -->
  <div class="alley-section">
    <h2 class="alley-title">🏆 Аллея выживших</h2>
    <div class="marquee-wrapper"><div class="marquee-track" id="marquee-track"></div></div>
  </div>

  <!-- ===== ОСНОВНОЙ КОНТЕЙНЕР ===== -->
  <div class="container">
    <!-- ===== ВИДЖЕТ ===== -->
    <section class="widget-section">
      <h2 class="widget-title">💬 Наш Discord-сервер</h2>
      <div class="widget-grid">
        <div class="widget-card">
          <div class="widget-label">Онлайн сейчас</div>
          <div class="widget-big" id="widget-online">—</div>
          <div class="widget-server" id="widget-server-name">Загрузка…</div>
          <div class="widget-avatars" id="widget-avatars"></div>
        </div>
        <div class="widget-card">
          <div class="widget-label">Голосовые каналы</div>
          <div class="widget-voice" id="widget-voice">—</div>
        </div>
      </div>
      <iframe class="discord-frame" id="discord-frame" allowtransparency="true" frameborder="0" sandbox="allow-popups allow-popups-to-escape-sandbox allow-same-origin allow-scripts"></iframe>
      <button class="widget-btn ghost" onclick="refreshWidget()">🔄 Обновить виджет</button>
      <div class="widget-note" id="widget-updated"></div>
    </section>

    <div class="win-box">
      <p style="color: #ccc; font-size: 0.9rem;">Прошел 50 уровней? Вставь скопированный код из финала игры:</p>
      <div class="win-form">
        <input id="win-token" type="text" placeholder="Вставь код из игры сюда">
        <button class="win-btn" onclick="addWinner()">Вписать себя</button>
      </div>
      <div id="win-msg"></div>
    </div>

    <div class="rating-box">
      <h2 style="font-size: 1.3rem; margin-bottom: 12px;">Оцените игру</h2>
      <div id="stars-row"></div>
      <div id="rating-summary">Загрузка рейтинга...</div>
    </div>

    <!-- ===== ДОНАТ ===== -->
    <section class="donate-section">
      <div class="donate-inner">
        <h2 class="donate-title">💛 Поддержать проект</h2>
        <p class="donate-subtitle">
          Игра бесплатна и останется такой. Если хочешь помочь развитию —
          выбери удобную валюту и поддержи автора.
        </p>
        <div class="donate-buttons">
          <a class="donate-btn rub" id="donate-rub-btn" href="#" target="_blank" rel="noopener">
            <span class="cur">RUB ₽</span>
            <span class="label">💳 Поддержать в рублях</span>
          </a>
          <a class="donate-btn usd disabled" id="donate-usd-btn" href="#" aria-disabled="true">
            <span class="cur">USD $</span>
            <span class="label">💵 Скоро…</span>
          </a>
        </div>
        <div class="donate-platform" id="donate-platform">
          🇷🇺 RUB → <b>ЮMoney</b> &nbsp;•&nbsp; 🌍 USD → <b>скоро</b>
        </div>
        <div class="donate-thanks">
          🙏 Спасибо каждому, кто поддерживает проект — вы делаете игру лучше!
        </div>
      </div>
    </section>

    <div class="links">
      <a id="github-link" href="#" target="_blank">📥 GitHub</a>
      <a id="discord-link-2" href="#" target="_blank">💬 Discord</a>
    </div>
  </div>

<script>
  /* ================= НАСТРОЙКИ ================= */
  var DISCORD_GUILD_ID   = '1492593147233046540';
  var DISCORD_INVITE_URL = 'https://discord.gg/6PJGGBtADc';
  var GITHUB_URL         = 'https://github.com/f34342121-hash/GloomHop';

  var DONATE_RUB_URL     = 'https://yoomoney.ru/fundraise/1MBEDLGISH2.261223';
  var DONATE_USD_URL     = ''; // ← появится позже, вставь сюда ссылку

  /* ========================================================= */

  var SUPABASE_URL = 'https://supabase.co';
  var SUPABASE_KEY = 'sb_publishable_2Wlr-Jq4G9xgXsg0clL01g_nRilmrFd';
  var DISCORD_WEBHOOK_URL = 'ВСТАВЬ_WEBHOOK_URL_ИЛИ_ОСТАВЬ_КАК_ЕСТЬ';
  var SECRET_SALT = 'My_Super_Secret_Rage_Salt_998123!@#';
  var WIDGET_CACHE_KEY = 'discord_widget_cache_v1';
  var WIDGET_CACHE_TTL = 5 * 60 * 1000;
  var db = null;

  var demoVotes = new Array(10, 9, 10, 8, 10, 9);
  var demoWinners = new Array(
    { nickname: 'Player', deaths: 10 },
    { nickname: 'HardcoreKing', deaths: 0 },
    { nickname: 'ChairBurner', deaths: 148 }
  );

  /* ================= ПОДПИСЬ / АВАТАРЫ ================= */
  async function generateSignature(nickname, deaths) {
    var rawString = nickname.trim().toLowerCase() + ':' + deaths + ':' + SECRET_SALT;
    var data = new TextEncoder().encode(rawString);
    var hashBuffer = await crypto.subtle.digest('SHA-256', data);
    var hashHex = Array.from(new Uint8Array(hashBuffer)).map(function(b) {
      return b.toString(16).padStart(2, '0');
    }).join('').toUpperCase();
    return hashHex.slice(0, 4) + '-' + hashHex.slice(4, 8);
  }
  function getAvatarForNick(nick) {
    var colors = new Array('#5865F2', '#EB459E', '#ED4245', '#FEE75C', '#57F287', '#FF9800');
    var sum = 0;
    for (var i = 0; i < nick.length; i++) sum += nick.charCodeAt(i);
    var bg = colors[sum % colors.length];
    var letter = (nick.trim().charAt(0) || '?').toUpperCase();
    var svg = '<svg xmlns="http://www.w3.org/2000/svg" width="128" height="128">' +
      '<rect width="128" height="128" fill="' + bg + '"/>' +
      '<text x="50%" y="54%" dominant-baseline="middle" text-anchor="middle" fill="#ffffff" font-family="sans-serif" font-size="64" font-weight="bold">' + letter + '</text>' +
    '</svg>';
    return 'data:image/svg+xml;utf8,' + encodeURIComponent(svg);
  }
  function postCardToDiscord(nick, deaths) {
    if (!DISCORD_WEBHOOK_URL.startsWith('http')) return;
    fetch(DISCORD_WEBHOOK_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        username: 'Аллея Выживших',
        embeds: [{
          title: '🏆 НОВЫЙ ВЫЖИВШИЙ ПРОШЕЛ 50 УРОВНЕЙ!',
          color: deaths === 0 ? 16766720 : 16733986,
          fields: [
            { name: 'Игрок', value: nick, inline: true },
            { name: '💀 Смертей', value: String(deaths), inline: true }
          ],
          timestamp: new Date().toISOString()
        }]
      })
    });
  }

  /* ================= АЛЛЕЯ ================= */
  async function loadWinners() {
    var track = document.getElementById('marquee-track');
    var items = demoWinners;
    if (db) {
      var res = await db.from('winners').select('nickname, deaths').order('deaths', { ascending: true });
      if (!res.error && res.data && res.data.length > 0) items = res.data;
    }
    var loopItems = items.concat(items);
    if (loopItems.length < 6) loopItems = loopItems.concat(loopItems);
    track.innerHTML = '';
    loopItems.forEach(function(w) {
      var card = document.createElement('div');
      var tierClass = w.deaths === 0 ? 'god-tier' : (w.deaths >= 100 ? 'burn-tier' : '');
      var badgeText = w.deaths === 0 ? '👑 БЕЗ СМЕРТЕЙ' : (w.deaths >= 100 ? '🔥 СГОРЕЛ' : '⭐ ВЫЖИЛ');
      var av = getAvatarForNick(w.nickname);
      card.className = 'hero-card ' + tierClass;

      var crown = document.createElement('div');
      crown.className = 'card-crown'; crown.textContent = badgeText;
      card.appendChild(crown);

      var avBox = document.createElement('div');
      avBox.className = 'avatar-box';
      var img = document.createElement('img');
      img.className = 'avatar-img'; img.src = av;
      avBox.appendChild(img); card.appendChild(avBox);

      var nameEl = document.createElement('div');
      nameEl.className = 'hero-name'; nameEl.textContent = w.nickname;
      card.appendChild(nameEl);

      var deathsEl = document.createElement('div');
      deathsEl.className = 'hero-deaths'; deathsEl.textContent = '💀 ' + w.deaths;
      card.appendChild(deathsEl);

      var hintEl = document.createElement('div');
      hintEl.className = 'hero-link-hint'; hintEl.textContent = 'Нажми для ника Discord';
      card.appendChild(hintEl);

      card.onclick = function() { openProfile(w.nickname, w.deaths, av); };
      track.appendChild(card);
    });
  }
  function openProfile(nick, deaths, av) {
    document.getElementById('prof-img').src = av;
    document.getElementById('prof-nick').textContent = nick;
    document.getElementById('prof-stats').textContent = '💀 Смертей: ' + deaths + ' • 50 уровней';
    var actionsEl = document.getElementById('prof-actions');
    actionsEl.innerHTML = '';
    var copyBtn = document.createElement('button');
    copyBtn.className = 'btn-secondary';
    copyBtn.textContent = '📋 Скопировать ник (' + nick + ')';
    copyBtn.onclick = function() { navigator.clipboard.writeText(nick); copyBtn.textContent = '✅ Скопировано!'; };
    actionsEl.appendChild(copyBtn);
    var closeBtn = document.createElement('button');
    closeBtn.className = 'btn-secondary';
    closeBtn.style.background = 'transparent';
    closeBtn.style.color = '#888';
    closeBtn.textContent = 'Закрыть';
    closeBtn.onclick = closeProfile;
    actionsEl.appendChild(closeBtn);
    document.getElementById('profile-modal').classList.add('active');
  }
  function closeProfile() { document.getElementById('profile-modal').classList.remove('active'); }

  async function addWinner() {
    var rawToken = document.getElementById('win-token').value.trim();
    var msg = document.getElementById('win-msg');
    if (rawToken.indexOf(':') === -1 && rawToken.length > 8) {
      try { rawToken = decodeURIComponent(escape(atob(rawToken))); } catch (e) {}
    }
    var parts = rawToken.split(':');
    if (parts.length < 3) {
      msg.style.color = '#ff5722';
      msg.textContent = 'Неверный формат! Скопируй код из игры.';
      return;
    }
    var inputCode = parts.pop().trim().toUpperCase();
    var deaths = parseInt(parts.pop().trim());
    var nick = parts.join(':').trim();
    if (!nick || isNaN(deaths) || deaths < 0) {
      msg.style.color = '#ff5722';
      msg.textContent = 'Код поврежден! Скопируй его заново.';
      return;
    }
    var expectedCode = await generateSignature(nick, deaths);
    if (inputCode !== expectedCode) {
      msg.style.color = '#ff5722';
      msg.textContent = 'Подпись не сходится! Не подделывай код 😈';
      return;
    }
    if (!db) {
      demoWinners.unshift({ nickname: nick, deaths: deaths });
      msg.style.color = '#4caf50';
      msg.textContent = '[Демо] ' + nick + ' добавлен в Аллею!';
      document.getElementById('win-token').value = '';
      postCardToDiscord(nick, deaths);
      loadWinners();
      return;
    }
    var check = await db.from('winners').select('code').eq('code', inputCode);
    if (check.data && check.data.length > 0) {
      msg.style.color = '#ff5722';
      msg.textContent = 'Этот код уже активирован!';
      return;
    }
    await db.from('winners').insert(new Array({ nickname: nick, deaths: deaths, code: inputCode }));
    postCardToDiscord(nick, deaths);
    msg.style.color = '#4caf50';
    msg.textContent = 'Готово! ' + nick + ' теперь в Аллее!';
    document.getElementById('win-token').value = '';
    loadWinners();
  }

  /* ================= РЕЙТИНГ ================= */
  var starsRow = document.getElementById('stars-row');
  var ratingSummary = document.getElementById('rating-summary');
  var userVoted = parseInt(localStorage.getItem('game_voted_score')) || 0;
  var starEls = [];
  function paintStars(count) {
    starEls.forEach(function(el, idx) {
      el.style.color = idx < count ? '#ffb400' : '#3a3a4a';
      el.style.transform = idx < count ? 'scale(1.1)' : 'scale(1)';
    });
  }
  for (var i = 1; i <= 10; i++) {
    (function(val) {
      var s = document.createElement('span');
      s.textContent = '★';
      s.style.transition = 'color 0.15s, transform 0.15s';
      s.onmouseenter = function() { if (!userVoted) paintStars(val); };
      s.onclick = function() { submitVote(val); };
      starEls.push(s);
      starsRow.appendChild(s);
    })(i);
  }
  starsRow.onmouseleave = function() { paintStars(userVoted); };
  if (userVoted) paintStars(userVoted);

  function renderStats(scores) {
    var total = scores.length;
    if (total === 0) { ratingSummary.textContent = 'Пока нет оценок — будь первым!'; return; }
    var sum = scores.reduce(function(a, b) { return a + b; }, 0);
    var avg = (sum / total).toFixed(1);
    var pct = Math.round(((sum / total) / 10) * 100);
    ratingSummary.textContent = 'Рейтинг: ' + pct + '% (' + avg + ' / 10 • Голосов: ' + total + ')' + (userVoted ? ' • Ваша: ' + userVoted : '');
  }
  async function loadStats() {
    if (!db) { renderStats(demoVotes); return; }
    var res = await db.from('ratings').select('score');
    if (!res.error && res.data) renderStats(res.data.map(function(r) { return r.score; }));
  }
  async function submitVote(score) {
    if (userVoted) return;
    userVoted = score;
    localStorage.setItem('game_voted_score', score);
    paintStars(score);
    if (!db) { demoVotes.push(score); renderStats(demoVotes); return; }
    await db.from('ratings').insert(new Array({ score: score }));
    loadStats();
  }

  /* ================= ВИДЖЕТ + КЭШ ================= */
  function widgetConfigured() { return /^\d{5,25}$/.test(String(DISCORD_GUILD_ID).trim()); }
  function readWidgetCache(allowStale) {
    try {
      var raw = localStorage.getItem(WIDGET_CACHE_KEY);
      if (!raw) return null;
      var obj = JSON.parse(raw);
      if (!obj || !obj.data) return null;
      if (!allowStale && (Date.now() - obj.ts) > WIDGET_CACHE_TTL) return null;
      return obj;
    } catch (e) { return null; }
  }
  function writeWidgetCache(data) {
    try { localStorage.setItem(WIDGET_CACHE_KEY, JSON.stringify({ ts: Date.now(), data: data })); } catch (e) {}
  }
  function renderWidget(data, fromCache) {
    var members = data.members || [];
    var online = (typeof data.presence_count === 'number') ? data.presence_count : members.length;
    document.getElementById('widget-online').textContent = online;
    document.getElementById('widget-server-name').textContent = data.name || 'Discord-сервер';

    var avBox = document.getElementById('widget-avatars');
    avBox.innerHTML = '';
    members.slice(0, 14).forEach(function(m) {
      var img = document.createElement('img');
      img.src = m.avatar_url || getAvatarForNick(m.username || '?');
      img.alt = m.username || '';
      img.title = m.username || '';
      img.onerror = function() { this.src = getAvatarForNick(m.username || '?'); };
      avBox.appendChild(img);
    });
    if (members.length > 14) {
      var more = document.createElement('span');
      more.className = 'more';
      more.style.fontSize = '0.75rem'; more.style.color = '#8a8aa0'; more.style.alignSelf = 'center';
      more.textContent = '+' + (members.length - 14);
      avBox.appendChild(more);
    }

    var voiceEl = document.getElementById('widget-voice');
    voiceEl.innerHTML = '';
    var channels = data.channels || [];
    if (channels.length === 0) {
      voiceEl.textContent = 'В голосовых сейчас тихо 🎧';
    } else {
      channels.forEach(function(ch) {
        var row = document.createElement('div');
        row.className = 'row';
        var nm = document.createElement('span');
        nm.className = 'vc-name';
        nm.textContent = '🔊 ' + ch.name + ': ';
        row.appendChild(nm);
        var list = (ch.members || []).map(function(m) { return m.username; }).join(', ');
        row.appendChild(document.createTextNode(list || '—'));
        voiceEl.appendChild(row);
      });
    }

    var upd = document.getElementById('widget-updated');
    if (upd) {
      if (fromCache) {
        var c = readWidgetCache(true);
        var mins = c ? Math.max(0, Math.round((Date.now() - c.ts) / 60000)) : 0;
        upd.textContent = '⚡ Данные из памяти браузера (' + mins + ' мин назад)';
      } else {
        upd.textContent = '✅ Обновлено только что';
      }
    }
  }
  function renderWidgetError() {
    document.getElementById('widget-online').textContent = '—';
    document.getElementById('widget-server-name').textContent = 'Сервер недоступен';
    document.getElementById('widget-voice').innerHTML = '<div class="widget-err">Не удалось получить данные. Проверь, что виджет включён в настройках сервера (Настройки сервера → Виджет).</div>';
  }
  async function loadDiscordWidget(force) {
    if (!widgetConfigured()) {
      document.getElementById('widget-online').textContent = '—';
      document.getElementById('widget-server-name').textContent = 'Укажи DISCORD_GUILD_ID';
      document.getElementById('widget-voice').innerHTML = '<div class="widget-err">Впиши ID сервера в настройках.</div>';
      var fr = document.getElementById('discord-frame'); if (fr) fr.style.display = 'none';
      return;
    }
    if (!force) {
      var cached = readWidgetCache(false);
      if (cached) { renderWidget(cached.data, true); return; }
    }
    try {
      var res = await fetch('https://discord.com/api/guilds/' + String(DISCORD_GUILD_ID).trim() + '/widget.json', { cache: 'no-store' });
      if (!res.ok) throw new Error('HTTP ' + res.status);
      var data = await res.json();
      writeWidgetCache(data);
      renderWidget(data, false);
    } catch (e) {
      var stale = readWidgetCache(true);
      if (stale) renderWidget(stale.data, true);
      else renderWidgetError();
    }
  }
  function refreshWidget() {
    try { localStorage.removeItem(WIDGET_CACHE_KEY); } catch (e) {}
    loadDiscordWidget(true);
  }

  /* ================= ДОНАТ ================= */
  function initDonate() {
    var rubBtn = document.getElementById('donate-rub-btn');
    var usdBtn = document.getElementById('donate-usd-btn');
    var platform = document.getElementById('donate-platform');

    // RUB — активна
    if (DONATE_RUB_URL && /^https?:\/\//i.test(DONATE_RUB_URL)) {
      rubBtn.href = DONATE_RUB_URL;
      rubBtn.classList.remove('disabled');
      rubBtn.removeAttribute('aria-disabled');
    } else {
      rubBtn.classList.add('disabled');
      rubBtn.setAttribute('aria-disabled', 'true');
      rubBtn.removeAttribute('href');
      rubBtn.querySelector('.label').textContent = '💳 Скоро…';
    }

    // USD — активна, если указана ссылка
    if (DONATE_USD_URL && /^https?:\/\//i.test(DONATE_USD_URL)) {
      usdBtn.href = DONATE_USD_URL;
      usdBtn.classList.remove('disabled');
      usdBtn.removeAttribute('aria-disabled');
      usdBtn.querySelector('.label').textContent = '💵 Поддержать в долларах';
    } else {
      usdBtn.classList.add('disabled');
      usdBtn.setAttribute('aria-disabled', 'true');
      usdBtn.removeAttribute('href');
      usdBtn.querySelector('.label').textContent = '💵 Скоро…';
    }

    // Подпись под кнопками
    var rubLabel = (DONATE_RUB_URL && /^https?:\/\//i.test(DONATE_RUB_URL)) ? 'ЮMoney' : 'скоро';
    var usdLabel = (DONATE_USD_URL && /^https?:\/\//i.test(DONATE_USD_URL)) ? 'активна' : 'скоро';
    platform.innerHTML = '🇷🇺 RUB → <b>' + rubLabel + '</b> &nbsp;•&nbsp; 🌍 USD → <b>' + usdLabel + '</b>';
  }

  /* ================= СТАРТ ================= */
  function bindLinks() {
    document.getElementById('github-hero-btn').href = GITHUB_URL;
    document.getElementById('discord-hero-btn').href = DISCORD_INVITE_URL;
    document.getElementById('github-link').href = GITHUB_URL;
    document.getElementById('discord-link-2').href = DISCORD_INVITE_URL;
    if (widgetConfigured()) {
      document.getElementById('discord-frame').src = 'https://discord.com/widget?id=' + String(DISCORD_GUILD_ID).trim() + '&theme=dark';
    } else {
      document.getElementById('discord-frame').style.display = 'none';
    }
  }

  if (SUPABASE_URL.startsWith('http')) {
    var s = document.createElement('script');
    s.src = 'https://' + 'cdn.jsdelivr.net/npm/@supabase/supabase-js@2';
    s.onload = function() {
      db = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
      loadStats(); loadWinners();
    };
    document.head.appendChild(s);
  } else {
    loadStats(); loadWinners();
  }

  bindLinks();
  initDonate();
  loadDiscordWidget(false);
</script>
</body>
</html>
