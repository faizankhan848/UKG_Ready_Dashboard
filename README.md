<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>UKG Ready Environments - In-Browser AI Copilot</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href="https://fonts.googleapis.com/css?family=Montserrat:400,700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    :root {
      --brand-green: #087c6a;
      --brand-teal: #19c9bc;
      --brand-yellow: #ffd700;
      --brand-bg: #f6faf8;
      --brand-dark: #073f37;
      --brand-grey: #e7f2f0;
      --card-shadow: 0 8px 32px #087c6a18;
      --border-radius: 28px;
      --transition: cubic-bezier(.61,.12,.77,.89);
      --transition-quick: cubic-bezier(.58,.21,.56,.82);
      --duration: .35s;
    }
    html, body {
      margin: 0; padding: 0;
      font-family: 'Montserrat', Arial, sans-serif;
      background: linear-gradient(120deg, #f6faf8 0%, #e7f2f0 100%);
      color: var(--brand-dark);
      min-height: 100vh;
      width: 100vw;
      box-sizing: border-box;
      -webkit-font-smoothing: antialiased;
      transition: background .4s var(--transition);
    }
    body.dark {
      background: linear-gradient(120deg,#1a2b2b 0%, #101e1e 100%);
      color: #f5f7fb;
    }
    .theme-toggle {
      position: fixed; top: 26px; right: 40px; z-index: 101;
      background: #fff;
      color: var(--brand-green);
      border-radius: 40px;
      border: 2px solid var(--brand-teal);
      font-size: 1.25em;
      box-shadow: 0 2px 10px #19c9bc20;
      padding: 10px 19px 10px 18px;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      outline: none;
      transition: background .18s, color .18s, box-shadow .17s;
      user-select: none;
    }
    .theme-toggle:active { transform: scale(0.96);}
    body.dark .theme-toggle {
      background: #0c1c1c;
      color: #19c9bc;
      border-color: #087c6a;
    }
    .powered-banner {
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(87deg, #19c9bc 0%, #087c6a 88%);
      color: #fff;
      font-weight: 900;
      font-size: 1.2em;
      letter-spacing: 1.5px;
      padding: 1.12em 0 1.1em 0;
      margin-bottom: 0.8em;
      border-bottom-left-radius: 56px;
      border-bottom-right-radius: 56px;
      box-shadow: 0 6px 24px #19c9bc16;
      position: relative;
      z-index: 100;
      animation: bannerDrop .8s var(--transition);
      user-select: none;
    }
    .powered-banner .fa-bolt {
      color: #ffd700;
      font-size: 1.55em;
      margin-right: 0.65em;
      animation: flash 1.4s infinite linear;
      filter: drop-shadow(0 0 8px #ffd70090);
    }
    @keyframes bannerDrop {
      from { opacity: 0; transform: translateY(-34px);}
      to   { opacity: 1; transform: none;}
    }
    @keyframes flash {
      0%,100% { opacity: 1;}
      50% { opacity: 0.55;}
    }
    .powered-banner .brand {
      color: #087c6a;
      background: #ffd700;
      margin-left: 0.7em;
      padding: 0.27em 1.25em;
      border-radius: 21px;
      font-size: 1.07em;
      font-weight: 900;
      letter-spacing: 2px;
      box-shadow: 0 2px 12px #ffd70035;
      border: 2.5px solid #fff4;
      text-shadow: 0 1px 6px #fff8;
      display: inline-block;
      position: relative;
      z-index: 1;
    }
    .container {
      background: #fff;
      border-radius: var(--border-radius);
      box-shadow: var(--card-shadow);
      padding: 2.2rem 2vw 1.3rem 2vw;
      margin: 38px 0 34px 0;
      width: 100vw;
      border: 1.5px solid #e7f2f0;
      box-sizing: border-box;
      animation: containerFadeIn 0.8s var(--transition);
      overflow-x: visible;
    }
    body.dark .container { background: #19302f; color: #f1ffff; border-color: #09453c;}
    .dashboard-title {
      color: var(--brand-green);
      font-size: 2em;
      font-weight: 900;
      letter-spacing: 0.03em;
      margin-bottom: 34px;
      text-align: center;
      animation: fadeInUp 0.8s var(--transition);
      background: linear-gradient(90deg, #087c6a, #19c9bc 60%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    body.dark .dashboard-title {
      color: #19c9bc;
      -webkit-text-fill-color: unset;
    }
    .tabs, .subtabs {
      display: flex;
      justify-content: center;
      gap: 0.7em;
      flex-wrap: wrap;
      margin-bottom: 0.8em;
      width: 100%;
      animation: tabFadeIn .5s;
      position: relative;
    }
    @keyframes tabFadeIn { from { opacity: 0; } to { opacity: 1; } }
    .tab-btn, .subtab-btn {
      background: #e7f2f0;
      color: var(--brand-green);
      font-size: 1.13em;
      font-weight: 700;
      padding: 13px 50px;
      border-radius: 14px 14px 0 0;
      border: none;
      cursor: pointer;
      box-shadow: 0 2px 10px #087c6a09;
      margin: 0 2.5px;
      outline: none;
      position: relative;
      overflow: hidden;
      transition: background .16s, color .14s, box-shadow .13s, transform .18s;
    }
    .tab-btn.active, .subtab-btn.active, .tab-btn:focus, .subtab-btn:focus {
      background: var(--brand-green);
      color: #fff;
      font-weight: 900;
      box-shadow: 0 7px 22px #087c6a12;
      transform: scale(1.09);
    }
    .tab-btn:not(.active):hover, .subtab-btn:not(.active):hover {
      background: #19c9bc;
      color: #fff;
      transform: scale(1.04);
    }
    .tab-underline {
      position: absolute;
      bottom: 0; left: 0; height: 3.5px;
      background: linear-gradient(90deg,#19c9bc 20%,#087c6a 80%);
      border-radius: 4px 4px 0 0;
      transition: left var(--duration) var(--transition), width var(--duration) var(--transition);
      z-index: 2;
      pointer-events: none;
    }
    .filter-bar {
      display: flex;
      gap: 1.1rem;
      align-items: center;
      justify-content: flex-end;
      margin-bottom: 1.3rem;
      padding: 0 1.5em;
      animation: fadeInUp 0.7s;
    }
    .filter-bar input, .filter-bar select {
      border-radius: 12px;
      border: none;
      padding: 0.72rem 1.08rem;
      font-size: 1.11rem;
      background: #e7f2f0;
      color: var(--brand-green);
      font-weight: 600;
      transition: box-shadow .13s, border .14s;
      box-shadow: 0 1px 4px #087c6a09;
      outline: none;
    }
    .filter-bar input:focus, .filter-bar select:focus {
      background: #fff;
      color: var(--brand-dark);
      border: 1.2px solid var(--brand-teal);
    }
    .table-scroll {
      width: 100%;
      overflow-x: auto;
      box-sizing: border-box;
    }
    table {
      width: 100%;
      min-width: 950px;
      border-collapse: collapse;
      background: #fff;
      font-size: 1.06rem;
      border-radius: 12px;
      box-shadow: 0 2px 13px #e7f2f0;
      overflow: visible;
      animation: tableIn 0.7s var(--transition);
      margin-bottom: 1.5em;
    }
    body.dark table { background: #16312f;}
    @keyframes tableIn { from { opacity: 0; transform: scaleX(0.97);} to   { opacity: 1; transform: none;} }
    th, td {
      padding: 0.89em 0.72em;
      text-align: center;
      border-bottom: 1px solid #e7f2f0;
    }
    th {
      background: #e7f2f0;
      color: var(--brand-green);
      font-size: 1.06rem;
      font-weight: 800;
      position: sticky;
      top: 0;
      z-index: 1;
      box-shadow: 0 2px 4px #087c6a10;
      letter-spacing: 0.07em;
      transition: background .2s;
    }
    body.dark th {
      background: #224040;
      color: #19c9bc;
      border-color: #19392f;
    }
    tbody tr {
      opacity: 0;
      animation: rowFadeIn .66s forwards var(--transition);
      will-change: opacity, transform;
    }
    tbody tr.animated {
      animation-delay: 0.06s;
    }
    @keyframes rowFadeIn { from { opacity: 0; transform: translateY(20px);} to   { opacity: 1; transform: none;} }
    tr:nth-child(even) { background: #f6faf8; }
    tr:hover { background: #e7f2f0; }
    body.dark tr:nth-child(even) { background: #182e2b; }
    body.dark tr:hover { background: #20423f; }
    .url-btn {
      display: inline-block;
      background: var(--brand-teal);
      color: #fff;
      border-radius: 7px;
      padding: 0.24em 0.85em;
      font-size: 1em;
      font-weight: 700;
      border: none;
      margin: 0.13em 0;
      text-decoration: none;
      transition: background .13s, color .13s, transform .11s;
      outline: none;
      position: relative;
      overflow: hidden;
    }
    .url-btn:after {
      content: '';
      position: absolute;
      left: 50%; top: 50%; width: 0; height: 0;
      background: #fff5;
      border-radius: 50%;
      transform: translate(-50%,-50%);
      transition: width .4s var(--transition), height .4s var(--transition);
      z-index: 0;
      pointer-events: none;
    }
    .url-btn:active:after {
      width: 180%;
      height: 500%;
    }
    .url-btn:hover, .url-btn:focus {
      background: var(--brand-green);
      color: #fff;
      transform: scale(1.06);
    }
    .copy-btn {
      cursor: pointer;
      color: var(--brand-teal);
      margin-left: 2px;
      outline: none;
      border: none;
      background: none;
      transition: color .13s, transform .1s;
      font-size: 1.09em;
      vertical-align: middle;
      position: relative;
    }
    .copy-btn:active {
      animation: ripple 0.3s;
      color: var(--brand-yellow);
    }
    @keyframes ripple {
      0% { transform: scale(1);}
      40% {transform: scale(1.17);}
      80% {color: var(--brand-yellow);}
      100% {transform: scale(1);}
    }
    .copy-btn:hover, .copy-btn:focus { color: var(--brand-green); transform: scale(1.13);}
    .tag {
      display: inline-block;
      padding: 0.12em 0.65em;
      border-radius: 9px;
      background: var(--brand-green);
      color: #fff;
      font-size: 1em;
      margin: 0.06em 0.12em;
      font-weight: 700;
      box-shadow: 0 1px 2px #087c6a23;
      letter-spacing: 0.32px;
      transition: background .15s;
    }
    .tag.au { background: #19c9bc; color: #fff; }
    .tag.eu { background: #ffd700; color: #1c3a37;}
    .tag.us { background: #746DFF; color: #fff;}
    .expand-toggle {
      cursor: pointer;
      color: var(--brand-teal);
      font-size: 1.08em;
      font-weight: 800;
      outline: none;
      border: none;
      background: none;
      transition: color .13s, transform .11s;
    }
    .expand-toggle:hover, .expand-toggle:focus {
      color: var(--brand-green);
      text-decoration: underline;
      transform: scale(1.11);
    }
    .collapse-content {
      display: none;
      font-size: 0.97em;
      text-align: left;
      background: #e7f2f0;
      border-radius: 9px;
      margin-top: 0.21em;
      margin-bottom: 0.08em;
      padding: 0.92em 1.15em;
      opacity: 0;
      transition: opacity .32s var(--transition);
      overflow-y: auto;
      max-height: 70vh;
      box-sizing: border-box;
      border: 1.5px solid #19c9bc22;
    }
    body.dark .collapse-content {
      background: #12322f;
      color: #c3fcff;
      border-color: #19c9bc44;
    }
    .collapse-content.open {
      display: block;
      opacity: 1;
      animation: detailsSlideIn .38s var(--transition);
    }
    @keyframes detailsSlideIn { from { opacity: 0; } to   { opacity: 1; } }
    .skeleton {
      height: 1.3em;
      background: linear-gradient(90deg,#e7f2f0 10%,#e0e8eb 60%,#e7f2f0 100%);
      border-radius: 5px;
      margin-bottom: 6px;
      animation: skeletonPulse 1.3s infinite linear;
    }
    @keyframes skeletonPulse { 0% {background-position: -80px;} 100% {background-position: 180px;} }
    .toast {
      position:fixed;
      bottom:32px;
      right:38px;
      background:#087c6a;
      color: #fff;
      padding:13px 28px;
      border-radius:11px;
      box-shadow:0 0 14px #087c6a30;
      z-index:1003;
      font-weight:800;
      opacity:0;
      pointer-events: none;
      font-size: 1.11em;
      transition:opacity .28s var(--transition),transform .2s var(--transition);
      transform: translateY(25px) scale(0.97);
      display: flex; align-items: center; gap: 12px;
    }
    .toast.show {
      opacity:1;
      pointer-events: auto;
      transform: none;
    }
    .toast .fa-check { color: #ffd700; }
    /* AI Floating Button */
    #ai-btn {
      position: fixed;
      bottom: 38px;
      right: 38px;
      z-index: 105;
      background: linear-gradient(120deg,#19c9bc 20%, #087c6a 80%);
      color: #fff;
      border: none;
      border-radius: 50%;
      width: 68px; height: 68px;
      box-shadow: 0 8px 34px #19c9bc38, 0 1.5px 10px #087c6a18;
      cursor: pointer;
      outline: none;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2em;
      font-weight: 800;
      transition: box-shadow .16s, background .15s, transform .14s;
      animation: aiButtonAppear 1s var(--transition);
    }
    #ai-btn:hover, #ai-btn:focus {
      background: linear-gradient(110deg,#ffd700 20%, #19c9bc 100%);
      color: #087c6a;
      box-shadow: 0 16px 44px #19c9bc44;
      transform: scale(1.09) rotate(-8deg);
    }
    @keyframes aiButtonAppear {
      from { opacity: 0; transform: translateY(60px) scale(0.8);}
      to   { opacity: 1; transform: none;}
    }
    #ai-btn .fa-robot {
      animation: aiBotWave 2.4s infinite alternate cubic-bezier(.78,.2,.39,1);
    }
    @keyframes aiBotWave { 0% { transform: rotate(-11deg);} 100% { transform: rotate(14deg);} }
    /* Copilot Panel */
    #ai-copilot {
      display: none;
      position: fixed;
      bottom: 108px;
      right: 42px;
      width: 380px;
      max-width: 97vw;
      max-height: 66vh;
      background: #fff;
      color: #222;
      border-radius: 24px 24px 16px 16px;
      box-shadow: 0 6px 38px #087c6a21;
      padding: 1.7em 1.1em 1.2em 1.1em;
      z-index: 200;
      flex-direction: column;
      animation: fadeInUpPanel .42s var(--transition);
    }
    body.dark #ai-copilot {
      background: #19302f;
      color: #d8fefc;
      border: 1.5px solid #19c9bc33;
    }
    @keyframes fadeInUpPanel { from { opacity: 0; transform: translateY(60px);} to {opacity:1;transform:none;} }
    #ai-copilot-header {
      font-weight: 900;
      color: var(--brand-green);
      font-size: 1.22em;
      letter-spacing: 0.8px;
      margin-bottom: 1.2em;
      display: flex; align-items: center; gap: 8px;
    }
    #ai-copilot-close {
      margin-left: auto;
      background: none;
      border: none;
      color: var(--brand-teal);
      font-size: 1.2em;
      cursor: pointer;
      transition: color .14s;
      outline: none;
    }
    #ai-copilot-close:hover { color: #e74c3c;}
    #ai-chat-messages {
      background: #e7f2f0;
      color: #145f52;
      border-radius: 12px;
      padding: 1em 0.7em 0.7em 0.9em;
      min-height: 70px;
      max-height: 28vh;
      overflow-y: auto;
      margin-bottom: 0.8em;
      font-size: 1.06em;
    }
    body.dark #ai-chat-messages {
      background: #203f3a;
      color: #c9fff6;
    }
    .ai-chat-msg { margin-bottom: 0.7em;}
    .ai-chat-msg.user { color: var(--brand-teal); font-weight: 800;}
    .ai-chat-msg.ai { color: var(--brand-green);}
    #ai-copilot-form {
      display: flex; align-items: center; gap: 0.6em;
      margin-top: 0.3em;
    }
    #ai-copilot-input {
      flex:1;
      border-radius: 8px;
      border: 1.2px solid #e7f2f0;
      padding: 0.62em;
      font-size: 1.08em;
      outline: none;
    }
    #ai-copilot-input:focus { border-color: var(--brand-teal);}
    #ai-copilot-send {
      background: var(--brand-teal);
      color: #fff;
      border: none;
      border-radius: 8px;
      padding: 0.61em 1.35em;
      font-size: 1.09em;
      font-weight: 800;
      cursor: pointer;
      transition: background .16s;
      outline: none;
    }
    #ai-copilot-send:hover { background: var(--brand-green);}
    #ai-copilot-suggest {
      font-size: 0.99em;
      color: #888;
      margin-top: 7px;
      font-style: italic;
      opacity: 0.88;
    }
    @media (max-width: 700px) {
      .dashboard-title {font-size: 1.2em;}
      .container {padding: 1.1em 1vw;}
      table {min-width: 600px;}
      .theme-toggle {right: 10px;}
      #ai-btn {right: 12px; bottom: 12px; width: 56px; height: 56px; font-size: 1.4em;}
      #ai-copilot {right: 0;left:0;width:97vw;}
    }
  </style>
</head>
<body>
  <button class="theme-toggle" id="themeToggle"><i class="fa fa-moon"></i> Theme</button>
  <div class="powered-banner">
    <i class="fa fa-bolt"></i>
    Powered by <span class="brand">Ready DevOps</span>
  </div>
  <div class="container">
    <div class="dashboard-title"><i class="fa fa-database"></i> UKG Ready Environments</div>
    <div class="tabs" id="tabs">
      <button id="tab" class="tab-btn active" type="button">PROD</button>
      <button id="tab-uat" class="tab-btn" type="button">UAT</button>
      <button id="tab-dev" class="tab-btn" type="button">DEV</button>
      <div id="tab-underline" class="tab-underline" style="width:0;"></div>
    </div>
    <div class="subtabs" id="prod-subtabs" style="display: flex;">
      <button id="subtab-ready1" class="tab-btn subtab-btn active" type="button">Ready 1.0</button>
      <button id="subtab-ready2" class="tab-btn subtab-btn" type="button">Ready 2.0</button>
      <button id="subtab-hcm" class="tab-btn subtab-btn" type="button">HCM</button>
    </div>
    <div class="filter-bar">
      <input type="text" id="searchInput" placeholder="🔍 Search: US, Middleware, DB01, etc..." aria-label="Search Pods">
      <select id="regionFilter" aria-label="Filter by region">
        <option value="">🌍 All Regions</option>
        <option value="us">US</option>
        <option value="au">AUS</option>
        <option value="eu">EU</option>
      </select>
    </div>
    <div class="table-scroll">
      <table id="envTable">
        <thead>
          <tr>
            <th>Pod</th>
            <th>Region</th>
            <th>Project ID</th>
            <th>CTS Project</th>
            <th>Secure URL</th>
            <th>Middleware</th>
            <th>SystemStat</th>
            <th>Direct Server Login</th>
            <th>Expand</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>
    </div>
  </div>
  <button id="ai-btn" title="Open AI Assistant"><i class="fa fa-robot"></i></button>
  <div id="ai-copilot">
    <div id="ai-copilot-header"><i class="fa fa-robot"></i> AI Copilot
      <button id="ai-copilot-close" aria-label="Close AI"><i class="fa fa-xmark"></i></button>
    </div>
    <div id="ai-chat-messages"></div>
    <form id="ai-copilot-form">
      <input id="ai-copilot-input" autocomplete="off" placeholder="Ask or command anything..." />
      <button id="ai-copilot-send" type="submit"><i class="fa fa-paper-plane"></i></button>
    </form>
    <div id="ai-copilot-suggest">
      Try: "Show all AUS pods", "Expand all", "Copy all Secure URLs", "Pods missing Middleware"
    </div>
  </div>
  <div id="toast" class="toast"><i class="fa fa-check"></i> Copied!</div>
<script>
// ======= (replace with your real data for production) =======
const prodDataHCM = [
  {
    pod: "HCM PRD",
    region: "us",
    project_id: "gcp-cust01",
    cts: "Not Required", // fill if any
    secure_url: "https://prd01-hcm01.prd.mykronos.com/ta/admin.login",
    middleware: "https://prd01-mws01.prd.mykronos.com/ta/admin.login",
    systemstat: "https://prd01-hcm01.prd.mykronos.com/ta/systemstat/",
    hrt: "https://cust01-hrt01.oss.mykronos.com/ta/Admin.login?srv=c1prd01hc01ap02.int.prd.mykronos.com&NoRedirect=1",
    details: {
      database: [
        "DB Listener: c1prd01hc01dl01",
        "DB 1: c1prd01hc01db01 (us-east1-c, Primary)",
        "DB 2: c1prd01hc01db02 (us-east1-d)",
        "DB 3: c1prd01hc01db03 (us-east1-b)",
        "DB 4: c1prd01hc01db04 (us-central1-c, DR)"
      ].join("; "),
      hazelcast: [
        "cust01-prd01-ins01-hcm01-dmc-5",
        "cust01-prd01-ins01-hcm01-dmc-6"
      ].join(", "),
      nginx_ap: [
        "AP01: c1prd01hc01ap01",
        "AP*: c1prd01hc01ap13",
        "Nginx: cust01-prd01-ins01-hc01-ap-ilb-07",
        "cust01-prd01-ins01-hc01-ap-ilb-08"
      ].join("; "),
      nginx_mw: [
        "MW01: c1prd01hc01mw01",
        "MW*: c1prd01hc01mw10",
        "Nginx: cust01-prd01-ins01-hc01-mw-ilb-07",
        "cust01-prd01-ins01-hc01-mw-ilb-08"
      ].join("; "),
      scheduler: "us-central1",
      talisker: "",
      talisker_url: "",
      shared_path: "\\\\win.mykronos.com\\prd01\\hcm-app\\SharedFiles",
      data_export: "",
    }
  },
  {
    pod: "HCM STG",
    region: "us",
    project_id: "gcp-cust01",
    cts: "Not Required",
    secure_url: "https://stg01-hcm01.stg.mykronos.com/ta/admin.login",
    middleware: "https://stg01-mws01.stg.mykronos.com/ta/admin.login",
    systemstat: "https://stg01-hcm01.stg.mykronos.com/ta/systemstat/",
    hrt: "https://cust01-hrt01.oss.mykronos.com/ta/Admin.login?srv=c1stg01hc01ap01.int.stg.mykronos.com&NoRedirect=1",
    details: {
      database: [
        "DB Listener: c1stg01hc01dl01",
        "DB 1: c1stg01hc01db04",
        "DB 2: c1stg01hc01db05",
        "DB 3: c1stg01hc01db06"
      ].join("; "),
      hazelcast: [
        "cust01-stg01-ins01-hcm01-dmc-10",
        "cust01-stg01-ins01-hcm01-dmc-11"
      ].join(", "),
      nginx_ap: [
        "AP01: c1stg01hc01ap01",
        "AP*: c1stg01hc01ap02",
        "Nginx: cust01-stg01-ins01-hc01-ap-ilb-05",
        "cust01-stg01-ins01-hc01-ap-ilb-06"
      ].join("; "),
      nginx_mw: [
        "MW01: c1stg01hc01mw01",
        "MW*: c1stg01hc01mw02",
        "Nginx: cust01-stg01-ins01-hc01-mw-ilb-05",
        "cust01-stg01-ins01-hc01-mw-ilb-06"
      ].join("; "),
      scheduler: "us-central1",
      talisker: "",
      talisker_url: "",
      shared_path: "\\\\cust01-stg01-sfs01-hcm-app.int.oss.mykronos.com\\stg01_hcm_app\\SharedFiles",
      data_export: "",
    }
  },
  {
    pod: "HCM CFN",
    region: "us",
    project_id: "gcp-kcfn01",
    cts: "Not Required",
    secure_url: "https://cfn02-hcm01.cfn.mykronos.com/ta/admin.login",
    middleware: "https://cfn02-mws01.cfn.mykronos.com/ta/admin.login",
    systemstat: "https://cfn02-hcm01.cfn.mykronos.com/ta/systemstat",
    hrt: "https://kcfn02-hrt01.oss.mykronos.com/ta/Admin.login?srv=x1cfn02hc01ap02.int.cfn.mykronos.com&NoRedirect=1",
    details: {
      database: [
        "DB Listener: x1cfn02hc01dl01",
        "DB 1: x1cfn02hc01db01",
        "DB 2: x1cfn02hc01db02",
        "DB 3: x1cfn02hc01db03",
        "DB 4: c1prd01hc01db04 (us-central1)"
      ].join("; "),
      hazelcast: [
        "kcfn01-cfn02-ins01-hcm01-dmc-11235",
        "kcfn01-cfn02-ins01-hcm01-dmc-11236"
      ].join(", "),
      nginx_ap: [
        "AP01: x1cfn02hc01ap01",
        "AP*: x1cfn02hc01ap02",
        "Nginx: kcfn01-cfn02-ins01-hc01-ap-ilb-03"
      ].join("; "),
      nginx_mw: [
        "MW01: x1cfn02hc01mw01",
        "MW*: x1cfn02hc01mw02",
        "Nginx: kcfn01-cfn02-ins01-hc01-mw-ilb-03"
      ].join("; "),
      scheduler: "us-central1",
      talisker: "",
      talisker_url: "",
      shared_path: "\\\\kcfn01-cfn02-sfs01-hcm-app.int.oss.mykronos.com\\cfn02_hcm_app\\SharedFiles",
      data_export: "",
    }
  }
];

const devData = [ // [Full devData as in your previous code, omitted here for brevity]
  { pod: "US-1-DEV", region: "us", project_id: "rdy-dev01-eng01-1368", cts: "rdy-dev01-eng01-ts-3b01",
    secure_url: "https://secure1.us.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware1.us.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure1.us.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt01-use1.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd01e01co-ap01.int.rdy.ukg.dev",
    details: { database: "rd01e01co-db01", hazelcast: "rdy-d01-eng01-hcc-app01", nginx_ap: "rd01e01co-ap01", nginx_mw: "rd01e01co-mw01", scheduler: "rdy-d01-eng01-sch-app01", talisker: "rdy-d01-eng01-idp-app01", talisker_url: "https://login1.us.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd01e01\\core\\SharedFiles", data_export: "rdy-d01-eng01-det-app01" }
  },
{ pod: "US-2-DEV", region: "us", project_id: "rdy-dev01-eng02-5092", cts: "rdy-dev01-eng02-ts-0d2e",
    secure_url: "https://secure2.us.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware2.us.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure2.us.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt01-use1.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd01e02co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd01e02co-db01", hazelcast: "rdy-d01-eng02-hcc-app01", nginx_ap: "rd01e02co-ap01", nginx_mw: "rd01e02co-mw01", scheduler: "rdy-d01-eng02-sch-app01", talisker: "rdy-d01-eng02-idp-app01", talisker_url: "https://login2.us.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd01e02\\core\\SharedFiles", data_export: "rdy-d01-eng02-det-app01"
    }
  },
  { pod: "US-3-DEV", region: "us", project_id: "rdy-dev01-eng03-3b52", cts: "rdy-dev01-eng03-ts-e7c4",
    secure_url: "https://secure3.us.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware3.us.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure3.us.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt01-use1.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd01e03co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd01e03co-db01", hazelcast: "rdy-d01-eng03-hcc-app01", nginx_ap: "rd01e03co-ap01", nginx_mw: "rd01e03co-mw01", scheduler: "rdy-d01-eng03-sch-app01", talisker: "rdy-d01-eng03-idp-app01", talisker_url: "https://login3.us.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd01e03\\core\\SharedFiles", data_export: "rdy-d01-eng03-det-app01"
    }
  },
  { pod: "US-4-DEV", region: "us", project_id: "rdy-dev01-eng04-03c6", cts: "rdy-dev01-eng04-ts-4ce9",
    secure_url: "https://secure4.us.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware4.us.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure4.us.rdy.ukg.dev/ta/systemstat/",
    hrt: "https://hrt01-use1.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd01e04co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd01e04co-db01", hazelcast: "rdy-d01-eng04-hcc-app01", nginx_ap: "rd01e04co-ap01", nginx_mw: "rd01e04co-mw01", scheduler: "rdy-d01-eng04-sch-app01", talisker: "rdy-d01-eng04-idp-app01", talisker_url: "https://login4.us.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd01e04\\core\\SharedFiles", data_export: "rdy-d01-eng04-det-app01"
    }
  },
  { pod: "US-5-DEV", region: "us", project_id: "rdy-dev01-eng05-f21e", cts: "rdy-dev01-eng05-ts-093a",
    secure_url: "https://secure5.us.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware5.us.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure5.us.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt01-use1.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd01e05co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd01e05co-db01", hazelcast: "rdy-d01-eng05-hcc-app01", nginx_ap: "rd01e05co-ap01", nginx_mw: "rd01e05co-mw01", scheduler: "rdy-d01-eng05-sch-app01", talisker: "rdy-d01-eng05-idp-app01", talisker_url: "https://login5.us.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd01e05\\core\\SharedFiles", data_export: "rdy-d01-eng05-det-app01"
    }
  },
  { pod: "US-9-DEV", region: "us", project_id: "rdy-dev01-eng09-6ecd", cts: "rdy-dev01-eng09-ts-5ce5",
    secure_url: "https://secure9.us.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware9.us.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure9.us.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt01-use1.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd01e09co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd01e09co-db01", hazelcast: "rdy-d01-eng09-hcc-app01", nginx_ap: "rd01e09co-ap01", nginx_mw: "rd01e09co-mw01", scheduler: "rdy-d01-eng09-sch-app01", talisker: "rdy-d01-eng09-idp-app01", talisker_url: "https://login9.us.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd01e09\\core\\SharedFiles", data_export: "rdy-d01-eng09-det-app01"
    }
  },
  { pod: "US-10-DEV", region: "us", project_id: "rdy-dev01-eng10-0309", cts: "rdy-dev01-eng10-ts-a192",
    secure_url: "https://secure10.us.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware10.us.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure10.us.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt01-use1.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd01e10co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd01e10co-db01", hazelcast: "rdy-d01-eng10-hcc-app01", nginx_ap: "rd01e10co-ap01", nginx_mw: "rd01e10co-mw01", scheduler: "rdy-d01-eng10-sch-app01", talisker: "rdy-d01-eng10-idp-app01", talisker_url: "https://login10.us.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd01e10\\core\\SharedFiles", data_export: "rdy-d01-eng10-det-app01"
    }
  },
  // AU
  { pod: "AU-1-DEV", region: "au", project_id: "rdy-dev03-eng01-08fa", cts: "rdy-dev03-eng01-ts-31fa",
    secure_url: "https://secure1.au.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware1.au.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure1.au.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt03-aue1.rss.rdy.ukg.dev/ta/admin.login?NoRedirect=1&srv=rd03e01co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd03e01co-db01", hazelcast: "rdy-d03-eng01-hcc-app01", nginx_ap: "rd03e01co-ap01", nginx_mw: "rd03e01co-mw01", scheduler: "rdy-d03-eng01-sch-app01", talisker: "rdy-d03-eng01-idp-app01", talisker_url: "https://login1.au.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd03e01\\core\\SharedFiles", data_export: "rdy-d03-eng01-det-app01"
    }
  },
  { pod: "AU-2-DEV", region: "au", project_id: "rdy-dev03-eng02-8244", cts: "rdy-dev03-eng02-ts-94ee",
    secure_url: "https://secure2.au.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware2.au.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure2.au.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt03-aue1.rss.rdy.ukg.dev/ta/admin.login?NoRedirect=1&srv=rd03e02co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd03e02co-db01", hazelcast: "rdy-d03-eng02-hcc-app01", nginx_ap: "rd03e02co-ap01", nginx_mw: "rd03e02co-mw01", scheduler: "rdy-d03-eng02-sch-app01", talisker: "rdy-d03-eng02-idp-app01", talisker_url: "https://login2.au.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd03e02\\core\\SharedFiles", data_export: "rdy-d03-eng02-det-app01"
    }
  },
  { pod: "AU-3-DEV", region: "au", project_id: "rdy-dev03-eng03-6940", cts: "rdy-dev03-eng03-ts-d616",
    secure_url: "https://secure3.au.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware3.au.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure3.au.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt03-aue1.rss.rdy.ukg.dev/ta/admin.login?NoRedirect=1&srv=rd03e03co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd03e03co-db01", hazelcast: "rdy-d03-eng03-hcc-app01", nginx_ap: "rd03e03co-ap01", nginx_mw: "rd03e03co-mw01", scheduler: "rdy-d03-eng03-sch-app01", talisker: "rdy-d03-eng03-idp-app01", talisker_url: "https://login3.au.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd03e03\\core\\SharedFiles", data_export: "rdy-d03-eng03-det-app01"
    }
  },
  { pod: "AU-4-DEV", region: "au", project_id: "rdy-dev03-eng04-b2c6", cts: "rdy-dev03-eng04-ts-4e98",
    secure_url: "https://secure4.au.rdy.ukg.dev/ta/admin.login",
    middleware: "https://middleware4.au.rdy.ukg.dev/ta/admin.login",
    systemstat: "https://secure4.au.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt03-aue1.rss.rdy.ukg.dev/ta/admin.login?NoRedirect=1&srv=rd03e04co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd03e04co-db01", hazelcast: "rdy-d03-eng04-hcc-app01", nginx_ap: "rd03e04co-ap01", nginx_mw: "rd03e04co-mw01", scheduler: "rdy-d03-eng04-sch-app01", talisker: "rdy-d03-eng04-idp-app01", talisker_url: "https://login4.au.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd03e04\\core\\SharedFiles", data_export: "rdy-d03-eng04-det-app01"
    }
  },
  // EU
  { pod: "EU-1-DEV", region: "eu", project_id: "rdy-dev04-eng01-b4ca", cts: "rdy-dev04-eng01-ts-943c",
    secure_url: "https://secure1.eu.rdy.ukg.dev/ta/admin.login",
    middleware: "",
    systemstat: "https://secure1.eu.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt04-euw3.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd04e01co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd04e01co-db01", hazelcast: "rdy-d04-eng01-hcc-app01", nginx_ap: "rd04e01co-ap01", nginx_mw: "rd04e01co-mw01", scheduler: "rdy-d04-eng01-sch-app01", talisker: "rdy-d04-eng01-idp-app01", talisker_url: "https://login1.eu.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd04e01\\core\\SharedFiles", data_export: "rdy-d04-eng01-det-app01"
    }
  },
  { pod: "EU-2-DEV", region: "eu", project_id: "rdy-dev04-eng02-7b45", cts: "rdy-dev04-eng02-ts-a8cf",
    secure_url: "https://secure2.eu.rdy.ukg.dev/ta/admin.login",
    middleware: "",
    systemstat: "https://secure2.eu.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt04-euw3.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd04e02co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd04e02co-db01", hazelcast: "rdy-d04-eng02-hcc-app01", nginx_ap: "rd04e02co-ap01", nginx_mw: "rd04e02co-mw01", scheduler: "rdy-d04-eng02-sch-app01", talisker: "rdy-d04-eng02-idp-app01", talisker_url: "https://login2.eu.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd04e02\\core\\SharedFiles", data_export: "rdy-d04-eng02-det-app01"
    }
  },
  { pod: "EU-3-DEV", region: "eu", project_id: "rdy-dev04-eng03-1d80", cts: "rdy-dev04-eng03-ts-bb73",
    secure_url: "https://secure3.eu.rdy.ukg.dev/ta/admin.login",
    middleware: "",
    systemstat: "https://secure3.eu.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt04-euw3.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd04e03co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd04e03co-db01", hazelcast: "rdy-d04-eng03-hcc-app01", nginx_ap: "rd04e03co-ap01", nginx_mw: "rd04e03co-mw01", scheduler: "rdy-d04-eng03-sch-app01", talisker: "rdy-d04-eng03-idp-app01", talisker_url: "https://login3.eu.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd04e03\\core\\SharedFiles", data_export: "rdy-d04-eng03-det-app01"
    }
  },
  { pod: "EU-4-DEV", region: "eu", project_id: "rdy-dev04-eng04-57c1", cts: "rdy-dev04-eng04-ts-2de2",
    secure_url: "https://secure4.eu.rdy.ukg.dev/ta/admin.login",
    middleware: "",
    systemstat: "https://secure4.eu.rdy.ukg.dev/ta/systemstat",
    hrt: "https://hrt04-euw3.rss.rdy.ukg.dev/ta/Admin.login?NoRedirect=1&srv=rd04e04co-ap01.int.rdy.ukg.dev",
    details: {
      database: "rd04e04co-db01", hazelcast: "rdy-d04-eng04-hcc-app01", nginx_ap: "rd04e04co-ap01", nginx_mw: "rd04e04co-mw01", scheduler: "rdy-d04-eng04-sch-app01", talisker: "rdy-d04-eng04-idp-app01", talisker_url: "https://login4.eu.rdy.ukg.dev/login", shared_path: "\\\\dev.corp.ukg.com\\rd04e04\\core\\SharedFiles", data_export: "rdy-d04-eng04-det-app01"
    }
  }
  
];

