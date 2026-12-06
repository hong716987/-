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
      background: #f8
