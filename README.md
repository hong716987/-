<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>光遇製譜 v8</title>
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
      --editor-line-height: 24px;
      --editor-font-size: 13px;
      --editor-pad-y: 10px;
    }

    * {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      overflow-x: hidden;
      font-family: "Microsoft JhengHei", "PingFang TC", system-ui, -apple-system, sans-serif;
      background: var(--bg-app);
      color: var(--text-main);
    }

    header.topbar {
      width: 100%;
      background: var(--accent);
      color: #fff;
      padding: 12px 24px;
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

    button, input[type="text"], input[type="email"], input[type="password"], input[type="number"] {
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

    button:hover:not(:disabled) {
      background: #eef2f6;
    }

    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    button.primary {
      background: #2e86de;
      border-color: #2e86de;
      color: #fff;
    }

    button.primary:hover:not(:disabled) {
      background: #1f6fc2;
    }

    button.pdf-btn {
      background: #1e8449;
      border-color: #196f3d;
      color: #fff;
    }

    button.pdf-btn:hover:not(:disabled) {
      background: #166638;
    }

    button.dev-btn {
      background: #f39c12;
      border-color: #e67e22;
      color: #fff;
    }

    button.dev-btn:hover:not(:disabled) {
      background: #d68910;
    }

    .workspace {
      width: 100%;
      max-width: 1680px;
      margin: 18px auto;
      padding: 0 24px 36px;
      display: grid;
      grid-template-columns: 450px minmax(0, 1fr);
      gap: 22px;
      align-items: start;
    }

    @media (max-width: 1120px) {
      .workspace {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    .panel {
      width: 100%;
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

    .editor-with-gutter {
      display: flex;
      width: 100%;
      height: 312px;
      border: 1px solid var(--border-ui);
      border-radius: 6px;
      overflow: hidden;
      background: #ffffff;
    }

    .line-number-gutter {
      position: static;
      width: 92px;
      flex-shrink: 0;
      background: #f1f5f9;
      border-right: 1px solid var(--border-ui);
      padding: var(--editor-pad-y) 5px;
      font-family: Consolas, "Courier New", monospace;
      font-size: 12px;
      color: #475569;
      overflow: hidden;
      user-select: none;
    }

    .gutter-line-block {
      position: static;
      height: var(--editor-line-height);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 4px;
    }

    .gutter-page-slot {
      position: static;
      width: 46px;
      flex-shrink: 0;
      text-align: center;
    }

    .gutter-page-label {
      position: static;
      display: inline-block;
      font-size: 10px;
      font-weight: 700;
      line-height: 16px;
      padding: 0 4px;
      background: #1c3b47;
      color: #ffffff;
      border-radius: 4px;
      white-space: nowrap;
    }

    .gutter-row {
      position: static;
      flex: 1;
      height: 20px;
      line-height: 20px;
      text-align: center;
      font-weight: 700;
      border-radius: 4px;
    }

    .gutter-row.has-slot {
      color: var(--accent);
    }

    .gutter-row.multi-note {
      background: #fef08a;
      color: #854d0e;
      box-shadow: inset 0 0 0 1px #eab308;
    }

    textarea.score-input {
      flex: 1;
      min-width: 0;
      height: 100%;
      resize: none;
      border: none;
      outline: none;
      font-family: Consolas, "Courier New", monospace;
      font-size: var(--editor-font-size);
      line-height: var(--editor-line-height);
      padding: var(--editor-pad-y) 10px;
      white-space: pre;
      overflow: auto;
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
    .dot.yellow-alert { background: #eab308; }

    .note-rule-comment {
      margin-top: 8px;
      font-size: 12.5px;
      font-weight: 600;
      color: var(--accent);
      background: #eef5fa;
      border-left: 3px solid #2e86de;
      padding: 6px 10px;
      border-radius: 4px;
    }

    .preview-column {
      width: 100%;
      min-width: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 14px;
    }

    .pager-bar {
      width: 100%;
      max-width: 960px;
      margin: 0 auto;
      background: var(--bg-card);
      border: 1px solid var(--border-ui);
      border-radius: 10px;
      padding: 10px 18px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .pager-center {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }

    .pager-status {
      font-size: 14px;
      font-weight: 700;
      color: var(--accent);
    }

    .page-jump-input {
      width: 74px;
      text-align: center;
      padding: 6px 8px;
      font-weight: 600;
    }

    .pager-error {
      width: 100%;
      text-align: center;
      color: #c0392b;
      font-size: 12.5px;
      font-weight: 600;
      display: none;
    }

    .pager-error.visible {
      display: block;
    }

    .preview-container {
      width: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 24px;
    }

    .sheet-page {
      width: 100%;
      max-width: 960px;
      aspect-ratio: 794 / 1123;
      margin: 0 auto;
      background: #ffffff;
      border: 1px solid #cfd8dc;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
      padding: clamp(28px, 6vw, 3cm) clamp(14px, 2.6vw, 28px) clamp(20px, 3vw, 32px);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .sheet-page.is-hidden-page {
      display: none;
    }

    .song-title-header {
      text-align: center;
      font-size: clamp(18px, 2.8vw, 24px);
      font-weight: 700;
      letter-spacing: 2px;
      color: var(--accent);
      margin-bottom: 12px;
      line-height: 1.3;
    }

    .song-title-header:empty {
      display: none;
    }

    .grid-6x6 {
      display: grid;
      grid-template-columns: repeat(6, minmax(0, 1fr));
      gap: clamp(6px, 1.3vw, 13px);
      align-items: center;
    }

    /* 3列 x 5欄，每格為正方形 -> 整體寬高比為 5 / 3 */
    .measure-box {
      width: 100%;
      aspect-ratio: 5 / 3;
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      grid-template-rows: repeat(3, minmax(0, 1fr));
      border: 1.3px solid var(--grid-line);
      background: #fff;
    }

    .cell-3x5 {
      width: 100%;
      height: 100%;
      border-right: 0.85px solid var(--grid-line);
      border-bottom: 0.85px solid var(--grid-line);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: clamp(11px, 1.5vw, 15px);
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
      font-size: clamp(12px, 1.6vw, 14px);
      color: #555;
      margin-top: 14px;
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
      max-width: 480px;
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

    @media print {
      body {
        background: #fff;
      }
      header.topbar, .input-panel, .pager-bar, .modal-backdrop {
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
      .sheet-page,
      .sheet-page.is-hidden-page {
        display: flex !important;
        width: 100%;
        max-width: none;
        min-height: 100vh;
        padding-top: 3cm;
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
    <h1>光遇製譜 v8</h1>
    <div class="toolbar-group">
      <button class="primary" onclick="renderAll({ followActive: true })">更新預覽</button>
      <button class="pdf-btn" onclick="exportPagesAsPdf()">輸出 PDF 檔</button>
      <button onclick="window.print()">列印頁面</button>
      <button class="dev-btn" onclick="openDevModal()">開發者登入 / 修改程式碼</button>
    </div>
  </header>

  <main class="workspace">
    <section class="panel input-panel">
      <h2>通用數字譜輸入</h2>

      <div class="field-row">
        <label for="songTitleInput">歌名（僅顯示於第 1 頁正上方）</label>
        <input id="songTitleInput" type="text" value="" placeholder="輸入歌名（可留白）" oninput="renderAll({ followActive: false })" />
      </div>

      <div class="field-row">
        <label for="scoreTextInput">
          數字譜內容（輸入 0 = 譜上空一格；只有輸入1-4才顯示編號；按下鍵盤的Enter為結束當前的音）
        </label>
        <div class="editor-with-gutter">
          <div id="lineNumberGutter" class="line-number-gutter" aria-hidden="true"></div>
          <textarea
            id="scoreTextInput"
            class="score-input"
            placeholder="在此輸入數字譜"
            oninput="handleScoreInput()"
            onclick="syncPageToCaret()"
            onkeyup="syncPageToCaret()"
            onscroll="syncGutterScroll()"
          ></textarea>
        </div>
        <div class="note-rule-comment">註解：同格按的順序為1-2-3-4 數字一樣則一起按</div>
      </div>

      <div class="field-row">
        <div class="toolbar-group">
          <button onclick="clearScore()">清空譜面</button>
        </div>
      </div>

      <div class="legend-bar">
        <span class="legend-item"><span class="dot c1"></span>黑 = 1</span>
        <span class="legend-item"><span class="dot c2"></span>紅 = 2</span>
        <span class="legend-item"><span class="dot c3"></span>藍 = 3</span>
        <span class="legend-item"><span class="dot c4"></span>紫 = 4</span>
        <span class="legend-item"><span class="dot yellow-alert"></span>同格不同音 = 黃色編號（不連續延續下一組連號）</span>
      </div>
    </section>

    <section class="preview-column" id="previewColumn">
      <div class="pager-bar">
        <button type="button" id="prevPageBtn" onclick="changePage(-1)">上一頁</button>
        <div class="pager-center">
          <span class="pager-status" id="pagerStatus">第 1 / 1 頁</span>
          <input
            type="number"
            id="pageJumpInput"
            class="page-jump-input"
            min="1"
            max="1"
            step="1"
            value="1"
            aria-label="輸入頁碼"
            onkeydown="if (event.key === 'Enter') { event.preventDefault(); jumpToInputPage(); }"
          />
          <button type="button" class="primary" onclick="jumpToInputPage()">跳轉</button>
        </div>
        <button type="button" id="nextPageBtn" onclick="changePage(1)">下一頁</button>
        <div class="pager-error" id="pagerErrorMsg"></div>
      </div>
      <div class="preview-container" id="previewContainer"></div>
    </section>
  </main>

  <div class="modal-backdrop" id="noticeModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>輸入提示</h3>
        <button type="button" onclick="closeNoticeModal()">確定</button>
      </div>
      <p id="noticeModalMessage" style="margin: 0 0 16px; font-size: 14px; line-height: 1.6;"></p>
      <div style="text-align: right;">
        <button type="button" class="primary" onclick="closeNoticeModal()">我知道了</button>
      </div>
    </div>
  </div>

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
        <button class="primary" onclick="verifyDevLogin()">登入驗證並前往 GitHub</button>
        <p id="devLoginError" style="color: #c0392b; font-size: 13px; margin-top: 8px;"></p>
      </div>
    </div>
  </div>

  <script id="core-logic">
    // 註解：同格按的順序為1-2-3-4 數字一樣則一起按
    const KEY_COORD_MAP = {
      "1": [0, 0], "2": [0, 1], "3": [0, 2], "4": [0, 3], "5": [0, 4],
      "6": [1, 0], "7": [1, 1], "i": [1, 2], "1.": [1, 2], "2.": [1, 3], "3.": [1, 4],
      "4.": [2, 0], "5.": [2, 1], "6.": [2, 2], "7.": [2, 3], "i.": [2, 4], "1..": [2, 4]
    };

    const STEP_HEX = {
      1: "#111111",
      2: "#d32f2f",
      3: "#1976d2",
      4: "#7b1fa2"
    };

    const MAX_STEP = 4;
    const PER_PAGE = 36;
    const LINE_HEIGHT_PX = 24;

    const DEV_AUTH = {
      account: "hong716.bo@gmail.com",
      pass: "AsA98716",
      redirectUrl: "https://github.com/hong716987/-/blob/main/README.md"
    };

    let currentPreviewPage = 0;
    let lastActiveGridIndex = 0;
    let lastValidScoreText = "";
    let lastValidCaretPos = 0;

    function openNoticeModal(message) {
      const msgEl = document.getElementById("noticeModalMessage");
      const modalEl = document.getElementById("noticeModal");
      if (msgEl && modalEl) {
        msgEl.textContent = message;
        modalEl.classList.add("open");
      }
    }

    function closeNoticeModal() {
      const modalEl = document.getElementById("noticeModal");
      if (modalEl) {
        modalEl.classList.remove("open");
      }
      const ta = document.getElementById("scoreTextInput");
      if (ta) {
        ta.focus();
        ta.setSelectionRange(lastValidCaretPos, lastValidCaretPos);
      }
    }

    /**
     * 判斷單行是否為「0」（跳過一個 3x5 格子且保持空白）
     */
    function isZeroSkipLine(lineText) {
      return lineText.trim() === "0";
    }

    function extractLineNoteTokens(lineText) {
      if (isZeroSkipLine(lineText)) return [];

      const normalized = lineText
        .replace(/̇/g, ".")
        .replace(/'/g, ".")
        .replace(/I/g, "i")
        .replace(/\|+/g, " ")
        .replace(/\(\d+\)/g, " ");

      const matchedNotes = normalized.match(/(?:[1-7iI]\.{0,2})/g) || [];
      const tokens = [];

      for (const raw of matchedNotes) {
        const keyLabel = raw.replace(/I/g, "i");
        const coord = KEY_COORD_MAP[keyLabel];
        if (!coord) continue;
        tokens.push({
          keyLabel,
          cellKey: `${coord[0]},${coord[1]}`
        });
      }

      return tokens;
    }

    function extractLineCoords(lineText) {
      const tokens = extractLineNoteTokens(lineText);
      const coords = [];
      const seen = new Set();

      for (const tk of tokens) {
        if (!seen.has(tk.cellKey)) {
          seen.add(tk.cellKey);
          coords.push(tk.cellKey);
        }
      }
      return coords;
    }

    /**
     * 檢查同一格內是否有重複輸入相同音符／數字（遇到 0 跳格則重置目前格子狀態）
     */
    function findDuplicateInSameGrid(lines) {
      const gridEntries = [];
      let currentEntry = null;
      let currentStep = 1;

      function startNewGrid(isBlankSkip = false) {
        const gridIndex = gridEntries.length;
        const gridNumber = (gridIndex % PER_PAGE) + 1;
        currentStep = 1;
        currentEntry = {
          gridIndex,
          gridNumber,
          isBlankSkip,
          gridMap: new Map(),
          seenLabelsInGrid: new Set()
        };
        gridEntries.push(currentEntry);
      }

      for (let lineIdx = 0; lineIdx < lines.length; lineIdx++) {
        if (isZeroSkipLine(lines[lineIdx])) {
          startNewGrid(true);
          currentEntry = null;
          currentStep = 1;
          continue;
        }

        const tokens = extractLineNoteTokens(lines[lineIdx]);
        if (tokens.length === 0) continue;

        const seenInLine = new Set();
        for (const tk of tokens) {
          if (seenInLine.has(tk.keyLabel)) {
            return {
              duplicateLabel: tk.keyLabel,
              gridNumber: currentEntry ? currentEntry.gridNumber : 1
            };
          }
          seenInLine.add(tk.keyLabel);
        }

        const coords = extractLineCoords(lines[lineIdx]);
        if (!currentEntry) {
          startNewGrid(false);
        } else {
          const isOccupied = coords.some((cellKey) => currentEntry.gridMap.has(cellKey));
          if (isOccupied || currentStep > MAX_STEP) {
            startNewGrid(false);
          }
        }

        for (const tk of tokens) {
          if (currentEntry.seenLabelsInGrid.has(tk.keyLabel)) {
            return {
              duplicateLabel: tk.keyLabel,
              gridNumber: currentEntry.gridNumber
            };
          }
        }

        for (const tk of tokens) {
          currentEntry.seenLabelsInGrid.add(tk.keyLabel);
        }
        for (const cellKey of coords) {
          currentEntry.gridMap.set(cellKey, {
            step: currentStep,
            label: String(currentStep)
          });
        }
        currentStep += 1;
      }

      return null;
    }

    /**
     * 解析譜面並回傳：
     * - 註解：同格按的順序為1-2-3-4 數字一樣則一起按
     * - grids: 每個 3x5 格子的 Map（輸入 0 直接過一個 3x5 格子且保持空白；換格就從 1 開始；同格最高 4）
     * - lineMeta: 每一行的 { gridIndex, gridNumber, isMultiNoteInGrid, pageStartBadge }
     * - pageFirstLineIndices: 每一頁第一個 3x5 格子最早出現的文字行索引
     * - lineTopOffsets: 每一行在編號欄中的 y 座標
     */
    function analyzeScoreStructure(lines) {
      const grids = [];
      const lineMeta = [];
      const pageFirstLineIndices = [0];

      const gridEntries = [];
      let currentEntry = null;
      let currentStep = 1;
      let nextPageBadgeToShow = 1;

      function startNewGrid(lineIdx, isBlankSkip = false) {
        if (gridEntries.length > 0) {
          const completedCount = gridEntries.length;
          if (completedCount % PER_PAGE === 0) {
            const newPageIdx = Math.floor(completedCount / PER_PAGE);
            if (pageFirstLineIndices[newPageIdx] === undefined) {
              pageFirstLineIndices[newPageIdx] = lineIdx;
            }
          }
        }
        const gridIndex = gridEntries.length;
        const gridNumber = (gridIndex % PER_PAGE) + 1;
        currentStep = 1;
        const entry = {
          gridIndex,
          gridNumber,
          isBlankSkip,
          gridMap: new Map(),
          distinctNotes: new Set(),
          lineIndices: isBlankSkip ? [lineIdx] : []
        };
        gridEntries.push(entry);
        currentEntry = isBlankSkip ? null : entry;
      }

      for (let lineIdx = 0; lineIdx < lines.length; lineIdx++) {
        if (isZeroSkipLine(lines[lineIdx])) {
          startNewGrid(lineIdx, true);
          currentStep = 1;
          continue;
        }

        const coords = extractLineCoords(lines[lineIdx]);

        if (coords.length === 0) {
          lineMeta.push({
            gridIndex: null,
            gridNumber: null,
            isMultiNoteInGrid: false,
            pageStartBadge: null
          });
          continue;
        }

        if (!currentEntry) {
          startNewGrid(lineIdx, false);
        } else {
          const isOccupied = coords.some((cellKey) => currentEntry.gridMap.has(cellKey));
          if (isOccupied || currentStep > MAX_STEP) {
            startNewGrid(lineIdx, false);
          }
        }

        // 同格按的順序為1-2-3-4 數字一樣則一起按
        for (const cellKey of coords) {
          currentEntry.gridMap.set(cellKey, {
            step: currentStep,
            label: String(currentStep)
          });
          currentEntry.distinctNotes.add(cellKey);
        }
        currentEntry.lineIndices.push(lineIdx);
        currentStep += 1;
      }

      const lineGridMap = new Map();
      const lineNumberMap = new Map();
      const lineMultiMap = new Map();
      const lineBadgeMap = new Map();

      let prevEntryWasYellow = false;

      for (let idx = 0; idx < gridEntries.length; idx++) {
        const entry = gridEntries[idx];
        const hasMultipleDistinctNotes = !entry.isBlankSkip && entry.distinctNotes.size > 1;

        let showYellowForEntry = false;
        if (hasMultipleDistinctNotes && !prevEntryWasYellow) {
          showYellowForEntry = true;
          prevEntryWasYellow = true;
        } else {
          showYellowForEntry = false;
          prevEntryWasYellow = false;
        }

        const gridPageIdx = Math.floor(entry.gridIndex / PER_PAGE) + 1;

        if (!entry.isBlankSkip) {
          for (const lIdx of entry.lineIndices) {
            lineGridMap.set(lIdx, entry.gridIndex);
            lineNumberMap.set(lIdx, entry.gridNumber);
            lineMultiMap.set(lIdx, showYellowForEntry);
          }
        }

        if (entry.lineIndices.length > 0 && gridPageIdx >= nextPageBadgeToShow) {
          lineBadgeMap.set(entry.lineIndices[0], gridPageIdx);
          nextPageBadgeToShow = gridPageIdx + 1;
        }

        grids.push(entry.gridMap);
      }

      for (let lineIdx = 0; lineIdx < lines.length; lineIdx++) {
        const hasNotesOnLine = extractLineCoords(lines[lineIdx]).length > 0;
        if (hasNotesOnLine && lineGridMap.has(lineIdx)) {
          lineMeta.push({
            gridIndex: lineGridMap.get(lineIdx),
            gridNumber: lineNumberMap.get(lineIdx),
            isMultiNoteInGrid: Boolean(lineMultiMap.get(lineIdx)),
            pageStartBadge: lineBadgeMap.get(lineIdx) || null
          });
        } else {
          lineMeta.push({
            gridIndex: null,
            gridNumber: null,
            isMultiNoteInGrid: false,
            pageStartBadge: lineBadgeMap.get(lineIdx) || null
          });
        }
      }

      const lineTopOffsets = lines.map((_, idx) => idx * LINE_HEIGHT_PX);

      return {
        grids,
        lineMeta,
        pageFirstLineIndices,
        lineTopOffsets
      };
    }

    function parseScoreToGrids(rawText) {
      return analyzeScoreStructure(rawText.split(/\r?\n/)).grids;
    }

    function renderLineNumberGutter(lines, lineMeta) {
      const gutter = document.getElementById("lineNumberGutter");
      if (!gutter) return;

      gutter.innerHTML = "";
      for (let i = 0; i < lines.length; i++) {
        const meta = lineMeta[i] || {
          gridIndex: null,
          gridNumber: null,
          isMultiNoteInGrid: false,
          pageStartBadge: null
        };
        const blockEl = document.createElement("div");
        blockEl.className = "gutter-line-block";

        const pageSlotEl = document.createElement("div");
        pageSlotEl.className = "gutter-page-slot";
        if (meta.pageStartBadge) {
          const badgeEl = document.createElement("span");
          badgeEl.className = "gutter-page-label";
          badgeEl.textContent = `第${meta.pageStartBadge}頁`;
          pageSlotEl.appendChild(badgeEl);
        }
        blockEl.appendChild(pageSlotEl);

        const rowEl = document.createElement("div");
        rowEl.className = "gutter-row";

        if (typeof meta.gridNumber === "number") {
          rowEl.textContent = String(meta.gridNumber);
          rowEl.classList.add("has-slot");
          if (meta.isMultiNoteInGrid) {
            rowEl.classList.add("multi-note");
          }
        } else {
          rowEl.textContent = "";
        }

        blockEl.appendChild(rowEl);
        gutter.appendChild(blockEl);
      }

      syncGutterScroll();
    }

    function syncGutterScroll() {
      const ta = document.getElementById("scoreTextInput");
      const gutter = document.getElementById("lineNumberGutter");
      if (ta && gutter) {
        gutter.scrollTop = ta.scrollTop;
      }
    }

    function scrollEditorToPage(pageIdx, pageFirstLineIndices, lineTopOffsets = []) {
      const ta = document.getElementById("scoreTextInput");
      if (!ta) return;

      const targetLineIdx =
        typeof pageFirstLineIndices[pageIdx] === "number"
          ? pageFirstLineIndices[pageIdx]
          : 0;

      const targetScrollTop =
        typeof lineTopOffsets[targetLineIdx] === "number"
          ? lineTopOffsets[targetLineIdx]
          : Math.max(0, targetLineIdx * LINE_HEIGHT_PX);

      ta.scrollTop = targetScrollTop;
      syncGutterScroll();

      const lines = ta.value.split(/\r?\n/);
      let charPos = 0;
      for (let i = 0; i < Math.min(targetLineIdx, lines.length); i++) {
        charPos += lines[i].length + 1;
      }
      ta.focus();
      ta.setSelectionRange(charPos, charPos);
    }

    function getActiveGridIndex(textarea, lineMeta) {
      const fullText = textarea.value;
      const caretPos = typeof textarea.selectionStart === "number" ? textarea.selectionStart : fullText.length;
      const caretLineIdx = fullText.slice(0, caretPos).split(/\r?\n/).length - 1;

      for (let i = caretLineIdx; i >= 0; i--) {
        if (lineMeta[i] && typeof lineMeta[i].gridIndex === "number") {
          return lineMeta[i].gridIndex;
        }
      }
      return 0;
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
            cell.textContent = entry.label;
          }
          box.appendChild(cell);
        }
      }

      return box;
    }

    function showPagerError(message) {
      const errEl = document.getElementById("pagerErrorMsg");
      if (!message) {
        errEl.textContent = "";
        errEl.classList.remove("visible");
      } else {
        errEl.textContent = message;
        errEl.classList.add("visible");
      }
    }

    function updatePagerControls(totalPages) {
      const prevBtn = document.getElementById("prevPageBtn");
      const nextBtn = document.getElementById("nextPageBtn");
      const statusEl = document.getElementById("pagerStatus");
      const jumpInput = document.getElementById("pageJumpInput");

      statusEl.textContent = `第 ${currentPreviewPage + 1} / ${totalPages} 頁`;
      prevBtn.disabled = currentPreviewPage <= 0;
      nextBtn.disabled = currentPreviewPage >= totalPages - 1;

      jumpInput.min = "1";
      jumpInput.max = String(totalPages);
      jumpInput.value = String(currentPreviewPage + 1);
    }

    function changePage(delta) {
      const rawText = document.getElementById("scoreTextInput").value;
      const { grids, pageFirstLineIndices, lineTopOffsets } = analyzeScoreStructure(rawText.split(/\r?\n/));
      const totalPages = Math.max(1, Math.ceil(grids.length / PER_PAGE));
      const nextPage = Math.min(totalPages - 1, Math.max(0, currentPreviewPage + delta));

      showPagerError("");
      if (nextPage !== currentPreviewPage) {
        currentPreviewPage = nextPage;
        renderAll({ followActive: false, scrollEditor: true, pageFirstLineIndices, lineTopOffsets });
      } else {
        scrollEditorToPage(currentPreviewPage, pageFirstLineIndices, lineTopOffsets);
      }
    }

    function jumpToInputPage() {
      const rawText = document.getElementById("scoreTextInput").value;
      const { grids, pageFirstLineIndices, lineTopOffsets } = analyzeScoreStructure(rawText.split(/\r?\n/));
      const totalPages = Math.max(1, Math.ceil(grids.length / PER_PAGE));
      const jumpInput = document.getElementById("pageJumpInput");
      const rawVal = jumpInput.value.trim();

      if (!/^\d+$/.test(rawVal)) {
        showPagerError(`請輸入 1 到 ${totalPages} 之間的正整數頁碼。`);
        jumpInput.value = String(currentPreviewPage + 1);
        return;
      }

      const targetOneBased = Number(rawVal);

      if (targetOneBased <= 0) {
        showPagerError("頁碼不能為 0 或小於 0，請輸入 1 以上的頁碼。");
        jumpInput.value = String(currentPreviewPage + 1);
        return;
      }

      if (targetOneBased > totalPages) {
        showPagerError(`輸入的頁碼（${targetOneBased}）超過當前總頁數（${totalPages} 頁）。`);
        jumpInput.value = String(currentPreviewPage + 1);
        return;
      }

      showPagerError("");
      currentPreviewPage = targetOneBased - 1;
      renderAll({ followActive: false, scrollEditor: true, pageFirstLineIndices, lineTopOffsets });
    }

    function handleScoreInput() {
      const ta = document.getElementById("scoreTextInput");
      const lines = ta.value.split(/\r?\n/);
      const duplicate = findDuplicateInSameGrid(lines);

      if (duplicate) {
        const prevScrollTop = ta.scrollTop;
        ta.value = lastValidScoreText;
        ta.setSelectionRange(lastValidCaretPos, lastValidCaretPos);
        ta.scrollTop = prevScrollTop;
        syncGutterScroll();

        renderAll({ followActive: false });
        openNoticeModal(
          `同一格（編號 ${duplicate.gridNumber}）內已存在數字／音符「${duplicate.duplicateLabel}」，同一格輸入相同數字視為無效！`
        );
        return;
      }

      lastValidScoreText = ta.value;
      lastValidCaretPos = typeof ta.selectionStart === "number" ? ta.selectionStart : ta.value.length;

      const { lineMeta, pageFirstLineIndices, lineTopOffsets } = analyzeScoreStructure(lines);
      const activeGridIdx = getActiveGridIndex(ta, lineMeta);
      const activePageIdx = Math.floor(activeGridIdx / PER_PAGE);
      const prevPageIdx = Math.floor(lastActiveGridIndex / PER_PAGE);
      const movedToNewPage = activePageIdx !== prevPageIdx;

      showPagerError("");
      lastActiveGridIndex = activeGridIdx;
      renderAll({
        followActive: movedToNewPage,
        targetPage: activePageIdx,
        scrollToPreview: movedToNewPage,
        scrollEditor: false,
        pageFirstLineIndices,
        lineTopOffsets
      });
    }

    function syncPageToCaret() {
      const ta = document.getElementById("scoreTextInput");
      lastValidCaretPos = typeof ta.selectionStart === "number" ? ta.selectionStart : ta.value.length;

      const lines = ta.value.split(/\r?\n/);
      const { lineMeta, pageFirstLineIndices, lineTopOffsets } = analyzeScoreStructure(lines);

      const activeGridIdx = getActiveGridIndex(ta, lineMeta);
      const activePageIdx = Math.floor(activeGridIdx / PER_PAGE);
      lastActiveGridIndex = activeGridIdx;

      if (activePageIdx !== currentPreviewPage) {
        showPagerError("");
        currentPreviewPage = activePageIdx;
        renderAll({
          followActive: false,
          scrollToPreview: false,
          scrollEditor: false,
          pageFirstLineIndices,
          lineTopOffsets
        });
      }
    }

    function renderAll(options = {}) {
      const {
        followActive = false,
        targetPage = null,
        scrollToPreview = false,
        scrollEditor = false,
        pageFirstLineIndices: providedFirstLines = null,
        lineTopOffsets: providedOffsets = null
      } = options;

      const container = document.getElementById("previewContainer");
      const title = document.getElementById("songTitleInput").value.trim();
      const rawText = document.getElementById("scoreTextInput").value;
      const lines = rawText.split(/\r?\n/);
      const { grids, lineMeta, pageFirstLineIndices, lineTopOffsets } = analyzeScoreStructure(lines);

      renderLineNumberGutter(lines, lineMeta);

      const totalPages = Math.max(1, Math.ceil(grids.length / PER_PAGE));

      if (followActive && typeof targetPage === "number") {
        currentPreviewPage = Math.min(totalPages - 1, Math.max(0, targetPage));
      } else if (currentPreviewPage >= totalPages) {
        currentPreviewPage = totalPages - 1;
      }

      container.innerHTML = "";

      for (let pageIdx = 0; pageIdx < totalPages; pageIdx++) {
        const pageEl = document.createElement("section");
        pageEl.className = "sheet-page";
        if (pageIdx !== currentPreviewPage) {
          pageEl.classList.add("is-hidden-page");
        }

        const titleEl = document.createElement("div");
        titleEl.className = "song-title-header";
        titleEl.textContent = pageIdx === 0 ? title : "";
        pageEl.appendChild(titleEl);

        const gridEl = document.createElement("div");
        gridEl.className = "grid-6x6";

        const start = pageIdx * PER_PAGE;
        const pageItems = grids.slice(start, start + PER_PAGE);

        for (let i = 0; i < PER_PAGE; i++) {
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

      updatePagerControls(totalPages);

      if (scrollEditor) {
        scrollEditorToPage(
          currentPreviewPage,
          providedFirstLines || pageFirstLineIndices,
          providedOffsets || lineTopOffsets
        );
      }

      if (scrollToPreview) {
        document.getElementById("previewColumn").scrollIntoView({ behavior: "smooth", block: "nearest" });
      }
    }

    function clearScore() {
      document.getElementById("scoreTextInput").value = "";
      lastValidScoreText = "";
      lastValidCaretPos = 0;
      currentPreviewPage = 0;
      lastActiveGridIndex = 0;
      showPagerError("");
      renderAll({ followActive: true, targetPage: 0, scrollToPreview: false, scrollEditor: true });
    }

    async function exportPagesAsPdf() {
      const title = document.getElementById("songTitleInput").value.trim() || "光遇方格譜";
      const rawText = document.getElementById("scoreTextInput").value;
      const grids = parseScoreToGrids(rawText);

      const totalPages = Math.max(1, Math.ceil(grids.length / PER_PAGE));

      const canvasW = 1240;
      const canvasH = 1754;
      const jpegPages = [];

      const sideMargin = 64;
      const gap = 18;
      const gridW = canvasW - sideMargin * 2;

      const boxW = (gridW - gap * 5) / 6;
      const cellSize = boxW / 5;
      const boxH = cellSize * 3;

      const topMargin = Math.round((3 / 21) * canvasW);

      for (let pageIdx = 0; pageIdx < totalPages; pageIdx++) {
        const pageCanvas = document.createElement("canvas");
        pageCanvas.width = canvasW;
        pageCanvas.height = canvasH;
        const ctx = pageCanvas.getContext("2d");

        ctx.fillStyle = "#ffffff";
        ctx.fillRect(0, 0, canvasW, canvasH);

        if (pageIdx === 0 && title) {
          ctx.fillStyle = "#1c3b47";
          ctx.font = "bold 36px 'Microsoft JhengHei', 'PingFang TC', sans-serif";
          ctx.textAlign = "center";
          ctx.textBaseline = "middle";
          ctx.fillText(title, canvasW / 2, Math.max(36, topMargin - 34));
        }

        const start = pageIdx * PER_PAGE;
        const pageItems = grids.slice(start, start + PER_PAGE);

        for (let i = 0; i < PER_PAGE; i++) {
          const rGrid = Math.floor(i / 6);
          const cGrid = i % 6;
          const x0 = sideMargin + cGrid * (boxW + gap);
          const y0 = topMargin + rGrid * (boxH + gap);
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
                  entry.label,
                  x0 + (c + 0.5) * cellSize,
                  y0 + (r + 0.5) * cellSize + 1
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
            ctx.moveTo(x0 + c * cellSize, y0);
            ctx.lineTo(x0 + c * cellSize, y0 + boxH);
            ctx.stroke();
          }
          for (let r = 1; r < 3; r++) {
            ctx.beginPath();
            ctx.moveTo(x0, y0 + r * cellSize);
            ctx.lineTo(x0 + boxW, y0 + r * cellSize);
            ctx.stroke();
          }
        }

        ctx.fillStyle = "#555555";
        ctx.font = "22px Arial, sans-serif";
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        ctx.fillText(`- ${pageIdx + 1} / ${totalPages} -`, canvasW / 2, canvasH - 42);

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

    function openDevModal() {
      document.getElementById("devModal").classList.add("open");
      document.getElementById("devLoginError").textContent = "";
      document.getElementById("devEmail").value = "";
      document.getElementById("devPassword").value = "";
    }

    function closeDevModal() {
      document.getElementById("devModal").classList.remove("open");
    }

    function verifyDevLogin() {
      const acc = document.getElementById("devEmail").value.trim();
      const pwd = document.getElementById("devPassword").value;

      if (acc === DEV_AUTH.account && pwd === DEV_AUTH.pass) {
        window.location.href = DEV_AUTH.redirectUrl;
      } else {
        document.getElementById("devLoginError").textContent = "帳號或密碼錯誤，無法跳轉。";
      }
    }

    renderAll();
  </script>
</body>
</html>
