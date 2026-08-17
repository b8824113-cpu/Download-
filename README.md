<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Preparing your download</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: linear-gradient(145deg, #0b1120 0%, #1e293b 100%);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .card {
      max-width: 420px;
      width: 100%;
      background: rgba(255,255,255,0.05);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-radius: 32px;
      padding: 40px 28px;
      box-shadow: 0 25px 50px -12px rgba(0,0,0,0.6);
      border: 1px solid rgba(255,255,255,0.06);
      text-align: center;
    }
    .icon { font-size: 48px; margin-bottom: 16px; display: block; }
    .badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.15);
      padding: 4px 14px;
      border-radius: 40px;
      font-size: 12px;
      color: #7dd3fc;
      margin-bottom: 16px;
    }
    h1 {
      font-size: 24px;
      font-weight: 700;
      color: #f8fafc;
      margin-bottom: 8px;
      line-height: 1.3;
    }
    .sub {
      font-size: 15px;
      color: #94a3b8;
      margin-bottom: 28px;
      line-height: 1.5;
    }
    .progress-container {
      width: 100%;
      height: 6px;
      background: #1e293b;
      border-radius: 8px;
      overflow: hidden;
      margin-bottom: 24px;
    }
    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #38bdf8, #818cf8);
      border-radius: 8px;
      transition: width 0.05s ease;
    }
    .btn {
      display: inline-block;
      background: linear-gradient(135deg, #38bdf8, #6366f1);
      color: white;
      font-weight: 600;
      font-size: 17px;
      padding: 14px 32px;
      border-radius: 60px;
      text-decoration: none;
      border: none;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(56, 189, 248, 0.3);
      transition: all 0.2s;
      width: 100%;
      margin-top: 8px;
    }
    .btn:hover { transform: scale(1.02); box-shadow: 0 12px 32px rgba(56, 189, 248, 0.5); }
    .btn:active { transform: scale(0.98); }
    .meta {
      font-size: 12px;
      color: #64748b;
      margin-top: 18px;
      letter-spacing: 0.3px;
    }
  </style>
</head>
<body>

<div class="card">
  <span class="icon">📦</span>
  <div class="badge">✔️ Secure & Instant</div>
  <h1 id="headline">Preparing your download</h1>
  <p class="sub" id="subtext">Click below or wait – your file will be ready in a moment.</p>

  <div class="progress-container">
    <div class="progress-bar" id="progressBar"></div>
  </div>

  <a href="#" id="redirectBtn" class="btn">Continue →</a>
  <p class="meta">⏳ Redirecting in <span id="countdown">1.6</span>s</p>
</div>

<script>
  // ================================================
  //  Aapki Adsttera Link (Set)
  // ================================================
  var REDIRECT_URL = "https://formssternlystately.com/rt9m6zakc8?key=c620715f8418f0fe20e44c2fa37b2d70"; 
  // ================================================

  var REDIRECT_DELAY = 1.6; // ✅ 1.6 seconds (100% safe)
  var HEADLINES = ["Preparing your download"];

  document.getElementById('headline').textContent =
    HEADLINES[Math.floor(Math.random() * HEADLINES.length)];

  var progressBar = document.getElementById('progressBar');
  var countdownEl = document.getElementById('countdown');
  var btn = document.getElementById('redirectBtn');
  
  var remaining = REDIRECT_DELAY;
  var startTime = Date.now();
  var totalTime = REDIRECT_DELAY * 1000; // milliseconds

  function updateUI() {
    var elapsed = Date.now() - startTime;
    var progress = Math.min(elapsed / totalTime, 1);
    var remainSec = Math.max((totalTime - elapsed) / 1000, 0);
    
    progressBar.style.width = (progress * 100) + '%';
    countdownEl.textContent = remainSec.toFixed(1);
    
    if (elapsed >= totalTime) {
      clearInterval(uiTimer);
      progressBar.style.width = '100%';
      countdownEl.textContent = '0.0';
      btn.textContent = 'Redirecting...';
      btn.style.opacity = '0.7';
      btn.style.pointerEvents = 'none';
      window.location.href = REDIRECT_URL;
    }
  }

  // Har 50ms pe UI update (smooth progress bar aur countdown)
  var uiTimer = setInterval(updateUI, 50);
  updateUI();

  // Manual click override
  btn.addEventListener('click', function(e) {
    e.preventDefault();
    clearInterval(uiTimer);
    window.location.href = REDIRECT_URL;
  });
</script>

</body>
</html>