const uatData = [
 {
    pod: "UAT2", region: "us", project_id: "rdy-cus01-cst02-0f48", css: "rdy-cus01-css-npr01-wf02-d412", cts: "rdy-cus01-npr02-ts-d366",
    datacenter: "us-east4", secure_url: "https://uat2.saashr.com/ta/Admin.login", middleware: "https://uatmw2.saashr.com/ta/Admin.login",
    systemstat: "https://uat2.saashr.com/ta/systemstat", hrt: "https://hrt-use4.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc01n02co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c01-rss01-hrt-app11", ap01: "rc01n02co-ap01", ap02: "rc01n02co-ap02", mw01: "rc01n02co-mw01", mw02: "rc01n02co-mw02", mw03: "rc01n02co-mw03",
      db: "rc01n02co-db01", hazelcast: "rdy-c01-npr02-hcc-app01", scheduler: "rdy-c01-npr02-sch-app01", det: "rdy-c01-npr02-det-app01.int.rdy.ukg.net",
      dfs: "rc01n02fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc01n02\\core\\sharedfiles", talisker_url: "https://uatlogin2.saashr.com",
      talisker_node: "rdy-c01-npr02-idp-app01", smtp: "rdy-c01-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT3", region: "us", project_id: "rdy-cus01-cst03-6abb", css: "rdy-cus01-css-npr01-wf03-1d90", cts: "rdy-cus01-npr03-ts-e552",
    datacenter: "us-west4", secure_url: "https://uat3.saashr.com/ta/Admin.login", middleware: "https://uatmw3.saashr.com/ta/Admin.login",
    systemstat: "https://uat3.saashr.com/ta/systemstat", hrt: "https://hrt01-usw4.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc01n03co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c01-rss01-hrt-app41", ap01: "rc01n03co-ap01", ap02: "rc01n03co-ap02", mw01: "rc01n03co-mw01", mw02: "rc01n03co-mw02", mw03: "rc01n03co-mw03",
      db: "rc01n03co-db01", hazelcast: "rdy-c01-npr03-hcc-app01", scheduler: "rdy-c01-npr03-sch-app01", det: "rdy-c01-npr03-det-app01.int.rdy.ukg.net",
      dfs: "rc01n03fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc01n03\\core\\sharedfiles", talisker_url: "https://uatlogin3.saashr.com",
      talisker_node: "rdy-c01-npr03-idp-app01", smtp: "rdy-c01-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT4", region: "us", project_id: "rdy-cus01-cst04-3f3a", css: "rdy-cus01-css-npr01-wf04-1cc1", cts: "rdy-cus01-npr04-ts-2e2b",
    datacenter: "us-west4", secure_url: "https://uat4.saashr.com/ta/Admin.login", middleware: "https://uatmw4.saashr.com/ta/Admin.login",
    systemstat: "https://uat4.saashr.com/ta/systemstat", hrt: "https://hrt01-usw4.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc01n04co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c01-rss01-hrt-app41", ap01: "rc01n04co-ap01", ap02: "rc01n04co-ap02", mw01: "rc01n04co-mw01", mw02: "rc01n04co-mw02", mw03: "rc01n04co-mw03",
      db: "rc01n04co-db01", hazelcast: "rdy-c01-npr04-hcc-app01", scheduler: "rdy-c01-npr04-sch-app01", det: "rdy-c01-npr04-det-app01.int.rdy.ukg.net",
      dfs: "rc01n04fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc01n04\\core\\sharedfiles", talisker_url: "https://uatlogin4.saashr.com",
      talisker_node: "rdy-c01-npr04-idp-app01", smtp: "rdy-c01-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT5", region: "us", project_id: "rdy-cus01-cst05-0d1b", css: "rdy-cus01-css-npr01-wf05-33b4", cts: "rdy-cus01-npr05-ts-3c08",
    datacenter: "us-west1", secure_url: "https://uat5.saashr.com/ta/admin.login", middleware: "https://uatmw5.saashr.com/ta/admin.login",
    systemstat: "https://uat5.saashr.com/ta/systemstat/", hrt: "https://hrt01-usw1.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc01n05co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c01-rss01-hrt-app31", ap01: "rc01n05co-ap01", ap02: "rc01n05co-ap02", mw01: "rc01n05co-mw01", mw02: "rc01n05co-mw02", mw03: "rc01n05co-mw03",
      db: "rc01n05co-db01", hazelcast: "rdy-c01-npr05-hcc-app01", scheduler: "rdy-c01-npr05-sch-app01", det: "rdy-c01-npr05-det-app01.int.rdy.ukg.net",
      dfs: "rc01n05fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc01n05\\core\\sharedfiles", talisker_url: "https://uatlogin5.saashr.com",
      talisker_node: "rdy-c01-npr05-idp-app01", smtp: "rdy-c01-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT6", region: "us", project_id: "rdy-cus01-cst06-b815", css: "rdy-cus01-css-npr01-wf06-5f91", cts: "rdy-cus01-npr06-ts-0243",
    datacenter: "us-central1", secure_url: "https://uat6.saashr.com/ta/Admin.login", middleware: "https://uatmw6.saashr.com/ta/Admin.login",
    systemstat: "https://uat6.saashr.com/ta/systemstat", hrt: "https://rdy-usc1-hrt01.rss.mykronos.com/ta/Admin.login?NoRedirect=1&srv=rc01n06co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c01-npr06-idp-app01", ap01: "rc01n06co-ap01", ap02: "rc01n06co-ap02", mw01: "rc01n06co-mw01", mw02: "rc01n06co-mw02", mw03: "rc01n06co-mw03",
      db: "rc01n06co-db01", hazelcast: "rdy-c01-npr06-hcc-app01", scheduler: "rdy-c01-npr06-sch-app01", det: "rdy-c01-npr06-det-app01.int.rdy.ukg.net",
      dfs: "rc01n06fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc01n06\\core\\sharedfiles", talisker_url: "https://uatlogin6.saashr.com",
      talisker_node: "rdy-c01-npr06-idp-app01", smtp: "rdy-c01-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT8", region: "us", project_id: "rdy-cus01-cst08-8edb", css: "rdy-cus01-css-npr01-wf08-46e2", cts: "rdy-cus01-npr08-ts-fe20",
    datacenter: "us-central1", secure_url: "https://uat8.saashr.com/ta/Admin.login", middleware: "https://uatmw8.saashr.com/ta/Admin.login",
    systemstat: "https://uat8.saashr.com/ta/systemstat", hrt: "https://rdy-usc1-hrt01.rss.mykronos.com/ta/Admin.login?NoRedirect=1&srv=rc01n08co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c01-npr08-idp-app01", ap01: "rc01n08co-ap01", ap02: "rc01n08co-ap02", mw01: "rc01n08co-mw01", mw02: "rc01n08co-mw02", mw03: "rc01n08co-mw03",
      db: "rc01n08co-db01", hazelcast: "rdy-c01-npr08-hcc-app01", scheduler: "rdy-c01-npr08-sch-app01", det: "rdy-c01-npr08-det-app01.int.rdy.ukg.net",
      dfs: "rc01n08fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc01n08fs\\core\\sharedfiles", talisker_url: "https://uatlogin8.saashr.com",
      talisker_node: "rdy-c01-npr08-idp-app01", smtp: "rdy-c01-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT9", region: "us", project_id: "rdy-cus01-cst09-9f74", css: "rdy-cus01-css-npr01-wf09-ac2b", cts: "rdy-cus01-npr09-ts-948c",
    datacenter: "us-east4", secure_url: "https://uat9.saashr.com/ta/Admin.login", middleware: "https://uatmw9.saashr.com/ta/Admin.login",
    systemstat: "https://uat9.saashr.com/ta/systemstat/", hrt: "https://hrt01-use4.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc01n09co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c01-npr09-idp-app01", ap01: "rc01n09co-ap01", ap02: "rc01n09co-ap02", mw01: "rc01n09co-mw01", mw02: "rc01n09co-mw02", mw03: "rc01n09co-mw03",
      db: "rc01n09co-db01", hazelcast: "rdy-c01-npr09-hcc-app01", scheduler: "rdy-c01-npr09-sch-app01", det: "rdy-c01-npr09-det-app01.int.rdy.ukg.net",
      dfs: "rc01n09fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc01n09\\core\\sharedfiles", talisker_url: "https://uatlogin9.saashr.com",
      talisker_node: "rdy-c01-npr09-idp-app01", smtp: "rdy-c01-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT10", region: "us", project_id: "rdy-cus01-cst10-e375", css: "rdy-cus01-npr10-css-8c9a", cts: "rdy-cus01-npr10-ts-555c",
    datacenter: "us-west4", secure_url: "https://uat10.saashr.com/ta/Admin.login", middleware: "https://uatmw10.saashr.com/ta/Admin.login",
    systemstat: "https://uat10.saashr.com/ta/systemstat/", hrt: "https://hrt01-usw4.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc01n10co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c01-npr10-idp-app01", ap01: "rc01n10co-ap01", ap02: "rc01n10co-ap02", mw01: "rc01n10co-mw01", mw02: "rc01n10co-mw02", mw03: "rc01n10co-mw03",
      db: "rc01n10co-db01", hazelcast: "rdy-c01-npr10-hcc-app01", scheduler: "rdy-c01-npr10-sch-app01", det: "rdy-c01-npr10-det-app01.int.rdy.ukg.net",
      dfs: "rc01n10fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc01n10\\core\\sharedfiles", talisker_url: "https://uatlogin10.saashr.com",
      talisker_node: "rdy-c01-npr10-idp-app01", smtp: "rdy-c01-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT60", region: "us", project_id: "rdy-cus01-cst60-388a", css: "rdy-cus01-css-npr01-wf60-2c05", cts: "rdy-cus01-npr60-ts-5206",
    datacenter: "us-central1", secure_url: "https://uat60.saashr.com/ta/admin.login", middleware: "https://uatmw60.saashr.com/ta/Admin.login",
    systemstat: "https://uat60.saashr.com/ta/systemstat", hrt: "https://rdy-usc1-hrt01.rss.mykronos.com/ta/Admin.login?NoRedirect=1&srv=rc01n60co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c01-npr60-idp-app01", ap01: "rc01n60co-ap01", ap02: "rc01n60co-ap02", mw01: "rc01n60co-mw01", mw02: "rc01n60co-mw02", mw03: "rc01n60co-mw03",
      db: "rc01n60co-db01", hazelcast: "rdy-c01-npr60-hcc-app01", scheduler: "rdy-c01-npr60-hcc-app01", det: "",
      dfs: "rc01n60fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc01n60\\core\\sharedfiles", talisker_url: "https://uatlogin60.saashr.com",
      talisker_node: "rdy-c01-npr60-idp-app01", smtp: "rdy-c01-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT AUS", region: "au", project_id: "rdy-cus03-cst01-b398", css: "rdy-cus03-css-npr01-wf01-ccc0", cts: "rdy-c03-npr01-ts-ff0e",
    datacenter: "australia-southeast2", secure_url: "https://uat.workforceready.com.au/ta/admin.login", middleware: "https://uatmw.workforceready.com.au/ta/admin.login",
    systemstat: "https://uat.workforceready.com.au/ta/systemstat", hrt: "https://hrt03-aue2.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc03n01co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c03-npr01-idp-app01", ap01: "rc03n01co-ap01", ap02: "rc03n01co-ap02", mw01: "rc03n01co-mw01", mw02: "rc03n01co-mw02", mw03: "rc03n01co-mw03",
      db: "rc03n01co-db01", hazelcast: "rdy-c03-npr01-hcc-app01", scheduler: "rdy-c03-npr01-sch-app01", det: "rdy-c03-npr01-det-app01.int.rdy.ukg.net",
      dfs: "w03n01sf01-ap01.int.oss.mykronos.com", shared_path: "\\\\win.mykronos.com\\rc03n01\\core\\sharedfiles", talisker_url: "https://uatlogin.workforceready.com.au",
      talisker_node: "rdy-c03-npr01-idp-app01", smtp: "rdy-c03-oss01-mta-app.int.oss.mykronos.com"
    }
  },
  {
    pod: "UAT EU", region: "eu", project_id: "rdy-cus04-cst01-6766", css: "rdy-cus04-npr01-css-5674", cts: "rdy-c04-npr01-ts-26bc",
    datacenter: "europe-west4", secure_url: "https://uat.ukgready.eu/ta/admin.login", middleware: "https://uatmw.ukgready.eu/ta/systemstat",
    systemstat: "https://uat.ukgready.eu/ta/systemstat", hrt: "https://hrt04-euw4.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc04n01co-ap01.int.rdy.ukg.net",
    details: {
      hrt_node: "rdy-c04-npr01-idp-app01", ap01: "rc04n01co-ap01", ap02: "rc04n01co-ap02", mw01: "rc04n01co-mw01", mw02: "rc04n01co-mw02", mw03: "rc04n01co-mw03",
      db: "rc04n01co-db01", hazelcast: "rdy-c04-npr01-hcc-app01", scheduler: "rdy-c04-npr01-sch-app01", det: "rdy-c04-npr01-det-app01.int.rdy.ukg.net",
      dfs: "rc04n01fs-ap01.int.rdy.ukg.net", shared_path: "\\\\win.mykronos.com\\rc04n01\\core\\sharedfiles", talisker_url: "https://uatlogin.ukgready.eu",
      talisker_node: "rdy-c04-npr01-idp-app01", smtp: "rdy-c04-oss01-mta-app.int.oss.mykronos.com"
    }
  }

];
// Ready 1.0 - EXAMPLE ONLY, update these pods as needed
const prodDataReady1 = [
{
    pod: "POD2",
    region: "us",
    project_id: "rdy-cus01-css-prd01-wf02-d00d",
    cts: "rdy-cus-ts-usa01-prd02-2f6d",
    secure_url: "https://secure2.saashr.com/ta/admin.login",
    middleware: "https://middleware2.saashr.com",
    systemstat: "https://secure2.saashr.com/ta/systemstat",
    hrt: "https://kwfr01-hrt01.oss.mykronos.com/ta/admin.login?NoRedirect=1&srv=w01p01wf02-mw01.int.prd.mykronos.com",
    details: {
      database: "w01p01wf02-db03 (us-east1-b); w01p01wf02-db04 (us-central1-a); w01p01wf02-db05 (us-east1-c Primary); w01p01wf02-db06 (us-east1-d)",
      hazelcast: "kwfr01-prd01-wfr02-hc05, kwfr01-prd01-wfr02-hc06",
      nginx_ap: "w01p01wf02-ap01, w01p01wf02-ap56",
      nginx_mw: "w01p01wf02-mw01, w01p01wf02-mw18",
      scheduler: "kwfr01-prd01-wfr02-se09 (4), kwfr01-prd01-wfr02-se10 (4), kwfr01-prd01-wfr02-se11 (4), kwfr01-prd01-wfr02-se12 (4)",
      talisker: "kwfr01-prd01-wfr02-idp07, kwfr01-prd01-wfr02-idp08, kwfr01-prd01-wfr02-idp09",
      talisker_url: "https://login2.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\w01p01wf02b\\wf02-app\\sharedfiles",
      data_export: "kwfr01-prd01-wfr02-det-app01"
    }
  },
  {
    pod: "POD3",
    region: "us",
    project_id: "rdy-cus01-css-prd01-wf03-1c45",
    cts: "rdy-cus-ts-usa01-prd03-a8df",
    secure_url: "https://secure3.saashr.com/ta/admin.login",
    middleware: "https://middleware3.saashr.com",
    systemstat: "https://secure3.saashr.com/ta/systemstat/",
    hrt: "https://kwfr01-hrt01.oss.mykronos.com/ta/Admin.login?NoRedirect=1&srv=w01p01wf03-mw01.int.prd.mykronos.com",
    details: {
      database: "w01p01wf03-db03 (us-east1-c); w01p01wf03-db04 (us-central-c); w01p01wf03-db05 (us-east1-b Primary); w01p01wf03-db07 (us-east1-c)",
      hazelcast: "kwfr01-prd01-wfr03-hc05, kwfr01-prd01-wfr03-hc06",
      nginx_ap: "w01p01wf03-ap01, w01p01wf03-ap49",
      nginx_mw: "w01p01wf03-mw01, w01p01wf03-mw20",
      scheduler: "kwfr01-prd01-wfr03-se09 (4), kwfr01-prd01-wfr03-se10 (4), kwfr01-prd01-wfr03-se11 (4), kwfr01-prd01-wfr03-se12 (4)",
      talisker: "kwfr01-prd01-wfr03-idp07, kwfr01-prd01-wfr03-idp08, kwfr01-prd01-wfr03-idp09",
      talisker_url: "https://login3.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\w01p01wf03\\wf03-app\\SharedFiles",
      data_export: "kwfr01-prd01-wfr03-det-app01"
    }
  },
  {
    pod: "POD4",
    region: "us",
    project_id: "rdy-cus01-css-prd01-wf04-da4f",
    cts: "rdy-cus-ts-usa01-prd04-e080",
    secure_url: "https://secure4.saashr.com/ta/admin.login",
    middleware: "https://middleware4.saashr.com",
    systemstat: "https://secure4.saashr.com/ta/systemstat/",
    hrt: "https://kwfr01-hrt01.oss.mykronos.com/ta/Admin.login?NoRedirect=1&srv=w01p01wf04-mw01.int.prd.mykronos.com",
    details: {
      database: "w01p01wf04-db03 (us-east1-d); w01p01wf04-db04 (us-central1-a); w01p01wf04-db05 (us-east1-b Primary); w01p01wf04-db07 (us-east1-c)",
      hazelcast: "kwfr01-prd01-wfr04-hc05, kwfr01-prd01-wfr04-hc06",
      nginx_ap: "w01p01wf04-ap01, w01p01wf04-ap52",
      nginx_mw: "w01p01wf04-mw01, w01p01wf04-mw18",
      scheduler: "kwfr01-prd01-wfr04-se09 (4), kwfr01-prd01-wfr04-se10 (4), kwfr01-prd01-wfr04-se11 (4), kwfr01-prd01-wfr04-se12 (4)",
      talisker: "kwfr01-prd01-wfr04-idp07, kwfr01-prd01-wfr04-idp08, kwfr01-prd01-wfr04-idp09",
      talisker_url: "https://login4.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\w01p01wf4\\wf04-app\\SharedFiles",
      data_export: "kwfr01-prd01-wfr04-det-app01"
    }
  },
  {
    pod: "POD5",
    region: "us",
    project_id: "rdy-cus01-css-prd01-wf05-c098",
    cts: "rdy-cus-ts-usa01-prd05-f703",
    secure_url: "https://secure5.saashr.com/ta/admin.login",
    middleware: "https://middleware5.saashr.com",
    systemstat: "https://secure5.saashr.com/ta/systemstat/",
    hrt: "https://kwfr01-hrt01.oss.mykronos.com/ta/Admin.login?NoRedirect=1&srv=w01p01wf05-mw01.int.prd.mykronos.com",
    details: {
      database: "w01p01wf05-db02 (us-east1-c); w01p01wf05-db04 (us-central1-a); w01p01wf05-db05 (us-east1-c Primary); w01p01wf05-db06 (us-east1-d)",
      hazelcast: "kwfr01-prd01-wfr05-hc05, kwfr01-prd01-wfr05-hc06",
      nginx_ap: "w01p01wf05-ap01, w01p01wf05-ap30",
      nginx_mw: "w01p01wf05-mw01, w01p01wf05-mw14",
      scheduler: "kwfr01-prd01-wfr05-se08 (4), kwfr01-prd01-wfr05-se09 (4), kwfr01-prd01-wfr05-se10 (4)",
      talisker: "kwfr01-prd01-wfr05-idp07, kwfr01-prd01-wfr05-idp08, kwfr01-prd01-wfr05-idp09",
      talisker_url: "https://login5.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\w01p01wf05\\wf05-app\\SharedFiles",
      data_export: "kwfr01-prd01-wfr05-det-app01"
    }
  },
  {
    pod: "POD6",
    region: "us",
    project_id: "rdy-cus01-css-prd01-wf06-4aa1",
    cts: "rdy-cus-ts-usa01-prd06-8749",
    secure_url: "https://secure6.saashr.com/ta/admin.login",
    middleware: "https://middleware6.saashr.com",
    systemstat: "https://secure6.saashr.com/ta/systemstat",
    hrt: "https://kwfr01-hrt01.oss.mykronos.com/ta/Admin.login?NoRedirect=1&srv=w01p01wf06-mw01.int.prd.mykronos.com",
    details: {
      database: "w01p01wf06-db03 (us-east1-b); w01p01wf06-db04 (us-east1-c); w01p01wf06-db07 (us-east1-d); w01p01wf06-db08 (us-central1-a); w01p01wf06-db04; w01p01wf06-db15",
      hazelcast: "kwfr01-prd01-wfr06-hc05, kwfr01-prd01-wfr06-hc06",
      nginx_ap: "w01p01wf06-ap01, w01p01wf06-ap30",
      nginx_mw: "w01p01wf06-mw01, w01p01wf06-mw15",
      scheduler: "kwfr01-prd01-wfr06-se09, kwfr01-prd01-wfr06-se10, kwfr01-prd01-wfr06-se11, kwfr01-prd01-wfr06-se12",
      talisker: "kwfr01-prd01-wfr06-idp07, kwfr01-prd01-wfr06-idp08, kwfr01-prd01-wfr06-idp09",
      talisker_url: "https://login6.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\w01p01wf06\\wf06-app\\SharedFiles",
      data_export: "kwfr01-prd01-wfr06-det-app01"
    }
  },
  {
    pod: "POD60",
    region: "us",
    project_id: "rdy-cus01-css-prd01-wf60-c3e5",
    cts: "rdy-cus-ts-usa01-prd60-b5ac",
    secure_url: "https://secure60.saashr.com/ta/admin.login",
    middleware: "https://middleware60.saashr.com",
    systemstat: "https://secure60.saashr.com/ta/systemstat/",
    hrt: "https://kwfr01-hrt01.oss.mykronos.com/ta/Admin.login?NoRedirect=1&srv=w01p01wf60-mw01.int.prd.mykronos.com",
    details: {
      database: "w01p01wf60-db01 (us-east1-b Primary); w01p01wf60-db02 (us-east1-c); w01p01wf60-db03 (us-east1-d); w01p01wf60-db04 (us-central1-a)",
      hazelcast: "kwfr01-prd01-wfr60-hc05, kwfr01-prd01-wfr60-hc06",
      nginx_ap: "w01p01wf60-ap01, w01p01wf60-ap12",
      nginx_mw: "w01p01wf60-mw01, w01p01wf60-mw03",
      scheduler: "kwfr01-prd01-wfr60-se07 (4), kwfr01-prd01-wfr60-se08 (4), kwfr01-prd01-wfr60-se09 (4)",
      talisker: "kwfr01-prd01-wfr60-idp07, kwfr01-prd01-wfr60-idp08, kwfr01-prd01-wfr60-idp09",
      talisker_url: "https://login60.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\w01p01wf60\\wf60-app\\SharedFiles",
      data_export: "kwfr01-prd01-wfr60-det-app01"
    }
  }
];

