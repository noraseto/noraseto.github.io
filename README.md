<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>東京仙台賞櫻 (24 Mar - 7 Apr 2027)｜日系旅遊手帳</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --plum-pink: #E58FA6;
      --deep-berry: #8E354A;
      --soft-blush: #FDF2F5;
      --washi-white: #FFFDFD;
      --pure-white: #FFFFFF;
      --ink-dark: #2C2225;
      --ink-muted: #635358;
      --border-soft: #EBCAD3;
    }

    html {
      scroll-behavior: smooth;
      font-size: 16px;
    }

    body {
      font-family: Calibri, "Noto Sans TC", sans-serif;
      font-size: 16px;
      line-height: 1.65;
      background-color: var(--soft-blush);
      color: var(--ink-dark);
      margin: 0;
      padding: 0;
    }

    /* 手帳純色方格底紋（無漸層） */
    .techo-grid {
      background-color: #FDF2F5;
      background-image:
        linear-gradient(to right, #F5DCE3 1px, transparent 1px),
        linear-gradient(to bottom, #F5DCE3 1px, transparent 1px);
      background-size: 24px 24px;
    }

    /* 柔和彈性交錯進場動畫 */
    @keyframes sakuraPopIn {
      0% {
        opacity: 0;
        transform: translateY(10px) scale(0.985);
      }
      70% {
        opacity: 1;
        transform: translateY(-2px) scale(1.002);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .stagger-card {
      animation: sakuraPopIn 0.34s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    /* 配合裝置減少動態效果設定 */
    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }
      .stagger-card,
      .stagger-card * {
        animation: none !important;
        transition: none !important;
      }
    }

    /* 登機證純色虛線分隔 */
    .boarding-divider {
      border-top: 2px dashed #E58FA6;
    }

    /* 條列點樣式 */
    .point-list {
      list-style-type: none;
      padding-left: 0;
      margin: 0;
    }
    .point-list li {
      position: relative;
      padding-left: 1.25rem;
      margin-bottom: 0.35rem;
    }
    .point-list li::before {
      content: "•";
      position: absolute;
      left: 0.25rem;
      color: #8E354A;
      font-weight: 900;
    }
  </style>
</head>
<body class="techo-grid min-h-screen">

  <!-- 輕量提示訊息區（取代 alert） -->
  <div id="toast-area" class="fixed top-4 right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-xs w-full px-3 sm:px-0"></div>

  <!-- 頂部返回錨點 -->
  <div id="main-menu-anchor"></div>

  <!-- ==================== 頁首標題、原創 SVG 插畫與四大導覽按鈕 ==================== -->
  <header class="max-w-3xl mx-auto pt-4 pb-3 px-4">
    <div class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-6">
      <!-- 頂部標籤列 -->
      <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
        <span class="inline-flex items-center gap-1.5 bg-[#E58FA6] text-white text-sm font-bold px-3.5 py-1 rounded-full">
          <span>🌸</span> 春櫻手繪手帳・15日巡禮
        </span>
        <span class="text-sm font-bold text-[#8E354A] bg-[#FDF2F5] border border-[#EBCAD3] px-3.5 py-1 rounded-full">
          2027/03/24 – 04/07
        </span>
      </div>

      <h1 class="text-2xl sm:text-3xl font-black text-[#2C2225] tracking-tight mb-3">
        東京仙台賞櫻 (24 Mar - 7 Apr 2027)
      </h1>

      <!-- 原創純色向量 SVG 插畫：東京富士山、東京鐵塔、三鷹吉卜力與Sanrio彩虹、仙台伊達政宗騎馬像與瑞鳳殿、梅櫻花瓣 -->
      <div class="bg-[#FFFDFD] border-2 border-[#EBCAD3] rounded-2xl p-2 sm:p-3 mb-4 overflow-hidden">
        <svg viewBox="0 0 800 220" class="w-full h-auto block" role="img" aria-label="東京富士山、東京鐵塔、三鷹吉卜力、Sanrio彩虹與仙台伊達政宗騎馬像、瑞鳳殿賞櫻插畫">
          <!-- 純色和紙背景框 -->
          <rect x="0" y="0" width="800" height="220" rx="14" fill="#FFFDFD" />
          <!-- 遠景純色山丘與地面線 -->
          <path d="M0 185 Q180 165 380 185 T800 180 L800 220 L0 220 Z" fill="#FDF2F5" />
          <line x1="16" y1="188" x2="784" y2="188" stroke="#E58FA6" stroke-width="2.5" stroke-linecap="round" />

          <!-- 左側：富士山（純色） -->
          <g transform="translate(26, 48)">
            <polygon points="85,20 15,140 155,140" fill="#A9CCE3" stroke="#2C2225" stroke-width="2.5" stroke-linejoin="round" />
            <polygon points="85,20 60,62 72,56 85,66 98,55 110,62" fill="#FFFFFF" stroke="#2C2225" stroke-width="2" stroke-linejoin="round" />
          </g>

          <!-- 東京鐵塔（純色） -->
          <g transform="translate(182, 24)">
            <line x1="32" y1="4" x2="32" y2="24" stroke="#E58FA6" stroke-width="3" stroke-linecap="round" />
            <polygon points="32,24 22,74 42,74" fill="#E58FA6" stroke="#2C2225" stroke-width="2" />
            <rect x="19" y="74" width="26" height="10" rx="2" fill="#FFFFFF" stroke="#2C2225" stroke-width="2" />
            <polygon points="21,84 12,130 52,130 43,84" fill="#E58FA6" stroke="#2C2225" stroke-width="2" />
            <rect x="10" y="130" width="44" height="9" rx="2" fill="#FFFFFF" stroke="#2C2225" stroke-width="2" />
            <path d="M12 139 L4 164 L18 164 L26 149 L38 149 L46 164 L60 164 L52 139 Z" fill="#E58FA6" stroke="#2C2225" stroke-width="2" stroke-linejoin="round" />
          </g>

          <!-- 中央偏左：Sanrio 彩虹與吉卜力三鷹小樹屋元素 -->
          <g transform="translate(278, 38)">
            <!-- 純色三層小彩虹 -->
            <path d="M12 110 A58 58 0 0 1 128 110" fill="none" stroke="#E58FA6" stroke-width="7" stroke-linecap="round" />
            <path d="M22 110 A48 48 0 0 1 118 110" fill="none" stroke="#F9E79F" stroke-width="7" stroke-linecap="round" />
            <path d="M32 110 A38 38 0 0 1 108 110" fill="none" stroke="#AED6F1" stroke-width="7" stroke-linecap="round" />
            <!-- 可愛雲朵 -->
            <circle cx="16" cy="114" r="10" fill="#FFFFFF" stroke="#2C2225" stroke-width="2" />
            <circle cx="28" cy="112" r="12" fill="#FFFFFF" stroke="#2C2225" stroke-width="2" />
            <circle cx="122" cy="114" r="10" fill="#FFFFFF" stroke="#2C2225" stroke-width="2" />
            <!-- 吉卜力森系圓頂小屋 -->
            <rect x="52" y="102" width="36" height="46" rx="16" fill="#D5F5E3" stroke="#2C2225" stroke-width="2" />
            <circle cx="70" cy="118" r="6" fill="#FFFFFF" stroke="#2C2225" stroke-width="1.8" />
            <path d="M46 108 Q70 86 94 108" fill="#82E0AA" stroke="#2C2225" stroke-width="2" />
          </g>

          <!-- 中央標題印章（日系手帳貼紙風） -->
          <g transform="translate(425, 42)">
            <rect x="0" y="0" width="124" height="72" rx="14" fill="#FFFFFF" stroke="#8E354A" stroke-width="2.5" />
            <rect x="6" y="6" width="112" height="60" rx="10" fill="none" stroke="#E58FA6" stroke-width="1.5" stroke-dasharray="4 3" />
            <text x="62" y="32" text-anchor="middle" font-size="14" font-weight="900" fill="#8E354A">東京 × 仙台</text>
            <text x="62" y="53" text-anchor="middle" font-size="13" font-weight="700" fill="#2C2225">春櫻漫遊 2027</text>
          </g>

          <!-- 右側偏中：仙台瑞鳳殿（桃山建築屋頂意象） -->
          <g transform="translate(566, 62)">
            <!-- 底座石垣 -->
            <rect x="14" y="102" width="76" height="24" rx="3" fill="#D5D8DC" stroke="#2C2225" stroke-width="2" />
            <!-- 殿身 -->
            <rect x="24" y="72" width="56" height="30" fill="#2C2225" stroke="#2C2225" stroke-width="2" />
            <rect x="34" y="78" width="10" height="18" fill="#F9E79F" />
            <rect x="60" y="78" width="10" height="18" fill="#F9E79F" />
            <!-- 華麗屋頂與金色千鳥破風 -->
            <path d="M8 72 Q52 44 96 72 L86 76 L18 76 Z" fill="#8E354A" stroke="#2C2225" stroke-width="2" stroke-linejoin="round" />
            <polygon points="52,50 40,68 64,68" fill="#F7DC6F" stroke="#2C2225" stroke-width="1.8" />
          </g>

          <!-- 最右側：仙台伊達政宗騎馬像剪影（弦月頭盔） -->
          <g transform="translate(684, 48)">
            <!-- 台座 -->
            <rect x="16" y="114" width="66" height="26" rx="4" fill="#AEB6BF" stroke="#2C2225" stroke-width="2" />
            <!-- 戰馬簡約幾何 -->
            <ellipse cx="48" cy="92" rx="22" ry="11" fill="#2C2225" />
            <line x1="32" y1="100" x2="28" y2="114" stroke="#2C2225" stroke-width="4" stroke-linecap="round" />
            <line x1="42" y1="101" x2="42" y2="114" stroke="#2C2225" stroke-width="4" stroke-linecap="round" />
            <line x1="58" y1="101" x2="62" y2="114" stroke="#2C2225" stroke-width="4" stroke-linecap="round" />
            <path d="M64 88 L76 70 L84 76 L72 92 Z" fill="#2C2225" />
            <!-- 伊達政宗與弦月前立 -->
            <rect x="42" y="64" width="12" height="20" rx="4" fill="#2C2225" />
            <circle cx="48" cy="56" r="7" fill="#2C2225" />
            <path d="M39 48 Q48 58 59 46 Q50 52 39 48 Z" fill="#F7DC6F" stroke="#2C2225" stroke-width="1.2" />
          </g>

          <!-- 飄落五瓣梅花／櫻花花瓣點綴 -->
          <g fill="#E58FA6" stroke="#8E354A" stroke-width="1">
            <circle cx="155" cy="36" r="5" />
            <circle cx="262" cy="28" r="4.5" />
            <circle cx="408" cy="24" r="5.5" />
            <circle cx="556" cy="28" r="4.5" />
            <circle cx="670" cy="24" r="5" />
            <path d="M245 152 Q253 146 257 155 Q248 159 245 152 Z" />
            <path d="M482 146 Q490 140 494 149 Q485 153 482 146 Z" />
            <path d="M642 156 Q650 150 654 159 Q645 163 642 156 Z" />
          </g>
        </svg>
      </div>

      <!-- 四大分類導覽按鈕（隨頁面正常捲動，高度至少 64px，選取中為梅花粉紅底 #E58FA6） -->
      <nav aria-label="主導覽選單" class="grid grid-cols-2 sm:grid-cols-4 gap-3">
        <button type="button" id="tab-btn-overview" onclick="switchTab('overview')"
          class="min-h-[64px] rounded-2xl border-2 px-3 py-2.5 flex flex-col items-center justify-center gap-1 font-bold text-base transition-colors cursor-pointer bg-[#E58FA6] text-white border-[#8E354A]">
          <span class="text-xl leading-none" aria-hidden="true">🧭</span>
          <span>總覽</span>
        </button>

        <button type="button" id="tab-btn-itinerary" onclick="switchTab('itinerary')"
          class="min-h-[64px] rounded-2xl border-2 px-3 py-2.5 flex flex-col items-center justify-center gap-1 font-bold text-base transition-colors cursor-pointer bg-[#FFFFFF] text-[#2C2225] border-[#E58FA6] hover:bg-[#FDF2F5]">
          <span class="text-xl leading-none" aria-hidden="true">🗓️</span>
          <span>每日行程</span>
        </button>

        <button type="button" id="tab-btn-checklist" onclick="switchTab('checklist')"
          class="min-h-[64px] rounded-2xl border-2 px-3 py-2.5 flex flex-col items-center justify-center gap-1 font-bold text-base transition-colors cursor-pointer bg-[#FFFFFF] text-[#2C2225] border-[#E58FA6] hover:bg-[#FDF2F5]">
          <span class="text-xl leading-none" aria-hidden="true">🧳</span>
          <span>行前清單</span>
        </button>

        <button type="button" id="tab-btn-more" onclick="switchTab('more')"
          class="min-h-[64px] rounded-2xl border-2 px-3 py-2.5 flex flex-col items-center justify-center gap-1 font-bold text-base transition-colors cursor-pointer bg-[#FFFFFF] text-[#2C2225] border-[#E58FA6] hover:bg-[#FDF2F5]">
          <span class="text-xl leading-none" aria-hidden="true">📌</span>
          <span>其餘資訊</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- ==================== 主內容區域 ==================== -->
  <main class="max-w-3xl mx-auto px-4 pb-12 space-y-5">

    <!-- ==================== 分頁 1：總覽 ==================== -->
    <section id="panel-overview" class="space-y-5">
      <!-- 出發倒數 / 旅程進行中提醒卡片 -->
      <div id="countdown-card" class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-5">
        <!-- 由 JS 動態生成倒數或進行中提醒 -->
      </div>

      <!-- 模擬旅程日期切換器（方便隨時預覽旅程期間顯示效果） -->
      <div class="bg-[#FFFDFD] border-2 border-[#EBCAD3] rounded-2xl p-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div class="text-base font-bold text-[#8E354A]">🕒 狀態預覽切換</div>
          <div class="flex flex-wrap gap-2">
            <button type="button" id="sim-real-btn" onclick="setSimMode('real')"
              class="px-3.5 py-1.5 rounded-xl text-sm font-bold border-2 border-[#E58FA6] bg-[#E58FA6] text-white cursor-pointer">
              即時倒數模式
            </button>
            <button type="button" id="sim-trip-btn" onclick="setSimMode('during')"
              class="px-3.5 py-1.5 rounded-xl text-sm font-bold border-2 border-[#E58FA6] bg-[#FFFFFF] text-[#2C2225] cursor-pointer">
              模擬旅程中（Day 1）
            </button>
          </div>
        </div>
        <ul class="point-list text-sm text-[#635358] mt-2">
          <li>旅程開始後（2027/03/24 – 04/07），上方看板會自動切換為「目前旅行天數」與「下一個行程提醒」。</li>
        </ul>
      </div>

      <!-- 去程與回程航班登機證卡片 -->
      <div class="space-y-3">
        <h2 class="text-xl font-black text-[#2C2225] flex items-center gap-2">
          <span>✈️</span> <span>航班資訊（登機證）</span>
        </h2>
        <div id="boarding-cards-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 15 天行程總覽速查表（Point Form） -->
      <div class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-5 space-y-3">
        <h2 class="text-xl font-black text-[#2C2225] flex items-center gap-2">
          <span>🌸</span> <span>15 天東京・仙台賞櫻路線總覽</span>
        </h2>
        <div id="overview-days-list" class="space-y-2.5">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 底部返回主選單按鈕 -->
      <div class="pt-2">
        <button type="button" onclick="backToMainMenu()"
          class="w-full min-h-[56px] bg-[#E58FA6] text-white font-bold text-base rounded-2xl border-2 border-[#8E354A] px-4 py-3 cursor-pointer hover:opacity-95">
          ⬆️ 返回主選單
        </button>
      </div>
    </section>

    <!-- ==================== 分頁 2：每日行程（15天獨立按鈕） ==================== -->
    <section id="panel-itinerary" class="hidden space-y-4">
      <!-- 15 天獨立日期選擇按鈕 -->
      <div class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <h2 class="text-lg font-black text-[#2C2225]">📅 選擇旅行日期（共 15 天）</h2>
          <span class="text-sm font-bold text-[#8E354A]">點選查看當日安排</span>
        </div>
        <div id="day-buttons-grid" class="grid grid-cols-3 sm:grid-cols-5 gap-2">
          <!-- 由 JS 動態生成 Day 1 至 Day 15 獨立按鈕 -->
        </div>
      </div>

      <!-- 隨捲動保持可見的每日資訊摘要區（Sticky Header） -->
      <div id="sticky-day-info" class="sticky top-2 z-30 bg-[#FFFFFF] border-2 border-[#8E354A] rounded-3xl p-4">
        <!-- 由 JS 動態渲染天氣、穿搭與指定住宿資訊 -->
      </div>

      <!-- 晴天 / 雨天替代方案切換列 -->
      <div class="bg-[#FFFDFD] border-2 border-[#EBCAD3] rounded-2xl p-3.5 flex flex-wrap items-center justify-between gap-2">
        <div class="flex flex-wrap items-center gap-2">
          <span class="text-base font-bold text-[#2C2225]">行程模式：</span>
          <button type="button" id="btn-weather-sunny" onclick="switchWeatherPlan('sunny')"
            class="px-4 py-2 rounded-xl text-base font-bold border-2 border-[#8E354A] bg-[#E58FA6] text-white cursor-pointer">
            ☀️ 晴天行程
          </button>
          <button type="button" id="btn-weather-rainy" onclick="switchWeatherPlan('rainy')"
            class="px-4 py-2 rounded-xl text-base font-bold border-2 border-[#E58FA6] bg-[#FFFFFF] text-[#2C2225] cursor-pointer">
            ☔ 雨天替代方案
          </button>
        </div>
        <span id="day-done-counter" class="text-sm font-bold text-[#8E354A] bg-[#FDF2F5] px-3 py-1 rounded-full border border-[#EBCAD3]">
          已完成 0 / 0 項
        </span>
      </div>

      <!-- 行程時間軸與景點之間交通指引 -->
      <div id="itinerary-timeline-area" class="space-y-3">
        <!-- 由 JS 動態渲染 -->
      </div>

      <!-- 每日花費紀錄（日圓 JPY 換算港幣 HKD） -->
      <div class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-5 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="text-lg font-black text-[#2C2225]">💴 當日花費紀錄（JPY → HKD）</h3>
          <div class="text-sm font-bold text-[#8E354A]">
            匯率：1 JPY = <span id="itinerary-rate-label">0.0486</span> HKD
          </div>
        </div>

        <ul class="point-list text-base text-[#2C2225]">
          <li>當日花費累計：<strong>¥<span id="day-spend-jpy">0</span></strong>（約 <strong>HK$<span id="day-spend-hkd">0.00</span></strong>）</li>
        </ul>

        <form onsubmit="handleAddDailyExpense(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-2.5">
          <input id="input-exp-name" type="text" required placeholder="項目（如：仙台牛舌定食、瑞鳳殿門票）"
            class="sm:col-span-6 bg-[#FFFDFD] border-2 border-[#EBCAD3] rounded-xl px-3.5 py-2.5 text-base focus:outline-none focus:border-[#E58FA6]" />
          <input id="input-exp-jpy" type="number" required min="1" step="1" placeholder="日圓金額 (JPY)"
            class="sm:col-span-3 bg-[#FFFDFD] border-2 border-[#EBCAD3] rounded-xl px-3.5 py-2.5 text-base focus:outline-none focus:border-[#E58FA6]" />
          <button type="submit"
            class="sm:col-span-3 bg-[#E58FA6] text-white font-bold text-base rounded-xl border-2 border-[#8E354A] px-3 py-2.5 cursor-pointer">
            ＋ 新增花費
          </button>
        </form>

        <div id="day-expense-items" class="space-y-2">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 底部返回主選單按鈕 -->
      <div class="pt-2">
        <button type="button" onclick="backToMainMenu()"
          class="w-full min-h-[56px] bg-[#E58FA6] text-white font-bold text-base rounded-2xl border-2 border-[#8E354A] px-4 py-3 cursor-pointer hover:opacity-95">
          ⬆️ 返回主選單
        </button>
      </div>
    </section>

    <!-- ==================== 分頁 3：行前清單 ==================== -->
    <section id="panel-checklist" class="hidden space-y-5">
      <!-- 準備進度總覽卡片 -->
      <div class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-5 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h2 class="text-xl font-black text-[#2C2225]">🧳 出發前準備進度</h2>
          <span id="prep-progress-text" class="text-base font-black text-[#8E354A]">
            已完成 0 / 0 項（0%）
          </span>
        </div>
        <div class="w-full h-4 bg-[#FDF2F5] rounded-full border-2 border-[#EBCAD3] overflow-hidden">
          <div id="prep-progress-bar" class="h-full bg-[#E58FA6] transition-all duration-300" style="width: 0%;"></div>
        </div>
        <ul class="point-list text-sm text-[#635358]">
          <li>所有勾選與新增項目均自動保存在本機瀏覽器中。</li>
        </ul>
      </div>

      <!-- 行前待辦區塊 -->
      <div class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-5 space-y-3">
        <div class="flex items-center justify-between">
          <h3 class="text-lg font-black text-[#8E354A]">📋 行前待辦</h3>
          <span id="todo-badge" class="text-sm font-bold bg-[#FDF2F5] text-[#8E354A] px-3 py-1 rounded-full border border-[#EBCAD3]">0 / 0</span>
        </div>

        <form onsubmit="handleAddPrepItem(event, 'todo')" class="flex gap-2">
          <input id="input-todo-text" type="text" required placeholder="新增行前待辦（如：預約六義園或餐廳）"
            class="flex-1 bg-[#FFFDFD] border-2 border-[#EBCAD3] rounded-xl px-3.5 py-2.5 text-base focus:outline-none focus:border-[#E58FA6]" />
          <button type="submit"
            class="bg-[#E58FA6] text-white font-bold text-base rounded-xl border-2 border-[#8E354A] px-4 py-2.5 cursor-pointer shrink-0">
            ＋ 新增
          </button>
        </form>

        <div id="list-todo" class="space-y-2">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 行李準備區塊 -->
      <div class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-5 space-y-3">
        <div class="flex items-center justify-between">
          <h3 class="text-lg font-black text-[#8E354A]">🎒 行李準備</h3>
          <span id="packing-badge" class="text-sm font-bold bg-[#FDF2F5] text-[#8E354A] px-3 py-1 rounded-full border border-[#EBCAD3]">0 / 0</span>
        </div>

        <form onsubmit="handleAddPrepItem(event, 'packing')" class="flex gap-2">
          <input id="input-packing-text" type="text" required placeholder="新增行李項目（如：輕羽絨外套、摺疊傘）"
            class="flex-1 bg-[#FFFDFD] border-2 border-[#EBCAD3] rounded-xl px-3.5 py-2.5 text-base focus:outline-none focus:border-[#E58FA6]" />
          <button type="submit"
            class="bg-[#E58FA6] text-white font-bold text-base rounded-xl border-2 border-[#8E354A] px-4 py-2.5 cursor-pointer shrink-0">
            ＋ 新增
          </button>
        </form>

        <div id="list-packing" class="space-y-2">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 底部返回主選單按鈕 -->
      <div class="pt-2">
        <button type="button" onclick="backToMainMenu()"
          class="w-full min-h-[56px] bg-[#E58FA6] text-white font-bold text-base rounded-2xl border-2 border-[#8E354A] px-4 py-3 cursor-pointer hover:opacity-95">
          ⬆️ 返回主選單
        </button>
      </div>
    </section>

    <!-- ==================== 分頁 4：其餘資訊（住宿、伴手禮退稅、緊急速查、總支出） ==================== -->
    <section id="panel-more" class="hidden space-y-5">

      <!-- 1. 住宿速查清單 -->
      <div class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-5 space-y-3">
        <h2 class="text-xl font-black text-[#2C2225]">🏨 住宿清單（全程連住不搬行李）</h2>
        <div id="hotels-list-area" class="space-y-3">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 2. 購物區域伴手禮推薦與退稅提醒 -->
      <div class="bg-[#FDEDEC] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-5 space-y-3">
        <h2 class="text-xl font-black text-[#8E354A]">🛍️ 購物區域伴手禮與退稅提醒</h2>
        <div id="shopping-zones-area" class="space-y-3">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 3. 旅遊與緊急資訊速查區 -->
      <div class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl p-4 sm:p-5 space-y-3">
        <h2 class="text-xl font-black text-[#2C2225]">🆘 旅遊資訊與緊急聯絡速查</h2>
        <div id="emergency-area" class="space-y-3">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 4. 全行程總支出彙整與即時匯率設定 -->
      <div class="bg-[#FEF9E7] border-2 border-[#E6C875] rounded-3xl p-4 sm:p-5 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h2 class="text-xl font-black text-[#2C2225]">💰 全行程總支出彙整</h2>
          <div class="flex items-center gap-2 bg-[#FFFFFF] border border-[#E6C875] rounded-xl px-3 py-1.5">
            <label for="rate-adjust-input" class="text-sm font-bold text-[#2C2225]">1 JPY =</label>
            <input id="rate-adjust-input" type="number" step="0.0001" min="0.001" max="1"
              onchange="updateExchangeRate(this.value)"
              class="w-24 border border-[#E58FA6] rounded-lg px-2 py-0.5 text-base font-bold text-[#8E354A]" />
            <span class="text-sm font-bold text-[#2C2225]">HKD</span>
          </div>
        </div>
        <div id="total-budget-area" class="space-y-3">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 底部返回主選單按鈕 -->
      <div class="pt-2">
        <button type="button" onclick="backToMainMenu()"
          class="w-full min-h-[56px] bg-[#E58FA6] text-white font-bold text-base rounded-2xl border-2 border-[#8E354A] px-4 py-3 cursor-pointer hover:opacity-95">
          ⬆️ 返回主選單
        </button>
      </div>
    </section>

  </main>

  <script>
    /**
     * =========================================================================
     * 集中設定物件：TRIP_DATA（繁體中文註解，方便日後一鍵替換）
     * 整合自試算表《東京仙台賞櫻 (24 Mar - 7 Apr 2027)》：
     * - 包含 3/24 至 4/7 共 15 天完整行程、交通路線與費用、門票區間、
     *   新宿御苑禁酒安檢、哈利波特影城嚴格預約、吉卜力美術館、
     *   千鳥之淵夜櫻、目黑川、仙台榴岡公園、瑞鳳殿、仙台城跡、
     *   三神峯公園、新寺地區、西公園夜櫻、三井 OUTLET PARK 木更津等。
     * - 凡試算表未填寫之欄位皆以 isDemo: true 標註並顯示 [示範資料]。
     * =========================================================================
     */
    const TRIP_DATA = {
      tripName: "東京仙台賞櫻 (24 Mar - 7 Apr 2027)",
      destination: "日本東京・仙台",
      startDate: "2027-03-24",
      endDate: "2027-04-07",
      defaultRateJpyToHkd: 0.0486,

      // 航班資訊（當地時間 HKT / JST(JPT)，計入 +1 小時時差）
      flights: {
        outbound: {
          direction: "去程航班",
          isDemo: true,
          airline: "國泰航空 Cathay Pacific",
          flightNo: "CX504",
          departAirport: "香港國際機場 (HKG)",
          departTerminal: "第 1 航廈 (T1)",
          arriveAirport: "東京成田國際機場 (NRT)",
          arriveTerminal: "第 2 航廈 (T2)",
          departTimeLocal: "2027/03/24（三）09:10 HKT",
          arriveTimeLocal: "2027/03/24（三）14:25 JST (JPT)",
          timezoneNote: "東京比香港快 1 小時（+1 小時時差）",
          flightDuration: "約 4 小時 15 分鐘"
        },
        inbound: {
          direction: "回程航班",
          isDemo: true,
          airline: "國泰航空 Cathay Pacific",
          flightNo: "CX505",
          departAirport: "東京成田國際機場 (NRT)",
          departTerminal: "第 2 航廈 (T2)",
          arriveAirport: "香港國際機場 (HKG)",
          arriveTerminal: "第 1 航廈 (T1)",
          departTimeLocal: "2027/04/07（三）18:00 JST (JPT)",
          arriveTimeLocal: "2027/04/07（三）21:50 HKT",
          timezoneNote: "香港比東京慢 1 小時（-1 小時時差）",
          flightDuration: "約 4 小時 50 分鐘"
        }
      },

      // 全程住宿清單（連住不搬行李）
      hotels: [
        {
          id: "hotel-shinjuku-1",
          stayRange: "3/24（三）– 3/31（三）｜連住 7 晚（Day 1 – Day 7）",
          name: "東橫INN 東京新宿歌舞伎町",
          isDemo: false,
          address: "東京都新宿區歌舞伎町 2-20-15",
          nearestStation: "東新宿站（副都心線・大江戶線）／JR新宿站東口",
          walkTime: "東新宿站步行約 4 分鐘／JR新宿站步行約 12 分鐘",
          checkIn: "15:00（會員 14:00）",
          checkOut: "10:00",
          bookingRef: "TYI-20270324-SJK",
          bookingRefDemo: true,
          mapQuery: "東横INN東京新宿歌舞伎町"
        },
        {
          id: "hotel-sendai-1",
          stayRange: "3/31（三）– 4/4（日）｜連住 4 晚（Day 8 – Day 11）",
          name: "東橫INN 仙台站西口中央",
          isDemo: false,
          address: "宮城縣仙台市青葉區中央 1-1-10",
          nearestStation: "JR仙台站西口／地下鐵仙台站",
          walkTime: "JR仙台站西口步行約 4 分鐘",
          checkIn: "15:00（會員 14:00）",
          checkOut: "10:00",
          bookingRef: "TYI-20270331-SDJ",
          bookingRefDemo: true,
          mapQuery: "東横INN仙台駅西口中央"
        },
        {
          id: "hotel-tokyo-2",
          stayRange: "4/4（日）– 4/7（三）｜連住 3 晚（Day 12 – Day 14）",
          name: "東橫INN 東京新宿歌舞伎町（東京返程連住）",
          isDemo: true,
          address: "東京都新宿區歌舞伎町 2-20-15",
          nearestStation: "東新宿站／JR新宿站",
          walkTime: "東新宿站步行約 4 分鐘",
          checkIn: "15:00",
          checkOut: "10:00",
          bookingRef: "TYI-20270404-SJK2",
          bookingRefDemo: true,
          mapQuery: "東横INN東京新宿歌舞伎町"
        }
      ],

      // 15 天完整每日行程（Day 1 至 Day 15）
      days: [
        {
          day: 1,
          dateStr: "3/24",
          weekday: "週三",
          fullDate: "2027-03-24",
          title: "抵達東京・新宿歌舞伎町入住",
          hotelId: "hotel-shinjuku-1",
          weather: {
            icon: "🌤️",
            low: 8,
            high: 16,
            rain: "20%",
            isDemo: true,
            outfit: [
              "早春東京早晚微涼（8°C–16°C）",
              "建議穿長袖薄針織衫加防風風衣",
              "攜帶輕便摺疊傘備用"
            ]
          },
          sunnyEvents: [
            {
              id: "d1-e1",
              type: "hub",
              time: "14:25 – 16:30",
              title: "東京成田機場抵達 → 搭乘機場交通前往新宿",
              isDemo: true,
              bullets: [
                "辦理入境審查、領取託運行李",
                "領取或儲值 Suica / PASMO 交通卡",
                "搭乘成田特快 N'EX 或利木津巴士前往新宿"
              ],
              mapQuery: "成田国際空港"
            },
            {
              id: "d1-e2",
              type: "hub",
              time: "16:30 – 17:30",
              title: "東橫INN 東京新宿歌舞伎町 辦理入住",
              isDemo: false,
              bullets: [
                "辦理 Check-in 手續（連住 7 晚免搬行李）",
                "放置大件行李並整理隨身賞櫻背包"
              ],
              mapQuery: "東横INN東京新宿歌舞伎町"
            },
            {
              id: "d1-e3",
              type: "food",
              time: "18:30 – 20:00",
              title: "新宿歌舞伎町・思出橫丁晚餐",
              isDemo: true,
              cuisine: "日式串燒／拉麵定食",
              signature: "炭火雞肉串燒拼盤、豚骨醬油拉麵",
              budget: "約 ¥1,500 – ¥2,800（HK$73 – HK$136）",
              bookingTip: "首晚建議選擇翻桌快或免預約餐廳輕鬆用餐",
              mapQuery: "新宿 思い出横丁"
            }
          ],
          rainyEvents: [
            {
              id: "d1-r1",
              type: "hub",
              time: "14:25 – 17:00",
              title: "成田特快 N'EX 直達新宿站（全室內動線）",
              isDemo: true,
              bullets: [
                "雨天優先搭乘鐵道直達新宿站",
                "可經由新宿地下道 Subnade 步行前往東新宿方向"
              ],
              mapQuery: "新宿駅"
            },
            {
              id: "d1-r2",
              type: "food",
              time: "18:30 – 20:00",
              title: "新宿百貨美食街晚餐（Lumine Est / 高島屋）",
              isDemo: true,
              cuisine: "日式洋食／豬排定食",
              signature: "炸豬排定食、漢堡排",
              budget: "約 ¥1,800 – ¥3,000（HK$87 – HK$146）",
              bookingTip: "百貨室內餐廳不受雨天影響，排隊舒適",
              mapQuery: "ルミネエスト新宿"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "成田特快 N'EX／機場巴士",
              direction: "往東京・新宿方向",
              from: "成田機場第 2 航廈",
              to: "JR新宿站",
              duration: "約 85 分鐘",
              fare: "約 ¥3,250（不計入市區交通預算）",
              walkNote: "JR新宿站東口步行約 12 分鐘至飯店"
            },
            {
              afterIndex: 1,
              mode: "全程步行",
              direction: "往新宿站西口・思出橫丁方向",
              from: "東橫INN 東京新宿歌舞伎町",
              to: "新宿思出橫丁",
              duration: "步行約 10 分鐘（距離約 750 公尺）",
              fare: "¥0",
              walkNote: "沿靖國通西行即可抵達"
            }
          ]
        },
        {
          day: 2,
          dateStr: "3/25",
          weekday: "週四",
          fullDate: "2027-03-25",
          title: "新宿御苑賞櫻・明治神宮・表參道",
          hotelId: "hotel-shinjuku-1",
          weather: {
            icon: "🌸",
            low: 9,
            high: 17,
            rain: "15%",
            isDemo: false,
            outfit: [
              "白天陽光溫暖適合賞櫻散步（9°C–17°C）",
              "建議穿好走的運動鞋（本日步行較多）",
              "薄長袖搭配開襟外套方便穿脫"
            ]
          },
          sunnyEvents: [
            {
              id: "d2-e1",
              type: "spot",
              time: "09:30 – 12:00",
              title: "新宿御苑（櫻花盛開名所）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2.5 小時",
              bullets: [
                "開放時間：09:00 – 17:30（18:00 閉園）",
                "門票：¥500（櫻花季高峰建議提前線上預約）",
                "重要規定：園內嚴禁攜帶酒精飲品，入口需檢查隨身包包",
                "日本庭園與英式風景庭園超過 65 種櫻花齊放"
              ],
              mapQuery: "新宿御苑"
            },
            {
              id: "d2-e2",
              type: "spot",
              time: "13:30 – 15:30",
              title: "明治神宮・代代木公園",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2 小時",
              bullets: [
                "門票：免費參觀（文化館寶物殿另計）",
                "參拜東京最具代表性神社，漫步百年森林參道",
                "順遊鄰近代代木公園草坪賞早春櫻花"
              ],
              mapQuery: "明治神宮"
            },
            {
              id: "d2-e3",
              type: "shopping",
              time: "15:30 – 18:30",
              title: "表參道・原宿商圈逛街",
              isDemo: false,
              items: "日系設計師品牌、香氛美妝、聯名潮牌、竹下通可麗餅",
              taxFree: "表參道之丘與大型旗艦店消費滿 ¥5,500（含稅）可享免稅",
              hours: "多數店鋪 11:00 – 20:00",
              bullets: [
                "沿櫸木林蔭大道散步逛街",
                "下午茶推薦體驗表參道人氣鬆餅或精品咖啡"
              ],
              mapQuery: "表参道ヒルズ"
            }
          ],
          rainyEvents: [
            {
              id: "d2-r1",
              type: "spot",
              time: "10:00 – 12:30",
              title: "新宿伊勢丹・高島屋百貨賞春裝與美食街",
              isDemo: true,
              stayDuration: "預計停留 2.5 小時",
              bullets: [
                "雨天替代方案：免淋雨逛新宿旗艦百貨",
                "地下美食街選購櫻花限定和菓子"
              ],
              mapQuery: "伊勢丹 新宿店"
            },
            {
              id: "d2-r2",
              type: "shopping",
              time: "14:00 – 18:30",
              title: "表參道之丘 Omotesando Hills ＆ 東急廣場",
              isDemo: true,
              items: "室内建築空間、選物店、咖啡廳",
              taxFree: "館內免稅櫃檯統一辦理退稅",
              hours: "11:00 – 20:00",
              bullets: [
                "安藤忠雄設計螺旋斜坡建築，全程室內逛街不淋雨"
              ],
              mapQuery: "表参道ヒルズ"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "JR 山手線／東京地下鐵副都心線",
              direction: "往澀谷・原宿方向",
              from: "新宿三丁目站／新宿站",
              to: "明治神宮前站／原宿站",
              duration: "搭乘約 5 分鐘",
              fare: "約 ¥210",
              walkNote: "新宿御苑步行至新宿三丁目站約 5 分鐘；原宿站出站步行 3 分鐘達明治神宮入口"
            },
            {
              afterIndex: 1,
              mode: "全程步行",
              direction: "往表參道大道方向",
              from: "明治神宮南參道口",
              to: "表參道中心區",
              duration: "步行約 10 分鐘（距離約 800 公尺）",
              fare: "¥0",
              walkNote: "經過神宮橋沿表參道林蔭道直行"
            }
          ]
        },
        {
          day: 3,
          dateStr: "3/26",
          weekday: "週五",
          fullDate: "2027-03-26",
          title: "三麗鷗彩虹樂園 Sanrio Puroland 夢幻一日",
          hotelId: "hotel-shinjuku-1",
          weather: {
            icon: "🎀",
            low: 8,
            high: 15,
            rain: "30%",
            isDemo: false,
            outfit: [
              "園區為全室內空調空間，建議洋蔥式穿法",
              "外穿防風外套，內搭可愛拍照色系上衣",
              "適合配戴三麗鷗髮箍拍照"
            ]
          },
          sunnyEvents: [
            {
              id: "d3-e1",
              type: "spot",
              time: "09:30 – 17:30",
              title: "三麗鷗彩虹樂園 Sanrio Puroland",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 7 – 8 小時",
              bullets: [
                "門票：約 ¥3,900 – ¥5,300（依入園日浮動票價，建議提前網上購票並預約來場時間）",
                "必看亮點：奇蹟禮物遊行、Hello Kitty 城堡、美樂蒂＆酷洛米乘船遊",
                "全室內主題樂園，完全不受戶外天氣影響"
              ],
              mapQuery: "サンリオピューロランド"
            },
            {
              id: "d3-e2",
              type: "food",
              time: "12:30 – 13:30",
              title: "園區主題角色餐廳（Character Food Court）",
              isDemo: true,
              cuisine: "日系造型咖哩與甜點",
              signature: "大耳狗藍色咖哩飯、美樂蒂粉紅聖代",
              budget: "約 ¥1,500 – ¥2,400（HK$73 – HK$117）",
              bookingTip: "建議 11:45 前提早入座避開遊行前後用餐尖峰",
              mapQuery: "サンリオピューロランド レストラン"
            },
            {
              id: "d3-e3",
              type: "shopping",
              time: "18:30 – 20:30",
              title: "新宿西口・南口百貨與藥妝採買",
              isDemo: true,
              items: "限定三麗鷗周邊、日本藥妝、零食",
              taxFree: "藥妝店滿 ¥5,500（含稅）現場免稅",
              hours: "10:00 – 21:00",
              bullets: [
                "返回新宿後順道採買日常補給與伴手禮"
              ],
              mapQuery: "新宿駅"
            }
          ],
          rainyEvents: [
            {
              id: "d3-r1",
              type: "spot",
              time: "09:30 – 17:30",
              title: "三麗鷗彩虹樂園 Sanrio Puroland（全室內園區）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 7 – 8 小時",
              bullets: [
                "全室內空調主題樂園，雨天最佳行程首選",
                "從京王多摩中心站步行至園區僅約 5 分鐘"
              ],
              mapQuery: "サンリオピューロランド"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "京王線／京王相模原線（特急・準特急）",
              direction: "往橋本方向",
              from: "京王新宿站",
              to: "京王多摩中心站",
              duration: "搭乘約 30 – 35 分鐘",
              fare: "單程約 ¥360（來回約 ¥720）",
              walkNote: "京王多摩中心站出站步行約 5 分鐘達樂園入口"
            }
          ]
        },
        {
          day: 4,
          dateStr: "3/27",
          weekday: "週六",
          fullDate: "2027-03-27",
          title: "東京哈利波特影城・六義園夜櫻",
          hotelId: "hotel-shinjuku-1",
          weather: {
            icon: "🪄",
            low: 8,
            high: 16,
            rain: "20%",
            isDemo: false,
            outfit: [
              "日間室內影城參觀舒適，夜間六義園賞夜櫻氣溫降至 8°C",
              "務必攜帶保暖外套與圍巾",
              "穿著舒適鞋款應付長距離步行"
            ]
          },
          sunnyEvents: [
            {
              id: "d4-e1",
              type: "spot",
              time: "10:00 – 14:30",
              title: "東京華納兄弟哈利波特影城",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 4 – 4.5 小時",
              bullets: [
                "門票：成人 ¥6,500（嚴格採全預約制，現場無售票，需提早2-3個月官網訂票）",
                "必看場景：霍格華茲大禮堂、9¾月台特快列車、斜角巷、禁忌森林",
                "建議提前 30 分鐘抵達豐島園站並於中庭飲用奶油啤酒"
              ],
              mapQuery: "ワーナー ブラザース スタジオツアー東京"
            },
            {
              id: "d4-e2",
              type: "spot",
              time: "17:30 – 20:00",
              title: "六義園（枝垂櫻與夜櫻點燈）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 1.5 – 2 小時",
              bullets: [
                "門票：¥300（夜間點燈期間部分場次需提前線上購買夜間整理券）",
                "必看絕景：高達 15 公尺的巨大枝垂櫻如粉色瀑布般垂落",
                "夜櫻點燈通常至 21:00（20:30 停止入園）"
              ],
              mapQuery: "六義園"
            },
            {
              id: "d4-e3",
              type: "food",
              time: "20:15 – 21:30",
              title: "駒込站／巢鴨周邊日式晚餐",
              isDemo: true,
              cuisine: "日式定食／烏龍麵",
              signature: "天婦羅蕎麥麵、炭烤魚定食",
              budget: "約 ¥1,400 – ¥2,400（HK$68 – HK$117）",
              bookingTip: "賞完夜櫻後就近於駒込站周邊用餐再搭山手線回新宿",
              mapQuery: "駒込駅"
            }
          ],
          rainyEvents: [
            {
              id: "d4-r1",
              type: "spot",
              time: "10:00 – 15:00",
              title: "東京華納兄弟哈利波特影城（全室內片場）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 4.5 – 5 小時",
              bullets: [
                "全球最大室內哈利波特片場，雨天完全不受影響",
                "可於片場內餐廳享用英式餐點與奶油啤酒"
              ],
              mapQuery: "ワーナー ブラザース スタジオツアー東京"
            },
            {
              id: "d4-r2",
              type: "shopping",
              time: "16:00 – 19:30",
              title: "池袋 Sunshine City 室內商場逛街",
              isDemo: true,
              items: "寶可夢中心旗艦店、扭蛋百貨、日系服飾",
              taxFree: "館內免稅店鋪滿 ¥5,500 可享免稅",
              hours: "10:00 – 20:00",
              bullets: [
                "西武池袋線直達池袋站，雨天改逛大型室內商場"
              ],
              mapQuery: "サンシャインシティ 池袋"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "西武池袋線／都營大江戶線＋JR 山手線",
              direction: "豐島園 → 池袋 → 駒込方向",
              from: "豐島園站",
              to: "JR駒込站",
              duration: "搭乘約 25 – 30 分鐘（含轉乘）",
              fare: "約 ¥420（新宿出發至豐島園約 ¥280）",
              walkNote: "駒込站南口步行約 7 分鐘達六義園正門"
            }
          ]
        },
        {
          day: 5,
          dateStr: "3/28",
          weekday: "週日",
          fullDate: "2027-03-28",
          title: "三鷹之森吉卜力美術館・井之頭恩賜公園・吉祥寺",
          hotelId: "hotel-shinjuku-1",
          weather: {
            icon: "🌳",
            low: 9,
            high: 17,
            rain: "15%",
            isDemo: false,
            outfit: [
              "井之頭公園池畔微風涼爽，建議長袖搭配針織外套",
              "吉祥寺商店街步行逛街為主，穿輕便鞋款"
            ]
          },
          sunnyEvents: [
            {
              id: "d5-e1",
              type: "spot",
              time: "10:00 – 12:30",
              title: "三鷹之森吉卜力美術館",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2.5 小時",
              bullets: [
                "門票：¥1,000（每月 10 日 10:00 開放預售次月門票，需指定場次時間）",
                "必看亮點：屋頂天空之城機器人兵、龍貓售票亭、土星座原創短片",
                "館內禁止拍照攝影，請用心感受手稿與動畫魅力"
              ],
              mapQuery: "三鷹の森ジブリ美術館"
            },
            {
              id: "d5-e2",
              type: "spot",
              time: "12:30 – 14:30",
              title: "井之頭恩賜公園賞櫻",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2 小時",
              bullets: [
                "門票：免費入園（天鵝船另計）",
                "日本賞櫻百選名所，七井橋兩側約 400 棵染井吉野櫻垂映湖面"
              ],
              mapQuery: "井の頭恩賜公園"
            },
            {
              id: "d5-e3",
              type: "food",
              time: "14:30 – 16:30",
              title: "吉祥寺口琴橫丁・人氣和牛美食巡禮",
              isDemo: false,
              cuisine: "街頭小吃／和牛燒肉或漢堡排",
              signature: "SATOU 炸牛肉丸、小笹羊羹、挽肉與米（需抽整理券）",
              budget: "約 ¥1,200 – ¥3,500（HK$58 – HK$170）",
              bookingTip: "SATOU 炸牛肉丸現場排隊即可；熱門餐廳建議提早領整理券",
              mapQuery: "吉祥寺 ハモニカ横丁"
            },
            {
              id: "d5-e4",
              type: "shopping",
              time: "16:30 – 19:30",
              title: "吉祥寺 Sunroad 商店街・雜貨選物巡禮",
              isDemo: false,
              items: "日系生活雜貨、文具、古著服飾、平價藥妝",
              taxFree: "部分藥妝與連鎖店滿 ¥5,500 可享免稅",
              hours: "10:00 – 20:30",
              bullets: [
                "吉祥寺藥妝價格競爭激烈，適合比價採購"
              ],
              mapQuery: "吉祥寺サンロード商店街"
            }
          ],
          rainyEvents: [
            {
              id: "d5-r1",
              type: "spot",
              time: "10:00 – 12:30",
              title: "三鷹之森吉卜力美術館（室內展館）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2.5 小時",
              bullets: [
                "美術館主要展區均在室內，雨天亦可完整參觀",
                "從三鷹站南口可搭乘吉卜力彩繪接駁巴士直達門口"
              ],
              mapQuery: "三鷹の森ジブリ美術館"
            },
            {
              id: "d5-r2",
              type: "shopping",
              time: "13:00 – 19:00",
              title: "吉祥寺 Sunroad 有頂棚商店街 ＆ Kirarina 百貨",
              isDemo: true,
              items: "全天候有頂棚商店街小吃、雜貨、服飾",
              taxFree: "百貨與大型藥妝支援免稅",
              hours: "10:00 – 21:00",
              bullets: [
                "吉祥寺主要商店街設有完整遮雨頂棚，雨天逛街超便利"
              ],
              mapQuery: "キラリナ京王吉祥寺"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "全程步行",
              direction: "穿越井之頭公園往吉祥寺站方向",
              from: "三鷹之森吉卜力美術館",
              to: "井之頭恩賜公園・七井橋",
              duration: "步行約 8 分鐘（距離約 600 公尺）",
              fare: "¥0（新宿至三鷹 JR 中央線約 ¥230）",
              walkNote: "沿玉川上水步道步行即可進入公園腹地"
            },
            {
              afterIndex: 1,
              mode: "全程步行",
              direction: "往吉祥寺站南口・北口商店街",
              from: "井之頭恩賜公園",
              to: "吉祥寺站周邊商店街",
              duration: "步行約 5 分鐘（距離約 400 公尺）",
              fare: "¥0",
              walkNote: "穿過七井橋直行即達吉祥寺商圈"
            }
          ]
        },
        {
          day: 6,
          dateStr: "3/29",
          weekday: "週一",
          fullDate: "2027-03-29",
          title: "上野恩賜公園・阿美橫丁・皇居千鳥之淵夜櫻",
          hotelId: "hotel-shinjuku-1",
          weather: {
            icon: "🌸",
            low: 10,
            high: 18,
            rain: "15%",
            isDemo: false,
            outfit: [
              "白天氣溫回升至 18°C，建議薄長袖配輕便外套",
              "夜間千鳥之淵護城河畔風大，請加穿防風外套"
            ]
          },
          sunnyEvents: [
            {
              id: "d6-e1",
              type: "spot",
              time: "09:30 – 12:00",
              title: "上野恩賜公園（櫻花大道）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2.5 小時",
              bullets: [
                "門票：免費入園",
                "東京最經典賞櫻聖地，超過 800 棵櫻花沿中央大道盛開",
                "可順遊不忍池辯天堂與清水觀音堂"
              ],
              mapQuery: "上野恩賜公園"
            },
            {
              id: "d6-e2",
              type: "food",
              time: "12:00 – 14:30",
              title: "上野阿美橫丁商店街（午餐＆採買）",
              isDemo: false,
              cuisine: "海鮮丼／鐵火丼／街頭小吃",
              signature: "皆川海鮮丼、二木的菓子伴手禮、志村商店巧克力",
              budget: "約 ¥1,200 – ¥2,500（HK$58 – HK$122）",
              bookingTip: "多數為現金交易攤位與平價食堂，建議備妥日圓小鈔",
              mapQuery: "アメヤ横丁 上野"
            },
            {
              id: "d6-e3",
              type: "spot",
              time: "17:30 – 20:30",
              title: "皇居千鳥之淵綠道（夜櫻絕景）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2 – 2.5 小時",
              bullets: [
                "門票：免費散步（夜間划船排隊人潮極多，建議以綠道漫步賞夜櫻為主）",
                "沿皇居護城河約 700 公尺櫻花隧道倒映水面，被譽為東京最夢幻夜櫻"
              ],
              mapQuery: "千鳥ヶ淵緑道"
            }
          ],
          rainyEvents: [
            {
              id: "d6-r1",
              type: "spot",
              time: "10:00 – 13:00",
              title: "東京國立博物館／國立科學博物館（上野公園內）",
              isDemo: true,
              stayDuration: "預計停留 3 小時",
              bullets: [
                "雨天替代方案：深度參觀上野公園內世界級博物館",
                "館內建築宏偉且常設展豐富"
              ],
              mapQuery: "東京国立博物館"
            },
            {
              id: "d6-r2",
              type: "shopping",
              time: "13:30 – 18:30",
              title: "上野阿美橫丁 ＆ 多慶屋（TAKEYA）免稅採買",
              isDemo: true,
              items: "二木的菓子、日本零食、家電、藥妝",
              taxFree: "多慶屋與二木的菓子（指定館別）支援滿 ¥5,500 免稅",
              hours: "10:00 – 20:00",
              bullets: [
                "部分路段有高架橋遮蔽，適合集中採購伴手禮"
              ],
              mapQuery: "多慶屋 御徒町"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "全程步行",
              direction: "出公園不忍口往高架橋下商店街",
              from: "上野恩賜公園",
              to: "阿美橫丁商店街",
              duration: "步行約 5 分鐘（距離約 350 公尺）",
              fare: "¥0（新宿至上野 JR 山手線約 ¥210）",
              walkNote: "過馬路即達阿美橫丁入口"
            },
            {
              afterIndex: 1,
              mode: "東京地下鐵銀座線／半藏門線",
              direction: "上野 → 三越前 → 九段下方向",
              from: "上野站",
              to: "九段下站（2號出口）",
              duration: "搭乘約 15 – 20 分鐘（含轉乘）",
              fare: "約 ¥210",
              walkNote: "九段下站 2 號出口步行約 5 分鐘達千鳥之淵綠道入口"
            }
          ]
        },
        {
          day: 7,
          dateStr: "3/30",
          weekday: "週二",
          fullDate: "2027-03-30",
          title: "三井 OUTLET PARK 木更津・目黑川夜櫻",
          hotelId: "hotel-shinjuku-1",
          weather: {
            icon: "🛍️",
            low: 10,
            high: 18,
            rain: "20%",
            isDemo: false,
            outfit: [
              "木更津海灣微風較強，建議穿防風外套",
              "方便試穿的輕便服裝與舒適運動鞋"
            ]
          },
          sunnyEvents: [
            {
              id: "d7-e1",
              type: "shopping",
              time: "10:00 – 15:30",
              title: "三井 OUTLET PARK 木更津（全日購物）",
              mustGo: true,
              isDemo: false,
              items: "日系服飾（BEAMS、UNITED ARROWS）、運動品牌、精品包款、廚具雜貨",
              taxFree: "園區多數店鋪支援免稅，先至服務台領取外國旅客優惠券",
              hours: "10:00 – 20:00",
              bullets: [
                "關東最大規模 Outlet 之一，超過 300 間店鋪",
                "建議提前確認返程高速巴士時刻表"
              ],
              mapQuery: "三井アウトレットパーク 木更津"
            },
            {
              id: "d7-e2",
              type: "spot",
              time: "17:30 – 20:00",
              title: "目黑川櫻花大道（中目黑夜櫻）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2 小時",
              bullets: [
                "門票：免費參觀",
                "約 800 棵櫻花沿目黑川兩岸交織成粉色拱門，夜間雪洞燈籠點亮極具氛圍"
              ],
              mapQuery: "目黒川 桜並木 中目黒"
            },
            {
              id: "d7-e3",
              type: "food",
              time: "19:30 – 21:00",
              title: "中目黑高架下・咖啡與居酒屋晚餐",
              isDemo: true,
              cuisine: "創意居酒屋／義式料理／精品咖啡",
              signature: "Onibus Coffee 咖啡、窯烤披薩或日式串燒",
              budget: "約 ¥2,000 – ¥3,800（HK$97 – HK$185）",
              bookingTip: "櫻花季中目黑餐廳極熱門，建議提前線上訂位",
              mapQuery: "中目黒高架下"
            }
          ],
          rainyEvents: [
            {
              id: "d7-r1",
              type: "shopping",
              time: "10:00 – 16:30",
              title: "三井 OUTLET PARK 木更津（走廊設有遮雨棚）",
              mustGo: true,
              isDemo: false,
              items: "精品、運動休閒、日系品牌",
              taxFree: "滿 ¥5,500（含稅）現場免稅",
              hours: "10:00 – 20:00",
              bullets: [
                "Outlet 購物廊道多數設有遮雨棚，雨天仍可順暢逛街"
              ],
              mapQuery: "三井アウトレットパーク 木更津"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "高速巴士（經東京灣跨海公路）",
              direction: "木更津 → 新宿／澀谷方向",
              from: "三井 OUTLET PARK 木更津巴士站",
              to: "新宿高速巴士總站（轉乘副都心線至中目黑）",
              duration: "巴士約 55 分鐘＋地下鐵約 10 分鐘",
              fare: "高速巴士單程約 ¥1,400（來回約 ¥2,800）",
              walkNote: "中目黑站出站步行 1 分鐘即達目黑川河畔"
            }
          ]
        },
        {
          day: 8,
          dateStr: "3/31",
          weekday: "週三",
          fullDate: "2027-03-31",
          title: "移動日：東京 → 東北新幹線前往仙台・榴岡公園",
          hotelId: "hotel-sendai-1",
          weather: {
            icon: "🚄",
            low: 5,
            high: 14,
            rain: "20%",
            isDemo: false,
            outfit: [
              "仙台氣溫比東京低約 3–5°C（5°C–14°C）",
              "建議穿著輕羽絨或厚針織外套，注意早晚保暖"
            ]
          },
          sunnyEvents: [
            {
              id: "d8-e1",
              type: "hub",
              time: "09:00 – 12:30",
              title: "東橫INN 新宿退房 → 搭乘東北新幹線前往仙台",
              isDemo: false,
              bullets: [
                "10:00 前完成新宿退房，前往東京站或上野站轉乘東北新幹線（隼號 Hayabusa 全車指定席）",
                "東京至仙台車程約 1 小時 30 分鐘，抵達後先至東橫INN 仙台站西口中央寄放行李"
              ],
              mapQuery: "仙台駅"
            },
            {
              id: "d8-e2",
              type: "food",
              time: "12:30 – 14:00",
              title: "仙台站「牛舌通（牛たん通り）」午餐",
              mustGo: true,
              isDemo: false,
              cuisine: "仙台炭烤厚切牛舌定食",
              signature: "善治郎／利久／伊達牛舌厚切牛舌定食（附麥飯與牛尾湯）",
              budget: "約 ¥2,200 – ¥3,500（HK$107 – HK$170）",
              bookingTip: "位於 JR 仙台站 3 樓牛舌通，建議 12:00 前或 13:30 後錯峰排隊",
              mapQuery: "仙台駅 牛たん通り"
            },
            {
              id: "d8-e3",
              type: "spot",
              time: "14:30 – 17:00",
              title: "榴岡公園（仙台知名枝垂櫻名所）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2 小時",
              bullets: [
                "門票：免費入園",
                "仙台最代表性賞櫻公園，園內約 360 棵枝垂櫻與染井吉野櫻盛開"
              ],
              mapQuery: "榴岡公園 仙台"
            }
          ],
          rainyEvents: [
            {
              id: "d8-r1",
              type: "hub",
              time: "09:00 – 12:30",
              title: "東北新幹線移動：東京 → 仙台站",
              isDemo: false,
              bullets: [
                "抵達仙台站後可由站內連通動線前往 S-PAL 商場與飯店"
              ],
              mapQuery: "仙台駅"
            },
            {
              id: "d8-r2",
              type: "shopping",
              time: "14:00 – 18:00",
              title: "仙台站 S-PAL 商場 ＆ 商店街逛街",
              isDemo: true,
              items: "仙台銘菓萩之月、毛豆甜點、日系服飾",
              taxFree: "S-PAL 指定櫃位滿 ¥5,500 可享免稅",
              hours: "10:00 – 20:00",
              bullets: [
                "與 JR 仙台站直結，雨天完全免淋雨"
              ],
              mapQuery: "エスパル仙台"
            }
          ],
          transitions: [
            {
              afterIndex: 1,
              mode: "JR 仙石線（或步行）",
              direction: "往石卷・多賀城方向",
              from: "JR仙台站",
              to: "JR榴岡站（2號出口）",
              duration: "搭乘約 3 分鐘（或從仙台站東口步行約 15 分鐘）",
              fare: "單程 ¥150（來回約 ¥300）",
              walkNote: "JR榴岡站 2 號出口步行約 3 分鐘即達公園入口"
            }
          ]
        },
        {
          day: 9,
          dateStr: "4/1",
          weekday: "週四",
          fullDate: "2027-04-01",
          title: "仙台歷史文化巡禮：瑞鳳殿・仙台城跡・仙台東照宮",
          hotelId: "hotel-sendai-1",
          weather: {
            icon: "🏯",
            low: 5,
            high: 15,
            rain: "20%",
            isDemo: false,
            outfit: [
              "瑞鳳殿與仙台城跡皆有坡道與石階，務必穿抓地力佳的步鞋",
              "山上風較涼，建議防風外套"
            ]
          },
          sunnyEvents: [
            {
              id: "d9-e1",
              type: "spot",
              time: "09:30 – 11:30",
              title: "瑞鳳殿（伊達政宗靈廟）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 1.5 – 2 小時",
              bullets: [
                "門票：成人 ¥550（出示盧葡兒仙台一日券可享折扣）",
                "桃山文化華麗建築代表，杉木參道莊嚴清幽"
              ],
              mapQuery: "瑞鳳殿 仙台"
            },
            {
              id: "d9-e2",
              type: "spot",
              time: "12:00 – 14:30",
              title: "仙台城跡（青葉城跡・伊達政宗騎馬像）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2 小時",
              bullets: [
                "門票：園區免費參觀（青葉城資料展示館另計）",
                "必看：伊達政宗公騎馬像與俯瞰仙台市區及廣瀨川全景",
                "可於城跡內飲食區品嚐毛豆奶昔（ずんだシェイク）"
              ],
              mapQuery: "仙台城跡"
            },
            {
              id: "d9-e3",
              type: "spot",
              time: "15:15 – 17:00",
              title: "仙台東照宮（春日櫻花參道）",
              mustGo: false,
              isDemo: false,
              stayDuration: "預計停留 1.5 小時",
              bullets: [
                "門票：免費參拜",
                "國家重要文化財，境內櫻花與石燈籠相互映襯"
              ],
              mapQuery: "仙台東照宮"
            }
          ],
          rainyEvents: [
            {
              id: "d9-r1",
              type: "spot",
              time: "10:00 – 12:30",
              title: "仙台市博物館／青葉城資料展示館（[示範資料]）",
              isDemo: true,
              stayDuration: "預計停留 2 小時",
              bullets: [
                "雨天替代方案：室內深入了解伊達政宗與仙台藩歷史"
              ],
              mapQuery: "仙台市博物館"
            },
            {
              id: "d9-r2",
              type: "shopping",
              time: "14:00 – 18:00",
              title: "仙台一番町・Clis Road 有頂棚商店街逛街",
              isDemo: true,
              items: "仙台名產、藥妝、咖啡廳",
              taxFree: "大型藥妝店支援免稅",
              hours: "10:00 – 20:00",
              bullets: [
                "仙台市中心擁有超長有頂棚商店街，雨天散步購物最輕鬆"
              ],
              mapQuery: "クリスロード商店街 仙台"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "盧葡兒仙台觀光巴士（Loople Sendai）",
              direction: "瑞鳳殿前 → 仙台城跡方向",
              from: "瑞鳳殿前巴士站",
              to: "仙台城跡巴士站",
              duration: "搭乘約 15 分鐘（建議購買盧葡兒仙台一日券 ¥630）",
              fare: "單程 ¥260（一日券 ¥630）",
              walkNote: "瑞鳳殿參道石階較陡，上下坡步行約 10 分鐘"
            },
            {
              afterIndex: 1,
              mode: "盧葡兒仙台巴士＋JR 仙山線",
              direction: "仙台城跡 → 仙台站 → 東照宮站",
              from: "仙台城跡",
              to: "JR東照宮站",
              duration: "巴士約 25 分鐘＋JR 電車約 4 分鐘",
              fare: "JR 單程 ¥150",
              walkNote: "JR東照宮站出站步行約 5 分鐘達仙台東照宮"
            }
          ]
        },
        {
          day: 10,
          dateStr: "4/2",
          weekday: "週五",
          fullDate: "2027-04-02",
          title: "三神峯公園櫻花海・新寺地區古寺巡禮・西公園夜櫻",
          hotelId: "hotel-sendai-1",
          weather: {
            icon: "🌸",
            low: 6,
            high: 16,
            rain: "15%",
            isDemo: false,
            outfit: [
              "日間陽光和煦適合公園野餐賞櫻",
              "晚間西公園賞夜櫻氣溫下降，建議攜帶保暖外套"
            ]
          },
          sunnyEvents: [
            {
              id: "d10-e1",
              type: "spot",
              time: "09:30 – 12:00",
              title: "三神峯公園（約 750 棵多品種櫻花）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2 – 2.5 小時",
              bullets: [
                "門票：免費入園",
                "仙台市內櫻花數量最多的公園，不同品種接力綻放"
              ],
              mapQuery: "三神峯公園 仙台"
            },
            {
              id: "d10-e2",
              type: "spot",
              time: "13:30 – 16:00",
              title: "新寺地區古寺賞櫻（松音寺・洞林寺）",
              mustGo: false,
              isDemo: false,
              stayDuration: "預計停留 2 小時",
              bullets: [
                "門票：免費參拜",
                "仙台站東側歷史寺町區，松音寺與洞林寺古剎與櫻花相映清幽雅致"
              ],
              mapQuery: "新寺 仙台 松音寺"
            },
            {
              id: "d10-e3",
              type: "spot",
              time: "17:30 – 20:00",
              title: "西公園（櫻岡公園夜櫻）",
              mustGo: true,
              isDemo: false,
              stayDuration: "預計停留 2 小時",
              bullets: [
                "門票：免費入園",
                "歷史悠久的仙台賞櫻名所，櫻花季期間有燈籠點燈與屋台小吃"
              ],
              mapQuery: "西公園 仙台"
            }
          ],
          rainyEvents: [
            {
              id: "d10-r1",
              type: "spot",
              time: "10:30 – 14:30",
              title: "仙台媒體中心 Sendai Mediatheque ＆ 定禪寺通",
              isDemo: true,
              stayDuration: "預計停留 2.5 小時",
              bullets: [
                "伊東豐雄設計代表作，雨天適合在玻璃建築內閱讀與欣賞展覽"
              ],
              mapQuery: "せんだいメディアテーク"
            },
            {
              id: "d10-r2",
              type: "food",
              time: "17:30 – 19:30",
              title: "仙台國分町／一番町居酒屋晚餐（[示範資料]）",
              isDemo: true,
              cuisine: "宮城鄉土料理／海鮮炭烤",
              signature: "烤笹魚板、宮城清酒、炙燒牛舌",
              budget: "約 ¥2,500 – ¥4,000（HK$122 – HK$194）",
              bookingTip: "週五夜晚建議提前預約座位",
              mapQuery: "一番町 仙台 夕食"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "仙台市營巴士＋地下鐵東西線",
              direction: "長町南／西多賀 → 仙台站 → 連坊站",
              from: "三神峯公園",
              to: "新寺地區（松音寺・洞林寺）",
              duration: "搭乘約 35 – 40 分鐘（含轉乘）",
              fare: "約 ¥460（本日地下鐵與巴士合計約 ¥520）",
              walkNote: "地下鐵東西線連坊站步行約 7 分鐘至松音寺"
            },
            {
              afterIndex: 1,
              mode: "仙台地下鐵東西線",
              direction: "往八木山動物公園方向",
              from: "連坊站／宮城野通站",
              to: "大町西公園站",
              duration: "搭乘約 6 分鐘",
              fare: "單程 ¥210",
              walkNote: "大町西公園站西 1 出口步行 1 分鐘即達西公園"
            }
          ]
        },
        {
          day: 11,
          dateStr: "4/3",
          weekday: "週六",
          fullDate: "2027-04-03",
          title: "仙台近郊松島灣遊船 ＆ 市區伴手禮採買",
          hotelId: "hotel-sendai-1",
          weather: {
            icon: "⛵",
            low: 6,
            high: 15,
            rain: "20%",
            isDemo: true,
            outfit: [
              "松島海灣甲板海風較涼，務必穿防風外套",
              "舒適防滑鞋款"
            ]
          },
          sunnyEvents: [
            {
              id: "d11-e1",
              type: "spot",
              time: "09:30 – 13:00",
              title: "日本三景・松島灣遊船 ＆ 五大堂・瑞嚴寺",
              mustGo: true,
              isDemo: true,
              stayDuration: "預計停留 3.5 小時",
              bullets: [
                "JR 仙石線自仙台站直達松島海岸站約 40 分鐘",
                "搭乘松島灣觀光遊船欣賞 260 餘座松島奇岩小島",
                "品嚐現烤松島牡蠣與魚板 DIY"
              ],
              mapQuery: "松島海岸駅"
            },
            {
              id: "d11-e2",
              type: "shopping",
              time: "15:00 – 19:00",
              title: "仙台站前購物（PARCO・AER・藥妝＆萩之月）",
              isDemo: true,
              items: "菓匠三全「萩之月」、毛豆麻糬、東北清酒、藥妝",
              taxFree: "仙台 PARCO 與大型藥妝店滿 ¥5,500 可享免稅",
              hours: "10:00 – 20:30",
              bullets: [
                "明日返回東京，今晚於仙台站周邊集中採買東北限定伴手禮"
              ],
              mapQuery: "仙台パルコ"
            }
          ],
          rainyEvents: [
            {
              id: "d11-r1",
              type: "spot",
              time: "10:00 – 13:30",
              title: "仙台海洋森林水族館（[示範資料]）",
              isDemo: true,
              stayDuration: "預計停留 3 小時",
              bullets: [
                "雨天替代方案：全室內大型水族館與海豚表演"
              ],
              mapQuery: "仙台うみの杜水族館"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "JR 仙石線",
              direction: "往青葉通・仙台方向",
              from: "JR松島海岸站",
              to: "JR仙台站",
              duration: "搭乘約 40 分鐘",
              fare: "單程 ¥420（來回約 ¥840）",
              walkNote: "松島海岸站步行至遊船碼頭約 6 分鐘"
            }
          ]
        },
        {
          day: 12,
          dateStr: "4/4",
          weekday: "週日",
          fullDate: "2027-04-04",
          title: "移動日：仙台 → 東北新幹線返回東京・淺草隅田公園",
          hotelId: "hotel-tokyo-2",
          weather: {
            icon: "🗼",
            low: 10,
            high: 18,
            rain: "20%",
            isDemo: true,
            outfit: [
              "返回東京氣溫回暖（10°C–18°C）",
              "建議薄長袖加輕便風衣"
            ]
          },
          sunnyEvents: [
            {
              id: "d12-e1",
              type: "hub",
              time: "09:30 – 12:00",
              title: "東橫INN 仙台退房 → 搭乘東北新幹線返回東京",
              isDemo: true,
              bullets: [
                "10:00 前完成退房，搭乘東北新幹線返回東京",
                "前往東京住宿寄放行李"
              ],
              mapQuery: "東京駅"
            },
            {
              id: "d12-e2",
              type: "spot",
              time: "14:00 – 17:30",
              title: "淺草寺・隅田公園賞晚櫻 ＆ 遠眺晴空塔",
              mustGo: true,
              isDemo: true,
              stayDuration: "預計停留 3 小時",
              bullets: [
                "門票：免費參觀",
                "隅田川兩岸櫻花與東京晴空塔同框經典畫面"
              ],
              mapQuery: "隅田公園 浅草"
            }
          ],
          rainyEvents: [
            {
              id: "d12-r1",
              type: "shopping",
              time: "14:00 – 18:30",
              title: "東京晴空塔城 Tokyo Solamachi 室內逛街（[示範資料]）",
              isDemo: true,
              items: "晴空塔限定伴手禮、角色專賣店、展望台",
              taxFree: "館內免稅櫃檯統一辦理退稅",
              hours: "10:00 – 21:00",
              bullets: [
                "押上站直結全室內大型商場，雨天逛街用餐超便利"
              ],
              mapQuery: "東京ソラマチ"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "東京地下鐵銀座線／都營淺草線",
              direction: "往淺草方向",
              from: "新宿／東京站",
              to: "淺草站",
              duration: "搭乘約 25 – 35 分鐘",
              fare: "約 ¥250",
              walkNote: "淺草站步行約 5 分鐘達雷門與隅田公園"
            }
          ]
        },
        {
          day: 13,
          dateStr: "4/5",
          weekday: "週一",
          fullDate: "2027-04-05",
          title: "東京鐵塔・芝公園・六本木國立新美術館",
          hotelId: "hotel-tokyo-2",
          weather: {
            icon: "🗼",
            low: 11,
            high: 19,
            rain: "15%",
            isDemo: true,
            outfit: [
              "春暖舒適（11°C–19°C），薄長袖搭配輕薄外套即可"
            ]
          },
          sunnyEvents: [
            {
              id: "d13-e1",
              type: "spot",
              time: "10:00 – 12:30",
              title: "芝公園・增上寺（東京鐵塔與春櫻同框）",
              mustGo: true,
              isDemo: true,
              stayDuration: "預計停留 2 小時",
              bullets: [
                "門票：公園與寺院免費參觀（東京鐵塔展望台另計）",
                "拍攝紅色東京鐵塔與粉白櫻花經典角度"
              ],
              mapQuery: "芝公園 東京タワー"
            },
            {
              id: "d13-e2",
              type: "spot",
              time: "14:00 – 17:00",
              title: "六本木之丘・毛利庭園・國立新美術館",
              mustGo: false,
              isDemo: true,
              stayDuration: "預計停留 3 小時",
              bullets: [
                "欣賞波浪形玻璃帷幕建築與特展",
                "六本木櫻花坂與毛利庭園散步"
              ],
              mapQuery: "国立新美術館"
            }
          ],
          rainyEvents: [
            {
              id: "d13-r1",
              type: "spot",
              time: "11:00 – 16:30",
              title: "國立新美術館 ＆ 東京中城 Tokyo Midtown 室內藝文日",
              isDemo: true,
              stayDuration: "預計停留 4 小時",
              bullets: [
                "乃木坂站直結美術館，全程室內看展與品嚐法式甜點"
              ],
              mapQuery: "東京ミッドタウン 六本木"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "都營大江戶線",
              direction: "往六本木・新宿方向",
              from: "赤羽橋站",
              to: "六本木站",
              duration: "搭乘約 6 分鐘",
              fare: "單程 ¥180",
              walkNote: "六本木站步行約 5 分鐘達六本木之丘"
            }
          ]
        },
        {
          day: 14,
          dateStr: "4/6",
          weekday: "週二",
          fullDate: "2027-04-06",
          title: "銀座旗艦百貨・東京車站一番街・最後採買衝刺",
          hotelId: "hotel-tokyo-2",
          weather: {
            icon: "🎁",
            low: 11,
            high: 19,
            rain: "20%",
            isDemo: true,
            outfit: [
              "逛街為主建議穿最舒適的鞋款，預留行李收納空間"
            ]
          },
          sunnyEvents: [
            {
              id: "d14-e1",
              type: "shopping",
              time: "10:30 – 15:30",
              title: "銀座 GINZA SIX・Uniqlo 銀座旗艦店・伊東屋文具",
              mustGo: true,
              isDemo: true,
              items: "日系精品、聯名服飾、日本頂級文具、百貨伴手禮",
              taxFree: "百貨與旗艦店消費滿 ¥5,500（含稅）現場免稅",
              hours: "10:30 – 20:30",
              bullets: [
                "GINZA SIX 屋頂花園可免費俯瞰銀座街景"
              ],
              mapQuery: "GINZA SIX"
            },
            {
              id: "d14-e2",
              type: "shopping",
              time: "16:00 – 19:30",
              title: "東京車站一番街・東京動漫人物街・伴手禮巡禮",
              isDemo: true,
              items: "NY Perfect Cheese、東京香蕉、吉伊卡哇／寶可夢商店",
              taxFree: "東京車站指定免稅櫃檯集中辦理",
              hours: "10:00 – 20:30",
              bullets: [
                "返程前最後補齊所有親友伴手禮與動漫周邊"
              ],
              mapQuery: "東京駅一番街"
            }
          ],
          rainyEvents: [
            {
              id: "d14-r1",
              type: "shopping",
              time: "10:30 – 19:30",
              title: "銀座地下通道連通東京車站全室內購物日",
              isDemo: true,
              items: "銀座三越、松屋銀座、東京車站八重洲地下街",
              taxFree: "各百貨免稅櫃檯辦理",
              hours: "10:00 – 20:30",
              bullets: [
                "銀座與東京車站地下街相連，完全無需撐傘即可逛一整天"
              ],
              mapQuery: "銀座三越"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "東京地下鐵丸之內線（或步行）",
              direction: "往池袋・東京站方向",
              from: "銀座站",
              to: "東京站",
              duration: "搭乘約 3 分鐘（或步行約 15 分鐘）",
              fare: "單程 ¥180",
              walkNote: "依指標前往東京車站八重洲口一番街"
            }
          ]
        },
        {
          day: 15,
          dateStr: "4/7",
          weekday: "週三",
          fullDate: "2027-04-07",
          title: "返程日：新宿退房 → 東京成田機場返回香港",
          hotelId: "hotel-tokyo-2",
          weather: {
            icon: "✈️",
            low: 11,
            high: 18,
            rain: "20%",
            isDemo: true,
            outfit: [
              "機場與機艙冷氣較涼，建議洋蔥式穿搭便於穿脫"
            ]
          },
          sunnyEvents: [
            {
              id: "d15-e1",
              type: "hub",
              time: "10:00 – 14:30",
              title: "飯店退房 → 前往東京成田機場 (NRT)",
              isDemo: true,
              bullets: [
                "10:00 前確認房內無遺留物品並完成退房",
                "確認免稅商品密封袋與託運行李重量",
                "建議於起飛前 3 小時（15:00 前）抵達成田機場第 2 航廈"
              ],
              mapQuery: "成田国際空港 第2ターミナル"
            },
            {
              id: "d15-e2",
              type: "shopping",
              time: "15:30 – 17:30",
              title: "成田機場免稅店最後補貨（Fa-So-La / AKIHABARA）",
              isDemo: true,
              items: "Royce 生巧克力、白色戀人、東京芭娜娜、日本清酒",
              taxFree: "出境後免稅店直接享免稅價格",
              hours: "依航班時段營業",
              bullets: [
                "過海關安檢後購買之免稅零食可直接手提上機"
              ],
              mapQuery: "成田空港 免税店"
            },
            {
              id: "d15-e3",
              type: "hub",
              time: "18:00 – 21:50",
              title: "搭乘回程航班 CX505 返回香港 (HKG)",
              isDemo: true,
              bullets: [
                "18:00 JST (JPT) 起飛 → 21:50 HKT 抵達香港（飛行約 4 小時 50 分鐘）",
                "圓滿結束 15 天東京・仙台賞櫻旅程"
              ],
              mapQuery: "香港國際機場"
            }
          ],
          rainyEvents: [
            {
              id: "d15-r1",
              type: "hub",
              time: "12:30 – 18:00",
              title: "搭乘成田特快 N'EX 直達機場航廈候機",
              isDemo: true,
              bullets: [
                "全室內轉乘動線，提早抵達機場逛免稅店與用餐"
              ],
              mapQuery: "成田国際空港"
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "成田特快 N'EX／機場巴士",
              direction: "往成田機場方向",
              from: "JR新宿站",
              to: "成田機場第 2 航廈",
              duration: "約 85 分鐘",
              fare: "約 ¥3,250",
              walkNote: "下車即為航廈出境大廳"
            }
          ]
        }
      ],

      // 出發前準備清單預設項目
      defaultPrep: {
        todo: [
          { id: "td-1", text: "預約東京哈利波特影城門票（嚴格預約制，現場無售票）", done: false, isDemo: false },
          { id: "td-2", text: "預約三鷹之森吉卜力美術館門票（每月10日10:00開賣次月票）", done: false, isDemo: false },
          { id: "td-3", text: "預約三麗鷗彩虹樂園門票與入園時段", done: false, isDemo: false },
          { id: "td-4", text: "確認新宿御苑櫻花季入園預約（記住禁帶酒精飲品）", done: false, isDemo: false },
          { id: "td-5", text: "預訂東北新幹線（東京 ↔ 仙台）指定席車票", done: false, isDemo: true },
          { id: "td-6", text: "填寫 Visit Japan Web 入境與海關申報 QR Code", done: false, isDemo: true },
          { id: "td-7", text: "投保海外旅遊醫療與不便險（保留英文保單電子檔）", done: false, isDemo: true }
        ],
        packing: [
          { id: "pk-1", text: "護照正本（免稅購物與飯店入住必須隨身攜帶）", done: false, isDemo: false },
          { id: "pk-2", text: "日圓現鈔（阿美橫丁、寺廟門票及部分餐廳僅收現金）", done: false, isDemo: false },
          { id: "pk-3", text: "Suica / PASMO 交通卡（或綁定 Apple Pay / Google Pay）", done: false, isDemo: false },
          { id: "pk-4", text: "洋蔥式春裝：薄長袖、針織開襟衫、輕羽絨或防風外套（仙台 5°C–15°C）", done: false, isDemo: false },
          { id: "pk-5", text: "耐走舒適運動鞋（每日賞櫻與逛街步數較多）", done: false, isDemo: false },
          { id: "pk-6", text: "輕便摺疊傘、行動電源（標示 Wh 容量需隨身攜帶）", done: false, isDemo: true }
        ]
      },

      // 其餘資訊：購物區域伴手禮與退稅提醒
      shoppingGuides: [
        {
          zone: "新宿・表參道・吉祥寺",
          isDemo: false,
          souvenirs: [
            "新宿百貨地下美食街櫻花限定和菓子、西點禮盒",
            "表參道香氛美妝、設計師品牌聯名商品",
            "吉祥寺平價藥妝（Sunroad 商店街比價採購）"
          ],
          taxFree: [
            "同一天同一店鋪消費滿 ¥5,500（含稅）可享 10% 消費稅免稅",
            "辦理退稅必須出示護照正本（不接受影本或照片）"
          ]
        },
        {
          zone: "上野阿美橫丁",
          isDemo: false,
          souvenirs: [
            "二木的菓子（日本各地零食、抹茶點心批發價）",
            "志村商店巧克力、干貝乾貨與茶葉"
          ],
          taxFree: [
            "阿美橫丁多數路邊攤位為現金含稅價，大型店鋪（如二木的菓子指定館、多慶屋）滿 ¥5,500 可辦免稅"
          ]
        },
        {
          zone: "三井 OUTLET PARK 木更津",
          isDemo: false,
          souvenirs: [
            "日系服飾品牌、運動鞋款、精品包款與廚具雜貨"
          ],
          taxFree: [
            "入園先至綜合服務台出示護照領取外國旅客專屬折扣券",
            "各品牌店鋪結帳時直接出示護照辦理免稅"
          ]
        },
        {
          zone: "仙台站・一番町商店街",
          isDemo: false,
          souvenirs: [
            "菓匠三全「萩之月」卡士達蛋糕、喜久水庵毛豆大福",
            "真空包裝仙台厚切牛舌、阿部蒲鉾店魚板、宮城縣清酒"
          ],
          taxFree: [
            "仙台站 S-PAL 商場與 PARCO 設有多間免稅專櫃，購買消耗品（食品、藥妝）封袋後離境前請勿拆封"
          ]
        }
      ],

      // 其餘資訊：旅遊與緊急資訊速查
      emergencyDirectory: {
        reservations: [
          { item: "東京哈利波特影城（嚴格預約制）", code: "WBST-20270327-881", isDemo: true },
          { item: "三鷹之森吉卜力美術館（指定場次）", code: "GHIBLI-20270328-1000", isDemo: true },
          { item: "三麗鷗彩虹樂園（來場預約）", code: "SANRIO-20270326-402", isDemo: true },
          { item: "新宿御苑（櫻花季入園預約）", code: "GYOEN-20270325-0930", isDemo: true }
        ],
        insurance: [
          "保險公司名稱：[示範資料] 安心海外旅遊綜合保險",
          "保單編號：[示範資料] TRV-2027-HKG-99812",
          "24 小時海外急難救助專線：[示範資料] +852-2888-0000"
        ],
        hotlines: [
          { name: "日本警察局（報警／遺失物品）", phone: "110" },
          { name: "日本消防與救護車（急救／火警）", phone: "119" },
          { name: "JNTO 日本政府觀光局旅客熱線（24小時多語言）", phone: "050-3816-2787" }
        ]
      },

      // 全行程預算基準（整合試算表《行程表》底部數據）
      budgetBase: {
        cityTransit11DaysJpy: 10400,    // 試算表：11天交通總預估 10,400 日圓
        ticketsMinJpy: 13250,            // 試算表：門票總費用區間低標 13,250 日圓
        ticketsMaxJpy: 17150,            // 試算表：門票總費用區間高標 17,150 日圓
        shinkansenRoundTripJpy: 22820    // 東北新幹線東京↔仙台往返指定席估算 [示範資料]
      }
    };

    // ==================== 狀態管理與 LocalStorage ====================
    const STATE_KEY = "tokyo_sendai_sakura_2027_v1";

    let state = {
      activeTab: "overview",
      simMode: "real", // 'real' | 'during'
      selectedDay: 1,
      weatherPlan: "sunny", // 'sunny' | 'rainy'
      rateJpyToHkd: TRIP_DATA.defaultRateJpyToHkd,
      notes: {},         // { [eventId]: string }
      doneEvents: {},    // { [eventId]: boolean }
      dailyExpenses: {}, // { [dayNum]: [ { id, name, jpy } ] }
      prep: {
        todo: JSON.parse(JSON.stringify(TRIP_DATA.defaultPrep.todo)),
        packing: JSON.parse(JSON.stringify(TRIP_DATA.defaultPrep.packing))
      }
    };

    let countdownTimerId = null;

    function loadState() {
      try {
        const saved = localStorage.getItem(STATE_KEY);
        if (!saved) return;
        const parsed = JSON.parse(saved);
        state = {
          ...state,
          ...parsed,
          rateJpyToHkd: Number(parsed.rateJpyToHkd) > 0 ? Number(parsed.rateJpyToHkd) : TRIP_DATA.defaultRateJpyToHkd,
          notes: parsed.notes || {},
          doneEvents: parsed.doneEvents || {},
          dailyExpenses: parsed.dailyExpenses || {},
          prep: {
            todo: Array.isArray(parsed.prep?.todo) ? parsed.prep.todo : JSON.parse(JSON.stringify(TRIP_DATA.defaultPrep.todo)),
            packing: Array.isArray(parsed.prep?.packing) ? parsed.prep.packing : JSON.parse(JSON.stringify(TRIP_DATA.defaultPrep.packing))
          }
        };
      } catch (e) {
        console.warn("讀取儲存資料失敗：", e);
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STATE_KEY, JSON.stringify(state));
      } catch (e) {
        console.warn("儲存資料失敗：", e);
      }
    }

    function showToast(msg) {
      const box = document.getElementById("toast-area");
      if (!box) return;
      const el = document.createElement("div");
      el.className = "bg-[#8E354A] text-white text-sm font-bold px-4 py-2.5 rounded-2xl border-2 border-[#FFFFFF] stagger-card";
      el.textContent = msg;
      box.appendChild(el);
      setTimeout(() => el.remove(), 2500);
    }

    function toHkd(jpy) {
      return (Number(jpy || 0) * Number(state.rateJpyToHkd || TRIP_DATA.defaultRateJpyToHkd)).toFixed(2);
    }

    function renderDemoTag(isDemo) {
      if (!isDemo) return "";
      return `<span class="inline-block text-xs font-bold bg-[#FDF2F5] text-[#8E354A] border border-[#E58FA6] px-2 py-0.5 rounded-full ml-1.5 align-middle">[示範資料]</span>`;
    }

    function getMapLink(query) {
      return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(query)}`;
    }

    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    // ==================== 導覽與分頁切換 ====================
    function switchTab(tabName) {
      state.activeTab = tabName;
      saveState();

      const tabs = ["overview", "itinerary", "checklist", "more"];
      tabs.forEach((key) => {
        const panel = document.getElementById(`panel-${key}`);
        const btn = document.getElementById(`tab-btn-${key}`);
        if (panel) {
          panel.classList.toggle("hidden", key !== tabName);
        }
        if (btn) {
          if (key === tabName) {
            btn.className = "min-h-[64px] rounded-2xl border-2 px-3 py-2.5 flex flex-col items-center justify-center gap-1 font-bold text-base transition-colors cursor-pointer bg-[#E58FA6] text-white border-[#8E354A]";
          } else {
            btn.className = "min-h-[64px] rounded-2xl border-2 px-3 py-2.5 flex flex-col items-center justify-center gap-1 font-bold text-base transition-colors cursor-pointer bg-[#FFFFFF] text-[#2C2225] border-[#E58FA6] hover:bg-[#FDF2F5]";
          }
        }
      });

      if (tabName === "overview") renderOverview();
      if (tabName === "itinerary") renderItinerary();
      if (tabName === "checklist") renderChecklist();
      if (tabName === "more") renderMoreInfo();

      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function backToMainMenu() {
      const el = document.getElementById("main-menu-anchor");
      if (el) {
        el.scrollIntoView({ behavior: "smooth" });
      } else {
        window.scrollTo({ top: 0, behavior: "smooth" });
      }
    }

    function updateExchangeRate(val) {
      const num = parseFloat(val);
      if (!isNaN(num) && num > 0) {
        state.rateJpyToHkd = num;
        saveState();
        if (state.activeTab === "itinerary") renderDailyExpenses();
        if (state.activeTab === "more") renderTotalBudget();
        showToast(`已更新匯率：1 JPY = ${num} HKD`);
      }
    }

    // ==================== 一、總覽頁 ====================
    function setSimMode(mode) {
      state.simMode = mode;
      saveState();
      updateSimButtons();
      renderCountdownCard();
    }

    function updateSimButtons() {
      const realBtn = document.getElementById("sim-real-btn");
      const tripBtn = document.getElementById("sim-trip-btn");
      if (!realBtn || !tripBtn) return;

      if (state.simMode === "real") {
        realBtn.className = "px-3.5 py-1.5 rounded-xl text-sm font-bold border-2 border-[#E58FA6] bg-[#E58FA6] text-white cursor-pointer";
        tripBtn.className = "px-3.5 py-1.5 rounded-xl text-sm font-bold border-2 border-[#E58FA6] bg-[#FFFFFF] text-[#2C2225] cursor-pointer";
      } else {
        tripBtn.className = "px-3.5 py-1.5 rounded-xl text-sm font-bold border-2 border-[#E58FA6] bg-[#E58FA6] text-white cursor-pointer";
        realBtn.className = "px-3.5 py-1.5 rounded-xl text-sm font-bold border-2 border-[#E58FA6] bg-[#FFFFFF] text-[#2C2225] cursor-pointer";
      }
    }

    function renderOverview() {
      updateSimButtons();
      renderCountdownCard();
      renderBoardingCards();
      renderOverviewDaysList();
    }

    function renderCountdownCard() {
      const card = document.getElementById("countdown-card");
      if (!card) return;

      const tripStart = new Date("2027-03-24T09:10:00+08:00");
      const tripEnd = new Date("2027-04-07T23:59:59+09:00");
      const now = new Date();

      const isSimulatedDuring = state.simMode === "during";
      const isActuallyDuring = now >= tripStart && now <= tripEnd;

      if (isSimulatedDuring || isActuallyDuring) {
        let dayIndex = 1;
        if (isActuallyDuring && !isSimulatedDuring) {
          dayIndex = Math.min(15, Math.max(1, Math.floor((now - new Date("2027-03-24T00:00:00+09:00")) / 86400000) + 1));
        }
        const dayData = TRIP_DATA.days.find((d) => d.day === dayIndex) || TRIP_DATA.days[0];
        const nextEv = dayData.sunnyEvents[0];

        card.innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <span class="bg-[#E58FA6] text-white text-sm font-bold px-3.5 py-1 rounded-full">
              🌸 旅程進行中・第 ${dayIndex} 天（共 15 天）
            </span>
            <span class="text-sm font-bold text-[#8E354A]">${dayData.dateStr}（${dayData.weekday}）</span>
          </div>
          <div class="text-xl sm:text-2xl font-black text-[#2C2225] mb-2">
            今日主題：${dayData.title}
          </div>
          <ul class="point-list text-base text-[#2C2225]">
            <li>下一個行程提醒：<strong>${nextEv ? `${nextEv.time}｜${nextEv.title}` : dayData.title}</strong></li>
            <li>今日天氣：${dayData.weather.icon} ${dayData.weather.low}°C – ${dayData.weather.high}°C（降雨機率 ${dayData.weather.rain}）</li>
          </ul>
        `;
        return;
      }

      if (now < tripStart) {
        const diff = tripStart - now;
        const days = Math.floor(diff / (1000 * 60 * 60 * 24));
        const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
        const mins = Math.floor((diff / (1000 * 60)) % 60);
        const secs = Math.floor((diff / 1000) % 60);

        card.innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <span class="bg-[#8E354A] text-white text-sm font-bold px-3.5 py-1 rounded-full">
              ⏳ 出發倒數計時
            </span>
            <span class="text-sm font-bold text-[#635358]">出發日：2027/03/24（三）</span>
          </div>
          <div class="text-2xl sm:text-3xl font-black text-[#8E354A] my-2">
            ${days} 天 ${String(hours).padStart(2, "0")} 時 ${String(mins).padStart(2, "0")} 分 ${String(secs).padStart(2, "0")} 秒
          </div>
          <ul class="point-list text-base text-[#2C2225]">
            <li>目的地：日本東京（Day 1–7）→ 仙台（Day 8–11）→ 東京（Day 12–15）</li>
            <li>全程共 15 天 14 晚賞櫻巡禮</li>
          </ul>
        `;
      } else {
        card.innerHTML = `
          <div class="text-lg font-black text-[#8E354A] mb-1">📖 東京仙台賞櫻（24 Mar - 7 Apr 2027）旅遊紀錄</div>
          <ul class="point-list text-base text-[#2C2225]">
            <li>共 15 天完整行程、交通與花費明細已整理於各分頁中。</li>
          </ul>
        `;
      }
    }

    function renderBoardingCards() {
      const container = document.getElementById("boarding-cards-grid");
      if (!container) return;

      const list = [TRIP_DATA.flights.outbound, TRIP_DATA.flights.inbound];
      container.innerHTML = list.map((f) => `
        <article class="bg-[#FFFFFF] border-2 border-[#E58FA6] rounded-3xl overflow-hidden">
          <div class="bg-[#E58FA6] text-white px-4 py-2.5 flex items-center justify-between">
            <span class="font-black text-base">${f.direction}｜${f.flightNo}</span>
            <span class="text-sm font-bold bg-[#FFFFFF] text-[#8E354A] px-2.5 py-0.5 rounded-full">
              ${f.flightDuration}
            </span>
          </div>
          <div class="p-4 space-y-2">
            <div class="text-base font-bold text-[#2C2225]">
              ${f.airline}${renderDemoTag(f.isDemo)}
            </div>
            <ul class="point-list text-base text-[#2C2225]">
              <li>出發機場：${f.departAirport}（${f.departTerminal}）</li>
              <li>抵達機場：${f.arriveAirport}（${f.arriveTerminal}）</li>
            </ul>
            <div class="boarding-divider pt-2.5">
              <ul class="point-list text-base text-[#2C2225]">
                <li>起飛時間：<strong>${f.departTimeLocal}</strong></li>
                <li>抵達時間：<strong>${f.arriveTimeLocal}</strong></li>
                <li>時差說明：${f.timezoneNote}</li>
              </ul>
            </div>
          </div>
        </article>
      `).join("");
    }

    function renderOverviewDaysList() {
      const container = document.getElementById("overview-days-list");
      if (!container) return;

      container.innerHTML = TRIP_DATA.days.map((d) => `
        <div class="flex flex-wrap items-center justify-between gap-2 bg-[#FFFDFD] border border-[#EBCAD3] rounded-2xl px-3.5 py-2.5">
          <div class="text-base">
            <span class="font-black text-[#8E354A]">Day ${d.day}（${d.dateStr} ${d.weekday}）</span>
            <span class="text-[#2C2225] ml-1">${d.title}</span>
          </div>
          <button type="button" onclick="jumpToDay(${d.day})"
            class="text-sm font-bold bg-[#FDF2F5] text-[#8E354A] border border-[#E58FA6] px-3 py-1 rounded-xl cursor-pointer hover:bg-[#E58FA6] hover:text-white">
            查看當天 →
          </button>
        </div>
      `).join("");
    }

    function jumpToDay(dayNum) {
      state.selectedDay = dayNum;
      saveState();
      switchTab("itinerary");
    }

    // ==================== 二、每日行程頁 ====================
    function renderItinerary() {
      renderDayButtons();
      renderStickyDayInfo();
      updateWeatherButtons();
      renderTimeline();
      renderDailyExpenses();
    }

    function renderDayButtons() {
      const grid = document.getElementById("day-buttons-grid");
      if (!grid) return;

      grid.innerHTML = TRIP_DATA.days.map((d) => {
        const active = d.day === state.selectedDay;
        return `
          <button type="button" onclick="selectDay(${d.day})"
            class="min-h-[64px] rounded-2xl border-2 px-2 py-2 flex flex-col items-center justify-center transition-colors cursor-pointer ${
              active
                ? "bg-[#E58FA6] text-white border-[#8E354A]"
                : "bg-[#FFFDFD] text-[#2C2225] border-[#EBCAD3] hover:border-[#E58FA6]"
            }">
            <span class="text-xs font-bold opacity-90">Day ${d.day}</span>
            <span class="text-base font-black leading-tight">${d.dateStr}</span>
            <span class="text-xs font-bold">${d.weekday}</span>
          </button>
        `;
      }).join("");
    }

    function selectDay(dayNum) {
      state.selectedDay = dayNum;
      saveState();
      renderItinerary();
    }

    function renderStickyDayInfo() {
      const box = document.getElementById("sticky-day-info");
      if (!box) return;

      const dayObj = TRIP_DATA.days.find((d) => d.day === state.selectedDay) || TRIP_DATA.days[0];
      const hotel = TRIP_DATA.hotels.find((h) => h.id === dayObj.hotelId) || TRIP_DATA.hotels[0];

      box.innerHTML = `
        <div class="flex flex-wrap items-center justify-between gap-2 pb-2 mb-2.5 border-b border-[#EBCAD3]">
          <div class="text-lg font-black text-[#8E354A]">
            Day ${dayObj.day}｜${dayObj.dateStr}（${dayObj.weekday}）
          </div>
          <div class="text-base font-bold text-[#2C2225]">${dayObj.title}</div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-base">
          <!-- 天氣摘要 -->
          <div class="bg-[#FDF2F5] border border-[#EBCAD3] rounded-2xl p-3">
            <div class="font-black text-[#8E354A] mb-1">
              ${dayObj.weather.icon} 天氣與穿搭${renderDemoTag(dayObj.weather.isDemo)}
            </div>
            <ul class="point-list text-sm text-[#2C2225]">
              <li>氣溫：${dayObj.weather.low}°C – ${dayObj.weather.high}°C（降雨機率 ${dayObj.weather.rain}）</li>
              ${dayObj.weather.outfit.map((o) => `<li>${escapeHtml(o)}</li>`).join("")}
            </ul>
          </div>

          <!-- 指定住宿摘要 -->
          <div class="bg-[#FDF2F5] border border-[#EBCAD3] rounded-2xl p-3">
            <div class="flex items-start justify-between gap-2 mb-1">
              <div class="font-black text-[#2C2225]">
                🏨 ${hotel.name}${renderDemoTag(hotel.isDemo)}
              </div>
              <a href="${getMapLink(hotel.mapQuery)}" target="_blank" rel="noopener noreferrer"
                class="shrink-0 bg-[#E58FA6] text-white text-xs font-bold px-2.5 py-1 rounded-xl border border-[#8E354A]">
                📍 地圖
              </a>
            </div>
            <ul class="point-list text-sm text-[#2C2225]">
              <li>地址：${hotel.address}</li>
              <li>鄰近車站：${hotel.nearestStation}</li>
            </ul>
          </div>
        </div>
      `;
    }

    function switchWeatherPlan(plan) {
      state.weatherPlan = plan;
      saveState();
      updateWeatherButtons();
      renderTimeline();
    }

    function updateWeatherButtons() {
      const sBtn = document.getElementById("btn-weather-sunny");
      const rBtn = document.getElementById("btn-weather-rainy");
      if (!sBtn || !rBtn) return;

      if (state.weatherPlan === "sunny") {
        sBtn.className = "px-4 py-2 rounded-xl text-base font-bold border-2 border-[#8E354A] bg-[#E58FA6] text-white cursor-pointer";
        rBtn.className = "px-4 py-2 rounded-xl text-base font-bold border-2 border-[#E58FA6] bg-[#FFFFFF] text-[#2C2225] cursor-pointer";
      } else {
        rBtn.className = "px-4 py-2 rounded-xl text-base font-bold border-2 border-[#8E354A] bg-[#E58FA6] text-white cursor-pointer";
        sBtn.className = "px-4 py-2 rounded-xl text-base font-bold border-2 border-[#E58FA6] bg-[#FFFFFF] text-[#2C2225] cursor-pointer";
      }
    }

    function renderTimeline() {
      const area = document.getElementById("itinerary-timeline-area");
      const counter = document.getElementById("day-done-counter");
      if (!area) return;

      const dayObj = TRIP_DATA.days.find((d) => d.day === state.selectedDay) || TRIP_DATA.days[0];
      const events = state.weatherPlan === "rainy" ? dayObj.rainyEvents : dayObj.sunnyEvents;

      const doneNum = events.filter((e) => !!state.doneEvents[e.id]).length;
      if (counter) counter.textContent = `已完成 ${doneNum} / ${events.length} 項`;

      const styleMap = {
        spot: {
          cardBg: "bg-[#EBF5FB] border-[#AED6F1]",
          badgeBg: "bg-[#2E86C1] text-white",
          badgeLabel: "觀光景點"
        },
        food: {
          cardBg: "bg-[#FEF9E7] border-[#F9E79F]",
          badgeBg: "bg-[#B7950B] text-white",
          badgeLabel: "美食餐廳"
        },
        shopping: {
          cardBg: "bg-[#FDEDEC] border-[#F5B7B1]",
          badgeBg: "bg-[#E58FA6] text-white",
          badgeLabel: "購物行程"
        },
        hub: {
          cardBg: "bg-[#F4F6F7] border-[#D5D8DC]",
          badgeBg: "bg-[#566573] text-white",
          badgeLabel: "交通／飯店"
        }
      };

      const blocks = [];

      events.forEach((ev, idx) => {
        const st = styleMap[ev.type] || styleMap.hub;
        const isDone = !!state.doneEvents[ev.id];
        const savedNote = state.notes[ev.id] || "";
        const delayMs = Math.min(idx * 50, 300);

        let detailPoints = [];
        if (ev.type === "spot") {
          if (ev.stayDuration) detailPoints.push(`預計停留時間：${ev.stayDuration}`);
        } else if (ev.type === "food") {
          if (ev.cuisine) detailPoints.push(`料理類型：${ev.cuisine}`);
          if (ev.signature) detailPoints.push(`招牌菜色：${ev.signature}`);
          if (ev.budget) detailPoints.push(`預算參考：${ev.budget}`);
          if (ev.bookingTip) detailPoints.push(`訂位建議：${ev.bookingTip}`);
        } else if (ev.type === "shopping") {
          if (ev.items) detailPoints.push(`推薦商品：${ev.items}`);
          if (ev.hours) detailPoints.push(`營業時間：${ev.hours}`);
          if (ev.taxFree) detailPoints.push(`退稅資訊：${ev.taxFree}`);
        }

        if (Array.isArray(ev.bullets)) {
          detailPoints = detailPoints.concat(ev.bullets);
        }

        blocks.push(`
          <article style="animation-delay: ${delayMs}ms;"
            class="stagger-card border-2 rounded-3xl p-4 sm:p-5 ${st.cardBg} ${isDone ? "opacity-75" : ""}">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-sm font-bold px-3 py-0.5 rounded-full ${st.badgeBg}">${st.badgeLabel}</span>
                <span class="text-sm font-bold bg-[#FFFFFF] text-[#2C2225] border border-[#EBCAD3] px-3 py-0.5 rounded-full">
                  ${ev.time}
                </span>
                ${ev.mustGo ? `<span class="text-sm font-black bg-[#8E354A] text-white px-3 py-0.5 rounded-full">⭐ 必去</span>` : ""}
                ${renderDemoTag(ev.isDemo)}
              </div>

              <label class="inline-flex items-center gap-1.5 bg-[#FFFFFF] border border-[#E58FA6] px-3 py-1 rounded-xl text-sm font-bold cursor-pointer select-none">
                <input type="checkbox" ${isDone ? "checked" : ""} onchange="toggleEventStatus('${ev.id}')"
                  class="w-4 h-4 accent-[#E58FA6] cursor-pointer" />
                <span>${isDone ? "已完成" : "完成打勾"}</span>
              </label>
            </div>

            <h3 class="text-lg sm:text-xl font-black text-[#2C2225] mb-2 ${isDone ? "line-through" : ""}">
              ${ev.title}
            </h3>

            <ul class="point-list text-base text-[#2C2225]">
              ${detailPoints.map((pt) => `<li>${escapeHtml(pt)}</li>`).join("")}
            </ul>

            <!-- 個人備註空格 + Google 地圖按鈕 -->
            <div class="mt-3 pt-3 border-t border-[#2C2225]/15 space-y-2.5">
              <div>
                <label for="note-${ev.id}" class="block text-sm font-bold text-[#8E354A] mb-1">
                  📝 個人備註（自動儲存）：
                </label>
                <input id="note-${ev.id}" type="text" value="${escapeHtml(savedNote)}"
                  onchange="saveEventNote('${ev.id}', this.value)"
                  placeholder="輸入備註（例如：集合時間、想買清單、訂位編號）"
                  class="w-full bg-[#FFFFFF] border-2 border-[#EBCAD3] rounded-xl px-3 py-2 text-base text-[#2C2225] focus:outline-none focus:border-[#E58FA6]" />
              </div>

              ${ev.mapQuery ? `
                <div class="flex justify-end">
                  <a href="${getMapLink(ev.mapQuery)}" target="_blank" rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 bg-[#FFFFFF] hover:bg-[#E58FA6] hover:text-white text-[#8E354A] border-2 border-[#E58FA6] text-sm font-bold px-3.5 py-1.5 rounded-xl transition-colors">
                    <span>📍 Google 地圖</span>
                  </a>
                </div>
              ` : ""}
            </div>
          </article>
        `);

        // 相鄰行程卡片之間的交通指引
        if (state.weatherPlan === "sunny" && Array.isArray(dayObj.transitions)) {
          const tr = dayObj.transitions.find((t) => t.afterIndex === idx);
          if (tr) {
            blocks.push(`
              <div class="mx-2 sm:mx-6 bg-[#FFFFFF] border-l-4 border-[#E58FA6] border-y border-r border-[#EBCAD3] rounded-r-2xl p-3.5">
                <div class="text-base font-black text-[#8E354A] mb-1">
                  🚆 交通指引｜${tr.mode}
                </div>
                <ul class="point-list text-sm text-[#2C2225]">
                  <li>路線方向：${tr.direction}</li>
                  <li>出發 → 抵達：${tr.from} → ${tr.to}</li>
                  <li>預估時間與費用：${tr.duration}（${tr.fare}）</li>
                  <li>步行／轉乘提示：${tr.walkNote}</li>
                </ul>
              </div>
            `);
          }
        }
      });

      area.innerHTML = blocks.join("");
    }

    function toggleEventStatus(evId) {
      state.doneEvents[evId] = !state.doneEvents[evId];
      saveState();
      renderTimeline();
    }

    function saveEventNote(evId, val) {
      state.notes[evId] = val;
      saveState();
      showToast("已儲存備註");
    }

    function handleAddDailyExpense(e) {
      e.preventDefault();
      const nameInput = document.getElementById("input-exp-name");
      const jpyInput = document.getElementById("input-exp-jpy");
      const name = (nameInput?.value || "").trim();
      const jpy = parseInt(jpyInput?.value || "0", 10);
      if (!name || isNaN(jpy) || jpy <= 0) return;

      const key = String(state.selectedDay);
      if (!Array.isArray(state.dailyExpenses[key])) {
        state.dailyExpenses[key] = [];
      }
      state.dailyExpenses[key].push({
        id: "exp-" + Date.now(),
        name,
        jpy
      });

      if (nameInput) nameInput.value = "";
      if (jpyInput) jpyInput.value = "";
      saveState();
      renderDailyExpenses();
      showToast(`已記錄 ¥${jpy.toLocaleString()}`);
    }

    function removeDailyExpense(expId) {
      const key = String(state.selectedDay);
      state.dailyExpenses[key] = (state.dailyExpenses[key] || []).filter((x) => x.id !== expId);
      saveState();
      renderDailyExpenses();
    }

    function renderDailyExpenses() {
      const rateLabel = document.getElementById("itinerary-rate-label");
      const jpySpan = document.getElementById("day-spend-jpy");
      const hkdSpan = document.getElementById("day-spend-hkd");
      const listBox = document.getElementById("day-expense-items");

      if (rateLabel) rateLabel.textContent = state.rateJpyToHkd;

      const key = String(state.selectedDay);
      const list = state.dailyExpenses[key] || [];
      const sumJpy = list.reduce((acc, item) => acc + Number(item.jpy || 0), 0);

      if (jpySpan) jpySpan.textContent = sumJpy.toLocaleString();
      if (hkdSpan) hkdSpan.textContent = toHkd(sumJpy);

      if (!listBox) return;
      if (list.length === 0) {
        listBox.innerHTML = `<div class="text-sm text-[#635358]">尚無當日花費紀錄。</div>`;
        return;
      }

      listBox.innerHTML = list.map((item) => `
        <div class="flex items-center justify-between gap-2 bg-[#FFFDFD] border border-[#EBCAD3] rounded-xl px-3.5 py-2 text-base">
          <span>• ${escapeHtml(item.name)}</span>
          <div class="flex items-center gap-3 shrink-0">
            <span class="font-bold text-[#8E354A]">¥${Number(item.jpy).toLocaleString()}（HK$${toHkd(item.jpy)}）</span>
            <button type="button" onclick="removeDailyExpense('${item.id}')"
              class="text-sm font-bold text-[#635358] hover:text-[#8E354A] cursor-pointer">
              移除
            </button>
          </div>
        </div>
      `).join("");
    }

    // ==================== 三、行前清單頁 ====================
    function renderChecklist() {
      const todo = state.prep.todo || [];
      const packing = state.prep.packing || [];

      const todoDone = todo.filter((x) => x.done).length;
      const packingDone = packing.filter((x) => x.done).length;
      const total = todo.length + packing.length;
      const done = todoDone + packingDone;
      const percent = total === 0 ? 0 : Math.round((done / total) * 100);

      const progText = document.getElementById("prep-progress-text");
      const progBar = document.getElementById("prep-progress-bar");
      const todoBadge = document.getElementById("todo-badge");
      const packBadge = document.getElementById("packing-badge");

      if (progText) progText.textContent = `已完成 ${done} / ${total} 項（${percent}%）`;
      if (progBar) progBar.style.width = `${percent}%`;
      if (todoBadge) todoBadge.textContent = `${todoDone} / ${todo.length}`;
      if (packBadge) packBadge.textContent = `${packingDone} / ${packing.length}`;

      renderPrepGroup("todo", todo, document.getElementById("list-todo"));
      renderPrepGroup("packing", packing, document.getElementById("list-packing"));
    }

    function renderPrepGroup(groupName, list, container) {
      if (!container) return;
      if (list.length === 0) {
        container.innerHTML = `<div class="text-sm text-[#635358]">目前無項目，請於上方新增。</div>`;
        return;
      }

      container.innerHTML = list.map((item) => `
        <div class="flex items-center justify-between gap-2 bg-[#FFFDFD] border border-[#EBCAD3] rounded-2xl px-3.5 py-2.5 ${item.done ? "opacity-70" : ""}">
          <label class="flex items-start gap-2.5 cursor-pointer flex-1 text-base">
            <input type="checkbox" ${item.done ? "checked" : ""} onchange="togglePrepItem('${groupName}', '${item.id}')"
              class="mt-1 w-5 h-5 accent-[#E58FA6] cursor-pointer shrink-0" />
            <span class="${item.done ? "line-through text-[#635358]" : "text-[#2C2225]"}">
              ${escapeHtml(item.text)}${renderDemoTag(item.isDemo)}
            </span>
          </label>
          <button type="button" onclick="deletePrepItem('${groupName}', '${item.id}')"
            class="text-sm font-bold text-[#635358] hover:text-[#8E354A] px-2 py-1 cursor-pointer shrink-0">
            移除
          </button>
        </div>
      `).join("");
    }

    function handleAddPrepItem(e, groupName) {
      e.preventDefault();
      const inputId = groupName === "todo" ? "input-todo-text" : "input-packing-text";
      const input = document.getElementById(inputId);
      const text = (input?.value || "").trim();
      if (!text) return;

      state.prep[groupName].push({
        id: `${groupName}-${Date.now()}`,
        text,
        done: false,
        isDemo: false
      });

      if (input) input.value = "";
      saveState();
      renderChecklist();
      showToast("已新增清單項目");
    }

    function togglePrepItem(groupName, id) {
      const target = (state.prep[groupName] || []).find((x) => x.id === id);
      if (target) {
        target.done = !target.done;
        saveState();
        renderChecklist();
      }
    }

    function deletePrepItem(groupName, id) {
      state.prep[groupName] = (state.prep[groupName] || []).filter((x) => x.id !== id);
      saveState();
      renderChecklist();
    }

    // ==================== 四、其餘資訊頁 ====================
    function renderMoreInfo() {
      renderHotelsList();
      renderShoppingZones();
      renderEmergencyDirectory();
      renderTotalBudget();
    }

    function renderHotelsList() {
      const area = document.getElementById("hotels-list-area");
      if (!area) return;

      area.innerHTML = TRIP_DATA.hotels.map((h) => `
        <article class="bg-[#FFFDFD] border-2 border-[#EBCAD3] rounded-2xl p-4 space-y-2">
          <div class="flex flex-wrap items-start justify-between gap-2">
            <div>
              <div class="text-sm font-bold text-[#8E354A]">${h.stayRange}</div>
              <h3 class="text-lg font-black text-[#2C2225]">
                ${h.name}${renderDemoTag(h.isDemo)}
              </h3>
            </div>
            <a href="${getMapLink(h.mapQuery)}" target="_blank" rel="noopener noreferrer"
              class="shrink-0 bg-[#E58FA6] text-white text-sm font-bold px-3.5 py-1.5 rounded-xl border border-[#8E354A]">
              📍 開啟 Google 地圖
            </a>
          </div>
          <ul class="point-list text-base text-[#2C2225]">
            <li>詳細地址：${h.address}</li>
            <li>最近車站：${h.nearestStation}</li>
            <li>步行時間：${h.walkTime}</li>
            <li>入住／退房時間：入住 ${h.checkIn} ／ 退房 ${h.checkOut}</li>
            <li>訂房編號：<strong>${h.bookingRef}</strong>${renderDemoTag(h.bookingRefDemo)}</li>
          </ul>
        </article>
      `).join("");
    }

    function renderShoppingZones() {
      const area = document.getElementById("shopping-zones-area");
      if (!area) return;

      area.innerHTML = TRIP_DATA.shoppingGuides.map((g) => `
        <div class="bg-[#FFFFFF] border border-[#E58FA6] rounded-2xl p-4 space-y-1.5">
          <div class="text-base font-black text-[#8E354A]">
            🌸 ${g.zone}${renderDemoTag(g.isDemo)}
          </div>
          <div class="text-sm font-bold text-[#2C2225]">伴手禮推薦：</div>
          <ul class="point-list text-base text-[#2C2225]">
            ${g.souvenirs.map((s) => `<li>${escapeHtml(s)}</li>`).join("")}
          </ul>
          <div class="text-sm font-bold text-[#8E354A] pt-1">退稅提醒：</div>
          <ul class="point-list text-base text-[#2C2225]">
            ${g.taxFree.map((t) => `<li>${escapeHtml(t)}</li>`).join("")}
          </ul>
        </div>
      `).join("");
    }

    function renderEmergencyDirectory() {
      const area = document.getElementById("emergency-area");
      if (!area) return;

      const resHtml = TRIP_DATA.emergencyDirectory.reservations.map((r) => `
        <li>${escapeHtml(r.item)}：<strong>${escapeHtml(r.code)}</strong>${renderDemoTag(r.isDemo)}</li>
      `).join("");

      const insHtml = TRIP_DATA.emergencyDirectory.insurance.map((i) => `
        <li>${escapeHtml(i)}</li>
      `).join("");

      const hotHtml = TRIP_DATA.emergencyDirectory.hotlines.map((h) => `
        <div class="flex items-center justify-between bg-[#FDF2F5] border border-[#EBCAD3] rounded-xl px-3.5 py-2.5 text-base">
          <span class="font-bold text-[#2C2225]">${h.name}</span>
          <a href="tel:${h.phone.replace(/[^0-9]/g, "")}" class="font-black text-[#8E354A] underline">
            ${h.phone}
          </a>
        </div>
      `).join("");

      area.innerHTML = `
        <div class="bg-[#FFFDFD] border border-[#EBCAD3] rounded-2xl p-3.5">
          <div class="text-base font-black text-[#8E354A] mb-1">🎫 景點與餐廳訂位編號集中速查</div>
          <ul class="point-list text-base text-[#2C2225]">${resHtml}</ul>
        </div>

        <div class="bg-[#FFFDFD] border border-[#EBCAD3] rounded-2xl p-3.5">
          <div class="text-base font-black text-[#8E354A] mb-1">🛡️ 旅遊保險資料</div>
          <ul class="point-list text-base text-[#2C2225]">${insHtml}</ul>
        </div>

        <div class="space-y-2">
          <div class="text-base font-black text-[#8E354A]">🚨 日本緊急聯絡電話（點擊撥號）</div>
          ${hotHtml}
        </div>
      `;
    }

    function renderTotalBudget() {
      const rateInput = document.getElementById("rate-adjust-input");
      if (rateInput) rateInput.value = state.rateJpyToHkd;

      const area = document.getElementById("total-budget-area");
      if (!area) return;

      let userLoggedTotalJpy = 0;
      const dayLines = TRIP_DATA.days.map((d) => {
        const items = state.dailyExpenses[String(d.day)] || [];
        const daySum = items.reduce((a, b) => a + Number(b.jpy || 0), 0);
        userLoggedTotalJpy += daySum;
        return `<li>Day ${d.day}（${d.dateStr}）：¥${daySum.toLocaleString()}（HK$${toHkd(daySum)}）</li>`;
      }).join("");

      const b = TRIP_DATA.budgetBase;
      const minTotalEst = b.cityTransit11DaysJpy + b.ticketsMinJpy + b.shinkansenRoundTripJpy + userLoggedTotalJpy;
      const maxTotalEst = b.cityTransit11DaysJpy + b.ticketsMaxJpy + b.shinkansenRoundTripJpy + userLoggedTotalJpy;

      area.innerHTML = `
        <div class="bg-[#FFFFFF] border border-[#E6C875] rounded-2xl p-4 space-y-2">
          <div class="text-base font-black text-[#8E354A]">📊 試算表基準預算 ＋ 個人每日記帳總和</div>
          <ul class="point-list text-base text-[#2C2225]">
            <li>11 天市區交通總預估：<strong>¥${b.cityTransit11DaysJpy.toLocaleString()}</strong>（約 HK$${toHkd(b.cityTransit11DaysJpy)}）</li>
            <li>景點門票總費用區間預估：<strong>¥${b.ticketsMinJpy.toLocaleString()} – ¥${b.ticketsMaxJpy.toLocaleString()}</strong>（約 HK$${toHkd(b.ticketsMinJpy)} – HK$${toHkd(b.ticketsMaxJpy)}）</li>
            <li>東北新幹線（東京 ↔ 仙台往返）：<strong>¥${b.shinkansenRoundTripJpy.toLocaleString()}</strong>（約 HK$${toHkd(b.shinkansenRoundTripJpy)}）${renderDemoTag(true)}</li>
            <li>個人每日記帳累計（Day 1 – Day 15）：<strong>¥${userLoggedTotalJpy.toLocaleString()}</strong>（約 HK$${toHkd(userLoggedTotalJpy)}）</li>
            <li class="pt-1 text-lg font-black text-[#8E354A]">
              全行程預估總支出：¥${minTotalEst.toLocaleString()} – ¥${maxTotalEst.toLocaleString()}（約 HK$${toHkd(minTotalEst)} – HK$${toHkd(maxTotalEst)}）
            </li>
          </ul>
        </div>

        <div class="bg-[#FFFFFF] border border-[#E6C875] rounded-2xl p-4">
          <div class="text-base font-black text-[#2C2225] mb-1">🗓️ 各日已輸入花費明細（Day 1 – Day 15）</div>
          <ul class="point-list text-sm text-[#2C2225] grid grid-cols-1 sm:grid-cols-2 gap-x-4">
            ${dayLines}
          </ul>
        </div>
      `;
    }

    // ==================== 啟動初始化 ====================
    document.addEventListener("DOMContentLoaded", () => {
      loadState();
      switchTab(state.activeTab || "overview");
      countdownTimerId = setInterval(() => {
        if (state.activeTab === "overview") {
          renderCountdownCard();
        }
      }, 1000);
    });
  </script>
</body>
</html>
