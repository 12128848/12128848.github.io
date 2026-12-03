---
layout: home
list_title: "posts"
---

<canvas class="cp-stars" aria-hidden="true"></canvas>
<div class="cp-hud" aria-hidden="true"><span class="hud-tl"></span><span class="hud-tr"></span><span class="hud-bl"></span><span class="hud-br"></span></div>
<div class="cp-sweep" aria-hidden="true"></div>

<div class="cp-hero">
  <canvas class="cp-rain" aria-hidden="true"></canvas>

  <div class="cp-window">
    <div class="cp-bar">
      <span class="cp-dot"></span><span class="cp-dot"></span><span class="cp-dot"></span>
      <span class="cp-bar-title">visitor@12128848: ~/profile</span>
      <span class="cp-signal" aria-hidden="true"><i></i><i></i><i></i><i></i></span>
      <span class="cp-bar-tag">secure</span>
    </div>
    <div class="cp-body">
      <div class="cp-boot">
        <div class="cp-log"><span class="k">[boot]</span> mount /dev/profile ............ <span class="ok">OK</span></div>
        <div class="cp-log"><span class="k">[load]</span> modules: web · crypto · misc .... <span class="ok">OK</span></div>
        <div class="cp-log"><span class="k">[auth]</span> handshake / 256-bit ............ <span class="ok">GRANTED</span></div>
      </div>

      <div class="cp-prompt"><span class="cp-ps1">visitor@liu:~$</span> <span class="cp-cmd">whoami</span></div>
      <div class="cp-handle" data-text="12128848">12128848</div>
      <p class="cp-sub">Information Security Student <span class="cp-slash">//</span> CTF Player</p>
      <div class="cp-pills">
        <span class="cp-pill">status: online</span>
        <span class="cp-pill">focus: web security</span>
        <span class="cp-pill cp-pill--pink">mode: ctf</span>
      </div>
    </div>
  </div>

  <aside class="cp-aside">
    <div class="cp-card">
      <div class="cp-card-title">capability <em>4/6</em></div>
      <div class="cp-metric">
        <div class="cp-metric-head"><span>web 安全</span><b>82%</b></div>
        <div class="cp-bar-track"><i style="width:82%"></i></div>
      </div>
      <div class="cp-metric">
        <div class="cp-metric-head"><span>misc 隐写</span><b>76%</b></div>
        <div class="cp-bar-track"><i style="width:76%"></i></div>
      </div>
      <div class="cp-metric">
        <div class="cp-metric-head"><span>密码学</span><b>70%</b></div>
        <div class="cp-bar-track"><i style="width:70%"></i></div>
      </div>
      <div class="cp-metric">
        <div class="cp-metric-head"><span>python / 脚本</span><b>68%</b></div>
        <div class="cp-bar-track"><i style="width:68%"></i></div>
      </div>
    </div>

    <div class="cp-card">
      <div class="cp-card-title">links <em>2</em></div>
      <div class="cp-links">
        <a class="cp-btn" href="https://12128848.github.io">博客 / 12128848.github.io</a>
        <a class="cp-btn cp-btn--pink" href="https://bugku.com">Bugku 靶场</a>
      </div>
    </div>
  </aside>
</div>

<div class="cp-stream" aria-hidden="true">
  <div class="cp-stream-track">
    <span>SYS.07</span><span>0x7F3A</span><span>NULL</span><span>SECURE</span>
    <span>11.28.848</span><span>SQli</span><span>XSS</span><span>UPLOAD</span>
    <span>0xF00D</span><span>MISC</span><span>CRYPTO</span><span>RCE</span>
    <span>SYS.07</span><span>0x7F3A</span><span>NULL</span><span>SECURE</span>
    <span>11.28.848</span><span>SQli</span><span>XSS</span><span>UPLOAD</span>
    <span>0xF00D</span><span>MISC</span><span>CRYPTO</span><span>RCE</span>
  </div>
</div>

