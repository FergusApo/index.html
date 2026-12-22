<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Merry Christmas, Jasmin ♡</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Great+Vibes&family=Playfair+Display:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --pink:#ff9bd2;
  --gold:#f0c96a;
  --red:#ff6b6b;
  --green:#7ecf9a;
  --white:#fff5ff;
}
body{
  min-height:100vh;color:var(--white);
  font-family:'DM Sans',sans-serif;overflow-x:hidden;
  background:#0a0f1a;
}
#stars{position:fixed;inset:0;z-index:-3}
.aurora{
  position:fixed;inset:-30%;z-index:-2;pointer-events:none;
  background:
    radial-gradient(ellipse at 25% 40%,#c94a4a33,transparent 35%),
    radial-gradient(ellipse at 75% 55%,#4a9c6b33,transparent 35%),
    radial-gradient(ellipse at 50% 80%,#c9a84a33,transparent 40%);
  filter:blur(55px);animation:aurora 12s ease-in-out infinite alternate;
}
@keyframes aurora{to{transform:translate(5%,-4%) scale(1.12)}}
.noise{
  position:fixed;inset:0;z-index:-1;opacity:.035;pointer-events:none;
  background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.5'/%3E%3C/svg%3E");
}
.topbar{
  position:fixed;top:18px;left:18px;right:18px;z-index:20;
  display:flex;justify-content:space-between;align-items:center;
}
.small-btn{
  border:1px solid #ffffff2b;background:#ffffff0d;color:white;
  padding:10px 15px;border-radius:30px;cursor:pointer;
  backdrop-filter:blur(12px);font-family:inherit;
  transition:.3s;
}
.small-btn:hover{background:#ffffff20;transform:translateY(-2px)}
.music.on{border-color:#f0c96a77;color:#f0c96a}
.page{
  min-height:100vh;width:100%;padding:100px 22px 60px;
  display:none;align-items:center;justify-content:center;
  text-align:center;animation:appear .8s ease both;
}
.page.active{display:flex}
@keyframes appear{
  from{opacity:0;transform:translateY(18px)}
  to{opacity:1;transform:translateY(0)}
}
.content{width:min(760px,100%);margin:auto}
.eyebrow{
  color:#f0c96a;text-transform:uppercase;letter-spacing:5px;
  font-size:11px;margin-bottom:24px;
}
h1{
  font-family:'Playfair Display',serif;
  font-size:clamp(42px,8vw,76px);
  line-height:1.12;font-weight:500;
  text-shadow:0 0 35px #f0c96a35;
}
.script{
  font-family:'Great Vibes',cursive;color:var(--gold);
  font-size:clamp(55px,10vw,95px);line-height:1.2;
}
.subtitle{
  color:#d3c8e8;font-size:15px;line-height:1.9;
  max-width:520px;margin:22px auto 30px;
}
.primary{
  position:relative;isolation:isolate;overflow:visible;
  padding:15px 28px;border-radius:40px;
  border:1px solid #f0c96a;
  color:white;
  background:linear-gradient(120deg,#8b3a3a,#2e6b4a);
  font-weight:700;letter-spacing:1.5px;font-size:11px;
  cursor:pointer;box-shadow:0 0 25px #c94a4a55;
  transition:transform .25s,box-shadow .25s;
}
.primary:hover{
  transform:translateY(-3px);
  box-shadow:0 0 35px #f0c96a99;
}
.primary::before{
  content:"";position:absolute;inset:-12px;
  border-radius:inherit;
  background:radial-gradient(ellipse,#f0c96a77,transparent 70%);
  z-index:-1;opacity:0;transition:.3s;
}
.primary:hover::before{opacity:1;inset:-20px}
.primary:active{transform:scale(.96)}
.primary.aura::after{
  content:"";position:absolute;inset:-5px;
  border:2px solid #f0c96a;border-radius:inherit;
  animation:ring .8s ease-out forwards;
}
@keyframes ring{
  to{transform:scale(1.7);opacity:0}
}
.heart{
  color:#ff6b6b;display:inline-block;
  animation:heartbeat 1.5s infinite;
}
@keyframes heartbeat{50%{transform:scale(1.25)}}
.glass{
  background:#ffffff09;border:1px solid #ffffff1b;
  border-radius:24px;padding:28px;
  backdrop-filter:blur(15px);
  box-shadow:0 15px 60px #00000025;
}
.capsule{
  width:150px;height:150px;border-radius:50%;
  margin:30px auto;display:grid;place-items:center;
  font-size:55px;
  background:radial-gradient(circle,#f0c96a44,#7ecf9a22);
  border:1px solid #f0c96a66;cursor:pointer;
  box-shadow:0 0 45px #f0c96a33;
  transition:.4s;animation:float 3s ease-in-out infinite;
}
.capsule:hover{
  transform:scale(1.08);
  box-shadow:0 0 65px #f0c96a77;
}
@keyframes float{50%{translate:0 -10px}}
.letter{
  text-align:left;line-height:2;color:#e8dff2;
  font-size:14px;
}
.letter p{margin-bottom:20px}
.letter-heading{
  font-family:'Great Vibes',cursive;color:#f0c96a;
  font-size:48px;text-align:center;margin-bottom:24px;
}
.letter-end{text-align:center;color:#f0c96a;font-size:20px}
.quote{
  font-family:'Playfair Display',serif;
  font-size:clamp(22px,4vw,32px);
  line-height:1.6;color:#fff0fa;min-height:125px;
  display:grid;place-items:center;
}
.quote-author{
  color:#c9a9ed;font-size:12px;
  letter-spacing:2px;margin-top:20px;
}
.quote-controls{
  display:flex;gap:12px;justify-content:center;margin-top:25px;
}
.quote-controls button{
  background:#ffffff10;border:1px solid #ffffff30;
  color:white;border-radius:50%;width:43px;height:43px;
  cursor:pointer;font-size:18px;
}
.final-heart{font-size:65px;margin:25px;animation:heartbeat 1.5s infinite}
.footer-note{font-size:11px;color:#9989b4;margin-top:35px;letter-spacing:1px}
.memory-text{display:none;margin-top:25px;animation:appear .7s ease}
.memory-text.show{display:block}
.confetti{
  position:fixed;pointer-events:none;z-index:50;
  animation:burst 1.2s ease-out forwards;
}
@keyframes burst{
  from{transform:translate(0,0) scale(1);opacity:1}
  to{transform:translate(var(--x),var(--y)) scale(.2);opacity:0}
}
@media(max-width:600px){
  .page{padding:90px 18px 40px}
  .glass{padding:22px}
  .letter{font-size:13px;line-height:1.9}
  .eyebrow{letter-spacing:3px}
}
</style>
</head>

<body>
<canvas id="stars"></canvas>
<div class="aurora"></div>
<div class="noise"></div>

<div class="topbar">
  <button class="small-btn" id="backBtn"
  onclick="goBack()" style="visibility:hidden">← Back</button>
  <button class="small-btn music" id="musicBtn"
  onclick="toggleMusic()">♫ Music: Off</button>
</div>

<!-- Optional real song (uncomment + add pangako.mp3 if you own it legally)
<audio id="bgMusic" loop>
  <source src="pangako.mp3" type="audio/mpeg">
</audio>
-->

<!-- INTRO -->
<section class="page active" id="intro">
  <div class="content">
    <div class="eyebrow">A little Christmas magic</div>
    <h1>Somewhere under<br>the Christmas lights...</h1>
    <p class="subtitle">There's someone who deserves all the warmth and joy this season can bring.</p>
    <button class="primary" onclick="nextPage('reveal',this)">DISCOVER WHO ♡</button>
  </div>
</section>

<!-- REVEAL -->
<section class="page" id="reveal">
  <div class="content">
    <div class="eyebrow">A little secret...</div>
    <div class="script">It's you, Jasmin.</div>
    <h1 style="font-size:clamp(35px,7vw,60px)">YES, YOU.</h1>
    <p class="subtitle">Out of everyone in this universe, this Christmas is especially for you.</p>
    <button class="primary" onclick="nextPage('christmas',this)">WAIT, THERE'S MORE </button>
  </div>
</section>

<!-- CHRISTMAS -->
<section class="page" id="christmas">
  <div class="content">
    <div class="eyebrow">This season is all about you</div>
    <div class="script">Merry Christmas</div>
    <h1>Jasmin! <span class="heart">♡</span></h1>
    <p class="subtitle">A little corner of the universe wrapped just for you this Christmas.</p>
    <button class="primary" onclick="nextPage('capsule',this)">OPEN YOUR LITTLE SURPRISE ♡</button>
  </div>
</section>

<!-- MEMORY CAPSULE -->
<section class="page" id="capsule">
  <div class="content">
    <div class="eyebrow">A little something to remember</div>
    <h1 style="font-size:clamp(35px,7vw,55px)">A Christmas Capsule</h1>
    <p class="subtitle">There's a little message waiting inside. Go ahead, open it.</p>
    <div class="capsule" onclick="openCapsule(this)">🎁</div>
    <div class="glass memory-text" id="memoryText">
      <p style="font-family:'Playfair Display';font-size:21px;color:#f0c96a">
        A little reminder for Jasmin...
      </p>
      <p class="subtitle" style="margin-bottom:0">
        You make ordinary days feel special. This Christmas, may you feel how much light you already carry.
      </p>
    </div>
    <button class="primary" style="margin-top:25px"
    onclick="nextPage('letter',this)">READ YOUR LETTER ♡</button>
  </div>
</section>

<!-- PERSONAL LETTER -->
<section class="page" id="letter">
  <div class="content">
    <div class="eyebrow">A message from the heart</div>
    <div class="glass">
      <div class="letter-heading">Dear Jasmin,</div>
      <div class="letter">
        <p>Merry Christmas. Jasmin I know this is too much but I hope this letter will give you clarification on what I'm feeling.</p>
        <p>You deserve all the love, the care and princess treatment I wish you can feel after this christmas break.</p>
        <p>I know I made a mistake from the past but I hope you know I'm trying my best to show you na those mistakes are not permanent and this time it will never going to happen again</p>
        <p>Wherever you are tonight, I hope you feel warm, safe, and deeply loved by me HWHAHAHA char but I hope your doing well and we will watch secret wars together next time.</p>
        <p class="letter-end">Merry Christmas, Jasmin ♡</p>
      </div>
    </div>
    <button class="primary" style="margin-top:25px"
    onclick="nextPage('quotes',this)">ONE LAST THING ♡</button>
  </div>
</section>

<!-- QUOTES -->
<section class="page" id="quotes">
  <div class="content">
    <div class="eyebrow">Little Christmas reminders</div>
    <h1 style="font-size:clamp(35px,7vw,55px)">Keep these close.</h1>
    <div class="glass" style="margin-top:30px">
      <div class="quote" id="quoteText"></div>
      <div class="quote-author" id="quoteAuthor"></div>
      <div class="quote-controls">
        <button onclick="changeQuote(-1)">←</button>
        <button onclick="changeQuote(1)">→</button>
      </div>
    </div>
    <p class="subtitle">A few words to make this Christmas a little more special.</p>
    <button class="primary" onclick="nextPage('final',this)">FINISH THE SURPRISE </button>
  </div>
</section>

<!-- FINAL -->
<section class="page" id="final">
  <div class="content">
    <div class="eyebrow">And that's not the end...</div>
    <div class="final-heart">🎄</div>
    <div class="script">Keep Shining, Jasmin.</div>
    <p class="subtitle">
      May this Christmas and the year ahead bring you happiness, beautiful memories,
      new opportunities, and countless reasons to smile.
    </p>
    <h1 style="font-size:clamp(25px,5vw,38px)">Merry Christmas! ♡</h1>
    <p class="footer-note">MADE WITH LOVE ♡</p>
    <button class="primary" style="margin-top:30px"
    onclick="replay(this)">EXPERIENCE IT AGAIN ↻</button>
  </div>
</section>

<script>
/* STARRY SKY */
const canvas=document.getElementById('stars');
const ctx=canvas.getContext('2d');
let stars=[];

function resize(){
  canvas.width=innerWidth*devicePixelRatio;
  canvas.height=innerHeight*devicePixelRatio;
  ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);
  stars=Array.from({length:150},()=>({
    x:Math.random()*innerWidth,
    y:Math.random()*innerHeight,
    r:Math.random()*1.5+.3,
    a:Math.random(),
    speed:Math.random()*.012+.003
  }));
}
function drawStars(){
  ctx.clearRect(0,0,innerWidth,innerHeight);
  stars.forEach(s=>{
    s.a+=s.speed;
    let alpha=.3+Math.abs(Math.sin(s.a))*.7;
    ctx.beginPath();
    ctx.arc(s.x,s.y,s.r,0,Math.PI*2);
    ctx.fillStyle=`rgba(255,240,220,${alpha})`;
    ctx.fill();
  });
  requestAnimationFrame(drawStars);
}
addEventListener('resize',resize);
resize();
drawStars();

/* PAGE NAVIGATION */
let historyPages=['intro'];

function showPage(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  document.getElementById('backBtn').style.visibility=
    historyPages.length>1?'visible':'hidden';
  window.scrollTo({top:0,behavior:'smooth'});
}
function nextPage(id,button){
  aura(button);
  historyPages.push(id);
  setTimeout(()=>showPage(id),180);
}
function goBack(){
  if(historyPages.length>1){
    historyPages.pop();
    showPage(historyPages[historyPages.length-1]);
  }
}
function replay(button){
  aura(button);
  historyPages=['intro'];
  document.getElementById('memoryText').classList.remove('show');
  document.querySelector('.capsule').textContent='🎁';
  quoteIndex=0;
  renderQuote();
  setTimeout(()=>showPage('intro'),180);
}

/* AURA EFFECT */
function aura(button){
  button.classList.remove('aura');
  void button.offsetWidth;
  button.classList.add('aura');
  setTimeout(()=>button.classList.remove('aura'),900);
  burst(button);
}
function burst(el){
  const r=el.getBoundingClientRect();
  for(let i=0;i<18;i++){
    const p=document.createElement('div');
    p.className='confetti';
    p.textContent=['✦','♡','🎄','·'][Math.floor(Math.random()*4)];
    p.style.left=(r.left+r.width/2)+'px';
    p.style.top=(r.top+r.height/2)+'px';
    p.style.color=['#f0c96a','#ff6b6b','#7ecf9a','#ffffff'][i%4];
    p.style.fontSize=(12+Math.random()*16)+'px';
    p.style.setProperty('--x',(Math.random()*260-130)+'px');
    p.style.setProperty('--y',(Math.random()*-220-30)+'px');
    document.body.appendChild(p);
    setTimeout(()=>p.remove(),1300);
  }
}

/* MEMORY CAPSULE */
function openCapsule(el){
  el.textContent='✨';
  el.style.transform='scale(1.15) rotate(8deg)';
  document.getElementById('memoryText').classList.add('show');
  burst(el);
}

/* ROTATING QUOTES */
const quotes=[
  ["You deserve all the warmth and joy this Christmas can bring.","A LITTLE REMINDER"],
  ["May your heart feel as light as falling snow.","PEACE TO YOU"],
  ["The best gifts are the people who make ordinary days brighter.","YOU ARE A GIFT"],
  ["Rest, smile, and let this season hold you gently.","BE KIND TO YOURSELF"],
  ["There is still so much beauty waiting for you.","LOOK FORWARD"],
  ["You make the world softer just by being in it.","THANK YOU FOR BEING YOU"],
  ["May every light this Christmas remind you how special you are.","SHINE ON"],
  ["Merry Christmas, Jasmin. You are deeply loved.","WITH LOVE"]
];
let quoteIndex=0;

function renderQuote(){
  document.getElementById('quoteText').textContent=
    '“'+quotes[quoteIndex][0]+'”';
  document.getElementById('quoteAuthor').textContent=
    quotes[quoteIndex][1];
}
function changeQuote(dir){
  quoteIndex=(quoteIndex+dir+quotes.length)%quotes.length;
  renderQuote();
}
renderQuote();

/* MUSIC - Soft Christmas melody (synthesized)
   To use real "Pangako" instead:
   1. Uncomment the <audio> tag above
   2. Replace the toggleMusic function with the commented version at the bottom
*/
let audioCtx=null;
let musicPlaying=false;
let musicTimer=null;
const musicBtn=document.getElementById('musicBtn');

function note(freq,start,duration,volume=.12,type='sine'){
  const osc=audioCtx.createOscillator();
  const gain=audioCtx.createGain();
  osc.type=type;
  osc.frequency.value=freq;
  gain.gain.setValueAtTime(.0001,start);
  gain.gain.exponentialRampToValueAtTime(volume,start+.025);
  gain.gain.exponentialRampToValueAtTime(.0001,start+duration);
  osc.connect(gain);
  gain.connect(audioCtx.destination);
  osc.start(start);
  osc.stop(start+duration+.05);
}

function playChristmas(){
  if(!audioCtx)return;
  const now=audioCtx.currentTime;
  // Soft Christmas-ish melody (Jingle Bells-inspired, gentle)
  const melody=[
    [392,.4],[392,.4],[392,.8],
    [392,.4],[392,.4],[392,.8],
    [392,.4],[494,.4],[330,.4],[370,.4],[392,1.2],
    [440,.4],[440,.4],[440,.4],[440,.4],
    [440,.4],[392,.4],[392,.4],[392,.3],[392,.3],
    [494,.4],[494,.4],[440,.4],[370,.4],[330,1.2]
  ];
  let t=now+.15;
  melody.forEach(([f,d],i)=>{
    note(f,t,d*.85,.09,'sine');
    note(f/2,t,d*.8,.03,'triangle');
    t+=d*.82;
  });
}

function toggleMusic(){
  if(!musicPlaying){
    if(!audioCtx){
      audioCtx=new(window.AudioContext||window.webkitAudioContext)();
    }
    audioCtx.resume();
    playChristmas();
    musicTimer=setInterval(playChristmas,12000);
    musicPlaying=true;
    musicBtn.textContent='♫ Music: On';
    musicBtn.classList.add('on');
  }else{
    clearInterval(musicTimer);
    if(audioCtx)audioCtx.suspend();
    musicPlaying=false;
    musicBtn.textContent='♫ Music: Off';
    musicBtn.classList.remove('on');
  }
}

/* ===== OPTIONAL: Real song version =====
function toggleMusic(){
  const audio = document.getElementById('bgMusic');
  if(!musicPlaying){
    audio.play();
    musicPlaying=true;
    musicBtn.textContent='♫ Music: On';
    musicBtn.classList.add('on');
  }else{
    audio.pause();
    musicPlaying=false;
    musicBtn.textContent='♫ Music: Off';
    musicBtn.classList.remove('on');
  }
}
*/
</script>
</body>
</html>
