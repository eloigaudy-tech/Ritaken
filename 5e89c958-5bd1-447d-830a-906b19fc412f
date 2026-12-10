(function () {
  function $(id) { return document.getElementById(id); }
  function clamp(v, a, b) { return v < a ? a : v > b ? b : v; }

  var W = 480, H = 600, COLS = 8, BM = 18, GAP = 4, BH = 22, TOP = 64;
  var BW = (W - 2 * BM - (COLS - 1) * GAP) / COLS;
  var PH = 12, PY = H - 44, R = 7;
  var MONO = '"Share Tech Mono", ui-monospace, Menlo, monospace';

  /* X = pointe fixe, M = pointe mobile, 1 à 3 = brique et son nombre de coups, . = vide */
  var LAYOUTS = [
    ['X.2222.X', '..3333..', 'X222222X', '11111111'],
    ['22222222', '3X3333X3', '22222222', '1.X11X.1', '11111111'],
    ['33333333', '22222222', '11111111', '........', 'M......M'],
    ['X333333X', '22X22X22', '33333333', '1.X..X.1', '11111111'],
    ['33333333', '33333333', '22222222', '........', 'M...M...', '........', '...M...M'],
    ['33X33X33', '3X3333X3', '33333333', '2X2..2X2', '11111111', '........', 'M..M..M.'],
    ['X..33..X', '.333333.', '33X33X33', '.333333.', 'X..22..X', '........', 'M.M..M.M'],
    ['X333333X', '3X2222X3', '32X33X23', '322..223', '3X1111X3', '........', 'M..M..M.', '........', '.M..M..M']
  ];

  var cv = $('cv'), ctx = cv.getContext('2d'), scale = 1;
  var elScore = $('score'), elBest = $('best'), elLevel = $('level'), elPips = $('pips'), elPlan = $('plan');
  var ovl = $('ovl'), ovlTitle = $('ovlTitle'), ovlText = $('ovlText'), ovlBtn = $('ovlBtn');
  var pauseBtn = $('pauseBtn'), newBtn = $('newBtn'), elToast = $('toast');

  var state = 'ready', level = 0, score = 0, lives = 3, startBest = 0, best = 0;
  var bricks = [], left = 0, destroyed = 0, hasSpike = false, shake = 0, pw = 76, basePw = 76;
  var drops = [], fx = { wide: 0, narrow: 0, slow: 0, fast: 0, inv: 0, smash: 0, ghost: 0, shrink: 0 }, toastTimer = null;
  var px = (W - pw) / 2, balls = [];
  var keys = { l: false, r: false }, dragging = false, ovlAction = null;
  var colors = {};

  try { var sb = localStorage.getItem('ricochet-record'); if (sb) best = +sb || 0; } catch (e) {}
  function saveBest() { try { localStorage.setItem('ricochet-record', String(best)); } catch (e) {} }

  function readColors() {
    var s = getComputedStyle(document.documentElement);
    ['paper', 'ink', 'grid', 'muted', 'accent', 'danger', 'good'].forEach(function (k) {
      colors[k] = s.getPropertyValue('--' + k).trim();
    });
  }
  readColors();
  try {
    window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', readColors);
  } catch (e) {}
  new MutationObserver(readColors).observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme'] });

  function resize() {
    var dpr = Math.min(2, window.devicePixelRatio || 1);
    var cw = cv.clientWidth || W;
    cv.width = Math.round(cw * dpr);
    cv.height = Math.round(cw * dpr * H / W);
    scale = cv.width / W;
  }
  try { new ResizeObserver(resize).observe(cv); } catch (e) { window.addEventListener('resize', resize); }
  resize();

  function buildLevel(n) {
    var lay = LAYOUTS[n % LAYOUTS.length], boost = Math.min(2, Math.floor(n / LAYOUTS.length)), mvCount = 0;
    basePw = Math.max(52, 76 - n * 3);
    pw = basePw;
    px = clamp(px, 0, W - pw);
    bricks = [];
    hasSpike = false;
    left = 0;
    destroyed = 0;
    for (var r = 0; r < lay.length; r++) {
      for (var c = 0; c < COLS; c++) {
        var ch = lay[r].charAt(c);
        if (ch === '.') continue;
        var x = BM + c * (BW + GAP), y = TOP + r * (BH + GAP);
        if (ch === 'X') {
          bricks.push({ x: x, y: y, w: BW, h: BH, spike: true, hp: 1, max: 1, flash: 0 });
          hasSpike = true;
        } else if (ch === 'M') {
          var reach = 3 * (BW + GAP), dir = mvCount % 2 === 0 ? 1 : -1, sp = Math.min(200, 85 + n * 6);
          mvCount++;
          bricks.push({
            x: x, y: y, w: BW, h: BH, spike: true, mv: true, vx: dir * sp,
            minX: Math.max(BM, x - reach), maxX: Math.min(W - BM - BW, x + reach), hp: 1, max: 1, flash: 0
          });
          hasSpike = true;
        } else {
          var hp = Math.min(3, +ch + boost);
          bricks.push({ x: x, y: y, w: BW, h: BH, hp: hp, max: hp, flash: 0 });
          left++;
        }
      }
    }
  }

  function baseSpeed() { return Math.min(600, 400 + level * 22); }
  function speedMult() { return fx.slow > 0 ? 0.7 : fx.fast > 0 ? 1.3 : 1; }
  function widthMult() {
    if (fx.wide > 0) return 1.5;
    var m = fx.narrow > 0 ? 0.65 : 1;
    if (fx.shrink > 0) m = Math.min(m, 0.45 + 0.55 * fx.shrink / FX_TIME);
    return m;
  }
  function curSpeed() { return Math.min(720, baseSpeed() * (1 + Math.min(0.4, destroyed * 0.01)) * speedMult()); }

  /* Capsules : g = bonus, sinon malus. w = poids du tirage. */
  var DROP_CHANCE = 0.25, FX_TIME = 12, DROP_SPEED = 150, MAX_LIVES = 5, MAX_BALLS = 6;
  var TYPES = [
    { k: 'wide', g: true, w: 3, tag: 'G', name: 'Raquette large' },
    { k: 'slow', g: true, w: 3, tag: 'L', name: 'Balle lente' },
    { k: 'life', g: true, w: 1, tag: 'V', name: 'Vie en plus' },
    { k: 'multi', g: true, w: 2, tag: 'M', name: 'Multi-balles' },
    { k: 'smash', g: true, w: 2, tag: 'S', name: 'Balle puissante' },
    { k: 'narrow', g: false, w: 3, tag: 'P', name: 'Raquette courte' },
    { k: 'fast', g: false, w: 3, tag: 'R', name: 'Balle rapide' },
    { k: 'inv', g: false, w: 3, tag: 'I', name: 'Commandes inversées' },
    { k: 'ghost', g: false, w: 2, tag: 'F', name: 'Balle fantôme' },
    { k: 'shrink', g: false, w: 2, tag: 'U', name: 'Raquette qui rétrécit' }
  ];
  function clearFx() {
    drops = [];
    fx = { wide: 0, narrow: 0, slow: 0, fast: 0, inv: 0, smash: 0, ghost: 0, shrink: 0 };
  }
  function say(msg, good) {
    elToast.textContent = msg;
    elToast.className = 'toast ' + (good ? 'good' : 'bad');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(function () { elToast.textContent = ''; elToast.className = 'toast'; }, 3000);
  }
  function pickType() {
    var tot = 0, i;
    for (i = 0; i < TYPES.length; i++) tot += TYPES[i].w;
    var r = Math.random() * tot;
    for (i = 0; i < TYPES.length; i++) { r -= TYPES[i].w; if (r < 0) return TYPES[i]; }
    return TYPES[0];
  }
  function maybeDrop(b) {
    if (Math.random() < DROP_CHANCE) drops.push({ x: b.x + b.w / 2, y: b.y + b.h / 2, t: pickType() });
  }
  function newBall(x, y, vx, vy) { return { x: x, y: y, vx: vx, vy: vy, trail: [], dead: false }; }
  function spawnBalls() {
    var src = balls.slice(), sp = curSpeed(), added = 0;
    src.forEach(function (b) {
      var a0 = Math.atan2(b.vx, -b.vy);
      [-0.4, 0.4].forEach(function (off) {
        if (balls.length >= MAX_BALLS) return;
        var a = a0 + off;
        balls.push(newBall(b.x, b.y, sp * Math.sin(a), -sp * Math.cos(a)));
        added++;
      });
    });
    if (added > 0) {
      say('Bonus : multi-balles', true);
    } else {
      score += 100;
      updateHud();
      say('Bonus : 100 points (maximum de balles)', true);
    }
  }
  function applyType(t) {
    if (t.k === 'life') {
      if (lives < MAX_LIVES) { lives++; say('Bonus : une vie en plus', true); }
      else { score += 100; say('Bonus : 100 points (vies au maximum)', true); }
      updateHud();
      return;
    }
    if (t.k === 'multi') {
      spawnBalls();
      return;
    }
    var opp = { wide: 'narrow', narrow: 'wide', slow: 'fast', fast: 'slow' };
    if (opp[t.k]) fx[opp[t.k]] = 0;
    if (t.k === 'wide') fx.shrink = 0;
    if (t.k === 'narrow') fx.shrink = 0;
    if (t.k === 'shrink') { fx.narrow = 0; fx.wide = 0; }
    fx[t.k] = FX_TIME;
    say((t.g ? 'Bonus : ' : 'Malus : ') + t.name.toLowerCase(), t.g);
  }

  function updateHud() {
    if (score > best) { best = score; saveBest(); }
    elScore.textContent = String(score).padStart(5, '0');
    elBest.textContent = String(best).padStart(5, '0');
    elLevel.textContent = String(level + 1);
    elPlan.textContent = 'Plan n° ' + (level + 1);
    elPips.innerHTML = new Array(Math.max(0, lives) + 1).join('<i></i>');
    elPips.setAttribute('aria-label', lives + (lives > 1 ? ' billes' : ' bille'));
  }

  function showOverlay(title, text, label, fn) {
    ovlTitle.textContent = title;
    ovlText.textContent = text;
    ovlBtn.textContent = label;
    ovlAction = fn;
    ovl.hidden = false;
    ovlBtn.focus();
  }
  function hideOverlay() { ovl.hidden = true; ovlAction = null; }

  function resetBall() {
    clearFx();
    balls = [newBall(px + pw / 2, PY - R - 1, 0, 0)];
    state = 'ready';
  }
  function launch() {
    if (state !== 'ready') return;
    var a = Math.random() * 0.5 - 0.25, s = curSpeed();
    balls[0].vx = s * Math.sin(a);
    balls[0].vy = -s * Math.cos(a);
    state = 'playing';
  }
  function newGame() {
    level = 0; score = 0; lives = 3; startBest = best;
    buildLevel(0);
    px = (W - pw) / 2;
    shake = 0;
    resetBall();
    hideOverlay();
    pauseBtn.textContent = 'Pause';
    updateHud();
  }
  function nextLevel() {
    level++;
    buildLevel(level);
    shake = 0;
    resetBall();
    hideOverlay();
    updateHud();
  }
  function levelClear() {
    state = 'cleared';
    drops = [];
    var bonus = lives * 50;
    score += bonus;
    updateHud();
    showOverlay('Plan ' + (level + 1) + ' terminé', 'Bonus billes : +' + bonus, 'Plan suivant', nextLevel);
  }
  function gameOver() {
    state = 'over';
    updateHud();
    showOverlay('Fin de partie', 'Score : ' + score + (score > startBest ? '. Nouveau record.' : ''), 'Rejouer', newGame);
  }
  function loseLife() {
    lives--;
    updateHud();
    if (lives <= 0) gameOver(); else resetBall();
  }
  function togglePause() {
    if (state === 'playing') {
      state = 'paused';
      pauseBtn.textContent = 'Reprendre';
      showOverlay('Pause', 'Score : ' + score, 'Reprendre', togglePause);
    } else if (state === 'paused') {
      state = 'playing';
      pauseBtn.textContent = 'Pause';
      hideOverlay();
    }
  }
  function primary() {
    if (state === 'ready') launch();
    else if (state === 'playing' || state === 'paused') togglePause();
    else if (ovlAction) ovlAction();
  }

  function hitBrick(b) {
    if (b.spike) { b.hp = 0; b.flash = 0.12; score += 5; updateHud(); return; }
    if (fx.smash > 0) b.hp = 1;
    b.hp--;
    b.flash = 0.12;
    score += 5;
    if (b.hp <= 0) { left--; destroyed++; score += 10 * b.max; maybeDrop(b); }
    updateHud();
    if (left === 0) levelClear();
  }
  function brickCollide(ball) {
    for (var i = 0; i < bricks.length; i++) {
      var b = bricks[i];
      if (b.hp <= 0) continue;
      var cx = clamp(ball.x, b.x, b.x + b.w), cy = clamp(ball.y, b.y, b.y + b.h);
      var dx = ball.x - cx, dy = ball.y - cy;
      if (dx * dx + dy * dy < R * R) {
        if (b.spike && fx.smash <= 0) {
          b.flash = 0.3;
          shake = 0.3;
          ball.dead = true;
          return;
        }
        if (dx === 0 && dy === 0) {
          ball.vy = -ball.vy;
        } else if (Math.abs(dx) > Math.abs(dy)) {
          ball.vx = dx > 0 ? Math.abs(ball.vx) : -Math.abs(ball.vx);
          ball.x = cx + (dx > 0 ? R : -R);
        } else {
          ball.vy = dy > 0 ? Math.abs(ball.vy) : -Math.abs(ball.vy);
          ball.y = cy + (dy > 0 ? R : -R);
        }
        hitBrick(b);
        return;
      }
    }
  }
  function paddleCollide(ball) {
    if (ball.vy > 0 && ball.y + R >= PY && ball.y < PY + PH * 0.6 && ball.x > px - R && ball.x < px + pw + R) {
      var t = clamp((ball.x - (px + pw / 2)) / (pw / 2), -1, 1), ang = t * 1.05, s = curSpeed();
      ball.vx = s * Math.sin(ang);
      ball.vy = -s * Math.cos(ang);
      ball.y = PY - R;
    }
  }

  function update(dt) {
    bricks.forEach(function (b) { if (b.flash > 0) b.flash -= dt; });
    if (shake > 0) shake -= dt;
    if (state === 'ready' || state === 'playing') {
      var cx0 = px + pw / 2;
      pw += (basePw * widthMult() - pw) * Math.min(1, dt * 10);
      px = cx0 - pw / 2;
      var dir = fx.inv > 0 ? -1 : 1;
      if (keys.l) px -= 520 * dt * dir;
      if (keys.r) px += 520 * dt * dir;
      px = clamp(px, 0, W - pw);
      bricks.forEach(function (b) {
        if (!b.mv) return;
        b.x += b.vx * dt;
        if (b.x < b.minX) { b.x = b.minX; b.vx = Math.abs(b.vx); }
        else if (b.x > b.maxX) { b.x = b.maxX; b.vx = -Math.abs(b.vx); }
      });
    }
    if (state === 'ready') { balls[0].x = px + pw / 2; balls[0].y = PY - R - 1; return; }
    if (state !== 'playing') return;

    ['wide', 'narrow', 'slow', 'fast', 'inv', 'smash', 'ghost', 'shrink'].forEach(function (k) {
      if (fx[k] > 0) fx[k] = Math.max(0, fx[k] - dt);
    });
    for (var di = drops.length - 1; di >= 0; di--) {
      var dp = drops[di];
      dp.y += DROP_SPEED * dt;
      if (dp.y + 9 >= PY && dp.y - 9 <= PY + PH && dp.x + 18 > px && dp.x - 18 < px + pw) {
        drops.splice(di, 1);
        applyType(dp.t);
      } else if (dp.y - 9 > H) {
        drops.splice(di, 1);
      }
    }

    var s = curSpeed();
    for (var bi = 0; bi < balls.length; bi++) {
      var ball = balls[bi];
      ball.trail.push({ x: ball.x, y: ball.y });
      if (ball.trail.length > 12) ball.trail.shift();
      var m = Math.hypot(ball.vx, ball.vy) || 1;
      ball.vx *= s / m;
      ball.vy *= s / m;
      var steps = Math.max(1, Math.ceil(s * dt / 3)), h = dt / steps;
      for (var i = 0; i < steps; i++) {
        ball.x += ball.vx * h;
        ball.y += ball.vy * h;
        if (ball.x < R) { ball.x = R; ball.vx = Math.abs(ball.vx); }
        if (ball.x > W - R) { ball.x = W - R; ball.vx = -Math.abs(ball.vx); }
        if (ball.y < R) { ball.y = R; ball.vy = Math.abs(ball.vy); }
        paddleCollide(ball);
        brickCollide(ball);
        if (state !== 'playing') return;
        if (ball.dead || ball.y - R > H) { ball.dead = true; break; }
      }
    }
    balls = balls.filter(function (b) { return !b.dead; });
    if (balls.length === 0) loseLife();
  }

  function drawSpike(b, c) {
    var n = Math.max(3, Math.round(b.w / 13)), tw = b.w / n, th = 6, x = b.x, y = b.y, w = b.w, h = b.h, i;
    ctx.beginPath();
    ctx.moveTo(x, y + th);
    for (i = 0; i < n; i++) { ctx.lineTo(x + (i + 0.5) * tw, y); ctx.lineTo(x + (i + 1) * tw, y + th); }
    ctx.lineTo(x + w, y + h - th);
    for (i = n - 1; i >= 0; i--) { ctx.lineTo(x + (i + 0.5) * tw, y + h); ctx.lineTo(x + i * tw, y + h - th); }
    ctx.closePath();
    ctx.fillStyle = b.flash > 0 ? c.paper : c.danger;
    ctx.fill();
    ctx.strokeStyle = c.ink;
    ctx.lineWidth = 2;
    ctx.stroke();
  }

  function capsule(x, y, w, h, r) {
    ctx.beginPath();
    ctx.moveTo(x + r, y);
    ctx.lineTo(x + w - r, y);
    ctx.arc(x + w - r, y + r, r, -Math.PI / 2, Math.PI / 2);
    ctx.lineTo(x + r, y + h);
    ctx.arc(x + r, y + r, r, Math.PI / 2, Math.PI * 1.5);
    ctx.closePath();
  }
  function drawFx(c) {
    var i, row = 0;
    ctx.textBaseline = 'middle';
    for (i = 0; i < drops.length; i++) {
      var d = drops[i], col = d.t.g ? c.good : c.danger;
      capsule(d.x - 18, d.y - 9, 36, 18, 9);
      ctx.fillStyle = c.paper;
      ctx.fill();
      ctx.save();
      ctx.lineWidth = 3;
      ctx.strokeStyle = col;
      if (!d.t.g) ctx.setLineDash([5, 3]);
      ctx.stroke();
      ctx.restore();
      ctx.fillStyle = col;
      ctx.textAlign = 'center';
      ctx.font = '700 13px ' + MONO;
      ctx.fillText((d.t.g ? '+' : '−') + d.t.tag, d.x, d.y + 1);
    }
    TYPES.forEach(function (t) {
      var rest = fx[t.k] || 0;
      if (rest <= 0) return;
      var y = 11 + row * 12, col = t.g ? c.good : c.danger;
      row++;
      ctx.textAlign = 'left';
      ctx.font = '11px ' + MONO;
      ctx.fillStyle = col;
      ctx.fillText((t.g ? '+ ' : '− ') + t.name, 12, y);
      ctx.fillRect(W - 102, y - 3, 90 * rest / FX_TIME, 6);
    });
    ctx.textBaseline = 'alphabetic';
  }

  function draw() {
    var c = colors, tx = 0, ty = 0;
    if (shake > 0) {
      var sh = shake / 0.3 * 5;
      tx = (Math.random() - 0.5) * sh;
      ty = (Math.random() - 0.5) * sh;
    }
    ctx.setTransform(scale, 0, 0, scale, tx * scale, ty * scale);
    ctx.fillStyle = c.paper;
    ctx.fillRect(-10, -10, W + 20, H + 20);

    ctx.strokeStyle = c.grid;
    ctx.lineWidth = 1;
    ctx.beginPath();
    for (var gx = 0; gx <= W; gx += 24) { ctx.moveTo(gx + 0.5, 0); ctx.lineTo(gx + 0.5, H); }
    for (var gy = 0; gy <= H; gy += 24) { ctx.moveTo(0, gy + 0.5); ctx.lineTo(W, gy + 0.5); }
    ctx.stroke();

    ctx.save();
    ctx.setLineDash([4, 5]);
    ctx.strokeStyle = c.muted;
    ctx.globalAlpha = 0.6;
    ctx.lineWidth = 1.5;
    bricks.forEach(function (b) {
      if (!b.mv || b.hp <= 0) return;
      ctx.beginPath();
      ctx.moveTo(b.minX, b.y + b.h / 2);
      ctx.lineTo(b.maxX + b.w, b.y + b.h / 2);
      ctx.stroke();
    });
    ctx.restore();

    bricks.forEach(function (b) {
      if (b.hp <= 0) return;
      if (b.spike) { drawSpike(b, c); return; }
      ctx.fillStyle = b.flash > 0 ? c.accent : c.paper;
      ctx.fillRect(b.x, b.y, b.w, b.h);
      if (b.hp >= 2) {
        ctx.save();
        ctx.beginPath();
        ctx.rect(b.x, b.y, b.w, b.h);
        ctx.clip();
        ctx.strokeStyle = c.ink;
        ctx.globalAlpha = 0.55;
        ctx.lineWidth = 1.2;
        ctx.beginPath();
        var step = b.hp === 2 ? 8 : 5, k;
        for (k = -b.h; k < b.w; k += step) { ctx.moveTo(b.x + k, b.y + b.h); ctx.lineTo(b.x + k + b.h, b.y); }
        if (b.hp === 3) {
          for (k = 0; k < b.w + b.h; k += step) { ctx.moveTo(b.x + k, b.y + b.h); ctx.lineTo(b.x + k - b.h, b.y); }
        }
        ctx.stroke();
        ctx.restore();
      }
      ctx.strokeStyle = c.ink;
      ctx.lineWidth = 2;
      ctx.strokeRect(b.x + 1, b.y + 1, b.w - 2, b.h - 2);
    });

    drawFx(c);
    ctx.fillStyle = c.accent;
    ctx.fillRect(px, PY, pw, PH);
    ctx.strokeStyle = c.ink;
    ctx.lineWidth = 2;
    ctx.strokeRect(px + 1, PY + 1, pw - 2, PH - 2);

    balls.forEach(function (ball) {
      if (fx.ghost > 0 && ball.y > 190 && ball.y < 470) {
        ctx.save();
        ctx.globalAlpha = 0.12;
        ctx.strokeStyle = c.ink;
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.arc(ball.x, ball.y, R, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
        return;
      }
      if (state === 'playing' || state === 'paused') {
        var pts = ball.trail.concat([{ x: ball.x, y: ball.y }]);
        ctx.save();
        ctx.lineCap = 'round';
        ctx.strokeStyle = c.accent;
        for (var ti = 1; ti < pts.length; ti++) {
          var f = ti / (pts.length - 1);
          ctx.globalAlpha = 0.5 * f;
          ctx.lineWidth = 2 + R * 1.5 * f;
          ctx.beginPath();
          ctx.moveTo(pts[ti - 1].x, pts[ti - 1].y);
          ctx.lineTo(pts[ti].x, pts[ti].y);
          ctx.stroke();
        }
        ctx.restore();
      }
      ctx.strokeStyle = c.ink;
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(ball.x, ball.y, R, 0, Math.PI * 2);
      ctx.fillStyle = fx.smash > 0 ? c.danger : c.accent;
      ctx.fill();
      ctx.stroke();
      if (fx.smash > 0) {
        ctx.save();
        ctx.strokeStyle = c.danger;
        ctx.lineWidth = 3;
        ctx.globalAlpha = 0.55 + 0.35 * Math.sin(Date.now() / 90);
        ctx.beginPath();
        ctx.arc(ball.x, ball.y, R + 5, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
      }
    });

    if (state === 'ready') {
      ctx.textAlign = 'center';
      ctx.font = '16px ' + MONO;
      ctx.fillStyle = c.muted;
      ctx.fillText('Clic, toucher ou espace pour lancer', W / 2, PY - 70);
      if (hasSpike) {
        ctx.fillStyle = c.danger;
        ctx.fillText('Attention aux pointes rouges', W / 2, PY - 48);
      }
    }
  }

  var last = 0;
  function frame(ts) {
    var dt = Math.min(0.033, (ts - last) / 1000 || 0);
    last = ts;
    update(dt);
    draw();
    requestAnimationFrame(frame);
  }

  function pxFromEvent(e) {
    var r = cv.getBoundingClientRect();
    var x = (e.clientX - r.left) / r.width * W;
    return fx.inv > 0 ? W - x : x;
  }
  cv.addEventListener('pointermove', function (e) {
    if (e.pointerType === 'mouse' || dragging) px = clamp(pxFromEvent(e) - pw / 2, 0, W - pw);
  });
  cv.addEventListener('pointerdown', function (e) {
    dragging = true;
    try { cv.setPointerCapture(e.pointerId); } catch (err) {}
    px = clamp(pxFromEvent(e) - pw / 2, 0, W - pw);
    if (state === 'ready') launch();
  });
  ['pointerup', 'pointercancel'].forEach(function (ev) {
    cv.addEventListener(ev, function () { dragging = false; });
  });

  document.addEventListener('keydown', function (e) {
    var k = e.key;
    if (k === 'ArrowLeft' || k === 'q' || k === 'Q' || k === 'a' || k === 'A') { keys.l = true; e.preventDefault(); }
    else if (k === 'ArrowRight' || k === 'd' || k === 'D') { keys.r = true; e.preventDefault(); }
    else if (k === ' ' || k === 'Enter') {
      if (e.target && e.target.tagName === 'BUTTON') return;
      e.preventDefault();
      primary();
    } else if (k === 'p' || k === 'P' || k === 'Escape') { togglePause(); }
  });
  document.addEventListener('keyup', function (e) {
    var k = e.key;
    if (k === 'ArrowLeft' || k === 'q' || k === 'Q' || k === 'a' || k === 'A') keys.l = false;
    else if (k === 'ArrowRight' || k === 'd' || k === 'D') keys.r = false;
  });
  document.addEventListener('visibilitychange', function () {
    if (document.hidden && state === 'playing') togglePause();
  });

  ovlBtn.addEventListener('click', function () { if (ovlAction) ovlAction(); });
  pauseBtn.addEventListener('click', togglePause);
  newBtn.addEventListener('click', newGame);

  newGame();
  requestAnimationFrame(frame);
})();