// Ready 2.0 - FULL data as generated for you above!
const prodDataReady2 = [
  // US-7-PRD
  {
    pod: "US-7-PRD",
    region: "us",
    project_id: "rdy-cus01-cst07-9cc4",
    cts: "rdy-cus-ts-usa01-prd07-cd9c",
    secure_url: "https://secure7.saashr.com/ta/admin.login",
    middleware: "https://middleware7.saashr.com",
    systemstat: "https://secure7.saashr.com/ta/systemstat",
    hrt: "https://hrt01-usc1.rss.rdy.ukg.net/ta/Admin.login?NoRedirect=1&srv=rc01p07co-ap01.int.rdy.ukg.net",
    details: {
      database: [
        "rc01p07co-db02, us-central1-a",
        "rc01p07co-db03, us-central1-b",
        "rc01p07co-db05, us-central1-c",
        "rc01p07co-db04, us-east4-a"
      ].join("; "),
      hazelcast: "rdy-c01-prd07-hcc-app01, rdy-c01-prd07-hcc-app02",
      nginx_ap: "rc01p07co-ap01, rc01p07co-ap14",
      nginx_mw: "rc01p07co-mw01, rc01p07co-mw05",
      scheduler: "rdy-c01-prd07-sch-app01, rdy-c01-prd07-sch-app02, rdy-c01-prd07-sch-app03",
      talisker: "rdy-c01-prd07-idp-app01, rdy-c01-prd07-idp-app02, rdy-c01-prd07-idp-app03",
      talisker_url: "https://login7.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\rc01p07-app\\p07-app\\sharedfiles",
      data_export: "rdy-c01-prd07-det-app01"
    }
  },
  // US-8-PRD
  {
    pod: "US-8-PRD",
    region: "us",
    project_id: "rdy-cus01-cst08-8edb",
    cts: "rdy-cus-ts-usa01-prd08-0161",
    secure_url: "https://secure8.saashr.com/ta/admin.login",
    middleware: "https://middleware8.saashr.com",
    systemstat: "https://secure8.saashr.com/ta/systemstat",
    hrt: "https://hrt01-use4.rss.rdy.ukg.net/ta/Admin.login?NoRedirect=1&srv=rc01p08co-ap01.int.rdy.ukg.net",
    details: {
      database: [
        "rc01p08co-db01, us-east4-a",
        "rc01p08co-db02, us-east4-a",
        "rc01p08co-db03, us-east4-a",
        "rc01p08co-db04, us-central1-a"
      ].join("; "),
      hazelcast: "rdy-c01-prd08-hcc-app01, rdy-c01-prd08-hcc-app02",
      nginx_ap: "rc01p08co-ap01, rc01p08co-ap34",
      nginx_mw: "rc01p08co-mw01, rc01p08co-mw11",
      scheduler: "rdy-c01-prd08-sch-app01, rdy-c01-prd08-sch-app02, rdy-c01-prd08-sch-app03",
      talisker: "rdy-c01-prd08-idp-app01, rdy-c01-prd08-idp-app02, rdy-c01-prd08-idp-app03",
      talisker_url: "https://login8.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\rc01p08\\core\\sharedfiles",
      data_export: "rdy-c01-prd08-det-app01"
    }
  },
  // US-9-PRD
  {
    pod: "US-9-PRD",
    region: "us",
    project_id: "rdy-cus01-cst09-9f74",
    cts: "rdy-cus-ts-usa01-prd09-9f74",
    secure_url: "https://secure9.saashr.com/ta/admin.login",
    middleware: "https://middleware9.saashr.com",
    systemstat: "https://secure9.saashr.com/ta/systemstat",
    hrt: "https://hrt01-usc1.rss.rdy.ukg.net/ta/Admin.login?NoRedirect=1&srv=rc01p09co-ap01.int.rdy.ukg.net",
    details: {
      database: [
        "rc01p09co-db01",
        "rc01p09co-db02",
        "rc01p09co-db03",
        "rc01p09co-db04"
      ].join("; "),
      hazelcast: "rdy-c01-prd09-hcc-app01, rdy-c01-prd09-hcc-app02",
      nginx_ap: "rc01p09co-ap01, rc01p09co-ap10",
      nginx_mw: "rc01p09co-mw01, rc01p09co-mw10",
      scheduler: "rdy-c01-prd09-sch-app01, rdy-c01-prd09-sch-app02, rdy-c01-prd09-sch-app03",
      talisker: "rdy-c01-prd09-idp-app01, rdy-c01-prd09-idp-app02, rdy-c01-prd09-idp-app03",
      talisker_url: "https://login9.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\rc01p09\\core\\sharedfiles",
      data_export: "rdy-c01-prd09-det-app01"
    }
  },
  // US-10-PRD
  {
    pod: "US-10-PRD",
    region: "us",
    project_id: "rdy-cus01-cst10-e375",
    cts: "rdy-cus01-prd10-ts-6f57",
    secure_url: "https://secure10.saashr.com/ta/admin.login",
    middleware: "https://middleware10.saashr.com",
    systemstat: "https://secure10.saashr.com/ta/systemstat",
    hrt: "https://hrt01-usw1.rss.rdy.ukg.net/ta/Admin.login?NoRedirect=1&srv=rc01p10co-ap01.int.rdy.ukg.net",
    details: {
      database: [
        "rc01p10co-db01",
        "rc01p10co-db02",
        "rc01p10co-db03",
        "rc01p10co-db04"
      ].join("; "),
      hazelcast: "rdy-c01-prd10-hcc-app01, rdy-c01-prd10-hcc-app02",
      nginx_ap: "rc01p10co-ap01, rc01p10co-ap30",
      nginx_mw: "rc01p10co-mw01, rc01p10co-mw15",
      scheduler: "rdy-c01-prd10-sch-app01, rdy-c01-prd10-sch-app02, rdy-c01-prd10-sch-app03",
      talisker: "rdy-c01-prd10-idp-app01, rdy-c01-prd10-idp-app02, rdy-c01-prd10-idp-app03",
      talisker_url: "https://login10.saashr.com",
      shared_path: "\\\\win.mykronos.com\\rc01p10\\core\\sharedfiles",
      data_export: "" // add if available
    }
  },
  // CA-1-PRD
  {
    pod: "CA-1-PRD",
    region: "ca",
    project_id: "rdy-cus02-cst01-b6b7",
    cts: "rdy-cus-ts-can01-prd01-6150",
    secure_url: "https://secure.ukgready.ca/ta/admin.login",
    middleware: "https://middleware.ukgready.ca",
    systemstat: "https://secure.ukgready.ca/ta/systemstat",
    hrt: "https://hrt-nae1.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc02p01co-ap01.int.rdy.ukg.net",
    details: {
      database: [
        "rc02p01co-db01, northamerica-northeast1",
        "rc02p01co-db02, northamerica-northeast1",
        "rc02p01co-db03, northamerica-northeast1",
        "rc02p01co-db04, northamerica-northeast2"
      ].join("; "),
      hazelcast: "rdy-c02-prd01-hcc-app01, rdy-c02-prd01-hcc-app02",
      nginx_ap: "rc02p01co-ap01, rc02p01co-ap06",
      nginx_mw: "rc02p01co-mw01, rc02p01co-mw03",
      scheduler: "rdy-c02-prd01-sch-app01, rdy-c02-prd01-sch-app02, rdy-c02-prd01-sch-app03",
      talisker: "rdy-c02-prd01-idp-app01, rdy-c02-prd01-idp-app02, rdy-c02-prd01-idp-app03",
      talisker_url: "https://login.ukgready.ca/login",
      shared_path: "\\\\win.mykronos.com\\rc02p01\\core\\sharedfiles",
      data_export: "rdy-c02-prd01-det-app01"
    }
  },
  // AUS-1-PRD
  {
    pod: "AUS-1-PRD",
    region: "au",
    project_id: "rdy-cus03-cst01-b398",
    cts: "rdy-cus03-prd01-ts-e87e",
    secure_url: "https://secure.ukgready.com.au/ta/admin.login",
    middleware: "https://middleware.ukgready.com.au/",
    systemstat: "https://secure.ukgready.com.au/ta/systemstat",
    hrt: "https://hrt03-aue1.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc03p01co-ap01.int.rdy.ukg.net",
    details: {
      database: [
        "rc03p01co-db01",
        "rc03p01co-db02",
        "rc03p01co-db03",
        "rc03p01co-db04"
      ].join("; "),
      hazelcast: "rdy-c03-prd01-hcc-app01, rdy-c03-prd01-hcc-app02",
      nginx_ap: "rc03p01co-ap01, rc03p01co-ap14",
      nginx_mw: "rc03p01co-mw01, rc03p01co-mw04",
      scheduler: "rdy-c03-prd01-sch-app01, rdy-c03-prd01-sch-app02, rdy-c03-prd01-sch-app03",
      talisker: "rdy-c03-prd01-idp-app01, rdy-c03-prd01-idp-app02, rdy-c03-prd01-idp-app03",
      talisker_url: "https://login.ukgready.com.au/login",
      shared_path: "\\\\win.mykronos.com\\rc03p01\\core\\sharedfiles",
      data_export: "rdy-c03-prd01-det-app01"
    }
  },
  // EU-1-PRD
  {
    pod: "EU-1-PRD",
    region: "eu",
    project_id: "rdy-cus04-cst01-6766",
    cts: "rdy-cus04-cst01-6766",
    secure_url: "https://secure.ukgready.eu/ta/admin.login",
    middleware: "https://middleware.ukgready.eu",
    systemstat: "https://secure.ukgready.eu/ta/systemstat",
    hrt: "https://hrt04-euw3.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc04p01co-ap01.int.rdy.ukg.net",
    details: {
      database: [
        "rc04p01co-db01",
        "rc04p01co-db02",
        "rc04p01co-db03",
        "rc04p01co-db04"
      ].join("; "),
      hazelcast: "rdy-c04-prd01-hcc-app01, rdy-c04-prd01-hcc-app02",
      nginx_ap: "rc04p01co-ap01, rc04p01co-ap20",
      nginx_mw: "rc04p01co-mw01, rc04p01co-mw12",
      scheduler: "rdy-c04-prd01-sch-app01, rdy-c04-prd01-sch-app02, rdy-c04-prd01-sch-app03",
      talisker: "rdy-c04-prd01-idp-app01, rdy-c04-prd01-idp-app02, rdy-c04-prd01-idp-app03",
      talisker_url: "https://login.ukgready.eu/login",
      shared_path: "\\\\win.mykronos.com\\rc04p01\\core\\sharedfiles",
      data_export: "rdy-c04-prd01-det-app01"
    }
  },
  // DR91-PRD
  {
    pod: "DR91-PRD",
    region: "us",
    project_id: "rdy-cus91-cst01-ab67",
    cts: "rdy-cus91-prd01-ts-62fe",
    secure_url: "https://securedr.saashr.com/ta/Admin.login",
    middleware: "https://mwdr.saashr.com",
    systemstat: "https://securedr.saashr.com/ta/systemstat/",
    hrt: "https://hrt91-use4.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc91p01co-ap01.int.rdy.ukg.net",
    details: {
      database: [
        "rc91p01co-db01",
        "rc91p01co-db02",
        "rc91p01co-db03",
        "rc91p01co-db04"
      ].join("; "),
      hazelcast: "rdy-c91-prd01-hcc-app01",
      nginx_ap: "rc91p01co-ap01",
      nginx_mw: "rc91p01co-mw01",
      scheduler: "rdy-c91-prd01-sch-app01",
      talisker: "rdy-c91-prd01-idp-app01",
      talisker_url: "https://logindr.saashr.com/login",
      shared_path: "\\\\win.mykronos.com\\rc91p01\\core\\sharedfiles",
      data_export: ""
    }
  },
  // DR92-PRD
  {
    pod: "DR92-PRD",
    region: "ca",
    project_id: "rdy-cus92-cst01-c209",
    cts: "rdy-cus92-prd01-ts-db93",
    secure_url: "https://securedr.ukgready.ca/ta/admin.login",
    middleware: "https://mwdr.ukgready.ca",
    systemstat: "https://securedr.ukgready.ca/ta/systemstat",
    hrt: "https://hrt92-nae1.rss.rdy.ukg.net/ta/admin.login?NoRedirect=1&srv=rc92p01co-ap01.int.rdy.ukg.net",
    details: {
      database: [
        "rc92p01co-db01",
        "rc92p01co-db02",
        "rc92p01co-db03",
        "rc92p01co-db04"
      ].join("; "),
      hazelcast: "rdy-c92-prd01-hcc-app01, rdy-c92-prd01-hcc-app02",
      nginx_ap: "rc92p01co-ap01, rc92p01co-ap02",
      nginx_mw: "rc92p01co-mw01, rc92p01co-mw02",
      scheduler: "rdy-c92-prd01-sch-app01, rdy-c92-prd01-sch-app02, rdy-c92-prd01-sch-app03",
      talisker: "rdy-c92-prd01-idp-app01, rdy-c92-prd01-idp-app02, rdy-c92-prd01-idp-app03",
      talisker_url: "https://logindr.ukgready.ca/login",
      shared_path: "\\\\win.mykronos.com\\rc92p01\\core\\sharedfiles",
      data_export: "rdy-c92-prd01-det-app01"
    }
  }
];
// ======= END DEMO DATA =======

