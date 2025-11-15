<!doctype html>
<html lang="de">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>10-Level Jump & Run</title>
<style>
  html,body { height:100%; margin:0; display:flex; align-items:center; justify-content:center; background:#111; color:#eee; font-family:Inter,Segoe UI,Helvetica,Arial; }
  #game { background: linear-gradient(#87CEEB,#6EC1FF); box-shadow: 0 10px 30px rgba(0,0,0,0.6); border-radius:8px; position:relative; }
  canvas { display:block; background: transparent; }
  .overlay { position: absolute; top:12px; left:12px; color:#050505; background: rgba(255,255,255,0.85); padding:8px 10px; border-radius:6px; font-size:13px; }
  .bottom { position: absolute; bottom:12px; left:12px; color:#fff; background: rgba(0,0,0,0.6); padding:8px 10px; border-radius:6px; font-size:13px; }
  button { margin-left:8px; padding:6px 8px; border-radius:6px; border:none; cursor:pointer; }
  /* Touch Buttons */
  #touchControls { position:absolute; bottom:50px; left:50%; transform:translateX(-50%); display:flex; gap:10px; }
  .touchBtn { width:60px; height:60px; background:rgba(0,0,0,0.5); border-radius:50%; display:flex; align-items:center; justify-content:center; font-size:24px; color:#fff; user-select:none; }
</style>
</head>
<body>
<div id="game">
  <canvas id="c" width="900" height="500"></canvas>
  <div class="overlay" id="hud">Level 1 / 10</div>
  <div class="bottom" id="info">
    <span id="effectName">Effekt: —</span>
    <button id="restart">Neustart</button>
    <button id="next">Nächstes Level</button>
  </div>
  <!-- Touch Buttons -->
  <div id="touchControls">
    <div class="touchBtn" id="leftBtn">◀</div>
    <div class="touchBtn" id="upBtn">▲</div>
    <div class="touchBtn" id="rightBtn">▶</div>
    <div class="touchBtn" id="ghostBtn">E</div>
  </div>
</div>

<script>
// --- Setup ---
const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');
const W = canvas.width, H = canvas.height;
const hud = document.getElementById('hud');
const effectEl = document.getElementById('effectName');
const restartBtn = document.getElementById('restart');
const nextBtn = document.getElementById('next');

let keys = {};
window.addEventListener('keydown', e => keys[e.key.toLowerCase()] = true);
window.addEventListener('keyup', e => keys[e.key.toLowerCase()] = false);
restartBtn.onclick = () => setupLevel(currentLevelIndex);
nextBtn.onclick = () => advanceLevel();

// Touch Controls
document.getElementById('leftBtn').addEventListener('touchstart',()=>keys['arrowleft']=true);
document.getElementById('leftBtn').addEventListener('touchend',()=>keys['arrowleft']=false);
document.getElementById('rightBtn').addEventListener('touchstart',()=>keys['arrowright']=true);
document.getElementById('rightBtn').addEventListener('touchend',()=>keys['arrowright']=false);
document.getElementById('upBtn').addEventListener('touchstart',()=>keys['arrowup']=true);
document.getElementById('upBtn').addEventListener('touchend',()=>keys['arrowup']=false);
document.getElementById('ghostBtn').addEventListener('touchstart',()=>keys['e']=true);
document.getElementById('ghostBtn').addEventListener('touchend',()=>keys['e']=false);

// --- Levels ---
const levels = [
  { name:"Einführung", effect:"Kein Effekt — normales Spiel" },
  { name:"Doppelsprung", effect:"Double Jump — du kannst ein zweites Mal in der Luft springen" },
  { name:"Leichte Schwerkraft", effect:"Niedrige Gravität — langsamer Fallen" },
  { name:"Speed Boost", effect:"Erhöhte Laufgeschwindigkeit" },
  { name:"Rutschig", effect:"Slippery — Trägere Bodenhaftung" },
  { name:"Invertiert", effect:"Invertierte Steuerung (links/rechts vertauscht)" },
  { name:"Zeitlupe", effect:"Zeitlupe — alles langsamer" },
  { name:"Höherer Sprung", effect:"Super Jump — höhere Sprünge" },
  { name:"Geist", effect:"Ghost — du kannst kurz durch Plattformen gehen" },
  { name:"Mini", effect:"Shrunken — du bist kleiner und wendiger" }
];

function makePlatforms(layout){ return layout.map(l=>({x:l[0],y:l[1],w:l[2],h:l[3]})); }

const levelData = [
  { platforms: makePlatforms([[0,450,900,50],[150,380,120,16],[330,320,120,16],[520,260,120,16]]), start:{x:40,y:400}, goal:{x:820,y:210,w:40,h:40} },
  { platforms: makePlatforms([[0,450,900,50],[120,400,80,16],[240,350,80,16],[360,300,80,16],[480,250,80,16],[600,200,120,16]]), start:{x:20,y:400}, goal:{x:740,y:160,w:40,h:40} },
  { platforms: makePlatforms([[0,450,900,50],[200,380,160,16],[420,340,160,16],[640,300,120,16]]), start:{x:30,y:400}, goal:{x:760,y:260,w:40,h:40} },
  { platforms: makePlatforms([[0,450,900,50],[320,380,260,16],[0,300,180,16],[720,300,180,16]]), start:{x:10,y:400}, goal:{x:820,y:260,w:40,h:40} },
  { platforms: makePlatforms([[0,450,900,50],[150,380,120,16],[330,360,120,16],[510,350,120,16],[690,340,120,16]]), start:{x:40,y:400}, goal:{x:820,y:300,w:40,h:40} },
  { platforms: makePlatforms([[0,450,900,50],[160,380,120,16],[420,320,120,16],[640,260,120,16]]), start:{x:40,y:400}, goal:{x:760,y:210,w:40,h:40} },
  { platforms: makePlatforms([[0,450,900,50],[100,400,120,16],[260,350,120,16],[420,300,120,16],[580,250,120,16]]), start:{x:30,y:400}, goal:{x:760,y:210,w:40,h:40} },
  { platforms: makePlatforms([[0,450,900,50],[160,380,120,16],[320,320,120,16],[480,260,120,16],[640,200,120,16]]), start:{x:20,y:400}, goal:{x:760,y:160,w:40,h:40} },
  { platforms: makePlatforms([[0,450,900,50],[120,380,120,16],[360,340,120,16],[600,300,120,16]]), start:{x:30,y:400}, goal:{x:760,y:260,w:40,h:40} },
  { platforms: makePlatforms([[0,450,900,50],[140,380,140,16],[340,340,140,16],[560,300,140,16]]), start:{x:20,y:400}, goal:{x:760,y:260,w:40,h:40} }
];

let currentLevelIndex = 0;
function createPlayer(x,y){ return {x:x,y:y,w:28,h:40,vx:0,vy:0,speed:220,jumpPower:520,onGround:false,canDoubleJump:false,jumpedOnce:false,ghostTimer:0,shrink:false,facing:1}; }
let player = createPlayer(40,400);
const base = { gravity:1400, frictionGround:20, frictionAir:0.98, maxFallSpeed:1200 };

let currentLevel=null, gravity=base.gravity, timeScale=1, groundFriction=base.frictionGround, invertControls=false, levelComplete=false, levelTimer=0;

function setupLevel(index){
  currentLevelIndex=Math.min(Math.max(0,index),levelData.length-1);
  currentLevel=JSON.parse(JSON.stringify(levelData[currentLevelIndex]));
  player=createPlayer(currentLevel.start.x,currentLevel.start.y);
  applyEffect(levels[currentLevelIndex].effect);
  hud.textContent=`Level ${currentLevelIndex+1} / ${levels.length} — ${levels[currentLevelIndex].name}`;
  effectEl.textContent=`Effekt: ${levels[currentLevelIndex].effect}`;
}

function applyEffect(effect){
  player.speed=220; player.jumpPower=520; player.canDoubleJump=false; player.ghostTimer=0; player.shrink=false; gravity=base.gravity; timeScale=1; groundFriction=base.frictionGround; invertControls=false;
  switch(effect){
    case "Double Jump — du kannst ein zweites Mal in der Luft springen": player.canDoubleJump=true; break;
    case "Niedrige Gravität — langsamer Fallen": gravity=base.gravity*0.6; break;
    case "Erhöhte Laufgeschwindigkeit": player.speed=360; break;
    case "Slippery — Trägere Bodenhaftung": groundFriction=5; break;
    case "Invertierte Steuerung (links/rechts vertauscht)": invertControls=true; break;
    case "Zeitlupe — alles langsamer": timeScale=0.6; break;
    case "Super Jump — höhere Sprünge": player.jumpPower=620; break;
    case "Ghost — du kannst kurz durch Plattformen gehen": player.ghostTimer=0; break;
    case "Shrunken — du bist kleiner und wendiger": player.shrink=true; player.w=18; player.h=26; player.speed=320; player.jumpPower=480; break;
  }
}

function rectsOverlap(a,b){ return a.x<b.x+b.w && a.x+a.w>b.x && a.y<b.y+b.h && a.y+a.h>b.y; }

function update(dt){
  if(levelComplete) return; dt*=timeScale; levelTimer+=dt;
  let left=keys['arrowleft']||keys['a'], right=keys['arrowright']||keys['d'], up=keys['arrowup']||keys['w']||keys[' '], useGhost=keys['e'];
  if(invertControls)[left,right]=[right,left];
  if(left && !right){player.vx=-player.speed;player.facing=-1;} else if(right && !left){player.vx=player.speed;player.facing=1;} else {if(player.onGround) player.vx=approach(player.vx,0,groundFriction*dt*60); else player.vx*=Math.pow(base.frictionAir,dt*60);}
  if(up && player.onGround && !player._jumpHeld){player.vy=-player.jumpPower;player.onGround=false;player.jumpedOnce=true;} else if(up && !player.onGround && player.canDoubleJump && !player._doubleJumpUsed && !player._jumpHeld){player.vy=-player.jumpPower*0.88;player._doubleJumpUsed=true;}
  player._jumpHeld=up;
  if(levels[currentLevelIndex].effect.includes("Ghost")){if(useGhost && !player._ghostKeyHeld) player.ghostTimer=0.9; player._ghostKeyHeld=useGhost;}
  player.vy+=gravity*dt;if(player.vy>base.maxFallSpeed) player.vy=base.maxFallSpeed;
  player.x+=player.vx*dt; player.y+=player.vy*dt;
  player.onGround=false; let pRect={x:player.x,y:player.y,w:player.w,h:player.h};
  for(let plat of currentLevel.platforms){ if(player.ghostTimer>0) continue; let platRect={x:plat.x,y:plat.y,w:plat.w,h:plat.h}; if(rectsOverlap(pRect,platRect)){const pxCenter=player.x+player.w/2, pyCenter=player.y+player.h/2; const ox=(plat.x+plat.w/2)-pxCenter; const oy=(plat.y+plat.h/2)-pyCenter; const overlapX=(plat.w/2+player.w/2)-Math.abs(ox); const overlapY=(plat.h/2+player.h/2)-Math.abs(oy); if(overlapX<overlapY){if(ox>0)player.x-=overlapX;else player.x+=overlapX;player.vx=0;} else {if(oy>0){player.y-=overlapY;player.vy=0;player.onGround=true;player._doubleJumpUsed=false;} else {player.y+=overlapY;player.vy=0;} } pRect.x=player.x; pRect.y=player.y;} }
  if(player.ghostTimer>0){player.ghostTimer-=dt;if(player.ghostTimer<0)player.ghostTimer=0;}
  if(player.x<-50) player.x=-50; if(player.x>W-player.w+50) player.x=W-player.w+50;
  if(player.y>H+200){player.x=currentLevel.start.x;player.y=currentLevel.start.y;player.vy=0;}
  const goal={x:currentLevel.goal.x,y:currentLevel.goal.y,w:currentLevel.goal.w,h:currentLevel.goal.h};
  if(rectsOverlap({x:player.x,y:player.y,w:player.w,h:player.h},goal)){levelComplete=true; setTimeout(()=>advanceLevel(),450);}
}

function approach(value,target,amt){if(value<target)return Math.min(value+amt,target);return Math.max(value-amt,target);}
function advanceLevel(){currentLevelIndex++; if(currentLevelIndex>=levelData.length){alert("Glückwunsch — alle 10 Levels abgeschlossen!"); currentLevelIndex=0;} levelComplete=false; levelTimer=0; setupLevel(currentLevelIndex);}

function draw(){
  ctx.clearRect(0,0,W,H);
  for(let plat of currentLevel.platforms){ctx.fillStyle="#5d4037"; ctx.fillRect(plat.x,plat.y,plat.w,plat.h); ctx.fillStyle="rgba(255,255,255,0.08)"; ctx.fillRect(plat.x,plat.y,plat.w,4);}
  const g=currentLevel.goal; ctx.fillStyle="#ffd700"; ctx.fillRect(g.x,g.y,g.w,g.h); ctx.fillStyle="#a66"; ctx.fillRect(g.x+4,g.y+4,g.w-8,g.h-8);
  ctx.beginPath(); ctx.ellipse(player.x+player.w/2,player.y+player.h+6,player.w*0.8,6,0,0,Math.PI*2); ctx.fillStyle="rgba(0,0,0,0.15)"; ctx.fill();
  ctx.save(); if(player.ghostTimer>0) ctx.globalAlpha=0.45; ctx.fillStyle="#2b6af3"; ctx.fillRect(player.x,player.y,player.w,player.h); ctx.fillStyle="#fff"; ctx.fillRect(player.x+(player.w/2-4),player.y+8,2,2); ctx.restore();
  ctx.fillStyle="rgba(0,0,0,0.5)"; ctx.fillRect(0,0,250,50); ctx.fillStyle="#fff"; ctx.font="14px Arial"; ctx.fillText(`Level: ${currentLevelIndex+1}/${levels.length}`,8,18); ctx.fillText(levels[currentLevelIndex].name,8,36); ctx.fillText(`Zeit: ${Math.floor(levelTimer)}s`,150,18);
  ctx.font="12px Arial"; ctx.fillStyle="rgba(0,0,0,0.35)"; ctx.fillRect(W-260,8,250,40); ctx.fillStyle="#fff"; ctx.fillText(levels[currentLevelIndex].effect,W-250,28);
  if(player.ghostTimer>0){ctx.fillStyle="rgba(255,255,0,0.9)"; ctx.fillText("GHOST",player.x,player.y-8);}
}

let lastTime=performance.now();
function loop(ts){const dt=Math.min(0.033,(ts-lastTime)/1000); lastTime=ts; update(dt); draw(); requestAnimationFrame(loop);}

setupLevel(0); requestAnimationFrame(loop);
</script>
</body>
</html>
