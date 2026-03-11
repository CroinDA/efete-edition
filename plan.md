<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>부발역 에피트 에디션 | 이천 SK하이닉스 도보권 대단지</title>
  <meta name="description" content="부발역 도보권, SK하이닉스 직주근접, 706세대 대단지. 계약금 1천만원, 중도금 전액 무이자. 2028년 2월 입주.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --gold: #c9a96e;
      --gold-light: #e8d5a8;
      --gold-dark: #a8863a;
      --navy: #0c1428;
      --navy-mid: #152038;
      --navy-light: #1e2d4f;
      --white: #ffffff;
      --gray-50: #fafbfc;
      --gray-100: #f3f4f6;
      --gray-300: #d1d5db;
      --gray-500: #6b7280;
      --gray-700: #374151;
      --gray-900: #111827;
      --red: #c0392b;
      --shadow-sm: 0 1px 3px rgba(0,0,0,0.08);
      --shadow-md: 0 4px 20px rgba(0,0,0,0.08);
      --shadow-lg: 0 8px 40px rgba(0,0,0,0.12);
      --shadow-gold: 0 4px 24px rgba(201,169,110,0.25);
      --radius: 16px;
      --transition: 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Noto Sans KR', -apple-system, sans-serif;
      color: var(--gray-900); background: var(--white);
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    /* 스크롤 애니메이션 */
    .reveal {
      opacity: 0; transform: translateY(40px);
      transition: opacity 0.8s ease, transform 0.8s ease;
    }
    .reveal.visible {
      opacity: 1; transform: translateY(0);
    }

    /* ─── 상단 고정 바 ─── */
    .top-bar {
      position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
      background: rgba(12,20,40,0.95); backdrop-filter: blur(12px);
      color: var(--white); text-align: center;
      padding: 12px 16px; font-size: 13px; font-weight: 300;
      letter-spacing: 0.5px;
      border-bottom: 1px solid rgba(201,169,110,0.2);
    }
    .top-bar a {
      color: var(--gold); text-decoration: none; font-weight: 700;
      font-size: 17px; letter-spacing: 2px; margin-left: 8px;
    }

    /* ─── 히어로 ─── */
    .hero {
      margin-top: 46px;
      background: linear-gradient(165deg, #080e1c 0%, #0c1428 30%, #152038 60%, #1a2a50 100%);
      color: var(--white); text-align: center;
      padding: 80px 24px 60px;
      position: relative; overflow: hidden;
    }
    .hero::before {
      content: ''; position: absolute; top: -50%; left: -50%;
      width: 200%; height: 200%;
      background: radial-gradient(ellipse at 30% 20%, rgba(201,169,110,0.06) 0%, transparent 60%),
                  radial-gradient(ellipse at 70% 80%, rgba(201,169,110,0.04) 0%, transparent 50%);
      animation: heroGlow 8s ease-in-out infinite alternate;
    }
    @keyframes heroGlow {
      0% { transform: translate(0, 0); }
      100% { transform: translate(-2%, -2%); }
    }
    .hero > * { position: relative; z-index: 1; }

    .hero .brand-label {
      display: inline-flex; align-items: center; gap: 8px;
      border: 1px solid rgba(201,169,110,0.4); border-radius: 30px;
      padding: 8px 24px; margin-bottom: 24px;
      background: rgba(201,169,110,0.08); backdrop-filter: blur(8px);
    }
    .hero .brand-label .dot {
      width: 6px; height: 6px; border-radius: 50%; background: var(--gold);
      animation: blink 2s infinite;
    }
    @keyframes blink {
      0%, 100% { opacity: 1; } 50% { opacity: 0.3; }
    }
    .hero .brand-label span {
      font-size: 12px; font-weight: 500; color: var(--gold-light);
      letter-spacing: 2px; text-transform: uppercase;
    }

    .hero h1 {
      font-size: 32px; font-weight: 900; line-height: 1.35;
      margin-bottom: 12px; letter-spacing: -0.5px;
    }
    .hero h1 .accent {
      background: linear-gradient(135deg, var(--gold), var(--gold-light));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    .hero .sub {
      font-size: 15px; color: rgba(255,255,255,0.5); margin-bottom: 40px;
      line-height: 1.7; font-weight: 300;
    }

    .hero .stats {
      display: flex; justify-content: center; gap: 16px; flex-wrap: wrap;
      margin-bottom: 40px;
    }
    .hero .stat {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(201,169,110,0.15);
      border-radius: 14px; padding: 18px 22px; text-align: center;
      min-width: 110px; backdrop-filter: blur(8px);
      transition: var(--transition);
    }
    .hero .stat:hover {
      border-color: rgba(201,169,110,0.4);
      background: rgba(201,169,110,0.08);
      transform: translateY(-2px);
    }
    .hero .stat .value {
      font-size: 24px; font-weight: 900; color: var(--gold);
      letter-spacing: -0.5px;
    }
    .hero .stat .label {
      font-size: 11px; color: rgba(255,255,255,0.45); margin-top: 6px;
      letter-spacing: 1px; font-weight: 400;
    }

    .hero-image {
      max-width: 640px; margin: 0 auto; border-radius: 20px; overflow: hidden;
      box-shadow: 0 20px 60px rgba(0,0,0,0.4);
      border: 1px solid rgba(201,169,110,0.15);
    }
    .hero-image img {
      width: 100%; height: auto; display: block;
    }
    .section-img {
      max-width: 640px; margin: 0 auto 24px; border-radius: var(--radius);
      overflow: hidden; box-shadow: var(--shadow-lg);
      border: 1px solid rgba(201,169,110,0.15);
    }
    .section-img img {
      width: 100%; height: auto; display: block;
    }
    .gallery-item img {
      width: 100%; height: auto; display: block;
    }

    /* ─── 섹션 공통 ─── */
    section { padding: 72px 24px; }
    .bg-light { background: var(--gray-50); }
    .bg-navy {
      background: linear-gradient(165deg, var(--navy), var(--navy-mid));
      color: var(--white);
    }

    .section-header {
      text-align: center; margin-bottom: 48px;
    }
    .section-header .overline {
      display: inline-block; font-size: 11px; font-weight: 700;
      color: var(--gold-dark); letter-spacing: 3px; text-transform: uppercase;
      margin-bottom: 12px;
    }
    .section-header h2 {
      font-size: 26px; font-weight: 900; line-height: 1.4;
      letter-spacing: -0.5px;
    }
    .section-header h2 .accent { color: var(--gold-dark); }
    .bg-navy .section-header h2 .accent { color: var(--gold); }
    .section-header .desc {
      font-size: 14px; color: var(--gray-500); margin-top: 10px;
      font-weight: 300; line-height: 1.6;
    }
    .bg-navy .section-header .desc { color: rgba(255,255,255,0.45); }

    /* ─── 핵심 포인트 카드 ─── */
    .highlights {
      display: grid; grid-template-columns: 1fr 1fr; gap: 16px;
      max-width: 520px; margin: 0 auto;
    }
    .highlight-card {
      background: var(--white); border-radius: var(--radius); padding: 28px 20px;
      text-align: center; box-shadow: var(--shadow-md);
      border: 1px solid var(--gray-100);
      transition: var(--transition); cursor: default;
    }
    .highlight-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-lg);
      border-color: var(--gold-light);
    }
    .highlight-card .icon-wrap {
      width: 56px; height: 56px; margin: 0 auto 14px;
      border-radius: 14px; display: flex; align-items: center; justify-content: center;
      font-size: 26px;
      background: linear-gradient(135deg, rgba(201,169,110,0.1), rgba(201,169,110,0.05));
    }
    .highlight-card h3 {
      font-size: 15px; font-weight: 700; margin-bottom: 6px; color: var(--gray-900);
    }
    .highlight-card p {
      font-size: 13px; color: var(--gray-500); line-height: 1.6; font-weight: 300;
    }

    /* ─── 갤러리 ─── */
    .gallery {
      max-width: 640px; margin: 0 auto; display: grid;
      grid-template-columns: 1fr 1fr; gap: 16px;
    }
    .gallery-item {
      border-radius: var(--radius); overflow: hidden;
      box-shadow: var(--shadow-md); transition: var(--transition);
      border: 1px solid var(--gray-100);
    }
    .gallery-item:hover {
      transform: translateY(-3px); box-shadow: var(--shadow-lg);
    }
    .gallery-item .img-placeholder {
      aspect-ratio: 4/3; background: linear-gradient(135deg, #eef0f4, #e2e5ea);
      color: var(--gray-500); border-radius: 0; font-size: 12px;
    }
    .gallery-item .caption {
      background: var(--white); padding: 12px 14px; font-size: 13px;
      font-weight: 600; text-align: center; color: var(--gray-700);
      letter-spacing: -0.3px;
    }

    /* ─── 혜택 배너 ─── */
    .benefit-banner {
      background: linear-gradient(135deg, var(--navy), var(--navy-light));
      border: 1px solid rgba(201,169,110,0.2);
      border-radius: 20px; padding: 40px 28px;
      text-align: center; max-width: 540px; margin: 0 auto;
      position: relative; overflow: hidden;
    }
    .benefit-banner::before {
      content: ''; position: absolute; top: 0; left: 0; right: 0; bottom: 0;
      background: radial-gradient(ellipse at 50% 0%, rgba(201,169,110,0.08) 0%, transparent 70%);
    }
    .benefit-banner > * { position: relative; z-index: 1; }
    .benefit-banner h3 {
      font-size: 22px; font-weight: 900; color: var(--gold);
      margin-bottom: 8px; letter-spacing: -0.5px;
    }
    .benefit-banner .sub-text {
      font-size: 13px; color: rgba(255,255,255,0.45); margin-bottom: 28px; font-weight: 300;
    }
    .benefit-banner .items {
      display: flex; justify-content: center; gap: 16px; flex-wrap: wrap;
    }
    .benefit-banner .item {
      background: rgba(201,169,110,0.08); border: 1px solid rgba(201,169,110,0.2);
      border-radius: 14px; padding: 20px 24px; min-width: 130px;
      transition: var(--transition);
    }
    .benefit-banner .item:hover {
      background: rgba(201,169,110,0.15);
      border-color: rgba(201,169,110,0.4);
    }
    .benefit-banner .item .val {
      font-size: 22px; font-weight: 900; color: var(--white);
    }
    .benefit-banner .item .lbl {
      font-size: 11px; margin-top: 6px; color: rgba(255,255,255,0.5);
      font-weight: 400; letter-spacing: 0.5px;
    }

    /* ─── 교통 ─── */
    .transport-list {
      max-width: 540px; margin: 0 auto;
      display: flex; flex-direction: column; gap: 14px;
    }
    .transport-item {
      display: flex; align-items: center; gap: 16px;
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(201,169,110,0.12);
      border-radius: var(--radius); padding: 20px;
      transition: var(--transition);
    }
    .transport-item:hover {
      background: rgba(201,169,110,0.06);
      border-color: rgba(201,169,110,0.3);
      transform: translateX(4px);
    }
    .transport-item .icon-circle {
      width: 48px; height: 48px; border-radius: 12px; flex-shrink: 0;
      display: flex; align-items: center; justify-content: center;
      background: rgba(201,169,110,0.1); font-size: 22px;
    }
    .transport-item h4 {
      font-size: 15px; font-weight: 700; color: var(--white);
    }
    .transport-item p {
      font-size: 13px; color: rgba(255,255,255,0.4); margin-top: 3px; font-weight: 300;
    }

    /* ─── 학군 ─── */
    .school-list {
      max-width: 540px; margin: 0 auto;
      display: flex; flex-direction: column; gap: 12px;
    }
    .school-item {
      display: flex; justify-content: space-between; align-items: center;
      background: var(--white); border-radius: var(--radius); padding: 18px 22px;
      box-shadow: var(--shadow-sm); border: 1px solid var(--gray-100);
      transition: var(--transition);
    }
    .school-item:hover {
      box-shadow: var(--shadow-md); border-color: var(--gold-light);
      transform: translateX(4px);
    }
    .school-item .name { font-weight: 700; font-size: 15px; }
    .school-item .dist { font-size: 13px; color: var(--gray-500); margin-top: 2px; font-weight: 300; }
    .school-item .tag {
      background: linear-gradient(135deg, rgba(201,169,110,0.12), rgba(201,169,110,0.06));
      color: var(--gold-dark); padding: 6px 14px;
      border-radius: 20px; font-size: 12px; font-weight: 700;
      letter-spacing: 0.5px; white-space: nowrap;
    }

    /* ─── 커뮤니티 ─── */
    .community-grid {
      display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px;
      max-width: 540px; margin: 0 auto;
    }
    .community-item {
      background: var(--white); border-radius: var(--radius); padding: 22px 10px;
      text-align: center; box-shadow: var(--shadow-sm);
      border: 1px solid var(--gray-100);
      transition: var(--transition); cursor: default;
    }
    .community-item:hover {
      transform: translateY(-3px); box-shadow: var(--shadow-md);
      border-color: var(--gold-light);
    }
    .community-item .icon-wrap {
      width: 44px; height: 44px; margin: 0 auto 10px;
      border-radius: 12px; display: flex; align-items: center; justify-content: center;
      font-size: 22px;
      background: linear-gradient(135deg, rgba(201,169,110,0.1), rgba(201,169,110,0.04));
    }
    .community-item .name {
      font-size: 12px; font-weight: 600; color: var(--gray-700);
      letter-spacing: -0.3px;
    }

    /* ─── 단지 정보 ─── */
    .info-summary {
      max-width: 540px; margin: 0 auto;
      border-radius: 20px; overflow: hidden;
      box-shadow: var(--shadow-lg);
      border: 1px solid rgba(201,169,110,0.15);
    }
    .info-row {
      display: flex; border-bottom: 1px solid rgba(255,255,255,0.05);
    }
    .info-row:last-child { border-bottom: none; }
    .info-label {
      width: 130px; flex-shrink: 0;
      background: var(--navy); color: var(--gold);
      padding: 16px 20px; font-size: 13px; font-weight: 600;
      letter-spacing: 0.5px;
    }
    .info-value {
      flex: 1; padding: 16px 20px; font-size: 14px;
      background: var(--navy-mid); color: rgba(255,255,255,0.8);
      font-weight: 300;
    }

    /* ─── CTA 섹션 ─── */
    .cta-section {
      background: linear-gradient(165deg, var(--navy), #0a1020);
      color: var(--white); text-align: center; padding: 72px 24px;
      position: relative; overflow: hidden;
    }
    .cta-section::before {
      content: ''; position: absolute; inset: 0;
      background: radial-gradient(ellipse at 50% 50%, rgba(201,169,110,0.06) 0%, transparent 60%);
    }
    .cta-section > * { position: relative; z-index: 1; }
    .cta-section h2 {
      font-size: 28px; font-weight: 900; margin-bottom: 10px;
      line-height: 1.4; letter-spacing: -0.5px;
    }
    .cta-section .desc {
      font-size: 14px; color: rgba(255,255,255,0.4); margin-bottom: 32px;
      font-weight: 300;
    }
    .cta-btn {
      display: inline-block;
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      color: var(--white); padding: 18px 56px; border-radius: 50px;
      font-size: 19px; font-weight: 900; text-decoration: none;
      letter-spacing: 2px; box-shadow: var(--shadow-gold);
      transition: var(--transition);
    }
    .cta-btn:hover {
      transform: scale(1.03);
      box-shadow: 0 6px 32px rgba(201,169,110,0.4);
    }
    .cta-sub {
      margin-top: 20px; font-size: 12px; color: rgba(255,255,255,0.3);
      font-weight: 300; letter-spacing: 0.5px;
    }

    /* ─── 하단 고정 CTA ─── */
    .bottom-cta {
      position: fixed; bottom: 0; left: 0; right: 0; z-index: 1000;
      background: rgba(255,255,255,0.95); backdrop-filter: blur(16px);
      border-top: 1px solid rgba(201,169,110,0.3);
      padding: 12px 16px; display: flex; gap: 10px;
      box-shadow: 0 -4px 30px rgba(0,0,0,0.08);
    }
    .bottom-cta a {
      flex: 1; text-align: center; padding: 15px; border-radius: 14px;
      font-size: 15px; font-weight: 700; text-decoration: none;
      letter-spacing: 0.5px; transition: var(--transition);
    }
    .bottom-cta .call-btn {
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      color: var(--white);
    }
    .bottom-cta .call-btn:hover { box-shadow: var(--shadow-gold); }
    .bottom-cta .consult-btn {
      background: var(--navy); color: var(--gold);
    }
    .bottom-cta .consult-btn:hover { background: var(--navy-mid); }

    /* ─── 구분선 ─── */
    .divider {
      width: 40px; height: 2px; margin: 0 auto 20px;
      background: linear-gradient(90deg, var(--gold), var(--gold-light));
      border-radius: 2px;
    }
    .bg-navy .divider { opacity: 0.5; }

    /* ─── 푸터 ─── */
    footer {
      background: #060a14; color: rgba(255,255,255,0.3); text-align: center;
      padding: 32px 24px 90px; font-size: 11px; line-height: 2;
      font-weight: 300; letter-spacing: 0.3px;
    }
    footer strong { color: rgba(201,169,110,0.6); font-weight: 500; }

    /* ─── 반응형 ─── */
    @media (min-width: 768px) {
      .hero { padding: 100px 24px 80px; }
      .hero h1 { font-size: 42px; }
      .highlights { grid-template-columns: repeat(4, 1fr); max-width: 720px; }
      .section-header h2 { font-size: 30px; }
      .community-grid { grid-template-columns: repeat(6, 1fr); max-width: 720px; }
      .gallery { max-width: 720px; }
      .info-summary { max-width: 720px; }
      .transport-list { max-width: 720px; }
      .school-list { max-width: 720px; }
      .benefit-banner { max-width: 720px; }
    }

    @media (min-width: 1024px) {
      .hero h1 { font-size: 48px; }
      section { padding: 96px 24px; }
    }
  </style>
</head>
<body>

  <!-- 상단 고정 바 -->
  <div class="top-bar">
    관심고객 등록 · 방문예약 <a href="tel:1533-0663">☎ 1533-0663</a>
  </div>

  <!-- 히어로 -->
  <section class="hero">
    <div class="brand-label">
      <div class="dot"></div>
      <span>SK하이닉스 도보권 · 부발역세권</span>
    </div>
    <h1><span class="accent">부발역 에피트</span><br>에디션</h1>
    <p class="sub">경기도 이천시 부발읍 아미리 | 706세대 대단지<br>2028년 2월 입주 예정</p>
    <div class="stats">
      <div class="stat">
        <div class="value">706</div>
        <div class="label">세대 대단지</div>
      </div>
      <div class="stat">
        <div class="value">도보권</div>
        <div class="label">부발역(경강선)</div>
      </div>
      <div class="stat">
        <div class="value">1,000만</div>
        <div class="label">계약금</div>
      </div>
      <div class="stat">
        <div class="value">전액 무이자</div>
        <div class="label">중도금</div>
      </div>
    </div>
    <div class="hero-image">
      <img src="images/투시도.png" alt="부발역 에피트 에디션 투시도">
    </div>
  </section>

  <!-- 핵심 포인트 -->
  <section class="bg-light">
    <div class="section-header reveal">
      <div class="overline">Why Efete Edition</div>
      <div class="divider"></div>
      <h2>왜 <span class="accent">에피트 에디션</span>인가?</h2>
      <p class="desc">직주근접 · 역세권 · 무이자 · 대단지의 완벽 조합</p>
    </div>
    <div class="highlights reveal">
      <div class="highlight-card">
        <div class="icon-wrap">🏭</div>
        <h3>SK하이닉스</h3>
        <p>이천캠퍼스<br>도보 출퇴근</p>
      </div>
      <div class="highlight-card">
        <div class="icon-wrap">🚇</div>
        <h3>부발역 도보</h3>
        <p>경강선·중부내륙선<br>더블 역세권</p>
      </div>
      <div class="highlight-card">
        <div class="icon-wrap">💰</div>
        <h3>파격 혜택</h3>
        <p>계약금 1천만원<br>중도금 무이자</p>
      </div>
      <div class="highlight-card">
        <div class="icon-wrap">📋</div>
        <h3>비규제지역</h3>
        <p>전매 가능<br>6개월 후</p>
      </div>
    </div>
  </section>

  <!-- 단지 미리보기 -->
  <section>
    <div class="section-header reveal">
      <div class="overline">Gallery</div>
      <div class="divider"></div>
      <h2>단지 <span class="accent">미리보기</span></h2>
      <p class="desc">남향 위주 배치 · 광폭설계 · 수납공간 특화</p>
    </div>
    <div class="gallery reveal">
      <div class="gallery-item">
        <img src="images/배치도.png" alt="부발역 에피트 에디션 배치도">
        <div class="caption">단지 배치도</div>
      </div>
      <div class="gallery-item">
        <img src="images/조감도.png" alt="부발역 에피트 에디션 조감도">
        <div class="caption">단지 조감도</div>
      </div>
      <div class="gallery-item">
        <img src="images/항공사진.png" alt="부발역 에피트 에디션 항공사진">
        <div class="caption">SK하이닉스 인접 항공뷰</div>
      </div>
      <div class="gallery-item">
        <img src="images/입지안내도.png" alt="부발역 에피트 에디션 입지안내도">
        <div class="caption">입지 안내도</div>
      </div>
    </div>
  </section>

  <!-- 파격 혜택 -->
  <section class="bg-light">
    <div class="section-header reveal">
      <div class="overline">Benefit</div>
      <div class="divider"></div>
      <h2>파격 <span class="accent">금융 혜택</span></h2>
    </div>
    <div class="benefit-banner reveal">
      <h3>부담은 낮추고, 가치는 높이고</h3>
      <p class="sub-text">계약금부터 중도금까지 전액 무이자 혜택</p>
      <div class="items">
        <div class="item">
          <div class="val">1,000만원</div>
          <div class="lbl">계약금 끝</div>
        </div>
        <div class="item">
          <div class="val">무이자</div>
          <div class="lbl">2차 계약금</div>
        </div>
        <div class="item">
          <div class="val">전액 무이자</div>
          <div class="lbl">중도금</div>
        </div>
      </div>
    </div>
  </section>

  <!-- 교통 -->
  <section class="bg-navy">
    <div class="section-header reveal">
      <div class="overline" style="color: var(--gold);">Transportation</div>
      <div class="divider"></div>
      <h2>교통 · <span class="accent">광역 호재</span></h2>
      <p class="desc">지금도 편리한 교통, 미래는 더 좋아집니다</p>
    </div>
    <div class="section-img reveal" style="max-width: 640px;">
      <img src="images/교통노선도.png" alt="부발역 에피트 에디션 교통 노선도" style="width:100%; border-radius: var(--radius);">
    </div>
    <div class="transport-list reveal">
      <div class="transport-item">
        <div class="icon-circle">🚆</div>
        <div>
          <h4>부발역 도보 이용</h4>
          <p>경강선 · 중부내륙선 환승</p>
        </div>
      </div>
      <div class="transport-item">
        <div class="icon-circle">⚡</div>
        <div>
          <h4>판교 30분대 · 강남 50분대</h4>
          <p>경강선 이용 빠른 출퇴근</p>
        </div>
      </div>
      <div class="transport-item">
        <div class="icon-circle">🚄</div>
        <div>
          <h4>GTX-D · 동탄부발선 · 평택부발선</h4>
          <p>펜타역세권 예정 — 미래가치 극대화</p>
        </div>
      </div>
    </div>
  </section>

  <!-- 학군 -->
  <section>
    <div class="section-header reveal">
      <div class="overline">Education</div>
      <div class="divider"></div>
      <h2>학군 · <span class="accent">교육환경</span></h2>
      <p class="desc">도보 통학권 안심 교육환경</p>
    </div>
    <div class="school-list reveal">
      <div class="school-item">
        <div>
          <div class="name">아미초등학교</div>
          <div class="dist">도보 약 3분</div>
        </div>
        <div class="tag">도보권</div>
      </div>
      <div class="school-item">
        <div>
          <div class="name">효양중학교</div>
          <div class="dist">인근</div>
        </div>
        <div class="tag">인근</div>
      </div>
      <div class="school-item">
        <div>
          <div class="name">효양고등학교</div>
          <div class="dist">인근</div>
        </div>
        <div class="tag">인근</div>
      </div>
    </div>
  </section>

  <!-- 커뮤니티 -->
  <section class="bg-light">
    <div class="section-header reveal">
      <div class="overline">Community</div>
      <div class="divider"></div>
      <h2>프리미엄 <span class="accent">커뮤니티</span></h2>
      <p class="desc">입주민을 위한 특화 시설</p>
    </div>
    <div class="community-grid reveal">
      <div class="community-item">
        <div class="icon-wrap">☕</div>
        <div class="name">루프탑 카페</div>
      </div>
      <div class="community-item">
        <div class="icon-wrap">💪</div>
        <div class="name">피트니스</div>
      </div>
      <div class="community-item">
        <div class="icon-wrap">⛳</div>
        <div class="name">골프연습장</div>
      </div>
      <div class="community-item">
        <div class="icon-wrap">👶</div>
        <div class="name">어린이집</div>
      </div>
      <div class="community-item">
        <div class="icon-wrap">🧒</div>
        <div class="name">키즈클럽</div>
      </div>
      <div class="community-item">
        <div class="icon-wrap">🏋️</div>
        <div class="name">GX룸</div>
      </div>
    </div>
  </section>

  <!-- 단지 정보 -->
  <section class="bg-navy">
    <div class="section-header reveal">
      <div class="overline" style="color: var(--gold);">Overview</div>
      <div class="divider"></div>
      <h2>단지 <span class="accent">개요</span></h2>
    </div>
    <div class="info-summary reveal">
      <div class="info-row">
        <div class="info-label">위치</div>
        <div class="info-value">경기도 이천시 부발읍 아미리</div>
      </div>
      <div class="info-row">
        <div class="info-label">규모</div>
        <div class="info-value">지하3층~지상26층, 7개동, 706세대</div>
      </div>
      <div class="info-row">
        <div class="info-label">전용면적</div>
        <div class="info-value">84㎡ · 115㎡</div>
      </div>
      <div class="info-row">
        <div class="info-label">입주예정</div>
        <div class="info-value">2028년 2월</div>
      </div>
      <div class="info-row">
        <div class="info-label">주차</div>
        <div class="info-value">세대당 1.6대</div>
      </div>
      <div class="info-row">
        <div class="info-label">시공</div>
        <div class="info-value">HL디앤아이한라</div>
      </div>
    </div>
  </section>

  <!-- CTA -->
  <section class="cta-section">
    <div class="reveal">
      <h2>지금 바로<br>상담 받아보세요</h2>
      <p class="desc">모델하우스 방문예약 · 관심고객 등록</p>
      <a href="tel:1533-0663" class="cta-btn">☎ 1533-0663</a>
      <p class="cta-sub">상담시간 09:00 ~ 18:00 (주말·공휴일 포함)</p>
    </div>
  </section>

  <!-- 푸터 -->
  <footer>
    본 홈페이지의 내용은 편집과정상 오류가 있을 수 있으며,<br>
    이에 따른 법적 책임은 지지 않습니다.<br>
    <strong>시행: HL디앤아이한라</strong> | 대표번호: 1533-0663<br>
    경기도 이천시 부발읍 아미리 일원
  </footer>

  <!-- 하단 고정 CTA -->
  <div class="bottom-cta">
    <a href="tel:1533-0663" class="call-btn">☎ 전화 상담</a>
    <a href="tel:1533-0663" class="consult-btn">방문 예약</a>
  </div>

  <!-- 스크롤 애니메이션 -->
  <script>
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
        }
      });
    }, { threshold: 0.15, rootMargin: '0px 0px -40px 0px' });

    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
  </script>

</body>
</html>
