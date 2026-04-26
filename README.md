# arap-a
<!DOCTYPE html>
<html lang="tr" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>عربي — Arapça Öğren</title>
  <link rel="stylesheet" href="css/style.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@300;400;600;700&family=Syne:wght@400;600;800&display=swap" rel="stylesheet" />
</head>
<body>
  <!-- Background geometry -->
  <div class="bg-pattern"></div>
  <div class="glow glow-1"></div>
  <div class="glow glow-2"></div>

  <!-- NAV -->
  <nav class="navbar">
    <div class="nav-logo">
      <span class="arabic-logo">عربي</span>
      <span class="nav-title">ArapçaÖğren</span>
    </div>
    <div class="nav-tabs">
      <button class="nav-tab active" data-page="home">Ana Sayfa</button>
      <button class="nav-tab" data-page="lessons">Dersler</button>
      <button class="nav-tab" data-page="game">🎮 Oyun</button>
      <button class="nav-tab" data-page="chat">💬 Pratik</button>
    </div>
    <div class="nav-xp">
      <span class="xp-icon">⭐</span>
      <span id="xp-count">0 XP</span>
    </div>
  </nav>

  <!-- PAGES -->
  <main id="app">

    <!-- HOME PAGE -->
    <div id="page-home" class="page active">
      <section class="hero">
        <div class="hero-text">
          <div class="hero-badge">Temel Seviye • A1</div>
          <h1>Arapça<br/><span class="gold">öğrenmek</span><br/>hiç bu kadar<br/>eğlenceli<br/>olmamıştı</h1>
          <p class="hero-sub">Oyunlar, diyaloglar ve yapay zeka destekli pratikle Arapçayı günlük hayatında kullan.</p>
          <div class="hero-btns">
            <button class="btn-primary" onclick="goPage('lessons')">Başla →</button>
            <button class="btn-ghost" onclick="goPage('game')">🎮 Oyna</button>
          </div>
        </div>
        <div class="hero-card">
          <div class="flip-card" id="hero-flip">
            <div class="flip-front">
              <span class="arabic-big">مرحباً</span>
              <span class="card-hint">Tıkla →</span>
            </div>
            <div class="flip-back">
              <span class="translation">Merhaba</span>
              <span class="pronunciation">/ marhaban /</span>
            </div>
          </div>
          <div class="card-label">Günün kelimesi</div>
        </div>
      </section>

      <section class="stats-bar">
        <div class="stat"><span class="stat-num" id="stat-streak">0</span><span class="stat-label">Gün serisi</span></div>
        <div class="stat"><span class="stat-num" id="stat-words">0</span><span class="stat-label">Kelime öğrendim</span></div>
        <div class="stat"><span class="stat-num" id="stat-dialogs">0</span><span class="stat-label">Diyalog tamamlandı</span></div>
      </section>

      <section class="modules">
        <h2>Modüller</h2>
        <div class="module-grid">
          <div class="module-card" onclick="goPage('lessons')">
            <div class="module-icon">📖</div>
            <h3>Kelimeler & Dersler</h3>
            <p>Selamlama, sayılar, renkler ve temel ifadeler</p>
            <div class="module-progress"><div class="progress-fill" style="width:0%"></div></div>
          </div>
          <div class="module-card" onclick="goPage('game')">
            <div class="module-icon">🎯</div>
            <h3>Eşleştirme Oyunu</h3>
            <p>Arapça kelimeleri Türkçe anlamlarıyla eşleştir</p>
            <div class="module-progress"><div class="progress-fill" style="width:0%"></div></div>
          </div>
          <div class="module-card" onclick="goPage('chat')">
            <div class="module-icon">🤖</div>
            <h3>AI Sohbet Pratiği</h3>
            <p>Yapay zeka ile temel diyalog pratiği yap</p>
            <div class="module-progress"><div class="progress-fill" style="width:0%"></div></div>
          </div>
        </div>
      </section>
    </div>

    <!-- LESSONS PAGE -->
    <div id="page-lessons" class="page">
      <div class="page-header">
        <h2>📖 Dersler</h2>
        <p>Temel Arapça kelimeler ve ifadeler</p>
      </div>
      <div class="lesson-tabs">
        <button class="ltab active" data-cat="greetings">Selamlaşma</button>
        <button class="ltab" data-cat="numbers">Sayılar</button>
        <button class="ltab" data-cat="colors">Renkler</button>
        <button class="ltab" data-cat="phrases">İfadeler</button>
        <button class="ltab" data-cat="family">Aile</button>
      </div>
      <div id="lesson-content" class="lesson-grid"></div>
    </div>

    <!-- GAME PAGE -->
    <div id="page-game" class="page">
      <div class="page-header">
        <h2>🎮 Eşleştirme Oyunu</h2>
        <p>Arapça kelimeleri doğru anlamlarıyla eşleştir</p>
      </div>
      <div class="game-meta">
        <div class="game-score">Puan: <span id="game-score">0</span></div>
        <div class="game-timer">⏱ <span id="game-timer">60</span>s</div>
        <div class="game-combo">Kombo: <span id="game-combo">x1</span></div>
      </div>
      <div id="game-board" class="game-board"></div>
      <div id="game-result" class="game-result hidden">
        <h3 id="result-title">🎉 Tebrikler!</h3>
        <p id="result-msg"></p>
        <button class="btn-primary" id="restart-btn">Tekrar Oyna</button>
      </div>
    </div>

    <!-- CHAT PAGE -->
    <div id="page-chat" class="page">
      <div class="page-header">
        <h2>💬 AI Pratik</h2>
        <p>Yapay zeka öğretmeninle Arapça pratik yap</p>
      </div>
      <div class="chat-scenarios">
        <span class="scenario-label">Senaryo seç:</span>
        <button class="scenario-btn active" data-scene="intro">Tanışma</button>
        <button class="scenario-btn" data-scene="cafe">Kafede</button>
        <button class="scenario-btn" data-scene="market">Çarşıda</button>
        <button class="scenario-btn" data-scene="directions">Yol Sorma</button>
      </div>
      <div class="chat-container">
        <div id="chat-messages" class="chat-messages"></div>
        <div class="chat-suggestions" id="chat-suggestions"></div>
        <div class="chat-input-area">
          <input type="text" id="chat-input" placeholder="Bir şey yaz... (Türkçe veya Arapça)" />
          <button id="chat-send" class="btn-primary">Gönder</button>
        </div>
        <p class="chat-note">🤖 AI öğretmen sana Arapça öğretir, hatalarını düzeltir ve yeni kelimeler öğretir.</p>
      </div>
    </div>

  </main>

  <script src="js/data.js"></script>
  <script src="js/game.js"></script>
  <script src="js/chat.js"></script>
  <script src="js/app.js"></script>
</body>
</html>
