<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>All In Capone Club · Турнир: посадка / re-entry / рейтинг</title>
  <style>
    :root{
      --bg:#0a0a0a; --panel:#121212; --line:#262626;
      --gold:#ffcc00; --gold2:#ff9f00;
      --text:#eee; --muted:#a9a9a9; --warn:#ffbcbc;
      --ok:#11a14f; --arr:#0c5c30; --paid:#11331f;
      --blue:#60a5fa; --blueBg:rgba(96,165,250,.12);
      --shadow: 0 8px 30px rgba(0,0,0,.35);
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,Arial,sans-serif;background:var(--bg);color:var(--text)}
    header{
      position:sticky;top:0;z-index:5;
      display:flex;align-items:center;gap:12px;justify-content:space-between;
      padding:12px;border-bottom:2px solid var(--gold);background:#111
    }
    .brand{display:flex;align-items:center;gap:12px}
    .brand img{
      width:44px;height:44px;border-radius:12px;object-fit:cover;
      border:1px solid #2a2a2a;background:#1a1a1a
    }
    header .t{display:flex;flex-direction:column}
    header h1{margin:0;color:var(--gold);font-size:1.05rem;letter-spacing:.4px}
    header .sub{color:#bbb;font-size:.86rem}
    .topRight{display:flex;gap:8px;flex-wrap:wrap;justify-content:flex-end;align-items:center}
    .pill{
      display:inline-flex;align-items:center;gap:8px;
      border-radius:999px;padding:6px 10px;border:1px solid #333;background:#1a1a1a;color:#ddd;font-size:.92rem
    }
    .pill.gold{background:#2b2400;color:#ffeb99;border-color:#665200}
    .pill.blue{background:var(--blueBg);border-color:rgba(96,165,250,.35);color:#dbeafe}
    .pill strong{color:#fff}
    .select, input, button, textarea{
      background:#1a1a1a;color:#fff;border:1px solid #2a2a2a;border-radius:10px;padding:10px 12px
    }
    .select{padding:9px 10px}
    input:focus,textarea:focus,select:focus{
      border-color:var(--gold);outline:none;box-shadow:0 0 0 3px rgba(255,204,0,.15)
    }
    button{
      cursor:pointer;border:1px solid #333;background:#1a1a1a;color:#ddd;
      border-radius:10px;padding:10px 12px;transition:transform .05s ease, background .15s ease
    }
    button:hover{background:#202020}
    button:active{transform:translateY(1px)}
    .btn.primary{background:linear-gradient(90deg,var(--gold),var(--gold2));color:#000;font-weight:900;border:none}
    .btn.danger{background:#3a1111;border-color:#662222;color:var(--warn)}
    .btn.blue{background:rgba(96,165,250,.14);border-color:rgba(96,165,250,.35);color:#dbeafe;font-weight:800}
    .btn{display:inline-flex;align-items:center;justify-content:center;gap:8px}
    main{max-width:1380px;margin:18px auto;padding:0 12px;display:grid;grid-template-columns:410px 1fr;gap:16px}
    @media(max-width:1100px){main{grid-template-columns:1fr}}
    .card{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:14px;box-shadow:var(--shadow)}
    .card h3{margin:0 0 10px;color:var(--gold)}
    .row{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:10px}
    .row>*{flex:1}
    textarea{min-height:150px;resize:vertical;font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', monospace}
    .hintBox{
      border:1px dashed #333;border-radius:12px;padding:10px;background:#0f0f0f;color:#bdbdbd;
      line-height:1.35
    }
    .small{font-size:.85rem;color:#bbb}
    .kbd{display:inline-block;padding:2px 7px;border:1px solid #333;border-radius:8px;background:#151515;color:#ddd;font-weight:700}
    .mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace}
    .grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    @media(max-width:700px){.grid2{grid-template-columns:1fr}}
    table{width:100%;border-collapse:collapse;border-radius:14px;overflow:hidden;background:#0f0f0f;box-shadow:0 0 24px rgba(255,204,0,.12)}
    thead th{background:linear-gradient(180deg,var(--gold),var(--gold2));color:#000;padding:10px;text-transform:uppercase;font-weight:900;font-size:.78rem;letter-spacing:.5px}
    tbody td{padding:10px;text-align:center;border-bottom:1px solid #1f1f1f;font-variant-numeric: tabular-nums}
    tbody tr:hover td{background:#141414}
    tr.arrived{background:#0f2317}
    tr.paid{background:#11331f}
    tr.outed{opacity:.9}
    .status{font-weight:800;border-radius:8px;padding:6px 10px;display:inline-block}
    .s0{background:#2a2a2a;color:#ccc}
    .s1{background:#0c5c30;color:#bff3d1}
    .s2{background:#11a14f;color:#001b0e}
    .right{display:flex;gap:6px;justify-content:center;flex-wrap:wrap;align-items:center}
    .foot{color:#888;text-align:center;margin:14px 0 24px}
    .tag{
      display:inline-flex;align-items:center;gap:6px;
      border:1px solid rgba(96,165,250,.35);
      background:rgba(96,165,250,.10);
      color:#dbeafe;
      border-radius:999px;padding:6px 10px;font-size:.86rem
    }
    .muted{color:var(--muted)}
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <img src="mascot.png" alt="маскот" onerror="this.style.opacity=.35;this.title='Положите рядом mascot.png или замените src на ссылку';">
      <div class="t">
        <h1 id="clubTitle">All In Capone Club · Учёт турнира и рейтинг</h1>
        <div class="sub">Тап по строке игрока: «—» → «пришёл» → «оплачено». Входы/re-entry — та же логика.</div>
      </div>
    </div>

    <div class="topRight">
      <span class="pill gold" title="Формула: (оплаченные входы + оплаченные re-entry) × 120">
        Очков за вход: <strong id="entryPointsLabel">120</strong>
      </span>
      <button class="btn blue" id="exportBackup">Бэкап (JSON)</button>
      <label class="btn blue">Восст. JSON <input id="importBackup" type="file" accept=".json" style="display:none"></label>
    </div>
  </header>

  <main>
    <section class="card">
      <h3>Настройки турнира</h3>

      <div class="row">
        <div>
          <div class="small muted">Тип турнира</div>
          <select id="mode" class="select" style="width:100%">
            <option value="standard">Обычный (без KO-очков)</option>
            <option value="cascade">CASCADE K.O. (KO-очки по фазе)</option>
            <option value="bloodhunter">BLOOD HUNTER K.O. (KO-очки по порядку нокаута)</option>
          </select>
        </div>
        <div id="cascadePhaseWrap" style="display:none">
          <div class="small muted">Фаза CASCADE K.O.</div>
          <select id="cascadePhase" class="select" style="width:100%">
            <option value="late">До конца поздней регистрации (+50 за KO)</option>
            <option value="after">После поздней регистрации (+100 за KO)</option>
            <option value="final">Финальный стол (+200 за KO)</option>
          </select>
        </div>
      </div>

      <div class="hintBox">
        <div><b>Пул очков:</b> <span class="mono">(оплаченные входы + оплаченные re-entry) × 120</span></div>
        <div><b>Финальная фаза:</b> пул распределяется по ТОП-18 по фиксированным % (см. ниже). KO-очки начисляются <b>вне зависимости от места</b>.</div>
        <div class="small">Рекомендация: в CASCADE K.O. меняйте фазу вручную в момент окончания поздней рег. и при пересадке на финальный стол.</div>
      </div>

      <h3 style="margin-top:12px">Добавить / импортировать игроков</h3>
      <div class="row">
        <input id="num" type="number" placeholder="№ (например 25)">
        <input id="name" placeholder="Ник / Имя игрока">
      </div>
      <div class="row">
        <button class="btn primary" id="add">Добавить</button>
        <button class="btn" id="bulkOpen">Загрузить списком</button>
        <button class="btn" id="exportPlayersCsv">Экспорт игроков CSV</button>
        <label class="btn">Импорт игроков CSV <input id="importPlayersCsv" type="file" accept=".csv" style="display:none"></label>
      </div>

      <div class="row" style="align-items:center">
        <span class="pill gold" id="pool">Очки в пуле: 0</span>
        <span class="pill">Входов оплачено: <strong id="paidEntries">0</strong></span>
        <span class="pill">Re-entry оплачено: <strong id="paidRe">0</strong></span>
        <span class="pill">Всего записей: <strong id="allRecords">0</strong></span>
      </div>

      <h3>Подсказки администратору</h3>
      <div class="hintBox">
        <div>• Игроки сверху — <b>в игре</b>. Снизу — <b>вылетевшие</b> (места формируются кнопкой <span class="kbd">АУТ</span>).</div>
        <div>• Входы / re-entry считаются в пуле <b>только после статуса «ОПЛАЧЕНО»</b>.</div>
        <div>• KO-очки: ведите счёт нокаутов в поле <span class="kbd">KO</span>. Очки за KO считаются автоматически по режиму турнира.</div>
        <div>• В конце нажмите <span class="kbd">Завершить турнир</span> — начислятся очки ТОП-18 из пула.</div>
        <div class="small">Важно: завершение возможно, когда в игре остался <b>1</b> игрок.</div>
      </div>

      <h3 style="margin-top:12px">Поиск</h3>
      <div class="row">
        <input id="search" placeholder="Найти по нику или №">
        <button class="btn" id="doSearch">Найти</button>
      </div>
    </section>

    <section class="card">
      <h3>Игроки</h3>
      <table>
        <thead>
          <tr>
            <th>№</th>
            <th>Игрок</th>
            <th>Статус</th>
            <th>KO</th>
            <th>Очки за KO</th>
            <th>Очки за место</th>
            <th>Итого</th>
            <th>Действия</th>
          </tr>
        </thead>
        <tbody id="tbodyPlayers"></tbody>
      </table>

      <div class="row" style="margin-top:10px">
        <button class="btn primary" id="finalize">Завершить турнир и начислить очки ТОП-18</button>
        <button class="btn" id="exportResultsTxt" disabled>Экспорт результатов (.txt)</button>
        <button class="btn" id="exportResultsCsv" disabled>Экспорт результатов (.csv)</button>
        <button class="btn danger" id="reset">Сбросить турнир</button>
      </div>

      <div class="small">
        Экспорт содержит: место, №, ник, входы/re-entry, KO, очки за KO, очки за место, итог.
      </div>

      <div class="grid2" style="margin-top:12px">
        <div class="card" style="padding:12px;box-shadow:none">
          <div style="font-weight:900;color:var(--gold);margin-bottom:6px">Распределение пула (ТОП-18)</div>
          <div class="small">
            1 — 25.0% · 2 — 13.1% · 3 — 9.5% · 4 — 7.5% · 5 — 6.3% · 6 — 5.5% · 7 — 4.8% · 8 — 4.3% · 9 — 3.9% ·
            10 — 2.6% · 11 — 2.5% · 12 — 2.4% · 13 — 2.3% · 14 — 2.2% · 15 — 2.1% · 16 — 2.1% · 17 — 2.0% · 18 — 1.9%
          </div>
        </div>
        <div class="card" style="padding:12px;box-shadow:none">
          <div style="font-weight:900;color:var(--gold);margin-bottom:6px">Правила KO-очков</div>
          <div class="small" id="koRulesText">
            Обычный турнир: KO-очки не начисляются (только пул по местам).
          </div>
        </div>
      </div>
    </section>

    <section class="card">
      <h3>Входы и Re-entry</h3>
      <table>
        <thead>
          <tr>
            <th>№</th><th>Игрок</th><th>Тип</th><th>Статус</th>
          </tr>
        </thead>
        <tbody id="tbodyEntries"></tbody>
      </table>
      <div class="small">Тап по строке: «—» → «стек выдан» → «оплачено». Оплаченные записи входят в пул.</div>
    </section>
  </main>

  <div class="foot">© All In Capone Club · внутренний инструмент (локально в браузере)</div>

  <!-- Bulk modal -->
  <div id="bulkModal" style="position:fixed;inset:0;background:rgba(0,0,0,.6);display:none;align-items:center;justify-content:center;padding:12px">
    <div style="background:#121212;border:1px solid #2a2a2a;border-radius:16px;max-width:760px;width:100%;padding:16px;box-shadow:0 20px 60px rgba(0,0,0,.5)">
      <h3 style="margin:0 0 8px;color:#ffcc00">Загрузка списком</h3>
      <div style="color:#9a9a9a;font-size:.9rem">
        Формат: <b>№ Имя</b> (разделители: пробел, запятая, «-», «:», «;», таб).<br>
        Примеры: <span class="mono">25 Юрич</span> · <span class="mono">12, Karavan</span> · <span class="mono">7 - Ame</span> · <span class="mono">14: Scouser</span><br>
        Если только номер — имя станет <i>Player #№</i>.
      </div>

      <div class="grid2" style="margin-top:10px">
        <textarea id="bulkText" placeholder="Вставьте список (по одному на строку)"></textarea>
        <div id="bulkPreview" style="background:#0f0f0f;border:1px dashed #333;border-radius:12px;padding:10px;max-height:230px;overflow:auto;font-family:ui-monospace,monospace"></div>
      </div>

      <div class="row" style="align-items:center;margin-top:10px">
        <label class="pill"><input type="checkbox" id="bulkOverwrite"> Перезаписывать, если номер уже есть</label>
        <span class="pill gold" id="bulkCount">0 готово</span>
      </div>

      <div class="row">
        <button class="btn" id="bulkCancel">Отмена</button>
        <button class="btn primary" id="bulkApply">Добавить в список</button>
      </div>
    </div>
  </div>

<script>
(() => {
  // =======================
  //  КОРРЕКТИРОВКИ (ВАЖНО)
  // =======================
  // Пул очков = (оплаченные входы + оплаченные re-entry) × 120
  const ENTRY_POINTS = 120;

  // Распределение пула по ТОП-18 (финальная фаза).
  const TOP18_PERC = [
    25.0, 13.1, 9.5, 7.5, 6.3, 5.5, 4.8, 4.3, 3.9,
    2.6, 2.5, 2.4, 2.3, 2.2, 2.1, 2.1, 2.0, 1.9
  ];

  // KO начисляются независимо от места (добавляются к очкам за место).
  // CASCADE K.O.: до конца поздней рег +50 / после +100 / финальный стол +200 за каждый KO
  const CASCADE_POINTS = { late: 50, after: 100, final: 200 };

  // BLOOD HUNTER K.O.: 1-й KO +50, 2-й +75, 3-й +100, 4-й и далее +150 за каждый
  function bloodHunterPoints(koCount){
    koCount = Math.max(0, Math.floor(Number(koCount) || 0));
    if(koCount <= 0) return 0;
    if(koCount === 1) return 50;
    if(koCount === 2) return 50 + 75;
    if(koCount === 3) return 50 + 75 + 100;
    // 4+:
    return 50 + 75 + 100 + (koCount - 3) * 150;
  }

  // =======================
  //  STATE
  // =======================
  const LS_KEY = "capone_checkin_v4_1";
  const defaultState = {
    mode: "standard",         // standard | cascade | bloodhunter
    cascadePhase: "late",     // late | after | final
    players: [],              // {num,name,status(0/1/2),ko,outIndex,placePoints,koPoints,totalPoints}
    entries: [],              // {id,num,type:'entry'|'re',status(0/1/2)}
    outCounter: 0,
    finalized: false
  };

  let state = load() || structuredClone(defaultState);

  // =======================
  //  ELEMENTS
  // =======================
  const elMode = document.getElementById("mode");
  const elCascadeWrap = document.getElementById("cascadePhaseWrap");
  const elCascadePhase = document.getElementById("cascadePhase");
  const elKoRulesText = document.getElementById("koRulesText");

  const elPool = document.getElementById("pool");
  const elPaidEntries = document.getElementById("paidEntries");
  const elPaidRe = document.getElementById("paidRe");
  const elAllRecords = document.getElementById("allRecords");
  const elEntryPointsLabel = document.getElementById("entryPointsLabel");

  const elNum = document.getElementById("num");
  const elName = document.getElementById("name");
  const elSearch = document.getElementById("search");

  const tbPlayers = document.getElementById("tbodyPlayers");
  const tbEntries = document.getElementById("tbodyEntries");

  const btnAdd = document.getElementById("add");
  const btnFinalize = document.getElementById("finalize");
  const btnExportTxt = document.getElementById("exportResultsTxt");
  const btnExportCsv = document.getElementById("exportResultsCsv");
  const btnReset = document.getElementById("reset");

  const btnExportPlayersCsv = document.getElementById("exportPlayersCsv");
  const inpImportPlayersCsv = document.getElementById("importPlayersCsv");

  const btnSearch = document.getElementById("doSearch");

  const btnExportBackup = document.getElementById("exportBackup");
  const inpImportBackup = document.getElementById("importBackup");

  // Bulk
  const bulkModal = document.getElementById("bulkModal");
  const bulkText = document.getElementById("bulkText");
  const bulkPreview = document.getElementById("bulkPreview");
  const bulkCount = document.getElementById("bulkCount");
  const bulkOverwrite = document.getElementById("bulkOverwrite");
  const btnBulkOpen = document.getElementById("bulkOpen");
  const btnBulkCancel = document.getElementById("bulkCancel");
  const btnBulkApply = document.getElementById("bulkApply");

  // =======================
  //  HELPERS
  // =======================
  function save(){ localStorage.setItem(LS_KEY, JSON.stringify(state)); }
  function load(){ try{ return JSON.parse(localStorage.getItem(LS_KEY)); } catch { return null; } }
  function rid(){ return Math.random().toString(36).slice(2,10); }
  function escapeHtml(s){
    return String(s).replace(/[&<>"']/g, c => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]));
  }
  function csvCell(s){
    s = String(s ?? "");
    if(/[",\n]/.test(s)) return `"${s.replace(/"/g,'""')}"`;
    return s;
  }
  function parseCsvLine(line){
    const out = [];
    let cur = "", inQ = false;
    for(let i=0;i<line.length;i++){
      const ch = line[i];
      if(ch === '"'){
        if(inQ && line[i+1] === '"'){ cur += '"'; i++; }
        else inQ = !inQ;
      } else if(ch === ',' && !inQ){
        out.push(cur); cur = "";
      } else cur += ch;
    }
    out.push(cur);
    return out;
  }
  function downloadBlob(content, filename, mime){
    const blob = new Blob([content], {type:mime});
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = filename;
    a.click();
  }
  function fmtStatus(s){
    return `<span class="status s${s}">${s===0?'—':(s===1?'ПРИШЁЛ':'ОПЛАЧЕНО')}</span>`;
  }
  function fmtEntryStatus(s){
    return `<span class="status s${s}">${s===0?'—':(s===1?'СТЕК ВЫДАН':'ОПЛАЧЕНО')}</span>`;
  }

  // =======================
  //  CORE LOGIC
  // =======================
  function addPlayer(num, name, overwrite=false){
    num = Number(num);
    if(!num) return;
    name = (name||"").trim() || ("Player #"+num);

    const exist = state.players.find(p=>p.num===num);
    if(exist){
      if(!overwrite) return;
      exist.name = name;
      // Ensure entry record exists
      const e = state.entries.find(x=>x.num===num && x.type==='entry');
      if(!e) state.entries.push({id:rid(), num, type:'entry', status: exist.status || 0});
    } else {
      state.players.push({
        num, name,
        status: 0,
        ko: 0,
        outIndex: null,
        placePoints: 0,
        koPoints: 0,
        totalPoints: 0
      });
      state.entries.push({id:rid(), num, type:'entry', status:0});
    }
  }

  function sortPlayers(){
    state.players.sort((a,b)=>{
      const aOut = a.outIndex!=null, bOut = b.outIndex!=null;
      if(aOut!==bOut) return aOut - bOut;      // active first
      if(!aOut && !bOut) return a.num - b.num; // active by num
      return (b.outIndex||0) - (a.outIndex||0);// out: later outs first visually
    });
  }

  function togglePlayerStatus(p){
    p.status = (p.status + 1) % 3; // — → пришёл → оплачено
    const e = state.entries.find(x=>x.num===p.num && x.type==='entry');
    if(e) e.status = p.status;
    state.finalized = false;
  }

  function markOut(p){
    if(p.outIndex!=null) return;
    state.outCounter += 1;
    p.outIndex = state.outCounter;
    state.finalized = false;
  }

  function undoOut(p){
    p.outIndex = null;
    state.finalized = false;
  }

  function deletePlayer(p){
    state.players = state.players.filter(x=>x!==p);
    state.entries = state.entries.filter(e=>e.num!==p.num);
    state.finalized = false;
  }

  function addReEntryForPlayer(num){
    state.entries.push({id:rid(), num:Number(num), type:'re', status:0});
    state.finalized = false;
  }

  function toggleEntryStatus(e){
    e.status = (e.status + 1) % 3; // — → стек выдан → оплачено
    if(e.type==='entry'){
      const pl = state.players.find(p=>p.num===e.num);
      if(pl) pl.status = e.status;
    }
    state.finalized = false;
  }

  function paidCountsAndPool(){
    const paidEntry = state.entries.filter(e=>e.status===2 && e.type==='entry').length;
    const paidRe    = state.entries.filter(e=>e.status===2 && e.type==='re').length;
    const pool = (paidEntry + paidRe) * ENTRY_POINTS;
    return { paidEntry, paidRe, pool, total: state.entries.length };
  }

  function perPlayerCounts(){
    const map = new Map(); // num -> {paidEntry, paidRe, totalEntry, totalRe}
    for(const e of state.entries){
      if(!map.has(e.num)) map.set(e.num, {paidEntry:0, paidRe:0, totalEntry:0, totalRe:0});
      const m = map.get(e.num);
      if(e.type==='entry'){ m.totalEntry++; if(e.status===2) m.paidEntry++; }
      else { m.totalRe++; if(e.status===2) m.paidRe++; }
    }
    return map;
  }

  function computeKoPoints(koCount){
    koCount = Math.max(0, Math.floor(Number(koCount) || 0));
    if(state.mode === "standard") return 0;

    if(state.mode === "cascade"){
      const perKo = CASCADE_POINTS[state.cascadePhase] ?? 50;
      return koCount * perKo;
    }

    if(state.mode === "bloodhunter"){
      return bloodHunterPoints(koCount);
    }

    return 0;
  }

  function refreshKoRulesText(){
    if(state.mode === "standard"){
      elKoRulesText.textContent = "Обычный турнир: KO-очки не начисляются (только пул по местам).";
      return;
    }
    if(state.mode === "cascade"){
      const perKo = CASCADE_POINTS[state.cascadePhase] ?? 50;
      const label = state.cascadePhase === "late"
        ? "До конца поздней регистрации"
        : (state.cascadePhase === "after" ? "После поздней регистрации" : "Финальный стол");
      elKoRulesText.textContent = `CASCADE K.O.: текущая фаза — «${label}». За каждый KO начисляется +${perKo} очков рейтинга.`;
      return;
    }
    if(state.mode === "bloodhunter"){
      elKoRulesText.textContent = "BLOOD HUNTER K.O.: 1-й KO +50, 2-й +75, 3-й +100, 4-й и далее +150 за каждый.";
      return;
    }
  }

  function topOrderList(){
    const alive = state.players.filter(p=>p.outIndex==null);
    const outs  = state.players.filter(p=>p.outIndex!=null).sort((a,b)=>a.outIndex-b.outIndex);
    // Winner is the only alive (must be 1). Then reverse outs for placements.
    return (alive.length ? [alive[0]] : []).concat(outs.reverse());
  }

  function finalizeTournament(){
    const alive = state.players.filter(p=>p.outIndex==null);
    if(alive.length !== 1){
      alert("Финал ещё не завершён: должен остаться 1 игрок в игре.");
      return;
    }

    const { pool } = paidCountsAndPool();
    const ordered = topOrderList();

    // reset points
    state.players.forEach(p=>{
      p.placePoints = 0;
      p.koPoints = computeKoPoints(p.ko);
      p.totalPoints = p.koPoints; // place points will add below
    });

    ordered.forEach((p,i)=>{
      const place = i + 1;
      if(place <= 18){
        p.placePoints = Math.round(pool * (TOP18_PERC[place-1] / 100));
      } else {
        p.placePoints = 0;
      }
      p.koPoints = computeKoPoints(p.ko);
      p.totalPoints = (p.placePoints || 0) + (p.koPoints || 0);
    });

    state.finalized = true;
    save(); render();
    alert("Готово: очки ТОП-18 начислены из пула. KO-очки посчитаны отдельно и добавлены к итогу.");
  }

  // =======================
  //  EXPORTS
  // =======================
  function exportPlayersCsv(){
    const lines = ["num,name,status,ko,outIndex,placePoints,koPoints,totalPoints"];
    state.players.forEach(p=>{
      lines.push([
        p.num,
        csvCell(p.name),
        p.status,
        p.ko||0,
        (p.outIndex==null?"":p.outIndex),
        p.placePoints||0,
        p.koPoints||0,
        p.totalPoints||0
      ].join(","));
    });
    downloadBlob(lines.join("\n"), "capone_players.csv", "text/csv;charset=utf-8");
  }

  function importPlayersCsv(file){
    const r = new FileReader();
    r.onload = ev=>{
      const text = String(ev.target.result||"").trim();
      if(!text){ alert("Файл пуст."); return; }

      const rows = text.split(/\r?\n/);
      const out = [];
      rows.slice(1).forEach(line=>{
        const parsed = parseCsvLine(line);
        if(!parsed || parsed.length < 2) return;
        const num = Number(parsed[0]);
        if(!num) return;
        const name = (parsed[1]||"").trim().replace(/^"|"$/g,'') || ("Player #"+num);
        const status = Number(parsed[2]||0) || 0;
        const ko = Number(parsed[3]||0) || 0;
        const outIndex = (parsed[4]!==undefined && parsed[4]!=="" ) ? Number(parsed[4]) : null;

        out.push({
          num, name,
          status,
          ko,
          outIndex: Number.isFinite(outIndex) ? outIndex : null,
          placePoints: 0,
          koPoints: 0,
          totalPoints: 0
        });
      });

      state.players = out;
      state.entries = out.map(p=>({id:rid(), num:p.num, type:'entry', status:p.status||0}));
      state.outCounter = Math.max(0, ...out.map(p=>p.outIndex||0));
      state.finalized = false;
      save(); render();
    };
    r.readAsText(file,'utf-8');
  }

  function exportResultsTxt(){
    const ordered = topOrderList();
    if(!ordered.length){ alert("Список пуст."); return; }
    const cnt = perPlayerCounts();
    const { paidEntry, paidRe, pool } = paidCountsAndPool();

    const header = [];
    header.push(`All In Capone Club — результаты`);
    header.push(`Пул: (оплаченные входы + оплаченные re-entry) × 120 = (${paidEntry} + ${paidRe}) × 120 = ${pool}`);
    header.push(`Режим: ${state.mode}${state.mode==="cascade" ? " / " + state.cascadePhase : ""}`);
    header.push("");

    const lines = ordered.map((p,i)=>{
      const c = cnt.get(p.num) || {paidEntry:0, paidRe:0, totalEntry:0, totalRe:0};
      const place = i+1;
      return `${place}. ${p.name} (#${p.num}) — итого: ${p.totalPoints||0} (место ${p.placePoints||0} + KO ${p.koPoints||0}) — KO: ${p.ko||0} — entry: ${c.paidEntry}/${c.totalEntry} — re: ${c.paidRe}/${c.totalRe}`;
    });

    downloadBlob(header.concat(lines).join("\n"), "capone_results.txt", "text/plain;charset=utf-8");
  }

  function exportResultsCsv(){
    const ordered = topOrderList();
    if(!ordered.length){ alert("Список пуст."); return; }
    const cnt = perPlayerCounts();

    const header = [
      "place","num","name",
      "paid_entry","paid_re","total_entry","total_re",
      "ko_count","ko_points",
      "place_points","total_points"
    ];
    const lines = [header.join(",")];

    ordered.forEach((p,i)=>{
      const c = cnt.get(p.num) || {paidEntry:0, paidRe:0, totalEntry:0, totalRe:0};
      lines.push([
        i+1,
        p.num,
        csvCell(p.name),
        c.paidEntry,
        c.paidRe,
        c.totalEntry,
        c.totalRe,
        p.ko||0,
        p.koPoints||0,
        p.placePoints||0,
        p.totalPoints||0
      ].join(","));
    });

    downloadBlob(lines.join("\n"), "capone_results.csv", "text/csv;charset=utf-8");
  }

  // =======================
  //  RENDER
  // =======================
  function renderPlayers(){
    tbPlayers.innerHTML = "";
    const cnt = perPlayerCounts();

    state.players.forEach(p=>{
      const isOut = p.outIndex!=null;
      const tr = document.createElement("tr");
      tr.className = isOut ? "outed" : (p.status===2?"paid":(p.status===1?"arrived":""));

      tr.onclick = (ev)=>{
        if(ev.target.closest(".right") || ev.target.closest("input") || ev.target.closest("button")) return;
        togglePlayerStatus(p);
        save(); render();
      };

      const statusHtml = fmtStatus(p.status);
      const c = cnt.get(p.num) || {paidEntry:0, paidRe:0, totalEntry:0, totalRe:0};

      // KO input
      const koInput = document.createElement("input");
      koInput.type = "number";
      koInput.min = "0";
      koInput.value = p.ko||0;
      koInput.style.width = "72px";
      koInput.onchange = ()=>{
        p.ko = Math.max(0, Math.floor(Number(koInput.value)||0));
        // live recompute KO points and totals (even before finalize)
        p.koPoints = computeKoPoints(p.ko);
        p.totalPoints = (p.placePoints||0) + (p.koPoints||0);
        state.finalized = false; // KO changes shouldn't invalidate places, but exports should be consistent
        save(); render();
      };

      const tagCounts = document.createElement("span");
      tagCounts.className = "tag";
      tagCounts.title = "Оплачено/всего: entry и re-entry";
      tagCounts.textContent = `E ${c.paidEntry}/${c.totalEntry} · R ${c.paidRe}/${c.totalRe}`;

      const btnRe = document.createElement("button");
      btnRe.className = "btn";
      btnRe.textContent = "Re-entry +";
      btnRe.onclick = (e)=>{ e.stopPropagation(); addReEntryForPlayer(p.num); save(); render(); };

      const btnOut = document.createElement("button");
      btnOut.className = "btn";
      btnOut.textContent = isOut ? "Отмена АУТ" : "АУТ";
      btnOut.onclick = (e)=>{
        e.stopPropagation();
        if(isOut) undoOut(p); else markOut(p);
        save(); render();
      };

      const btnDel = document.createElement("button");
      btnDel.className = "btn danger";
      btnDel.textContent = "Удалить";
      btnDel.onclick = (e)=>{
        e.stopPropagation();
        if(!confirm(`Удалить ${p.name} (#${p.num})?`)) return;
        deletePlayer(p);
        save(); render();
      };

      const actions = document.createElement("td");
      actions.className = "right";
      actions.append("KO:", koInput, tagCounts, btnRe, btnOut, btnDel);

      // Ensure KO points are up to date
      p.koPoints = computeKoPoints(p.ko);
      p.totalPoints = (p.placePoints||0) + (p.koPoints||0);

      tr.innerHTML = `
        <td>${p.num}</td>
        <td style="text-align:left">${escapeHtml(p.name)} ${isOut?`<span class="small">(аут ${p.outIndex})</span>`:""}</td>
        <td>${statusHtml}</td>
        <td>${p.ko||0}</td>
        <td>${p.koPoints||0}</td>
        <td>${p.placePoints||0}</td>
        <td><strong>${p.totalPoints||0}</strong></td>
      `;
      tr.appendChild(actions);
      tbPlayers.appendChild(tr);
    });
  }

  function renderEntries(){
    tbEntries.innerHTML = "";
    state.entries.forEach(e=>{
      const player = state.players.find(p=>p.num===e.num);
      const tr = document.createElement("tr");
      tr.className = (e.status===2?"paid":(e.status===1?"arrived":""));
      tr.onclick = ()=>{ toggleEntryStatus(e); save(); render(); };

      const tag = e.type==='entry' ? 'вход' : 're-entry';
      tr.innerHTML = `
        <td>${e.num}</td>
        <td style="text-align:left">${player?escapeHtml(player.name):'—'}</td>
        <td>${tag}</td>
        <td>${fmtEntryStatus(e.status)}</td>
      `;
      tbEntries.appendChild(tr);
    });
  }

  function render(){
    // Entry points label fixed
    elEntryPointsLabel.textContent = ENTRY_POINTS;

    // Sort
    sortPlayers();

    // Mode UI
    elMode.value = state.mode;
    elCascadePhase.value = state.cascadePhase;
    elCascadeWrap.style.display = (state.mode === "cascade") ? "" : "none";
    refreshKoRulesText();

    // Update KO points live for all
    state.players.forEach(p=>{
      p.koPoints = computeKoPoints(p.ko);
      p.totalPoints = (p.placePoints||0) + (p.koPoints||0);
    });

    // Counters
    const { paidEntry, paidRe, pool, total } = paidCountsAndPool();
    elPool.textContent = `Очки в пуле: ${pool}`;
    elPaidEntries.textContent = paidEntry;
    elPaidRe.textContent = paidRe;
    elAllRecords.textContent = total;

    // Tables
    renderPlayers();
    renderEntries();

    // Export buttons
    btnExportTxt.disabled = !state.finalized;
    btnExportCsv.disabled = !state.finalized;
  }

  // =======================
  //  BULK
  // =======================
  function parseBulk(text){
    const lines = text.split(/\r?\n/).map(s=>s.trim()).filter(Boolean);
    const out = [];
    for(const line of lines){
      let m = line.match(/^([0-9]+)\s*[\-–:,;\t ]\s*(.+)$/);
      if(m){ out.push({num:Number(m[1]), name:m[2].trim()}); continue; }
      m = line.match(/^([0-9]+)\s+(.+)$/);
      if(m){ out.push({num:Number(m[1]), name:m[2].trim()}); continue; }
      m = line.match(/^([0-9]+)$/);
      if(m){ const n=Number(m[1]); out.push({num:n, name:"Player #"+n}); continue; }
    }
    return out;
  }

  function refreshPreview(){
    const rows = parseBulk(bulkText.value);
    bulkPreview.innerHTML = rows.map(r=>`${r.num} — ${escapeHtml(r.name)}`).join('<br>');
    bulkCount.textContent = `${rows.length} готово`;
    return rows;
  }

  // =======================
  //  EVENTS
  // =======================
  elMode.addEventListener("change", () => {
    state.mode = elMode.value;
    // When switching away from cascade, keep phase saved anyway.
    state.finalized = false;
    save(); render();
  });

  elCascadePhase.addEventListener("change", () => {
    state.cascadePhase = elCascadePhase.value;
    state.finalized = false;
    save(); render();
  });

  btnAdd.addEventListener("click", () => {
    addPlayer(elNum.value, elName.value, false);
    elNum.value = "";
    elName.value = "";
    save(); render();
  });

  btnFinalize.addEventListener("click", () => {
    finalizeTournament();
  });

  btnExportTxt.addEventListener("click", exportResultsTxt);
  btnExportCsv.addEventListener("click", exportResultsCsv);

  btnReset.addEventListener("click", () => {
    if(!confirm("Сбросить турнир?")) return;
    state = structuredClone(defaultState);
    save(); render();
  });

  btnSearch.addEventListener("click", () => {
    const q = (elSearch.value || "").trim().toLowerCase();
    if(!q) return;
    const rows = Array.from(document.querySelectorAll("#tbodyPlayers tr"));
    let found = null;
    for(const r of rows){
      const num = r.children[0]?.textContent?.trim() || "";
      const name = r.children[1]?.textContent?.trim()?.toLowerCase() || "";
      if(name.includes(q) || num === q){ found = r; break; }
    }
    if(found) found.scrollIntoView({behavior:"smooth", block:"center"});
  });

  btnExportPlayersCsv.addEventListener("click", exportPlayersCsv);
  inpImportPlayersCsv.addEventListener("change", (e) => {
    const f = e.target.files[0];
    if(!f) return;
    importPlayersCsv(f);
    e.target.value = "";
  });

  // Backup JSON
  btnExportBackup.addEventListener("click", () => {
    downloadBlob(JSON.stringify(state, null, 2), "capone_backup.json", "application/json;charset=utf-8");
  });
  inpImportBackup.addEventListener("change", (e) => {
    const f = e.target.files[0];
    if(!f) return;
    const r = new FileReader();
    r.onload = ev => {
      try{
        const obj = JSON.parse(String(ev.target.result||""));
        if(!obj || typeof obj !== "object") throw new Error("bad");
        state = structuredClone(defaultState);

        state.mode = (obj.mode === "cascade" || obj.mode === "bloodhunter" || obj.mode === "standard") ? obj.mode : "standard";
        state.cascadePhase = (obj.cascadePhase === "late" || obj.cascadePhase === "after" || obj.cascadePhase === "final") ? obj.cascadePhase : "late";
        state.players = Array.isArray(obj.players) ? obj.players : [];
        state.entries = Array.isArray(obj.entries) ? obj.entries : [];
        state.outCounter = Number(obj.outCounter||0);
        state.finalized = !!obj.finalized;

        // normalize fields
        state.players.forEach(p=>{
          p.num = Number(p.num);
          p.name = String(p.name||"Player #"+p.num);
          p.status = Number(p.status||0);
          p.ko = Math.max(0, Math.floor(Number(p.ko)||0));
          p.outIndex = (p.outIndex===null || p.outIndex===undefined || p.outIndex==="") ? null : Number(p.outIndex);
          p.placePoints = Number(p.placePoints||0);
          p.koPoints = Number(p.koPoints||0);
          p.totalPoints = Number(p.totalPoints||0);
        });

        save(); render();
        alert("Бэкап восстановлен.");
      } catch {
        alert("Не удалось импортировать JSON. Возможно, файл повреждён.");
      }
    };
    r.readAsText(f, "utf-8");
    e.target.value = "";
  });

  // Bulk modal
  btnBulkOpen.addEventListener("click", () => {
    bulkModal.style.display = "flex";
    bulkText.focus();
    refreshPreview();
  });
  btnBulkCancel.addEventListener("click", () => {
    bulkModal.style.display = "none";
    bulkText.value = "";
    bulkPreview.innerHTML = "";
    bulkCount.textContent = "0 готово";
  });
  bulkText.addEventListener("input", refreshPreview);
  btnBulkApply.addEventListener("click", () => {
    const rows = refreshPreview();
    const overwrite = !!bulkOverwrite.checked;
    rows.forEach(r => addPlayer(r.num, r.name, overwrite));
    save(); render();
    bulkModal.style.display = "none";
    bulkText.value = "";
    bulkPreview.innerHTML = "";
    bulkCount.textContent = "0 готово";
  });

  // =======================
  //  INIT
  // =======================
  // Minimal state migration
  state.mode = (state.mode === "cascade" || state.mode === "bloodhunter" || state.mode === "standard") ? state.mode : "standard";
  state.cascadePhase = (state.cascadePhase === "late" || state.cascadePhase === "after" || state.cascadePhase === "final") ? state.cascadePhase : "late";
  if(!Array.isArray(state.players)) state.players = [];
  if(!Array.isArray(state.entries)) state.entries = [];
  if(!Number.isFinite(state.outCounter)) state.outCounter = 0;
  state.players.forEach(p=>{
    if(p.placePoints==null) p.placePoints = 0;
    if(p.koPoints==null) p.koPoints = 0;
    if(p.totalPoints==null) p.totalPoints = 0;
  });

  render();
  save();
})();
</script>
</body>
</html>
