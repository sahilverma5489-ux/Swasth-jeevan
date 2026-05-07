# Swasth-jeevan
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="गर्मियों में स्वास्थ्य, हाइड्रेशन, विटामिन और मिनरल्स के बारे में सम्पूर्ण जानकारी - Swasth Jeevan">
<meta name="keywords" content="गर्मी में पानी, हाइड्रेशन, विटामिन, मिनरल्स, स्वास्थ्य शिक्षा, summer health hindi">
<title>स्वस्थ जीवन | गर्मियों में हाइड्रेशन, विटामिन और स्वास्थ्य</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Tiro+Devanagari+Hindi:ital@0;1&family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">

<!-- Google AdSense Script (Replace with your Publisher ID) -->
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>

<style>
  :root {
    --sun: #FF6B00;
    --sun-light: #FFB347;
    --water: #0077B6;
    --water-light: #48CAE4;
    --leaf: #2D6A4F;
    --leaf-light: #74C69D;
    --bg: #FFF8F0;
    --bg2: #FFF1DC;
    --text: #1A1A2E;
    --text-muted: #555577;
    --card-bg: #FFFFFF;
    --radius: 16px;
    --shadow: 0 8px 32px rgba(255,107,0,0.10);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Tiro Devanagari Hindi', serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.8;
    font-size: 17px;
  }

  /* ===== TOP AD BANNER ===== */
  .ad-top {
    background: linear-gradient(90deg, #fff1dc, #ffdbb5);
    border-bottom: 2px solid #ffcb8a;
    text-align: center;
    padding: 10px;
    font-family: 'Poppins', sans-serif;
    font-size: 12px;
    color: #888;
    letter-spacing: 1px;
  }

  .ad-placeholder {
    background: linear-gradient(135deg, #f0f0f0 25%, #e8e8e8 50%, #f0f0f0 75%);
    border: 2px dashed #ccc;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #999;
    font-family: 'Poppins', sans-serif;
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 1px;
    text-transform: uppercase;
  }

  /* ===== HEADER ===== */
  header {
    background: linear-gradient(135deg, var(--sun) 0%, #FF8C42 40%, var(--sun-light) 100%);
    color: white;
    padding: 0;
    position: relative;
    overflow: hidden;
  }

  .header-inner {
    max-width: 1100px;
    margin: 0 auto;
    padding: 32px 20px 24px;
    display: flex;
    align-items: center;
    gap: 20px;
    position: relative;
    z-index: 2;
  }

  .logo-icon {
    font-size: 56px;
    filter: drop-shadow(0 4px 12px rgba(0,0,0,0.2));
    animation: float 3s ease-in-out infinite;
  }

  @keyframes float {
    0%,100% { transform: translateY(0); }
    50% { transform: translateY(-8px); }
  }

  .header-text h1 {
    font-size: 2.4rem;
    font-weight: 700;
    text-shadow: 0 2px 8px rgba(0,0,0,0.2);
    line-height: 1.2;
  }

  .header-text p {
    font-size: 1rem;
    opacity: 0.9;
    margin-top: 6px;
    font-family: 'Poppins', sans-serif;
  }

  header::before {
    content: '';
    position: absolute;
    top: -60px; right: -60px;
    width: 250px; height: 250px;
    background: rgba(255,255,255,0.08);
    border-radius: 50%;
  }

  header::after {
    content: '☀️';
    position: absolute;
    top: 10px; right: 30px;
    font-size: 80px;
    opacity: 0.15;
    animation: spin 20s linear infinite;
  }

  @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }

  /* ===== NAV ===== */
  nav {
    background: var(--water);
    padding: 0;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 4px 20px rgba(0,119,182,0.3);
  }

  nav ul {
    list-style: none;
    display: flex;
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 20px;
    overflow-x: auto;
    scrollbar-width: none;
  }

  nav ul::-webkit-scrollbar { display: none; }

  nav ul li a {
    display: block;
    color: white;
    text-decoration: none;
    padding: 14px 18px;
    font-family: 'Poppins', sans-serif;
    font-size: 14px;
    font-weight: 600;
    white-space: nowrap;
    transition: background 0.2s;
  }

  nav ul li a:hover { background: rgba(255,255,255,0.15); }

  /* ===== MAIN LAYOUT ===== */
  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 30px 20px;
    display: grid;
    grid-template-columns: 1fr 300px;
    gap: 30px;
  }

  @media(max-width: 768px) {
    .container { grid-template-columns: 1fr; }
    .header-text h1 { font-size: 1.6rem; }
  }

  /* ===== HERO SECTION ===== */
  .hero {
    background: linear-gradient(135deg, #0077B6, #48CAE4);
    border-radius: var(--radius);
    padding: 36px 32px;
    color: white;
    margin-bottom: 28px;
    position: relative;
    overflow: hidden;
  }

  .hero::after {
    content: '💧';
    position: absolute;
    right: 20px; top: 50%;
    transform: translateY(-50%);
    font-size: 80px;
    opacity: 0.3;
  }

  .hero h2 { font-size: 1.8rem; margin-bottom: 12px; }
  .hero p { font-size: 1.05rem; opacity: 0.95; max-width: 80%; }

  .hero-stats {
    display: flex;
    gap: 20px;
    margin-top: 20px;
    flex-wrap: wrap;
  }

  .stat-box {
    background: rgba(255,255,255,0.2);
    border-radius: 10px;
    padding: 12px 18px;
    text-align: center;
    backdrop-filter: blur(5px);
  }

  .stat-box .num { font-size: 1.8rem; font-weight: 700; }
  .stat-box .label { font-size: 0.8rem; opacity: 0.9; }

  /* ===== AD BANNER IN CONTENT ===== */
  .ad-banner {
    margin: 24px 0;
    text-align: center;
  }

  .ad-banner .ad-label {
    font-family: 'Poppins', sans-serif;
    font-size: 10px;
    color: #bbb;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 4px;
  }

  /* ===== SECTION CARDS ===== */
  .section-title {
    font-size: 1.6rem;
    color: var(--sun);
    margin: 32px 0 16px;
    padding-left: 14px;
    border-left: 5px solid var(--sun);
    line-height: 1.3;
  }

  .card {
    background: var(--card-bg);
    border-radius: var(--radius);
    padding: 24px;
    margin-bottom: 24px;
    box-shadow: var(--shadow);
    border: 1px solid #ffe8cc;
    transition: transform 0.2s, box-shadow 0.2s;
  }

  .card:hover {
    transform: translateY(-3px);
    box-shadow: 0 12px 40px rgba(255,107,0,0.15);
  }

  .card h3 {
    font-size: 1.2rem;
    color: var(--water);
    margin-bottom: 10px;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .card p { color: var(--text-muted); }

  /* ===== TIPS GRID ===== */
  .tips-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 16px;
    margin: 16px 0;
  }

  .tip-card {
    background: white;
    border-radius: 12px;
    padding: 20px 16px;
    text-align: center;
    box-shadow: 0 4px 16px rgba(0,0,0,0.07);
    border-top: 4px solid var(--sun);
    transition: transform 0.2s;
  }

  .tip-card:hover { transform: translateY(-4px); }
  .tip-card .icon { font-size: 2.2rem; margin-bottom: 10px; }
  .tip-card h4 { font-size: 1rem; color: var(--text); margin-bottom: 6px; }
  .tip-card p { font-size: 0.88rem; color: var(--text-muted); }

  /* ===== VITAMIN TABLE ===== */
  .vit-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.92rem;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 20px rgba(0,0,0,0.06);
  }

  .vit-table thead tr {
    background: linear-gradient(90deg, var(--leaf), var(--leaf-light));
    color: white;
  }

  .vit-table th, .vit-table td {
    padding: 12px 14px;
    text-align: left;
    border-bottom: 1px solid #f0f0f0;
  }

  .vit-table tbody tr:hover { background: #f0fff4; }
  .vit-table tbody tr:nth-child(even) { background: #f9fef9; }

  .badge {
    display: inline-block;
    padding: 3px 10px;
    border-radius: 20px;
    font-size: 0.78rem;
    font-weight: 700;
    font-family: 'Poppins', sans-serif;
  }

  .badge-green { background: #d4edda; color: #155724; }
  .badge-orange { background: #ffe8cc; color: #7a3b00; }
  .badge-blue { background: #cce5ff; color: #004085; }

  /* ===== HYDRATION METER ===== */
  .hydration-meter {
    background: linear-gradient(135deg, #e0f7fa, #b2ebf2);
    border-radius: var(--radius);
    padding: 24px;
    margin: 20px 0;
  }

  .hydration-meter h3 { color: var(--water); margin-bottom: 16px; }

  .water-bar-wrap {
    background: #b2dfdb;
    border-radius: 30px;
    height: 24px;
    margin: 8px 0 4px;
    overflow: hidden;
  }

  .water-bar {
    height: 100%;
    border-radius: 30px;
    background: linear-gradient(90deg, #0077B6, #48CAE4);
    transition: width 1s ease;
    animation: fillBar 2s ease forwards;
  }

  @keyframes fillBar { from { width: 0; } }

  .water-bar-label {
    display: flex;
    justify-content: space-between;
    font-size: 0.82rem;
    color: var(--text-muted);
    font-family: 'Poppins', sans-serif;
  }

  /* ===== MINERAL CARDS ===== */
  .mineral-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 14px;
  }

  .mineral-card {
    border-radius: 14px;
    padding: 20px;
    color: white;
    position: relative;
    overflow: hidden;
  }

  .mineral-card::before {
    content: '';
    position: absolute;
    right: -20px; bottom: -20px;
    width: 80px; height: 80px;
    background: rgba(255,255,255,0.15);
    border-radius: 50%;
  }

  .mineral-card h4 { font-size: 1.1rem; margin-bottom: 6px; }
  .mineral-card p { font-size: 0.85rem; opacity: 0.92; }
  .mineral-card .mic { font-size: 2rem; margin-bottom: 8px; }

  .mc1 { background: linear-gradient(135deg, #e76f51, #f4a261); }
  .mc2 { background: linear-gradient(135deg, #2196F3, #03A9F4); }
  .mc3 { background: linear-gradient(135deg, #43A047, #66BB6A); }
  .mc4 { background: linear-gradient(135deg, #7B1FA2, #AB47BC); }
  .mc5 { background: linear-gradient(135deg, #F57F17, #FBC02D); }
  .mc6 { background: linear-gradient(135deg, #00838F, #26C6DA); }

  /* ===== SIDEBAR ===== */
  .sidebar { }

  .sidebar-card {
    background: white;
    border-radius: var(--radius);
    overflow: hidden;
    margin-bottom: 24px;
    box-shadow: var(--shadow);
    border: 1px solid #ffe8cc;
  }

  .sidebar-card-header {
    background: linear-gradient(90deg, var(--sun), var(--sun-light));
    color: white;
    padding: 12px 16px;
    font-weight: 700;
    font-family: 'Poppins', sans-serif;
    font-size: 14px;
  }

  .sidebar-card-body { padding: 16px; }

  .quick-tip {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    margin-bottom: 12px;
    font-size: 0.9rem;
    color: var(--text-muted);
  }

  .quick-tip .qt-icon { font-size: 1.2rem; flex-shrink: 0; margin-top: 2px; }

  .sidebar-ad {
    margin-bottom: 24px;
    text-align: center;
  }

  .sidebar-ad .ad-label {
    font-family: 'Poppins', sans-serif;
    font-size: 10px;
    color: #bbb;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 4px;
  }

  /* ===== FOOD SECTION ===== */
  .food-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
    gap: 14px;
    margin: 16px 0;
  }

  .food-card {
    background: white;
    border-radius: 12px;
    padding: 18px 14px;
    text-align: center;
    box-shadow: 0 2px 12px rgba(0,0,0,0.06);
    border: 1px solid #eee;
  }

  .food-card .food-icon { font-size: 2.4rem; }
  .food-card h4 { font-size: 0.95rem; margin: 8px 0 4px; color: var(--text); }
  .food-card p { font-size: 0.82rem; color: var(--text-muted); }

  /* ===== ALERT BOX ===== */
  .alert {
    border-radius: 12px;
    padding: 18px 20px;
    margin: 20px 0;
    display: flex;
    gap: 14px;
    align-items: flex-start;
  }

  .alert-warn {
    background: #fff3cd;
    border-left: 5px solid #ffc107;
    color: #6b4c00;
  }

  .alert-info {
    background: #d1ecf1;
    border-left: 5px solid #17a2b8;
    color: #0c5460;
  }

  .alert-icon { font-size: 1.6rem; flex-shrink: 0; }
  .alert-text h4 { margin-bottom: 6px; font-size: 1rem; }
  .alert-text p { font-size: 0.9rem; }

  /* ===== FOOTER ===== */
  footer {
    background: linear-gradient(135deg, #1A1A2E, #16213E);
    color: #aaa;
    padding: 40px 20px 20px;
    margin-top: 40px;
  }

  .footer-inner {
    max-width: 1100px;
    margin: 0 auto;
  }

  .footer-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 30px;
    margin-bottom: 30px;
  }

  .footer-col h3 {
    color: var(--sun-light);
    font-size: 1rem;
    margin-bottom: 14px;
    font-family: 'Poppins', sans-serif;
  }

  .footer-col p, .footer-col a {
    font-size: 0.88rem;
    color: #888;
    text-decoration: none;
    display: block;
    margin-bottom: 8px;
  }

  .footer-col a:hover { color: var(--sun-light); }

  .footer-bottom {
    border-top: 1px solid #333;
    padding-top: 18px;
    text-align: center;
    font-size: 0.8rem;
    color: #555;
  }

  /* ===== FOOTER AD ===== */
  .footer-ad {
    background: #0f0f1a;
    padding: 14px;
    text-align: center;
    margin-top: 0;
  }

  /* ===== READING PROGRESS ===== */
  .progress-bar {
    position: fixed;
    top: 0;
    left: 0;
    height: 3px;
    background: linear-gradient(90deg, var(--sun), var(--water-light));
    z-index: 9999;
    transition: width 0.1s;
    width: 0%;
  }

  /* ===== RESPONSIVE ===== */
  @media(max-width: 600px) {
    .tips-grid { grid-template-columns: 1fr 1fr; }
    .mineral-grid { grid-template-columns: 1fr 1fr; }
    .food-grid { grid-template-columns: 1fr 1fr 1fr; }
    .hero::after { display: none; }
    .hero p { max-width: 100%; }
  }
</style>
</head>
<body>

<div class="progress-bar" id="progressBar"></div>

<!-- TOP AD -->
<div class="ad-top">विज्ञापन • Advertisement</div>
<div style="background:#fff8f0;padding:8px;text-align:center;">
  <div class="ad-placeholder" style="width:728px;height:90px;max-width:100%;margin:0 auto;">
    <!-- AdSense: Leaderboard 728x90 -->
    <ins class="adsbygoogle"
         style="display:inline-block;width:728px;height:90px"
         data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
         data-ad-slot="1111111111"></ins>
    <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
    📢 यहाँ विज्ञापन दिखेगा — AdSense Leaderboard 728×90
  </div>
</div>

<!-- HEADER -->
<header>
  <div class="header-inner">
    <div class="logo-icon">🌿</div>
    <div class="header-text">
      <h1>स्वस्थ जीवन</h1>
      <p>गर्मियों में हाइड्रेशन • विटामिन • मिनरल्स • स्वास्थ्य शिक्षा</p>
    </div>
  </div>
</header>

<!-- NAV -->
<nav>
  <ul>
    <li><a href="#hydration">💧 हाइड्रेशन</a></li>
    <li><a href="#vitamins">🌟 विटामिन</a></li>
    <li><a href="#minerals">💊 मिनरल्स</a></li>
    <li><a href="#foods">🍉 खान-पान</a></li>
    <li><a href="#tips">✅ टिप्स</a></li>
    <li><a href="#warning">⚠️ सावधानी</a></li>
  </ul>
</nav>

<!-- MAIN CONTENT -->
<div class="container">
  <main>

    <!-- HERO -->
    <section class="hero">
      <h2>☀️ गर्मी में रहें स्वस्थ और ऊर्जावान!</h2>
      <p>तेज धूप और लू में शरीर को स्वस्थ रखने के लिए सही हाइड्रेशन, विटामिन और मिनरल्स जरूरी हैं। जानें कैसे रखें अपना शरीर फिट इस गर्मी में।</p>
      <div class="hero-stats">
        <div class="stat-box">
          <div class="num">3-4 L</div>
          <div class="label">रोज़ पानी पीएं</div>
        </div>
        <div class="stat-box">
          <div class="num">13</div>
          <div class="label">जरूरी विटामिन</div>
        </div>
        <div class="stat-box">
          <div class="num">45°C</div>
          <div class="label">भारत में गर्मी</div>
        </div>
      </div>
    </section>

    <!-- AD IN CONTENT - Responsive -->
    <div class="ad-banner">
      <div class="ad-label">Advertisement</div>
      <div class="ad-placeholder" style="width:100%;height:90px;">
        <ins class="adsbygoogle"
             style="display:block"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="2222222222"
             data-ad-format="auto"
             data-full-width-responsive="true"></ins>
        <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
        📢 AdSense In-Content Ad (Responsive)
      </div>
    </div>

    <!-- HYDRATION SECTION -->
    <section id="hydration">
      <h2 class="section-title">💧 गर्मियों में हाइड्रेशन — शरीर का सबसे बड़ा दोस्त</h2>

      <div class="card">
        <h3>🌡️ गर्मी में शरीर को क्यों चाहिए ज़्यादा पानी?</h3>
        <p>गर्मी के मौसम में हमारा शरीर पसीने के रूप में बहुत अधिक पानी और इलेक्ट्रोलाइट्स खो देता है। जब शरीर में पानी की कमी होती है, तो थकान, चक्कर, सिरदर्द और यहाँ तक कि हीट स्ट्रोक भी हो सकता है। इसलिए <strong>प्रतिदिन कम से कम 3-4 लीटर पानी</strong> पीना अत्यंत आवश्यक है।</p>
      </div>

      <div class="hydration-meter">
        <h3>💦 आपका दैनिक हाइड्रेशन लक्ष्य</h3>
        <p style="font-size:0.92rem;color:#555;margin-bottom:10px;">एक स्वस्थ वयस्क को प्रतिदिन कितना पानी पीना चाहिए:</p>

        <p style="font-size:0.9rem;margin-bottom:4px;color:#0077B6;font-weight:600;">सुबह — 500 ml</p>
        <div class="water-bar-wrap"><div class="water-bar" style="width:50%;animation-delay:0.2s;"></div></div>
        <div class="water-bar-label"><span>उठने के बाद</span><span>½ लीटर</span></div>

        <p style="font-size:0.9rem;margin-bottom:4px;color:#0077B6;font-weight:600;margin-top:12px;">दोपहर — 1.5 L</p>
        <div class="water-bar-wrap"><div class="water-bar" style="width:75%;animation-delay:0.5s;"></div></div>
        <div class="water-bar-label"><span>खाने के साथ</span><span>1.5 लीटर</span></div>

        <p style="font-size:0.9rem;margin-bottom:4px;color:#0077B6;font-weight:600;margin-top:12px;">शाम/रात — 1 L</p>
        <div class="water-bar-wrap"><div class="water-bar" style="width:100%;animation-delay:0.8s;"></div></div>
        <div class="water-bar-label"><span>व्यायाम के बाद</span><span>1 लीटर</span></div>
      </div>

      <div class="alert alert-info">
        <div class="alert-icon">💡</div>
        <div class="alert-text">
          <h4>स्मार्ट हाइड्रेशन टिप</h4>
          <p>सादे पानी के अलावा नारियल पानी, नींबू पानी, छाछ, आम पन्ना और ताजे फलों के रस पीएं — ये शरीर को तुरंत ऊर्जा देते हैं और इलेक्ट्रोलाइट्स की पूर्ति करते हैं।</p>
        </div>
      </div>
    </section>

    <!-- AD 2 -->
    <div class="ad-banner">
      <div class="ad-label">Sponsored Content</div>
      <div class="ad-placeholder" style="width:100%;height:250px;">
        <ins class="adsbygoogle"
             style="display:inline-block;width:300px;height:250px"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="3333333333"></ins>
        <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
        📢 AdSense Medium Rectangle 300×250
      </div>
    </div>

    <!-- VITAMINS -->
    <section id="vitamins">
      <h2 class="section-title">🌟 गर्मियों में जरूरी विटामिन</h2>

      <div class="card">
        <p>विटामिन हमारे शरीर के लिए सूक्ष्म पोषक तत्व हैं जो हर कोशिका को सही ढंग से काम करने में मदद करते हैं। गर्मियों में इनकी कमी से शरीर जल्दी थक जाता है और रोग प्रतिरोधक क्षमता कमज़ोर पड़ जाती है।</p>
      </div>

      <table class="vit-table">
        <thead>
          <tr>
            <th>विटामिन</th>
            <th>फ़ायदा</th>
            <th>स्रोत</th>
            <th>श्रेणी</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>विटामिन D</strong></td>
            <td>हड्डियाँ मजबूत, इम्यूनिटी</td>
            <td>धूप, दूध, मछली</td>
            <td><span class="badge badge-orange">अत्यंत जरूरी</span></td>
          </tr>
          <tr>
            <td><strong>विटामिन C</strong></td>
            <td>त्वचा, रोग-प्रतिरोधक</td>
            <td>आम, नींबू, संतरा</td>
            <td><span class="badge badge-green">उच्च प्राथमिकता</span></td>
          </tr>
          <tr>
            <td><strong>विटामिन B12</strong></td>
            <td>ऊर्जा, दिमाग</td>
            <td>दूध, अंडे, दही</td>
            <td><span class="badge badge-blue">जरूरी</span></td>
          </tr>
          <tr>
            <td><strong>विटामिन A</strong></td>
            <td>आँखें, त्वचा</td>
            <td>गाजर, आम, पालक</td>
            <td><span class="badge badge-green">उच्च प्राथमिकता</span></td>
          </tr>
          <tr>
            <td><strong>विटामिन E</strong></td>
            <td>त्वचा की सुरक्षा</td>
            <td>बादाम, तेल, हरी सब्जी</td>
            <td><span class="badge badge-blue">जरूरी</span></td>
          </tr>
          <tr>
            <td><strong>विटामिन K</strong></td>
            <td>रक्त का थक्का बनना</td>
            <td>पालक, ब्रोकली</td>
            <td><span class="badge badge-green">उच्च प्राथमिकता</span></td>
          </tr>
        </tbody>
      </table>
    </section>

    <!-- AD 3 -->
    <div class="ad-banner">
      <div class="ad-label">Advertisement</div>
      <div class="ad-placeholder" style="width:100%;height:90px;">
        <ins class="adsbygoogle"
             style="display:block"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="4444444444"
             data-ad-format="auto"
             data-full-width-responsive="true"></ins>
        <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
        📢 AdSense Horizontal Banner (Auto Responsive)
      </div>
    </div>

    <!-- MINERALS -->
    <section id="minerals">
      <h2 class="section-title">💊 जरूरी मिनरल्स — शरीर की मशीनरी के पुर्जे</h2>

      <div class="card">
        <p>मिनरल्स (खनिज तत्व) शरीर की हर प्रक्रिया में भूमिका निभाते हैं — हड्डियों से लेकर नर्व सिग्नल तक। गर्मियों में पसीने के साथ ये बाहर निकल जाते हैं, इसलिए इन्हें भोजन से फिर से लेना जरूरी है।</p>
      </div>

      <div class="mineral-grid">
        <div class="mineral-card mc1">
          <div class="mic">🧡</div>
          <h4>पोटैशियम</h4>
          <p>मांसपेशियों और दिल के लिए जरूरी। केला, नारियल पानी से मिलता है।</p>
        </div>
        <div class="mineral-card mc2">
          <div class="mic">💙</div>
          <h4>सोडियम</h4>
          <p>शरीर में पानी का संतुलन बनाता है। नमक, इलेक्ट्रोलाइट ड्रिंक से मिलता है।</p>
        </div>
        <div class="mineral-card mc3">
          <div class="mic">💚</div>
          <h4>मैग्नीशियम</h4>
          <p>ऊर्जा उत्पादन और तनाव कम करता है। बादाम, पालक, कद्दू के बीज से मिलता है।</p>
        </div>
        <div class="mineral-card mc4">
          <div class="mic">💜</div>
          <h4>कैल्शियम</h4>
          <p>हड्डियाँ और दाँत मजबूत करता है। दूध, दही, पनीर से भरपूर मिलता है।</p>
        </div>
        <div class="mineral-card mc5">
          <div class="mic">💛</div>
          <h4>आयरन</h4>
          <p>खून बनाता है, थकान दूर करता है। पालक, चुकंदर, अनार से मिलता है।</p>
        </div>
        <div class="mineral-card mc6">
          <div class="mic">🩵</div>
          <h4>ज़िंक</h4>
          <p>इम्यूनिटी बढ़ाता है और घाव भरता है। अंडे, दालें, मेवे से मिलता है।</p>
        </div>
      </div>
    </section>

    <!-- FOODS -->
    <section id="foods">
      <h2 class="section-title">🍉 गर्मियों के सुपर फूड्स</h2>

      <div class="food-grid">
        <div class="food-card">
          <div class="food-icon">🍉</div>
          <h4>तरबूज</h4>
          <p>92% पानी, विटामिन A, C और लाइकोपीन से भरपूर</p>
        </div>
        <div class="food-card">
          <div class="food-icon">🥭</div>
          <h4>आम</h4>
          <p>विटामिन C, A और फाइबर का खजाना</p>
        </div>
        <div class="food-card">
          <div class="food-icon">🥥</div>
          <h4>नारियल पानी</h4>
          <p>प्राकृतिक इलेक्ट्रोलाइट्स और पोटैशियम</p>
        </div>
        <div class="food-card">
          <div class="food-icon">🍋</div>
          <h4>नींबू</h4>
          <p>विटामिन C, एंटीऑक्सीडेंट, पाचन में मददगार</p>
        </div>
        <div class="food-card">
          <div class="food-icon">🥒</div>
          <h4>खीरा</h4>
          <p>95% पानी, सिलिका और विटामिन K</p>
        </div>
        <div class="food-card">
          <div class="food-icon">🍌</div>
          <h4>केला</h4>
          <p>पोटैशियम, B6, त्वरित ऊर्जा</p>
        </div>
        <div class="food-card">
          <div class="food-icon">🧃</div>
          <h4>छाछ</h4>
          <p>प्रोबायोटिक, कैल्शियम, लू से बचाए</p>
        </div>
        <div class="food-card">
          <div class="food-icon">🌿</div>
          <h4>पुदीना</h4>
          <p>ठंडक देता है, पेट की समस्याओं में मदद</p>
        </div>
      </div>
    </section>

    <!-- AD 4 -->
    <div class="ad-banner">
      <div class="ad-label">Sponsored</div>
      <div class="ad-placeholder" style="width:100%;height:250px;">
        <ins class="adsbygoogle"
             style="display:inline-block;width:336px;height:280px"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="5555555555"></ins>
        <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
        📢 AdSense Large Rectangle 336×280
      </div>
    </div>

    <!-- TIPS -->
    <section id="tips">
      <h2 class="section-title">✅ 10 स्वर्णिम स्वास्थ्य टिप्स</h2>

      <div class="tips-grid">
        <div class="tip-card">
          <div class="icon">⏰</div>
          <h4>सुबह खाली पेट पानी</h4>
          <p>उठते ही 1-2 गिलास गुनगुना पानी पीएं, पाचन सुधरेगा।</p>
        </div>
        <div class="tip-card">
          <div class="icon">🧴</div>
          <h4>SPF सनस्क्रीन</h4>
          <p>धूप में निकलने से 20 मिनट पहले SPF 50+ लगाएं।</p>
        </div>
        <div class="tip-card">
          <div class="icon">🥗</div>
          <h4>हल्का भोजन</h4>
          <p>तला-भुना कम खाएं, सलाद और फल ज़्यादा लें।</p>
        </div>
        <div class="tip-card">
          <div class="icon">🌙</div>
          <h4>पूरी नींद</h4>
          <p>7-8 घंटे की नींद शरीर को रिकवर करती है।</p>
        </div>
        <div class="tip-card">
          <div class="icon">🏃</div>
          <h4>सुबह व्यायाम</h4>
          <p>गर्मी से पहले सुबह 6-7 बजे व्यायाम करें।</p>
        </div>
        <div class="tip-card">
          <div class="icon">👗</div>
          <h4>सूती कपड़े</h4>
          <p>हल्के रंग के ढीले सूती कपड़े पहनें।</p>
        </div>
        <div class="tip-card">
          <div class="icon">🚫</div>
          <h4>कैफीन कम करें</h4>
          <p>चाय-कॉफी की जगह हर्बल ड्रिंक लें।</p>
        </div>
        <div class="tip-card">
          <div class="icon">🍲</div>
          <h4>ORS घोल</h4>
          <p>दस्त या उल्टी हो तो ORS पिएं, डॉक्टर से मिलें।</p>
        </div>
      </div>
    </section>

    <!-- WARNING -->
    <section id="warning">
      <h2 class="section-title">⚠️ लू (Heat Stroke) से बचाव</h2>

      <div class="alert alert-warn">
        <div class="alert-icon">⚠️</div>
        <div class="alert-text">
          <h4>लू के लक्षण पहचानें</h4>
          <p>तेज बुखार (104°F+), पसीना न आना, भ्रम, बेहोशी — ये हीट स्ट्रोक के संकेत हैं। तुरंत डॉक्टर को बुलाएं।</p>
        </div>
      </div>

      <div class="card">
        <h3>🆘 प्राथमिक उपचार</h3>
        <p>मरीज़ को छाया में ले जाएं, ठंडे पानी से शरीर पोंछें, ORS दें और जल्द से जल्द अस्पताल पहुँचाएं। बच्चों और बुजुर्गों का विशेष ध्यान रखें।</p>
      </div>

      <div class="card">
        <h3>⏱️ जोखिम के समय</h3>
        <p>दोपहर 12 से 3 बजे के बीच बाहर न जाएं। अगर जाना ज़रूरी हो तो पानी की बोतल, छाता और सिर ढकने का कपड़ा साथ रखें।</p>
      </div>
    </section>

    <!-- FINAL CONTENT AD -->
    <div class="ad-banner">
      <div class="ad-label">Advertisement</div>
      <div class="ad-placeholder" style="width:100%;height:90px;">
        <ins class="adsbygoogle"
             style="display:block"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="6666666666"
             data-ad-format="auto"
             data-full-width-responsive="true"></ins>
        <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
        📢 AdSense Footer Content Ad (Responsive)
      </div>
    </div>

  </main>

  <!-- SIDEBAR -->
  <aside class="sidebar">

    <!-- Sidebar Ad 1 -->
    <div class="sidebar-ad">
      <div class="ad-label">Advertisement</div>
      <div class="ad-placeholder" style="width:300px;height:250px;max-width:100%;">
        <ins class="adsbygoogle"
             style="display:inline-block;width:300px;height:250px"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="7777777777"></ins>
        <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
        📢 Sidebar Ad 300×250
      </div>
    </div>

    <!-- Quick Tips -->
    <div class="sidebar-card">
      <div class="sidebar-card-header">⚡ त्वरित टिप्स</div>
      <div class="sidebar-card-body">
        <div class="quick-tip"><div class="qt-icon">💧</div><div>हर घंटे 1 गिलास पानी पीएं</div></div>
        <div class="quick-tip"><div class="qt-icon">🌿</div><div>सुबह तुलसी का रस लें</div></div>
        <div class="quick-tip"><div class="qt-icon">🍹</div><div>शिकंजी और लस्सी पीएं</div></div>
        <div class="quick-tip"><div class="qt-icon">🧂</div><div>नमक-चीनी का घोल बनाएं</div></div>
        <div class="quick-tip"><div class="qt-icon">😴</div><div>दोपहर में छोटी नींद लें</div></div>
        <div class="quick-tip"><div class="qt-icon">🥤</div><div>ठंडे की जगह सामान्य पानी</div></div>
      </div>
    </div>

    <!-- Sidebar Ad 2 -->
    <div class="sidebar-ad">
      <div class="ad-label">Sponsored</div>
      <div class="ad-placeholder" style="width:300px;height:600px;max-width:100%;">
        <ins class="adsbygoogle"
             style="display:inline-block;width:300px;height:600px"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="8888888888"></ins>
        <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
        📢 Sidebar Ad 300×600 (Half Page)
      </div>
    </div>

    <!-- Hydration Chart -->
    <div class="sidebar-card">
      <div class="sidebar-card-header">📊 पानी की ज़रूरत</div>
      <div class="sidebar-card-body">
        <div style="font-size:0.85rem;color:#555;">
          <div style="display:flex;justify-content:space-between;margin-bottom:6px;"><span>बच्चे (5-12 वर्ष)</span><span style="color:var(--water);font-weight:700;">1.5 L</span></div>
          <div style="display:flex;justify-content:space-between;margin-bottom:6px;"><span>किशोर</span><span style="color:var(--water);font-weight:700;">2.5 L</span></div>
          <div style="display:flex;justify-content:space-between;margin-bottom:6px;"><span>पुरुष (वयस्क)</span><span style="color:var(--water);font-weight:700;">3.7 L</span></div>
          <div style="display:flex;justify-content:space-between;margin-bottom:6px;"><span>महिला (वयस्क)</span><span style="color:var(--water);font-weight:700;">2.7 L</span></div>
          <div style="display:flex;justify-content:space-between;"><span>बुजुर्ग</span><span style="color:var(--water);font-weight:700;">2 L+</span></div>
        </div>
      </div>
    </div>

    <!-- Sidebar Ad 3 -->
    <div class="sidebar-ad">
      <div class="ad-label">Advertisement</div>
      <div class="ad-placeholder" style="width:300px;height:250px;max-width:100%;">
        <ins class="adsbygoogle"
             style="display:inline-block;width:300px;height:250px"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="9999999999"></ins>
        <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
        📢 Sidebar Ad 300×250 #2
      </div>
    </div>

  </aside>
</div>

<!-- FOOTER AD -->
<div class="footer-ad">
  <div style="font-family:'Poppins',sans-serif;font-size:10px;color:#444;letter-spacing:2px;text-transform:uppercase;margin-bottom:6px;">Advertisement</div>
  <div class="ad-placeholder" style="width:970px;height:90px;max-width:100%;margin:0 auto;">
    <ins class="adsbygoogle"
         style="display:inline-block;width:970px;height:90px"
         data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
         data-ad-slot="1010101010"></ins>
    <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
    📢 AdSense Large Leaderboard 970×90
  </div>
</div>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-grid">
      <div class="footer-col">
        <h3>🌿 स्वस्थ जीवन</h3>
        <p>हम आपको विश्वसनीय स्वास्थ्य जानकारी हिंदी में उपलब्ध कराते हैं। यह जानकारी केवल शैक्षिक उद्देश्य के लिए है।</p>
      </div>
      <div class="footer-col">
        <h3>महत्वपूर्ण लिंक</h3>
        <a href="#">हाइड्रेशन गाइड</a>
        <a href="#">विटामिन चार्ट</a>
        <a href="#">मौसमी रोग</a>
        <a href="#">घरेलू नुस्खे</a>
      </div>
      <div class="footer-col">
        <h3>स्वास्थ्य श्रेणियाँ</h3>
        <a href="#">बच्चों का स्वास्थ्य</a>
        <a href="#">महिला स्वास्थ्य</a>
        <a href="#">बुजुर्गों की देखभाल</a>
        <a href="#">योग और व्यायाम</a>
      </div>
      <div class="footer-col">
        <h3>अस्वीकरण</h3>
        <p>इस वेबसाइट की जानकारी चिकित्सकीय सलाह का विकल्प नहीं है। किसी भी स्वास्थ्य समस्या के लिए योग्य चिकित्सक से परामर्श लें।</p>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2024 स्वस्थ जीवन | सभी अधिकार सुरक्षित | गोपनीयता नीति | विज्ञापन नीति</p>
    </div>
  </div>
</footer>

<script>
  // Reading Progress Bar
  window.addEventListener('scroll', () => {
    const doc = document.documentElement;
    const scrollTop = doc.scrollTop || document.body.scrollTop;
    const scrollHeight = doc.scrollHeight - doc.clientHeight;
    const progress = (scrollTop / scrollHeight) * 100;
    document.getElementById('progressBar').style.width = progress + '%';
  });

  // Animate water bars on scroll
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.style.animationPlayState = 'running';
      }
    });
  }, { threshold: 0.3 });

  document.querySelectorAll('.water-bar').forEach(bar => {
    bar.style.animationPlayState = 'paused';
    observer.observe(bar);
  });

  // Smooth scroll for nav
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      const target = document.querySelector(a.getAttribute('href'));
      if (target) {
        e.preventDefault();
        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    });
  });
</script>
</body>
</html>
