!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>ALON MAX — Sheru Bhai</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#10152b;color:#fff;font-family:Arial,sans-serif;text-align:center}
header{padding:14px;background:#171f3e;font-weight:900;font-size:25px;letter-spacing:2px;color:#ffd65a}
#hud{display:flex;justify-content:space-around;padding:10px;font-weight:bold;background:#20294b}
canvas{display:block;width:min(100vw,520px);height:auto;margin:auto;background:#75c9ff;touch-action:manipulation}
.controls{max-width:520px;margin:auto;padding:12px;display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
button{border:0;border-radius:12px;padding:13px 8px;background:#ffca3a;color:#1a2040;font-weight:900;font-size:15px}
button.secondary{background:#35436e;color:white}.panel{max-width:520px;margin:8px auto;padding:12px;background:#20294b;border-radius:12px}
#message{min-height:24px;color:#ffe48b;font-weight:bold}.small{font-size:12px;color:#c5cce7}
</style></head>
<body>
<header>✈️ ALON MAX — SHERU BHAI</header>
<div id="hud"><span>🪙 Coins: <b id="coins">0</b></span><span>🏆 Best: <b id="best">0</b></span><span>💎 Diamonds: <b>0</b></span></div>
<canvas id="game" width="520" height="620"></canvas>
<div class="controls">
<button onclick="move(-1)">⬅️ LEFT</button><button onclick="start()">▶ PLAY</button><button onclick="move(1)">RIGHT ➡️</button>
<button class="secondary" onclick="showShop()">🎁 BUNDLES</button><button class="secondary" onclick="daily()">🎁 DAILY GIFT</button><button class="secondary" onclick="online()">🌐 ONLINE</button>
</div>
<div class="panel"><b>👑 पायलट: शेरू भाई</b><div class="small">जेट चलाओ, सिक्के इकट्ठा करो और बादलों से बचो।</div><div id="message">PLAY दबाकर गेम शुरू करो।</div><div id="shop"></div></div>
<script>
const c=document.getElementById('game'),x=c.getContext('2d');let lane=1,items=[],score=0,playing=false,frame=0,coins=+(localStorage.amCoins||0),best=+(localStorage.amBest||0),skin=localStorage.amSkin||'ROYAL';
const skins={ROYAL:'#ffcf45',FIRE:'#ff5733',ICE:'#7de4ff',NEON:'#d77bff',DESERT:'#c99b58',STAR:'#ffffff'};
function sync(){document.getElementById('coins').textContent=coins;document.getElementById('best').textContent=best}
function draw(){
 x.clearRect(0,0,520,620);
 let g=x.createLinearGradient(0,0,0,620);g.addColorStop(0,'#68c8ff');g.addColorStop(1,'#f5d8a0');x.fillStyle=g;x.fillRect(0,0,520,620);
 // grand palace
 x.fillStyle='#e8c77e';x.fillRect(95,220,330,150);x.fillStyle='#c89b51';x.fillRect(70,340,380,50);
 for(let i=0;i<5;i++){let xx=105+i*78;x.fillStyle='#f5dda0';x.fillRect(xx,250,45,85);x.fillStyle='#a66a38';x.beginPath();x.arc(xx+22,250,23,Math.PI,0);x.fill()}
 x.fillStyle='#d6ae62';x.fillRect(235,145,50,90);x.beginPath();x.arc(260,145,28,Math.PI,0);x.fill();
 x.fillStyle='#fff';x.font='bold 25px Arial';x.fillText('SHERU BHAI PALACE',120,420);
 // runway lanes
 x.strokeStyle='rgba(255,255,255,.6)';x.setLineDash([15,18]);x.lineWidth=3;x.beginPath();x.moveTo(173,450);x.lineTo(173,620);x.moveTo(347,450);x.lineTo(347,620);x.stroke();x.setLineDash([]);
 // objects
 items.forEach(o=>{x.font='34px Arial';x.fillText(o.type==='coin'?'🪙':'☁️',o.lane*174+70,o.y)});
 // jet
 let px=lane*174+70,py=520;x.save();x.translate(px,py);x.fillStyle=skins[skin]||'#ffcf45';x.beginPath();x.moveTo(0,-50);x.lineTo(20,18);x.lineTo(5,12);x.lineTo(0,28);x.lineTo(-5,12);x.lineTo(-20,18);x.closePath();x.fill();x.fillStyle='#27385e';x.fillRect(-6,-14,12,23);x.restore();
 if(!playing){x.fillStyle='rgba(10,15,35,.55)';x.fillRect(0,0,520,620);x.fillStyle='white';x.textAlign='center';x.font='bold 34px Arial';x.fillText('ALON MAX',260,260);x.font='bold 22px Arial';x.fillText('SHERU BHAI',260,300);x.font='17px Arial';x.fillText('PLAY दबाओ',260,340);x.textAlign='left'}
}
function move(d){lane=Math.max(0,Math.min(2,lane+d));draw()}
function start(){if(playing)return;playing=true;score=0;items=[];frame=0;document.getElementById('message').textContent='शेरू भाई का जेट उड़ रहा है!';loop()}
function loop(){if(!playing)return;frame++;if(frame%42===0)items.push({lane:Math.floor(Math.random()*3),y:-20,type:Math.random()<.65?'coin':'cloud'});
 items.forEach(o=>o.y+=5);items=items.filter(o=>{if(o.y>500&&o.y<565&&o.lane===lane){if(o.type==='coin'){coins++;localStorage.amCoins=coins;sync();return false}else{playing=false;document.getElementById('message').textContent='बादल से टक्कर! स्कोर: '+score+' — फिर PLAY दबाओ';return false}}return o.y<650});
 score++;if(score>best){best=score;localStorage.amBest=best}sync();draw();if(playing)requestAnimationFrame(loop)}
function showShop(){let s='<h3>🎁 शेरू भाई बंडल शॉप</h3>';Object.keys(skins).forEach(k=>{s+=`<button class="secondary" onclick="buy('${k}')">${k} — ${k===skin?'पहना हुआ':'100 Coins'}</button> `});document.getElementById('shop').innerHTML=s}
function buy(k){if(k===skin){document.getElementById('message').textContent='यह बंडल पहले से लगा है।';return}if(coins<100){document.getElementById('message').textContent='इस बंडल के लिए 100 Coins चाहिए।';return}coins-=100;skin=k;localStorage.amCoins=coins;localStorage.amSkin=skin;sync();draw();showShop();document.getElementById('message').textContent=k+' बंडल शेरू भाई ने पहन लिया!'}
function daily(){let day=new Date().toDateString();if(localStorage.amGift===day){document.getElementById('message').textContent='आज का गिफ्ट मिल चुका है।';return}localStorage.amGift=day;coins+=20;localStorage.amCoins=coins;sync();document.getElementById('message').textContent='शेरू भाई को 20 Coins मिले!'}
function online(){document.getElementById('message').textContent='ऑफलाइन गेम तैयार है। असली ऑनलाइन मल्टीप्लेयर के लिए सर्वर बनाना बाकी है।'}
sync();draw();showShop();
document.addEventListener('keydown',e=>{if(e.key==='ArrowLeft')move(-1);if(e.key==='ArrowRight')move(1);if(e.key===' ' )start()});
</script></body></html>