<script>
(function () {
  if (window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;

  var dpr = Math.min(window.devicePixelRatio || 1, 2);

  function fit(cv, w, h) {
    cv.width = Math.floor(w * dpr);
    cv.height = Math.floor(h * dpr);
    cv.style.width = w + 'px';
    cv.style.height = h + 'px';
    var ctx = cv.getContext('2d');
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    return ctx;
  }

  /* ---------------- 星野 ---------------- */
  var sc = document.querySelector('.cp-stars');
  var sctx = null, stars = [], SW = 0, SH = 0, streak = null;

  function initStars() {
    if (!sc) return;
    SW = window.innerWidth;
    SH = window.innerHeight;
    sctx = fit(sc, SW, SH);
    stars = [];
    var n = Math.min(190, Math.round(SW * SH / 8500));
    for (var i = 0; i < n; i++) {
      stars.push({
        x: Math.random() * SW,
        y: Math.random() * SH,
        r: Math.random() * 1.9 + 0.8,
        p: Math.random() * Math.PI * 2,
        s: 0.5 + Math.random() * 1.3,
        c: Math.random() > 0.82 ? '255,45,149' : (Math.random() > 0.7 ? '122,92,255' : '150,235,255')
      });
    }
  }

  function drawStars(t) {
    if (!sctx) return;
    sctx.clearRect(0, 0, SW, SH);
    for (var i = 0; i < stars.length; i++) {
      var st = stars[i];
      var a = 0.45 + 0.55 * Math.abs(Math.sin(t / 900 * st.s + st.p));
      sctx.beginPath();
      sctx.fillStyle = 'rgba(' + st.c + ',' + a.toFixed(3) + ')';
      sctx.arc(st.x, st.y, st.r, 0, 6.2832);
      sctx.fill();
    }
    if (!streak && Math.random() < 0.004) {
      streak = { x: Math.random() * SW * 0.7, y: Math.random() * SH * 0.4, v: 6 + Math.random() * 5, life: 1 };
    }
    if (streak) {
      streak.x += streak.v * 2.2;
      streak.y += streak.v;
      streak.life -= 0.03;
      sctx.beginPath();
      sctx.strokeStyle = 'rgba(0,234,255,' + Math.max(0, streak.life * 0.6).toFixed(3) + ')';
      sctx.lineWidth = 1.2;
      sctx.moveTo(streak.x, streak.y);
      sctx.lineTo(streak.x - streak.v * 3.2, streak.y - streak.v * 1.4);
      sctx.stroke();
      if (streak.life <= 0 || streak.x > SW || streak.y > SH) streak = null;
    }
  }

  /* ---------------- 代码雨 ---------------- */
  var rc = document.querySelector('.cp-rain');
  var rctx = null, rcols = 0, rdrops = [], RW = 0, RH = 0, hero = rc ? rc.parentElement : null;
  var glyphs = '01<>#$%&*+=/{}[]?'.split('');

  function initRain() {
    if (!rc || !hero) return;
    RW = hero.clientWidth + 20;
    RH = hero.clientHeight;
    if (!RW || !RH) return;
    rctx = fit(rc, RW, RH);
    rcols = Math.floor(RW / 14);
    rdrops = [];
    for (var i = 0; i < rcols; i++) rdrops.push(Math.random() * -RH / 14);
  }

  function drawRain() {
    if (!rctx) return;
    rctx.fillStyle = 'rgba(4,6,11,0.16)';
    rctx.fillRect(0, 0, RW, RH);
    rctx.font = '14px ui-monospace, Consolas, monospace';
    for (var i = 0; i < rcols; i++) {
      var ch = glyphs[Math.floor(Math.random() * glyphs.length)];
      var y = rdrops[i] * 14;
      rctx.fillStyle = Math.random() > 0.87 ? 'rgba(255,45,149,.65)' : 'rgba(0,234,255,.45)';
      rctx.fillText(ch, i * 14, y);
      if (y > RH && Math.random() > 0.93) rdrops[i] = 0;
      else rdrops[i]++;
    }
  }

  /* ---------------- 主循环 ---------------- */
  var last = 0;
  function loop(t) {
    if (t - last > 45) { last = t; drawStars(t); drawRain(); }
    requestAnimationFrame(loop);
  }

  function boot() {
    initStars();
    initRain();
    requestAnimationFrame(loop);
  }

  if (document.readyState === 'complete') boot();
  else window.addEventListener('load', boot);

  var rt;
  window.addEventListener('resize', function () {
    clearTimeout(rt);
    rt = setTimeout(function () { initStars(); initRain(); }, 180);
  });
})();
</script>




