<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Windows CMD Quick Reference</title>
  <style>
    :root {
      --bg: #0b1120;
      --surface: #111827;
      --surface-2: #0f172a;
      --border: #1f2937;
      --border-focus: #38bdf8;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #0284c7;
      --accent-hover: #0369a1;
      --success: #22c55e;
      --success-bg: rgba(34, 197, 94, 0.12);
      --warn: #f59e0b;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      padding: 40px 16px;
      font-family: "Segoe UI", -apple-system, BlinkMacSystemFont, Roboto, sans-serif;
      background: radial-gradient(circle at top, #172554 0%, var(--bg) 55%);
      color: var(--text);
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }

    .card {
      width: 100%;
      max-width: 780px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 28px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 22px;
      padding-bottom: 16px;
      border-bottom: 1px solid var(--border);
    }

    .badge {
      display: inline-block;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: #38bdf8;
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid rgba(56, 189, 248, 0.25);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    h1 {
      margin: 0;
      font-size: 22px;
      font-weight: 600;
      letter-spacing: -0.01em;
    }

    .subtitle {
      margin: 4px 0 0;
      font-size: 13px;
      color: var(--muted);
    }

    .count-pill {
      font-size: 12px;
      font-weight: 600;
      color: var(--muted);
      background: var(--surface-2);
      border: 1px solid var(--border);
      padding: 6px 12px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .field {
      margin-bottom: 16px;
    }

    label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--muted);
      margin-bottom: 8px;
    }

    .search-row {
      display: flex;
      gap: 8px;
    }

    input[type="text"],
    select {
      width: 100%;
      font-size: 14px;
      color: var(--text);
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 10px 12px;
      outline: none;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    input[type="text"]::placeholder {
      color: #64748b;
    }

    input[type="text"]:focus,
    select:focus,
    textarea:focus {
      border-color: var(--border-focus);
      box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.18);
    }

    button {
      font-family: inherit;
      font-size: 13.5px;
      font-weight: 600;
      border-radius: 8px;
      padding: 10px 16px;
      cursor: pointer;
      border: 1px solid transparent;
      transition: background-color 0.15s ease, transform 0.05s ease, border-color 0.15s ease;
      white-space: nowrap;
    }

    button:active {
      transform: translateY(1px);
    }

    .btn-primary {
      background: var(--accent);
      color: #ffffff;
    }

    .btn-primary:hover {
      background: var(--accent-hover);
    }

    .btn-secondary {
      background: var(--surface-2);
      color: var(--text);
      border-color: var(--border);
    }

    .btn-secondary:hover {
      border-color: #334155;
      background: #1e293b;
    }

    .terminal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #090d16;
      border: 1px solid var(--border);
      border-bottom: none;
      border-radius: 8px 8px 0 0;
      padding: 8px 12px;
      font-size: 12px;
      color: var(--muted);
    }

    .terminal-dots {
      display: flex;
      gap: 6px;
    }

    .terminal-dots span {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: #334155;
    }

    textarea.cmd-box {
      width: 100%;
      min-height: 92px;
      background: #060911;
      color: #7dd3fc;
      border: 1px solid var(--border);
      border-radius: 0 0 8px 8px;
      padding: 12px 14px;
      font-family: "Cascadia Code", Consolas, "Courier New", monospace;
      font-size: 13.5px;
      line-height: 1.5;
      resize: vertical;
      outline: none;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .actions {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-top: 14px;
    }

    #status {
      font-size: 13px;
      font-weight: 500;
      padding: 5px 10px;
      border-radius: 999px;
      display: none;
    }

    #status.copied {
      display: inline-block;
      color: var(--success);
      background: var(--success-bg);
    }

    #status.warn {
      display: inline-block;
      color: var(--warn);
      background: rgba(245, 158, 11, 0.12);
    }

    @media (max-width: 560px) {
      .card {
        padding: 20px;
      }
      .header {
        flex-direction: column;
        align-items: flex-start;
      }
      .search-row {
        flex-wrap: wrap;
      }
      .search-row input {
        flex: 1 1 100%;
      }
    }
  </style>
