<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#08051a">
<title>Binance Prediction â€” Trading Assistant</title>
<style>
:root{--bg:#070515;--panel:#100b27;--panel2:#171039;--line:#39206e;--text:#f5f1ff;--muted:#a99dc7;--purple:#9b4dff;--cyan:#36cfff;--green:#19e879;--red:#ff4567;--yellow:#ffd43b;--shadow:0 0 22px #8b35ff22}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 50% -10%,#29105a 0,#0b0720 42%,var(--bg) 78%);color:var(--text);font:15px/1.45 system-ui,-apple-system,Segoe UI,Roboto,sans-serif;min-height:100vh}
button,input,select{font:inherit}button{cursor:pointer}.app{max-width:1080px;margin:auto;padding:14px 14px 92px}
.topbar{display:flex;align-items:center;justify-content:space-between;gap:10px;margin:4px 0 16px}.brand{display:flex;align-items:center;gap:11px}.logo{width:45px;height:45px;border-radius:14px;background:linear-gradient(135deg,#ffd43b,#f09b00);display:grid;place-items:center;color:#161020;font-weight:1000;font-size:24px;box-shadow:0 0 22px #ffbd2e55}.brand h1{font-size:20px;margin:0;letter-spacing:.2px}.brand p{margin:1px 0 0;color:var(--muted);font-size:12px}.live{border:1px solid #168a55;color:#5bffa1;background:#06351f88;border-radius:30px;padding:7px 12px;font-weight:800;font-size:12px;white-space:nowrap}.live:before{content:"";display:inline-block;width:8px;height:8px;background:var(--green);border-radius:50%;margin-right:7px;box-shadow:0 0 10px var(--green)}
.panel{background:linear-gradient(145deg,#130d2eeb,#09071beb);border:1px solid var(--line);border-radius:19px;padding:15px;margin:12px 0;box-shadow:var(--shadow)}.panel-title{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:12px}.panel-title h2{font-size:16px;margin:0}.muted{color:var(--muted)}.small{font-size:12px}.row{display:flex;align-items:center;gap:10px;flex-wrap:wrap}.between{justify-content:space-between}.grid{display:grid;gap:11px}.grid.market{grid-template-columns:1.2fr 1fr 1fr}.grid.two{grid-template-columns:repeat(2,minmax(0,1fr))}.grid.four{grid-template-columns:repeat(4,minmax(0,1fr))}.coin-select,.control,select,input{background:#0a0820;color:var(--text);border:1px solid #49317a;border-radius:11px;padding:10px 12px;outline:none;min-width:0}.coin-name{display:flex;align-items:center;gap:10px}.coin-icon{width:42px;height:42px;border-radius:50%;display:grid;place-items:center;background:#f39a16;color:white;font-weight:900;font-size:21px}.price{font-size:clamp(23px,4vw,34px);font-weight:900;color:var(--green);letter-spacing:-.8px}.positive{color:var(--green)}.negative{color:var(--red)}.chart-wrap{height:165px;position:relative}.chart-wrap canvas{width:100%;height:100%;display:block}.signal-box{display:grid;grid-template-columns:1.5fr .8fr;gap:10px}.signal-main{border:1px solid #1b9854;background:linear-gradient(120deg,#032b1a,#061d18);border-radius:17px;padding:18px;text-align:center;box-shadow:0 0 18px #00ff7330}.signal-word{font-size:clamp(34px,7vw,58px);font-weight:1000;letter-spacing:1px;color:var(--yellow)}.signal-sub{color:#d8ffe7;font-weight:650}.confidence{border:1px solid var(--line);border-radius:17px;display:grid;place-items:center;padding:12px;background:#0a0820}.confidence strong{font-size:32px}.gauge{width:120px;height:60px;border:10px solid #242044;border-bottom:0;border-radius:100px 100px 0 0;position:relative;overflow:hidden}.gauge:after{content:"";position:absolute;left:0;top:0;height:10px;width:var(--gauge,0%);background:var(--green);box-shadow:0 0 12px var(--green)}
.metric{background:#0b0821;border:1px solid #34215e;border-radius:13px;padding:12px;min-width:0}.metric .label{font-size:12px;color:var(--muted)}.metric .value{font-size:17px;font-weight:800;overflow-wrap:anywhere}.metric .value.green{color:var(--green)}.metric .value.red{color:var(--red)}.metric .value.yellow{color:var(--yellow)}
.indicator{text-align:center;border-right:1px solid #55318c;padding:3px 7px}.indicator:last-child{border:0}.indicator b{display:block;font-size:17px;margin-top:4px}.insight{background:#170d3a;border:1px solid #7433bb;border-radius:14px;padding:13px;flex:1}.btn{border:1px solid #6841a4;background:#171039;color:var(--text);border-radius:11px;padding:10px 13px;font-weight:750}.btn.primary{background:linear-gradient(135deg,#5b17d9,#9d28ff);border-color:#a35cff}.btn.green{background:#06351f;border-color:#168a55;color:#7bffb1}.btn.red{background:#3c1022;border-color:#a52d50;color:#ff8ca4}.btn.yellow{background:#3b2b08;border-color:#a17a19;color:#ffe17a}.btn:disabled{opacity:.45;cursor:not-allowed}.segmented{display:flex;gap:6px;flex-wrap:wrap}.segmented .btn.active{background:#5721a4;border-color:#b17aff;box-shadow:0 0 12px #9b4dff55}.tabs{position:fixed;z-index:10;bottom:0;left:0;right:0;background:#080617f2;backdrop-filter:blur(14px);border-top:1px solid #38215f;display:flex;justify-content:center;padding:9px max(8px,env(safe-area-inset-right)) calc(9px + env(safe-area-inset-bottom));gap:7px}.tab{flex:1;max-width:180px;border:1px solid #3c2868;background:#100b27;color:#bcaedb;border-radius:12px;padding:9px 5px;font-size:12px;font-weight:800}.tab.active{color:white;border-color:#a44cff;background:#28104d;box-shadow:0 0 14px #9b4dff44}.tab span{display:block;font-size:18px;margin-bottom:2px}.view{display:none}.view.active{display:block}.list{display:grid;gap:8px}.list-row{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:11px;border:1px solid #302050;background:#0c0920;border-radius:11px}.badge{display:inline-flex;border-radius:20px;padding:4px 8px;font-size:11px;font-weight:800;background:#241b3d;color:#d6c5ff}.badge.good{background:#06351f;color:#7bffb1}.badge.bad{background:#3d1022;color:#ff91a8}.badge.warn{background:#3b2b08;color:#ffe17a}.table-wrap{overflow:auto}table{border-collapse:collapse;width:100%;min-width:550px;font-size:13px}th,td{text-align:left;padding:10px;border-bottom:1px solid #302050}th{color:var(--muted);font-weight:700}.empty{padding:25px;text-align:center;color:var(--muted);border:1px dashed #49317a;border-radius:12px}.field{display:grid;gap:6px}.field label{font-size:12px;color:var(--muted)}.field input,.field select{width:100%}.notice{border-left:3px solid var(--yellow);padding:9px 12px;background:#30250c55;color:#e9dcae;border-radius:5px;font-size:12px}.footer-note{text-align:center;color:#82769f;font-size:11px;margin:18px 0}.hidden{display:none!important}
body.light{--bg:#f4f0ff;--panel:#fff;--panel2:#f5f0ff;--line:#d3c2f3;--text:#201633;--muted:#716481;background:#f4f0ff;color:var(--text)}body.light .panel,body.light .metric,body.light .confidence,body.light .list-row{background:#fff}body.light .control,body.light select,body.light input{background:#fff;color:#201633}body.light .tabs{background:#ffffffed}body.light .tab{background:#f5f0ff;color:#55436e}
@media(max-width:700px){.grid.market{grid-template-columns:1fr 1fr}.grid.market .chart-card{grid-column:1/-1}.grid.four{grid-template-columns:repeat(2,minmax(0,1fr))}.signal-box{grid-template-columns:1fr .7fr}.indicator{padding:3px}.indicator b{font-size:14px}.panel{padding:12px}.app{padding:10px 10px 90px}}
@media(max-width:420px){.signal-box{grid-template-columns:1fr}.confidence{grid-template-columns:auto 1fr;gap:10px}.confidence .gauge{width:90px}.brand h1{font-size:17px}.grid.two{grid-template-columns:1fr 1fr}}
</style>
</head>
<body>
<div class="app">
  <header class="topbar">
    <div class="brand"><div class="logo">B</div><div><h1>BINANCE Prediction</h1><p>Smart Analysis â€¢ Better Trading</p></div></div>
    <div class="row"><span class="live" id="connectionStatus">Connecting</span><button class="btn" id="refreshBtn" title="Refresh">â†»</button></div>
  </header>

  <main>
    <section class="view active" id="view-market">
      <div class="panel">
        <div class="panel-title"><h2>ðŸ“ˆ Live Market</h2><span class="muted small" id="lastUpdated">à¦¡à§‡à¦Ÿà¦¾ à¦²à§‹à¦¡ à¦¹à¦šà§à¦›à§‡â€¦</span></div>
        <div class="grid market">
          <div class="coin-name"><div class="coin-icon" id="coinIcon">â‚¿</div><div><b id="pairName">BTC/USDT</b><div class="muted small" id="coinFullName">Bitcoin</div></div></div>
          <div><div class="price" id="livePrice">â€”</div><div id="priceChange" class="muted">â€”</div></div>
          <div class="chart-card"><div class="chart-wrap"><canvas id="priceChart"></canvas></div></div>
        </div>
        <div class="grid four" style="margin-top:12px">
          <div class="metric"><div class="label">24H High</div><div class="value" id="high24">â€”</div></div>
          <div class="metric"><div class="label">24H Low</div><div class="value" id="low24">â€”</div></div>
          <div class="metric"><div class="label">24H Volume</div><div class="value" id="volume24">â€”</div></div>
          <div class="metric"><div class="label">Market Trend</div><div class="value yellow" id="marketTrend">Analyzing</div></div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-title"><h2>ðŸŽ¯ Trading Signal</h2><span class="badge warn" id="signalState">Backend required</span></div>
        <div class="row between" style="margin-bottom:12px">
          <div class="segmented" id="modeButtons">
            <button class="btn active" data-mode="SPOT">Spot</button><button class="btn" data-mode="FUTURES">Futures</button>
          </div>
          <div class="segmented" id="timeButtons">
            <button class="btn" data-time="5m">5M</button><button class="btn active" data-time="15m">15M</button><button class="btn" data-time="1h">1H</button>
          </div>
        </div>
        <div class="signal-box">
          <div class="signal-main">
            <div class="signal-word" id="signalWord">WAIT</div>
            <div class="signal-sub" id="signalReason">à¦¸à¦¾à¦°à§à¦­à¦¾à¦° à¦¸à¦¿à¦—à¦¨à§à¦¯à¦¾à¦²à§‡à¦° à¦…à¦ªà§‡à¦•à§à¦·à¦¾à§Ÿ</div>
          </div>
          <div class="confidence"><div><div class="muted small">Confidence</div><div class="gauge" id="confidenceGauge"></div></div><div><strong id="confidenceValue">â€”</strong><div class="muted small">Model score</div></div></div>
        </div>
        <div class="grid two" style="margin-top:10px">
          <div class="metric"><div class="label">â†— Entry Price / Zone</div><div class="value" id="entryPrice">â€”</div></div>
          <div class="metric"><div class="label">ðŸŽ¯ Take Profit 1</div><div class="value green" id="tp1">â€”</div></div>
          <div class="metric"><div class="label">ðŸ›¡ Stop Loss</div><div class="value red" id="stopLoss">â€”</div></div>
          <div class="metric"><div class="label">ðŸŽ¯ Take Profit 2</div><div class="value green" id="tp2">â€”</div></div>
          <div class="metric"><div class="label">ðŸŽ¯ Take Profit 3</div><div class="value green" id="tp3">â€”</div></div>
          <div class="metric"><div class="label">Risk / Reward</div><div class="value yellow" id="riskReward">â€”</div></div>
        </div>
        <div class="row between" style="margin-top:12px"><span class="muted small" id="signalTime">No verified signal</span><button class="btn primary" id="getSignalBtn">Get Signal</button></div>
        <div class="notice" style="margin-top:12px">à¦¸à¦¿à¦—à¦¨à§à¦¯à¦¾à¦² à¦¤à§ˆà¦°à¦¿ à¦“ à¦¯à¦¾à¦šà¦¾à¦‡ à¦¸à¦¾à¦°à§à¦­à¦¾à¦°à§‡ à¦¹à¦¬à§‡à¥¤ Backend à¦¯à§à¦•à§à¦¤ à¦¨à¦¾ à¦¥à¦¾à¦•à¦²à§‡ à¦à¦–à¦¾à¦¨à§‡ WAIT à¦¦à§‡à¦–à¦¾à¦¬à§‡â€”à¦•à§‹à¦¨à§‹ à¦­à§à§Ÿà¦¾ BUY/SELL à¦¬à¦¾ Accuracy à¦¦à§‡à¦–à¦¾à¦¨à§‹ à¦¹à¦¬à§‡ à¦¨à¦¾à¥¤</div>
      </div>

      <div class="panel">
        <div class="panel-title"><h2>ðŸ“Š Technical Analysis</h2><span class="badge">Live candles</span></div>
        <div class="grid four">
          <div class="indicator"><span class="muted small">RSI (14)</span><b id="rsiValue">â€”</b><span class="muted small" id="rsiState">Loading</span></div>
          <div class="indicator"><span class="muted small">MACD</span><b id="macdValue">â€”</b><span class="muted small" id="macdState">Loading</span></div>
          <div class="indicator"><span class="muted small">EMA Trend</span><b id="emaValue">â€”</b><span class="muted small" id="emaState">Loading</span></div>
          <div class="indicator"><span class="muted small">Bollinger</span><b id="bbValue">â€”</b><span class="muted small" id="bbState">Loading</span></div>
        </div>
        <div class="grid two" style="margin-top:12px">
          <div class="metric"><div class="label">Volume Analysis</div><div class="value" id="volumeAnalysis">â€”</div></div>
          <div class="metric"><div class="label">ATR (14)</div><div class="value" id="atrValue">â€”</div></div>
          <div class="metric"><div class="label">Support</div><div class="value" id="supportValue">â€”</div></div>
          <div class="metric"><div class="label">Resistance</div><div class="value" id="resistanceValue">â€”</div></div>
        </div>
      </div>
      <div class="panel">
        <div class="panel-title"><h2>ðŸ’¡ Key Insights</h2><button class="btn" id="viewChartBtn">â†— View Chart</button></div>
        <div id="keyInsights" class="insight">à¦²à¦¾à¦‡à¦­ à¦•à§à¦¯à¦¾à¦¨à§à¦¡à§‡à¦² à¦¡à§‡à¦Ÿà¦¾ à¦¬à¦¿à¦¶à§à¦²à§‡à¦·à¦£ à¦¹à¦šà§à¦›à§‡à¥¤ AI explanation à¦ªà§‡à¦¤à§‡ Backend/API à¦¸à¦‚à¦¯à§‹à¦— à¦ªà§à¦°à§Ÿà§‹à¦œà¦¨à¥¤</div>
      </div>
      <div class="panel">
        <div class="panel-title"><h2>âš™ï¸ Market Controls</h2><button class="btn" id="favoriteBtn">â˜† Favourite</button></div>
        <div class="grid two">
          <div class="field"><label>Trading Pair</label><select id="coinSelect"><option value="BTCUSDT">BTC/USDT</option><option value="ETHUSDT">ETH/USDT</option><option value="SOLUSDT">SOL/USDT</option><option value="BNBUSDT">BNB/USDT</option></select></div>
          <div class="field"><label>Market Type</label><select id="marketSelect"><option value="SPOT">Spot</option><option value="FUTURES">Futures</option></select></div>
        </div>
      </div>
    </section>

    <section class="view" id="view-history">
      <div class="panel"><div class="panel-title"><h2>ðŸ•˜ Signal History</h2><button class="btn" id="historyRefresh">Refresh</button></div>
        <div class="row"><select id="historyMode" class="control"><option value="ALL">All markets</option><option value="SPOT">Spot</option><option value="FUTURES">Futures</option></select><select id="historySymbol" class="control"><option value="ALL">All coins</option><option>BTCUSDT</option><option>ETHUSDT</option><option>SOLUSDT</option><option>BNBUSDT</option></select></div>
        <div id="historyList" class="empty" style="margin-top:12px">à¦à¦–à¦¨à§‹ à¦•à§‹à¦¨à§‹ à¦¸à¦¾à¦°à§à¦­à¦¾à¦°-à¦¸à¦‚à¦°à¦•à§à¦·à¦¿à¦¤ à¦¸à¦¿à¦—à¦¨à§à¦¯à¦¾à¦² à¦¨à§‡à¦‡à¥¤</div>
      </div>
    </section>

    <section class="view" id="view-accuracy">
      <div class="panel"><div class="panel-title"><h2>ðŸ† Accuracy & Performance</h2><span class="badge warn">Verified data only</span></div>
        <div class="grid four">
          <div class="metric"><div class="label">Verified Signals</div><div class="value" id="verifiedCount">â€”</div></div>
          <div class="metric"><div class="label">Win</div><div class="value green" id="winCount">â€”</div></div>
          <div class="metric"><div class="label">Loss</div><div class="value red" id="lossCount">â€”</div></div>
          <div class="metric"><div class="label">Win Rate</div><div class="value yellow" id="winRate">â€”</div></div>
        </div>
        <div class="grid two" style="margin-top:12px">
          <div class="metric"><div class="label">Spot Accuracy</div><div class="value" id="spotAccuracy">â€”</div></div>
          <div class="metric"><div class="label">Futures Accuracy</div><div class="value" id="futuresAccuracy">â€”</div></div>
          <div class="metric"><div class="label">Daily Accuracy</div><div class="value" id="dailyAccuracy">â€”</div></div>
          <div class="metric"><div class="label">Monthly Accuracy</div><div class="value" id="monthlyAccuracy">â€”</div></div>
          <div class="metric"><div class="label">Net P/L</div><div class="value" id="netPL">â€”</div></div>
          <div class="metric"><div class="label">Pending</div><div class="value" id="pendingCount">â€”</div></div>
        </div>
        <div class="notice" style="margin-top:12px">Accuracy à¦•à§‡à¦¬à¦² à¦®à§‡à§Ÿà¦¾à¦¦ à¦¶à§‡à¦· à¦¹à¦“à§Ÿà¦¾ à¦“ à¦¯à¦¾à¦šà¦¾à¦‡ à¦•à¦°à¦¾ à¦¸à¦¿à¦—à¦¨à§à¦¯à¦¾à¦² à¦¥à§‡à¦•à§‡ à¦¹à¦¿à¦¸à¦¾à¦¬ à¦¹à¦¬à§‡à¥¤ Confidence score à¦ªà§à¦°à¦•à§ƒà¦¤ win rate à¦¨à§Ÿà¥¤</div>
      </div>
      <div class="panel"><div class="panel-title"><h2>ðŸ“… Performance Breakdown</h2></div><div id="accuracyBreakdown" class="empty">Backend accuracy endpoint à¦¯à§à¦•à§à¦¤ à¦¹à¦²à§‡ coin à¦“ timeframe à¦…à¦¨à§à¦¯à¦¾à§Ÿà§€ à¦°à¦¿à¦ªà§‹à¦°à§à¦Ÿ à¦¦à§‡à¦–à¦¾à¦¬à§‡à¥¤</div></div>
    </section>

    <section class="view" id="view-settings">
      <div class="panel"><div class="panel-title"><h2>âš™ï¸ Settings</h2></div>
        <div class="grid two">
          <div class="field"><label>Language</label><select id="languageSelect"><option value="bn">à¦¬à¦¾à¦‚à¦²à¦¾</option><option value="en">English</option></select></div>
          <div class="field"><label>Theme</label><select id="themeSelect"><option value="dark">Dark Neon</option><option value="light">Light</option></select></div>
          <div class="field"><label>Default Timeframe</label><select id="defaultTime"><option value="5m">5 Minutes</option><option value="15m" selected>15 Minutes</option><option value="1h">1 Hour</option></select></div>
          <div class="field"><label>Daily Trade Limit (guide)</label><input id="dailyLimit" type="number" min="1" max="20" value="5"></div>
          <div class="field"><label>Account Balance (USDT)</label><input id="accountBalance" type="number" min="0" step="0.01" value="50"></div>
          <div class="field"><label>Per Trade Notional (USDT)</label><input id="tradeAmount" type="number" min="1" step="0.01" value="5"></div>
          <div class="field"><label>Risk per trade (%)</label><input id="riskPercent" type="number" min="0.1" max="2" step="0.1" value="1"></div>
          <div class="field"><label>Futures Leverage (calculator only)</label><select id="leverage"><option>1</option><option>2</option><option>3</option><option>5</option><option>10</option></select></div>
        </div>
        <div class="row" style="margin-top:12px"><button class="btn primary" id="saveSettings">Save Settings</button><button class="btn" id="themeToggle">Toggle Theme</button></div>
      </div>
      <div class="panel"><div class="panel-title"><h2>ðŸ§® Risk Calculator</h2></div>
        <div class="grid two">
          <div class="field"><label>Entry Price</label><input id="calcEntry" type="number" placeholder="e.g. 60000"></div>
          <div class="field"><label>Stop Loss Price</label><input id="calcStop" type="number" placeholder="e.g. 59400"></div>
          <div class="field"><label>Risk Amount (USDT)</label><input id="calcRisk" type="number" value="0.50" step="0.01"></div>
          <div class="field"><label>Leverage</label><input id="calcLev" type="number" value="1" min="1"></div>
        </div>
        <button class="btn primary" id="calculateRisk" style="margin-top:12px">Calculate Position</button><div id="riskResult" class="metric" style="margin-top:10px">à¦¹à¦¿à¦¸à¦¾à¦¬à§‡à¦° à¦œà¦¨à§à¦¯ à¦¤à¦¥à§à¦¯ à¦¦à¦¿à¦¨à¥¤</div>
      </div>
      <div class="panel"><div class="panel-title"><h2>ðŸ”” Notifications</h2></div>
        <label class="row"><input type="checkbox" id="notifySignal"> New signal alert (browser/Telegram integration needed)</label>
        <label class="row"><input type="checkbox" id="notifyStrong"> Strong signal alert</label>
        <label class="row"><input type="checkbox" id="notifyTP"> Take Profit / Stop Loss alert</label>
      </div>
      <div class="panel"><div class="panel-title"><h2>ðŸ” Connection & Admin</h2></div>
        <div class="field"><label>Backend Function URL (configure before deployment)</label><input id="backendUrl" type="url" placeholder="https://YOUR_PROJECT.supabase.co/functions/v1/super-worker"></div>
        <button class="btn primary" id="saveBackend" style="margin-top:10px">Save Backend URL</button>
        <p class="muted small">Admin Panel-à¦à¦° UI/API à¦¨à¦¿à¦°à¦¾à¦ªà¦¦à¦­à¦¾à¦¬à§‡ à¦†à¦²à¦¾à¦¦à¦¾ Admin authorization à¦¦à¦¿à§Ÿà§‡ à¦¤à§ˆà¦°à¦¿ à¦•à¦°à¦¤à§‡ à¦¹à¦¬à§‡à¥¤ à¦à¦–à¦¾à¦¨à§‡ à¦•à§‹à¦¨à§‹ Secret Key à¦°à¦¾à¦–à¦¾ à¦¯à¦¾à¦¬à§‡ à¦¨à¦¾à¥¤</p>
        <div id="backendStatus" class="notice">Backend URL à¦¸à§‡à¦Ÿ à¦•à¦°à¦¾ à¦¹à§Ÿà¦¨à¦¿à¥¤ Live market à¦“ technical indicators à¦šà¦²à¦¬à§‡; server-generated signals/history/accuracy à¦¬à¦¨à§à¦§ à¦¥à¦¾à¦•à¦¬à§‡à¥¤</div>
      </div>
    </section>
  </main>
  <div class="footer-note">Trading Assistant â€¢ Educational use only â€¢ No guaranteed returns â€¢ Not financial advice</div>
</div>

<nav class="tabs">
  <button class="tab active" data-view="market"><span>â–¥</span>Market</button>
  <button class="tab" data-view="history"><span>â—·</span>History</button>
  <button class="tab" data-view="accuracy"><span>ðŸ†</span>Accuracy</button>
  <button class="tab" data-view="settings"><span>âš™</span>Settings</button>
</nav>

<script>
(() => {
'use strict';
const $ = id => document.getElementById(id);
const state = {symbol:'BTCUSDT',mode:'SPOT',timeframe:'15m',price:0,change:0,klines:[],ticker:null,favorite:false,backendUrl:'',settings:{}};
const names={BTCUSDT:['Bitcoin','â‚¿'],ETHUSDT:['Ethereum','Îž'],SOLUSDT:['Solana','â—Ž'],BNBUSDT:['BNB','â—†']};
const fmt=(n,d=2)=>Number.isFinite(Number(n))?Number(n).toLocaleString('en-US',{minimumFractionDigits:d,maximumFractionDigits:d}):'â€”';
const fmtPrice=n=>Number.isFinite(Number(n))?'$'+Number(n).toLocaleString('en-US',{maximumFractionDigits:Number(n)>100?2:5}):'â€”';
const setText=(id,v)=>$(id).textContent=v;
const apiBase=()=>state.backendUrl.replace(/\/+$/,'');
function status(text,ok=false){setText('connectionStatus',text);$('connectionStatus').style.color=ok?'#5bffa1':'#ffd66b';}
function initTelegram(){try{const tg=window.Telegram?.WebApp;if(tg){tg.ready();tg.expand();return tg.initData||''}}catch(e){}return '';}
const telegramInitData=initTelegram();

async function fetchJSON(url,options={}){const r=await fetch(url,options);if(!r.ok)throw new Error('HTTP '+r.status);return r.json();}
async function loadTicker(){
  try{
    const d=await fetchJSON('https://api.binance.com/api/v3/ticker/24hr?symbol='+state.symbol);
    state.ticker=d;state.price=Number(d.lastPrice);state.change=Number(d.priceChangePercent);
    setText('livePrice',fmtPrice(state.price));setText('priceChange',(state.change>=0?'+':'')+fmt(state.change,2)+'% '+(state.change>=0?'â–²':'â–¼'));
    $('priceChange').className=state.change>=0?'positive':'negative';
    setText('high24',fmtPrice(d.highPrice));setText('low24',fmtPrice(d.lowPrice));setText('volume24',Number(d.quoteVolume).toLocaleString('en-US',{maximumFractionDigits:0})+' USDT');
    setText('pairName',state.symbol.replace('USDT','/USDT'));setText('coinFullName',names[state.symbol]?.[0]||state.symbol);setText('coinIcon',names[state.symbol]?.[1]||'â—');
    setText('lastUpdated','Updated '+new Date().toLocaleTimeString());
    status('Live Market',true);
  }catch(e){status('Market API unavailable');setText('lastUpdated','Price data unavailable');}
}
async function loadKlines(){
  try{
    const interval=state.timeframe;
    const d=await fetchJSON('https://api.binance.com/api/v3/klines?symbol='+state.symbol+'&interval='+interval+'&limit=150');
    state.klines=d.map(k=>({time:k[0],open:+k[1],high:+k[2],low:+k[3],close:+k[4],volume:+k[5]}));
    drawChart();calculateIndicators();
  }catch(e){['rsiValue','macdValue','emaValue','bbValue','atrValue','supportValue','resistanceValue'].forEach(id=>setText(id,'â€”'));setText('keyInsights','Candle data unavailable. à¦ªà¦°à§‡ à¦†à¦¬à¦¾à¦° à¦šà§‡à¦·à§à¦Ÿà¦¾ à¦•à¦°à§à¦¨à¥¤');}
}
function drawChart(){
 const c=$('priceChart'),ctx=c.getContext('2d'),w=c.clientWidth,h=c.clientHeight,dpr=window.devicePixelRatio||1;
 c.width=w*dpr;c.height=h*dpr;ctx.scale(dpr,dpr);ctx.clearRect(0,0,w,h);
 const data=state.klines.slice(-55);if(data.length<2)return;
 const min=Math.min(...data.map(x=>x.low)),max=Math.max(...data.map(x=>x.high)),range=max-min||1;
 const pad=8,slot=w/data.length,candle=Math.max(3,slot*.56);
 data.forEach((x,i)=>{const xx=i*slot+slot/2,y=v=>h-pad-(v-min)/range*(h-pad*2);
 ctx.strokeStyle=x.close>=x.open?'#19e879':'#ff4567';ctx.fillStyle=ctx.strokeStyle;ctx.lineWidth=1;
 ctx.beginPath();ctx.moveTo(xx,y(x.high));ctx.lineTo(xx,y(x.low));ctx.stroke();
 const top=Math.min(y(x.open),y(x.close)),height=Math.max(2,Math.abs(y(x.open)-y(x.close)));
 ctx.fillRect(xx-candle/2,top,candle,height);
 });
}
function ema(values,period){if(values.length<period)return [];const k=2/(period+1),out=[];let prev=values.slice(0,period).reduce((a,b)=>a+b,0)/period;out[period-1]=prev;for(let i=period;i<values.length;i++){prev=values[i]*k+prev*(1-k);out[i]=prev;}return out;}
function rsi(values,p=14){if(values.length<=p)return null;let gains=0,loss=0;for(let i=1;i<=p;i++){let d=values[i]-values[i-1];if(d>0)gains+=d;else loss-=d;}let ag=gains/p,al=loss/p;for(let i=p+1;i<values.length;i++){let d=values[i]-values[i-1];ag=(ag*(p-1)+Math.max(d,0))/p;al=(al*(p-1)+Math.max(-d,0))/p;}return al===0?100:100-100/(1+ag/al);}
function calculateIndicators(){
 const a=state.klines;if(a.length<30)return;const closes=a.map(x=>x.close),last=closes.at(-1),r=rsi(closes),e9=ema(closes,9),e21=ema(closes,21),e12=ema(closes,12),e26=ema(closes,26);
 const macd=e12.at(-1)-e26.at(-1),signalSeries=[];for(let i=0;i<closes.length;i++){if(e12[i]!==undefined&&e26[i]!==undefined)signalSeries.push(e12[i]-e26[i]);}
 const sig=ema(signalSeries,9).at(-1),hist=macd-sig;
 const slice=closes.slice(-20),mean=slice.reduce((x,y)=>x+y,0)/slice.length,sd=Math.sqrt(slice.reduce((s,v)=>s+(v-mean)**2,0)/slice.length),upper=mean+2*sd,lower=mean-2*sd;
 const trs=a.slice(1).map((x,i)=>Math.max(x.high-x.low,Math.abs(x.high-a[i].close),Math.abs(x.low-a[i].close))),atr=trs.slice(-14).reduce((x,y)=>x+y,0)/Math.min(14,trs.length);
 const vol=a.slice(-20).map(x=>x.volume),avg=vol.reduce((x,y)=>x+y,0)/vol.length,volNow=vol.at(-1);
 const support=Math.min(...a.slice(-20).map(x=>x.low)),resistance=Math.max(...a.slice(-20).map(x=>x.high));
 setText('rsiValue',fmt(r,1));setText('rsiState',r>70?'Overbought':r<30?'Oversold':'Neutral');
 setText('macdValue',hist>=0?'Bullish':'Bearish');setText('macdState','Histogram '+fmt(hist,4));
 setText('emaValue',e9.at(-1)>e21.at(-1)?'Uptrend':'Downtrend');setText('emaState','EMA 9 / 21');
 setText('bbValue',last>upper?'Upper Break':last<lower?'Lower Break':last>mean?'Upper Half':'Lower Half');setText('bbState','20, 2');
 setText('volumeAnalysis',volNow>avg?'Above average':'Below average');setText('atrValue',fmtPrice(atr));
 setText('supportValue',fmtPrice(support));setText('resistanceValue',fmtPrice(resistance));
 const trend=e9.at(-1)>e21.at(-1)&&hist>0?'Bullish':e9.at(-1)<e21.at(-1)&&hist<0?'Bearish':'Sideways';
 setText('marketTrend',trend);
 setText('keyInsights',`à¦¬à¦°à§à¦¤à¦®à¦¾à¦¨ à¦Ÿà§‡à¦•à¦¨à¦¿à¦•à§à¦¯à¦¾à¦² à¦…à¦¬à¦¸à§à¦¥à¦¾: ${trend}à¥¤ RSI ${fmt(r,1)}, MACD ${hist>=0?'positive':'negative'}, volume ${volNow>avg?'average-à¦à¦° à¦‰à¦ªà¦°à§‡':'average-à¦à¦° à¦¨à¦¿à¦šà§‡'}à¥¤ à¦à¦Ÿà¦¿ à¦¶à§à¦§à§ indicator summaryâ€”à¦¸à§à¦¬à¦¤à¦¨à§à¦¤à§à¦° à¦Ÿà§à¦°à§‡à¦¡ à¦¸à¦¿à¦—à¦¨à§à¦¯à¦¾à¦² à¦¨à§Ÿà¥¤`);
}
async function getSignal(){
 if(!apiBase()){setText('signalWord','WAIT');setText('signalReason','Backend URL à¦¸à§‡à¦Ÿ à¦•à¦°à§à¦¨');setText('signalState','Backend required');return;}
 $('getSignalBtn').disabled=true;setText('signalReason','à¦¸à¦¾à¦°à§à¦­à¦¾à¦° à¦¬à¦¿à¦¶à§à¦²à§‡à¦·à¦£ à¦•à¦°à¦›à§‡â€¦');
 try{
  const data=await fetchJSON(apiBase(),{method:'POST',headers:{'Content-Type':'application/json','Authorization':telegramInitData?'tma '+telegramInitData:''},body:JSON.stringify({action:'get_signal',initData:telegramInitData,symbol:state.symbol,marketType:state.mode,timeframe:state.timeframe})});
  const s=data.signal||data;
  const allowed=['BUY','SELL','LONG','SHORT','WAIT'];
  const side=String(s.side||s.signal||'WAIT').toUpperCase();
  if(!allowed.includes(side))throw new Error('Invalid signal response');
  setText('signalWord',side);$('signalWord').style.color=['BUY','LONG'].includes(side)?'var(--green)':side==='WAIT'?'var(--yellow)':'var(--red)';
  setText('signalReason',s.reason||s.explanation||'à¦¸à¦¾à¦°à§à¦­à¦¾à¦° à¦¥à§‡à¦•à§‡ à¦¸à¦¿à¦—à¦¨à§à¦¯à¦¾à¦² à¦ªà¦¾à¦“à§Ÿà¦¾ à¦—à§‡à¦›à§‡');
  const conf=Number(s.confidence);setText('confidenceValue',Number.isFinite(conf)?Math.round(conf)+'%':'â€”');$('confidenceGauge').style.setProperty('--gauge',(Number.isFinite(conf)?Math.max(0,Math.min(100,conf)):0)+'%');
  setText('entryPrice',s.entryZone||s.entryPrice||'â€”');setText('stopLoss',s.stopLoss??'â€”');setText('tp1',s.takeProfit1??'â€”');setText('tp2',s.takeProfit2??'â€”');setText('tp3',s.takeProfit3??'â€”');setText('riskReward',s.riskReward??'â€”');
  setText('signalTime',s.createdAt?'Created '+new Date(s.createdAt).toLocaleString():'Server signal received');setText('signalState','Server signal');
 }catch(e){setText('signalWord','WAIT');setText('signalReason','à¦¸à¦¾à¦°à§à¦­à¦¾à¦° à¦¸à¦¿à¦—à¦¨à§à¦¯à¦¾à¦² à¦ªà¦¾à¦“à§Ÿà¦¾ à¦¯à¦¾à§Ÿà¦¨à¦¿: '+e.message);setText('signalState','Unavailable');}
 finally{$('getSignalBtn').disabled=false;}
}
async function backendAction(action,extra={}){
 if(!apiBase())throw new Error('Backend URL not configured');
 return fetchJSON(apiBase(),{method:'POST',headers:{'Content-Type':'application/json','Authorization':telegramInitData?'tma '+telegramInitData:''},body:JSON.stringify({action,initData:telegramInitData,...extra})});
}
async function loadHistory(){
 $('historyList').textContent='à¦²à§‹à¦¡ à¦¹à¦šà§à¦›à§‡â€¦';
 try{const d=await backendAction('get_history',{marketType:$('historyMode').value,symbol:$('historySymbol').value});const rows=d.items||d.history||[];
 if(!rows.length){$('historyList').className='empty';$('historyList').textContent='à¦•à§‹à¦¨à§‹ à¦¸à¦¿à¦—à¦¨à§à¦¯à¦¾à¦² à¦ªà¦¾à¦“à§Ÿà¦¾ à¦¯à¦¾à§Ÿà¦¨à¦¿à¥¤';return;}
 $('historyList').className='table-wrap';$('historyList').innerHTML='<table><thead><tr><th>Time</th><th>Pair</th><th>Mode</th><th>Signal</th><th>Result</th></tr></thead><tbody>'+rows.map(x=>`<tr><td>${escapeHTML(x.createdAt||'')}</td><td>${escapeHTML(x.symbol||'')}</td><td>${escapeHTML(x.marketType||'')}</td><td>${escapeHTML(x.side||'')}</td><td>${escapeHTML(x.result||'Pending')}</td></tr>`).join('')+'</tbody></table>';
 }catch(e){$('historyList').className='empty';$('historyList').textContent='History API à¦¸à¦‚à¦¯à§à¦•à§à¦¤ à¦¹à§Ÿà¦¨à¦¿ à¦¬à¦¾ à¦¡à§‡à¦Ÿà¦¾ à¦ªà¦¾à¦“à§Ÿà¦¾ à¦¯à¦¾à§Ÿà¦¨à¦¿à¥¤';}
}
async function loadAccuracy(){
 try{const d=await backendAction('get_accuracy');const a=d.accuracy||d;
 setText('verifiedCount',a.verified??'â€”');setText('winCount',a.wins??'â€”');setText('lossCount',a.losses??'â€”');setText('winRate',Number.isFinite(Number(a.winRate))?fmt(a.winRate,1)+'%':'â€”');
 setText('spotAccuracy',a.spotAccuracy??'â€”');setText('futuresAccuracy',a.futuresAccuracy??'â€”');setText('dailyAccuracy',a.dailyAccuracy??'â€”');setText('monthlyAccuracy',a.monthlyAccuracy??'â€”');setText('netPL',a.netPL??'â€”');setText('pendingCount',a.pending??'â€”');
 $('accuracyBreakdown').textContent='à¦¸à¦¾à¦°à§à¦­à¦¾à¦°à§‡à¦° à¦¯à¦¾à¦šà¦¾à¦‡à¦•à§ƒà¦¤ à¦°à¦¿à¦ªà§‹à¦°à§à¦Ÿ à¦²à§‹à¦¡ à¦¹à§Ÿà§‡à¦›à§‡à¥¤';
 }catch(e){$('accuracyBreakdown').textContent='Accuracy API à¦¯à§à¦•à§à¦¤ à¦¹à§Ÿà¦¨à¦¿à¥¤ à¦•à§‹à¦¨à§‹ à¦…à¦¨à§à¦®à¦¾à¦¨à¦­à¦¿à¦¤à§à¦¤à¦¿à¦• à¦¶à¦¤à¦¾à¦‚à¦¶ à¦¦à§‡à¦–à¦¾à¦¨à§‹ à¦¹à¦šà§à¦›à§‡ à¦¨à¦¾à¥¤';}
}
function escapeHTML(v){return String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function selectSymbol(v){state.symbol=v;loadAll();}
function loadAll(){loadTicker();loadKlines();getSignal();}
function bind(){
 document.querySelectorAll('.tab').forEach(b=>b.addEventListener('click',()=>{document.querySelectorAll('.tab').forEach(x=>x.classList.toggle('active',x===b));document.querySelectorAll('.view').forEach(x=>x.classList.toggle('active',x.id==='view-'+b.dataset.view));if(b.dataset.view==='history')loadHistory();if(b.dataset.view==='accuracy')loadAccuracy();}));
 document.querySelectorAll('[data-mode]').forEach(b=>b.addEventListener('click',()=>{state.mode=b.dataset.mode;$('marketSelect').value=state.mode;document.querySelectorAll('[data-mode]').forEach(x=>x.classList.toggle('active',x===b));getSignal();}));
 document.querySelectorAll('[data-time]').forEach(b=>b.addEventListener('click',()=>{state.timeframe=b.dataset.time;document.querySelectorAll('[data-time]').forEach(x=>x.classList.toggle('active',x===b));loadKlines();getSignal();}));
 $('coinSelect').addEventListener('change',e=>selectSymbol(e.target.value));$('marketSelect').addEventListener('change',e=>{state.mode=e.target.value;document.querySelectorAll('[data-mode]').forEach(x=>x.classList.toggle('active',x.dataset.mode===state.mode));getSignal();});
 $('refreshBtn').onclick=loadAll;$('getSignalBtn').onclick=getSignal;$('historyRefresh').onclick=loadHistory;$('viewChartBtn').onclick=()=>window.open('https://www.tradingview.com/chart/?symbol=BINANCE:'+state.symbol,'_blank','noopener');
 $('favoriteBtn').onclick=()=>{state.favorite=!state.favorite;$('favoriteBtn').textContent=state.favorite?'â˜… Favourite':'â˜† Favourite';};
 $('saveBackend').onclick=()=>{const v=$('backendUrl').value.trim();if(v&&!/^https:\/\/.+/.test(v)){alert('HTTPS Supabase Function URL à¦¦à¦¿à¦¨à¥¤');return;}state.backendUrl=v;localStorage.setItem('bp_backend_url',v);$('backendStatus').textContent=v?'Backend URL à¦¸à¦‚à¦°à¦•à§à¦·à¦¿à¦¤à¥¤ Endpoint contract à¦†à¦ªà¦¨à¦¾à¦° super-worker-à¦ implement à¦•à¦°à¦¤à§‡ à¦¹à¦¬à§‡à¥¤':'Backend URL à¦¸à¦°à¦¾à¦¨à§‹ à¦¹à§Ÿà§‡à¦›à§‡à¥¤';getSignal();};
 $('saveSettings').onclick=()=>{state.settings={dailyLimit:$('dailyLimit').value,accountBalance:$('accountBalance').value,tradeAmount:$('tradeAmount').value,riskPercent:$('riskPercent').value,leverage:$('leverage').value,defaultTime:$('defaultTime').value};localStorage.setItem('bp_settings',JSON.stringify(state.settings));alert('Settings saved on this device.');};
 $('themeSelect').onchange=()=>document.body.classList.toggle('light',$('themeSelect').value==='light');$('themeToggle').onclick=()=>{document.body.classList.toggle('light');$('themeSelect').value=document.body.classList.contains('light')?'light':'dark';};
 $('calculateRisk').onclick=()=>{const entry=+$('calcEntry').value,stop=+$('calcStop').value,risk=+$('calcRisk').value,lev=Math.max(1,+$('calcLev').value||1);if(!(entry>0&&stop>0&&entry!==stop&&risk>0)){ $('riskResult').textContent='à¦¸à¦ à¦¿à¦• Entry, Stop à¦à¦¬à¦‚ Risk à¦¦à¦¿à¦¨à¥¤';return;}const distance=Math.abs(entry-stop),qty=risk/distance,notional=qty*entry,margin=notional/lev;$('riskResult').innerHTML=`<b>Position quantity:</b> ${fmt(qty,6)}<br><b>Notional:</b> ${fmtPrice(notional)}<br><b>Estimated margin:</b> ${fmtPrice(margin)}<br><span class="muted small">Fees, slippage à¦“ liquidation buffer à¦¬à¦¾à¦¦à§‡à¥¤`;};
 $('defaultTime').onchange=()=>{state.timeframe=$('defaultTime').value;document.querySelectorAll('[data-time]').forEach(x=>x.classList.toggle('active',x.dataset.time===state.timeframe));loadKlines();getSignal();};
}
function restore(){
 state.backendUrl=localStorage.getItem('bp_backend_url')||'';$('backendUrl').value=state.backendUrl;
 try{const s=JSON.parse(localStorage.getItem('bp_settings')||'{}');Object.entries(s).forEach(([k,v])=>{const ids={dailyLimit:'dailyLimit',accountBalance:'accountBalance',tradeAmount:'tradeAmount',riskPercent:'riskPercent',leverage:'leverage',defaultTime:'defaultTime'};if(ids[k])$(ids[k]).value=v;});}catch(e){}
 if(state.backendUrl)$('backendStatus').textContent='Saved backend URL à¦ªà¦¾à¦“à§Ÿà¦¾ à¦—à§‡à¦›à§‡à¥¤ Endpoint contract implement à¦¥à¦¾à¦•à¦¤à§‡ à¦¹à¦¬à§‡à¥¤';
}
bind();restore();loadAll();
setInterval(loadTicker,15000);setInterval(()=>{loadKlines();getSignal();},60000);
window.addEventListener('resize',drawChart);
})();
</script>
</body>
</html>
