<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>RACING FURY PRO | Balap Presisi + Belok & NOS</title>
    <style>
        * {
            user-select: none;
            -webkit-tap-highlight-color: transparent;
            box-sizing: border-box;
        }

        body {
            background: radial-gradient(circle at 30% 20%, #071408, #010501);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', 'Poppins', 'Courier New', monospace;
            margin: 0;
            padding: 20px;
        }

        .game-container {
            background: #0c1c0a;
            border-radius: 56px;
            padding: 20px 22px 25px 22px;
            box-shadow: 0 25px 40px rgba(0,0,0,0.7), inset 0 1px 3px rgba(255,255,200,0.15);
            border: 1px solid #6f9a55;
        }

        canvas {
            display: block;
            margin: 0 auto;
            border-radius: 28px;
            box-shadow: 0 12px 28px black;
            background-color: #1f2c18;
            width: 100%;
            height: auto;
            cursor: pointer;
        }

        .dashboard {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 18px;
            gap: 15px;
            flex-wrap: wrap;
            background: #071205cc;
            backdrop-filter: blur(8px);
            padding: 8px 22px;
            border-radius: 60px;
        }

        .stats {
            display: flex;
            gap: 28px;
            background: #00000066;
            padding: 5px 20px;
            border-radius: 48px;
        }

        .stat {
            color: #fff5cf;
            font-weight: bold;
            text-shadow: 0 2px 2px black;
            font-size: 0.9rem;
        }

        .stat span:first-child {
            background: #2a5c24;
            padding: 4px 12px;
            border-radius: 32px;
            letter-spacing: 1px;
        }

        .stat span:last-child {
            font-size: 1.7rem;
            font-weight: 800;
            margin-left: 10px;
            background: #000000aa;
            padding: 0 14px;
            border-radius: 32px;
            font-family: monospace;
        }

        button {
            background: #e05a2a;
            border: none;
            font-weight: bold;
            font-size: 1rem;
            padding: 8px 26px;
            border-radius: 40px;
            color: white;
            cursor: pointer;
            font-family: inherit;
            transition: 0.08s linear;
            box-shadow: 0 5px 0 #6d2c0a;
        }

        button:active {
            transform: translateY(3px);
            box-shadow: 0 2px 0 #6d2c0a;
        }

        .touch-controls {
            display: flex;
            gap: 12px;
            justify-content: center;
            margin-top: 16px;
            flex-wrap: wrap;
        }

        .touch-btn {
            background: #1f2a1b;
            border: none;
            font-weight: bold;
            font-size: 1.2rem;
            padding: 9px 18px;
            border-radius: 60px;
            color: #ffdf9c;
            box-shadow: 0 3px 0 #3b522e;
            backdrop-filter: blur(4px);
            min-width: 80px;
            transition: 0.05s linear;
        }

        .touch-btn:active {
            transform: translateY(2px);
            box-shadow: 0 1px 0 #3b522e;
        }

        .nos-btn {
            background: #bd3c00;
            color: #fff1b5;
            box-shadow: 0 3px 0 #621f00;
        }

        .info-tip {
            text-align: center;
            margin-top: 12px;
            font-size: 11px;
            font-weight: bold;
            color: #b9de8c;
            background: #0e1c08aa;
            border-radius: 28px;
            padding: 6px 12px;
            width: fit-content;
            margin-left: auto;
            margin-right: auto;
        }

        @media (max-width: 650px) {
            .stats { gap: 12px; padding: 4px 12px; }
            .stat span:last-child { font-size: 1.3rem; }
            .touch-btn { font-size: 0.9rem; padding: 7px 12px; min-width: 70px; }
            button { padding: 6px 18px; }
        }
    </style>
</head>
<body>
<div>
    <div class="game-container">
        <canvas id="gameCanvas" width="950" height="570" style="width:100%; max-width:950px; aspect-ratio:950/570"></canvas>
        <div class="dashboard">
            <div class="stats">
                <div class="stat"><span>🏁 LAP</span><span id="lapCount">0</span></div>
                <div class="stat"><span>⏱️ TIME</span><span id="timerDisplay">0.00</span></div>
                <div class="stat"><span>🏆 BEST</span><span id="bestLap">--:--</span></div>
                <div class="stat"><span>💨 TOP</span><span id="topSpeed">0</span><span style="font-size:0.8rem;">km/h</span></div>
            </div>
            <button id="resetBtn">🏎️ RESET RACE</button>
        </div>
        <div class="touch-controls">
            <button class="touch-btn" id="touchLeft">◀ KIRI</button>
            <button class="touch-btn" id="touchRight">KANAN ▶</button>
            <button class="touch-btn" id="touchGas">⚡ GAS</button>
            <button class="touch-btn" id="touchBrake">🔻 REM</button>
            <button class="touch-btn nos-btn" id="touchNos">🔥 NOS</button>
        </div>
        <div class="info-tip">
            🎮 KEYBOARD: ↑↓ GAS/REM | ←→ BELOK | [N] NOS | [R] RESET &nbsp;&nbsp;|&nbsp;&nbsp; 📱 TEKAN TOMBOL DI BAWAH
        </div>
    </div>
</div>

<script>
    (function(){
        // ---------- KANVAS ----------
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const CW = 950;
        const CH = 570;
        
        // ========== GAME STATE ==========
        let gameActive = true;           // race berjalan
        let raceStartTime = null;        // Performance timestamp saat start/reset
        let currentTimeSec = 0;
        let lapCount = 0;
        let bestLapTime = Infinity;
        let lapStartTime = 0;
        let currentLapVal = 0;
        
        // statistik kecepatan tertinggi (km/h)
        let topSpeedReached = 0;
        
        // ========== FISIKA MOBIL & TREK ==========
        const TRACK_LEN = 1950;           // panjang trek per lap (unit)
        let carPos = 0;                  // posisi 0 .. TRACK_LEN
        let speed = 0;                  // unit/detik
        
        // parameter performa
        const ACC_GAS = 440;             // akselerasi
        const BRAKE_POWER = 620;         // deselerasi rem
        const DRAG_BASE = 2.6;           // hambatan normal
        const MAX_SPEED_BASE = 590;      // unit/s -> km/h ~401
        const MIN_SPEED = 0;
        
        // ---------- SISTEM BELOK (STABIL & RESPONSIF) ----------
        let steering = 0;                // -1 (kiri) .. 1 (kanan)
        let leftPressed = false;
        let rightPressed = false;
        // faktor cornering: semakin besar steering, semakin besar hambatan + batas kecepatan turun
        // juga memberikan efek visual goyangan
        
        // ---------- NOS (NITRO) ----------
        let nosAmount = 100;             // persen 0 - 100
        let nosActive = false;
        let nosPressed = false;
        const NOS_BOOST_FORCE = 520;     // tambahan akselerasi
        const NOS_CONSUME_RATE = 48;     // % per detik
        const NOS_REFILL_PER_LAP = 42;   // setiap lap dapat tambahan NOS
        
        // ---------- KONTROL DASAR ----------
        let gasPressed = false;
        let brakePressed = false;
        
        // ---------- UPDATE FISIKA (STABIL, SMOOTH, PRESISI) ----------
        function updatePhysics(dt) {
            if(!gameActive) return;
            if(dt > 0.033) dt = 0.033;   // batas keamanan frame drop
            
            // 1. SMOOTH STEERING (responsif tanpa jitter)
            let targetSteer = 0;
            if(leftPressed) targetSteer = -1;
            if(rightPressed) targetSteer = 1;
            // smoothing natural -> handling lebih enak
            steering = steering * 0.92 + targetSteer * 0.08;
            if(Math.abs(steering) < 0.02 && targetSteer === 0) steering = 0;
            
            // 2. PENALTI BELOK (hambatan & loss of traction)
            let cornerFactor = Math.abs(steering);
            let cornerDrag = cornerFactor * 2.4;        // hambatan ekstra
            let maxSpeedPenalty = cornerFactor * 65;    // topspeed berkurang saat belok tajam
            let currentMaxSpeed = Math.max(140, MAX_SPEED_BASE - maxSpeedPenalty);
            
            // 3. AKSELERASI / REM + NOS
            let accelForce = 0;
            let usingNos = false;
            
            if(gasPressed) {
                accelForce = ACC_GAS;
                if(nosPressed && nosAmount > 0 && !brakePressed) {
                    accelForce += NOS_BOOST_FORCE;
                    usingNos = true;
                    // konsumsi NOS per detik
                    let consume = NOS_CONSUME_RATE * dt;
                    nosAmount = Math.max(0, nosAmount - consume);
                }
            }
            
            if(brakePressed) {
                accelForce = -BRAKE_POWER;
                // jika sedang rem, matikan efek NOS (tidak konsumsi)
                usingNos = false;
            }
            
            if(!gasPressed && !brakePressed) {
                // hambatan alami + corner drag
                let totalDrag = DRAG_BASE + cornerDrag;
                if(speed > 0) accelForce = -totalDrag;
                else if(speed < 0) accelForce = totalDrag;
            }
            
            // Terapkan akselerasi
            speed += accelForce * dt;
            // batas max speed (dengan penalti belok)
            if(speed > currentMaxSpeed) speed = currentMaxSpeed;
            if(speed < MIN_SPEED) speed = 0;
            
            // NOS active flag untuk visual
            nosActive = (usingNos && gasPressed && nosAmount > 0);
            
            // 4. UPDATE POSISI LINTASAN
            carPos += speed * dt;
            
            // 5. PENANGANAN LAP (FINISH LINE)
            if(carPos >= TRACK_LEN) {
                carPos -= TRACK_LEN;
                if(gameActive && raceStartTime !== null) {
                    let lapDuration = currentTimeSec - lapStartTime;
                    if(lapDuration > 0.2) {   // filter glitch
                        lapCount++;
                        currentLapVal = lapDuration;
                        if(lapDuration < bestLapTime) {
                            bestLapTime = lapDuration;
                            let bestSec = bestLapTime.toFixed(2);
                            document.getElementById('bestLap').innerText = bestSec;
                        }
                        // ISI ULANG NOS setiap lap selesai (tambah semangat)
                        nosAmount = Math.min(100, nosAmount + NOS_REFILL_PER_LAP);
                        // update UI lap
                        document.getElementById('lapCount').innerText = lapCount;
                    }
                    lapStartTime = currentTimeSec;   // reset timer lap
                }
            }
            if(carPos < 0) {
                carPos = 0;
                speed = Math.max(0, speed * 0.45);
            }
            
            // 6. UPDATE TOP SPEED (dalam km/h)
            let speedKMH = Math.floor(speed * 0.68);  // konversi realistis
            if(speedKMH > topSpeedReached) topSpeedReached = speedKMH;
            document.getElementById('topSpeed').innerText = topSpeedReached;
        }
        
        // ---------- LOOP UTAMA DAN WAKTU ----------
        let lastTimestamp = null;
        let animFrame = null;
        
        function gameLoop(nowMs) {
            if(!lastTimestamp) {
                lastTimestamp = nowMs;
                requestAnimationFrame(gameLoop);
                return;
            }
            let dt = Math.min(0.033, (nowMs - lastTimestamp) / 1000);
            if(dt <= 0) {
                lastTimestamp = nowMs;
                requestAnimationFrame(gameLoop);
                return;
            }
            
            // Update waktu balapan global (jika race aktif)
            if(gameActive && raceStartTime !== null) {
                currentTimeSec = (nowMs - raceStartTime) / 1000;
                document.getElementById('timerDisplay').innerText = currentTimeSec.toFixed(2);
            }
            
            // update fisika & gerak
            updatePhysics(dt);
            
            // gambar semua elemen
            drawGame();
            
            lastTimestamp = nowMs;
            animFrame = requestAnimationFrame(gameLoop);
        }
        
        // ========== GAMBAR VISUAL YANG KAYA & STABIL ==========
        function drawGame() {
            if(!ctx) return;
            // background gradien aspal
            let grad = ctx.createLinearGradient(0, 0, 0, CH);
            grad.addColorStop(0, "#142010");
            grad.addColorStop(1, "#071205");
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, CW, CH);
            
            // ---- LINTASAN BALAP ----
            const roadTop = 120;
            const roadBottom = CH - 95;
            const roadH = roadBottom - roadTop;
            const leftBound = 90;
            const rightBound = CW - 90;
            const roadW = rightBound - leftBound;
            
            // efek kemiringan visual karena steering (tapi tidak mempengaruhi gameplay, hanya efek)
            let visualLean = steering * 18;
            let shiftedLeft = leftBound + visualLean * 0.3;
            let shiftedRight = rightBound + visualLean * 0.5;
            shiftedLeft = Math.min(Math.max(shiftedLeft, leftBound-12), leftBound+16);
            shiftedRight = Math.min(Math.max(shiftedRight, rightBound-16), rightBound+12);
            
            // aspal
            ctx.fillStyle = "#35402b";
            ctx.fillRect(leftBound-8, roadTop-7, roadW+16, roadH+14);
            ctx.fillStyle = "#4b5a3c";
            ctx.fillRect(leftBound-3, roadTop-3, roadW+6, roadH+6);
            ctx.fillStyle = "#627a48";
            ctx.fillRect(leftBound, roadTop, roadW, roadH);
            
            // garis pinggir putih
            ctx.strokeStyle = "#fbeaa0";
            ctx.lineWidth = 3;
            ctx.strokeRect(leftBound+4, roadTop+3, roadW-8, roadH-6);
            
            // garis putus tengah (racing stripe)
            const midY = roadTop + roadH/2;
            ctx.beginPath();
            ctx.setLineDash([22, 32]);
            ctx.strokeStyle = "#ffea9e";
            ctx.lineWidth = 5;
            ctx.moveTo(leftBound+15, midY);
            ctx.lineTo(rightBound-15, midY);
            ctx.stroke();
            ctx.setLineDash([]);
            
            // posisi mobil berdasarkan progress
            let progress = carPos / TRACK_LEN;
            let carBaseX = leftBound + (roadW * progress);
            // efek sway saat belok
            let steerSway = steering * 24;
            let finalCarX = carBaseX + steerSway;
            finalCarX = Math.min(Math.max(finalCarX, leftBound+25), rightBound-25);
            
            // ----- GAMBAR MOBIL DENGAN DETAIL -----
            ctx.shadowBlur = 12;
            ctx.shadowColor = "#e08730";
            // body utama
            ctx.fillStyle = "#dc3c2a";
            ctx.beginPath();
            ctx.roundRect(finalCarX-19, midY-14, 38, 28, 10);
            ctx.fill();
            ctx.fillStyle = "#ffcd6b";
            ctx.beginPath();
            ctx.roundRect(finalCarX-13, midY-9, 26, 18, 7);
            ctx.fill();
            // kaca depan
            ctx.fillStyle = "#87cefa";
            ctx.fillRect(finalCarX-8, midY-7, 8, 9);
            ctx.fillRect(finalCarX+2, midY-7, 8, 9);
            // lampu
            ctx.fillStyle = "#ffbb44";
            ctx.fillRect(finalCarX-20, midY-7, 6, 6);
            ctx.fillRect(finalCarX+16, midY-7, 6, 6);
            // roda
            ctx.fillStyle = "#1f1f1f";
            ctx.beginPath();
            ctx.ellipse(finalCarX-15, midY-7, 6, 8, 0, 0, Math.PI*2);
            ctx.fill();
            ctx.beginPath();
            ctx.ellipse(finalCarX+15, midY-7, 6, 8, 0, 0, Math.PI*2);
            ctx.fill();
            ctx.beginPath();
            ctx.ellipse(finalCarX-15, midY+7, 6, 8, 0, 0, Math.PI*2);
            ctx.fill();
            ctx.beginPath();
            ctx.ellipse(finalCarX+15, midY+7, 6, 8, 0, 0, Math.PI*2);
            ctx.fill();
            
            // efek NOS API
            if(nosActive && gasPressed) {
                ctx.fillStyle = "#ff6500cc";
                ctx.beginPath();
                ctx.ellipse(finalCarX-29, midY-2, 14, 8, 0.2, 0, Math.PI*2);
                ctx.fill();
                ctx.fillStyle = "#ffb347";
                ctx.beginPath();
                ctx.ellipse(finalCarX-34, midY, 9, 6, 0, 0, Math.PI*2);
                ctx.fill();
            }
            
            // ----- GARIS START/FINISH -----
            let startX = leftBound;
            ctx.beginPath();
            ctx.lineWidth = 8;
            ctx.strokeStyle = "#ffdf88";
            ctx.setLineDash([12, 18]);
            ctx.moveTo(startX, roadTop-6);
            ctx.lineTo(startX, roadBottom+6);
            ctx.stroke();
            ctx.fillStyle = "#fff0b5";
            ctx.font = "bold 14px monospace";
            ctx.fillText("🏁 S/F", startX-28, roadTop-8);
            ctx.setLineDash([]);
            
            // ----- SPEEDOMETER + NOS METER -----
            let kmhNow = Math.floor(speed * 0.68);
            ctx.font = "bold 36px 'Segoe UI'";
            ctx.fillStyle = "#0affc0";
            ctx.shadowBlur = 0;
            ctx.fillText(`${kmhNow}`, CW-150, 60);
            ctx.font = "bold 14px monospace";
            ctx.fillStyle = "#d8ffa0";
            ctx.fillText("KM/H", CW-60, 48);
            
            // NOS BAR
            ctx.fillStyle = "#261d0e";
            ctx.fillRect(CW-235, 22, 160, 20);
            let nosPercent = nosAmount / 100;
            ctx.fillStyle = "#ff832b";
            ctx.fillRect(CW-235, 22, 160 * nosPercent, 20);
            ctx.strokeStyle = "#ffc285";
            ctx.lineWidth = 1.8;
            ctx.strokeRect(CW-235, 22, 160, 20);
            ctx.fillStyle = "#fff3b0";
            ctx.font = "bold 12px monospace";
            ctx.fillText(`🔥 NOS ${Math.floor(nosAmount)}%`, CW-225, 38);
            
            // BEST LAP display
            if(bestLapTime !== Infinity) {
                ctx.fillStyle = "#fcd07a";
                ctx.font = "bold 18px monospace";
                ctx.fillText(`🏆 BEST: ${bestLapTime.toFixed(2)}s`, 26, 55);
            } else {
                ctx.fillStyle = "#b9df82";
                ctx.fillText("✨ Selesaikan 1 lap untuk best time", 26, 55);
            }
            
            // CURRENT LAP TIME
            let currentLap = (currentTimeSec - lapStartTime);
            if(currentLap < 0) currentLap = 0;
            ctx.fillStyle = "#ffbc6e";
            ctx.font = "bold 22px monospace";
            ctx.fillText(`LAP ${lapCount+1} : ${currentLap.toFixed(2)} s`, 26, 115);
            
            // INDIKATOR BELOK (stabil)
            if(Math.abs(steering) > 0.15) {
                ctx.font = "bold 22px monospace";
                ctx.fillStyle = "#ffc48a";
                if(steering < 0) ctx.fillText("◀  BELOK KIRI", 42, CH-48);
                else ctx.fillText("BELOK KANAN  ▶", CW-210, CH-48);
            }
            
            // pesan jika race start null (belum start)
            if(raceStartTime === null && gameActive) {
                ctx.fillStyle = "rgba(0,0,0,0.85)";
                ctx.fillRect(0, 0, CW, CH);
                ctx.font = "bold 28px monospace";
                ctx.fillStyle = "#f5bc4c";
                ctx.fillText("🔥 GAS atau RESET untuk START! 🔥", CW/2-270, CH/2);
                ctx.font = "18px monospace";
                ctx.fillStyle = "#f3e3b0";
                ctx.fillText("Tekan ↑ / GAS atau tombol RESET", CW/2-200, CH/2+55);
            }
            ctx.shadowBlur = 0;
        }
        
        // helper roundRect
        if (!CanvasRenderingContext2D.prototype.roundRect) {
            CanvasRenderingContext2D.prototype.roundRect = function(x, y, w, h, r) {
                if (w < 2 * r) r = w / 2;
                if (h < 2 * r) r = h / 2;
                this.moveTo(x+r, y);
                this.lineTo(x+w-r, y);
                this.quadraticCurveTo(x+w, y, x+w, y+r);
                this.lineTo(x+w, y+h-r);
                this.quadraticCurveTo(x+w, y+h, x+w-r, y+h);
                this.lineTo(x+r, y+h);
                this.quadraticCurveTo(x, y+h, x, y+h-r);
                this.lineTo(x, y+r);
                this.quadraticCurveTo(x, y, x+r, y);
                return this;
            };
        }
        
        // ========== RESET LENGKAP ==========
        function resetRaceFull() {
            carPos = 0;
            speed = 0;
            steering = 0;
            leftPressed = false;
            rightPressed = false;
            gasPressed = false;
            brakePressed = false;
            nosPressed = false;
            nosActive = false;
            nosAmount = 100;
            lapCount = 0;
            bestLapTime = Infinity;
            topSpeedReached = 0;
            currentLapVal = 0;
            gameActive = true;
            
            const nowPerf = performance.now();
            raceStartTime = nowPerf;
            currentTimeSec = 0;
            lapStartTime = 0;
            
            // update UI elements
            document.getElementById('lapCount').innerText = "0";
            document.getElementById('timerDisplay').innerText = "0.00";
            document.getElementById('topSpeed').innerText = "0";
            document.getElementById('bestLap').innerText = "--:--";
        }
        
        // ========== KEYBOARD HANDLER (PREVENT SCROLL) ==========
        function onKeyDown(e) {
            const key = e.key;
            if(key === 'ArrowUp') { e.preventDefault(); gasPressed = true; if(raceStartTime === null && gameActive) resetRaceFull(); }
            else if(key === 'ArrowDown') { e.preventDefault(); brakePressed = true; }
            else if(key === 'ArrowLeft') { e.preventDefault(); leftPressed = true; }
            else if(key === 'ArrowRight') { e.preventDefault(); rightPressed = true; }
            else if(key === 'n' || key === 'N') { e.preventDefault(); nosPressed = true; }
            else if(key === 'r' || key === 'R') { e.preventDefault(); resetRaceFull(); }
        }
        
        function onKeyUp(e) {
            const key = e.key;
            if(key === 'ArrowUp') { e.preventDefault(); gasPressed = false; }
            else if(key === 'ArrowDown') { e.preventDefault(); brakePressed = false; }
            else if(key === 'ArrowLeft') { e.preventDefault(); leftPressed = false; }
            else if(key === 'ArrowRight') { e.preventDefault(); rightPressed = false; }
            else if(key === 'n' || key === 'N') { e.preventDefault(); nosPressed = false; }
        }
        
        window.addEventListener('keydown', onKeyDown);
        window.addEventListener('keyup', onKeyUp);
        
        // ========== TOMBOL SENTUH (MOBILE & PC) ==========
        const btnLeft = document.getElementById('touchLeft');
        const btnRight = document.getElementById('touchRight');
        const btnGas = document.getElementById('touchGas');
        const btnBrake = document.getElementById('touchBrake');
        const btnNos = document.getElementById('touchNos');
        const resetBtn = document.getElementById('resetBtn');
        
        function attachTouchButton(btn, onPress, onRelease) {
            btn.addEventListener('mousedown', (e) => { e.preventDefault(); onPress(); });
            window.addEventListener('mouseup', (e) => { if(btn === e.target || true) onRelease(); });
            btn.addEventListener('touchstart', (e) => { e.preventDefault(); onPress(); });
            btn.addEventListener('touchend', (e) => { e.preventDefault(); onRelease(); });
            btn.addEventListener('touchcancel', (e) => { onRelease(); });
        }
        
        attachTouchButton(btnLeft, () => { leftPressed = true; }, () => { leftPressed = false; });
        attachTouchButton(btnRight, () => { rightPressed = true; }, () => { rightPressed = false; });
        attachTouchButton(btnGas, () => { 
            gasPressed = true; 
            if(raceStartTime === null && gameActive) resetRaceFull(); 
        }, () => { gasPressed = false; });
        attachTouchButton(btnBrake, () => { brakePressed = true; }, () => { brakePressed = false; });
        attachTouchButton(btnNos, () => { nosPressed = true; }, () => { nosPressed = false; });
        
        resetBtn.addEventListener('click', () => { resetRaceFull(); });
        
        // ---------- START GAME ENGINE ----------
        resetRaceFull();      // inisialisasi penuh, timer langsung jalan tapi mobil diam aman
        lastTimestamp = null;
        animFrame = requestAnimationFrame(gameLoop);
        
        // opsional: agar canvas tidak scroll saat di mobile
        canvas.addEventListener('touchstart', (e) => e.preventDefault());
    })();
</script>
</body>
</html>
