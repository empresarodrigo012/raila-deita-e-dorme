(() => {
  "use strict";
  const canvas = document.getElementById("game");
  const ctx = canvas.getContext("2d");
  const W = 960, H = 540, WORLD = 2380, FLOOR = 440;
  const $ = (id) => document.getElementById(id);
  const overlay = $("overlay"), startBtn = $("startBtn"), message = $("message");
  const livesEl = $("lives"), coinsEl = $("coins"), scoreEl = $("score");
  const progressText = $("progressText"), progressBar = $("progressBar");
  const keys = { left:false, right:false, jump:false };
  let state = "intro", camera = 0, frame = 0, score = 0, coins = 0, lives = 5;
  let player, platforms, coinList, enemies, particles, crown, checkpoint = 60, toastTimer = 0;

  function resetLevel() {
    player = { x:60, y:360, w:34, h:54, vx:0, vy:0, onGround:false, face:1, inv:0, walk:0, coyote:0 };
    // Caminho mais largo e seguro: só três pequenos vãos, todos com plataformas de apoio.
    platforms = [
      {x:0,y:FLOOR,w:560,h:100}, {x:635,y:FLOOR,w:490,h:100},
      {x:1195,y:FLOOR,w:490,h:100}, {x:1760,y:FLOOR,w:620,h:100},
      {x:245,y:365,w:150,h:18}, {x:455,y:315,w:150,h:18},
      {x:700,y:370,w:155,h:18}, {x:900,y:320,w:160,h:18},
      {x:1260,y:365,w:160,h:18}, {x:1480,y:315,w:160,h:18},
      {x:1810,y:365,w:150,h:18}, {x:2010,y:320,w:160,h:18}
    ];
    coinList = [];
    [[270,325],[320,325],[485,275],[535,275],[735,330],[790,330],[930,280],[985,280],
     [1295,325],[1350,325],[1515,275],[1570,275],[1845,325],[1900,325],[2045,280],[2100,280],
     [580,410],[1145,410],[1705,410]].forEach(([x,y]) => coinList.push({x,y,taken:false}));
    enemies = [
      {x:780,y:402,w:31,h:38,min:690,max:1080,v:0.75,alive:true,kind:0},
      {x:1510,y:402,w:31,h:38,min:1270,max:1650,v:0.85,alive:true,kind:1}
    ];
    particles = []; crown = {x:2240,y:365,w:34,h:40,taken:false};
    camera = 0; checkpoint = 60;
  }
  resetLevel();

  function updateHud() {
    livesEl.textContent = lives;
    coinsEl.textContent = coins;
    scoreEl.textContent = score;
    const pct = Math.max(0, Math.min(100, Math.round((player.x / (crown.x + 45)) * 100)));
    progressText.textContent = pct + "%";
    progressBar.style.width = pct + "%";
  }
  function say(text) {
    message.textContent = text; message.classList.remove("hidden");
    clearTimeout(toastTimer); toastTimer = setTimeout(() => message.classList.add("hidden"), 1600);
  }
  function start() {
    if (state === "intro" || state === "over" || state === "win") {
      score = 0; coins = 0; lives = 5; resetLevel(); updateHud();
    }
    state = "play"; overlay.classList.add("hidden");
  }
  startBtn.addEventListener("click", start);

  function showEnd(won) {
    if (state !== "play") return;
    state = won ? "win" : "over";
    overlay.classList.remove("hidden");
    overlay.querySelector(".story-emblem").textContent = won ? "👑✨" : "💗";
    overlay.querySelector(".eyebrow").textContent = won ? "A COROA FOI RECUPERADA!" : "TODA HEROÍNA PODE TENTAR DE NOVO";
    overlay.querySelector("h1").innerHTML = won ? "A Coroa voltou<br><em>para Raila!</em>" : "Vamos tentar<br><em>mais uma vez?</em>";
    overlay.querySelector(".story-text").textContent = won
      ? `Parabéns, Princesinha! Você encontrou a coroa no Templo Antigo e juntou ${coins} moedas. Roma inteira comemora sua coragem!`
      : "Não tem problema! A aventura está mais fácil e a Princesinha Raila pode tentar novamente.";
    overlay.querySelector(".dedication").innerHTML = "Com carinho, <b>Dri</b> preparou esta aventura especialmente para você. ♥";
    startBtn.innerHTML = won ? "JOGAR NOVAMENTE <span>➜</span>" : "TENTAR NOVAMENTE <span>➜</span>";
    overlay.querySelector(".instructions").textContent = won ? "A Princesinha Raila é a heroína de Roma!" : "Dica: segure o botão PULAR para saltar assim que tocar no chão.";
  }
  function jump() {
    if (state !== "play") return;
    if (player.onGround || player.coyote > 0) {
      player.vy = -14.2; player.onGround = false; player.coyote = 0;
      burst(player.x + player.w/2, player.y + player.h, "#ffe2a0", 5);
    }
  }
  function setKey(e, down) {
    const k = e.key.toLowerCase();
    if (["arrowleft","arrowright","arrowup"," ","a","d","w"].includes(k)) e.preventDefault();
    if (k === "arrowleft" || k === "a") keys.left = down;
    if (k === "arrowright" || k === "d") keys.right = down;
    if (k === " " || k === "arrowup" || k === "w") {
      if (down && !keys.jump) jump();
      keys.jump = down;
    }
    if (down && k === "enter" && state !== "play") start();
  }
  window.addEventListener("keydown", e => setKey(e, true));
  window.addEventListener("keyup", e => setKey(e, false));
  window.addEventListener("blur", () => { keys.left = keys.right = keys.jump = false; });
  function bindHold(id, key) {
    const el = $(id);
    el.addEventListener("pointerdown", e => { e.preventDefault(); keys[key] = true; el.setPointerCapture(e.pointerId); });
    ["pointerup","pointercancel","lostpointercapture"].forEach(ev => el.addEventListener(ev, () => keys[key] = false));
  }
  bindHold("leftBtn", "left"); bindHold("rightBtn", "right");
  const jumpBtn = $("jumpBtn");
  jumpBtn.addEventListener("pointerdown", e => { e.preventDefault(); if (!keys.jump) jump(); keys.jump = true; jumpBtn.setPointerCapture(e.pointerId); });
  ["pointerup","pointercancel","lostpointercapture"].forEach(ev => jumpBtn.addEventListener(ev, () => keys.jump = false));

  function rect(a,b) { return a.x < b.x+b.w && a.x+a.w > b.x && a.y < b.y+b.h && a.y+a.h > b.y; }
  function burst(x,y,color,n) {
    for (let i=0;i<n;i++) particles.push({x,y,vx:(Math.random()-.5)*4.5,vy:(Math.random()-.8)*-4,life:28,color});
  }
  function respawn(messageText) {
    lives--; player.inv = 100; player.vx = 0; player.vy = 0; player.x = checkpoint; player.y = 330;
    camera = Math.max(0, Math.min(WORLD-W, checkpoint-W*.25));
    burst(player.x+15, player.y+20, "#f3a8c2", 12); updateHud();
    if (lives <= 0) setTimeout(() => showEnd(false), 350);
    else say(messageText || "Tudo bem, Raila! Continue, você consegue! 💗");
  }
  function update() {
    if (state !== "play") return;
    frame++;
    const speed = 3.55;
    player.vx = (keys.right ? speed : 0) - (keys.left ? speed : 0);
    if (player.vx) player.face = Math.sign(player.vx);
    player.x = Math.max(0, Math.min(WORLD-player.w, player.x + player.vx));
    player.walk += Math.abs(player.vx) * .13;
    const oldY = player.y;
    player.vy = Math.min(player.vy + .52, 13);
    player.y += player.vy;
    player.onGround = false;
    for (const p of platforms) {
      if (player.x+player.w > p.x && player.x < p.x+p.w && oldY+player.h <= p.y+7 && player.y+player.h >= p.y && player.vy >= 0) {
        player.y = p.y-player.h; player.vy = 0; player.onGround = true;
      }
    }
    if (player.onGround) player.coyote = 7; else player.coyote = Math.max(0, player.coyote-1);
    // Segurar o botão de pulo faz Raila saltar novamente ao aterrissar.
    if (keys.jump && player.onGround && frame % 5 === 0) jump();
    if (player.y > H+60) respawn("Ops! Vamos tentar por este caminho de novo!");
    if (player.inv > 0) player.inv--;

    for (const c of coinList) {
      if (!c.taken && Math.hypot(player.x+17-c.x, player.y+23-c.y) < 29) {
        c.taken = true; coins++; score += 100; burst(c.x,c.y,"#ffdc79",8); updateHud();
      }
    }
    for (const en of enemies) {
      if (!en.alive) continue;
      en.x += en.v;
      if (en.x < en.min || en.x+en.w > en.max) en.v *= -1;
      if (rect(player,en)) {
        if (player.vy > 1 && player.y+player.h-en.y < 24) {
          en.alive = false; player.vy = -9; score += 150; burst(en.x+15,en.y+12,"#f4ca80",10); updateHud();
        } else if (player.inv <= 1) respawn("Um pequeno susto! Você tem mais chances! ❤️");
      }
    }
    if (player.x > 1080 && checkpoint < 1100) { checkpoint = 1125; say("Ponto de descanso alcançado! ✨"); }
    for (const p of particles) { p.x += p.vx; p.y += p.vy; p.vy += .13; p.life--; }
    particles = particles.filter(p => p.life > 0);
    if (player.x > camera + W*.52) camera = Math.min(WORLD-W, player.x-W*.52);
    if (!crown.taken && rect(player, crown)) {
      crown.taken = true; score += 1000; burst(crown.x+15,crown.y+15,"#ffe18a",35); updateHud();
      setTimeout(() => showEnd(true), 450);
    }
    updateHud();
  }

  function rr(x,y,w,h,r,color) { ctx.fillStyle=color; ctx.beginPath(); ctx.roundRect(x,y,w,h,r); ctx.fill(); }
  function drawBackground() {
    const g=ctx.createLinearGradient(0,0,0,H); g.addColorStop(0,"#f6c38f"); g.addColorStop(.48,"#d88d83"); g.addColorStop(1,"#70435e"); ctx.fillStyle=g; ctx.fillRect(0,0,W,H);
    // Sol, montanhas e ciprestes distantes.
    ctx.fillStyle="#ffe6ad"; ctx.beginPath(); ctx.arc(760,105,43,0,Math.PI*2); ctx.fill();
    ctx.fillStyle="#b87578"; ctx.beginPath(); ctx.moveTo(0,350); ctx.lineTo(130,235); ctx.lineTo(260,350); ctx.lineTo(405,250); ctx.lineTo(570,350); ctx.lineTo(720,225); ctx.lineTo(960,360); ctx.lineTo(960,470); ctx.lineTo(0,470); ctx.fill();
    for(let i=0;i<9;i++) { const x=((i*155-camera*.19)%1250+1250)%1250-120; ctx.fillStyle="#49605b"; ctx.fillRect(x+14,315,7,65); ctx.beginPath(); ctx.moveTo(x,330); ctx.lineTo(x+17,260); ctx.lineTo(x+34,330); ctx.fill(); }
    // Coliseu ao fundo.
    const cx=330-(camera*.30%1150); ctx.fillStyle="#a66c68"; ctx.fillRect(cx,278,300,105); ctx.fillStyle="#e0a27d"; ctx.fillRect(cx-10,266,320,14);
    for(let i=0;i<8;i++){const x=cx+12+i*37;ctx.fillStyle="#704957";ctx.beginPath();ctx.arc(x+11,310,11,Math.PI,0);ctx.fill();ctx.fillRect(x,310,22,25);ctx.fillStyle="#e6b18a";ctx.fillRect(x-2,334,26,4);}
    // Aqueduto distante.
    const ax=650-(camera*.22%900); ctx.fillStyle="#95616a"; ctx.fillRect(ax,245,205,10);
    for(let i=0;i<5;i++){const x=ax+i*42;ctx.fillRect(x,255,8,80);ctx.fillRect(x+28,255,8,80);ctx.beginPath();ctx.arc(x+18,285,18,Math.PI,0);ctx.fill();}
  }
  function drawTemple() {
    const x=2050-camera;
    // degraus e fachada do templo no final da jornada
    ctx.fillStyle="#76505a";ctx.fillRect(x-30,420,310,20);ctx.fillStyle="#d8ad83";ctx.fillRect(x-40,410,330,12);ctx.fillRect(x-22,395,294,10);
    ctx.fillStyle="#d5a77e";ctx.fillRect(x,260,250,135);ctx.fillStyle="#f0c99a";ctx.fillRect(x-12,247,274,15);ctx.fillRect(x+18,232,238,12);
    ctx.fillStyle="#8a5b61";ctx.beginPath();ctx.moveTo(x-28,247);ctx.lineTo(x+125,168);ctx.lineTo(x+278,247);ctx.closePath();ctx.fill();
    ctx.fillStyle="#f2d2a0";ctx.beginPath();ctx.moveTo(x-13,244);ctx.lineTo(x+125,177);ctx.lineTo(x+264,244);ctx.closePath();ctx.fill();
    for(let i=0;i<5;i++){const px=x+20+i*49;rr(px,260,25,135,7,"#f0d0a1");ctx.fillStyle="#b17d70";ctx.fillRect(px+4,268,4,116);ctx.fillRect(px+17,268,4,116);ctx.fillStyle="#f7dfb8";ctx.fillRect(px-3,258,31,7);}
    // Porta escura no centro: a coroa está logo ali.
    ctx.fillStyle="#39263f";ctx.beginPath();ctx.arc(x+125,365,38,Math.PI,0);ctx.fill();ctx.fillRect(x+87,365,76,42);
    ctx.fillStyle="#e7bf79";ctx.fillRect(x+122,375,6,30);ctx.fillStyle="#ffe7a7";ctx.font="bold 16px Cinzel,serif";ctx.textAlign="center";ctx.fillText("TEMPLO",x+125,220);
  }
  function drawGround() {
    for(const p of platforms){const x=p.x-camera;ctx.fillStyle="#93624f";ctx.fillRect(x,p.y,p.w,p.h);ctx.fillStyle="#e7b681";ctx.fillRect(x,p.y,p.w,8);ctx.fillStyle="#76504b";for(let bx=p.x+12;bx<p.x+p.w-8;bx+=42){ctx.fillRect(bx-camera,p.y+27,25,5);ctx.fillRect(bx-camera+7,p.y+52,25,5);}}
  }
  function drawCoins() {
    for(const c of coinList){if(c.taken)continue;const pulse=1+Math.sin(frame*.09+c.x)*.12;ctx.save();ctx.translate(c.x-camera,c.y);ctx.scale(pulse,1);ctx.fillStyle="#9a592f";ctx.beginPath();ctx.arc(0,0,12,0,Math.PI*2);ctx.fill();ctx.fillStyle="#ffdc72";ctx.beginPath();ctx.arc(0,0,9,0,Math.PI*2);ctx.fill();ctx.fillStyle="#fff2b6";ctx.font="bold 12px serif";ctx.textAlign="center";ctx.fillText("★",0,4);ctx.restore();}
  }
  function drawCrown() {
    if(crown.taken)return;const x=crown.x-camera,y=crown.y+Math.sin(frame*.07)*4;
    ctx.save();ctx.shadowColor="#ffe58c";ctx.shadowBlur=22;ctx.fillStyle="#ffdf78";ctx.beginPath();ctx.moveTo(x-17,y+16);ctx.lineTo(x-14,y-4);ctx.lineTo(x-5,y+5);ctx.lineTo(x,y-12);ctx.lineTo(x+7,y+5);ctx.lineTo(x+15,y-4);ctx.lineTo(x+17,y+16);ctx.closePath();ctx.fill();ctx.shadowBlur=0;ctx.fillStyle="#cf6f9a";ctx.fillRect(x-3,y+1,6,7);ctx.fillStyle="#fff0b8";ctx.fillRect(x-15,y+17,31,5);ctx.restore();
    ctx.fillStyle="#fff0c8";ctx.font="bold 11px Nunito";ctx.textAlign="center";ctx.fillText("A COROA!",x,y-23);
  }
  function drawPrincess() {
    const x=player.x-camera,y=player.y;if(player.inv>0&&Math.floor(frame/6)%2===0)return;
    ctx.save();ctx.translate(x+17,y);if(player.face<0)ctx.scale(-1,1);
    // Cabelos longos e rosto.
    rr(-14,-1,28,37,9,"#68354a");rr(-11,-8,22,24,8,"#efc49f");rr(-12,-10,24,15,7,"#74394e");
    ctx.fillStyle="#f4cba9";ctx.fillRect(-8,1,17,13);ctx.fillStyle="#38243a";ctx.fillRect(-5,5,3,3);ctx.fillRect(4,5,3,3);ctx.fillStyle="#d36f84";ctx.fillRect(0,11,4,2);
    // Coroa pequena da princesa.
    ctx.fillStyle="#f8d36e";ctx.beginPath();ctx.moveTo(-10,-8);ctx.lineTo(-8,-19);ctx.lineTo(-2,-12);ctx.lineTo(2,-21);ctx.lineTo(7,-12);ctx.lineTo(11,-18);ctx.lineTo(10,-7);ctx.closePath();ctx.fill();ctx.fillStyle="#d66d99";ctx.fillRect(0,-15,4,4);
    // Vestido rosa, mangas e sapatos.
    ctx.fillStyle="#b94f7b";ctx.beginPath();ctx.moveTo(-9,14);ctx.lineTo(9,14);ctx.lineTo(17,47);ctx.lineTo(-17,47);ctx.closePath();ctx.fill();ctx.fillStyle="#f5bfd2";ctx.fillRect(-5,16,10,25);ctx.fillStyle="#f5d17e";ctx.fillRect(-10,43,21,4);
    ctx.fillStyle="#efc49f";ctx.fillRect(-15,19,6,16);ctx.fillRect(9,19,6,16);
    const step=player.onGround?Math.sin(player.walk)*3:0;ctx.fillStyle="#58344b";ctx.fillRect(-9,47,6,7+step);ctx.fillRect(4,47,6,7-step);ctx.fillStyle="#f3d59c";ctx.fillRect(-12,52+step,11,3);ctx.fillRect(2,52-step,11,3);
    ctx.restore();
  }
  function drawEnemy(e) {
    const x=e.x-camera,y=e.y;rr(x,y+8,31,29,9,e.kind===0?"#61745d":"#58627e");ctx.fillStyle="#e9c18e";ctx.fillRect(x+4,y,23,12);ctx.fillStyle="#fff0cb";ctx.fillRect(x+7,y+17,5,5);ctx.fillRect(x+20,y+17,5,5);ctx.fillStyle="#382b3b";ctx.fillRect(x+10,y+26,12,3);
  }
  function draw() {
    ctx.clearRect(0,0,W,H);drawBackground();drawTemple();drawGround();drawCoins();drawCrown();
    enemies.forEach(e=>{if(e.alive)drawEnemy(e);});drawPrincess();
    for(const p of particles){ctx.globalAlpha=Math.max(0,p.life/28);ctx.fillStyle=p.color;ctx.fillRect(p.x-camera,p.y,4,4);}ctx.globalAlpha=1;
    // Moldura dourada discreta no horizonte.
    ctx.fillStyle="#f1d19a";ctx.fillRect(0,H-3,W,3);
  }
  function loop(){update();draw();requestAnimationFrame(loop);}
  updateHud();loop();
})();
