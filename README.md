<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>關西・北陸・名古屋紅葉之旅（2026/11/07 - 11/18）</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&family=Zen+Maru+Gothic:wght@500;700;900&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            washi: '#FAF7F2',
            washiCard: '#FFFDF9',
            maple: '#C84B31',
            deepMaple: '#9E2A2B',
            indigoNav: '#1D3557',
            inkText: '#262322',
            mutedText: '#635B56',
            lineSoft: '#E2D9CC',
            spotBg: '#EBF4FA',
            spotBorder: '#9EC5DF',
            foodBg: '#FDF4DC',
            foodBorder: '#E6C875',
            shopBg: '#FBECEF',
            shopBorder: '#E5AEB8',
            hubBg: '#EFECE6',
            hubBorder: '#C7BFB2'
          },
          fontFamily: {
            hand: ['"Zen Maru Gothic"', '"Noto Sans TC"', 'sans-serif'],
            sans: ['"Noto Sans TC"', 'sans-serif']
          }
        }
      }
    };
  </script>
  <style>
    html {
      scroll-behavior: smooth;
    }
    body {
      background-color: #FAF7F2;
      color: #262322;
      font-family: "Noto Sans TC", sans-serif;
    }

    /* 手帳細格紋與和紙質感（純色微紋理，無漸層） */
    .hand-grid {
      background-color: #FAF7F2;
      background-image: radial-gradient(#DFD5C5 1px, transparent 1px);
      background-size: 20px 20px;
    }

    /* 柔和彈性進場動畫 */
    @keyframes cardSpringIn {
      0% {
        opacity: 0;
        transform: translateY(12px) scale(0.985);
      }
      70% {
        opacity: 1;
        transform: translateY(-2px) scale(1.003);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .card-animate {
      animation: cardSpringIn 0.36s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    /* 尊重裝置減少動態效果設定 */
    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }
      .card-animate,
      .card-animate * {
        animation: none !important;
        transition: none !important;
      }
    }

    /* 登機證撕線裝飾 */
    .ticket-cut {
      border-top: 2px dashed #C7BFB2;
    }
  </style>
</head>
<body class="hand-grid min-h-screen text-[#262322] selection:bg-[#C84B31] selection:text-white">

  <!-- Toast 提示區（取代 alert） -->
  <div id="toast-box" class="fixed top-4 right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-xs w-full px-3 sm:px-0"></div>

  <!-- 頂部主選單錨點 -->
  <div id="top-menu"></div>

  <!-- 頁首標題區 -->
  <header class="max-w-3xl mx-auto pt-5 pb-3 px-4">
    <div class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-4 sm:p-5">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
        <span class="inline-flex items-center gap-1.5 bg-[#C84B31] text-white text-xs font-bold px-3 py-1 rounded-full">
          <span>🍁</span> 2026 秋季紅葉手帳
        </span>
        <span class="text-xs font-bold text-[#635B56] bg-[#EFECE6] px-3 py-1 rounded-full">
          2026/11/07 – 11/18（12日）
        </span>
      </div>

      <h1 class="font-hand text-2xl sm:text-3xl font-black text-[#262322] leading-tight">
        關西・北陸・名古屋紅葉之旅
      </h1>
      <p class="text-xs sm:text-sm text-[#635B56] mt-1">
        大阪・京都・嵐山・貴船・金澤・高岡・五箇山白川鄉・黑部峽谷・飛驒高山・下呂・吉卜力・香嵐溪・長島 Outlet
      </p>

      <!-- 隨頁面正常捲動之四大分類按鈕（高度至少 64px，選取中深藍色底 #1D3557） -->
      <nav aria-label="主要區塊導覽" class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 mt-4">
        <button type="button" id="nav-overview" onclick="switchSection('overview')"
          class="nav-btn min-h-[64px] rounded-2xl border-2 px-3 py-2 flex flex-col items-center justify-center gap-1 font-hand font-bold text-sm transition-colors cursor-pointer bg-[#1D3557] text-white border-[#1D3557]">
          <span class="text-lg leading-none" aria-hidden="true">🧭</span>
          <span>總覽</span>
        </button>

        <button type="button" id="nav-itinerary" onclick="switchSection('itinerary')"
          class="nav-btn min-h-[64px] rounded-2xl border-2 px-3 py-2 flex flex-col items-center justify-center gap-1 font-hand font-bold text-sm transition-colors cursor-pointer bg-[#FFFDF9] text-[#262322] border-[#E2D9CC] hover:border-[#C84B31]">
          <span class="text-lg leading-none" aria-hidden="true">🗓️</span>
          <span>每日行程</span>
        </button>

        <button type="button" id="nav-checklist" onclick="switchSection('checklist')"
          class="nav-btn min-h-[64px] rounded-2xl border-2 px-3 py-2 flex flex-col items-center justify-center gap-1 font-hand font-bold text-sm transition-colors cursor-pointer bg-[#FFFDF9] text-[#262322] border-[#E2D9CC] hover:border-[#C84B31]">
          <span class="text-lg leading-none" aria-hidden="true">🧳</span>
          <span>行前清單</span>
        </button>

        <button type="button" id="nav-lodging" onclick="switchSection('lodging')"
          class="nav-btn min-h-[64px] rounded-2xl border-2 px-3 py-2 flex flex-col items-center justify-center gap-1 font-hand font-bold text-sm transition-colors cursor-pointer bg-[#FFFDF9] text-[#262322] border-[#E2D9CC] hover:border-[#C84B31]">
          <span class="text-lg leading-none" aria-hidden="true">🏨</span>
          <span>住宿速查</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- 主內容容器 -->
  <main class="max-w-3xl mx-auto px-4 pb-10 space-y-6">

    <!-- ==================== 一、總覽區塊 ==================== -->
    <section id="section-overview" class="space-y-4">
      <!-- 出發倒數 / 旅程進行中智慧看板 -->
      <div id="trip-status-banner" class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-4 sm:p-5">
        <!-- 由 JS 動態渲染倒數或旅程中提醒 -->
      </div>

      <!-- 匯率設定小卡（同步影響每日記帳與12天總支出港幣換算） -->
      <div class="bg-[#EFECE6] border-2 border-[#C7BFB2] rounded-2xl p-3.5 flex flex-wrap items-center justify-between gap-3">
        <div class="text-xs sm:text-sm font-bold text-[#262322]">
          💱 日圓兌港幣匯率設定（1 JPY = <span id="current-rate-display" class="text-[#C84B31] font-black">0.052</span> HKD）
        </div>
        <div class="flex items-center gap-2">
          <label for="global-jpy-rate" class="text-xs text-[#635B56] font-bold">自訂匯率：</label>
          <input id="global-jpy-rate" type="number" step="0.0001" min="0.001" max="1"
            onchange="updateGlobalRate(this.value)"
            class="w-24 bg-white border-2 border-[#C7BFB2] rounded-xl px-2.5 py-1 text-xs sm:text-sm font-bold text-[#262322] focus:outline-none focus:border-[#C84B31]" />
        </div>
      </div>

      <!-- 去程與回程登機證卡片 -->
      <div class="space-y-4">
        <div class="flex items-center justify-between">
          <h2 class="font-hand text-lg sm:text-xl font-black text-[#262322]">✈️ 航班登機證資訊</h2>
          <span class="text-xs font-bold text-[#635B56]">台港與日本時差 +1 小時</span>
        </div>
        <div id="boarding-passes-container" class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- 由 JS 動態渲染去程與回程登機證 -->
        </div>
      </div>

      <!-- 12 天路線總覽摘要卡 -->
      <div class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-4 sm:p-5">
        <h3 class="font-hand text-base sm:text-lg font-black text-[#262322] mb-2">🗺️ 12 天賞楓路線重點</h3>
        <div id="overview-route-summary" class="space-y-2 text-xs sm:text-sm text-[#262322]">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 區塊底部快捷按鈕 -->
      <div class="pt-2 flex flex-wrap gap-2.5 justify-between">
        <button type="button" onclick="scrollToTopMenu()"
          class="flex-1 min-h-[52px] bg-[#1D3557] text-white font-hand font-bold text-sm rounded-2xl px-4 py-3 cursor-pointer hover:opacity-95">
          ↑ 返回主選單與頂部
        </button>
        <button type="button" onclick="switchSection('itinerary')"
          class="flex-1 min-h-[52px] bg-[#C84B31] text-white font-hand font-bold text-sm rounded-2xl px-4 py-3 cursor-pointer hover:opacity-95">
          前往每日行程 →
        </button>
      </div>
    </section>

    <!-- ==================== 二、每日行程區塊 ==================== -->
    <section id="section-itinerary" class="hidden space-y-4">
      <!-- 6 顆雙日獨立按鈕（每兩天一個按鈕） -->
      <div class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-3.5 sm:p-4">
        <div class="flex items-center justify-between mb-2.5">
          <h2 class="font-hand text-base sm:text-lg font-black text-[#262322]">📅 選擇雙日行程區間（共 6 組）</h2>
          <span class="text-xs text-[#635B56] font-bold">點選後可切換同組第 1 / 第 2 天</span>
        </div>
        <div id="pair-buttons-container" class="grid grid-cols-2 sm:grid-cols-3 gap-2">
          <!-- 由 JS 動態生成 6 顆雙日按鈕 -->
        </div>
      </div>

      <!-- 隨捲動保持可見的每日資訊摘要區（sticky） -->
      <div id="sticky-day-summary"
        class="sticky top-2 z-30 bg-[#FFFDF9] border-2 border-[#C84B31] rounded-2xl p-3.5 sm:p-4">
        <!-- 由 JS 動態渲染當日天氣、穿搭、住宿與同組日期切換 -->
      </div>

      <!-- 晴天 / 雨天備案切換列 -->
      <div class="bg-[#EFECE6] border-2 border-[#C7BFB2] rounded-2xl p-3 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <span class="text-xs sm:text-sm font-bold text-[#262322]">行程方案模式：</span>
          <button type="button" id="mode-sunny-btn" onclick="setWeatherMode('sunny')"
            class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold border-2 cursor-pointer transition-colors bg-[#C84B31] text-white border-[#C84B31]">
            ☀️ 晴天主行程
          </button>
          <button type="button" id="mode-rainy-btn" onclick="setWeatherMode('rainy')"
            class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold border-2 cursor-pointer transition-colors bg-[#FFFDF9] text-[#262322] border-[#C7BFB2]">
            🌧️ 雨天替代方案
          </button>
        </div>
        <span id="day-completion-badge" class="text-xs font-bold text-[#9E2A2B] bg-[#FBECEF] px-2.5 py-1 rounded-full border border-[#E5AEB8]">
          完成 0 / 0 項
        </span>
      </div>

      <!-- 行程時間軸與相鄰交通指引卡 -->
      <div id="timeline-cards-container" class="space-y-3">
        <!-- 由 JS 動態渲染 -->
      </div>

      <!-- 每日日圓花費記帳卡（即時換算港幣） -->
      <div class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-4 sm:p-5 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="font-hand text-base sm:text-lg font-black text-[#262322]">💴 當日花費記帳（日圓 → 港幣）</h3>
          <div class="text-xs sm:text-sm font-bold text-[#9E2A2B]">
            當日小計：¥<span id="day-expense-jpy">0</span>（約 HK$<span id="day-expense-hkd">0.0</span>）
          </div>
        </div>

        <form onsubmit="addDayExpense(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-2">
          <input id="day-exp-label" type="text" required placeholder="項目說明（如：午餐海鮮丼、門票）"
            class="sm:col-span-6 bg-[#FAF7F2] border-2 border-[#E2D9CC] rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-[#C84B31]" />
          <input id="day-exp-jpy" type="number" required min="1" step="1" placeholder="日圓金額 (JPY)"
            class="sm:col-span-3 bg-[#FAF7F2] border-2 border-[#E2D9CC] rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-[#C84B31]" />
          <button type="submit"
            class="sm:col-span-3 bg-[#1D3557] text-white font-hand font-bold text-sm rounded-xl px-3 py-2 cursor-pointer hover:opacity-95">
            ＋ 新增花費
          </button>
        </form>

        <div id="day-expense-list" class="space-y-2">
          <!-- 由 JS 動態渲染當日花費明細 -->
        </div>
      </div>

      <!-- 區塊底部快捷按鈕 -->
      <div class="pt-2 flex flex-wrap gap-2.5 justify-between">
        <button type="button" onclick="scrollToTopMenu()"
          class="flex-1 min-h-[52px] bg-[#1D3557] text-white font-hand font-bold text-sm rounded-2xl px-4 py-3 cursor-pointer hover:opacity-95">
          ↑ 返回主選單與頂部
        </button>
        <button type="button" onclick="switchSection('checklist')"
          class="flex-1 min-h-[52px] bg-[#C84B31] text-white font-hand font-bold text-sm rounded-2xl px-4 py-3 cursor-pointer hover:opacity-95">
          前往行前清單 →
        </button>
      </div>
    </section>

    <!-- ==================== 三、行前清單區塊 ==================== -->
    <section id="section-checklist" class="hidden space-y-4">
      <!-- 整體準備進度卡 -->
      <div class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-4 sm:p-5">
        <div class="flex items-center justify-between gap-2 mb-2">
          <h2 class="font-hand text-lg sm:text-xl font-black text-[#262322]">🧳 出發前準備進度</h2>
          <span id="checklist-summary-text" class="text-xs sm:text-sm font-bold text-[#C84B31]">
            已完成 0 / 0 項（0%）
          </span>
        </div>
        <div class="w-full h-3.5 bg-[#EFECE6] rounded-full overflow-hidden border border-[#C7BFB2]">
          <div id="checklist-progress-bar" class="h-full bg-[#C84B31] transition-all duration-300" style="width: 0%;"></div>
        </div>
      </div>

      <!-- 行前待辦卡片 -->
      <div class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-4 sm:p-5 space-y-3">
        <div class="flex items-center justify-between">
          <h3 class="font-hand text-base sm:text-lg font-black text-[#1D3557]">📌 行前待辦</h3>
          <span id="todo-count-badge" class="text-xs font-bold bg-[#EBF4FA] text-[#1D3557] px-2.5 py-1 rounded-full border border-[#9EC5DF]">0 / 0</span>
        </div>

        <form onsubmit="addChecklistItem(event, 'todo')" class="flex gap-2">
          <input id="new-todo-input" type="text" required placeholder="新增行前待辦（例如：確認護照效期、預約指定席）"
            class="flex-1 bg-[#FAF7F2] border-2 border-[#E2D9CC] rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-[#1D3557]" />
          <button type="submit"
            class="bg-[#1D3557] text-white font-hand font-bold text-sm rounded-xl px-4 py-2 cursor-pointer shrink-0">
            ＋ 新增
          </button>
        </form>

        <div id="todo-list-container" class="space-y-2">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 行李準備卡片 -->
      <div class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-4 sm:p-5 space-y-3">
        <div class="flex items-center justify-between">
          <h3 class="font-hand text-base sm:text-lg font-black text-[#9E2A2B]">🎒 行李準備</h3>
          <span id="packing-count-badge" class="text-xs font-bold bg-[#FBECEF] text-[#9E2A2B] px-2.5 py-1 rounded-full border border-[#E5AEB8]">0 / 0</span>
        </div>

        <form onsubmit="addChecklistItem(event, 'packing')" class="flex gap-2">
          <input id="new-packing-input" type="text" required placeholder="新增行李項目（例如：防風外套、暖暖包、行動電源）"
            class="flex-1 bg-[#FAF7F2] border-2 border-[#E2D9CC] rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-[#C84B31]" />
          <button type="submit"
            class="bg-[#C84B31] text-white font-hand font-bold text-sm rounded-xl px-4 py-2 cursor-pointer shrink-0">
            ＋ 新增
          </button>
        </form>

        <div id="packing-list-container" class="space-y-2">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 區塊底部快捷按鈕 -->
      <div class="pt-2 flex flex-wrap gap-2.5 justify-between">
        <button type="button" onclick="scrollToTopMenu()"
          class="flex-1 min-h-[52px] bg-[#1D3557] text-white font-hand font-bold text-sm rounded-2xl px-4 py-3 cursor-pointer hover:opacity-95">
          ↑ 返回主選單與頂部
        </button>
        <button type="button" onclick="switchSection('lodging')"
          class="flex-1 min-h-[52px] bg-[#C84B31] text-white font-hand font-bold text-sm rounded-2xl px-4 py-3 cursor-pointer hover:opacity-95">
          前往住宿速查 →
        </button>
      </div>
    </section>

    <!-- ==================== 四、住宿速查區塊（含四大卡片） ==================== -->
    <section id="section-lodging" class="hidden space-y-4">

      <!-- 卡片 1：住宿清單 -->
      <div class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-4 sm:p-5 space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="font-hand text-lg sm:text-xl font-black text-[#262322]">🏨 1. 住宿清單</h2>
          <span class="text-xs font-bold text-[#635B56]">含地址、交通與訂房編號</span>
        </div>
        <div id="lodging-cards-container" class="space-y-3">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 卡片 2：購物退稅與伴手禮 -->
      <div class="bg-[#FBECEF] border-2 border-[#E5AEB8] rounded-2xl p-4 sm:p-5 space-y-3">
        <h2 class="font-hand text-lg sm:text-xl font-black text-[#9E2A2B]">🛍️ 2. 購物退稅與伴手禮</h2>
        <div id="souvenir-guide-container" class="space-y-2.5 text-xs sm:text-sm">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 卡片 3：旅遊與緊急資訊速查 -->
      <div class="bg-[#FFFDF9] border-2 border-[#E2D9CC] rounded-2xl p-4 sm:p-5 space-y-3">
        <h2 class="font-hand text-lg sm:text-xl font-black text-[#1D3557]">🆘 3. 旅遊與緊急資訊速查</h2>
        <div id="emergency-info-container" class="space-y-3 text-xs sm:text-sm">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 卡片 4：12 天總支出彙整 -->
      <div class="bg-[#FDF4DC] border-2 border-[#E6C875] rounded-2xl p-4 sm:p-5 space-y-3">
        <h2 class="font-hand text-lg sm:text-xl font-black text-[#262322]">💰 4. 12 天總支出彙整</h2>
        <div id="total-budget-container" class="space-y-3 text-xs sm:text-sm">
          <!-- 由 JS 動態渲染 -->
        </div>
      </div>

      <!-- 區塊底部快捷按鈕 -->
      <div class="pt-2 flex flex-wrap gap-2.5 justify-between">
        <button type="button" onclick="scrollToTopMenu()"
          class="flex-1 min-h-[52px] bg-[#1D3557] text-white font-hand font-bold text-sm rounded-2xl px-4 py-3 cursor-pointer hover:opacity-95">
          ↑ 返回主選單與頂部
        </button>
        <button type="button" onclick="switchSection('overview')"
          class="flex-1 min-h-[52px] bg-[#C84B31] text-white font-hand font-bold text-sm rounded-2xl px-4 py-3 cursor-pointer hover:opacity-95">
          回到總覽頁 →
        </button>
      </div>
    </section>

  </main>

  <script>
    /**
     * =========================================================================
     * 集中設定區塊：TRIP_DATA
     * 整合自試算表《行程 sample》（7大阪_8京都、9嵐山_10琉璃光院、
     * 11金澤_12白川鄉、13富山黑部_14高山、15下呂_16吉卜力、17outlet_18NGO、最後計算）
     * 凡試算表未填寫或補齊之資訊，皆以 isDemo: true 標記並顯示 [示範資料]。
     * =========================================================================
     */
    const TRIP_DATA = {
      title: "關西・北陸・名古屋紅葉之旅",
      startDate: "2026-11-07",
      endDate: "2026-11-18",
      totalDays: 12,
      defaultJpyToHkdRate: 0.052, // 1 JPY 約 0.052 HKD（可於頁面即時修改）

      flights: {
        outbound: {
          label: "去程航班",
          isDemo: false,
          airline: "國泰航空 Cathay Pacific（試算表航班時段）",
          flightNo: "CX566",
          departAirport: "香港國際機場 (HKG)",
          departTerminal: "第1航廈 T1",
          arriveAirport: "關西國際機場 (KIX)",
          arriveTerminal: "第1航廈 T1",
          departDateTime: "2026/11/07 13:20（HKT 香港時間）",
          arriveDateTime: "2026/11/07 17:40（JST 日本時間，含 +1 小時時差）",
          flightDuration: "約 3 小時 20 分鐘",
          note: "試算表紀錄：HKG to KIX (13:20 - 17:40)，隨後搭乘利木津巴士前往大阪梅田（1,800 日圓）。"
        },
        inbound: {
          label: "回程航班",
          isDemo: true,
          airline: "國泰航空 Cathay Pacific",
          flightNo: "CX539",
          departAirport: "中部國際機場 (NGO)",
          departTerminal: "第1航廈 T1",
          arriveAirport: "香港國際機場 (HKG)",
          arriveTerminal: "第1航廈 T1",
          departDateTime: "2026/11/18 15:30（JST 日本時間）",
          arriveDateTime: "2026/11/18 18:55（HKT 香港時間，含 -1 小時時差）",
          flightDuration: "約 4 小時 25 分鐘",
          note: "試算表 Day 12 為名古屋中部機場返程，航班班次與起降時間為合理示範安排，請依實際機票更新。"
        }
      },

      // 6 組雙日按鈕設定（每兩天一個按鈕）
      dayPairs: [
        { id: "pair-1-2", label: "11/7(六) – 11/8(日)｜Day 1–2", days: [1, 2] },
        { id: "pair-3-4", label: "11/9(一) – 11/10(二)｜Day 3–4", days: [3, 4] },
        { id: "pair-5-6", label: "11/11(三) – 11/12(四)｜Day 5–6", days: [5, 6] },
        { id: "pair-7-8", label: "11/13(五) – 11/14(六)｜Day 7–8", days: [7, 8] },
        { id: "pair-9-10", label: "11/15(日) – 11/16(一)｜Day 9–10", days: [9, 10] },
        { id: "pair-11-12", label: "11/17(二) – 11/18(三)｜Day 11–12", days: [11, 12] }
      ],

      // 12 天完整行程資料
      days: [
        {
          day: 1,
          date: "2026-11-07",
          displayDate: "11/7 (六)",
          area: "大阪梅田",
          weather: {
            icon: "⛅",
            high: 16,
            low: 10,
            rainProb: "20%",
            outfit: "薄長袖＋針織衫或風衣，晚間梅田微涼建議加外套。",
            isDemo: false
          },
          lodging: {
            id: "hotel-osaka",
            name: "大阪阪急呼吸飯店（ホテル阪急レスパイア大阪）",
            areaTag: "大阪梅田（試算表：大阪梅田中津1號 / 大阪阪急呼吸飯店）",
            address: "大阪府大阪市北区大深町1-1",
            nearestStation: "JR大阪站／阪急梅田站／地下鐵御堂筋線梅田站",
            walkMinutes: "步行約 3–5 分鐘",
            checkIn: "15:00",
            checkOut: "12:00",
            bookingRef: "DEMO-KIX-20261107",
            mapQuery: "ホテル阪急レスパイア大阪",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d1-s1",
              time: "13:20 – 17:40",
              type: "hub",
              title: "抵達關西國際機場 (KIX)",
              mustGo: false,
              stayDuration: "約 80 分鐘（入境與領行李）",
              note: "航班自香港 HKG 出發，抵達關西機場第1航廈後辦理入境並前往利木津巴士乘車處。",
              mapQuery: "関西国際空港 第1ターミナル",
              isDemo: false
            },
            {
              id: "d1-s2",
              time: "19:00 – 20:00",
              type: "hub",
              title: "搭乘利木津巴士前往大阪梅田飯店",
              mustGo: false,
              stayDuration: "車程約 60 分鐘",
              note: "票價約 1,800 日圓；直達梅田區域，免拖行李多次轉乘。",
              mapQuery: "大阪梅田 空港リムジンバス",
              isDemo: false
            },
            {
              id: "d1-s3",
              time: "20:30 – 21:30",
              type: "food",
              title: "天婦羅 Makino 梅田店（天ぷら まきの）",
              cuisine: "現炸天婦羅定食",
              signature: "招牌炸玉子天婦羅、海鮮與蔬菜天婦羅定食",
              budget: "約 ¥1,300 – ¥2,200 / 人",
              bookingTip: "晚餐尖峰時段建議錯峰或現場候位，翻桌率中等。",
              mapQuery: "天ぷら まきの 梅田",
              isDemo: false
            }
          ],
          rainyEvents: [
            {
              id: "d1-r1",
              time: "13:20 – 19:30",
              type: "hub",
              title: "關西機場入境 → 利木津巴士直達梅田",
              mustGo: false,
              stayDuration: "視當日班次",
              note: "雨天優先選擇直達巴士或 JR HARUKA／特急至大阪站，減少戶外淋雨。",
              mapQuery: "ホテル阪急レスパイア大阪",
              isDemo: true
            },
            {
              id: "d1-r2",
              time: "20:00 – 21:30",
              type: "food",
              title: "天婦羅 Makino 梅田店（室內動線用餐）",
              cuisine: "現炸天婦羅定食",
              signature: "炸玉子天婦羅、海老天婦羅",
              budget: "約 ¥1,300 – ¥2,200 / 人",
              bookingTip: "可利用梅田地下街步行前往，減少雨天影響。",
              mapQuery: "天ぷら まきの 梅田",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "巴士",
              direction: "往大阪市區梅田方向",
              from: "關西國際機場第1航廈",
              to: "大阪梅田利木津巴士站",
              duration: "約 60 分鐘",
              walkInfo: "航廈內步行約 8 分鐘至巴士乘車處",
              isDemo: false
            },
            {
              afterIndex: 1,
              mode: "步行",
              direction: "往飯店與餐廳方向",
              from: "梅田巴士站／飯店",
              to: "天婦羅 Makino 梅田店",
              duration: "約 8 分鐘（約 550m）",
              walkInfo: "全程步行約 8 分鐘",
              isDemo: true
            }
          ]
        },
        {
          day: 2,
          date: "2026-11-08",
          displayDate: "11/8 (日)",
          area: "大阪梅田 → 京都東山・永觀堂",
          weather: {
            icon: "🍁",
            high: 16,
            low: 9,
            rainProb: "15%",
            outfit: "洋蔥式穿搭：長袖上衣＋中層毛衣或防風外套，傍晚賞夜楓務必帶外套。",
            isDemo: false
          },
          lodging: {
            id: "hotel-kyoto-omiya",
            name: "京都四條大宮周邊住宿（試算表：京都四條大宮）",
            areaTag: "京都四條大宮",
            address: "京都府京都市中京区・下京区四条大宮周辺",
            nearestStation: "阪急大宮站／嵐電四條大宮站",
            walkMinutes: "步行約 3–6 分鐘",
            checkIn: "15:00",
            checkOut: "11:00",
            bookingRef: "DEMO-KYO-20261108",
            mapQuery: "四条大宮駅 京都",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d2-s1",
              time: "10:00 – 12:00",
              type: "shopping",
              title: "clomus 梅田茶屋町",
              items: "生活雜貨、文具選物、服飾配件",
              taxFree: "依店鋪免稅櫃檯規範辦理（部分專櫃支援）",
              hours: "11:00 – 20:00（以現場公告為準）",
              note: "上午逛完茶屋町後返回飯店取行李，移動前往京都四條大宮辦理入住。",
              mapQuery: "clomus 梅田茶屋町",
              isDemo: false
            },
            {
              id: "d2-s2",
              time: "13:30 – 15:30",
              type: "spot",
              title: "勅使坂 – 毘沙門堂",
              mustGo: true,
              stayDuration: "約 1.5 – 2 小時",
              note: "京都紅葉名所，勅使坂參道與境內楓葉層次豐富，適合午後光影拍攝。",
              mapQuery: "毘沙門堂門跡 京都",
              isDemo: false
            },
            {
              id: "d2-s3",
              time: "17:30 – 20:30",
              type: "spot",
              title: "永觀堂放生池（夜楓點燈）",
              mustGo: true,
              stayDuration: "約 1.5 – 2 小時",
              note: "試算表標註永觀堂放生池 (Hojo Pond) 紅葉；17:00 日落後搭配夜間點燈欣賞池畔楓紅倒影。",
              mapQuery: "永観堂 放生池 京都",
              isDemo: false
            }
          ],
          rainyEvents: [
            {
              id: "d2-r1",
              time: "10:30 – 13:00",
              type: "shopping",
              title: "clomus 梅田茶屋町 → 移動至京都四條大宮",
              items: "室內逛街與選物",
              taxFree: "依各店鋪標示為準",
              hours: "11:00 – 20:00",
              note: "雨天建議改搭阪急京都線特急由大阪梅田直達京都河原町／烏丸再轉往四條大宮。",
              mapQuery: "四条大宮駅",
              isDemo: true
            },
            {
              id: "d2-r2",
              time: "14:00 – 16:30",
              type: "spot",
              title: "京都文化博物館／錦市場室內 Arcade 散策",
              mustGo: false,
              stayDuration: "約 2 小時",
              note: "雨天替代方案，避開山坡濕滑路段，改以有頂棚商店街與室內展館為主。",
              mapQuery: "錦市場 京都",
              isDemo: true
            },
            {
              id: "d2-r3",
              time: "17:30 – 19:30",
              type: "food",
              title: "京都四條周邊晚餐（[示範資料]）",
              cuisine: "京料理／烏龍麵或定食",
              signature: "京都湯豆腐定食、親子丼",
              budget: "約 ¥1,500 – ¥2,800 / 人",
              bookingTip: "雨天晚餐建議提早 30 分鐘入座。",
              mapQuery: "京都 四条 夕食",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "電鐵",
              direction: "大阪梅田 → 京都四條大宮 → 山科方向",
              from: "大阪梅田站",
              to: "JR山科站",
              duration: "約 45 – 55 分鐘（含轉乘）",
              walkInfo: "山科站出站後步行約 20 分鐘至毘沙門堂",
              isDemo: false
            },
            {
              afterIndex: 1,
              mode: "地下鐵＋步行",
              direction: "山科 → 蹴上站 → 永觀堂",
              from: "地下鐵山科站",
              to: "永觀堂（蹴上站步行約 15 分鐘）",
              duration: "搭乘約 7 分鐘＋步行約 15 分鐘",
              walkInfo: "蹴上站至永觀堂步行約 15 分鐘（約 1.1km）",
              isDemo: false
            }
          ]
        },
        {
          day: 3,
          date: "2026-11-09",
          displayDate: "11/9 (一)",
          area: "京都嵐山・嵯峨野・新京極",
          weather: {
            icon: "🚂",
            high: 16,
            low: 9,
            rainProb: "15%",
            outfit: "輕便好走的步鞋＋針織衫與防風外套，嵐山河畔午後微涼。",
            isDemo: false
          },
          lodging: {
            id: "hotel-kyoto-omiya-d3",
            name: "京都四條大宮周邊住宿（試算表：京都四條大宮）",
            areaTag: "京都四條大宮（連住）",
            address: "京都府京都市中京区・下京区四条大宮周辺",
            nearestStation: "嵐電四條大宮站",
            walkMinutes: "步行約 3–6 分鐘",
            checkIn: "15:00",
            checkOut: "11:00",
            bookingRef: "DEMO-KYO-20261108",
            mapQuery: "嵐電 四条大宮駅",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d3-s1",
              time: "09:52 – 10:17",
              type: "hub",
              title: "嵐電：四條大宮站 → 嵐山站",
              mustGo: false,
              stayDuration: "車程 25 分鐘",
              note: "搭乘京福電氣鐵道嵐山本線，下車後沿桂川河畔步行約 12 分鐘前往祐齋亭。",
              mapQuery: "嵐電 嵐山駅",
              isDemo: false
            },
            {
              id: "d3-s2",
              time: "10:30 – 11:00",
              type: "spot",
              title: "嵐山 祐齋亭（預約時段 10:30 – 11:00）",
              mustGo: true,
              stayDuration: "約 45 – 60 分鐘",
              note: "門票 2,000 日圓；已預約 QR code，Booking No：YSEDDV。營業時間 10:00 – 17:00（週四公休）。",
              mapQuery: "祐斎亭 嵐山",
              isDemo: false
            },
            {
              id: "d3-s3",
              time: "12:30 報到 / 13:02 – 13:25",
              type: "spot",
              title: "嵯峨野嵐山小火車（5號透明車廂 6C）",
              mustGo: true,
              stayDuration: "車程約 23 分鐘（13:02 小火車嵯峨 → 13:25 小火車龜岡）",
              note: "車票 880 日圓；Booking No：ARS_SAGANO_KANKO-20261009-AMFU。需於 12:30 報到。",
              mapQuery: "トロッコ嵯峨駅",
              isDemo: false
            },
            {
              id: "d3-s4",
              time: "14:09 – 15:44",
              type: "spot",
              title: "琵琶湖山谷纜車 山麓車站（備選路線）",
              mustGo: false,
              stayDuration: "視當日行程與上行末班車（16:00）安排",
              note: "試算表列為 14:09 – 15:44 備選路線；亦可選擇嵐山渡月橋與天龍寺周邊散策。",
              mapQuery: "びわ湖バレイ 山麓駅",
              isDemo: false
            },
            {
              id: "d3-s5",
              time: "16:47 – 18:10",
              type: "food",
              title: "祇園茶屋たばねのし 新京極店",
              cuisine: "日式可麗餅與茶飲",
              signature: "抹茶布蕾可麗餅、焙茶甜品",
              budget: "約 ¥900 – ¥1,500 / 人",
              bookingTip: "營業時間 12:00 – 20:00，下午至傍晚為點心時段。",
              mapQuery: "祇園茶屋たばねのし 新京極店",
              isDemo: false
            },
            {
              id: "d3-s6",
              time: "18:30 – 19:30",
              type: "shopping",
              title: "高木批發超市三条店（たかぎ三条店）",
              items: "零食、飲料、日常食品、伴手禮",
              taxFree: "平價批發超市，適合採買飲料與零食",
              hours: "09:30 – 19:30（注意傍晚 19:30 關店）",
              note: "距四條大宮飯店步行約 15 分鐘；晚上若安排夜楓可搭配永觀堂（17:30–21:00）或高台寺（17:00–22:00）。",
              mapQuery: "たかぎ 三条店 京都",
              isDemo: false
            }
          ],
          rainyEvents: [
            {
              id: "d3-r1",
              time: "09:52 – 11:30",
              type: "spot",
              title: "嵐電前往嵐山 → 祐齋亭（Booking: YSEDDV）",
              mustGo: true,
              stayDuration: "約 60 分鐘",
              note: "雨天撐傘沿桂川步行至祐齋亭，雨滴落在水鏡與楓葉上別有詩意。",
              mapQuery: "祐斎亭 嵐山",
              isDemo: false
            },
            {
              id: "d3-r2",
              time: "12:30 – 13:25",
              type: "spot",
              title: "嵯峨野嵐山小火車（5號車廂 6C）",
              mustGo: true,
              stayDuration: "約 23 分鐘",
              note: "12:30 報到、13:02 發車；雨天搭乘請備妥輕便雨衣。",
              mapQuery: "トロッコ嵯峨駅",
              isDemo: false
            },
            {
              id: "d3-r3",
              time: "16:47 – 19:20",
              type: "food",
              title: "祇園茶屋たばねのし 新京極店 → 新京極商店街晚餐",
              cuisine: "抹茶甜品與京都商店街美食",
              signature: "抹茶可麗餅、拉麵或定食",
              budget: "約 ¥1,200 – ¥2,500 / 人",
              bookingTip: "新京極為有頂棚商店街，雨天逛街與用餐方便。",
              mapQuery: "新京極商店街 京都",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "步行",
              direction: "嵐電嵐山站 → 桂川河畔 → 祐齋亭",
              from: "嵐電嵐山站",
              to: "祐齋亭",
              duration: "約 12 分鐘（約 900m）",
              walkInfo: "全程步行約 12 分鐘",
              isDemo: false
            },
            {
              afterIndex: 1,
              mode: "步行",
              direction: "祐齋亭 → 小火車嵯峨站",
              from: "祐齋亭",
              to: "小火車嵯峨站",
              duration: "約 15 – 20 分鐘",
              walkInfo: "建議提前出發，確保 12:30 前完成報到",
              isDemo: true
            },
            {
              afterIndex: 2,
              mode: "JR / 嵐電",
              direction: "龜岡 / 嵐山 → 新京極・河原町",
              from: "小火車龜岡站／嵐山",
              to: "新京極商店街",
              duration: "約 35 – 45 分鐘",
              walkInfo: "河原町站出站步行約 5 分鐘至新京極",
              isDemo: true
            }
          ]
        },
        {
          day: 4,
          date: "2026-11-10",
          displayDate: "11/10 (二)",
          area: "京都洛北・八瀨琉璃光院・貴船",
          weather: {
            icon: "⛩️",
            high: 16,
            low: 8,
            rainProb: "20%",
            outfit: "貴船山區氣溫較市區低 2–3°C，建議穿著保暖外套與防滑好走的鞋。",
            isDemo: false
          },
          lodging: {
            id: "hotel-kyoto-omiya-d4",
            name: "京都四條大宮周邊住宿（試算表：京都四條大宮）",
            areaTag: "京都四條大宮（連住）",
            address: "京都府京都市中京区・下京区四条大宮周辺",
            nearestStation: "阪急大宮站",
            walkMinutes: "步行約 3–6 分鐘",
            checkIn: "15:00",
            checkOut: "11:00",
            bookingRef: "DEMO-KYO-20261108",
            mapQuery: "四条大宮 京都",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d4-s1",
              time: "10:00 – 12:00",
              type: "spot",
              title: "琉璃光院",
              mustGo: true,
              stayDuration: "約 1.5 – 2 小時",
              note: "試算表重點行程；秋季紅葉期間欣賞書院窗景與漆面反射楓紅，開放時間 10:00 – 17:00。",
              mapQuery: "瑠璃光院 京都",
              isDemo: false
            },
            {
              id: "d4-s2",
              time: "12:30 – 14:00",
              type: "spot",
              title: "叡山電鐵紅葉隧道 → 貴船神社",
              mustGo: true,
              stayDuration: "約 1.5 小時",
              note: "搭乘叡山電鐵前往貴船口站，轉乘接駁巴士或步行前往貴船神社參拜（06:00 – 20:00）。",
              mapQuery: "貴船神社 京都",
              isDemo: false
            },
            {
              id: "d4-s3",
              time: "17:30 – 19:30",
              type: "food",
              title: "京都四條周邊晚餐（[示範資料]）",
              cuisine: "日式定食／居酒屋",
              signature: "季節釜飯、烤魚定食",
              budget: "約 ¥1,800 – ¥3,000 / 人",
              bookingTip: "返回京都市區後於四條或河原町用餐。",
              mapQuery: "京都 河原町 夕食",
              isDemo: true
            }
          ],
          rainyEvents: [
            {
              id: "d4-r1",
              time: "10:00 – 12:30",
              type: "spot",
              title: "琉璃光院",
              mustGo: true,
              stayDuration: "約 1.5 小時",
              note: "室內書院賞楓受天候影響較小，注意階梯與庭園石板防滑。",
              mapQuery: "瑠璃光院 京都",
              isDemo: true
            },
            {
              id: "d4-r2",
              time: "14:00 – 17:00",
              type: "shopping",
              title: "京都車站／地下街購物與休息（[示範資料]）",
              items: "京都伴手禮、抹茶點心、服飾",
              taxFree: "京都車站百貨與大型商場多支援退稅",
              hours: "10:00 – 20:00",
              note: "雨天若貴船山區降雨較大，可改至市區大型商場與百貨避雨。",
              mapQuery: "京都駅 伊勢丹",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "叡山電鐵＋巴士/步行",
              direction: "八瀨比叡山口 → 寶池 → 貴船口 → 貴船神社",
              from: "八瀨比叡山口站",
              to: "貴船神社",
              duration: "電車約 25 – 35 分鐘＋接駁/步行",
              walkInfo: "貴船口至貴船神社步行約 25–30 分鐘或搭接駁車",
              isDemo: true
            },
            {
              afterIndex: 1,
              mode: "叡山電鐵＋京阪/地下鐵",
              direction: "貴船口 → 出町柳 → 京都市區",
              from: "貴船口站",
              to: "京都四條大宮",
              duration: "約 50 – 60 分鐘",
              walkInfo: "視轉乘路線步行約 5–10 分鐘",
              isDemo: true
            }
          ]
        },
        {
          day: 5,
          date: "2026-11-11",
          displayDate: "11/11 (三)",
          area: "京都 → 金澤 → 高岡",
          weather: {
            icon: "🔔",
            high: 13,
            low: 5,
            rainProb: "30%",
            outfit: "北陸11月氣溫明顯轉涼（5–13°C），建議穿保暖大衣或羽絨背心＋圍巾，並備折疊傘。",
            isDemo: false
          },
          lodging: {
            id: "hotel-kanazawa-d5",
            name: "金澤市區住宿（試算表：金澤）",
            areaTag: "金澤站／市區",
            address: "石川県金沢市木ノ新保町・武蔵町周辺",
            nearestStation: "JR金澤站",
            walkMinutes: "步行約 5–8 分鐘",
            checkIn: "15:00",
            checkOut: "11:00",
            bookingRef: "DEMO-KAN-20261111",
            mapQuery: "金沢駅",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d5-s1",
              time: "07:00 – 09:28",
              type: "hub",
              title: "JR 移動：京都 → 敦賀 → 金澤（07:00 出發 – 09:28 抵達）",
              mustGo: false,
              stayDuration: "約 2 小時 28 分鐘",
              note: "試算表標註路線：大宮 → 烏丸 → 四條 → 京都 → 敦賀 → 金澤。抵達金澤後可先至「北陸鐵道票務中心（金澤站西口巴士總站4號乘車處附近，07:00-19:30）」兌換濃飛巴士票。",
              mapQuery: "金沢駅 西口バスターミナル",
              isDemo: false
            },
            {
              id: "d5-s2",
              time: "10:00 – 12:00",
              type: "food",
              title: "近江町市場（海鮮丼與市場美食）",
              cuisine: "海鮮丼／市場小吃",
              signature: "北陸海鮮丼、甜蝦、海膽、烤干貝",
              budget: "約 ¥2,500 – ¥4,500 / 人",
              bookingTip: "營業時間約 09:00 – 17:00，建議中午前前往避免排隊過久。",
              mapQuery: "近江町市場 金沢",
              isDemo: false
            },
            {
              id: "d5-s3",
              time: "12:00 – 13:30",
              type: "spot",
              title: "東茶屋街・主計町茶屋街・西茶屋街・石浦神社",
              mustGo: true,
              stayDuration: "約 1.5 小時",
              note: "試算表重點區域：串聯茶屋街古建築與石浦神社散策。",
              mapQuery: "ひがし茶屋街 金沢",
              isDemo: false
            },
            {
              id: "d5-s4",
              time: "13:41 – 13:54",
              type: "hub",
              title: "JR 新幹線：金澤站 → 新高岡站（13:41 – 13:54）",
              mustGo: false,
              stayDuration: "車程 13 分鐘",
              note: "前往高岡地區走訪哆啦A夢相關景點（試算表：哆啦A夢公園、大雄空地水管、哆啦A夢路面電車）。",
              mapQuery: "新高岡駅",
              isDemo: false
            },
            {
              id: "d5-s5",
              time: "14:10 – 19:30",
              type: "shopping",
              title: "哆啦A夢景點巡禮 ＆ Aeon 高岡（イオンモール高岡）",
              items: "哆啦A夢周邊、日用品、服飾、超市零食",
              taxFree: "Aeon 高岡大型商場支援免稅服務",
              hours: "Aeon 高岡 10:00 – 21:00",
              note: "下午安排哆啦A夢公園、大雄空地水管與哆啦A夢路面電車，晚餐與購物可於 Aeon 高岡完成後返回金澤。",
              mapQuery: "イオンモール高岡",
              isDemo: false
            }
          ],
          rainyEvents: [
            {
              id: "d5-r1",
              time: "07:00 – 09:28",
              type: "hub",
              title: "JR 前往金澤站（07:00 – 09:28）",
              mustGo: false,
              stayDuration: "約 2 小時 28 分鐘",
              note: "抵達金澤站後於西口票務中心兌換濃飛巴士票。",
              mapQuery: "金沢駅",
              isDemo: false
            },
            {
              id: "d5-r2",
              time: "10:00 – 12:30",
              type: "food",
              title: "近江町市場（多數攤位有遮雨棚）",
              cuisine: "海鮮丼／壽司",
              signature: "北陸海鮮丼",
              budget: "約 ¥2,500 – ¥4,500 / 人",
              bookingTip: "適合雨天午餐安排。",
              mapQuery: "近江町市場",
              isDemo: true
            },
            {
              id: "d5-r3",
              time: "13:41 – 19:30",
              type: "shopping",
              title: "新高岡站 → Aeon 高岡室內購物中心（10:00–21:00）",
              items: "服飾、雜貨、伴手禮、晚餐美食街",
              taxFree: "支援免稅",
              hours: "10:00 – 21:00",
              note: "雨天減少戶外公園停留，改以室內商場逛街與用餐為主。",
              mapQuery: "イオンモール高岡",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 1,
              mode: "步行 / 巴士",
              direction: "近江町市場 → 東茶屋街・石浦神社",
              from: "近江町市場",
              to: "東茶屋街",
              duration: "約 15 – 20 分鐘",
              walkInfo: "步行約 1.2km 或搭市區巴士約 8 分鐘",
              isDemo: true
            },
            {
              afterIndex: 2,
              mode: "JR / 巴士",
              direction: "金澤市區 → 金澤站 → 新高岡站",
              from: "JR金澤站",
              to: "JR新高岡站",
              duration: "新幹線約 13 分鐘（13:41–13:54）",
              walkInfo: "金澤市區至金澤站搭巴士約 10–15 分鐘",
              isDemo: false
            }
          ]
        },
        {
          day: 6,
          date: "2026-11-12",
          displayDate: "11/12 (四)",
          area: "五箇山・白川鄉・金澤",
          weather: {
            icon: "🏡",
            high: 16,
            low: 4,
            rainProb: "25%",
            outfit: "山區清晨與傍晚溫差大（4–16°C），建議採洋蔥式穿搭＋防風保暖外套。",
            isDemo: false
          },
          lodging: {
            id: "hotel-kanazawa-d6",
            name: "金澤市區住宿（試算表：金澤）",
            areaTag: "金澤站／市區（連住）",
            address: "石川県金沢市木ノ新保町・武蔵町周辺",
            nearestStation: "JR金澤站",
            walkMinutes: "步行約 5–8 分鐘",
            checkIn: "15:00",
            checkOut: "11:00",
            bookingRef: "DEMO-KAN-20261111",
            mapQuery: "金沢駅",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d6-s1",
              time: "08:30 – 10:30",
              type: "spot",
              title: "五箇山合掌之里",
              mustGo: true,
              stayDuration: "約 1.5 – 2 小時",
              note: "世界文化遺產合掌造聚落，氛圍靜謐純樸，適合上午慢遊拍照。",
              mapQuery: "五箇山 合掌造り集落",
              isDemo: false
            },
            {
              id: "d6-s2",
              time: "11:30 – 15:00",
              type: "spot",
              title: "白川鄉合掌村 ＆ 荻町城跡展望台",
              mustGo: true,
              stayDuration: "約 3 – 3.5 小時",
              note: "登上荻町城跡展望台俯瞰合掌村全景，村內散策並享用午餐。",
              mapQuery: "白川郷 荻町城跡展望台",
              isDemo: false
            },
            {
              id: "d6-s3",
              time: "16:00 – 17:30",
              type: "spot",
              title: "兼六園",
              mustGo: true,
              stayDuration: "約 1 – 1.5 小時",
              note: "日本三大名園之一，秋季可欣賞紅葉與雪吊景緻（10/16–2/末開放時間為 07:00 – 18:00）。",
              mapQuery: "兼六園 金沢",
              isDemo: false
            },
            {
              id: "d6-s4",
              time: "18:00 – 19:30",
              type: "food",
              title: "金澤市區晚餐（[示範資料]）",
              cuisine: "北陸鄉土料理／金澤關東煮",
              signature: "金澤關東煮、治部煮、能登牛料理",
              budget: "約 ¥2,500 – ¥4,000 / 人",
              bookingTip: "秋冬夜晚適合品嚐熱呼呼的金澤關東煮。",
              mapQuery: "金沢 おでん 夕食",
              isDemo: true
            }
          ],
          rainyEvents: [
            {
              id: "d6-r1",
              time: "09:00 – 14:30",
              type: "spot",
              title: "五箇山合掌之里 → 白川鄉合掌村",
              mustGo: true,
              stayDuration: "視巴士班次安排",
              note: "雨天請備妥雨具與防水鞋套，合掌村木造屋簷與石板路雨天請小心步伐。",
              mapQuery: "白川郷",
              isDemo: true
            },
            {
              id: "d6-r2",
              time: "16:00 – 18:00",
              type: "spot",
              title: "兼六園（[示範資料：雨天縮短停留並留意濕滑]）",
              mustGo: true,
              stayDuration: "約 1 小時",
              note: "若雨勢較大，可改至金澤車站百貨與地下街用餐逛街。",
              mapQuery: "兼六園",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "濃飛巴士",
              direction: "五箇山 → 白川鄉",
              from: "五箇山巴士站",
              to: "白川鄉巴士總站",
              duration: "約 35 – 45 分鐘",
              walkInfo: "展望台可搭接駁車或步行約 15–20 分鐘",
              isDemo: true
            },
            {
              afterIndex: 1,
              mode: "濃飛巴士",
              direction: "白川鄉 → 金澤站 → 兼六園",
              from: "白川鄉巴士總站",
              to: "兼六園",
              duration: "巴士約 75 分鐘＋市區移動約 15 分鐘",
              walkInfo: "兼六園桂坂口或真弓坂口步行入園",
              isDemo: true
            }
          ]
        },
        {
          day: 7,
          date: "2026-11-13",
          displayDate: "11/13 (五)",
          area: "富山黑部峽谷・宇奈月・富山",
          weather: {
            icon: "🚃",
            high: 18,
            low: 6,
            rainProb: "20%",
            outfit: "峽谷風大且氣溫變化大（6–18°C），搭乘小火車務必攜帶防風外套或羽絨衣。",
            isDemo: false
          },
          lodging: {
            id: "hotel-toyama-2",
            name: "富山站2號周邊住宿（試算表：富山站2號）",
            areaTag: "JR富山站周邊",
            address: "富山県富山市明輪町・桜町周辺",
            nearestStation: "JR富山站／電鐵富山站",
            walkMinutes: "步行約 3–6 分鐘",
            checkIn: "15:00",
            checkOut: "11:00",
            bookingRef: "DEMO-TOY-20261113",
            mapQuery: "富山駅",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d7-s1",
              time: "09:31 – 10:36",
              type: "hub",
              title: "前往宇奈月溫泉 ＆ 山彥展望台（09:31 – 10:36）",
              mustGo: false,
              stayDuration: "車程約 65 分鐘＋散步",
              note: "試算表路線：新高岡 → 黑部宇奈月溫泉 → 新黑部 → 宇奈月溫泉，可順遊山彥展望台。",
              mapQuery: "やまびこ展望台 宇奈月",
              isDemo: false
            },
            {
              id: "d7-s2",
              time: "12:09 – 13:27",
              type: "spot",
              title: "富山黑部峽谷小火車（去程：宇奈月 → 欅平）",
              mustGo: true,
              stayDuration: "去程 12:09 – 13:27（約 78 分鐘）",
              note: "往返票價 4,960 日圓；Reservation No：5617。需提前 20 分鐘於櫃檯付款取票；沿途可見奧鐘橋、人喰岩、河原足湯、鐘釣站／黑薙站。",
              mapQuery: "黒部峡谷鉄道 宇奈月駅",
              isDemo: false
            },
            {
              id: "d7-s3",
              time: "14:37 – 15:54",
              type: "spot",
              title: "富山黑部峽谷小火車（回程：欅平 → 宇奈月）",
              mustGo: true,
              stayDuration: "回程 14:37 – 15:54（約 77 分鐘）",
              note: "搭乘回程小火車返回宇奈月溫泉，再前往富山市區飯店辦理入住。",
              mapQuery: "欅平駅 黒部峡谷鉄道",
              isDemo: false
            },
            {
              id: "d7-s4",
              time: "17:30 – 18:45",
              type: "spot",
              title: "富山環水公園（世界最美星巴克）",
              mustGo: true,
              stayDuration: "約 1 小時",
              note: "試算表標註富山環水公園、紅葉與銀杏、夜之散步道、富山縣美術館；星巴克營業時間 08:00 – 22:00。",
              mapQuery: "富岩運河環水公園",
              isDemo: false
            },
            {
              id: "d7-s5",
              time: "19:00 – 20:00",
              type: "food",
              title: "天婦羅 富山白蝦亭（白えび亭）",
              cuisine: "富山灣白蝦天婦羅料理",
              signature: "白蝦天婦羅丼、白蝦天婦羅定食",
              budget: "約 ¥1,400 – ¥2,400 / 人",
              bookingTip: "營業時間 11:00 – 20:00，建議 19:00 前抵達以免接近打烊。",
              mapQuery: "白えび亭 富山",
              isDemo: false
            }
          ],
          rainyEvents: [
            {
              id: "d7-r1",
              time: "12:09 – 15:54",
              type: "spot",
              title: "富山黑部峽谷小火車往返（Res: 5617）",
              mustGo: true,
              stayDuration: "去程 12:09–13:27 / 回程 14:37–15:54",
              note: "需提前 20 分鐘於櫃檯付款取票；雨天請穿戴防水外套與雨褲。",
              mapQuery: "黒部峡谷鉄道 宇奈月駅",
              isDemo: false
            },
            {
              id: "d7-r2",
              time: "17:30 – 20:00",
              type: "food",
              title: "天婦羅 富山白蝦亭（11:00–20:00）",
              cuisine: "富山白蝦天婦羅",
              signature: "白蝦天婦羅丼",
              budget: "約 ¥1,400 – ¥2,400 / 人",
              bookingTip: "位於富山站附近，雨天移動方便。",
              mapQuery: "白えび亭",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 1,
              mode: "峽谷小火車",
              direction: "宇奈月站 → 欅平站",
              from: "宇奈月站",
              to: "欅平站",
              duration: "約 78 分鐘（12:09–13:27）",
              walkInfo: "請提前 20 分鐘至櫃檯辦理付款取票",
              isDemo: false
            },
            {
              afterIndex: 2,
              mode: "小火車＋地方鐵道/新幹線",
              direction: "欅平 → 宇奈月 → 富山市區",
              from: "欅平站",
              to: "JR富山站",
              duration: "小火車 77 分鐘＋市區移動約 50–65 分鐘",
              walkInfo: "富山站北口步行約 9 分鐘至環水公園",
              isDemo: true
            }
          ]
        },
        {
          day: 8,
          date: "2026-11-14",
          displayDate: "11/14 (六)",
          area: "富山 → 飛驒高山",
          weather: {
            icon: "🍣",
            high: 15,
            low: 4,
            rainProb: "20%",
            outfit: "高山海拔較高且早晚冷（4–15°C），務必備妥保暖外套、圍巾與好走平底鞋。",
            isDemo: false
          },
          lodging: {
            id: "hotel-takayama-kuretakeso",
            name: "高山站前吳竹莊酒店",
            areaTag: "JR高山站前（試算表：高山站前吳竹莊酒店）",
            address: "岐阜県高山市花里町4-126",
            nearestStation: "JR高山站／高山濃飛巴士中心",
            walkMinutes: "步行約 2–4 分鐘",
            checkIn: "15:00",
            checkOut: "10:00",
            bookingRef: "DEMO-TAK-20261114",
            mapQuery: "ホテル呉竹荘 高山駅前",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d8-s1",
              time: "09:30 – 11:30",
              type: "hub",
              title: "JR 高山本線：富山 → 飛驒高山（[示範資料：建議上午班次]）",
              mustGo: false,
              stayDuration: "車程約 1 小時 30 分鐘",
              note: "沿宮川與溪谷鐵道前往飛驒高山，抵達後先至飯店寄放行李。",
              mapQuery: "高山駅 岐阜",
              isDemo: true
            },
            {
              id: "d8-s2",
              time: "11:45 – 13:15",
              type: "food",
              title: "すし処鳴海 Sushi",
              cuisine: "壽司料理",
              signature: "握壽司拼盤、季節海鮮壽司",
              budget: "約 ¥2,500 – ¥4,500 / 人",
              bookingTip: "營業時間約 11:30 – 14:00，建議中午前前往用餐。",
              mapQuery: "すし処鳴海 高山",
              isDemo: false
            },
            {
              id: "d8-s3",
              time: "13:30 – 17:00",
              type: "spot",
              title: "飛驒高山古建築群・高山陣屋・高山中橋",
              mustGo: true,
              stayDuration: "約 3 – 3.5 小時",
              note: "試算表重點景點：漫步老街古建築群、參觀高山陣屋（08:45 – 16:30）與朱紅色高山中橋紅葉景緻。",
              mapQuery: "高山陣屋",
              isDemo: false
            },
            {
              id: "d8-s4",
              time: "18:00 – 19:30",
              type: "food",
              title: "飛驒高山晚餐（[示範資料]）",
              cuisine: "飛驒牛料理／鄉土料理",
              signature: "飛驒牛朴葉味噌燒、飛驒牛壽司",
              budget: "約 ¥3,000 – ¥5,500 / 人",
              bookingTip: "週六晚餐建議提早入座或預約。",
              mapQuery: "高山 飛騨牛 夕食",
              isDemo: true
            }
          ],
          rainyEvents: [
            {
              id: "d8-r1",
              time: "11:45 – 13:15",
              type: "food",
              title: "すし処鳴海 Sushi（11:30–14:00）",
              cuisine: "壽司料理",
              signature: "握壽司套餐",
              budget: "約 ¥2,500 – ¥4,500 / 人",
              bookingTip: "午餐時段建議盡早前往。",
              mapQuery: "すし処鳴海 高山",
              isDemo: false
            },
            {
              id: "d8-r2",
              time: "13:30 – 16:30",
              type: "spot",
              title: "高山陣屋（08:45–16:30）＆ 陣屋前朝市/老街散策",
              mustGo: true,
              stayDuration: "約 2 – 3 小時",
              note: "雨天可重點參觀高山陣屋室內建築與歷史展廳，並視雨勢逛老街。",
              mapQuery: "高山陣屋",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 1,
              mode: "步行",
              direction: "高山站／壽司店 → 高山陣屋・中橋・古建築群",
              from: "すし処鳴海",
              to: "高山中橋・古建築群",
              duration: "約 10 – 15 分鐘",
              walkInfo: "全程步行約 10–15 分鐘，老街區適合步行探索",
              isDemo: true
            }
          ]
        },
        {
          day: 9,
          date: "2026-11-15",
          displayDate: "11/15 (日)",
          area: "飛驒高山 → 下呂溫泉 → 名古屋",
          weather: {
            icon: "♨️",
            high: 16,
            low: 9,
            rainProb: "15%",
            outfit: "白天可穿薄長袖＋針織衫，17:00 後賞夜楓與移動至名古屋建議備妥外套。",
            isDemo: false
          },
          lodging: {
            id: "hotel-nagoya-d9",
            name: "名古屋市區住宿（試算表：名古屋）",
            areaTag: "名古屋站／榮周邊",
            address: "愛知県名古屋市中村区・中区周辺",
            nearestStation: "JR名古屋站／名鐵名古屋站",
            walkMinutes: "步行約 4–8 分鐘",
            checkIn: "15:00",
            checkOut: "11:00",
            bookingRef: "DEMO-NGO-20261115",
            mapQuery: "名古屋駅",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d9-s1",
              time: "09:36 – 10:26",
              type: "hub",
              title: "JR 特急飛驒號：高山站 → 下呂站（09:36 – 10:26，備選 11:35 – 12:21）",
              mustGo: false,
              stayDuration: "車程約 50 分鐘",
              note: "試算表標註搭乘 JR 特急飛驒號前往下呂溫泉，建議提前確認指定席劃位。",
              mapQuery: "下呂駅",
              isDemo: false
            },
            {
              id: "d9-s2",
              time: "10:40 – 14:00",
              type: "food",
              title: "下呂溫泉美食巡禮：下呂布丁・GEROGERO BUTTER STAND・湯島庵飛驒牛壽司",
              cuisine: "溫泉甜點與飛驒牛壽司",
              signature: "下呂布丁、GEROGERO BUTTER STAND 奶油點心、湯島庵飛驒牛握壽司",
              budget: "約 ¥1,800 – ¥3,500 / 人",
              bookingTip: "湯島庵週三公休（11/15 為週日正常營業）；亦可順遊溫泉博物館與下呂溫泉合掌村。",
              mapQuery: "湯島庵 下呂",
              isDemo: false
            },
            {
              id: "d9-s3",
              time: "12:05 – 12:18 / 14:34 – 14:47",
              type: "spot",
              title: "中山七里溪谷散步",
              mustGo: false,
              stayDuration: "約 1 – 1.5 小時",
              note: "試算表標註中山七里散步時段（12:05–12:18 / 14:34–14:47），欣賞溪谷與秋葉景緻。",
              mapQuery: "中山七里 岐阜",
              isDemo: false
            },
            {
              id: "d9-s4",
              time: "17:00 – 18:30",
              type: "spot",
              title: "下呂溫泉寺（173級石階夜楓）＆ 郡上八幡城紅葉點燈",
              mustGo: true,
              stayDuration: "點燈時段 17:00 – 20:00",
              note: "試算表重點夜楓行程（17:00 – 20:00）：下呂溫泉寺 173 級石階與郡上八幡城紅葉點燈，隨後前往名古屋入住。",
              mapQuery: "温泉寺 下呂",
              isDemo: false
            }
          ],
          rainyEvents: [
            {
              id: "d9-r1",
              time: "09:36 – 10:26",
              type: "hub",
              title: "JR 特急飛驒號：高山站 → 下呂站（09:36 – 10:26）",
              mustGo: false,
              stayDuration: "約 50 分鐘",
              note: "抵達下呂後可先參觀溫泉博物館室內展區或品嚐湯島庵飛驒牛壽司與下呂布丁。",
              mapQuery: "下呂温泉博物館",
              isDemo: true
            },
            {
              id: "d9-r2",
              time: "17:30 – 20:00",
              type: "hub",
              title: "前往名古屋市區飯店與室內晚餐（[示範資料]）",
              mustGo: false,
              stayDuration: "視交通班次安排",
              note: "雨天若山區夜楓點燈受影響，可提早前往名古屋站或榮商圈用餐休息。",
              mapQuery: "名古屋駅",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "步行",
              direction: "JR下呂站 → 下呂溫泉街／湯島庵",
              from: "JR下呂站",
              to: "下呂溫泉街",
              duration: "約 8 – 12 分鐘",
              walkInfo: "全程步行約 8–12 分鐘",
              isDemo: true
            },
            {
              afterIndex: 2,
              mode: "JR / 巴士 / 鐵道",
              direction: "下呂／郡上八幡 → 名古屋",
              from: "下呂站／郡上八幡",
              to: "名古屋",
              duration: "特急飛驒號至名古屋約 1 小時 30 分鐘",
              walkInfo: "視最終轉乘方式步行至飯店",
              isDemo: true
            }
          ]
        },
        {
          day: 10,
          date: "2026-11-16",
          displayDate: "11/16 (一)",
          area: "吉卜力公園・香嵐溪",
          weather: {
            icon: "🍁",
            high: 18,
            low: 9,
            rainProb: "15%",
            outfit: "白天氣溫舒適（9–18°C），建議洋蔥式穿搭，傍晚前往香嵐溪賞楓請帶外套。",
            isDemo: false
          },
          lodging: {
            id: "hotel-nagoya-d10",
            name: "名古屋市區住宿（試算表：名古屋）",
            areaTag: "名古屋站／榮周邊（連住）",
            address: "愛知県名古屋市中村区・中区周辺",
            nearestStation: "JR名古屋站／名鐵名古屋站",
            walkMinutes: "步行約 4–8 分鐘",
            checkIn: "15:00",
            checkOut: "11:00",
            bookingRef: "DEMO-NGO-20261115",
            mapQuery: "名古屋駅",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d10-s1",
              time: "10:00 – 15:30",
              type: "spot",
              title: "吉卜力公園（愛・地球博紀念公園內）",
              mustGo: true,
              stayDuration: "約 4 – 5 小時",
              note: "試算表重點行程；營業時間 10:00 – 17:00，建議依預約票券時段入園暢遊各大園區。",
              mapQuery: "ジブリパーク 愛知県",
              isDemo: false
            },
            {
              id: "d10-s2",
              time: "16:30 – 19:30",
              type: "spot",
              title: "香嵐溪 – 待月橋",
              mustGo: true,
              stayDuration: "約 2 – 3 小時",
              note: "愛知縣知名紅葉勝地，搭配待月橋與秋季夜間點燈欣賞河畔楓紅。",
              mapQuery: "香嵐渓 待月橋",
              isDemo: false
            },
            {
              id: "d10-s3",
              time: "20:00 – 21:15",
              type: "food",
              title: "名古屋市區晚餐（[示範資料]）",
              cuisine: "名古屋名物（味噌豬排／手羽先）",
              signature: "味噌豬排定食、炸雞翅",
              budget: "約 ¥1,800 – ¥3,200 / 人",
              bookingTip: "返回名古屋市區後用餐。",
              mapQuery: "名古屋 味噌カツ 夕食",
              isDemo: true
            }
          ],
          rainyEvents: [
            {
              id: "d10-r1",
              time: "10:00 – 15:30",
              type: "spot",
              title: "吉卜力公園（10:00 – 17:00）",
              mustGo: true,
              stayDuration: "約 4 – 5 小時",
              note: "部分展館為室內空間，室外移動請備妥雨具。",
              mapQuery: "ジブリパーク",
              isDemo: false
            },
            {
              id: "d10-r2",
              time: "16:30 – 20:30",
              type: "shopping",
              title: "名古屋市區地下街與百貨購物（[示範資料]）",
              items: "名古屋伴手禮、服飾、美妝",
              taxFree: "大型百貨與商場支援免稅",
              hours: "10:00 – 20:00",
              note: "雨天若香嵐溪天候不佳，可改至名古屋市區室內商場逛街與用餐。",
              mapQuery: "名古屋 栄 地下街",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "磁浮線 / 巴士 / 接駁車",
              direction: "愛・地球博紀念公園 → 香嵐溪（待月橋）",
              from: "愛・地球博記念公園站",
              to: "香嵐溪",
              duration: "約 50 – 75 分鐘（視接駁路線）",
              walkInfo: "香嵐溪停車場至待月橋步行約 5–10 分鐘",
              isDemo: true
            },
            {
              afterIndex: 1,
              mode: "巴士 / 鐵道",
              direction: "香嵐溪 → 名古屋市區",
              from: "香嵐溪",
              to: "名古屋市區",
              duration: "約 75 – 95 分鐘",
              walkInfo: "視轉乘路線步行至飯店或餐廳",
              isDemo: true
            }
          ]
        },
        {
          day: 11,
          date: "2026-11-17",
          displayDate: "11/17 (二)",
          area: "長島 Outlet・大須商店街・名古屋榮 → 中部機場",
          weather: {
            icon: "🛍️",
            high: 19,
            low: 10,
            rainProb: "20%",
            outfit: "舒適好穿脫的衣物＋好走的鞋，方便在 Outlet 與市區商場試穿與移動。",
            isDemo: false
          },
          lodging: {
            id: "hotel-ngo-airport-1",
            name: "中部機場1號周邊住宿（試算表：中部機場1號）",
            areaTag: "中部國際機場 (NGO) 旁",
            address: "愛知県常滑市セントレア1丁目周辺",
            nearestStation: "名鐵中部國際機場站",
            walkMinutes: "步行約 2–5 分鐘",
            checkIn: "15:00",
            checkOut: "10:00",
            bookingRef: "DEMO-NGO-20261117",
            mapQuery: "中部国際空港 ホテル",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d11-s1",
              time: "09:00 – 09:55",
              type: "hub",
              title: "名鐵巴士：名鐵巴士中心 → 長島溫泉（09:00 – 09:55）",
              mustGo: false,
              stayDuration: "車程約 55 分鐘",
              note: "前往三井 OUTLET PARK 爵士之夢長島（營業時間 10:00 – 21:00；11/13 – 11/29 為 Sale 折扣期間）。",
              mapQuery: "名鉄バスセンター",
              isDemo: false
            },
            {
              id: "d11-s2",
              time: "10:00 – 13:40",
              type: "shopping",
              title: "三井 OUTLET PARK 爵士之夢長島",
              items: "agnès b.(South 1F 1300)、adidas(South 2F 2320)、NIKE(South 2F 2080-1)、NEW BALANCE(South 2F 2290)、Levi's(South 2F 2260)、GLOBAL WORK(Park Side 2F 9040)、earth music&ecology(Park Side 2F 9060)、AS KNOW AS(2F 7020)、ACE & UGG(South 2F 11200)、niko and ...(North 2F 5080)",
              taxFree: "Outlet 內多數指定品牌店鋪提供免稅服務（需持護照正本）",
              hours: "10:00 – 21:00（11/13 – 11/29 Sale 期間）",
              note: "試算表已完整列出各品牌區域名稱與櫃號，建議先鎖定重點櫃位。",
              mapQuery: "三井アウトレットパーク ジャズドリーム長島",
              isDemo: false
            },
            {
              id: "d11-s3",
              time: "13:50 – 16:20",
              type: "shopping",
              title: "大須商店街 ＆ KOMEHYO 名古屋本店",
              items: "大須商店街小吃與選物、KOMEHYO 精品/珠寶/鐘錶/服飾",
              taxFree: "KOMEHYO 與部分商店街店家支援免稅",
              hours: "大須商店街多數店家約 11:00 – 19:00",
              note: "試算表標註 13:50 – 14:58 移動/逛街時段，可順道品嚐大須小吃與逛 KOMEHYO。",
              mapQuery: "大須商店街 名古屋",
              isDemo: false
            },
            {
              id: "d11-s4",
              time: "16:30 – 20:15",
              type: "shopping",
              title: "名古屋榮商圈購物（16:30 – 20:15）",
              items: "Afternoon Tea LIVING(LACHIC)、Daiso SKYLE 7F(含Standard Products & THREEPPY)、3COINS+plus(Melsa榮)、Sanrio house(PARCO西館 B1F)、唐吉訶德名古屋榮本店、千里馬藥局、大國藥妝",
              taxFree: "唐吉訶德、大國藥妝與部分百貨支援免稅（百圓商店通常不免稅或依店鋪規範）",
              hours: "百貨約至 20:00；唐吉訶德營業時間較晚",
              note: "試算表完整列出榮區重點店鋪，最後採買伴手禮與藥妝。",
              mapQuery: "栄 名古屋 ショッピング",
              isDemo: false
            },
            {
              id: "d11-s5",
              time: "20:48 – 21:18",
              type: "hub",
              title: "名鐵電車：名鐵名古屋 → 中部國際機場（20:48 – 21:18，備選 21:19 – 21:47）",
              mustGo: false,
              stayDuration: "車程約 30 分鐘",
              note: "搭乘名鐵 μ-SKY 或特急前往中部國際機場飯店入住，整理行李準備隔日返程。",
              mapQuery: "中部国際空港駅",
              isDemo: false
            }
          ],
          rainyEvents: [
            {
              id: "d11-r1",
              time: "09:00 – 13:40",
              type: "shopping",
              title: "長島溫泉巴士 → 三井 OUTLET PARK 爵士之夢長島",
              items: "各指定品牌櫃位（10:00 – 21:00）",
              taxFree: "依各櫃位免稅規定辦理",
              hours: "10:00 – 21:00",
              note: "雨天建議穿雨衣或撐傘往返各棟建築。",
              mapQuery: "三井アウトレットパーク ジャズドリーム長島",
              isDemo: false
            },
            {
              id: "d11-r2",
              time: "16:30 – 20:15",
              type: "shopping",
              title: "名古屋榮商圈室內購物（LACHIC / PARCO / 唐吉訶德 / 藥妝）",
              items: "Afternoon Tea LIVING、Sanrio house、唐吉訶德、藥妝店",
              taxFree: "依各店鋪免稅規範辦理",
              hours: "依各店鋪公告為準",
              note: "雨天可將重心放在榮區百貨、地下街與藥妝店。",
              mapQuery: "名古屋パルコ",
              isDemo: true
            },
            {
              id: "d11-r3",
              time: "20:48 – 21:18",
              type: "hub",
              title: "名鐵電車前往中部國際機場飯店（20:48 – 21:18）",
              mustGo: false,
              stayDuration: "約 30 分鐘",
              note: "抵達機場後可經由機場連通通道前往飯店。",
              mapQuery: "中部国際空港",
              isDemo: false
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "步行",
              direction: "長島溫泉巴士站 → 三井 OUTLET PARK 爵士之夢長島",
              from: "長島溫泉",
              to: "爵士之夢長島",
              duration: "約 3 – 5 分鐘",
              walkInfo: "緊鄰巴士站，步行數分鐘即達",
              isDemo: false
            },
            {
              afterIndex: 2,
              mode: "地下鐵",
              direction: "大須觀音／矢場町 → 榮站",
              from: "大須／KOMEHYO",
              to: "榮商圈",
              duration: "約 5 – 10 分鐘",
              walkInfo: "地下鐵名城線或步行約 15–20 分鐘",
              isDemo: true
            },
            {
              afterIndex: 3,
              mode: "步行／地下鐵＋名鐵",
              direction: "榮 → 名鐵名古屋站 → 中部國際機場",
              from: "榮商圈",
              to: "中部國際機場",
              duration: "電車約 30 分鐘（20:48–21:18）",
              walkInfo: "先由榮前往名鐵名古屋站搭車",
              isDemo: false
            }
          ]
        },
        {
          day: 12,
          date: "2026-11-18",
          displayDate: "11/18 (三)",
          area: "中部國際機場 → 香港",
          weather: {
            icon: "✈️",
            high: 18,
            low: 11,
            rainProb: "20%",
            outfit: "舒適好活動的機上穿搭＋薄外套（機艙冷氣較涼）。",
            isDemo: true
          },
          lodging: {
            id: "hotel-ngo-airport-d12",
            name: "今日返程回家（前一晚住宿：中部機場1號）",
            areaTag: "中部國際機場 (NGO)",
            address: "愛知県常滑市セントレア1丁目",
            nearestStation: "名鐵中部國際機場站",
            walkMinutes: "步行約 3 分鐘至航廈",
            checkIn: "—",
            checkOut: "10:00",
            bookingRef: "DEMO-NGO-20261117",
            mapQuery: "中部国際空港",
            isDemo: true
          },
          sunnyEvents: [
            {
              id: "d12-s1",
              time: "10:00 – 12:30",
              type: "shopping",
              title: "中部國際機場伴手禮與免稅店最後採買（[示範資料]）",
              items: "名古屋蝦餅、點心伴手禮、免稅商品",
              taxFree: "機場免稅店直接免稅或依規範辦理",
              hours: "依各航廈店鋪公告為準",
              note: "辦理退房並前往機場航廈報到、託運行李，確認最後一輪伴手禮。",
              mapQuery: "中部国際空港 銘品館",
              isDemo: true
            },
            {
              id: "d12-s2",
              time: "15:30 – 18:55",
              type: "hub",
              title: "搭乘回程航班返抵香港（[示範資料：CX539 15:30 JST – 18:55 HKT]）",
              mustGo: false,
              stayDuration: "飛行約 4 小時 25 分鐘",
              note: "注意日本與香港有 1 小時時差（日本 15:30 起飛，抵達香港當地時間約 18:55），平安結束 12 天紅葉之旅。",
              mapQuery: "香港國際機場",
              isDemo: true
            }
          ],
          rainyEvents: [
            {
              id: "d12-r1",
              time: "10:00 – 15:30",
              type: "hub",
              title: "中部國際機場室內航廈候機與返程（[示範資料]）",
              mustGo: false,
              stayDuration: "視航班時間安排",
              note: "全程於機場室內航廈與候機區活動，不受戶外天氣影響。",
              mapQuery: "中部国際空港",
              isDemo: true
            }
          ],
          transitions: [
            {
              afterIndex: 0,
              mode: "步行",
              direction: "中部機場飯店／商場 → 報到櫃檯與登機門",
              from: "中部國際機場航廈",
              to: "出境審查與登機門",
              duration: "約 10 – 15 分鐘",
              walkInfo: "建議於起飛前 2.5 – 3 小時抵達機場辦理手續",
              isDemo: true
            }
          ]
        }
      ],

      // 行前清單預設項目（支援勾選、新增、刪除與 localStorage 儲存）
      defaultChecklist: {
        todo: [
          { id: "td-1", text: "確認護照效期（需足夠）與 Visit Japan Web 填寫", done: false, isDemo: true },
          { id: "td-2", text: "確認嵐山祐齋亭預約代號：YSEDDV（11/9 10:30–11:00）", done: false, isDemo: false },
          { id: "td-3", text: "確認嵯峨野嵐山小火車車票：5號車廂 6C（ARS_SAGANO_KANKO-20261009-AMFU）", done: false, isDemo: false },
          { id: "td-4", text: "確認富山黑部峽谷小火車預約代號：5617（11/13 需提前20分櫃檯付款）", done: false, isDemo: false },
          { id: "td-5", text: "11/11 於金澤站西口巴士總站北陸鐵道票務中心兌換濃飛巴士票", done: false, isDemo: false },
          { id: "td-6", text: "比較並確認「JR北陸拱型鐵路周遊券 7日」與「高山北陸地區周遊券 5日（20,000日圓）」方案", done: false, isDemo: false },
          { id: "td-7", text: "投保涵蓋海外醫療與班機延誤之旅遊保險", done: false, isDemo: true }
        ],
        packing: [
          { id: "pk-1", text: "洋蔥式秋裝（4–19°C 溫差大，山區與北陸偏涼）", done: false, isDemo: false },
          { id: "pk-2", text: "防風保暖外套、針織衫與輕便圍巾", done: false, isDemo: true },
          { id: "pk-3", text: "好走耐走的步鞋／休閒鞋＋折疊傘或輕便雨衣", done: false, isDemo: true },
          { id: "pk-4", text: "護照正本、日圓現鈔、信用卡與備用行動電源", done: false, isDemo: true },
          { id: "pk-5", text: "個人常備藥品、保濕乳液與護唇膏", done: false, isDemo: true }
        ]
      },

      // 住宿速查頁 - 伴手禮與退稅提醒
      souvenirGuides: [
        {
          region: "京都（嵐山・四條新京極）",
          items: "抹茶甜品、京都點心、高木批發超市三条店零食飲料（注意 19:30 關店）。",
          taxTip: "百貨與大型免稅店需出示護照正本；超市或一般小店依店鋪標示為準。",
          isDemo: false
        },
        {
          region: "北陸（金澤・高岡・富山・飛驒高山・下呂）",
          items: "近江町海鮮/乾貨、富山白蝦點心、飛驒高山味噌/點心、下呂布丁與溫泉點心。",
          taxTip: "消耗品與一般物品免稅規定依各店鋪免稅櫃檯為準，妥善包裝至離境。",
          isDemo: true
        },
        {
          region: "名古屋＆長島 Outlet",
          items: "長島 Outlet（11/13–11/29 Sale 期間，各品牌櫃號詳見 Day 11）、大須商店街、KOMEHYO、榮區 Afternoon Tea LIVING、Daiso SKYLE 7F、3COINS+plus、Sanrio house、唐吉訶德、千里馬藥局、大國藥妝。",
          taxTip: "離境前請確認免稅封袋於日本海關申報流程，並留意隨身與託運行李重量限制。",
          isDemo: false
        }
      ],

      // 住宿速查頁 - 旅遊與緊急資訊速查
      emergencyInfo: {
        reservations: [
          { name: "嵐山 祐齋亭（11/9 10:30–11:00）", code: "YSEDDV", isDemo: false },
          { name: "嵯峨野嵐山小火車（11/9 13:02，5號車廂 6C）", code: "ARS_SAGANO_KANKO-20261009-AMFU", isDemo: false },
          { name: "富山黑部峽谷小火車（11/13 12:09/14:37，提前20分櫃檯付款）", code: "5617", isDemo: false }
        ],
        insuranceNote: "保單號碼、保險公司 24 小時海外急難救助專線與理賠電話請填寫於此（[示範資料] 建議將保單 PDF 存於手機離線資料夾）。",
        hotlines: [
          { label: "日本警察局（報警／遺失）", number: "110" },
          { label: "日本消防與救護車", number: "119" },
          { label: "日本海上保安廳緊急通報", number: "118" },
          { label: "JNTO 日本政府觀光局旅客熱線（多語言）", number: "050-3816-2787" }
        ]
      },

      // 試算表「最後計算」參考基準
      budgetReference: {
        jpyPass5Days: 20000, // 高山北陸地區周遊券 5日（20,000 日圓）
        jpyPass7DaysNote: "JR北陸拱型鐵路周遊券 7日（[示範資料] 票價請依當年度官方公告為準）",
        baseEstimatedJpy: 10340 // 試算表已知單筆交通/門票示例加總（1,800 + 2,000 + 880 + 4,960 + 700 等示範基準，會與使用者每日記帳即時加總）
      }
    };

    // ==================== 狀態管理 ====================
    const STORAGE_KEY = "kansai_hokuriku_nagoya_2026_v1";

    let appState = {
      activeSection: "overview",
      selectedPairId: "pair-1-2",
      selectedDay: 1,
      weatherMode: "sunny",
      jpyToHkdRate: TRIP_DATA.defaultJpyToHkdRate,
      completedEvents: {},      // { [eventId]: true }
      dayExpenses: {},          // { [dayNum]: [ { id, label, jpy } ] }
      checklist: {
        todo: JSON.parse(JSON.stringify(TRIP_DATA.defaultChecklist.todo)),
        packing: JSON.parse(JSON.stringify(TRIP_DATA.defaultChecklist.packing))
      }
    };

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const parsed = JSON.parse(raw);
        appState = {
          ...appState,
          ...parsed,
          jpyToHkdRate: Number(parsed.jpyToHkdRate) > 0 ? Number(parsed.jpyToHkdRate) : TRIP_DATA.defaultJpyToHkdRate,
          completedEvents: parsed.completedEvents || {},
          dayExpenses: parsed.dayExpenses || {},
          checklist: {
            todo: Array.isArray(parsed.checklist?.todo) ? parsed.checklist.todo : JSON.parse(JSON.stringify(TRIP_DATA.defaultChecklist.todo)),
            packing: Array.isArray(parsed.checklist?.packing) ? parsed.checklist.packing : JSON.parse(JSON.stringify(TRIP_DATA.defaultChecklist.packing))
          }
        };
      } catch (err) {
        console.warn("讀取儲存資料時發生錯誤，使用預設值：", err);
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (err) {
        console.warn("儲存資料時發生錯誤：", err);
      }
    }

    function showToast(message) {
      const box = document.getElementById("toast-box");
      if (!box) return;
      const item = document.createElement("div");
      item.className = "bg-[#1D3557] text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-2xl border-2 border-[#FFFDF9] card-animate";
      item.textContent = message;
      box.appendChild(item);
      setTimeout(() => {
        item.remove();
      }, 2400);
    }

    function formatHkd(jpyAmount) {
      const val = Number(jpyAmount || 0) * Number(appState.jpyToHkdRate || TRIP_DATA.defaultJpyToHkdRate);
      return val.toFixed(1);
    }

    function demoBadge(isDemo) {
      if (!isDemo) return "";
      return `<span class="inline-block text-[11px] font-bold bg-[#EFECE6] text-[#635B56] border border-[#C7BFB2] px-2 py-0.5 rounded-full ml-1.5 align-middle">[示範資料]</span>`;
    }

    function googleMapsUrl(query) {
      return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(query)}`;
    }

    // ==================== 導覽與捲動 ====================
    function switchSection(sectionKey) {
      appState.activeSection = sectionKey;
      saveState();

      const sections = ["overview", "itinerary", "checklist", "lodging"];
      sections.forEach((key) => {
        const secEl = document.getElementById(`section-${key}`);
        const navBtn = document.getElementById(`nav-${key}`);
        if (secEl) {
          if (key === sectionKey) {
            secEl.classList.remove("hidden");
          } else {
            secEl.classList.add("hidden");
          }
        }
        if (navBtn) {
          if (key === sectionKey) {
            navBtn.className = "nav-btn min-h-[64px] rounded-2xl border-2 px-3 py-2 flex flex-col items-center justify-center gap-1 font-hand font-bold text-sm transition-colors cursor-pointer bg-[#1D3557] text-white border-[#1D3557]";
          } else {
            navBtn.className = "nav-btn min-h-[64px] rounded-2xl border-2 px-3 py-2 flex flex-col items-center justify-center gap-1 font-hand font-bold text-sm transition-colors cursor-pointer bg-[#FFFDF9] text-[#262322] border-[#E2D9CC] hover:border-[#C84B31]";
          }
        }
      });

      if (sectionKey === "itinerary") renderItinerarySection();
      if (sectionKey === "checklist") renderChecklistSection();
      if (sectionKey === "lodging") renderLodgingSection();
      if (sectionKey === "overview") renderOverviewSection();

      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function scrollToTopMenu() {
      const el = document.getElementById("top-menu");
      if (el) {
        el.scrollIntoView({ behavior: "smooth" });
      } else {
        window.scrollTo({ top: 0, behavior: "smooth" });
      }
    }

    function updateGlobalRate(val) {
      const parsed = parseFloat(val);
      if (!isNaN(parsed) && parsed > 0) {
        appState.jpyToHkdRate = parsed;
        saveState();
        renderOverviewSection();
        if (appState.activeSection === "itinerary") renderDayExpenses();
        if (appState.activeSection === "lodging") renderTotalBudgetCard();
        showToast(`已更新匯率：1 JPY = ${parsed} HKD`);
      }
    }

    // ==================== 一、總覽頁渲染 ====================
    function renderOverviewSection() {
      const rateInput = document.getElementById("global-jpy-rate");
      const rateDisp = document.getElementById("current-rate-display");
      if (rateInput) rateInput.value = appState.jpyToHkdRate;
      if (rateDisp) rateDisp.textContent = appState.jpyToHkdRate;

      renderTripStatusBanner();
      renderBoardingPasses();
      renderRouteSummary();
    }

    function renderTripStatusBanner() {
      const banner = document.getElementById("trip-status-banner");
      if (!banner) return;

      const now = new Date();
      // 旅程起訖日期（以當地時間年月日比對）
      const start = new Date("2026-11-07T00:00:00");
      const endExclusive = new Date("2026-11-19T00:00:00");

      if (now >= start && now < endExclusive) {
        const diffDays = Math.floor((now - start) / (1000 * 60 * 60 * 24)) + 1;
        const currentDayNum = Math.min(Math.max(diffDays, 1), 12);
        const dayObj = TRIP_DATA.days.find((d) => d.day === currentDayNum) || TRIP_DATA.days[0];
        const nextEvent = dayObj.sunnyEvents[0];

        banner.innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <span class="inline-flex items-center gap-1.5 bg-[#C84B31] text-white text-xs font-bold px-3 py-1 rounded-full">
              🍁 旅程進行中・第 ${currentDayNum} 天 / 共 12 天
            </span>
            <span class="text-xs font-bold text-[#1D3557] bg-[#EBF4FA] px-3 py-1 rounded-full border border-[#9EC5DF]">
              ${dayObj.displayDate} · ${dayObj.area}
            </span>
          </div>
          <p class="font-hand text-lg sm:text-xl font-black text-[#262322]">
            下一個行程提醒：${nextEvent ? nextEvent.title : dayObj.area}
          </p>
          <p class="text-xs sm:text-sm text-[#635B56] mt-1">
            ${nextEvent ? `${nextEvent.time} — ${nextEvent.note}` : "祝旅途愉快！"}
          </p>
        `;
      } else if (now < start) {
        const diffMs = start - now;
        const daysLeft = Math.floor(diffMs / (1000 * 60 * 60 * 24));
        const hoursLeft = Math.floor((diffMs % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
        const minsLeft = Math.floor((diffMs % (1000 * 60 * 60)) / (1000 * 60));

        banner.innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <span class="inline-flex items-center gap-1.5 bg-[#9E2A2B] text-white text-xs font-bold px-3 py-1 rounded-full">
              ⏳ 出發倒數計時
            </span>
            <span class="text-xs font-bold text-[#635B56]">出發日：2026 年 11 月 7 日（六）</span>
          </div>
          <div class="font-hand text-2xl sm:text-3xl font-black text-[#C84B31] my-1">
            還有 ${daysLeft} 天 ${hoursLeft} 小時 ${minsLeft} 分
          </div>
          <p class="text-xs sm:text-sm text-[#635B56]">
            首站前往關西大阪梅田，展開 12 天關西・北陸・名古屋賞楓之旅！
          </p>
        `;
      } else {
        banner.innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <span class="inline-flex items-center gap-1.5 bg-[#1D3557] text-white text-xs font-bold px-3 py-1 rounded-full">
              📖 旅程紀錄模式（2026/11/07 – 11/18）
            </span>
            <span class="text-xs font-bold text-[#635B56]">共 12 天行程手冊</span>
          </div>
          <p class="font-hand text-lg sm:text-xl font-black text-[#262322]">
            關西・北陸・名古屋紅葉之旅（12 天完整行程）
          </p>
          <p class="text-xs sm:text-sm text-[#635B56] mt-1">
            可隨時切換「每日行程」、「行前清單」與「住宿速查」檢視或編輯旅遊紀錄。
          </p>
        `;
      }
    }

    function renderBoardingPasses() {
      const container = document.getElementById("boarding-passes-container");
      if (!container) return;

      const passes = [TRIP_DATA.flights.outbound, TRIP_DATA.flights.inbound];
      container.innerHTML = passes.map((f) => `
        <article class="bg-[#FFFDF9] border-2 border-[#C84B31] rounded-2xl overflow-hidden">
          <div class="bg-[#C84B31] text-white px-4 py-2.5 flex items-center justify-between">
            <span class="font-hand font-bold text-sm">${f.label} · ${f.flightNo}</span>
            <span class="text-xs font-bold bg-[#FFFDF9] text-[#9E2A2B] px-2.5 py-0.5 rounded-full">
              ${f.flightDuration}
            </span>
          </div>

          <div class="p-4 space-y-2.5">
            <div class="text-xs font-bold text-[#635B56]">
              ${f.airline}${demoBadge(f.isDemo)}
            </div>

            <div class="flex items-center justify-between gap-2 py-1">
              <div>
                <div class="text-xs text-[#635B56]">出發</div>
                <div class="font-hand font-black text-base text-[#262322]">${f.departAirport}</div>
                <div class="text-xs text-[#635B56]">${f.departTerminal}</div>
              </div>
              <div class="text-lg font-bold text-[#C84B31]">➔</div>
              <div class="text-right">
                <div class="text-xs text-[#635B56]">抵達</div>
                <div class="font-hand font-black text-base text-[#262322]">${f.arriveAirport}</div>
                <div class="text-xs text-[#635B56]">${f.arriveTerminal}</div>
              </div>
            </div>

            <div class="ticket-cut pt-2.5 space-y-1 text-xs">
              <div><span class="font-bold text-[#262322]">起飛時間：</span>${f.departDateTime}</div>
              <div><span class="font-bold text-[#262322]">抵達時間：</span>${f.arriveDateTime}</div>
              <p class="text-[#635B56] pt-1 leading-relaxed">${f.note}</p>
            </div>
          </div>
        </article>
      `).join("");
    }

    function renderRouteSummary() {
      const container = document.getElementById("overview-route-summary");
      if (!container) return;

      container.innerHTML = TRIP_DATA.dayPairs.map((pair) => {
        const d1 = TRIP_DATA.days.find((x) => x.day === pair.days[0]);
        const d2 = TRIP_DATA.days.find((x) => x.day === pair.days[1]);
        return `
          <div class="flex items-center justify-between gap-2 bg-[#FAF7F2] border border-[#E2D9CC] rounded-xl px-3 py-2">
            <div>
              <span class="font-bold text-[#1D3557]">${pair.label}</span>
              <span class="text-[#262322] ml-1.5">${d1 ? d1.area : ""} ／ ${d2 ? d2.area : ""}</span>
            </div>
            <button type="button" onclick="openPairAndDay('${pair.id}', ${pair.days[0]})"
              class="text-xs font-bold text-[#C84B31] underline cursor-pointer shrink-0">
              查看行程
            </button>
          </div>
        `;
      }).join("");
    }

    function openPairAndDay(pairId, dayNum) {
      appState.selectedPairId = pairId;
      appState.selectedDay = dayNum;
      saveState();
      switchSection("itinerary");
    }

    // ==================== 二、每日行程頁渲染 ====================
    function renderItinerarySection() {
      renderPairButtons();
      renderStickyDaySummary();
      updateWeatherModeButtons();
      renderTimelineAndTransitions();
      renderDayExpenses();
    }

    function renderPairButtons() {
      const container = document.getElementById("pair-buttons-container");
      if (!container) return;

      container.innerHTML = TRIP_DATA.dayPairs.map((pair) => {
        const active = pair.id === appState.selectedPairId;
        return `
          <button type="button" onclick="selectPair('${pair.id}')"
            class="min-h-[56px] rounded-xl border-2 px-2.5 py-2 text-xs sm:text-sm font-hand font-bold transition-colors cursor-pointer text-center ${
              active
                ? "bg-[#1D3557] text-white border-[#1D3557]"
                : "bg-[#FAF7F2] text-[#262322] border-[#E2D9CC] hover:border-[#C84B31]"
            }">
            ${pair.label}
          </button>
        `;
      }).join("");
    }

    function selectPair(pairId) {
      appState.selectedPairId = pairId;
      const pair = TRIP_DATA.dayPairs.find((p) => p.id === pairId);
      if (pair && !pair.days.includes(appState.selectedDay)) {
        appState.selectedDay = pair.days[0];
      }
      saveState();
      renderItinerarySection();
    }

    function selectDayInPair(dayNum) {
      appState.selectedDay = dayNum;
      saveState();
      renderItinerarySection();
    }

    function renderStickyDaySummary() {
      const container = document.getElementById("sticky-day-summary");
      if (!container) return;

      const pair = TRIP_DATA.dayPairs.find((p) => p.id === appState.selectedPairId) || TRIP_DATA.dayPairs[0];
      const dayObj = TRIP_DATA.days.find((d) => d.day === appState.selectedDay) || TRIP_DATA.days[0];

      const pairToggleHtml = pair.days.map((dNum) => {
        const dItem = TRIP_DATA.days.find((x) => x.day === dNum);
        const isCurrent = dNum === dayObj.day;
        return `
          <button type="button" onclick="selectDayInPair(${dNum})"
            class="px-3 py-1.5 rounded-xl text-xs font-bold border-2 cursor-pointer transition-colors ${
              isCurrent
                ? "bg-[#C84B31] text-white border-[#C84B31]"
                : "bg-[#FAF7F2] text-[#262322] border-[#E2D9CC]"
            }">
            Day ${dNum}（${dItem ? dItem.displayDate : ""}）
          </button>
        `;
      }).join("");

      container.innerHTML = `
        <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-[#E2D9CC]">
          <div class="flex items-center gap-2">
            <span class="font-hand text-base sm:text-lg font-black text-[#C84B31]">
              Day ${dayObj.day} · ${dayObj.displayDate}
            </span>
            <span class="text-xs sm:text-sm font-bold text-[#262322]">${dayObj.area}</span>
          </div>
          <div class="flex items-center gap-1.5">
            ${pairToggleHtml}
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2.5 text-xs">
          <!-- 天氣摘要 -->
          <div class="bg-[#FAF7F2] border border-[#E2D9CC] rounded-xl p-2.5 space-y-1">
            <div class="font-bold text-[#1D3557] flex items-center justify-between">
              <span>${dayObj.weather.icon} 天氣：${dayObj.weather.low}°C – ${dayObj.weather.high}°C（降雨 ${dayObj.weather.rainProb}）</span>
              ${demoBadge(dayObj.weather.isDemo)}
            </div>
            <p class="text-[#635B56] leading-relaxed">穿搭建議：${dayObj.weather.outfit}</p>
          </div>

          <!-- 住宿摘要 -->
          <div class="bg-[#FAF7F2] border border-[#E2D9CC] rounded-xl p-2.5 space-y-1">
            <div class="flex items-start justify-between gap-2">
              <div class="font-bold text-[#262322]">
                🏨 ${dayObj.lodging.name}${demoBadge(dayObj.lodging.isDemo)}
              </div>
              <a href="${googleMapsUrl(dayObj.lodging.mapQuery)}" target="_blank" rel="noopener noreferrer"
                class="shrink-0 bg-[#1D3557] text-white text-[11px] font-bold px-2.5 py-1 rounded-lg">
                地圖
              </a>
            </div>
            <div class="text-[#635B56]">地址：${dayObj.lodging.address}</div>
            <div class="text-[#635B56]">鄰近：${dayObj.lodging.nearestStation}（${dayObj.lodging.walkMinutes}）</div>
          </div>
        </div>
      `;
    }

    function setWeatherMode(mode) {
      appState.weatherMode = mode;
      saveState();
      updateWeatherModeButtons();
      renderTimelineAndTransitions();
    }

    function updateWeatherModeButtons() {
      const sunnyBtn = document.getElementById("mode-sunny-btn");
      const rainyBtn = document.getElementById("mode-rainy-btn");
      if (!sunnyBtn || !rainyBtn) return;

      if (appState.weatherMode === "sunny") {
        sunnyBtn.className = "px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold border-2 cursor-pointer transition-colors bg-[#C84B31] text-white border-[#C84B31]";
        rainyBtn.className = "px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold border-2 cursor-pointer transition-colors bg-[#FFFDF9] text-[#262322] border-[#C7BFB2]";
      } else {
        rainyBtn.className = "px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold border-2 cursor-pointer transition-colors bg-[#1D3557] text-white border-[#1D3557]";
        sunnyBtn.className = "px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold border-2 cursor-pointer transition-colors bg-[#FFFDF9] text-[#262322] border-[#C7BFB2]";
      }
    }

    function renderTimelineAndTransitions() {
      const container = document.getElementById("timeline-cards-container");
      const badge = document.getElementById("day-completion-badge");
      if (!container) return;

      const dayObj = TRIP_DATA.days.find((d) => d.day === appState.selectedDay) || TRIP_DATA.days[0];
      const events = appState.weatherMode === "rainy" ? dayObj.rainyEvents : dayObj.sunnyEvents;

      const doneCount = events.filter((ev) => !!appState.completedEvents[ev.id]).length;
      if (badge) {
        badge.textContent = `完成 ${doneCount} / ${events.length} 項`;
      }

      const typeStyles = {
        spot: {
          cardClass: "bg-[#EBF4FA] border-[#9EC5DF]",
          pillText: "觀光景點",
          pillClass: "bg-[#1D3557] text-white"
        },
        food: {
          cardClass: "bg-[#FDF4DC] border-[#E6C875]",
          pillText: "美食餐廳",
          pillClass: "bg-[#9E2A2B] text-white"
        },
        shopping: {
          cardClass: "bg-[#FBECEF] border-[#E5AEB8]",
          pillText: "購物行程",
          pillClass: "bg-[#C84B31] text-white"
        },
        hub: {
          cardClass: "bg-[#EFECE6] border-[#C7BFB2]",
          pillText: "交通／樞紐",
          pillClass: "bg-[#262322] text-white"
        }
      };

      const htmlParts = [];

      events.forEach((ev, idx) => {
        const st = typeStyles[ev.type] || typeStyles.hub;
        const isDone = !!appState.completedEvents[ev.id];
        const staggerDelay = Math.min(idx * 55, 330);

        let extraMetaHtml = "";
        if (ev.type === "spot") {
          extraMetaHtml = `
            <div class="text-xs text-[#262322] mt-1.5">
              <span class="font-bold">預計停留時間：</span>${ev.stayDuration || "約 1 小時"}
            </div>
          `;
        } else if (ev.type === "food") {
          extraMetaHtml = `
            <div class="text-xs text-[#262322] mt-1.5 space-y-0.5 bg-[#FFFDF9]/80 border border-[#E6C875] rounded-xl p-2.5">
              <div><span class="font-bold">料理類型：</span>${ev.cuisine || "日式料理"}</div>
              <div><span class="font-bold">招牌菜色：</span>${ev.signature || "店內招牌"}</div>
              <div><span class="font-bold">預算參考：</span>${ev.budget || "依現場菜單"}</div>
              <div><span class="font-bold">訂位建議：</span>${ev.bookingTip || "建議留意營業時間"}</div>
            </div>
          `;
        } else if (ev.type === "shopping") {
          extraMetaHtml = `
            <div class="text-xs text-[#262322] mt-1.5 space-y-0.5 bg-[#FFFDF9]/85 border border-[#E5AEB8] rounded-xl p-2.5">
              <div><span class="font-bold">推薦商品／櫃位：</span>${ev.items || "精選商品"}</div>
              <div><span class="font-bold">營業時間：</span>${ev.hours || "依店鋪公告"}</div>
              <div><span class="font-bold">退稅資訊：</span>${ev.taxFree || "依店鋪免稅規範"}</div>
            </div>
          `;
        } else if (ev.type === "hub") {
          extraMetaHtml = `
            <div class="text-xs text-[#262322] mt-1.5">
              <span class="font-bold">移動／停留：</span>${ev.stayDuration || "依班次時間"}
            </div>
          `;
        }

        htmlParts.push(`
          <article style="animation-delay: ${staggerDelay}ms;"
            class="card-animate border-2 rounded-2xl p-4 ${st.cardClass} ${isDone ? "opacity-75" : ""}">
            <div class="flex items-start justify-between gap-2">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full ${st.pillClass}">${st.pillText}</span>
                <span class="text-xs font-bold text-[#262322] bg-[#FFFDF9] border border-[#C7BFB2] px-2.5 py-0.5 rounded-full">
                  ${ev.time}
                </span>
                ${ev.mustGo ? `<span class="text-xs font-black bg-[#C84B31] text-white px-2.5 py-0.5 rounded-full">必去</span>` : ""}
                ${demoBadge(ev.isDemo)}
              </div>

              <label class="inline-flex items-center gap-1.5 text-xs font-bold cursor-pointer select-none bg-[#FFFDF9] border border-[#C7BFB2] px-2.5 py-1 rounded-xl shrink-0">
                <input type="checkbox" ${isDone ? "checked" : ""} onchange="toggleEventDone('${ev.id}')"
                  class="w-4 h-4 accent-[#C84B31] cursor-pointer" />
                <span>${isDone ? "已完成" : "標記完成"}</span>
              </label>
            </div>

            <h3 class="font-hand text-base sm:text-lg font-black text-[#262322] mt-2 ${isDone ? "line-through" : ""}">
              ${ev.title}
            </h3>

            ${extraMetaHtml}

            <p class="text-xs sm:text-sm text-[#262322] mt-2 leading-relaxed">
              ${ev.note}
            </p>

            ${ev.mapQuery ? `
              <div class="mt-3 flex justify-end">
                <a href="${googleMapsUrl(ev.mapQuery)}" target="_blank" rel="noopener noreferrer"
                  class="inline-flex items-center gap-1 bg-[#FFFDF9] hover:bg-[#1D3557] hover:text-white text-[#1D3557] border border-[#1D3557] text-xs font-bold px-3 py-1.5 rounded-xl transition-colors">
                  <span>📍 查看地圖位置</span>
                </a>
              </div>
            ` : ""}
          </article>
        `);

        // 相鄰行程之間的交通指引卡（僅晴天主行程顯示或依 afterIndex 對應）
        if (appState.weatherMode === "sunny" && Array.isArray(dayObj.transitions)) {
          const trans = dayObj.transitions.find((t) => t.afterIndex === idx);
          if (trans) {
            htmlParts.push(`
              <div class="mx-2 sm:mx-5 bg-[#FFFDF9] border-l-4 border-[#1D3557] border-y border-r border-[#E2D9CC] rounded-r-xl px-3.5 py-2.5 text-xs text-[#262322]">
                <div class="flex flex-wrap items-center justify-between gap-1 font-bold text-[#1D3557]">
                  <span>🚉 交通指引：${trans.mode}（${trans.direction}）</span>
                  <span>約 ${trans.duration}${demoBadge(trans.isDemo)}</span>
                </div>
                <div class="text-[#635B56] mt-0.5">
                  起訖：${trans.from} → ${trans.to}
                </div>
                ${trans.walkInfo ? `<div class="text-[#635B56] mt-0.5">步行／轉乘：${trans.walkInfo}</div>` : ""}
              </div>
            `);
          }
        }
      });

      container.innerHTML = htmlParts.join("");
    }

    function toggleEventDone(eventId) {
      appState.completedEvents[eventId] = !appState.completedEvents[eventId];
      saveState();
      renderTimelineAndTransitions();
    }

    function addDayExpense(e) {
      e.preventDefault();
      const labelInput = document.getElementById("day-exp-label");
      const jpyInput = document.getElementById("day-exp-jpy");
      const label = (labelInput?.value || "").trim();
      const jpy = parseInt(jpyInput?.value || "0", 10);
      if (!label || isNaN(jpy) || jpy <= 0) return;

      const dKey = String(appState.selectedDay);
      if (!Array.isArray(appState.dayExpenses[dKey])) {
        appState.dayExpenses[dKey] = [];
      }
      appState.dayExpenses[dKey].push({
        id: "exp-" + Date.now(),
        label,
        jpy
      });

      if (labelInput) labelInput.value = "";
      if (jpyInput) jpyInput.value = "";
      saveState();
      renderDayExpenses();
      showToast(`已新增當日花費 ¥${jpy.toLocaleString()}`);
    }

    function deleteDayExpense(expId) {
      const dKey = String(appState.selectedDay);
      const list = appState.dayExpenses[dKey] || [];
      appState.dayExpenses[dKey] = list.filter((x) => x.id !== expId);
      saveState();
      renderDayExpenses();
    }

    function renderDayExpenses() {
      const dKey = String(appState.selectedDay);
      const list = appState.dayExpenses[dKey] || [];
      const totalJpy = list.reduce((acc, item) => acc + Number(item.jpy || 0), 0);

      const jpyEl = document.getElementById("day-expense-jpy");
      const hkdEl = document.getElementById("day-expense-hkd");
      const listContainer = document.getElementById("day-expense-list");

      if (jpyEl) jpyEl.textContent = totalJpy.toLocaleString();
      if (hkdEl) hkdEl.textContent = formatHkd(totalJpy);

      if (!listContainer) return;
      if (list.length === 0) {
        listContainer.innerHTML = `<div class="text-xs text-[#635B56] py-1">尚無當日花費紀錄，可於上方輸入日圓金額。</div>`;
        return;
      }

      listContainer.innerHTML = list.map((item) => `
        <div class="flex items-center justify-between gap-2 bg-[#FAF7F2] border border-[#E2D9CC] rounded-xl px-3 py-2 text-xs sm:text-sm">
          <span class="font-medium text-[#262322]">${item.label}</span>
          <div class="flex items-center gap-3 shrink-0">
            <span class="font-bold text-[#9E2A2B]">¥${Number(item.jpy).toLocaleString()}（HK$${formatHkd(item.jpy)}）</span>
            <button type="button" onclick="deleteDayExpense('${item.id}')"
              class="text-xs font-bold text-[#635B56] hover:text-[#9E2A2B] cursor-pointer">
              移除
            </button>
          </div>
        </div>
      `).join("");
    }

    // ==================== 三、行前清單頁渲染 ====================
    function renderChecklistSection() {
      const todoItems = appState.checklist.todo || [];
      const packingItems = appState.checklist.packing || [];

      const todoDone = todoItems.filter((i) => i.done).length;
      const packingDone = packingItems.filter((i) => i.done).length;

      const totalCount = todoItems.length + packingItems.length;
      const totalDone = todoDone + packingDone;
      const pct = totalCount === 0 ? 0 : Math.round((totalDone / totalCount) * 100);

      const summaryEl = document.getElementById("checklist-summary-text");
      const barEl = document.getElementById("checklist-progress-bar");
      const todoBadge = document.getElementById("todo-count-badge");
      const packBadge = document.getElementById("packing-count-badge");

      if (summaryEl) summaryEl.textContent = `已完成 ${totalDone} / ${totalCount} 項（${pct}%）`;
      if (barEl) barEl.style.width = `${pct}%`;
      if (todoBadge) todoBadge.textContent = `${todoDone} / ${todoItems.length}`;
      if (packBadge) packBadge.textContent = `${packingDone} / ${packingItems.length}`;

      renderSingleChecklistGroup("todo", todoItems, document.getElementById("todo-list-container"));
      renderSingleChecklistGroup("packing", packingItems, document.getElementById("packing-list-container"));
    }

    function renderSingleChecklistGroup(category, items, container) {
      if (!container) return;
      if (items.length === 0) {
        container.innerHTML = `<div class="text-xs text-[#635B56] py-2">目前沒有項目，請在上方新增。</div>`;
        return;
      }

      container.innerHTML = items.map((item) => `
        <div class="flex items-center justify-between gap-2 bg-[#FAF7F2] border border-[#E2D9CC] rounded-xl px-3 py-2.5 ${item.done ? "opacity-70" : ""}">
          <label class="flex items-start gap-2.5 cursor-pointer flex-1 text-xs sm:text-sm">
            <input type="checkbox" ${item.done ? "checked" : ""} onchange="toggleChecklistItem('${category}', '${item.id}')"
              class="mt-0.5 w-4 h-4 accent-[#1D3557] cursor-pointer shrink-0" />
            <span class="${item.done ? "line-through text-[#635B56]" : "text-[#262322] font-medium"}">
              ${item.text}${demoBadge(item.isDemo)}
            </span>
          </label>
          <button type="button" onclick="deleteChecklistItem('${category}', '${item.id}')"
            class="text-xs font-bold text-[#635B56] hover:text-[#9E2A2B] px-2 py-1 cursor-pointer shrink-0">
            刪除
          </button>
        </div>
      `).join("");
    }

    function addChecklistItem(e, category) {
      e.preventDefault();
      const inputId = category === "todo" ? "new-todo-input" : "new-packing-input";
      const inputEl = document.getElementById(inputId);
      const text = (inputEl?.value || "").trim();
      if (!text) return;

      appState.checklist[category].push({
        id: `${category}-${Date.now()}`,
        text,
        done: false,
        isDemo: false
      });

      if (inputEl) inputEl.value = "";
      saveState();
      renderChecklistSection();
      showToast("已新增清單項目");
    }

    function toggleChecklistItem(category, id) {
      const target = (appState.checklist[category] || []).find((i) => i.id === id);
      if (target) {
        target.done = !target.done;
        saveState();
        renderChecklistSection();
      }
    }

    function deleteChecklistItem(category, id) {
      appState.checklist[category] = (appState.checklist[category] || []).filter((i) => i.id !== id);
      saveState();
      renderChecklistSection();
    }

    // ==================== 四、住宿速查頁渲染（四大卡片） ====================
    function renderLodgingSection() {
      renderLodgingListCard();
      renderSouvenirGuideCard();
      renderEmergencyInfoCard();
      renderTotalBudgetCard();
    }

    function renderLodgingListCard() {
      const container = document.getElementById("lodging-cards-container");
      if (!container) return;

      // 彙整 12 天住宿（去重保留各段住宿）
      const seenIds = new Set();
      const uniqueLodgings = [];
      TRIP_DATA.days.forEach((d) => {
        const l = d.lodging;
        if (!l || seenIds.has(l.id)) return;
        seenIds.add(l.id);
        uniqueLodgings.push({ ...l, dayHint: `Day ${d.day}（${d.displayDate}）` });
      });

      container.innerHTML = uniqueLodgings.map((h) => `
        <article class="bg-[#FAF7F2] border border-[#E2D9CC] rounded-2xl p-3.5 space-y-1.5 text-xs sm:text-sm">
          <div class="flex items-start justify-between gap-2">
            <div>
              <span class="text-xs font-bold bg-[#EFECE6] text-[#262322] px-2 py-0.5 rounded-full">${h.dayHint}</span>
              <h3 class="font-hand text-base font-black text-[#262322] mt-1">
                ${h.name}${demoBadge(h.isDemo)}
              </h3>
              <div class="text-xs text-[#635B56]">${h.areaTag}</div>
            </div>
            <a href="${googleMapsUrl(h.mapQuery)}" target="_blank" rel="noopener noreferrer"
              class="shrink-0 bg-[#1D3557] text-white text-xs font-bold px-3 py-1.5 rounded-xl">
              Google 地圖
            </a>
          </div>
          <div class="text-xs text-[#262322] pt-1"><span class="font-bold">地址：</span>${h.address}</div>
          <div class="text-xs text-[#262322]"><span class="font-bold">最近車站／步行：</span>${h.nearestStation}（${h.walkMinutes}）</div>
          <div class="text-xs text-[#262322]"><span class="font-bold">入住／退房：</span>${h.checkIn} ／ ${h.checkOut}</div>
          <div class="text-xs text-[#635B56]"><span class="font-bold">訂房編號：</span>${h.bookingRef}</div>
        </article>
      `).join("");
    }

    function renderSouvenirGuideCard() {
      const container = document.getElementById("souvenir-guide-container");
      if (!container) return;

      container.innerHTML = TRIP_DATA.souvenirGuides.map((g) => `
        <div class="bg-[#FFFDF9] border border-[#E5AEB8] rounded-xl p-3 space-y-1">
          <div class="font-hand font-bold text-sm text-[#9E2A2B]">
            ${g.region}${demoBadge(g.isDemo)}
          </div>
          <div class="text-xs text-[#262322]"><span class="font-bold">伴手禮與重點店鋪：</span>${g.items}</div>
          <div class="text-xs text-[#635B56]"><span class="font-bold">退稅提醒：</span>${g.taxTip}</div>
        </div>
      `).join("");
    }

    function renderEmergencyInfoCard() {
      const container = document.getElementById("emergency-info-container");
      if (!container) return;

      const resHtml = TRIP_DATA.emergencyInfo.reservations.map((r) => `
        <div class="flex flex-wrap items-center justify-between gap-2 bg-[#FAF7F2] border border-[#E2D9CC] rounded-xl px-3 py-2 text-xs">
          <span class="font-bold text-[#262322]">${r.name}${demoBadge(r.isDemo)}</span>
          <span class="font-mono font-bold text-[#C84B31] bg-[#FFFDF9] border border-[#E2D9CC] px-2.5 py-0.5 rounded-lg">
            ${r.code}
          </span>
        </div>
      `).join("");

      const hotlineHtml = TRIP_DATA.emergencyInfo.hotlines.map((h) => `
        <div class="flex items-center justify-between bg-[#FAF7F2] border border-[#E2D9CC] rounded-xl px-3 py-2 text-xs">
          <span class="font-bold text-[#262322]">${h.label}</span>
          <a href="tel:${h.number.replace(/[^0-9]/g, "")}" class="font-black text-[#1D3557] underline">
            ${h.number}
          </a>
        </div>
      `).join("");

      container.innerHTML = `
        <div class="space-y-1.5">
          <div class="font-bold text-xs text-[#262322]">🎫 預約與票券編號速查</div>
          ${resHtml}
        </div>

        <div class="bg-[#EFECE6] border border-[#C7BFB2] rounded-xl p-3 text-xs text-[#262322]">
          <span class="font-bold">🛡️ 保險資料提醒：</span>${TRIP_DATA.emergencyInfo.insuranceNote}
        </div>

        <div class="space-y-1.5">
          <div class="font-bold text-xs text-[#9E2A2B]">🚨 日本緊急聯絡電話</div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
            ${hotlineHtml}
          </div>
        </div>
      `;
    }

    function renderTotalBudgetCard() {
      const container = document.getElementById("total-budget-container");
      if (!container) return;

      // 加總各日記帳金額
      let loggedTotalJpy = 0;
      const dayBreakdownHtml = TRIP_DATA.days.map((d) => {
        const list = appState.dayExpenses[String(d.day)] || [];
        const sum = list.reduce((a, b) => a + Number(b.jpy || 0), 0);
        loggedTotalJpy += sum;
        return `
          <div class="flex items-center justify-between text-xs py-1 border-b border-[#E6C875]/60 last:border-b-0">
            <span class="font-bold text-[#262322]">Day ${d.day}（${d.displayDate}）· ${d.area}</span>
            <span class="font-bold text-[#9E2A2B]">¥${sum.toLocaleString()}（HK$${formatHkd(sum)}）</span>
          </div>
        `;
      }).join("");

      const refBase = TRIP_DATA.budgetReference.baseEstimatedJpy;
      const combinedEstimateJpy = refBase + loggedTotalJpy;

      container.innerHTML = `
        <div class="bg-[#FFFDF9] border border-[#E6C875] rounded-xl p-3.5 space-y-2">
          <div class="flex items-center justify-between">
            <span class="font-bold text-xs sm:text-sm text-[#262322]">每日記帳累計（已輸入明細）</span>
            <span class="font-hand text-base sm:text-lg font-black text-[#C84B31]">
              ¥${loggedTotalJpy.toLocaleString()}（約 HK$${formatHkd(loggedTotalJpy)}）
            </span>
          </div>

          <div class="flex items-center justify-between text-xs text-[#635B56] pt-1 border-t border-dashed border-[#E6C875]">
            <span>試算表已知單筆交通／門票基準 [示範資料彙整]</span>
            <span>¥${refBase.toLocaleString()}（約 HK$${formatHkd(refBase)}）</span>
          </div>

          <div class="flex items-center justify-between text-sm font-black text-[#1D3557] pt-1 border-t border-[#E6C875]">
            <span>12 天預估總支出（基準＋記帳）</span>
            <span>¥${combinedEstimateJpy.toLocaleString()}（約 HK$${formatHkd(combinedEstimateJpy)}）</span>
          </div>
        </div>

        <div class="bg-[#FFFDF9] border border-[#E6C875] rounded-xl p-3 space-y-1.5 text-xs">
          <div class="font-bold text-[#1D3557]">🚄 JR Pass 划算度對照參考</div>
          <div>高山・北陸地區周遊券 5日：¥${TRIP_DATA.budgetReference.jpyPass5Days.toLocaleString()}（約 HK$${formatHkd(TRIP_DATA.budgetReference.jpyPass5Days)}）</div>
          <div class="text-[#635B56]">${TRIP_DATA.budgetReference.jpyPass7DaysNote}</div>
        </div>

        <div class="bg-[#FFFDF9] border border-[#E6C875] rounded-xl p-3">
          <div class="font-bold text-xs text-[#262322] mb-1">各日花費明細統計</div>
          ${dayBreakdownHtml}
        </div>
      `;
    }

    // ==================== 初始化啟動 ====================
    document.addEventListener("DOMContentLoaded", () => {
      loadState();
      renderOverviewSection();
      switchSection(appState.activeSection || "overview");
    });
  </script>
</body>
</html>
