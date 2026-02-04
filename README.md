<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Robot Brawl Real</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif;}
body{background:radial-gradient(circle at top,#0a1a2b,#05080f);color:#fff;overflow:hidden;transition:.3s;}
body.light{background:#f4f4f4;color:#000;}
.screen{display:none;width:100vw;height:100vh;flex-direction:column;align-items:center;justify-content:center;}
.active{display:flex;animation:fade .3s;}
@keyframes fade{from{opacity:0;transform:scale(.95)}to{opacity:1}}
h1{font-size:32px;margin-bottom:12px;text-shadow:0 0 15px #00f2fe;text-align:center;}
.menu-btn{width:200px;padding:12px;margin:6px;border:none;border-radius:14px;font-size:16px;background:linear-gradient(135deg,#00f2fe,#4facfe);color:#000;cursor:pointer;box-shadow:0 4px 12px rgba(0,0,0,.5);transition:.2s;}
.menu-btn:hover{transform:scale(1.05);}
canvas{background:linear-gradient(#0a0f1f,#05080f);border-radius:18px;max-width:100%;height:auto;}
.controls{display:flex;gap:16px;margin-top:6px;}
.ctrl{width:50px;height:50px;border-radius:50%;background:#00f2fe;color:#000;font-size:24px;display:flex;align-items:center;justify-content:center;user-select:none;}
#pauseBtn,#exitBtn{position:absolute;top:6px;padding:6px 10px;border:none;border-radius:8px;background:#ff5555;color:#fff;cursor:pointer;z-index:10;}
#pauseBtn{right:60px;}
#trophyDisplay{font-size:16px;margin-top:6px;text-shadow:0 0 8px #ffdd00;text-align:center;}
</style>
</head>
<body>

<!-- MENU -->
<div class="screen active" id="menu">
<h1>🤖 ROBOT BRAWL REAL</h1>
<button class="menu-btn" onclick="selectMode()">ВЫБРАТЬ РЕЖИМ</button>
<button class="menu-btn" onclick="openHeroes()">ВЫБРАТЬ ПЕРСОНАЖА</button>
<button class="menu-btn" onclick="show('settings')">⚙️ НАСТРОЙКИ</button>
<div id="trophyDisplay">🏆 Твои трофеи: 0</div>
</div>

<!-- MODES -->
<div class="screen" id="modes">
<h2>Выбор режима</h2>
<button class="menu-btn" onclick="startGame('team')">Team Clash (3v3)</button>
<button class="menu-btn" onclick="startGame('power')">Power Battle</button>
<button class="menu-btn" onclick="startGame('solo')">Solo Rush</button>
<button class="menu-btn" onclick="startGame('boss')">Boss Fight</button>
<button class="menu-btn" onclick="show('menu')">НАЗАД</button>
</div>

<!-- HEROES -->
<div class="screen" id="heroes">
<h2>Выбор персонажа</h2>
<div id="heroList"></div>
<button class="menu-btn" onclick="show('menu')">НАЗАД</button>
</div>

<!-- SETTINGS -->
<div class="screen" id="settings">
<h2>⚙️ Настройки</h2>
<label>Тема
<select onchange="setTheme(this.value)">
<option value="dark">Тёмная</option>
<option value="light">Яркая</option>
</select>
</label>
<label>FPS
<select onchange="setFPS(this.value)">
<option>30</option>
<option selected>60</option>
<option>120</option>
</select>
</label>
<label>Графика
<select onchange="setGraphics(this.value)">
<option value="low">Low</option>
<option value="high">High</option>
</select>
</label>
<label>Чувствительность
<input type="range" min="2" max="10" value="5" oninput="sens=this.value">
</label>
<label>Звуки
<select onchange="toggleSound(this.value)">
<option value="on">Включено</option>
<option value="off">Выключено</option>
</select>
</label>
<label>Вибрация
<select onchange="toggleVib(this.value)">
<option value="on">Включено</option>
<option value="off">Выключено</option>
</select>
</label>
<label>Вибрация персонажа
<select onchange="toggleHeroVib(this.value)">
<option value="on">Включено</option>
<option value="off">Выключено</option>
</select>
</label>
<label>Авто-стрельба
<select onchange="toggleAutoShoot(this.value)">
<option value="off">Выключено</option>
<option value="on">Включено</option>
</select>
</label>
<label>Супер-ульт
<select onchange="toggleSuper(this.value)">
<option value="off">Выключено</option>
<option value="on">Включено</option>
</select>
</label>
<button class="menu-btn" onclick="show('menu')">НАЗАД</button>
</div>

<!-- GAME -->
<div class="screen" id="game">
<canvas id="c" width="360" height="520"></canvas>
<p id="ui"></p>
<button id="pauseBtn" onclick="pauseGame()">⏸ ПАУЗА</button>
<button id="exitBtn" onclick="exitGame()">❌ ВЫХОД</button>
<div class="controls" id="ctrls">
<div class="ctrl" ontouchstart="dir=-1" ontouchend="dir=0">◀</div>
<div class="ctrl" ontouchstart="dir=1" ontouchend="dir=0">▶</div>
</div>
</div>

<script>
// ===== SAVE & SETTINGS =====
let save=JSON.parse(localStorage.save||'{}');
let trophies=save.trophies||0;
let level=save.level||1;
let heroIndex=save.hero||0;
let heroSkin=save.skin||0;
let fps=save.fps||60; let frameDelay=1000/fps; let lastFrame=0;
let sens=save.sens||5;
let graphics=save.graphics||"high";
let soundOn=save.soundOn!==undefined?save.soundOn:true;
let vibOn=save.vibOn!==undefined?save.vibOn:true;
let heroVib=save.heroVib!==undefined?save.heroVib:true;
let autoShoot=save.autoShoot||false;
let superOn=save.superOn!==undefined?save.superOn:true;
let gameMode='solo';
let paused=false;

// ===== HEROES =====
const heroes=Array.from({length:50},(_,i)=>({
id:i,name:"R-"+(i+1),unlock:i*50,skin:0,
colors:[`hsl(${i*7},80%,55%)`,`hsl(${i*7+20},90%,65%)`],
ability:i%5,super:i%3
}));
let hero=heroes[heroIndex];

// ===== AUDIO =====
const AC=new (window.AudioContext||webkitAudioContext)();
function playSound(f,d=.15){if(!soundOn)return;let o=AC.createOscillator(),g=AC.createGain();o.connect(g);g.connect(AC.destination);o.frequency.value=f;g.gain.value=.03;o.start();g.gain.exponentialRampToValueAtTime(.0001,AC.currentTime+d);o.stop(AC.currentTime+d);}

// ===== UI =====
function show(id){
document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
document.getElementById(id).classList.add("active");
updateTrophyDisplay();
playSound(600);
}
function updateTrophyDisplay(){document.getElementById("trophyDisplay").innerText="🏆 Твои трофеи: "+trophies;}

function openHeroes(){
const list=document.getElementById("heroList"); list.innerHTML="";
heroes.forEach(h=>{
let d=document.createElement("div");
d.className="card"+(trophies<h.unlock?" locked":"")+(h===hero?" active":"");
d.innerHTML=`${h.name}<br>Skin ${h.skin+1}<br>Разблок: ${h.unlock}🏆`;
d.onclick=()=>{
if(trophies<h.unlock)return;
hero=h; hero.skin=(hero.skin+1)%2;
heroIndex=h.id;
save.hero=heroIndex; save.skin=hero.skin; localStorage.save=JSON.stringify(save);
updateTrophyDisplay(); playSound(900);
};
list.appendChild(d);
});
show("heroes");
}

function selectMode(){show('modes');}

// ===== SETTINGS FUNCTIONS =====
function setTheme(v){document.body.className=v;save.theme=v;saveData();}
function setFPS(v){fps=parseInt(v);frameDelay=1000/fps;save.fps=fps;saveData();}
function setGraphics(v){graphics=v;save.graphics=v;saveData();}
function toggleSound(v){soundOn=v=="on";save.soundOn=soundOn;saveData();}
function toggleVib(v){vibOn=v=="on";save.vibOn=vibOn;saveData();}
function toggleHeroVib(v){heroVib=v=="on";save.heroVib=heroVib;saveData();}
function toggleAutoShoot(v){autoShoot=v=="on";save.autoShoot=autoShoot;saveData();}
function toggleSuper(v){superOn=v=="on";save.superOn=superOn;saveData();}
function saveData(){localStorage.save=JSON.stringify(save);}

// ===== GAME =====
const c=document.getElementById("c"),x=c.getContext("2d");
let p={x:160,y:450,s:30}; let bullets=[],enemies=[],boss=null; let dir=0,run=false,score=0,timer45=0;

document.addEventListener("keydown",e=>{if(e.key=="ArrowLeft"||e.key=="a")dir=-1;if(e.key=="ArrowRight"||e.key=="d")dir=1;if(e.key=="ArrowUp"||e.key=="w")p.y-=5;if(e.key=="ArrowDown"||e.key=="s")p.y+=5;if(e.key==" ")shoot();});
document.addEventListener("keyup",()=>dir=0);
c.addEventListener("touchstart",e=>{let t=e.touches[0];if(t.clientX<c.width/2)dir=-1;else dir=1;});
c.addEventListener("touchend",()=>dir=0);

function startGame(mode){gameMode=mode;startLevel();}
function startLevel(){score=0;bullets=[];enemies=[];boss=null;timer45=0;run=true;paused=false;spawnLevel();show("game");requestAnimationFrame(loop);}
function shoot(){if(autoShoot||true)bullets.push({x:p.x+16,y:p.y});playSound(1200,.1); if(heroVib)navigator.vibrate?.(15);}
function spawnLevel(){let count=5;for(let i=0;i<count;i++){enemies.push({x:Math.random()*320,y:-i*60,s:26,hp:1});} if(level%20==0)boss={x:100,y:-100,s:140,hp:40+level};}
function drawRobot(o,color){x.fillStyle=color;x.fillRect(o.x,o.y,o.s,o.s);x.fillStyle="#000";x.fillRect(o.x+6,o.y+8,6,6);x.fillRect(o.x+o.s-12,o.y+8,6,6);x.fillRect(o.x+o.s/2-3,o.y-6,6,6);}
function loop(t){
if(!run||paused){requestAnimationFrame(loop);return;}
if(t-lastFrame<frameDelay){requestAnimationFrame(loop);return}lastFrame=t;
x.clearRect(0,0,360,520);
drawRobot(p,hero.colors[hero.skin]);
p.x+=dir*sens;p.x=Math.max(0,Math.min(360-p.s,p.x));
bullets.forEach(b=>b.y-=10);bullets=bullets.filter(b=>b.y>-10);bullets.forEach(b=>x.fillRect(b.x,b.y,4,10));
enemies.forEach(e=>{e.y+=2;drawRobot(e,"#ff6b00");bullets.forEach(b=>{if(b.x>e.x&&b.x<e.x+e.s&&b.y>e.y){e.hp=0;b.y=-20;score+=10;}});if(e.x<p.x+p.s&&e.x+e.s>p.x&&e.y<p.y+p.s)gameOver();});enemies=enemies.filter(e=>e.hp>0&&e.y<540);
if(boss){boss.y+=1;drawRobot(boss,"#c100ff");bullets.forEach(b=>{if(b.x>boss.x&&b.x<boss.x+boss.s&&b.y>boss.y){boss.hp--;b.y=-20;}});if(boss.hp<=0)boss=null;}
timer45+=frameDelay/1000;
if(timer45>=45){run=false;trophies+=15;level++;save.trophies=trophies;save.level=level;saveData();updateTrophyDisplay();show("menu");return;}
document.getElementById("ui").innerText=`Режим: ${gameMode} | Уровень: ${level}/5000 | 🏆 ${trophies} | Осталось: ${Math.ceil(45-timer45)}с`;
requestAnimationFrame(loop);
}
function pauseGame(){paused=!paused;}
function exitGame(){run=false;paused=false;show('menu');updateTrophyDisplay();}
function gameOver(){run=false;save.trophies=trophies;save.level=level;saveData();playSound(150,.6);show("menu");updateTrophyDisplay();}
</script>
</body>
</html>
