<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Desk Buddy iPad PiP</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 14px;
      background: #0d0e14;
      color: #f4f5fa;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      padding: 16px;
    }
    .stage {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      padding: 16px;
      border-radius: 24px;
      background: #151722;
      border: 1px solid #ffffff1a;
    }
    canvas#view {
      width: 320px;
      height: 300px;
      border-radius: 18px;
      background: #10111a;
      display: block;
    }
    video#pipVideo {
      width: 1px;
      height: 1px;
      opacity: 0.001;
      position: fixed;
      pointer-events: none;
    }
    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      justify-content: center;
      max-width: 360px;
    }
    button {
      border: 1px solid #ffffff26;
      background: #1e2233;
      color: #fff;
      padding: 9px 14px;
      border-radius: 12px;
      font-size: 14px;
      cursor: pointer;
    }
    button.primary {
      background: #2b7a9b;
      border-color: #8fe3ff66;
      font-weight: 600;
    }
    button:active { transform: scale(0.97); }
    .hint {
      font-size: 12px;
      color: #aeb3c9;
      text-align: center;
      max-width: 340px;
      line-height: 1.4;
    }
  </style>
</head>
<body>
  <div class="stage">
    <canvas id="view" width="320" height="300"></canvas>
    <video id="pipVideo" autoplay muted playsinline></video>
    <div class="controls">
      <button class="primary" id="pipBtn">Bild-in-Bild starten</button>
      <button id="happyBtn">Fröhlich</button>
      <button id="curiousBtn">Neugierig</button>
      <button id="dizzyBtn">Schwindelig</button>
      <button id="yawnBtn">Gähnen</button>
    </div>
  </div>
  <p class="hint">
    Auf dem iPad in Safari öffnen und „Bild-in-Bild starten“ tippen – danach kannst du das kleine Fenster über andere Apps ziehen.
  </p>

  <script>
    // Übernommen aus src/buddy/eyes.js
    const NEUTRAL = { open: 1, smile: 0, sad: 0, size: 1, asym: 0, cross: 0, dizzy: 0, rub: 0, mouthO: 0, squash: 0 };

    function drawBuddy(ctx, S, p, look, colors, t) {
      ctx.clearRect(0, 0, S, S);
      const bob = Math.sin(t / 900) * S * 0.008;
      const w = S * 0.84 * (1 + p.squash * 0.1), h = S * 0.72 * (1 - p.squash * 0.1);
      const cx = S / 2 + Math.sin(t / 90) * p.dizzy * S * 0.025, cy = S * 0.5 + bob + p.squash * S * 0.04;

      ctx.save();
      ctx.translate(cx, cy);
      ctx.rotate(Math.sin(t / 140) * p.dizzy * 0.14);

      const body = new Path2D();
      body.roundRect(-w / 2, -h / 2, w, h, h / 2 * (colors.round ?? 0.84));
      ctx.shadowColor = '#0007'; ctx.shadowBlur = S * 0.05; ctx.shadowOffsetY = S * 0.025;
      ctx.fillStyle = colors.body; ctx.fill(body);
      ctx.shadowColor = 'transparent';
      const gloss = ctx.createLinearGradient(0, -h / 2, 0, h / 2);
      gloss.addColorStop(0, '#ffffff2e'); gloss.addColorStop(0.45, '#ffffff05'); gloss.addColorStop(1, '#00000030');
      ctx.fillStyle = gloss; ctx.fill(body);
      ctx.strokeStyle = '#ffffff30'; ctx.lineWidth = 1; ctx.stroke(body);

      for (const side of [-1, 1]) {
        const scale = p.size * (1 + side * p.asym * 0.22);
        const ew = S * 0.15 * scale, eh = S * 0.22 * scale;
        const x = side * S * 0.17 + look.x * S * 0.07 - side * p.cross * S * 0.055;
        const y = -S * 0.015 + look.y * S * 0.06 - side * p.asym * S * 0.015;

        if (p.dizzy > 0.45) {
          ctx.strokeStyle = colors.eye; ctx.lineWidth = S * 0.018; ctx.lineCap = 'round';
          ctx.beginPath();
          for (let a = 0; a < 14; a += 0.25) {
            const r = a / 14 * ew * 0.65, ang = a + side * t / 110;
            ctx.lineTo(x + Math.cos(ang) * r, y + Math.sin(ang) * r);
          }
          ctx.stroke();
          continue;
        }
        const open = Math.max(0.05, p.open);
        ctx.save();
        ctx.translate(x, y);
        const eye = new Path2D();
        eye.roundRect(-ew / 2, -eh * open / 2, ew, eh * open, Math.min(ew, eh * open) / 2);
        ctx.shadowColor = colors.eye; ctx.shadowBlur = S * 0.05;
        ctx.fillStyle = colors.eye; ctx.fill(eye);
        ctx.shadowColor = 'transparent';
        ctx.clip(eye);
        ctx.fillStyle = colors.body;
        if (p.smile > 0.02) {
          ctx.beginPath();
          ctx.ellipse(0, eh * 0.5 * open + eh * 0.45 - p.smile * eh * 0.7 * open, ew * 0.95, eh * 0.5, 0, 0, Math.PI * 2);
          ctx.fill();
        }
        if (p.sad > 0.02) {
          const top = -eh * open / 2;
          ctx.beginPath();
          ctx.moveTo(-ew, top - 2); ctx.lineTo(ew, top - 2);
          ctx.lineTo(ew, top + eh * open * p.sad * (side > 0 ? 0.65 : 0.1));
          ctx.lineTo(-ew, top + eh * open * p.sad * (side < 0 ? 0.65 : 0.1));
          ctx.fill();
        }
        ctx.restore();
      }

      if (p.mouthO > 0.05) {
        ctx.fillStyle = colors.eye;
        ctx.beginPath(); ctx.ellipse(0, h * 0.28, S * 0.03 * p.mouthO, S * 0.045 * p.mouthO, 0, 0, Math.PI * 2); ctx.fill();
      }
      if (p.rub > 0.05) {
        for (const side of [-1, 1]) {
          const hx = side * S * 0.18 + Math.cos(t / 75) * S * 0.025 * side;
          const hy = h * 0.65 - p.rub * h * 0.65 + Math.sin(t / 75) * S * 0.025;
          ctx.globalAlpha = Math.min(1, p.rub * 1.5);
          ctx.beginPath(); ctx.arc(hx, hy, S * 0.095, 0, Math.PI * 2);
          ctx.fillStyle = colors.body; ctx.fill();
          ctx.fillStyle = '#ffffff38'; ctx.fill();
          ctx.strokeStyle = '#ffffff55'; ctx.lineWidth = 1.5; ctx.stroke();
          ctx.globalAlpha = 1;
        }
      }
      ctx.restore();
    }

    const canvas = document.getElementById('view');
    const ctx = canvas.getContext('2d');
    const video = document.getElementById('pipVideo');
    const colors = { body: '#1c1c24', eye: '#8fe3ff', round: 0.84 };

    let mood = {};
    let moodUntil = 0;

    function setMood(obj, ms = 2200) {
      mood = obj;
      moodUntil = performance.now() + ms;
    }

    document.getElementById('happyBtn').onclick = () => setMood({ smile: 1 });
    document.getElementById('curiousBtn').onclick = () => setMood({ size: 1.15, asym: 0.45 });
    document.getElementById('dizzyBtn').onclick = () => setMood({ dizzy: 1 }, 2800);
    document.getElementById('yawnBtn').onclick = () => setMood({ open: 0.15, mouthO: 1.4, squash: -0.35 });

    const buddyCanvas = document.createElement('canvas');
    buddyCanvas.width = 180;
    buddyCanvas.height = 180;
    const buddyCtx = buddyCanvas.getContext('2d');

    function render(now) {
      const activeMood = now < moodUntil ? mood : {};
      const blinkWave = Math.sin(now / 1800);
      const blink = blinkWave > 0.985 ? 0.08 : 1;
      const p = {
        ...NEUTRAL,
        open: blink,
        ...activeMood
      };
      const look = {
        x: Math.sin(now / 1400) * 0.7,
        y: Math.cos(now / 1900) * 0.5
      };

      drawBuddy(buddyCtx, 180, p, look, colors, now);

      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = '#10111a';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.drawImage(buddyCanvas, (canvas.width - 180) / 2, 10);

      const d = new Date();
      const timeStr = d.toLocaleTimeString('de-DE', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
      const dateStr = d.toLocaleDateString('de-DE', { weekday: 'short', day: '2-digit', month: '2-digit' });

      ctx.fillStyle = '#ffffff';
      ctx.font = '600 26px -apple-system, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(timeStr, canvas.width / 2, 228);

      ctx.fillStyle = '#8fe3ff';
      ctx.font = '500 15px -apple-system, sans-serif';
      ctx.fillText(dateStr, canvas.width / 2, 256);

      requestAnimationFrame(render);
    }

    if (typeof canvas.captureStream === 'function') {
      video.srcObject = canvas.captureStream(30);
    }

    document.getElementById('pipBtn').onclick = async () => {
      try {
        await video.play();
        if (document.pictureInPictureElement) {
          await document.exitPictureInPicture();
        } else if (video.requestPictureInPicture) {
          await video.requestPictureInPicture();
        } else if (typeof video.webkitSetPresentationMode === 'function') {
          video.webkitSetPresentationMode('picture-in-picture');
        }
      } catch (err) {
        alert('PiP konnte nicht gestartet werden: ' + err.message);
      }
    };

    requestAnimationFrame(render);
  </script>
</body>
</html>