</head>
<body>
  <main class="card">
    <div class="header">
      <div>
        <span class="badge">IT &amp; POS Toolkit</span>
        <h1>Select a Command</h1>
        <p class="subtitle">Search, edit IPs or ports before copying, and paste into Command Prompt.</p>
      </div>
      <span class="count-pill" id="countBadge">11 commands</span>
    </div>

    <div class="field">
      <label for="searchInput">Search</label>
      <div class="search-row">
        <input
          type="text"
          id="searchInput"
          placeholder="Search commands (e.g. ip, printer, 8181, tzutil)..."
          oninput="filterCommands()"
        />
        <button type="button" class="btn-secondary" onclick="filterCommands()">Search</button>
        <button type="button" class="btn-secondary" onclick="clearSearch()">Clear</button>
      </div>
    </div>

    <div class="field">
      <label for="cmdSelect">Command Preset</label>
      <select id="cmdSelect" onchange="updatePreview()">
        <option value="control /name Microsoft.NetworkAndSharingCenter">
          Open Network Page
        </option>
        <option value="explorer shell:::{A8A91A66-3A7D-4424-8D24-04E180695C7A}">
          Open Driver and Printer
        </option>
        <option value="appwiz.cpl">
          Open Programs and Features
        </option>
        <option value='netsh interface ip set address name="Wi-Fi" static 192.168.0.196 255.255.255.0 192.168.0.1 && netsh interface ip set dns name="Wi-Fi" static 8.8.8.8 && netsh interface ip add dns name="Wi-Fi" 8.8.4.4 index=2'>
          Set Static IP &amp; DNS (Wi-Fi - 192.168.0.196)
        </option>
        <option value='netsh interface ip set address name="Ethernet" static 192.168.1.201 255.255.255.0'>
          Set Static IP (Ethernet - 192.168.1.201)
        </option>
        <option value='tzutil /s "SE Asia Standard Time"'>
          Set Time Zone (UTC+07:00 Bangkok, Hanoi, Jakarta)
        </option>
        <option value='netsh advfirewall firewall add rule name="8181" dir=in action=allow protocol=TCP localport=8181'>
          Allow Inbound Port 8181 (Name: 8181)
        </option>
        <option value='cscript %windir%\System32\Printing_Admin_Scripts\en-US\prnport.vbs -a -r IP_192.168.1.200 -h 192.168.1.200 -o raw -n 9100'>
          Create Standard TCP/IP Port (IP_192.168.1.200)
        </option>
        <option value="start ms-settings:typing">
          Open Typing Settings
        </option>
        <option value="start ms-settings:activation">
          Open Activation Settings
        </option>
        <option value="rundll32.exe shell32.dll,Control_RunDLL tabletpc.cpl @1">
          Touch Setup
        </option>
      </select>
    </div>

    <div class="field">
      <label for="cmdPreview">Editable Command (Modify before copying)</label>
      <div class="terminal-header">
        <div class="terminal-dots" aria-hidden="true">
          <span></span><span></span><span></span>
        </div>
        <span>CMD</span>
      </div>
      <textarea class="cmd-box" id="cmdPreview"></textarea>
    </div>

    <div class="actions">
      <button type="button" class="btn-primary" onclick="copyCommand()">Copy</button>
      <span id="status"></span>
    </div>
  </main>

  <script>
    const selectEl = document.getElementById("cmdSelect");
    const previewEl = document.getElementById("cmdPreview");
    const statusEl = document.getElementById("status");
    const searchEl = document.getElementById("searchInput");
    const countBadgeEl = document.getElementById("countBadge");

    const allCommands = Array.from(selectEl.options).map(opt => ({
      text: opt.textContent.trim(),
      value: opt.value
    }));

    function setStatus(message, type) {
      statusEl.textContent = message;
      statusEl.className = type || "";
    }

    function updateCount(count) {
      countBadgeEl.textContent = count === 1 ? "1 command" : `${count} commands`;
    }

    function filterCommands() {
      const query = searchEl.value.toLowerCase().trim();
      const matches = allCommands.filter(item =>
        item.text.toLowerCase().includes(query) ||
        item.value.toLowerCase().includes(query)
      );

      updateCount(matches.length);
      selectEl.innerHTML = "";

      if (matches.length === 0) {
        const emptyOpt = document.createElement("option");
        emptyOpt.textContent = "No matching commands found";
        emptyOpt.value = "";
        selectEl.appendChild(emptyOpt);
        previewEl.value = "";
        setStatus("", "");
        return;
      }

      matches.forEach(item => {
        const opt = document.createElement("option");
        opt.textContent = item.text;
        opt.value = item.value;
        selectEl.appendChild(opt);
      });

      previewEl.value = selectEl.value;
      copyCommand();
    }

    function clearSearch() {
      searchEl.value = "";
      filterCommands();
      searchEl.focus();
    }

    function updatePreview() {
      previewEl.value = selectEl.value;
      if (selectEl.value) {
        copyCommand();
      }
    }

    function copyCommand() {
      if (!previewEl.value) return;
      navigator.clipboard.writeText(previewEl.value).then(() => {
        setStatus("Auto-copied!", "copied");
      }).catch(() => {
        setStatus("Click Copy if blocked", "warn");
      });
    }

    previewEl.value = selectEl.value;
    updateCount(allCommands.length);
  </script>
</body>
</html>
