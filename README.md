<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>光遇通用 3×5 方格譜轉換器（支援上傳照片）</title>
  <style id="dynamic-styles">
    :root {
      --bg-app: #f4f6f9;
      --bg-card: #ffffff;
      --border-ui: #d9e0e8;
      --text-main: #1c2833;
      --text-muted: #5d6d7e;
      --accent: #1c3b47;
      --grid-line: #2c3e50;
      --c1: #111111; /* 黑 = 1 */
      --c2: #d32f2f; /* 紅 = 2 */
      --c3: #1976d2; /* 藍 = 3 */
      --c4: #7b1fa2; /* 紫 = 4 */
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: "Microsoft JhengHei", "PingFang TC", system-ui, -apple-system, sans-serif;
      background: var(--bg-app);
      color: var(--text-main);
    }

    header.topbar {
      background: var(--accent);
      color: #fff;
      padding: 12px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    header.topbar h1 {
      margin: 0;
      font-size: 18px;
      font-weight: 700;
    }

    .toolbar-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    button, input[type="text"], input[type="email"], input[type="password"] {
      font-family: inherit;
      font-size: 14px;
      border-radius: 6px;
      border: 1px solid var(--border-ui);
      padding: 7px 12px;
    }

    button {
      cursor: pointer;
      background: #ffffff;
      color: var(--text-main);
      font-weight: 600;
      transition: background 0.15s ease;
    }

    button:hover {
      background: #eef2f6;
    }

    button.primary {
      background: #2e86de;
      border-color: #2e86de;
      color: #fff;
    }

    button.primary:hover {
      background: #1f6fc2;
    }

    button.pdf-btn {
      background: #1e8449;
      border-color: #196f3d;
      color: #fff;
    }

    button.pdf-btn:hover {
      background: #166638;
    }

    button.dev-btn {
      background: #f39c12;
      border-color: #e67e22;
      color: #fff;
    }

    button.dev-btn:hover {
      background: #d68910;
    }

    .workspace {
      max-width: 1400px;
      margin: 18px auto;
      padding: 0 16px 36px;
      display: grid;
      grid-template-columns: 440px 1fr;
      gap: 18px;
      align-items: start;
    }

    @media (max-width: 1024px) {
      .workspace {
        grid-template-columns: 1fr;
      }
    }

    .panel {
      background: var(--bg-card);
      border: 1px solid var(--border-ui);
      border-radius: 10px;
      padding: 16px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
    }

    .panel h2 {
      margin: 0 0 12px;
      font-size: 16px;
      border-bottom: 1px solid var(--border-ui);
      padding-bottom: 8px;
    }

    .field-row {
      margin-bottom: 12px;
    }

    .field-row label {
      display: block;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 5px;
      color: var(--text-muted);
    }

    .field-row input[type="text"] {
      width: 100%;
    }

    .photo-list {
      margin-top: 8px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 220px;
      overflow-y: auto;
    }

    .photo-item {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #f8fafc;
      border: 1px solid var(--border-ui);
      border-radius: 6px;
      padding: 6px 8px;
      font-size: 12.5px;
    }

    .photo-thumb {
      width: 46px;
      height: 46px;
      object-fit: cover;
      border-radius: 4px;
      border: 1px solid var(--border-ui);
      flex-shrink: 0;
    }

    .photo-idx {
      background: var(--accent);
      color: #fff;
      border-radius: 4px;
      padding: 2px 6px;
      font-size: 11.5px;
      font-weight: 700;
      flex-shrink: 0;
    }

    .photo-name {
      flex: 1;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .photo-actions {
      display: flex;
      gap: 4px;
      flex-shrink: 0;
    }

    .photo-actions button {
      padding: 3px 7px;
      font-size: 11.5px;
    }

    .status-note {
      font-size: 12px;
      color: var(--text-muted);
      margin-top: 6px;
    }

    textarea.score-input {
      width: 100%;
      min-height: 170px;
      resize: vertical;
      font-family: Consolas, "Courier New", monospace;
      font-size: 13px;
      line-height: 1.5;
      padding: 10px;
      border: 1px solid var(--border-ui);
      border-radius: 6px;
    }

    .keypad-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 6px;
      margin-top: 8px;
    }

    .key-btn {
      padding: 8px 4px;
      font-size: 13px;
      font-weight: 700;
      text-align: center;
    }

    .legend-bar {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      font-size: 13px;
      margin-top: 8px;
      padding: 8px 10px;
      background: #f8fafc;
      border-radius: 6px;
    }

    .legend-item {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      font-weight: 600;
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      display: inline-block;
    }

    .dot.c1 { background: var(--c1); }
    .dot.c2 { background: var(--c2); }
    .dot.c3 { background: var(--c3); }
    .dot.c4 { background: var(--c4); }

    .preview-container {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 24px;
    }

    .sheet-page {
      width: 794px;
      min-height: 1123px;
      background: #ffffff;
      border: 1px solid #cfd8dc;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
      padding: 28px 34px 36px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .song-title-header {
      text-align: center;
      font-size: 24px;
      font-weight: 700;
      letter-spacing: 2px;
      color: var(--accent);
      margin-bottom: 12px;
      min-height: 32px;
    }

    .grid-6x6 {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      grid-template-rows: repeat(6, 1fr);
      gap: 12px;
      flex: 1;
    }

    .measure-box {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      grid-template-rows: repeat(3, 1fr);
      border: 1px solid var(--grid-line);
      background: #fff;
    }

    .cell-3x5 {
      border-right: 0.75px solid var(--grid-line);
      border-bottom: 0.75px solid var(--grid-line);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 12px;
      font-weight: 700;
      line-height: 1;
      user-select: none;
    }

    .cell-3x5:nth-child(5n) {
      border-right: none;
    }

    .cell-3x5:nth-last-child(-n+5) {
      border-bottom: none;
    }

    .cell-3x5.step-1 { color: var(--c1); }
    .cell-3x5.step-2 { color: var(--c2); }
    .cell-3x5.step-3 { color: var(--c3); }
    .cell-3x5.step-4 { color: var(--c4); }

    .page-footer {
      text-align: center;
      font-size: 13px;
      color: #555;
      margin-top: 12px;
      padding-top: 6px;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 999;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      background: #fff;
      border-radius: 10px;
      width: 100%;
      max-width: 900px;
      max-height: 90vh;
      overflow-y: auto;
      padding: 20px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.25);
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
      border-bottom: 1px solid var(--border-ui);
      padding-bottom: 10px;
    }

    .modal-header h3 {
      margin: 0;
      font-size: 17px;
    }

    .code-editor {
      width: 100%;
      min-height: 400px;
      font-family: Consolas, "Courier New", monospace;
      font-size: 12.5px;
      line-height: 1.45;
      padding: 12px;
      border: 1px solid var(--border-ui);
      border-radius: 6px;
      background: #0f172a;
      color: #e2e8f0;
    }

    @media print {
      body {
        background: #fff;
      }
      header.topbar, .input-panel, .modal-backdrop {
        display: none !important;
      }
      .workspace {
        display: block;
        max-width: none;
        margin: 0;
        padding: 0;
      }
      .preview-container {
        gap: 0;
      }
      .sheet-page {
        width: 100%;
        min-height: 100vh;
        border: none;
        box-shadow: none;
        page-break-after: always;
        break-after: page;
      }
      .sheet-page:last-child {
        page-break-after: auto;
        break-after: auto;
      }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <h1>光遇通用 3×5 方格譜轉換器（6×6 自動分頁）</h1>
    <div class="toolbar-group">
      <button class="primary" onclick="renderAll()">更新預覽</button>
      <button class="pdf-btn" onclick="exportPagesAsPdf()">輸出 PDF 檔</button>
      <button onclick="window.print()">列印頁面</button>
      <button class="dev-btn" onclick="openDevModal()">開發者登入 / 修改程式碼</button>
    </div>
  </header>

  <main class="workspace">
    <section class="panel input-panel">
      <h2>照片上傳與通用數字譜輸入</h2>

      <div class="field-row">
        <label for="songTitleInput">歌名（僅顯示於第 1 頁正上方）</label>
        <input id="songTitleInput" type="text" value="" placeholder="輸入歌名（可留白）" oninput="renderAll()" />
      </div>

      <div class="field-row">
        <label>上傳樂譜／數字譜照片（可一次選多張，依排列順序處理）</label>
        <div class="toolbar-group">
          <input id="photoUploadInput" type="file" accept="image/*" multiple onchange="handlePhotoUpload(event)" />
          <button onclick="extractNotesFromUploadedPhotos()">將照片轉成數字譜</button>
          <button onclick="clearUploadedPhotos()">清空照片</button>
        </div>
        <div id="photoListContainer" class="photo-list"></div>
        <div id="photoStatusNote" class="status-note">尚未上傳照片</div>
      </div>

      <div class="field-row">
        <label for="scoreTextInput">
          數字譜內容（可貼上、編輯或由照片轉換；同格未占用依序填 1→2→3→4，若被占用或滿 4 換下一個 3×5 方格）
        </label>
        <textarea id="scoreTextInput" class="score-input" placeholder="在這裡貼上或編輯任何數字譜，例如：1 2 3 5 6 5 3 2..." oninput="renderAll()"></textarea>
      </div>

      <div class="field-row">
        <div class="toolbar-group">
          <button onclick="clearScore()">清空譜面</button>
        </div>
      </div>

      <div class="field-row">
        <label>15 鍵快速點選插入</label>
        <div class="keypad-grid" id="keypadContainer"></div>
      </div>

      <div class="legend-bar">
        <span class="legend-item"><span class="dot c1"></span>黑 = 1</span>
        <span class="legend-item"><span class="dot c2"></span>紅 = 2</span>
        <span class="legend-item"><span class="dot c3"></span>藍 = 3</span>
        <span class="legend-item"><span class="dot c4"></span>紫 = 4</span>
      </div>
    </section>

    <section class="preview-container" id="previewContainer"></section>
  </main>

  <div class="modal-backdrop" id="devModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3 id="devModalTitle">開發者權限登入</h3>
        <button onclick="closeDevModal()">關閉</button>
      </div>

      <div id="devLoginForm">
        <div class="field-row">
          <label for="devEmail">帳號</label>
          <input id="devEmail" type="email" style="width: 100%;" placeholder="請輸入開發者帳號" />
        </div>
        <div class="field-row">
          <label for="devPassword">密碼</label>
          <input id="devPassword" type="password" style="width: 100%;" placeholder="請輸入開發者密碼" />
        </div>
        <button class="primary" onclick="verifyDevLogin()">登入驗證</button>
        <p id="devLoginError" style="color: #c0392b; font-size: 13px; margin-top: 8px;"></p>
      </div>

      <div id="devCodePanel" style="display: none;">
        <div class="field-row">
          <label for="codeEditorArea">完整網頁程式碼編輯器（包含 HTML、CSS、JavaScript，套用後即時更新）</label>
          <textarea id="codeEditorArea" class="code-editor"></textarea>
        </div>
        <div class="toolbar-group">
          <button class="primary" onclick="applyFullHtmlCode()">套用整份程式碼並重新渲染</button>
          <button onclick="downloadFullHtml()">下載完整 .html 檔</button>
        </div>
        <p id="devStatusMsg" style="color: #1e8449; font-size: 13px; margin-top: 8px;"></p>
      </div>
    </div>
  </div>

  <script id="core-logic">
    // 15 鍵座標對應 (row 0~2, col 0~4)
    const KEY_COORD_MAP = {
      "1": [0, 0], "2": [0, 1], "3": [0, 2], "4": [0, 3], "5": [0, 4],
      "6": [1, 0], "7": [1, 1], "i": [1, 2], "1.": [1, 2], "2.": [1, 3], "3.": [1, 4],
      "4.": [2, 0], "5.": [2, 1], "6.": [2, 2], "7.": [2, 3], "i.": [2, 4], "1..": [2, 4]
    };

    const KEY_LABELS = [
      "1", "2", "3", "4", "5",
      "6", "7", "i", "2.", "3.",
      "4.", "5.", "6.", "7.", "i."
    ];

    const STEP_HEX = {
      1: "#111111", // 黑 = 1
      2: "#d32f2f", // 紅 = 2
      3: "#1976d2", // 藍 = 3
      4: "#7b1fa2"  // 紫 = 4
    };

    const MAX_STEP = 4;
    let isDevAuthenticated = false;
    let uploadedPhotos = []; // { name, previewUrl, file }

    const DEV_AUTH = {
      account: "hong716.bo@gmail.com",
      pass: "AsA98716"
    };

    function tokenizeUniversalScore(rawText) {
      const normalized = rawText
        .replace(/̇/g, ".")
        .replace(/'/g, ".")
        .replace(/I/g, "i")
        .replace(/\|+/g, " ")
        .replace(/\(\d+\)/g, " ");

      const roughTokens = normalized.split(/[\s,\/]+/).filter(Boolean);
      const expandedTokens = [];

      for (const item of roughTokens) {
        const cleaned = item.replace(/^\(|\)$/g, "");
        if (!cleaned) continue;

        if (cleaned.includes("+")) {
          expandedTokens.push(cleaned);
          continue;
        }

        if (KEY_COORD_MAP[cleaned]) {
          expandedTokens.push(cleaned);
          continue;
        }

        const matchedNotes = cleaned.match(/(?:[1-7iI]\.{0,2})/g);
        if (matchedNotes && matchedNotes.length > 0) {
          for (const mn of matchedNotes) {
            expandedTokens.push(mn.replace(/I/g, "i"));
          }
        }
      }

      return expandedTokens;
    }

    /**
     * 通用轉換核心：
     * - 每個 3x5 小格最多只放一個數字（1=黑, 2=紅, 3=藍, 4=紫）。
     * - 依序將音符（或同拍和弦）放入目前 3x5 方格：
     *   未占用格位且順序 <= 4 則填入目前 step（1→2→3→4），step + 1；
     *   若對應格位已被占用或順序已超過 4，則換到下一個 3x5 方格從 step = 1（黑）重新放入。
     */
    function parseScoreToGrids(rawText) {
      const tokens = tokenizeUniversalScore(rawText);
      const grids = [];
      let currentGrid = new Map();
      let currentStep = 1;

      for (const token of tokens) {
        const noteParts = token.split("+").map((s) => s.trim()).filter(Boolean);
        const coords = [];
        const seenInToken = new Set();

        for (const n of noteParts) {
          const coord = KEY_COORD_MAP[n];
          if (!coord) continue;
          const key = `${coord[0]},${coord[1]}`;
          if (!seenInToken.has(key)) {
            seenInToken.add(key);
            coords.push(key);
          }
        }

        if (coords.length === 0) continue;

        const isOccupied = coords.some((cellKey) => currentGrid.has(cellKey));

        if (isOccupied || currentStep > MAX_STEP) {
          if (currentGrid.size > 0) {
            grids.push(currentGrid);
          }
          currentGrid = new Map();
          currentStep = 1;
        }

        for (const cellKey of coords) {
          currentGrid.set(cellKey, { step: currentStep });
        }
        currentStep += 1;
      }

      if (currentGrid.size > 0) {
        grids.push(currentGrid);
      }

      return grids;
    }

    function createMeasureElement(gridMap) {
      const box = document.createElement("div");
      box.className = "measure-box";

      for (let r = 0; r < 3; r++) {
        for (let c = 0; c < 5; c++) {
          const cell = document.createElement("div");
          cell.className = "cell-3x5";
          const entry = gridMap.get(`${r},${c}`);
          if (entry) {
            cell.classList.add(`step-${entry.step}`);
            cell.textContent = String(entry.step);
          }
          box.appendChild(cell);
        }
      }

      return box;
    }

    function renderAll() {
      const container = document.getElementById("previewContainer");
      const title = document.getElementById("songTitleInput").value.trim();
      const rawText = document.getElementById("scoreTextInput").value;
      const grids = parseScoreToGrids(rawText);

      const perPage = 36; // 6 x 6
      const totalPages = Math.max(1, Math.ceil(grids.length / perPage));

      container.innerHTML = "";

      for (let pageIdx = 0; pageIdx < totalPages; pageIdx++) {
        const pageEl = document.createElement("section");
        pageEl.className = "sheet-page";

        const titleEl = document.createElement("div");
        titleEl.className = "song-title-header";
        titleEl.textContent = pageIdx === 0 ? title : "";
        pageEl.appendChild(titleEl);

        const gridEl = document.createElement("div");
        gridEl.className = "grid-6x6";

        const start = pageIdx * perPage;
        const pageItems = grids.slice(start, start + perPage);

        for (let i = 0; i < perPage; i++) {
          if (i < pageItems.length) {
            gridEl.appendChild(createMeasureElement(pageItems[i]));
          } else {
            gridEl.appendChild(createMeasureElement(new Map()));
          }
        }

        pageEl.appendChild(gridEl);

        const footerEl = document.createElement("div");
        footerEl.className = "page-footer";
        footerEl.textContent = `- ${pageIdx + 1} / ${totalPages} -`;
        pageEl.appendChild(footerEl);

        container.appendChild(pageEl);
      }
    }

    function handlePhotoUpload(event) {
      const files = Array.from(event.target.files || []);
      if (!files.length) return;

      for (const file of files) {
        const previewUrl = URL.createObjectURL(file);
        uploadedPhotos.push({ name: file.name, previewUrl, file });
      }

      renderPhotoList();
      updatePhotoStatus(`已載入 ${uploadedPhotos.length} 張照片，可調整順序或按「將照片轉成數字譜」。`);
      event.target.value = "";
    }

    function movePhoto(index, delta) {
      const target = index + delta;
      if (target < 0 || target >= uploadedPhotos.length) return;
      const temp = uploadedPhotos[index];
      uploadedPhotos[index] = uploadedPhotos[target];
      uploadedPhotos[target] = temp;
      renderPhotoList();
    }

    function removePhoto(index) {
      const removed = uploadedPhotos.splice(index, 1)[0];
      if (removed && removed.previewUrl) {
        URL.revokeObjectURL(removed.previewUrl);
      }
      renderPhotoList();
      updatePhotoStatus(
        uploadedPhotos.length
          ? `目前共有 ${uploadedPhotos.length} 張照片`
          : "尚未上傳照片"
      );
    }

    function clearUploadedPhotos() {
      for (const item of uploadedPhotos) {
        if (item.previewUrl) URL.revokeObjectURL(item.previewUrl);
      }
      uploadedPhotos = [];
      renderPhotoList();
      updatePhotoStatus("已清空上傳的照片");
    }

    function updatePhotoStatus(msg) {
      const el = document.getElementById("photoStatusNote");
      if (el) el.textContent = msg;
    }

    function renderPhotoList() {
      const listEl = document.getElementById("photoListContainer");
      listEl.innerHTML = "";

      uploadedPhotos.forEach((item, idx) => {
        const row = document.createElement("div");
        row.className = "photo-item";
        row.innerHTML = `
          <span class="photo-idx">#${idx + 1}</span>
          <img class="photo-thumb" src="${item.previewUrl}" alt="${item.name}" />
          <span class="photo-name" title="${item.name}">${item.name}</span>
          <div class="photo-actions">
            <button type="button" onclick="movePhoto(${idx}, -1)">↑</button>
            <button type="button" onclick="movePhoto(${idx}, 1)">↓</button>
            <button type="button" onclick="removePhoto(${idx})">移除</button>
          </div>
        `;
        listEl.appendChild(row);
      });
    }

    /**
     * 依照片排列順序分析每張圖片的音符區塊並串接至數字譜輸入框
     * （不塞入假占位音符，並保留使用者在輸入框手動編輯的內容）
     */
    async function extractNotesFromUploadedPhotos() {
      if (!uploadedPhotos.length) {
        updatePhotoStatus("請先選擇至少一張照片。");
        return;
      }

      updatePhotoStatus("正在依照片順序分析音符分佈...");
      const chunks = [];

      for (let i = 0; i < uploadedPhotos.length; i++) {
        const notes = await analyzePhotoToNotes(uploadedPhotos[i]);
        if (notes.length > 0) {
          chunks.push(notes.join(" "));
        }
      }

      const ta = document.getElementById("scoreTextInput");
      const existing = ta.value.trim();
      const combined = [existing, ...chunks].filter(Boolean).join(" ");
      ta.value = combined;
      renderAll();

      updatePhotoStatus(
        `已完成 ${uploadedPhotos.length} 張照片轉譜，可在下方數字譜框內直接核對與微調。`
      );
    }

    function analyzePhotoToNotes(photoItem) {
      return new Promise((resolve) => {
        const img = new Image();
        img.onload = () => {
          const sampleW = 150;
          const sampleH = 90;
          const canvas = document.createElement("canvas");
          canvas.width = sampleW;
          canvas.height = sampleH;
          const ctx = canvas.getContext("2d");
          ctx.drawImage(img, 0, 0, sampleW, sampleH);
          const data = ctx.getImageData(0, 0, sampleW, sampleH).data;

          const cols = 15;
          const rows = 3;
          const cellW = sampleW / cols;
          const cellH = sampleH / rows;
          const detected = [];

          // 依列（由上到下）與欄（由左到右）偵測深色／高對比音符筆畫
          for (let r = 0; r < rows; r++) {
            for (let c = 0; c < cols; c++) {
              let darkCount = 0;
              let totalCount = 0;

              const xStart = Math.floor(c * cellW);
              const xEnd = Math.floor((c + 1) * cellW);
              const yStart = Math.floor(r * cellH);
              const yEnd = Math.floor((r + 1) * cellH);

              for (let y = yStart; y < yEnd; y++) {
                for (let x = xStart; x < xEnd; x++) {
                  const idx = (y * sampleW + x) * 4;
                  const lum = 0.299 * data[idx] + 0.587 * data[idx + 1] + 0.114 * data[idx + 2];
                  if (lum < 125) darkCount++;
                  totalCount++;
                }
              }

              const ratio = totalCount > 0 ? darkCount / totalCount : 0;
              if (ratio > 0.14) {
                const keyLabel = KEY_LABELS[r * 5 + c];
                if (keyLabel) detected.push(keyLabel);
              }
            }
          }

          resolve(detected);
        };
        img.onerror = () => resolve([]);
        img.src = photoItem.previewUrl;
      });
    }

    function clearScore() {
      document.getElementById("scoreTextInput").value = "";
      renderAll();
    }

    async function exportPagesAsPdf() {
      const title = document.getElementById("songTitleInput").value.trim() || "光遇方格譜";
      const rawText = document.getElementById("scoreTextInput").value;
      const grids = parseScoreToGrids(rawText);

      const perPage = 36;
      const totalPages = Math.max(1, Math.ceil(grids.length / perPage));

      const canvasW = 1240;
      const canvasH = 1754;
      const jpegPages = [];

      for (let pageIdx = 0; pageIdx < totalPages; pageIdx++) {
        const pageCanvas = document.createElement("canvas");
        pageCanvas.width = canvasW;
        pageCanvas.height = canvasH;
        const ctx = pageCanvas.getContext("2d");

        ctx.fillStyle = "#ffffff";
        ctx.fillRect(0, 0, canvasW, canvasH);

        if (pageIdx === 0 && title) {
          ctx.fillStyle = "#1c3b47";
          ctx.font = "bold 40px 'Microsoft JhengHei', 'PingFang TC', sans-serif";
          ctx.textAlign = "center";
          ctx.textBaseline = "middle";
          ctx.fillText(title, canvasW / 2, 54);
        }

        const topMargin = 104;
        const bottomMargin = 82;
        const sideMargin = 54;
        const gap = 18;

        const gridW = canvasW - sideMargin * 2;
        const gridH = canvasH - topMargin - bottomMargin;
        const boxW = (gridW - gap * 5) / 6;
        const boxH = (gridH - gap * 5) / 6;

        const start = pageIdx * perPage;
        const pageItems = grids.slice(start, start + perPage);

        for (let i = 0; i < perPage; i++) {
          const rGrid = Math.floor(i / 6);
          const cGrid = i % 6;
          const x0 = sideMargin + cGrid * (boxW + gap);
          const y0 = topMargin + rGrid * (boxH + gap);

          const cellW = boxW / 5;
          const cellH = boxH / 3;
          const gridMap = i < pageItems.length ? pageItems[i] : new Map();

          ctx.font = "bold 20px Arial, sans-serif";
          ctx.textAlign = "center";
          ctx.textBaseline = "middle";

          for (let r = 0; r < 3; r++) {
            for (let c = 0; c < 5; c++) {
              const entry = gridMap.get(`${r},${c}`);
              if (entry) {
                ctx.fillStyle = STEP_HEX[entry.step] || "#111111";
                ctx.fillText(
                  String(entry.step),
                  x0 + (c + 0.5) * cellW,
                  y0 + (r + 0.5) * cellH + 1
                );
              }
            }
          }

          ctx.strokeStyle = "#2c3e50";
          ctx.lineWidth = 1.6;
          ctx.strokeRect(x0, y0, boxW, boxH);

          ctx.lineWidth = 1.1;
          for (let c = 1; c < 5; c++) {
            ctx.beginPath();
            ctx.moveTo(x0 + c * cellW, y0);
            ctx.lineTo(x0 + c * cellW, y0 + boxH);
            ctx.stroke();
          }
          for (let r = 1; r < 3; r++) {
            ctx.beginPath();
            ctx.moveTo(x0, y0 + r * cellH);
            ctx.lineTo(x0 + boxW, y0 + r * cellH);
            ctx.stroke();
          }
        }

        ctx.fillStyle = "#555555";
        ctx.font = "22px Arial, sans-serif";
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        ctx.fillText(`- ${pageIdx + 1} / ${totalPages} -`, canvasW / 2, canvasH - 36);

        const dataUrl = pageCanvas.toDataURL("image/jpeg", 0.92);
        const base64 = dataUrl.split(",")[1];
        const binary = atob(base64);
        const bytes = new Uint8Array(binary.length);
        for (let b = 0; b < binary.length; b++) {
          bytes[b] = binary.charCodeAt(b);
        }
        jpegPages.push({ bytes, width: canvasW, height: canvasH });
      }

      const pdfBlob = buildMultiPagePdfBlob(jpegPages);
      const url = URL.createObjectURL(pdfBlob);
      const link = document.createElement("a");
      link.href = url;
      link.download = `${title}_6x6方格譜.pdf`;
      link.click();
      URL.revokeObjectURL(url);
    }

    function buildMultiPagePdfBlob(pages) {
      const encoder = new TextEncoder();
      const parts = [];
      let currentOffset = 0;

      const pushStr = (str) => {
        const buf = encoder.encode(str);
        parts.push(buf);
        currentOffset += buf.length;
      };

      const pushBytes = (uint8) => {
        parts.push(uint8);
        currentOffset += uint8.length;
      };

      const pageCount = pages.length;
      const catalogId = 1;
      const pagesId = 2;
      const pageObjIds = [];
      const imgObjIds = [];
      const contentObjIds = [];

      let nextId = 3;
      for (let i = 0; i < pageCount; i++) {
        pageObjIds.push(nextId++);
        imgObjIds.push(nextId++);
        contentObjIds.push(nextId++);
      }

      const totalObjects = nextId - 1;
      const offsets = new Array(totalObjects + 1).fill(0);

      pushStr("%PDF-1.4\n");

      offsets[catalogId] = currentOffset;
      pushStr(`${catalogId} 0 obj\n<< /Type /Catalog /Pages ${pagesId} 0 R >>\nendobj\n`);

      offsets[pagesId] = currentOffset;
      pushStr(`${pagesId} 0 obj\n<< /Type /Pages /Kids [${pageObjIds.map((id) => `${id} 0 R`).join(" ")}] /Count ${pageCount} >>\nendobj\n`);

      const a4W = 595.28;
      const a4H = 841.89;

      for (let i = 0; i < pageCount; i++) {
        const pId = pageObjIds[i];
        const iId = imgObjIds[i];
        const cId = contentObjIds[i];
        const pg = pages[i];

        offsets[pId] = currentOffset;
        pushStr(
          `${pId} 0 obj\n` +
          `<< /Type /Page /Parent ${pagesId} 0 R /MediaBox [0 0 ${a4W} ${a4H}] ` +
          `/Resources << /XObject << /Im${i} ${iId} 0 R >> >> ` +
          `/Contents ${cId} 0 R >>\nendobj\n`
        );

        offsets[iId] = currentOffset;
        pushStr(
          `${iId} 0 obj\n` +
          `<< /Type /XObject /Subtype /Image /Width ${pg.width} /Height ${pg.height} ` +
          `/ColorSpace /DeviceRGB /BitsPerComponent 8 /Filter /DCTDecode /Length ${pg.bytes.length} >>\nstream\n`
        );
        pushBytes(pg.bytes);
        pushStr(`\nendstream\nendobj\n`);

        const streamCmd = `q ${a4W} 0 0 ${a4H} 0 0 cm /Im${i} Do Q\n`;
        offsets[cId] = currentOffset;
        pushStr(
          `${cId} 0 obj\n<< /Length ${streamCmd.length} >>\nstream\n${streamCmd}endstream\nendobj\n`
        );
      }

      const xrefStart = currentOffset;
      pushStr(`xref\n0 ${totalObjects + 1}\n`);
      pushStr("0000000000 65535 f \n");
      for (let id = 1; id <= totalObjects; id++) {
        pushStr(`${String(offsets[id]).padStart(10, "0")} 00000 n \n`);
      }

      pushStr(
        `trailer\n<< /Size ${totalObjects + 1} /Root ${catalogId} 0 R >>\n` +
        `startxref\n${xrefStart}\n%%EOF`
      );

      return new Blob(parts, { type: "application/pdf" });
    }

    function buildKeypad() {
      const container = document.getElementById("keypadContainer");
      container.innerHTML = "";
      KEY_LABELS.forEach((label) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "key-btn";
        btn.textContent = label;
        btn.onclick = () => {
          const ta = document.getElementById("scoreTextInput");
          const cur = ta.value.trim();
          ta.value = cur ? `${cur} ${label}` : label;
          renderAll();
        };
        container.appendChild(btn);
      });
    }

    function openDevModal() {
      document.getElementById("devModal").classList.add("open");
      document.getElementById("devLoginError").textContent = "";
      document.getElementById("devStatusMsg").textContent = "";

      if (isDevAuthenticated) {
        showCodeEditor();
      } else {
        document.getElementById("devModalTitle").textContent = "開發者權限登入";
        document.getElementById("devLoginForm").style.display = "block";
        document.getElementById("devCodePanel").style.display = "none";
      }
    }

    function closeDevModal() {
      document.getElementById("devModal").classList.remove("open");
    }

    function verifyDevLogin() {
      const acc = document.getElementById("devEmail").value.trim();
      const pwd = document.getElementById("devPassword").value;

      if (acc === DEV_AUTH.account && pwd === DEV_AUTH.pass) {
        isDevAuthenticated = true;
        showCodeEditor();
      } else {
        document.getElementById("devLoginError").textContent = "帳號或密碼錯誤，無法開啟程式碼修改權限。";
      }
    }

    function getCompleteDocumentSource() {
      return `<!DOCTYPE html>\n${document.documentElement.outerHTML}`;
    }

    function showCodeEditor() {
      document.getElementById("devModalTitle").textContent = "開發者完整程式碼編輯器（已授權）";
      document.getElementById("devLoginForm").style.display = "none";
      document.getElementById("devCodePanel").style.display = "block";
      document.getElementById("codeEditorArea").value = getCompleteDocumentSource();
    }

    function applyFullHtmlCode() {
      const fullSource = document.getElementById("codeEditorArea").value;
      try {
        document.open();
        document.write(fullSource);
        document.close();
      } catch (err) {
        const statusEl = document.getElementById("devStatusMsg");
        statusEl.style.color = "#c0392b";
        statusEl.textContent = "套用失敗：" + err.message;
      }
    }

    function downloadFullHtml() {
      const fullSource = document.getElementById("codeEditorArea").value;
      const blob = new Blob([fullSource], { type: "text/html;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "sky_universal_grid_converter.html";
      a.click();
      URL.revokeObjectURL(url);
    }

    buildKeypad();
    renderAll();
  </script>
</body>
</html>
