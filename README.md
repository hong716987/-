<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>光遇通用 3×5 方格譜轉換器</title>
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

    textarea.score-input {
      width: 100%;
      min-height: 220px;
      resize: vertical;
      font-family: Consolas, "Courier New", monospace;
      font-size: 13px;
      line-height: 1.5;
      padding: 10px;
      border: 1px solid var(--border-ui);
      border-radius: 6px;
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
      border-right: 0.75px solid var(--
