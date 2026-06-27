# dark-void
you in a void
# Zhyon: The Black Void

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zhyon: The Black Void</title>
    <style>
        :root {
            --bg-black: #000000;
            --neon-blue: #0077ff;
            --neon-green: #00ff41;
            --neon-red: #ff3e3e;
        }

        * {
            box-sizing: border-box;
            user-select: none;
        }


        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            background-color: var(--bg-black);
            color: #ffffff;
            font-family: 'Courier New', Courier, monospace;
            overflow: hidden;
        }

        /* Glitch Effect Overlay */
        #glitch-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;

            z-index: 9999;
            opacity: 0;
            background: repeating-linear-gradient(0deg, rgba(255,255,255,0.05) 0px, rgba(255,255,255,0.05) 1px, transparent 1px, transparent 2px);
        }

        .glitching {
            animation: shake 0.1s infinite;
        }

        @keyframes shake {
            0% { transform: translate(0,0); }
            20% { transform: translate(-3px, 3px); }
            40% { transform: translate(3px, -3px); }
            60% { transform: translate(-3px, -3px); }
            80% { transform: translate(3px, 3px); }
            100% { transform: translate(0,0); }
        }

        /* Zhyon Entity */

        #zhyon {
            position: absolute;
            width: 80px;
            height: 80px;
            background: radial-gradient(circle at 30% 30%, #4facfe 0%, #00f2fe 100%);
            border-radius: 50%;
            box-shadow: 0 0 30px var(--neon-blue), inset 0 0 15px rgba(255,255,255,0.5);
            cursor: crosshair;
            z-index: 1000;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 0.8rem;
            color: white;
            text-shadow: 0 0 5px black;
            transition: transform 0.1s;
        }


        /* Hack Code */
        .hack-code {
            position: absolute;
            color: var(--neon-green);
            font-size: 0.9rem;
            white-space: nowrap;
            pointer-events: none;
            z-index: 10;
            opacity: 0.8;
            animation: fade-out 2s forwards;
        }

        @keyframes fade-out {
            0% { opacity: 0; transform: translateY(0); }
            20% { opacity: 1; }
            100% { opacity: 0; transform: translateY(-30px); }
        }

        /* HUD Bar */

        #hud {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 2000;
            background: rgba(0,0,0,0.8);
            border-bottom: 1px solid #333;
        }

        .stat-group {
            width: 40%;
        }

        .label {

            font-size: 0.7rem;
            margin-bottom: 5px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .bar-container {
            width: 100%;
            height: 8px;
            background: #111;
            border: 1px solid #333;
        }

        .bar-fill {
            height: 100%;
            width: 0%;
            transition: width 0.3s ease;
        }


        /* Screens */
        #start-screen, #end-screen {
            position: fixed;
            inset: 0;
            background: var(--bg-black);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 5000;
            text-align: center;
        }

        h1 {
            font-size: 3rem;
            margin-bottom: 10px;
            letter-spacing: 10px;
        }


        button {
            background: transparent;
            color: var(--neon-blue);
            border: 1px solid var(--neon-blue);
            padding: 15px 40px;
            font-family: inherit;
            font-size: 1rem;
            cursor: pointer;
            margin-top: 30px;
            transition: 0.3s;
        }

        button:hover {
            background: var(--neon-blue);
            color: black;
            box-shadow: 0 0 20px var(--neon-blue);
        }

        .hidden { display: none !important; }


        #status-msg {
            position: fixed;
            bottom: 20px;
            left: 20px;
            font-size: 0.8rem;
            color: #555;
        }
    </style>
