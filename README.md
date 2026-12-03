<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Wolvesville — ShadowVillage</title>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@600;700;800;900&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; user-select: none; }

  body {
    margin: 0;
    font-family: "Nunito", system-ui, sans-serif;
    background: #87ceeb;
    color: #1e293b;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ==================== MÀN HÌNH CHÍNH (HOME) ==================== */
  .home-screen {
    position: relative;
    width: 100%;
    min-height: 100vh;
    background: linear-gradient(180deg, #7cc7e8 0%, #a8dcf0 65%, #c5e8f5 100%);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }

  .sun-corner {
    position: absolute;
    top: -36px;
    left: -36px;
    width: 130px;
    height: 130px;
    border-radius: 50%;
    background: radial-gradient(circle, #fde047 45%, #facc15 100%);
    box-shadow: 0 0 40px rgba(250, 204, 21, 0.6);
    z-index: 1;
  }

  .cloud {
    position: absolute;
    background: #ffffff;
    border-radius: 999px;
    opacity: 0.92;
    z-index: 1;
    box-shadow: 0 4px 12px rgba(30, 58, 95, 0.08);
  }
  .cloud::before, .cloud::after {
    content: "";
    position: absolute;
    background: #ffffff;
    border-radius: 50%;
  }
  .cloud-1 { width: 130px; height: 36px; top: 52px; left: 26px; }
  .cloud-1::before { width: 52px; height: 52px; top: -22px; left: 18px; }
  .cloud-1::after { width: 42px; height: 42px; top: -16px; left: 58px; }

  .cloud-2 { width: 170px; height: 46px; top: 185px; right: 9%; }
  .cloud-2::before { width: 68px; height: 68px; top: -28px; left: 24px; }
  .cloud-2::after { width: 54px; height: 54px; top: -20px; left: 78px; }

  .snow-dot {
    position: absolute;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.88);
    z-index: 2;
    pointer-events: none;
  }

  .hills-bg {
    position: absolute;
    inset: auto 0 0 0;
    height: 56%;
    z-index: 2;
    pointer-events: none;
  }

  /* Thanh góc trên phải màn hình chính */
  .top-hud {
    position: relative;
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    padding: 14px 18px;
    gap: 10px;
  }

  .hud-buttons {
    display: flex;
    gap: 8px;
    align-items: center;
    flex-wrap: wrap;
  }

  .hud-btn {
    height: 40px;
    min-width: 40px;
    padding: 0 12px;
    border-radius: 8px;
    border: none;
    background: rgba(51, 65, 85, 0.78);
    color: #fff;
    font-family: inherit;
    font-weight: 800;
    font-size: 14px;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    position: relative;
    transition: transform 0.12s ease, background 0.15s ease;
  }
  .hud-btn:hover { background: rgba(30, 41, 59, 0.92); transform: translateY(-1px); }

  .notif-badge {
    position: absolute;
    top: -6px;
    right: -6px;
    width: 20px;
    height: 20px;
    border-radius: 50%;
    background: #ef4444;
    color: #fff;
    font-size: 11px;
    font-weight: 900;
    display: grid;
    place-items: center;
  }

  .profile-card {
    background: rgba(51, 65, 85, 0.78);
    border-radius: 10px;
    padding: 8px 14px;
    display: flex;
    align-items: center;
    gap: 12px;
    color: #fff;
    min-width: 250px;
  }

  .profile-av {
    width: 38px;
    height: 38px;
    border-radius: 50%;
    background: #6d28d9;
    display: grid;
    place-items: center;
    font-size: 18px;
    border: 2px solid rgba(255,255,255,0.25);
  }

  .xp-bar {
    width: 140px;
    height: 10px;
    background: rgba(15, 23, 42, 0.75);
    border-radius: 999px;
    overflow: hidden;
    margin-top: 4px;
    font-size: 9px;
    text-align: center;
    line-height: 10px;
    font-weight: 800;
  }

  .level-star {
    width: 34px;
    height: 34px;
    background: #94a3b8;
    clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%);
    display: grid;
    place-items: center;
    color: #fff;
    font-size: 11px;
    font-weight: 900;
  }

  /* Khu vực giữa & trái màn hình chính */
  .home-main {
    position: relative;
    z-index: 6;
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    padding: 0 36px 0 42px;
    flex: 1;
  }

  .left-menu {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 14px;
    margin-bottom: 120px;
  }

  .wv-logo-wrap {
    background: #fff;
    padding: 10px 22px 12px;
    border-radius: 26px;
    box-shadow: 0 6px 0 rgba(30, 41, 59, 0.25);
    position: relative;
    margin-bottom: 6px;
  }

  .wv-castle {
    text-align: center;
    font-size: 22px;
    line-height: 1;
    margin-bottom: 2px;
    color: #1e293b;
  }

  .wv-logo-text {
    font-size: 34px;
    font-weight: 900;
    letter-spacing: -0.5px;
    color: #1e293b;
    display: flex;
    align-items: center;
    gap: 2px;
  }

  .paw-o {
    color: #ec4899;
    font-size: 26px;
  }

  .btn-play-pink {
    width: 250px;
    height: 62px;
    border-radius: 10px;
    border: 2px solid #fff;
    background:
      repeating-linear-gradient(45deg, rgba(255,255,255,0.09) 0px, rgba(255,255,255,0.09) 10px, transparent 10px, transparent 20px),
      linear-gradient(180deg, #f43f8e 0%, #db2777 100%);
    color: #fff;
    font-family: inherit;
    font-size: 24px;
    font-weight: 900;
    letter-spacing: 1px;
    cursor: pointer;
    box-shadow: 0 6px 0 #9d174d, 0 10px 20px rgba(0,0,0,0.25);
    transition: transform 0.1s ease;
  }
  .btn-play-pink:hover { filter: brightness(1.06); transform: translateY(-2px); }
  .btn-play-pink:active { transform: translateY(3px); box-shadow: 0 2px 0 #9d174d; }

  .btn-menu-white {
    width: 175px;
    height: 46px;
    border-radius: 8px;
    border: none;
    background: #ffffff;
    color: #1e293b;
    font-family: inherit;
    font-size: 16px;
    font-weight: 900;
    cursor: pointer;
    box-shadow: 0 4px 0 #cbd5e1, 0 6px 14px rgba(0,0,0,0.2);
    transition: transform 0.1s ease;
  }
  .btn-menu-white:hover { background: #f8fafc; transform: translateY(-1px); }

  .center-hero {
    position: absolute;
    left: 50%;
    bottom: 0;
    transform: translateX(-50%);
    z-index: 5;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  /* ==================== MODAL SẢNH CHƠI / RƯƠNG ĐỒ / VAI TRÒ ==================== */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.65);
    backdrop-filter: blur(4px);
    z-index: 40;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  .modal-backdrop.open { display: flex; }

  .modal-box {
    width: 100%;
    max-width: 780px;
    max-height: 88vh;
    overflow-y: auto;
    background: #f1f5f9;
    color: #1e293b;
    border-radius: 16px;
    padding: 20px;
    box-shadow: 0 20px 50px rgba(0,0,0,0.4);
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .modal-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 2px solid #e2e8f0;
    padding-bottom: 10px;
  }

  .modal-head h2 { margin: 0; font-size: 20px; font-weight: 900; }

  .btn-close-x {
    width: 34px;
    height: 34px;
    border-radius: 8px;
    border: none;
    background: #e2e8f0;
    color: #1e293b;
    font-weight: 900;
    cursor: pointer;
  }

  input, select {
    padding: 9px 12px;
    border-radius: 8px;
    border: 1.5px solid #cbd5e1;
    background: #fff;
    color: #1e293b;
    font-family: inherit;
    font-weight: 700;
    font-size: 13.5px;
  }

  .btn-ui {
    padding: 9px 15px;
    border-radius: 8px;
    border: none;
    font-family: inherit;
    font-weight: 800;
    font-size: 13.5px;
    cursor: pointer;
  }
  .btn-pink { background: #ec4899; color: #fff; }
  .btn-blue { background: #0284c7; color: #fff; }
  .btn-green { background: #16a34a; color: #fff; }
  .btn-gray { background: #cbd5e1; color: #1e293b; }

  /* ==================== MÀN HÌNH TRONG TRẬN (IN-GAME) ==================== */
  .game-screen {
    display: none;
    width: 100%;
    min-height: 100vh;
    background: #e2e8f0;
    padding: 8px;
    gap: 10px;
    grid-template-columns: 350px 1fr;
  }
  .game-screen.active { display: grid; }

  /* Cột trái: Timer + Role Icons + Chat */
  .left-col {
    background: #f8fafc;
    border-radius: 10px;
    border: 1px solid #cbd5e1;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    height: calc(100vh - 16px);
  }

  .timer-bar {
    background: #ffffff;
    padding: 10px 14px;
    border-bottom: 1px solid #e2e8f0;
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-weight: 900;
    font-size: 15px;
    color: #334155;
  }

  .roles-strip {
    display: grid;
    grid-template-columns: repeat(9, 1fr);
    gap: 4px;
    padding: 8px;
    background: #f1f5f9;
    border-bottom: 1px solid #e2e8f0;
    max-height: 132px;
    overflow-y: auto;
  }

  .role-mini {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    padding: 3px 2px;
    border-radius: 6px;
    background: rgba(255,255,255,0.65);
    cursor: pointer;
  }
  .role-mini:hover { background: #e0f2fe; }
  .role-mini-ico { font-size: 18px; line-height: 1.1; }
  .role-mini-lbl { font-size: 8.5px; font-weight: 800; color: #334155; line-height: 1.1; margin-top: 2px; word-break: break-word; }

  .event-feed {
    flex: 1;
    overflow-y: auto;
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    background: #f8fafc;
  }

  .ev-banner-pink {
    background: #fdf2f8;
    border-left: 4px solid #ec4899;
    padding: 8px 10px;
    border-radius: 6px;
    font-size: 12.5px;
    font-weight: 800;
    color: #be185d;
  }

  .ev-banner-day {
    background: #e2e8f0;
    padding: 8px 10px;
    border-radius: 6px;
    font-size: 12.5px;
    font-weight: 900;
    color: #1e293b;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .chat-msg-item {
    font-size: 12.5px;
    font-weight: 700;
    color: #1e293b;
    background: #fff;
    padding: 6px 9px;
    border-radius: 6px;
    border: 1px solid #e2e8f0;
  }

  .chat-input-bar {
    background: #ffffff;
    border-top: 1px solid #cbd5e1;
    padding: 8px 10px;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .chat-input-bar input {
    flex: 1;
    border: none;
    background: transparent;
    padding: 6px;
    font-size: 13px;
    font-weight: 700;
    outline: none;
  }

  /* Cột phải: Lưới 16 người chơi */
  .right-col {
    position: relative;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-template-rows: repeat(4, 1fr);
    gap: 6px;
    height: calc(100vh - 16px);
  }

  .player-card-wv {
    position: relative;
    border-radius: 6px;
    overflow: hidden;
    background: linear-gradient(180deg, #87ceeb 0%, #a5d8f0 64%, #334155 64%, #1e293b 100%);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-end;
    cursor: pointer;
    border: 2px solid transparent;
    transition: transform 0.1s ease, border-color 0.15s ease;
  }

  .player-card-wv.night-bg {
    background: linear-gradient(180deg, #0f172a 0%, #1e293b 64%, #090d16 64%, #020617 100%);
  }

  .player-card-wv:hover { border-color: #38bdf8; }
  .player-card-wv.selected { border-color: #f59e0b; box-shadow: inset 0 0 0 2px #f59e0b; }
  .player-card-wv.dead { filter: grayscale(0.85); opacity: 0.55; }

  .pine-row {
    position: absolute;
    bottom: 33%;
    left: 0;
    right: 0;
    display: flex;
    justify-content: space-between;
    padding: 0 6px;
    font-size: 11px;
    color: #1e293b;
    opacity: 0.55;
    pointer-events: none;
  }

  .p-top-label {
    position: absolute;
    top: 4px;
    left: 6px;
    font-size: 11.5px;
    font-weight: 900;
    color: #fff;
    text-shadow: 0 1px 3px rgba(0,0,0,0.65);
    z-index: 3;
  }

  .p-top-label.red-name { color: #fca5a5; }

  .p-mini-badge {
    position: absolute;
    bottom: 6px;
    right: 6px;
    width: 24px;
    height: 24px;
    border-radius: 6px;
    background: #f97316;
    color: #fff;
    font-size: 12px;
    display: grid;
    place-items: center;
    box-shadow: 0 2px 6px rgba(0,0,0,0.35);
    z-index: 3;
  }

  /* Mặt trời cười + mây giữa bàn ban ngày */
  .day-sun-overlay {
    position: absolute;
    left: 50%;
    top: 46%;
    transform: translate(-50%, -50%);
    z-index: 15;
    pointer-events: none;
    display: none;
    align-items: center;
    justify-content: center;
  }
  .day-sun-overlay.show { display: flex; }

  .sun-smiley {
    width: 136px;
    height: 136px;
    border-radius: 50%;
    background: radial-gradient(circle, #fde047 55%, #facc15 100%);
    box-shadow: 0 0 35px rgba(250, 204, 21, 0.7);
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }

  .sun-rays {
    position: absolute;
    inset: -20px;
    border-radius: 50%;
    background: repeating-conic-gradient(from 0deg, #facc15 0deg 12deg, transparent 12deg 30deg);
    -webkit-mask: radial-gradient(circle, transparent 62px, #000 63px);
    mask: radial-gradient(circle, transparent 62px, #000 63px);
    z-index: -1;
  }

  @media (max-width: 960px) {
    .game-screen.active { grid-template-columns: 1fr; height: auto; }
    .left-col, .right-col { height: auto; min-height: 420px; }
    .right-col { grid-template-columns: repeat(2, 1fr); grid-template-rows: auto; }
    .home-main { flex-direction: column; align-items: center; padding: 16px; }
    .left-menu { margin-bottom: 24px; align-items: center; }
    .center-hero { position: relative; left: auto; transform: none; }
  }
</style>
</head>
<body>

<!-- ==================== MÀN HÌNH CHÍNH ==================== -->
<section class="home-screen" id="homeScreen">
  <div class="sun-corner"></div>
  <div class="cloud cloud-1"></div>
  <div class="cloud cloud-2"></div>

  <!-- Tuyết rơi nhẹ -->
  <div class="snow-dot" style="top:14%;left:22%;"></div>
  <div class="snow-dot" style="top:19%;left:41%;"></div>
  <div class="snow-dot" style="top:12%;left:63%;"></div>
  <div class="snow-dot" style="top:34%;left:32%;"></div>
  <div class="snow-dot" style="top:28%;left:76%;"></div>
  <div class="snow-dot" style="top:46%;left:56%;"></div>
  <div class="snow-dot" style="top:42%;left:86%;"></div>

  <!-- Đồi thông + ngôi làng góc phải -->
  <svg class="hills-bg" viewBox="0 0 1440 420" preserveAspectRatio="none">
    <path d="M0,190 Q360,110 740,210 T1440,170 L1440,420 L0,420 Z" fill="#334155"/>
    <path d="M0,250 Q480,190 920,275 T1440,230 L1440,420 L0,420 Z" fill="#1e293b"/>
    <!-- Cây thông bên trái -->
    <polygon points="48,110 24,165 68,165" fill="#1e293b"/>
    <polygon points="96,85 68,155 124,155" fill="#1e293b"/>
    <polygon points="145,115 122,170 168,170" fill="#1e293b"/>
    <!-- Ngôi làng góc phải -->
    <g fill="#475569">
      <rect x="1080" y="185" width="48" height="65" rx="3"/>
      <polygon points="1074,185 1104,155 1134,185"/>
      <rect x="1142" y="160" width="56" height="90" rx="3"/>
      <polygon points="1136,160 1170,122 1204,160"/>
      <rect x="1215" y="192" width="52" height="58" rx="3"/>
      <polygon points="1208,192 1241,162 1274,192"/>
      <rect x="1285" y="175" width="60" height="75" rx="3"/>
      <polygon points="1278,175 1315,142 1352,175"/>
    </g>
    <!-- Cửa sổ sáng đèn -->
    <g fill="#e2e8f0" opacity="0.85">
      <rect x="1090" y="198" width="8" height="10"/>
      <rect x="1106" y="198" width="8" height="10"/>
      <rect x="1154" y="176" width="9" height="12"/>
      <rect x="1174" y="176" width="9" height="12"/>
      <rect x="1154" y="200" width="9" height="12"/>
      <rect x="1298" y="190" width="9" height="11"/>
      <rect x="1318" y="190" width="9" height="11"/>
    </g>
  </svg>

  <!-- Góc trên phải -->
  <div class="top-hud">
    <div class="hud-buttons">
      <button class="hud-btn" onclick="openModal('modalLobby')">🔔<span class="notif-badge">1</span></button>
      <button class="hud-btn">0 🪙 &nbsp; 0 💎</button>
      <button class="hud-btn" onclick="toggleFullScreen()">⛶</button>
      <button class="hud-btn" onclick="openModal('modalLobby')">⚙️</button>
      <button class="hud-btn" onclick="openModal('modalRoles')">?</button>
    </div>
    <div class="profile-card" onclick="openModal('modalLobby')" style="cursor:pointer;">
      <div class="profile-av">🐾</div>
      <div>
        <div style="font-size:14px;font-weight:900;" id="hudNick">khoanek02</div>
        <div class="xp-bar"><div style="width:12%;height:100%;background:#e2e8f0;color:#0f172a;">0/200</div></div>
      </div>
      <div class="level-star">1</div>
    </div>
  </div>

  <!-- Nội dung chính -->
  <div class="home-main">
    <div class="left-menu">
      <div class="wv-logo-wrap">
        <div class="wv-castle">🏰</div>
        <div class="wv-logo-text">W<span class="paw-o">🐾</span>lvesville</div>
      </div>
      <button class="btn-play-pink" onclick="openModal('modalLobby')">CHƠI</button>
      <button class="btn-menu-white" onclick="openModal('modalWardrobe')">RƯƠNG ĐỒ</button>
      <button class="btn-menu-white" onclick="openModal('modalRoles')">VAI TRÒ</button>
    </div>

    <div class="center-hero" id="homeCharacterStage"></div>
  </div>
</section>

<!-- ==================== MÀN HÌNH TRONG TRẬN ==================== -->
<section class="game-screen" id="gameScreen">
  <div class="left-col">
    <div class="timer-bar">
      <button class="btn-ui btn-gray" style="padding:4px 9px;" onclick="backToHome()">✕</button>
      <span id="gameTimerLabel">Đang thảo luận 58s</span>
      <div style="display:flex;gap:4px;">
        <button class="btn-ui btn-gray" style="padding:4px 8px;" id="btnHostStep" onclick="hostNextPhase()">⏭</button>
        <button class="btn-ui btn-gray" style="padding:4px 8px;" onclick="openModal('modalRoles')">?</button>
      </div>
    </div>

    <div class="roles-strip" id="inGameRolesStrip"></div>

    <div class="event-feed" id="gameFeed"></div>

    <div class="chat-input-bar">
      <button class="btn-ui btn-gray" style="padding:5px 8px;" id="btnVoiceMic" onclick="toggleVoiceMic()">🎙️</button>
      <input id="inGameChatInput" type="text" placeholder="Nhập tin nhắn của bạn" onkeydown="if(event.key==='Enter')sendInGameChat()" />
      <button class="btn-ui btn-gray" style="padding:5px 10px;" onclick="sendInGameChat()">➤</button>
    </div>
  </div>

  <div class="right-col" id="players16Grid">
    <div class="day-sun-overlay" id="daySunOverlay">
      <div class="sun-smiley">
        <div class="sun-rays"></div>
        <div style="font-size:22px;letter-spacing:14px;margin-left:12px;">• •</div>
        <div style="width:26px;height:14px;background:#ef4444;border-radius:0 0 20px 20px;margin-top:6px;"></div>
      </div>
    </div>
  </div>
</section>

<!-- ==================== MODAL SẢNH CHƠI ONLINE ==================== -->
<div class="modal-backdrop" id="modalLobby">
  <div class="modal-box">
    <div class="modal-head">
      <h2>Sảnh Chơi Online & Bot AI</h2>
      <button class="btn-close-x" onclick="closeModal('modalLobby')">✕</button>
    </div>

    <div style="display:flex;flex-wrap:wrap;gap:8px;align-items:center;">
      <input id="inpNick" type="text" maxlength="16" placeholder="Tên hiển thị" value="khoanek02" oninput="syncHudNick()" />
      <input id="inpRoom" type="text" maxlength="12" placeholder="Mã phòng" value="PHONG1" />
      <button class="btn-ui btn-pink" onclick="hostRoom()">Tạo phòng Online</button>
      <button class="btn-ui btn-blue" onclick="joinRoom()">Vào phòng bạn bè</button>
      <button class="btn-ui btn-gray" onclick="addBotPlayer()">+ Thêm Bot AI</button>
      <button class="btn-ui btn-green" id="btnStartMatch" onclick="startMatch()">Bắt đầu trận</button>
    </div>

    <div id="lobbyMsg" style="font-size:13px;font-weight:800;color:#0369a1;background:#e0f2fe;padding:8px 12px;border-radius:8px;">
      Tạo phòng và gửi mã phòng cho bạn bè mở cùng link web để vào chơi chung, hoặc bấm "+ Thêm Bot AI" để lấp đầy chỗ trống.
    </div>

    <div id="lobbySeatsPreview" style="display:grid;grid-template-columns:repeat(4,1fr);gap:8px;"></div>
  </div>
</div>

<!-- ==================== MODAL RƯƠNG ĐỒ ==================== -->
<div class="modal-backdrop" id="modalWardrobe">
  <div class="modal-box">
    <div class="modal-head">
      <h2>Rương Đồ Nhân Vật</h2>
      <button class="btn-close-x" onclick="closeModal('modalWardrobe')">✕</button>
    </div>
    <div style="display:flex;gap:20px;align-items:center;flex-wrap:wrap;">
      <div id="wardrobePreviewBox" style="background:#87ceeb;padding:12px 20px;border-radius:12px;"></div>
      <div style="display:flex;flex-direction:column;gap:10px;flex:1;">
        <label style="font-weight:800;">Mũ / Trang sức đầu:
          <select id="selHat" onchange="renderAllAvatars()" style="width:100%;margin-top:4px;">
            <option value="none">Không đội mũ</option>
            <option value="witch">Mũ phù thủy nhọn</option>
            <option value="tophat">Mũ phớt xanh lá</option>
            <option value="halo">Vòng hào quang</option>
            <option value="crown">Vương miện vàng</option>
          </select>
        </label>
        <label style="font-weight:800;">Màu áo:
          <select id="selShirt" onchange="renderAllAvatars()" style="width:100%;margin-top:4px;">
            <option value="orange">Áo vàng cam viền đỏ</option>
            <option value="green">Áo xanh rêu sọc</option>
            <option value="blue">Áo xanh dương</option>
            <option value="purple">Áo tím huyền bí</option>
          </select>
        </label>
        <label style="font-weight:800;">Biểu cảm / Da:
          <select id="selSkin" onchange="renderAllAvatars()" style="width:100%;margin-top:4px;">
            <option value="#eab086">Da sáng ấm</option>
            <option value="#d99b6c">Da ngăm</option>
            <option value="#3b261d">Da sẫm</option>
            <option value="#f3a65f">Bí ngô cam</option>
          </select>
        </label>
      </div>
    </div>
  </div>
</div>

<!-- ==================== MODAL VAI TRÒ ==================== -->
<div class="modal-backdrop" id="modalRoles">
  <div class="modal-box">
    <div class="modal-head">
      <h2>Danh Sách Vai Trò</h2>
      <button class="btn-close-x" onclick="closeModal('modalRoles')">✕</button>
    </div>
    <div id="roleBookGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:8px;"></div>
  </div>
</div>

<script>
  const ROLES = [
    { ico: "🛡️", name: "Bảo Vệ", team: "village", desc: "Bảo vệ 1 người vào ban đêm." },
    { ico: "⛓️", name: "Quản Ngục", team: "village", desc: "Giam 1 người chơi vào ban đêm." },
    { ico: "📜", name: "Mục Sư", team: "village", desc: "Dẫn dắt phe Làng và phán đoán." },
    { ico: "🔍", name: "Nhà Phân Tích", team: "village", desc: "Điều tra manh mối vào ban ngày." },
    { ico: "🔮", name: "Người Cầu...", team: "village", desc: "Tiên tri soi phe hoặc vai trò." },
    { ico: "👻", name: "Kẻ Gắn Hồn", team: "village", desc: "Theo dõi linh hồn người đã mất." },
    { ico: "🤠", name: "Thị Trưởng", team: "village", desc: "Phiếu biểu quyết có trọng số cao." },
    { ico: "🧙", name: "Phù Thủy", team: "village", desc: "Sở hữu bình thuốc cứu/độc." },
    { ico: "🏹", name: "Thợ Săn Quái Thú", team: "village", desc: "Săn lùng mối đe dọa về đêm." },
    { ico: "🐺", name: "Bắn Sói", team: "wolf", desc: "Ma Sói cắn mục tiêu mỗi đêm." },
    { ico: "🧙‍♂️", name: "Sói Pháp Sư", team: "wolf", desc: "Ma Sói dùng phép hỗ trợ bầy Sói." },
    { ico: "👑", name: "Sói Đầu Đàn", team: "wolf", desc: "Thủ lĩnh bầy Ma Sói." },
    { ico: "🌕", name: "Sói Tiên Tri", team: "wolf", desc: "Ma Sói có thể soi vai trò." },
    { ico: "☠️", name: "Sói Độc Tố", team: "wolf", desc: "Ma Sói gây độc nguy hiểm." },
    { ico: "🎯", name: "Thợ Săn Người", team: "solo", desc: "Săn mục tiêu riêng để giành thắng." },
    { ico: "💾", name: "Tin Tặc", team: "solo", desc: "Vai trò độc lập đầy biến số." },
    { ico: "🤡", name: "Thằng Ngố", team: "solo", desc: "Thắng nếu bị treo cổ ban ngày." }
  ];

  const MY_UID = "u_" + Math.random().toString(36).slice(2, 8);
  const PREFIX = "wv_clone_2026_";

  let peer = null;
  let hostConn = null;
  let guestConns = [];
  let isHost = true;
  let roomName = "PHONG1";
  let lobbyMembers = [];
  let matchState = null;
  let selectedPlayerId = null;
  let countdownSec = 58;
  let timerInterval = null;
  let micStream = null;
  let micOn = false;

  function getOutfit() {
    return {
      hat: document.getElementById("selHat").value,
      shirt: document.getElementById("selShirt").value,
      skin: document.getElementById("selSkin").value
    };
  }

  /* Nhân vật 2D chính diện giống ảnh */
  function buildCharacterSvg(outfit, scale = 1) {
    const skin = outfit.skin || "#eab086";
    const shirtColors = {
      orange: { main: "#f97316", trim: "#b91c1c" },
      green: { main: "#16a34a", trim: "#15803d" },
      blue: { main: "#0284c7", trim: "#0369a1" },
      purple: { main: "#7e22ce", trim: "#581c87" }
    }[outfit.shirt || "orange"];

    let hatSvg = "";
    if (outfit.hat === "witch") {
      hatSvg = `<polygon points="52,44 100,-12 148,44" fill="#1e293b"/><rect x="40" y="40" width="120" height="10" rx="5" fill="#0f172a"/>`;
    } else if (outfit.hat === "tophat") {
      hatSvg = `<rect x="64" y="4" width="72" height="38" rx="4" fill="#15803d"/><rect x="46" y="40" width="108" height="9" rx="4" fill="#166534"/>`;
    } else if (outfit.hat === "halo") {
      hatSvg = `<ellipse cx="100" cy="24" rx="34" ry="8" fill="none" stroke="#facc15" stroke-width="5"/>`;
    } else if (outfit.hat === "crown") {
      hatSvg = `<polygon points="62,42 70,14 90,30 100,10 110,30 130,14 138,42" fill="#facc15"/>`;
    }

    const w = Math.round(130 * scale);
    const h = Math.round(150 * scale);

    return `<svg width="${w}" height="${h}" viewBox="0 0 200 230">
      <!-- Áo -->
      <path d="M36,230 C38,176 66,158 100,158 C134,158 162,176 164,230 Z" fill="${shirtColors.main}"/>
      <path d="M76,159 C82,182 118,182 124,159" fill="none" stroke="${shirtColors.trim}" stroke-width="8"/>
      <!-- Cổ & Tai -->
      <rect x="86" y="136" width="28" height="28" rx="8" fill="${skin}"/>
      <ellipse cx="56" cy="104" rx="10" ry="16" fill="${skin}"/>
      <ellipse cx="144" cy="104" rx="10" ry="16" fill="${skin}"/>
      <!-- Đầu -->
      <rect x="60" y="46" width="80" height="96" rx="38" fill="${skin}"/>
      <!-- Tóc nâu -->
      <path d="M58,86 C56,42 82,26 106,28 C132,30 146,50 142,86 C132,68 118,62 102,66 C86,70 70,74 58,86 Z" fill="#6b271a"/>
      <!-- Mắt to + lông mày -->
      <ellipse cx="81" cy="96" rx="11" ry="12" fill="#ffffff"/>
      <ellipse cx="119" cy="96" rx="11" ry="12" fill="#ffffff"/>
      <circle cx="82" cy="97" r="6" fill="#3b1d14"/>
      <circle cx="118" cy="97" r="6" fill="#3b1d14"/>
      <circle cx="84" cy="94" r="2.2" fill="#ffffff"/>
      <circle cx="120" cy="94" r="2.2" fill="#ffffff"/>
      <path d="M68,81 Q81,74 92,82" fill="none" stroke="#4a1911" stroke-width="4" stroke-linecap="round"/>
      <path d="M108,82 Q119,74 132,81" fill="none" stroke="#4a1911" stroke-width="4" stroke-linecap="round"/>
      <!-- Mũi & Miệng -->
      <path d="M98,101 L95,112 L102,113" fill="none" stroke="#9a5b3c" stroke-width="2.5" stroke-linecap="round"/>
      <path d="M88,123 Q100,129 112,123" fill="none" stroke="#8a4b32" stroke-width="3" stroke-linecap="round"/>
      ${hatSvg}
    </svg>`;
  }

  function renderAllAvatars() {
    const o = getOutfit();
    document.getElementById("homeCharacterStage").innerHTML = buildCharacterSvg(o, 1.85);
    document.getElementById("wardrobePreviewBox").innerHTML = buildCharacterSvg(o, 1.15);
    if (matchState) renderPlayersGrid();
  }

  function syncHudNick() {
    document.getElementById("hudNick").textContent = document.getElementById("inpNick").value.trim() || "khoanek02";
  }

  function openModal(id) { document.getElementById(id).classList.add("open"); }
  function closeModal(id) { document.getElementById(id).classList.remove("open"); }

  function toggleFullScreen() {
    if (!document.fullscreenElement) document.documentElement.requestFullscreen?.().catch(() => {});
    else document.exitFullscreen?.().catch(() => {});
  }

  function initRolesUi() {
    document.getElementById("roleBookGrid").innerHTML = ROLES.map(r => `
      <div style="background:#fff;padding:10px;border-radius:10px;border:1px solid #cbd5e1;">
        <div style="font-size:20px;">${r.ico} <strong>${r.name}</strong></div>
        <div style="font-size:12px;color:#475569;margin-top:4px;">${r.desc}</div>
      </div>
    `).join("");

    document.getElementById("inGameRolesStrip").innerHTML = ROLES.map(r => `
      <div class="role-mini" onclick="openModal('modalRoles')" title="${r.name}: ${r.desc}">
        <span class="role-mini-ico">${r.ico}</span>
        <span class="role-mini-lbl">${r.name}</span>
      </div>
    `).join("");
  }

  function initLobbyMembers() {
    lobbyMembers = [{
      uid: MY_UID,
      name: document.getElementById("inpNick").value.trim() || "khoanek02",
      outfit: getOutfit(),
      isBot: false
    }];
    renderLobbyPreview();
  }

  function renderLobbyPreview() {
    const box = document.getElementById("lobbySeatsPreview");
    const slots = Array.from({ length: 16 }, (_, i) => lobbyMembers[i] || null);
    box.innerHTML = slots.map((m, idx) => `
      <div style="background:#fff;border:1px solid #cbd5e1;border-radius:8px;padding:6px;text-align:center;font-size:12px;font-weight:800;">
        <div>#${idx + 1} ${m ? m.name : "Trống"}</div>
        <div style="color:${m ? (m.isBot ? "#64748b" : "#0284c7") : "#94a3b8"};font-size:11px;">
          ${m ? (m.isBot ? "Bot AI" : "Người thật") : "Ghế trống"}
        </div>
      </div>
    `).join("");
  }

  function addBotPlayer() {
    if (!isHost || lobbyMembers.length >= 16) return;
    const sampleNames = ["BacDa305", "bulonthue1998", "NAFeedback", "bunca", "hachu", "xShino", "sage90", "ToanVanAnh", "dearJi", "xKillua", "aeltz", "Jun000"];
    const idx = lobbyMembers.length;
    lobbyMembers.push({
      uid: "bot_" + idx,
      name: sampleNames[(idx - 1) % sampleNames.length],
      outfit: { hat: idx % 3 === 0 ? "witch" : "none", shirt: ["orange","green","blue","purple"][idx % 4], skin: idx % 4 === 1 ? "#3b261d" : "#eab086" },
      isBot: true
    });
    renderLobbyPreview();
  }

  function hostRoom() {
    if (typeof Peer === "undefined") return alert("Cần kết nối mạng để dùng PeerJS.");
    if (peer) peer.destroy();
    roomName = (document.getElementById("inpRoom").value.trim() || "PHONG1").toUpperCase();
    isHost = true;
    peer = new Peer(PREFIX + roomName);
    peer.on("open", () => {
      document.getElementById("lobbyMsg").textContent = "Đã mở phòng " + roomName + ". Gửi mã phòng này cho bạn bè cùng vào!";
      initLobbyMembers();
    });
    peer.on("connection", (conn) => {
      guestConns.push(conn);
      conn.on("data", (msg) => {
        if (msg.type === "JOIN") {
          conn.uid = msg.member.uid;
          if (!lobbyMembers.some(x => x.uid === msg.member.uid) && lobbyMembers.length < 16) {
            lobbyMembers.push({ ...msg.member, isBot: false });
          }
          renderLobbyPreview();
          guestConns.forEach(c => c.open && c.send({ type: "LOBBY", members: lobbyMembers }));
        } else if (msg.type === "CHAT" && matchState) {
          matchState.feed.push({ kind: "chat", text: `${msg.sender}: ${msg.text}` });
          syncMatchToGuests();
          renderMatch();
        }
      });
    });
  }

  function joinRoom() {
    if (typeof Peer === "undefined") return alert("Cần kết nối mạng để dùng PeerJS.");
    if (peer) peer.destroy();
    roomName = (document.getElementById("inpRoom").value.trim() || "PHONG1").toUpperCase();
    isHost = false;
    peer = new Peer();
    peer.on("open", () => {
      hostConn = peer.connect(PREFIX + roomName, { reliable: true });
      hostConn.on("open", () => {
        document.getElementById("lobbyMsg").textContent = "Đã vào phòng " + roomName + "! Đang chờ chủ phòng bắt đầu...";
        hostConn.send({
          type: "JOIN",
          member: { uid: MY_UID, name: document.getElementById("inpNick").value.trim() || "Bạn bè", outfit: getOutfit() }
        });
      });
      hostConn.on("data", (msg) => {
        if (msg.type === "LOBBY") {
          lobbyMembers = msg.members;
          renderLobbyPreview();
        } else if (msg.type === "MATCH") {
          matchState = msg.state;
          enterGameScreen();
        }
      });
    });
  }

  function startMatch() {
    if (!isHost) return;
    if (lobbyMembers.length < 2) addBotPlayer();
    const list = lobbyMembers.slice(0, 16).map((m, i) => ({
      ...m,
      num: i + 1,
      role: ROLES[i % ROLES.length],
      alive: true,
      isRedName: i === 3
    }));

    matchState = {
      day: 1,
      phase: "DAY", // DAY | NIGHT
      players: list,
      feed: [
        { kind: "pink", text: `Người chơi ${list[0].name} đã tham gia phòng!` },
        { kind: "day", text: "Ngày 1 bắt đầu. Hãy sẵn sàng để thảo luận!" }
      ]
    };

    closeModal("modalLobby");
    enterGameScreen();
    syncMatchToGuests();
  }

  function syncMatchToGuests() {
    guestConns.forEach(c => c.open && c.send({ type: "MATCH", state: matchState }));
  }

  function enterGameScreen() {
    document.getElementById("homeScreen").style.display = "none";
    document.getElementById("gameScreen").classList.add("active");
    document.getElementById("btnHostStep").style.display = isHost ? "inline-block" : "none";
    startCountdown();
    renderMatch();
  }

  function backToHome() {
    clearInterval(timerInterval);
    document.getElementById("gameScreen").classList.remove("active");
    document.getElementById("homeScreen").style.display = "flex";
  }

  function startCountdown() {
    clearInterval(timerInterval);
    countdownSec = 58;
    timerInterval = setInterval(() => {
      countdownSec--;
      if (countdownSec <= 0) {
        countdownSec = 58;
        if (isHost && matchState) hostNextPhase();
      }
      updateTimerText();
    }, 1000);
    updateTimerText();
  }

  function updateTimerText() {
    if (!matchState) return;
    const prefix = matchState.phase === "DAY" ? "Đang thảo luận" : `Đêm ${matchState.day}`;
    document.getElementById("gameTimerLabel").textContent = `${prefix} ${countdownSec}s`;
  }

  function hostNextPhase() {
    if (!isHost || !matchState) return;
    if (matchState.phase === "DAY") {
      matchState.phase = "NIGHT";
      matchState.feed.push({ kind: "pink", text: `Đêm ${matchState.day} bắt đầu. Các vai trò thực hiện hành động.` });
    } else {
      matchState.day++;
      matchState.phase = "DAY";
      matchState.feed.push({ kind: "day", text: `Ngày ${matchState.day} bắt đầu. Hãy sẵn sàng để thảo luận!` });
    }
    countdownSec = 58;
    syncMatchToGuests();
    renderMatch();
  }

  function renderMatch() {
    if (!matchState) return;
    updateTimerText();
    const isDay = matchState.phase === "DAY";
    document.getElementById("daySunOverlay").classList.toggle("show", isDay);

    const feedEl = document.getElementById("gameFeed");
    feedEl.innerHTML = matchState.feed.map(item => {
      if (item.kind === "pink") return `<div class="ev-banner-pink">${escapeHtml(item.text)}</div>`;
      if (item.kind === "day") return `<div class="ev-banner-day"><span>${escapeHtml(item.text)}</span><span>☀️</span></div>`;
      return `<div class="chat-msg-item">${escapeHtml(item.text)}</div>`;
    }).join("");
    feedEl.scrollTop = feedEl.scrollHeight;

    renderPlayersGrid();
  }

  function renderPlayersGrid() {
    const grid = document.getElementById("players16Grid");
    const sunNode = document.getElementById("daySunOverlay");
    const isNight = matchState.phase === "NIGHT";

    const cardsHtml = matchState.players.map(p => `
      <div class="player-card-wv ${isNight ? "night-bg" : ""} ${p.alive ? "" : "dead"} ${selectedPlayerId === p.uid ? "selected" : ""}"
           onclick="selectCard('${p.uid}')">
        <span class="p-top-label ${p.isRedName ? "red-name" : ""}">${p.num} ${escapeHtml(p.name)}</span>
        <div class="pine-row"><span>🌲</span><span>🌲</span><span>🌲</span><span>🌲</span></div>
        <div style="z-index:2;margin-bottom:-4px;">${buildCharacterSvg(p.outfit, 0.72)}</div>
        <span class="p-mini-badge">${p.role.ico}</span>
      </div>
    `).join("");

    grid.innerHTML = cardsHtml;
    grid.appendChild(sunNode);
  }

  function selectCard(uid) {
    selectedPlayerId = uid;
    renderPlayersGrid();
  }

  function sendInGameChat() {
    const inp = document.getElementById("inGameChatInput");
    const txt = inp.value.trim();
    if (!txt || !matchState) return;
    inp.value = "";
    const sender = document.getElementById("inpNick").value.trim() || "khoanek02";
    if (isHost) {
      matchState.feed.push({ kind: "chat", text: `${sender}: ${txt}` });
      syncMatchToGuests();
      renderMatch();
    } else if (hostConn && hostConn.open) {
      hostConn.send({ type: "CHAT", sender, text: txt });
    }
  }

  async function toggleVoiceMic() {
    if (!micOn) {
      try {
        micStream = await navigator.mediaDevices.getUserMedia({ audio: true });
        micOn = true;
        document.getElementById("btnVoiceMic").textContent = "🔊";
      } catch {
        alert("Hãy cấp quyền micro trên trình duyệt để bật thoại.");
      }
    } else {
      micStream?.getTracks().forEach(t => t.stop());
      micOn = false;
      document.getElementById("btnVoiceMic").textContent = "🎙️";
    }
  }

  function escapeHtml(s) {
    return String(s).replace(/[&<>"']/g, m => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m]));
  }

  initRolesUi();
  initLobbyMembers();
  renderAllAvatars();
</script>
</body>
</html>
