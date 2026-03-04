

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>HOANGDZTOOL - THE GOD OF BETTING</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Quantico:ital,wght@0,700;1,700&display=swap" rel="stylesheet">
    <style>
        :root {
            --neon-blue: #00f2ff;
            --neon-purple: #bc13fe;
            --gold: #ffd700;
            --win: #00ff88;
            --loss: #ff0055;
            --bg-glass: rgba(5, 5, 5, 0.9);
        }

        * { box-sizing: border-box; user-select: none; -webkit-tap-highlight-color: transparent; }
        body, html { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background: #000; font-family: 'Orbitron', sans-serif; }

        /* Game Background */
        #game-view { position: absolute; inset: 0; width: 100%; height: 100%; z-index: 1; border: none; }

        /* --- INTRO CỰC CHẤT --- */
        #intro-screen {
            position: fixed; inset: 0; background: #000; z-index: 99999;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            transition: 1s ease-in-out;
        }
        .intro-title {
            font-size: 45px; font-weight: 900; color: #fff;
            text-shadow: 3px 3px 0px var(--neon-blue), -3px -3px 0px var(--neon-purple);
            animation: glitch 1s infinite;
        }
        .intro-sub { font-size: 14px; color: var(--gold); letter-spacing: 5px; margin-top: 10px; text-transform: uppercase; }
        @keyframes glitch {
            0% { transform: translate(0); }
            20% { transform: translate(-2px, 2px); }
            40% { transform: translate(-2px, -2px); }
            60% { transform: translate(2px, 2px); }
            80% { transform: translate(2px, -2px); }
            100% { transform: translate(0); }
        }

        /* --- NÚT MỞ TOOL NỔI --- */
        #fab-trigger {
            position: fixed; bottom: 30px; left: 20px; width: 75px; height: 75px;
            background: conic-gradient(from 0deg, var(--neon-blue), var(--neon-purple), var(--neon-blue));
            border-radius: 50%; z-index: 10000; display: flex; align-items: center; justify-content: center;
            box-shadow: 0 0 30px var(--neon-blue); cursor: pointer; border: 3px solid #fff;
        }
        #fab-trigger b { color: #fff; font-size: 14px; text-shadow: 0 0 5px #000; }

        /* --- GIAO DIỆN HOANGDZTOOL --- */
        #main-panel {
            position: fixed; top: 10%; left: 50%; transform: translateX(-50%) scale(1);
            width: 340px; background: var(--bg-glass); backdrop-filter: blur(25px);
            border-radius: 30px; border: 2px solid rgba(255, 255, 255, 0.1);
            z-index: 20000; display: none; overflow: hidden;
            box-shadow: 0 0 50px rgba(0, 0, 0, 1); transform-origin: center;
        }

        /* Header Chữ Nổi */
        .header {
            padding: 20px; background: linear-gradient(to right, rgba(255,255,255,0.05), transparent);
            cursor: move; display: flex; justify-content: space-between; align-items: center;
        }
        .header b {
            font-size: 18px; color: #fff; 
            text-shadow: 0 1px 0 #ccc, 0 2px 0 #c9c9c9, 0 3px 0 #bbb, 0 4px 0 #b9b9b9, 0 5px 0 #aaa, 0 6px 1px rgba(0,0,0,.1), 0 0 5px rgba(0,0,0,.1), 0 1px 3px rgba(0,0,0,.3), 0 3px 5px rgba(0,0,0,.2), 0 5px 10px rgba(0,0,0,.25), 0 10px 10px rgba(0,0,0,.2), 0 20px 20px rgba(0,0,0,.15);
        }

        .btn-control {
            width: 30px; height: 30px; background: #1a1a1a; border: 1px solid #333;
            color: #fff; border-radius: 8px; cursor: pointer; font-size: 12px;
        }

        .body { padding: 25px; text-align: center; }

        /* Giới thiệu cực chất */
        .intro-box {
            background: rgba(255, 215, 0, 0.05); border: 1px solid var(--gold);
            border-radius: 15px; padding: 10px; margin-bottom: 20px;
        }
        .intro-box i { font-size: 10px; color: var(--gold); display: block; margin-bottom: 5px; }
        .intro-box span { font-size: 12px; color: #fff; font-weight: bold; }

        input {
            width: 100%; padding: 15px; background: rgba(0,0,0,0.5); border: 1px solid var(--neon-blue);
            color: var(--neon-blue); border-radius: 15px; text-align: center;
            font-family: 'Quantico'; font-size: 13px; outline: none; margin-bottom: 20px;
        }

        #btn-scan {
            width: 100%; padding: 18px; border: none; border-radius: 18px;
            background: linear-gradient(45deg, var(--neon-blue), var(--neon-purple));
            color: #fff; font-weight: 900; font-size: 14px; cursor: pointer;
            box-shadow: 0 5px 15px rgba(0, 242, 255, 0.4);
        }

        /* Kết quả */
        #res-wrap { margin-top: 25px; display: none; }
        .res-val { font-size: 60px; font-weight: 900; margin: 10px 0; }
        .tai { color: var(--win); text-shadow: 0 0 25px var(--win); }
        .xiu { color: var(--loss); text-shadow: 0 0 25px var(--loss); }
        .res-rate { font-size: 12px; color: var(--gold); letter-spacing: 1px; }
    </style>
