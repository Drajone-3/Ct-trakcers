# Ct-trakcers
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>CT Tracker — Jones X Operations</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Syne:wght@400;700;800&display=swap" rel="stylesheet" />
<style>
  :root {
    --bg:       #020508;
    --surface:  #0a0f14;
    --surface2: #0e1520;
    --border:   #1a2332;
    --border2:  #243040;
    --text:     #c8d8e8;
    --muted:    #4a6070;
    --dim:      #253040;
    --green:    #00e87a;
    --amber:    #ffab00;
    --blue:     #38bdf8;
    --red:      #ff4455;
    --mono:     'Share Tech Mono', monospace;
    --sans:     'Syne', sans-serif;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--mono);
    min-height: 100vh;
    background-image:
      radial-gradient(ellipse 60% 40% at 10% 0%, #001f0f44, transparent 60%),
      radial-gradient(ellipse 50% 50% at 90% 100%, #001a2a44, transparent 60%);
  }
  body::before {
    content: '';
    position: fixed; inset: 0; z-index: 0; pointer-events: none;
    background: repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,0.07) 2px, rgba(0,0,0,0.07) 4px);
  }
  .wrap { position: relative; z-index: 1; max-width: 900px; margin: 0 auto; padding: 0 16px 60px; }

  /* HEADER */
  header {
    position: sticky; top: 0; z-index: 100;
    background: #020508dd; backdrop-filter: blur(6px);
    border-bottom: 1px solid var(--border);
    padding: 12px 20px;
    display: flex; align-items: center; justify-content: space-between;
  }
  .logo { font-family: var(--sans); font-weight: 800; font-size: 15px; color: var(--green); letter-spacing: 0.08em; display: flex; align-items: center; gap: 8px; }
  .logo-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--green); animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.3} }
  .logo-sub { font-family: var(--mono); font-size: 10px; color: var(--muted); letter-spacing: 0.15em; margin-top: 2px; }
  .clock { font-size: 13px; color: var(--green); letter-spacing: 0.12em; text-align: right; }
  .clock-date { font-size: 9px; color: var(--muted); letter-spacing: 0.1em; }

  /* STATS */
  .stats-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 8px; margin: 20px 0 14px; }
  .stat-card {
    background: var(--surface); border: 1px solid var(--border);
    border-left: 3px solid transparent; border-radius: 4px;
    padding: 12px 14px; cursor: pointer; transition: all 0.2s;
  }
  .stat-card:hover { border-color: var(--border2); }
  .stat-label { font-size: 9px; letter-spacing: 0.14em; text-transform: uppercase; margin-bottom: 6px; }
  .stat-count { font-family: var(--sans); font-size: 26px; font-weight: 800; line-height: 1; }
  .stat-desc { font-size: 9px; color: var(--muted); margin-top: 4px; line-height: 1.4; }

  /* CONTROLS */
  .controls { display: flex; gap: 8px; margin-bottom: 10px; flex-wrap: wrap; }
  .search-wrap { flex: 1; min-width: 180px; position: relative; }
  .search-icon { position: absolute; left: 10px; top: 50%; transform: translateY(-50%); color: var(--muted); font-size: 12px; pointer-events: none; }

  input, select, textarea {
    background: var(--surface); border: 1px solid var(--border);
    color: var(--text); font-family: var(--mono); font-size: 12px;
    padding: 8px 10px; border-radius: 3px; outline: none; width: 100%;
    transition: border-color 0.15s;
  }
  input:focus, select:focus, textarea:focus { border-color: var(--border2); }
  input::placeholder { color: var(--muted); }
  .search-wrap input { padding-left: 28px; }
  select option { background: var(--surface); color: var(--text); }

  /* TABS */
  .tabs { display: flex; gap: 6px; margin-bottom: 14px; flex-wrap: wrap; }
  .tab {
    background: none; border: 1px solid var(--border); color: var(--muted);
    padding: 4px 12px; font-size: 10px; font-family: var(--mono);
    letter-spacing: 0.1em; border-radius: 2px; cursor: pointer;
    text-transform: uppercase; transition: all 0.15s;
  }
  .tab:hover { border-color: var(--border2); color: var(--text); }

  /* BUTTONS */
  .btn-primary {
    background: var(--green); color: #010a05; border: none;
    padding: 8px 16px; font-size: 11px; font-family: var(--mono);
    font-weight: 700; letter-spacing: 0.08em; border-radius: 3px;
    cursor: pointer; white-space: nowrap; transition: opacity 0.15s;
  }
  .btn-primary:hover { opacity: 0.85; }
  .btn-primary:disabled { opacity: 0.4; cursor: not-allowed; }
  .btn-ghost {
    background: none; border: 1px solid var(--border); color: var(--muted);
    padding: 7px 14px; font-size: 11px; font-family: var(--mono);
    letter-spacing: 0.08em; border-radius: 3px; cursor: pointer; transition: all 0.15s;
  }
  .btn-ghost:hover { border-color: var(--border2); color: var(--text); }
  .icon-btn {
    background: none; border: 1px solid var(--border); color: var(--muted);
    width: 26px; height: 26px; border-radius: 2px; cursor: pointer;
    font-size: 12px; display: inline-flex; align-items: center; justify-content: center;
    transition: all 0.15s; font-family: var(--mono); padding: 0;
  }
  .icon-btn:hover { border-color: var(--border2); color: var(--text); }
  .icon-btn.danger:hover { border-color: var(--red); color: var(--red); }

  /* FORM */
  .form-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 4px; padding: 18px; margin-bottom: 14px;
    animation: slideDown 0.2s ease;
  }
  @keyframes slideDown { from{opacity:0;transform:translateY(-8px)} to{opacity:1;transform:none} }
  .form-title { color: var(--green); font-size: 10px; letter-spacing: 0.14em; margin-bottom: 14px; }
  .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 10px; }
  .form-field label { display: block; font-size: 9px; color: var(--muted); letter-spacing: 0.14em; text-transform: uppercase; margin-bottom: 4px; }
  .form-actions { display: flex; gap: 8px; margin-top: 12px; }

  /* ENTRY CARD */
  .entry-card {
    background: var(--surface); border: 1px solid var(--border);
    border-left: 3px solid transparent; border-radius: 4px;
    margin-bottom: 8px; transition: all 0.2s;
    animation: fadeIn 0.25s ease;
  }
  @keyframes fadeIn { from{opacity:0;transform:translateY(4px)} to{opacity:1;transform:none} }
  .entry-top { padding: 12px 14px; display: flex; gap: 12px; align-items: flex-start; }
  .entry-main { flex: 1; min-width: 0; }
  .entry-handle { font-family: var(--sans); font-weight: 700; font-size: 14px; color: #e8f0f8; }
  .entry-badges { display: flex; flex-wrap: wrap; gap: 5px; align-items: center; margin-bottom: 4px; }
  .entry-meta { font-size: 10px; color: var(--muted); margin-top: 3px; }
  .entry-meta span { color: #7a90a0; }
  .entry-notes { font-size: 11px; color: #8090a0; margin-top: 6px; line-height: 1.6; }
  .entry-tags { display: flex; gap: 5px; flex-wrap: wrap; margin-top: 6px; }
  .tag-chip { font-size: 9px; background: var(--surface2); color: var(--muted); border: 1px solid var(--border); border-radius: 2px; padding: 1px 7px; }
  .entry-footer { font-size: 9px; color: var(--dim); margin-top: 6px; letter-spacing: 0.06em; }
  .entry-actions { display: flex; flex-direction: column; gap: 6px; align-items: flex-end; flex-shrink: 0; }
  .badge { display: inline-block; font-size: 9px; padding: 2px 8px; border-radius: 2px; letter-spacing: 0.1em; text-transform: uppercase; font-family: var(--mono); border: 1px solid transparent; }
  .pin-star { color: var(--amber); font-size: 10px; letter-spacing: 0.05em; }
  .status-select { background: var(--surface2); border: 1px solid var(--border); color: var(--muted); font-family: var(--mono); font-size: 10px; padding: 3px 6px; border-radius: 2px; cursor: pointer; width: 120px; }

  /* EXPAND PANEL */
  .expand-panel { border-top: 1px solid var(--border); padding: 12px 14px; animation: slideDown 0.15s ease; }
  .draft-actions { display: flex; gap: 8px; align-items: center; margin-bottom: 10px; }
  .draft-box { background: var(--bg); border: 1px solid var(--border); border-radius: 3px; padding: 12px 14px; font-size: 12px; color: var(--text); line-height: 1.8; white-space: pre-wrap; }
  .copy-toast { font-size: 10px; color: var(--green); opacity: 0; transition: opacity 0.3s; letter-spacing: 0.08em; }
  .copy-toast.show { opacity: 1; }
  .generating { color: var(--green); font-size: 11px; letter-spacing: 0.08em; }

  /* EMPTY */
  .empty { text-align: center; padding: 80px 20px; color: var(--dim); letter-spacing: 0.1em; }
  .empty-icon { font-size: 36px; margin-bottom: 12px; opacity: 0.4; }
  .empty-text { font-size: 11px; }
  .empty-sub { font-size: 10px; color: var(--border2); margin-top: 6px; }

  /* MODAL */
  .modal-bg { position: fixed; inset: 0; background: rgba(0,0,0,0.75); display: flex; align-items: center; justify-content: center; z-index: 200; backdrop-filter: blur(3px); }
  .modal { background: var(--surface); border: 1px solid var(--border2); border-radius: 6px; padding: 24px; width: 90%; max-width: 420px; animation: slideDown 0.2s ease; }
  .modal-title { font-family: var(--sans); font-weight: 800; font-size: 15px; color: var(--green); margin-bottom: 6px; }
  .modal-desc { font-size: 11px; color: var(--muted); margin-bottom: 16px; line-height: 1.7; }
  .modal-label { font-size: 9px; color: var(--muted); letter-spacing: 0.14em; text-transform: uppercase; margin-bottom: 4px; display: block; }
  .modal-hint { font-size: 9px; color: var(--muted); margin-top: 5px; }
  .modal-actions { display: flex; gap: 8px; margin-top: 14px; flex-wrap: wrap; }

  /* SCROLLBAR */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--border2); border-radius: 2px; }

  /* RESPONSIVE */
  @media(max-width:520px) {
    .stats-grid { grid-template-columns: 1fr; }
    .form-grid { grid-template-columns: 1fr; }
    .entry-top { flex-direction: column; }
    .entry-actions { flex-direction: row; flex-wrap: wrap; }
  }
</style>
</head>
<body>

<!-- SETTINGS MODAL -->
<div class="modal-bg" id="settingsModal" style="display:none;">
  <div class="modal">
    <div class="modal-title">⚙ Settings</div>
    <div class="modal-desc">
      Paste your Anthropic API key to unlock AI-powered outreach drafting.<br>
      Your key is saved only in your browser — it never leaves your device.
    </div>
    <label class="modal-label">Anthropic API Key</label>
    <input type="password" id="apiKeyInput" placeholder="sk-ant-..." />
    <div class="modal-hint">Get yours at console.anthropic.com → API Keys</div>
    <div class="modal-actions">
      <button class="btn-primary" onclick="saveApiKey()">SAVE KEY</button>
      <button class="btn-ghost" onclick="closeSettings()">CANCEL</button>
      <button class="btn-ghost" onclick="clearApiKey()" style="margin-left:auto;color:var(--red);border-color:#ff445533;">CLEAR KEY</button>
    </div>
  </div>
</div>

<!-- HEADER -->
<header>
  <div>
    <div class="logo">
      <div class="logo-dot"></div>
      CT TRACKER
    </div>
    <div class="logo-sub">OPPORTUNITY · ACCOUNT · INTEL</div>
  </div>
  <div style="display:flex;align-items:center;gap:12px;">
    <button class="icon-btn" onclick="openSettings()" title="Settings" style="font-size:15px;width:30px;height:30px;">⚙</button>
    <div>
      <div class="clock" id="clock">00:00:00</div>
      <div class="clock-date" id="clockDate"></div>
    </div>
  </div>
</header>

<div class="wrap">

  <!-- STATS -->
  <div class="stats-grid" id="statsGrid"></div>

  <!-- CONTROLS -->
  <div class="controls">
    <div class="search-wrap">
      <span class="search-icon">⌕</span>
      <input type="text" id="searchInput" placeholder="Search handle, project, tag..." oninput="render()" />
    </div>
    <select id="statusFilter" onchange="render()" style="width:130px;">
      <option value="all">All Status</option>
      <option value="watching">Watching</option>
      <option value="reached out">Reached Out</option>
      <option value="in talks">In Talks</option>
      <option value="closed">Closed</option>
      <option value="passed">Passed</option>
    </select>
    <button class="btn-primary" onclick="toggleForm()">+ ADD ENTRY</button>
  </div>

  <!-- TABS -->
  <div class="tabs" id="tabsRow"></div>

  <!-- FORM -->
  <div id="formArea"></div>

  <!-- ENTRIES -->
  <div id="entriesArea"></div>

  <div style="text-align:center;color:var(--dim);font-size:9px;margin-top:40px;letter-spacing:0.12em;">
    CT TRACKER · DATA SAVED IN YOUR BROWSER · JONES X OPERATIONS
  </div>
</div>

<script>
// ── CONFIG ───────────────────────────────────────────
const CATS = {
  opportunity: { label:"Opportunity Radar",    icon:"◈", color:"#00e87a", desc:"Projects looking for people / collabs" },
  lowsignal:   { label:"Low Signal Accounts",  icon:"◉", color:"#ffab00", desc:"Low engagement — pitch your services"  },
  active:      { label:"Active Projects",      icon:"▲", color:"#38bdf8", desc:"Live projects with news & openings"    },
};
const STATUSES = ["watching","reached out","in talks","closed","passed"];
const STATUS_COLORS = {
  "watching":    "#607080",
  "reached out": "#ffab00",
  "in talks":    "#00e87a",
  "closed":      "#ff4455",
  "passed":      "#303840",
};
const PLATFORMS = ["CT (X)","Discord","Telegram","LinkedIn","Other"];

// ── STATE ────────────────────────────────────────────
let entries  = JSON.parse(localStorage.getItem("ct_entries") || "[]");
let pinned   = JSON.parse(localStorage.getItem("ct_pinned")  || "[]");
let activeTab = "all";
let showForm  = false;
let editId    = null;
let formData  = {};
const expanded = new Set();
const drafts   = {};

function save() {
  localStorage.setItem("ct_entries", JSON.stringify(entries));
  localStorage.setItem("ct_pinned",  JSON.stringify(pinned));
}

// ── CLOCK ────────────────────────────────────────────
function updateClock() {
  const n = new Date();
  document.getElementById("clock").textContent    = n.toLocaleTimeString("en-GB",{hour12:false});
  document.getElementById("clockDate").textContent = n.toLocaleDateString("en-GB",{day:"2-digit",month:"short",year:"numeric"});
}
updateClock(); setInterval(updateClock, 1000);

// ── SETTINGS ─────────────────────────────────────────
function openSettings() {
  const k = localStorage.getItem("ct_apikey") || "";
  document.getElementById("apiKeyInput").value = k ? "sk-ant-••••••••" : "";
  document.getElementById("settingsModal").style.display = "flex";
}
function closeSettings() { document.getElementById("settingsModal").style.display = "none"; }
function saveApiKey() {
  const v = document.getElementById("apiKeyInput").value.trim();
  if (v && !v.includes("••")) localStorage.setItem("ct_apikey", v);
  closeSettings();
  alert("✓ API key saved. AI drafting is now enabled.");
}
function clearApiKey() {
  localStorage.removeItem("ct_apikey");
  closeSettings();
  alert("API key cleared.");
}

// ── FORM ─────────────────────────────────────────────
function toggleForm(entry) {
  if (entry) {
    editId = entry.id; formData = {...entry}; showForm = true;
  } else if (showForm && !editId) {
    showForm = false; editId = null; formData = {};
  } else {
    showForm = true; editId = null;
    formData = { handle:"", projectName:"", category:"opportunity", platform:"CT (X)", status:"watching", notes:"", tags:"" };
  }
  render();
}

function buildForm() {
  const f = formData;
  return `
  <div class="form-card">
    <div class="form-title">// ${editId ? "EDIT ENTRY" : "NEW ENTRY"}</div>
    <div class="form-grid">
      <div class="form-field">
        <label>Handle (no @)</label>
        <input id="f_handle" value="${esc(f.handle||"")}" placeholder="cryptoproject" />
      </div>
      <div class="form-field">
        <label>Project Name</label>
        <input id="f_project" value="${esc(f.projectName||"")}" placeholder="Protocol / DAO name" />
      </div>
      <div class="form-field">
        <label>Category</label>
        <select id="f_cat">
          ${Object.entries(CATS).map(([k,v])=>`<option value="${k}"${f.category===k?" selected":""}>${v.icon} ${v.label}</option>`).join("")}
        </select>
      </div>
      <div class="form-field">
        <label>Platform</label>
        <select id="f_platform">
          ${PLATFORMS.map(p=>`<option value="${p}"${f.platform===p?" selected":""}>${p}</option>`).join("")}
        </select>
      </div>
      <div class="form-field">
        <label>Status</label>
        <select id="f_status">
          ${STATUSES.map(s=>`<option value="${s}"${f.status===s?" selected":""}>${s}</option>`).join("")}
        </select>
      </div>
      <div class="form-field">
        <label>Tags (comma separated)</label>
        <input id="f_tags" value="${esc(f.tags||"")}" placeholder="nft, defi, l2, hiring" />
      </div>
    </div>
    <div class="form-field">
      <label>Notes / Intel</label>
      <textarea id="f_notes" rows="3" style="resize:vertical;" placeholder="What did you observe? Any signals, context, reasons for tracking...">${esc(f.notes||"")}</textarea>
    </div>
    <div class="form-actions">
      <button class="btn-primary" onclick="submitForm()">SAVE ENTRY</button>
      <button class="btn-ghost" onclick="cancelForm()">CANCEL</button>
    </div>
  </div>`;
}

function submitForm() {
  const handle = document.getElementById("f_handle").value.trim();
  if (!handle) { alert("Handle is required."); return; }
  const now = Date.now();
  const existing = editId ? entries.find(x=>x.id===editId) : null;
  const e = {
    id:          editId || now,
    handle,
    projectName: document.getElementById("f_project").value.trim(),
    category:    document.getElementById("f_cat").value,
    platform:    document.getElementById("f_platform").value,
    status:      document.getElementById("f_status").value,
    notes:       document.getElementById("f_notes").value.trim(),
    tags:        document.getElementById("f_tags").value.trim(),
    createdAt:   existing ? existing.createdAt : now,
    updatedAt:   now,
  };
  entries = editId ? entries.map(x=>x.id===editId?e:x) : [e,...entries];
  save(); showForm=false; editId=null; formData={};
  render();
}
function cancelForm() { showForm=false; editId=null; formData={}; render(); }

// ── RENDER ───────────────────────────────────────────
function render() {
  renderStats();
  renderTabs();
  document.getElementById("formArea").innerHTML = showForm ? buildForm() : "";
  renderEntries();
}

function renderStats() {
  document.getElementById("statsGrid").innerHTML = Object.entries(CATS).map(([k,v])=>{
    const count = entries.filter(e=>e.category===k).length;
    const on = activeTab===k;
    return `<div class="stat-card" style="border-left-color:${v.color};${on?`border-color:${v.color}44;box-shadow:0 0 16px ${v.color}18`:""}" onclick="setTab('${k}')">
      <div class="stat-label" style="color:${v.color};">${v.icon} ${v.label}</div>
      <div class="stat-count" style="color:${v.color};">${count}</div>
      <div class="stat-desc">${v.desc}</div>
    </div>`;
  }).join("");
}

function renderTabs() {
  const tabs = [["all","◈","All","#607080"],...Object.entries(CATS).map(([k,v])=>[k,v.icon,v.label,v.color])];
  document.getElementById("tabsRow").innerHTML = tabs.map(([k,icon,label,color])=>{
    const on = activeTab===k;
    return `<button class="tab" style="${on?`background:${color}1a;border-color:${color}55;color:${color}`:"color:var(--muted)"}" onclick="setTab('${k}')">${icon} ${label}</button>`;
  }).join("");
}

function setTab(t) { activeTab = (activeTab===t && t!=="all") ? "all" : t; render(); }

function renderEntries() {
  const q  = document.getElementById("searchInput").value.toLowerCase();
  const sf = document.getElementById("statusFilter").value;
  let lis
