# Real-zombie-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Moonlight Survivor - Giselle ❤️</title>
    <style>
        * { 
            margin: 0; padding: 0; box-sizing: border-box; 
            -webkit-tap-highlight-color: transparent; 
            touch-action: none; 
        }
        body, html { width: 100%; height: 100%; overflow: hidden; background: #050505; position: fixed; font-family: sans-serif; }

        #game-stage { position: relative; width: 100vw; height: 100vh; overflow: hidden; }
        #sky { position: absolute; inset: 0; background: radial-gradient(circle at 50% 15%, #1a1a2e 0%, #050505 70%); z-index: -2; }
        #moon { position: absolute; top: 15%; left: 50%; transform: translateX(-50%); width: 80px; height: 80px; background: #f5f5f5; border-radius: 50%; box-shadow: 0 0 40px 10px rgba(255, 255, 255, 0.2); z-index: -1; }

        /* Muzzle Flash Effect */
        #flash { 
            position: absolute; inset: 0; background: rgba(255, 165, 0, 0.2); 
            opacity: 0; pointer-events: none; z-index: 150; transition: opacity 0.05s;
        }

        #blaster { 
            position: absolute; bottom: 25%; left: 50%; width: 40px; height: 80px;
            background: linear-gradient(to right, #2c3e50, #bdc3c7, #2c3e50);
            border-radius: 5px; z-index: 100; transition: left 0.1s ease-out;
            transform: translateX(-50%);
        }
        .shield-active { box-shadow: 0 0 30px 5px #00d2d3 !important; }

        #hud { position: absolute; top: 8%; width: 100%; display: flex; flex-direction: column; align-items: center; z-index: 200; color: #fff; text-transform: uppercase; letter-spacing: 2px; }
        #lives { font-size: 22px; margin-top: 10px; color: #ff4757; transition: transform 0.2s; }

        .zombie { position: absolute; width: 50px; height: 70px; background: #000; border-radius: 10px 10px 0 0; box-shadow: 0 0 15px rgba(255, 0, 0, 0.3); transform: translateX(-50%); z-index: 50; }
        .boss { width: 120px !important; height: 160px !important; box-shadow: 0 0 50px rgba(255, 0, 0, 0.6) !important; }
        .bolt { position: absolute; width: 4px; height: 25px; background: #f1c40f; box-shadow: 0 0 15px #f1c40f; z-index: 60; transform: translateX(-50%); }
        .perk { position: absolute; font-size: 40px; transform: translateX(-50%); z-index: 80; filter: drop-shadow(0 0 10px white); }

        #wave-announcer { display: none; position: absolute; inset: 0; background: rgba(0,0,0,0.9); z-index: 500; flex-direction: column; justify-content: center; align-items: center; color: #f1c40f; }
        #sleep-scene { display: none; position: fixed; inset: 0; background: #050505; z-index: 2000; flex-direction: column; justify-content: center; align-items: center; text-align: center; color: white; padding: 20px; }
        .overlay { position: fixed; inset: 0; background: #000; display: flex; flex-direction: column; justify-content: center; align-items: center; z-index: 1000; color: white; }
    </style>
</head>
<body>

<div id="game-stage">
    <div id="flash"></div>
    <div id="sky"></div>
    <div id="moon"></div>
    <div id="blaster"></div>
    <div id="hud">
        <div id="wave-txt" style="font-size: 1.2rem; color: #ff4757;">Wave 1 / 10</div>
        <div id="combo-txt" style="color: #00d2d3; font-size: 14px; margin-top: 5px;">Combo x0</div>
        <div id="lives">❤❤❤</div>
    </div>
    <div id="wave-announcer">
        <h1 id="announce-main" style="font-size: 2.5rem;">WAVE COMPLETE</h1>
        <p style="margin-top: 10px; opacity: 0.7;">NEXT LEVEL INCOMING</p>
    </div>
</div>

<div id="start-screen" class="overlay">
    <h1 style="letter-spacing: 5px;">MOONLIGHT SURVIVOR</h1>
    <p style="margin-top: 20px; opacity: 0.6;">Barrel Fixed & Realistic Perks!</p>
    <button style="padding: 15px 40px; margin-top: 20px; background: transparent; color: white; border: 1px solid white;" onclick="startGame()">Initiate Defense</button>
</div>

<div id="sleep-scene">
    <div style="font-size: 60px; margin-bottom: 30px;">🛌</div>
    <h1 style="color: #f1c40f;">REALITY RESTORED</h1>
    <p style="padding: 20px; line-height: 1.8;">
        I love you Giselle! My gorgeous, precious, smart, talented, sweet perfect baby!<br><br>
        Goodnight my love and sweet dreams. ❤️
    </p>
</div>

<audio id="actionMusic" loop><source src="https://www.bensound.com/bensound-music/bensound-epic.mp3" type="audio/mpeg"></audio>

<script>
    // ZOOM LOCK
    document.addEventListener('touchstart', (e) => { if (e.touches.length > 1) e.preventDefault(); }, { passive: false });
    let lastT = 0; document.addEventListener('touchend', (e) => { let n = Date.now(); if (n - lastT <= 300) e.preventDefault(); lastT = n; }, false);

    let active = false, currentWave = 1, zombiesToSpawn = 0, zombiesActive = 0, lives = 3, combo = 0, hasShield = false;
    const blaster = document.getElementById('blaster');
    const flash = document.getElementById('flash');
    const music = document.getElementById('actionMusic');

    function startGame() { document.getElementById('start-screen').style.display = 'none'; active = true; music.play(); startWave(); }

    function startWave() {
        if (currentWave > 10) { endToSleep(); return; }
        document.getElementById('wave-txt').innerText = `Wave ${currentWave} / 10`;
        zombiesToSpawn = currentWave * 4; zombiesActive = zombiesToSpawn;
        spawnZombies();
        if (Math.random() > 0.5) setTimeout(spawnPerk, 3000);
    }

    document.addEventListener('touchstart', (e) => { 
        if (!active) return; 
        blaster.style.left = e.touches[0].clientX + 'px'; 
        fireBolt(e.touches[0].clientX); 
    }, {passive: false});

    function fireBolt(x) {
        // Muzzle Flash
        flash.style.opacity = "1";
        setTimeout(() => flash.style.opacity = "0", 50);

        const b = document.createElement('div'); b.className = 'bolt'; b.style.left = x + 'px'; b.style.bottom = '25%'; document.body.appendChild(b);
        let bY = 25;
        const fly = setInterval(() => {
            bY += 12; b.style.bottom = bY + '%';
            document.querySelectorAll('.zombie').forEach(z => {
                let bR = b.getBoundingClientRect(), zR = z.getBoundingClientRect();
                if (bR.left < zR.right && bR.right > zR.left && bR.top < zR.bottom && bR.bottom > zR.top) {
                    combo++; document.getElementById('combo-txt').innerText = `Combo x${combo}`;
                    b.remove(); clearInterval(fly);
                    z.remove(); zombiesActive--;
                    if (zombiesActive <= 0) { currentWave++; announceWave(); }
                }
            });
            if (bY > 100) { b.remove(); clearInterval(fly); combo = 0; document.getElementById('combo-txt').innerText = 'Combo x0'; }
        }, 12);
    }

    function spawnPerk() {
        if (!active) return;
        const p = document.createElement('div'); p.className = 'perk';
        const isHeart = Math.random() > 0.5;
        p.innerHTML = isHeart ? '❤️' : '✨';
        p.style.left = (Math.random() * 80 + 10) + 'vw'; p.style.top = '-50px';
        document.body.appendChild(p);
        let y = -50;
        const fall = setInterval(() => {
            y += 5; p.style.top = y + 'px';
            let pR = p.getBoundingClientRect(), bR = blaster.getBoundingClientRect();
            if (pR.left < bR.right && pR.right > bR.left && pR.top < bR.bottom && pR.bottom > bR.top) {
                if (isHeart) { 
                    lives++;
                    updateLivesDisplay(); 
                } else { 
                    hasShield = true; blaster.classList.add('shield-active'); 
                }
                p.remove(); clearInterval(fall);
            }
            if (y > window.innerHeight) { p.remove(); clearInterval(fall); }
        }, 16);
    }

    function spawnZombies() {
        if (!active || zombiesToSpawn <= 0) return;
        const z = document.createElement('div'); z.className = 'zombie';
        z.style.left = (Math.random() * 80 + 10) + 'vw'; z.style.top = '-150px'; 
        document.body.appendChild(z);
        let y = -150;
        const fall = setInterval(() => {
            if (!active) { clearInterval(fall); z.remove(); return; }
            y += (3.5 + (currentWave * 0.4)); z.style.top = y + 'px';
            if (y > window.innerHeight) { 
                if (hasShield) { hasShield = false; blaster.classList.remove('shield-active'); }
                else { lives--; updateLivesDisplay(); }
                z.remove(); zombiesActive--; 
                if (zombiesActive <= 0) { currentWave++; announceWave(); }
                if (lives <= 0) location.reload();
                clearInterval(fall); 
            }
        }, 16);
        zombiesToSpawn--;
        setTimeout(spawnZombies, 1000 - (currentWave * 60));
    }

    function updateLivesDisplay() {
        const display = document.getElementById('lives');
        display.innerText = "❤".repeat(Math.max(0, lives));
        display.style.transform = "scale(1.3)";
        setTimeout(() => display.style.transform = "scale(1)", 200);
    }

    function announceWave() {
        active = false; const ann = document.getElementById('wave-announcer');
        ann.style.display = 'flex';
        setTimeout(() => { ann.style.display = 'none'; active = true; startWave(); }, 2000);
    }

    function endToSleep() { active = false; music.pause(); document.getElementById('game-stage').style.display='none'; document.getElementById('sleep-scene').style.display='flex'; }
</script>
</body>
</html>