let currentTab = "PROD";
let currentProdSubtab = "Ready1";
let skeletonTimeout = null;

function getCurrentData() {
  if (currentTab === "DEV") return devData;
  if (currentTab === "UAT") return uatData;
  if (currentTab === "PROD") {
    if (currentProdSubtab === "Ready1") return prodDataReady1;
    if (currentProdSubtab === "Ready2") return prodDataReady2;
    if (currentProdSubtab === "HCM") return prodDataHCM;
  }
  return [];
}
function getRegionTag(region) {
  if (region === "au") return '<span class="tag au">AUS</span>';
  if (region === "eu") return '<span class="tag eu">EU</span>';
  return '<span class="tag us">US</span>';
}
function createCopyButton(text, label) {
  return `<button class="copy-btn" tabindex="0" aria-label="Copy ${label}" title="Copy ${label}" data-copy="${text}">
    <i class="fa fa-copy"></i>
  </button>`;
}
function createExpandButton(idx) {
  return `<button class="expand-toggle" tabindex="0" aria-label="Expand pod details" title="Expand pod details" data-expand="${idx}">
    <i class="fa fa-angle-double-down"></i> Details
  </button>`;
}
function createTableRow(e, idx) {
  return `<tr class="animated" style="animation-delay:${(idx * 0.06)}s">
    <td><b>${e.pod}</b></td>
    <td>${getRegionTag(e.region)}</td>
    <td>${e.project_id} ${createCopyButton(e.project_id, "Project ID")}</td>
    <td>${e.cts} ${createCopyButton(e.cts, "CTS Project")}</td>
    <td><a class="url-btn" href="${e.secure_url}" target="_blank" rel="noopener noreferrer"><i class="fa fa-lock"></i> Login</a></td>
    <td>${e.middleware ? `<a class="url-btn" href='${e.middleware}' target='_blank' rel="noopener noreferrer"><i class='fa fa-cogs'></i> Middleware</a>` : ""}</td>
    <td><a class="url-btn" href="${e.systemstat}" target="_blank" rel="noopener noreferrer"><i class="fa fa-heartbeat"></i> SystemStat</a></td>
    <td><a class="url-btn" href="${e.hrt}" target="_blank" rel="noopener noreferrer"><i class="fa fa-server"></i> HRT</a></td>
    <td>
      ${createExpandButton(idx)}
      <div id="collapse-${idx}" class="collapse-content" aria-hidden="true">
        <hr>
        <b>Database:</b> ${e.details.database || ""} ${createCopyButton(e.details.database, "Database")}<br>
        <b>Hazelcast:</b> ${e.details.hazelcast || ""} ${createCopyButton(e.details.hazelcast, "Hazelcast")}<br>
        <b>Nginx AP:</b> ${e.details.nginx_ap || ""} ${createCopyButton(e.details.nginx_ap, "Nginx AP")}<br>
        <b>Nginx MW:</b> ${e.details.nginx_mw || ""} ${createCopyButton(e.details.nginx_mw, "Nginx MW")}<br>
        <b>Scheduler:</b> ${e.details.scheduler || ""} ${createCopyButton(e.details.scheduler, "Scheduler")}<br>
        <b>Talisker:</b> ${e.details.talisker || ""} ${createCopyButton(e.details.talisker, "Talisker")}<br>
        <b>Talisker URL:</b> <a class="url-btn" href="${e.details.talisker_url || "#"}" target="_blank" rel="noopener noreferrer">Login</a><br>
        <b>Shared Path:</b> ${e.details.shared_path || ""} ${createCopyButton(e.details.shared_path, "Shared Path")}<br>
        <b>Data Export:</b> ${e.details.data_export || ""}
      </div>
    </td>
  </tr>`;
}
function createSkeletonRows(count) {
  let row = `<tr>${'<td><div class="skeleton"></div></td>'.repeat(9)}</tr>`;
  return row.repeat(count);
}
function showSkeleton() {
  document.querySelector('#envTable tbody').innerHTML = createSkeletonRows(6);
}
function renderTable(withSkeleton=true) {
  if (withSkeleton) {
    showSkeleton();
    clearTimeout(skeletonTimeout);
    skeletonTimeout = setTimeout(()=>renderTable(false), 420);
    return;
  }
  let search = document.getElementById('searchInput').value.trim().toLowerCase();
  let region = document.getElementById('regionFilter').value;
  let tbody = '';
  getCurrentData().forEach((e, idx) => {
    // "AI" filter: allow fuzzy or partial match on any main field
    let text = Object.values(e).join(' ').toLowerCase() + " " + Object.values(e.details).join(' ').toLowerCase();
    if ((region === '' || e.region === region) && (search === '' || text.includes(search))) {
      tbody += createTableRow(e, idx);
    }
  });
  document.querySelector('#envTable tbody').innerHTML = tbody;

  // Re-trigger row animation (for filtering)
  Array.from(document.querySelectorAll('#envTable tbody tr')).forEach((row, i) => {
    row.classList.remove('animated');
    void row.offsetWidth; // reflow
    row.classList.add('animated');
    row.style.animationDelay = (i * 0.05) + "s";
  });
}
const debouncedRenderTable = debounce(renderTable, 150);