</head>
<body>

    <div id="glitch-overlay"></div>

    <div id="hud" class="hidden">
        <div class="stat-group">
            <div class="label" style="color: var(--neon-blue)">Entity Integrity: <span id="hp-text">100%</span></div>
            <div class="bar-container">
                <div id="hp-bar" class="bar-fill" style="width: 100%; background: var(--neon-blue);"></div>
            </div>

        </div>
        <div class="stat-group" style="text-align: right;">
            <div class="label" style="color: var(--neon-red)">Infiltration: <span id="upload-text">0%</span></div>
            <div class="bar-container">
                <div id="upload-bar" class="bar-fill" style="background: var(--neon-red);"></div>
            </div>
        </div>
    </div>

    <div id="zhyon" class="hidden">ZHYON</div>

    <div id="status-msg" class="hidden">SYSTEM: VOID_MODE_ACTIVE</div>

    <!-- START SCREEN -->
    <div id="start-screen">
        <h1 style="color: var(--neon-blue)">ZHYON</h1>
        <p style="color: #666">The void is compromised.</p>
        <button id="start-btn">INITIATE PURGE</button>
    </div>


    <!-- END SCREEN -->
    <div id="end-screen" class="hidden">
        <h1 id="end-title">DELETED</h1>
        <p id="end-desc">The entity has been removed from the void.</p>
        <button onclick="location.reload()">REBOOT</button>
    </div>

    <script>
        let hp = 100;
        let upload = 0;
        let active = false;
        let lastClick = Date.now();
        let moveTimer;
        let clock;

        const zhyon = document.getElementById('zhyon');
        const hpBar = document.getElementById('hp-bar');
        const uploadBar = document.getElementById('upload-bar');
        const hpText = document.getElementById('hp-text');

        const uploadText = document.getElementById('upload-text');

        const hackLines = [
            "void.inject(root_access)",
            "system.memory.leak()",
            "zhyon.presence = 100%",
            "exec(hack_script)",
            "deleting_reality.sys",
            "bypass_firewall()"
        ];

        function start() {
            active = true;
            document.getElementById('start-screen').classList.add('hidden');
            document.getElementById('hud').classList.remove('hidden');
            document.getElementById('status-msg').classList.remove('hidden');
            zhyon.classList.remove('hidden');
            
            lastClick = Date.now();

            moveZhyon();
            moveTimer = setInterval(moveZhyon, 1500);
            clock = setInterval(tick, 1000);
        }

        function moveZhyon() {
            if (!active) return;
            const x = Math.random() * (window.innerWidth - 100);
            const y = Math.max(100, Math.random() * (window.innerHeight - 100));
            zhyon.style.left = `${x}px`;
            zhyon.style.top = `${y}px`;
        }

        function tick() {
            if (!active) return;
            
            const now = Date.now();
            let rate = 2;


            if (now - lastClick > 3000) {
                rate = 7; // Heavy penalty for being slow
                injectCode();
            }

            upload += rate;
            if (upload > 100) upload = 100;
            
            uploadBar.style.width = `${upload}%`;
            uploadText.innerText = `${upload}%`;

            if (upload >= 100) endGame(false);
        }

        function injectCode() {
            const el = document.createElement('div');
            el.className = 'hack-code';
            el.innerText = hackLines[Math.floor(Math.random() * hackLines.length)];
            el.style.left = `${Math.random() * 80}vw`;

            el.style.top = `${Math.random() * 80}vh`;
            document.body.appendChild(el);
            setTimeout(() => el.remove(), 2000);
            
            document.body.classList.add('glitching');
            document.getElementById('glitch-overlay').style.opacity = '0.4';
            setTimeout(() => {
                document.body.classList.remove('glitching');
                document.getElementById('glitch-overlay').style.opacity = '0';
            }, 200);
        }

        function endGame(won) {
            active = false;
            clearInterval(moveTimer);
            clearInterval(clock);
            
            zhyon.classList.add('hidden');
            document.getElementById('hud').classList.add('hidden');

            document.getElementById('end-screen').classList.remove('hidden');

            if (!won) {
                document.getElementById('end-title').innerText = "HACKED";
                document.getElementById('end-title').style.color = "var(--neon-red)";
                document.getElementById('end-desc').innerText = "Zhyon has taken control of the void.";
            }
        }

        zhyon.addEventListener('click', () => {
            if (!active) return;
            hp -= 10;
            lastClick = Date.now();
            
            if (hp < 0) hp = 0;
            hpBar.style.width = `${hp}%`;
            hpText.innerText = `${hp}%`;

            // Make him move faster as he dies

            clearInterval(moveTimer);
            const newSpeed = Math.max(500, 1500 - (100 - hp) * 10);
            moveTimer = setInterval(moveZhyon, newSpeed);
            
            moveZhyon();
            if (hp <= 0) endGame(true);
        });

        document.getElementById('start-btn').addEventListener('click', start);
    </script>
</body>
</html>