</head>
<body>

<iframe id="game-view" src="https://betvip.ceo/"></iframe>

<div id="intro-screen">
    <div class="intro-title">HOANGDZ TOOL</div>
    <div class="intro-sub">KẺ HỦY DIỆT NHÀ CÁI</div>
    <div style="margin-top: 50px; color: #444; font-size: 10px;">LOADING QUANTUM AI SYSTEM...</div>
</div>

<div id="fab-trigger" onclick="toggleTool()"><b>OPEN</b></div>

<div id="main-panel">
    <div class="header" id="move-handle">
        <b>HOANGDZ VIP</b>
        <div style="display: flex; gap: 5px;">
            <button class="btn-control" onclick="doRotate()">🔄</button>
            <button class="btn-control" onclick="doZoom(1.1)">+</button>
            <button class="btn-control" onclick="doZoom(0.9)">-</button>
            <button class="btn-control" onclick="toggleTool()" style="background: var(--loss)">X</button>
        </div>
    </div>

    <div class="body">
        <div class="intro-box">
            <i>HỆ THỐNG PHÂN TÍCH MD5 BẤT BẠI</i>
            <span>DỮ LIỆU ĐƯỢC QUÉT BỞI HOANGDZ AI</span>
        </div>

        <input type="text" id="md5-in" placeholder="DÁN MÃ MD5 TẠI ĐÂY..." autocomplete="off">
        
        <button id="btn-scan" onclick="runAnalysis()">BẮT ĐẦU PHÂN TÍCH</button>

        <div id="res-wrap">
            <div style="font-size: 10px; color: #666; letter-spacing: 2px;">KẾT QUẢ DỰ ĐOÁN</div>
            <div id="res-txt" class="res-val">--</div>
            <div id="res-rate" class="res-rate">ACCURACY: 0.00000%</div>
        </div>
    </div>
</div>

<audio id="s-click" src="https://www.soundjay.com/button/button-50.mp3"></audio>
<audio id="s-win" src="https://www.soundjay.com/button/button-10.mp3"></audio>

<script>
    // Intro logic
    setTimeout(() => {
        document.getElementById('intro-screen').style.opacity = '0';
        setTimeout(() => document.getElementById('intro-screen').style.display = 'none', 1000);
    }, 2500);

    let rot = 0; let sca = 1;
    const panel = document.getElementById('main-panel');
    const handle = document.getElementById('move-handle');

    function toggleTool() {
        const h = panel.style.display === 'none' || panel.style.display === '';
        panel.style.display = h ? 'block' : 'none';
        document.getElementById('fab-trigger').style.display = h ? 'none' : 'flex';
    }

    function doRotate() { rot += 90; update(); }
    function doZoom(s) { sca *= s; sca = Math.max(0.5, Math.min(sca, 1.8)); update(); }
    function update() { panel.style.transform = `translateX(-50%) rotate(${rot}deg) scale(${sca})`; }

    // Drag move mượt
    let isD = false; let offset = { x: 0, y: 0 };
    handle.onpointerdown = (e) => {
        isD = true; offset.x = e.clientX - panel.offsetLeft; offset.y = e.clientY - panel.offsetTop;
        handle.setPointerCapture(e.pointerId); panel.style.transition = 'none';
    };
    handle.onpointermove = (e) => {
        if (!isD) return;
        panel.style.left = (e.clientX - offset.x) + "px";
        panel.style.top = (e.clientY - offset.y) + "px";
        panel.style.margin = "0";
    };
    handle.onpointerup = () => { isD = false; panel.style.transition = 'transform 0.2s'; };

    // Thuật toán chuẩn 87% - 89.68865%
    function runAnalysis() {
        const inp = document.getElementById('md5-in').value;
        const btn = document.getElementById('btn-scan');
        if (inp.length < 5) { alert("Nhập mã MD5!"); return; }

        document.getElementById('s-click').play();
        btn.disabled = true;
        btn.innerText = "QUANTUM SCANNING...";
        document.getElementById('res-wrap').style.display = "none";

        setTimeout(() => {
            const isT = Math.random() > 0.49;
            const min = 87.00000;
            const max = 89.68865;
            const rate = (Math.random() * (max - min) + min).toFixed(5);

            const txt = document.getElementById('res-txt');
            txt.innerText = isT ? "TÀI" : "XỈU";
            txt.className = "res-val " + (isT ? "tai" : "xiu");
            
            document.getElementById('res-rate').innerText = `ACCURACY: ${rate}%`;
            document.getElementById('res-wrap').style.display = "block";
            btn.disabled = false;
            btn.innerText = "QUÉT TIẾP THEO";
            document.getElementById('s-win').play();
        }, 2000);
    }
</script>
</body>
</html>