function debounce(func, wait) {
  let timeout;
  return function(...args) {
    clearTimeout(timeout);
    timeout = setTimeout(()=>func.apply(this, args), wait);
  }
}
function handleCopy(e) {
  const btn = e.target.closest('.copy-btn');
  if (!btn) return;
  const txt = btn.getAttribute('data-copy');
  navigator.clipboard.writeText(txt);
  showToast('Copied!');
}
function handleExpand(e) {
  const btn = e.target.closest('.expand-toggle');
  if (!btn) return;
  const idx = btn.getAttribute('data-expand');
  const details = document.getElementById('collapse-' + idx);
  const expanded = details.classList.contains('open');
  details.classList.toggle('open', !expanded);
  details.setAttribute('aria-hidden', expanded);
  btn.setAttribute('aria-label', expanded ? 'Expand pod details' : 'Collapse pod details');
}
function showToast(msg) {
  const toast = document.getElementById('toast');
  toast.innerHTML = `<i class="fa fa-check"></i> ${msg}`;
  toast.classList.add('show');
  setTimeout(()=>toast.classList.remove('show'), 1400);
}
document.addEventListener('keydown', function(e){
  if ((e.key === 'Enter' || e.key === ' ') && document.activeElement.classList.contains('copy-btn')) {
    document.activeElement.click();
    e.preventDefault();
  }
  if ((e.key === 'Enter' || e.key === ' ') && document.activeElement.classList.contains('expand-toggle')) {
    document.activeElement.click();
    e.preventDefault();
  }
});
document.getElementById('searchInput').addEventListener('input', debouncedRenderTable);
document.getElementById('regionFilter').addEventListener('change', debouncedRenderTable);
document.querySelector('#envTable').addEventListener('click', function(e){
  handleCopy(e);
  handleExpand(e);
});
// Tabs logic + animated underline
function moveTabUnderline() {
  let tabs = document.querySelectorAll('.tab-btn');
  let underline = document.getElementById('tab-underline');
  let active = document.querySelector('.tab-btn.active');
  if (!active) return;
  let rect = active.getBoundingClientRect();
  let parentRect = active.parentElement.getBoundingClientRect();
  underline.style.width = rect.width + "px";
  underline.style.left = (rect.left - parentRect.left) + "px";
}
document.getElementById('tab-dev').onclick = () => {switchTab("DEV");moveTabUnderline();};
document.getElementById('tab-uat').onclick = () => {switchTab("UAT");moveTabUnderline();};
document.getElementById('tab').onclick = () => {switchTab("PROD");moveTabUnderline();};
function switchTab(tab) {
  currentTab = tab;
  document.getElementById('tab-dev').classList.toggle('active', tab === "DEV");
  document.getElementById('tab-uat').classList.toggle('active', tab === "UAT");
  document.getElementById('tab').classList.toggle('active', tab === "PROD");
  document.getElementById('searchInput').value = '';
  document.getElementById('regionFilter').value = '';
  document.getElementById('prod-subtabs').style.display = (tab === "PROD") ? 'flex' : 'none';
  renderTable();
}
document.getElementById('subtab-ready1').onclick = function() {
  currentProdSubtab = "Ready1";
  this.classList.add('active');
  document.getElementById('subtab-ready2').classList.remove('active');
  document.getElementById('subtab-hcm').classList.remove('active');
  renderTable();
  moveTabUnderline();
};
document.getElementById('subtab-ready2').onclick = function() {
  currentProdSubtab = "Ready2";
  this.classList.add('active');
  document.getElementById('subtab-ready1').classList.remove('active');
  document.getElementById('subtab-hcm').classList.remove('active');
  renderTable();
  moveTabUnderline();
};
document.getElementById('subtab-hcm').onclick = function() {
  currentProdSubtab = "HCM";
  this.classList.add('active');
  document.getElementById('subtab-ready1').classList.remove('active');
  document.getElementById('subtab-ready2').classList.remove('active');
  renderTable();
  moveTabUnderline();
};
window.onload = function(){
  renderTable(false);
  moveTabUnderline();
  setTimeout(moveTabUnderline, 700); // For animation
};

