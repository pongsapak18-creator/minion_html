# minion_html
SuperN&amp;freind
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ฮีโร่ตัวจิ๋ว 12 สี</title>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 32px 18px;
      font-family: system-ui, sans-serif;
      color: #243047;
      background: linear-gradient(135deg, #eef7ff, #fff5e9);
    }

    h1 {
      margin: 0 0 8px;
      text-align: center;
    }

    .subtitle {
      margin: 0 0 30px;
      text-align: center;
      color: #607086;
    }

    .hero-grid {
      width: min(1100px, 100%);
      margin: auto;
      display: grid;
      grid-template-columns: repeat(4, minmax(150px, 1fr));
      gap: 24px 16px;
    }

    .card {
      min-height: 280px;
      padding: 18px 10px 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-end;
      overflow: hidden;
      border: 1px solid #e4eaf1;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.85);
      box-shadow: 0 8px 22px #18304a12;
    }

    .hero {
      --skin: #ffcf38;
      --suit: #e53935;
      --cape: #8e24aa;
      --accent: #fff176;

      position: relative;
      width: 150px;
      height: 220px;
      flex: 0 0 auto;
    }

    /* ผ้าคลุม */
    .cape {
      position: absolute;
      z-index: 1;
      top: 54px;
      left: 24px;
      width: 104px;
      height: 128px;
      background: var(--cape);
      clip-path: polygon(25% 0, 75% 0, 100% 100%, 0 100%);
      filter: drop-shadow(0 4px 2px #0002);
    }

    /* แขน */
    .arm {
      position: absolute;
      z-index: 2;
      top: 112px;
      width: 22px;
      height: 68px;
      border: 3px solid #333;
      border-radius: 16px;
      background: var(--suit);
    }

    .arm.left {
      left: 12px;
      transform: rotate(15deg);
    }

    .arm.right {
      right: 12px;
      transform: rotate(-15deg);
    }

    /* ลำตัว */
    .body {
      position: absolute;
      z-index: 3;
      top: 28px;
      left: 18px;
      width: 114px;
      height: 166px;
      overflow: hidden;
      border: 4px solid #333;
      border-radius: 48% 48% 34% 34%;
      background: linear-gradient(
        to bottom,
        var(--skin) 0 54%,
        var(--suit) 54% 100%
      );
      box-shadow: inset -8px 0 0 #00000012;
    }

    /* แว่นและดวงตา */
    .goggles {
      position: absolute;
      z-index: 5;
      top: 34px;
      left: 50%;
      display: flex;
      align-items: center;
      gap: 5px;
      padding: 5px 7px;
      transform: translateX(-50%);
      border: 5px solid #737b84;
      border-radius: 24px;
      background: #dce4e8;
      box-shadow: 0 2px 3px #0003;
    }

    .eye {
      width: 28px;
      height: 28px;
      display: grid;
      place-items: center;
      border: 2px solid #333;
      border-radius: 50%;
      background: white;
    }

    .eye::after {
      content: "";
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: #27364a;
      box-shadow: 2px -2px 0 2px white;
    }

    .one-eye .goggles {
      gap: 0;
    }

    .one-eye .eye:last-child {
      display: none;
    }

    /* เข็มขัดและตราฮีโร่ */
    .belt {
      position: absolute;
      z-index: 4;
      top: 112px;
      left: 0;
      width: 100%;
      height: 10px;
      background: #262b35;
    }

    .badge {
      position: absolute;
      z-index: 5;
      top: 83px;
      left: 50%;
      width: 32px;
      height: 32px;
      display: grid;
      place-items: center;
      transform: translateX(-50%);
      border: 2px solid #333;
      border-radius: 50%;
      color: #222;
      background: var(--accent);
      font-size: 18px;
      font-weight: 900;
    }

    /* หมวกหรือเครื่องประดับบนศีรษะ */
    .headgear {
      position: absolute;
      z-index: 6;
      top: 9px;
      left: 50%;
      transform: translateX(-50%);
      color: var(--accent);
      font-size: 30px;
      line-height: 1;
      text-shadow: 1px 2px 0 #333;
    }

    /* ขาและรองเท้า */
    .leg {
      position: absolute;
      z-index: 2;
      bottom: 10px;
      width: 24px;
      height: 26px;
      border: 3px solid #333;
      border-radius: 0 0 8px 8px;
      background: var(--suit);
    }

    .leg.left {
      left: 45px;
    }

    .leg.right {
      right: 45px;
    }

    .shoe {
      position: absolute;
      z-index: 3;
      bottom: 3px;
      width: 36px;
      height: 14px;
      border: 3px solid #333;
      border-radius: 12px 12px 7px 7px;
      background: #30343b;
    }

    .shoe.left {
      left: 35px;
    }

    .shoe.right {
      right: 35px;
    }

    .name {
      margin-top: 8px;
      font-weight: 700;
      text-align: center;
    }

    @media (max-width: 700px) {
      .hero-grid {
        grid-template-columns: repeat(3, minmax(130px, 1fr));
      }
    }

    @media (max-width: 480px) {
      .hero-grid {
        grid-template-columns: repeat(2, minmax(130px, 1fr));
      }
    }
  </style>
</head>
<body>
  <h1>ฮีโร่ตัวจิ๋ว 12 สี</h1>
  <p class="subtitle">ทีมซูเปอร์ฮีโร่สีสันสดใส</p>

  <main class="hero-grid">
    <div class="card">
      <div class="hero" style="--skin:#ffd43b; --suit:#e53935; --cape:#b71c1c; --accent:#ffeb3b;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">★</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">✦</div>
      </div>
      <div class="name">เรดสตาร์</div>
    </div>

    <div class="card">
      <div class="hero one-eye" style="--skin:#4fc3f7; --suit:#1565c0; --cape:#0d47a1; --accent:#80deea;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">⚡</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">⌁</div>
      </div>
      <div class="name">บลูโบลต์</div>
    </div>

    <div class="card">
      <div class="hero" style="--skin:#a5d66f; --suit:#2e7d32; --cape:#1b5e20; --accent:#c5e1a5;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">✚</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">♧</div>
      </div>
      <div class="name">กรีนการ์เดียน</div>
    </div>

    <div class="card">
      <div class="hero" style="--skin:#ce93d8; --suit:#6a1b9a; --cape:#4a148c; --accent:#f3e5f5;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">☾</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">✧</div>
      </div>
      <div class="name">พर्पเพิลไนต์</div>
    </div>

    <div class="card">
      <div class="hero one-eye" style="--skin:#ff8a65; --suit:#ef6c00; --cape:#d84315; --accent:#ffe0b2;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">☀</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">⌃</div>
      </div>
      <div class="name">ออเรนจ์แฟลร์</div>
    </div>

    <div class="card">
      <div class="hero" style="--skin:#f48fb1; --suit:#c2185b; --cape:#880e4f; --accent:#fce4ec;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">♥</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">♡</div>
      </div>
      <div class="name">พิงก์พาวเวอร์</div>
    </div>

    <div class="card">
      <div class="hero" style="--skin:#80cbc4; --suit:#00796b; --cape:#004d40; --accent:#e0f2f1;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">≈</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">≋</div>
      </div>
      <div class="name">ทีลไทด์</div>
    </div>

    <div class="card">
      <div class="hero one-eye" style="--skin:#b0bec5; --suit:#455a64; --cape:#263238; --accent:#eceff1;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">⬟</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">⬡</div>
      </div>
      <div class="name">ซิลเวอร์ชิลด์</div>
    </div>

    <div class="card">
      <div class="hero" style="--skin:#fff176; --suit:#f9a825; --cape:#f57f17; --accent:#fff9c4;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">✹</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">☼</div>
      </div>
      <div class="name">โกลด์ซัน</div>
    </div>

    <div class="card">
      <div class="hero" style="--skin:#bcaaa4; --suit:#5d4037; --cape:#3e2723; --accent:#efebe9;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">◆</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">♜</div>
      </div>
      <div class="name">บราวน์ไททัน</div>
    </div>

    <div class="card">
      <div class="hero one-eye" style="--skin:#90caf9; --suit:#283593; --cape:#1a237e; --accent:#e8eaf6;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">❄</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">❋</div>
      </div>
      <div class="name">อินดิโก้ไอซ์</div>
    </div>

    <div class="card">
      <div class="hero" style="--skin:#a5d6a7; --suit:#00695c; --cape:#004d40; --accent:#b2dfdb;">
        <div class="cape"></div><div class="arm left"></div><div class="arm right"></div>
        <div class="leg left"></div><div class="leg right"></div><div class="shoe left"></div><div class="shoe right"></div>
        <div class="body"><div class="belt"></div><div class="badge">☘</div></div>
        <div class="goggles"><div class="eye"></div><div class="eye"></div></div>
        <div class="headgear">♣</div>
      </div>
      <div class="name">มิ้นต์มิสทิก</div>
    </div>
  </main>
</body>
</html>