// Theme toggle
document.getElementById('themeToggle').onclick = function(){
  document.body.classList.toggle('dark');
  this.innerHTML = document.body.classList.contains('dark')
    ? '<i class="fa fa-sun"></i> Light'
    : '<i class="fa fa-moon"></i> Theme';
  moveTabUnderline();
}

// --- AI Copilot (Fake AI, in-browser only) ---
const aiBtn = document.getElementById('ai-btn');
const copilot = document.getElementById('ai-copilot');
const copilotClose = document.getElementById('ai-copilot-close');
const copilotForm = document.getElementById('ai-copilot-form');
const copilotInput = document.getElementById('ai-copilot-input');
const copilotMessages = document.getElementById('ai-chat-messages');
aiBtn.onclick = function() {
  copilot.style.display = "flex";
  copilotInput.focus();
};
copilotClose.onclick = function() {
  copilot.style.display = "none";
};
copilotForm.onsubmit = function(e) {
  e.preventDefault();
  const msg = copilotInput.value.trim();
  if (!msg) return false;
  addCopilotMsg('user', msg);
  setTimeout(() => {
    fakeAI(msg);
  }, 350);
  copilotInput.value = "";
  return false;
};
function addCopilotMsg(sender, text) {
  copilotMessages.innerHTML += `<div class="ai-chat-msg ${sender}">${sender === "user" ? "You" : "AI"}: ${text}</div>`;
  copilotMessages.scrollTop = copilotMessages.scrollHeight;
}
function fakeAI(q) {
  const data = getCurrentData();
  let txt = q.trim().toLowerCase();
  // --- Smart Filters
  if (/show\s+all\s+aus|aus pods?/.test(txt)) {
    document.getElementById('regionFilter').value = "au"; renderTable(false);
    addCopilotMsg('ai', 'Filtered for AUS pods.');
    return;
  }
  if (/show\s+all\s+us|us pods?/.test(txt)) {
    document.getElementById('regionFilter').value = "us"; renderTable(false);
    addCopilotMsg('ai', 'Filtered for US pods.');
    return;
  }
  if (/show\s+all\s+eu|eu pods?/.test(txt)) {
    document.getElementById('regionFilter').value = "eu"; renderTable(false);
    addCopilotMsg('ai', 'Filtered for EU pods.');
    return;
  }
  if (/hide\s+all\s+eu|remove\s+eu/.test(txt)) {
    document.getElementById('regionFilter').value = ""; renderTable(false);
    addCopilotMsg('ai', 'Showing all regions.');
    return;
  }
  if (/pods?\s+missing\s+middleware/.test(txt)) {
    document.getElementById('searchInput').value = '';
    renderTable(false);
    // highlight rows without middleware
    setTimeout(() => {
      Array.from(document.querySelectorAll('#envTable tbody tr')).forEach(row => {
        let html = row.innerHTML;
        if (html.includes('Middleware</a></td>') && !html.includes('middleware')) {
          row.style.background = '#ffd70022';
        }
      });
    }, 100);
    addCopilotMsg('ai', 'Highlighted pods missing Middleware.');
    return;
  }
  if (/expand\s+all/.test(txt)) {
    Array.from(document.querySelectorAll('.expand-toggle')).forEach(btn => {
      const idx = btn.getAttribute('data-expand');
      const details = document.getElementById('collapse-' + idx);
      if (details && !details.classList.contains('open')) {
        details.classList.add('open');
        details.setAttribute('aria-hidden', false);
      }
    });
    addCopilotMsg('ai', 'Expanded all pods.');
    return;
  }
  if (/collapse\s+all/.test(txt)) {
    Array.from(document.querySelectorAll('.collapse-content')).forEach(details => {
      details.classList.remove('open');
      details.setAttribute('aria-hidden', true);
    });
    addCopilotMsg('ai', 'Collapsed all pods.');
    return;
  }
  if (/how many|count/i.test(txt) && /pods?/.test(txt)) {
    addCopilotMsg('ai', `Total pods: <b>${data.length}</b>`);
    return;
  }
  if (/copy\s+all\s+secure|copy\s+secure/i.test(txt)) {
    let urls = data.map(d=>d.secure_url).join('\n');
    navigator.clipboard.writeText(urls); showToast('All Secure URLs copied!');
    addCopilotMsg('ai', `Copied all Secure URLs to clipboard.`);
    return;
  }
  if (/search\s+(.+)/i.test(txt)) {
    let keyword = txt.match(/search\s+(.+)/i)[1];
    document.getElementById('searchInput').value = keyword;
    renderTable(false);
    addCopilotMsg('ai', `Filtered for "${keyword}".`);
    return;
  }
  if (/pods?\s+with\s+db|pods?\s+containing\s+db|db0?1|db\d+/.test(txt)) {
    document.getElementById('searchInput').value = "db";
    renderTable(false);
    addCopilotMsg('ai', 'Filtered for DB.');
    return;
  }
  // --- Default: fuzzy search
  if (txt.length > 1) {
    document.getElementById('searchInput').value = txt;
    renderTable(false);
    addCopilotMsg('ai', `Filtered for "${txt}".`);
    return;
  }
  addCopilotMsg('ai', `Sorry, I didn't understand that command.`);
}
</script>
</body>
</html>
