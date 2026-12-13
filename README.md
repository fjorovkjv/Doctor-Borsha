# Doctor-Borsha
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#ffe8f1">
<title>A Little Smile for Borsha</title>
<style>
:root{--pink:#f6a9c8;--deep:#bd5686;--blue:#b9dff5;--ink:#554253;--cream:#fffafc}
*{box-sizing:border-box}
body{margin:0;font-family: "Trebuchet MS",system-ui,sans-serif;color:var(--ink);background:linear-gradient(145deg,#fff0f6,#eef8ff 55%,#fff7fb);overflow-x:hidden}
button{font:inherit;cursor:pointer;border:0}
.wrap{width:min(920px,92%);margin:auto}
.hero{min-height:92vh;display:grid;place-items:center;text-align:center;padding:55px 15px;position:relative}
.hero-card,.card{background:#ffffffd9;border:1px solid #fff;border-radius:28px;box-shadow:0 14px 45px #bd56861c;padding:clamp(22px,5vw,42px)}
.hero-card{max-width:720px}
.kicker{letter-spacing:2px;text-transform:uppercase;color:var(--deep);font-size:.76rem;font-weight:800}
h1{font-size:clamp(2.2rem,8vw,4.6rem);line-height:1.06;margin:14px 0;color:#bd5686}
h2{color:#bd5686;font-size:clamp(1.5rem,5vw,2.2rem);margin:0 0 14px}
p{line-height:1.8}
.sub{font-size:1.08rem;max-width:560px;margin:0 auto 22px}
.btn{background:linear-gradient(120deg,#ef9fc1,#a9d8f2);color:#563d50;padding:13px 22px;border-radius:999px;font-weight:800;box-shadow:0 7px 18px #bd568626;transition:.2s}
.btn:hover{transform:translateY(-2px)}
.btn.secondary{background:#fff0f6;border:1px solid #f6c5d9}
section{padding:34px 0}
.center{text-align:center}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:15px}
.mini{background:#fff;border-radius:22px;padding:20px;border:1px solid #fbe2ec;box-shadow:0 8px 25px #bd568610}
.emoji{font-size:2.2rem}
.mini h3{color:#b95783;margin:8px 0}
.quote{font-size:1.12rem;background:#fff0f6;border-left:5px solid #ef9fc1;border-radius:16px;padding:18px;text-align:left}
.letter{background:linear-gradient(135deg,#fff7fb,#f0f9ff)}
.letter p{font-size:1.02rem}
.pill{display:inline-block;background:#fce5ef;color:#a34873;padding:7px 12px;border-radius:99px;font-size:.82rem;font-weight:700;margin:4px}
.timer{font-size:3rem;font-weight:900;color:#b95783;margin:12px}
.progress{height:10px;background:#f7e1eb;border-radius:20px;overflow:hidden;margin:15px 0}
.bar{height:100%;width:0;background:linear-gradient(90deg,#ee9fc0,#9dcff0);transition:width .3s}
input{width:100%;padding:13px;border:1px solid #f0c9da;border-radius:13px;font:inherit;margin:8px 0}
footer{text-align:center;padding:35px 12px;color:#9a6c83}
.heart{position:fixed;bottom:-30px;pointer-events:none;animation:float 7s linear forwards;z-index:0;opacity:.7}
@keyframes float{to{transform:translateY(-110vh) rotate(25deg);opacity:0}}
.sparkle{font-size:1.5rem}
.hidden{display:none}
#surprise{background:#fff0f6;border-radius:24px;padding:24px;margin-top:18px}
.small{font-size:.88rem;color:#886d7e}
@media(max-width:520px){.hero{min-height:86vh}.hero-card,.card{border-radius:22px}.btn{width:100%;margin:4px 0}}
</style>
</head>
<body>
<div class="hero">
  <div class="hero-card">
    <div class="sparkle">🌷 🩺 🧸 🌷</div>
    <div class="kicker">a tiny reminder, just for you</div>
    <h1>Hey, Future<br>Dr. Borsha! 💗</h1>
    <p class="sub">Before you open another book, take a tiny break, breathe, and remember how wonderful you are.</p>
    <button class="btn" onclick="document.getElementById('letter').scrollIntoView({behavior:'smooth'})">Open your little surprise 💌</button>
    <p class="small">Made with lots of care, just to make you smile.</p>
  </div>
</div>

<main class="wrap">
<section class="center">
  <h2>A few things you should never forget 🌸</h2>
  <p>You are more than one difficult chapter or one tough study day.</p>
  <div class="grid">
    <div class="mini"><div class="emoji">🧠</div><h3>So talented</h3><p>Your curiosity and ability to learn are beautiful. Give yourself time to understand.</p></div>
    <div class="mini"><div class="emoji">🌻</div><h3>Hardworking</h3><p>You keep showing up for your dream, even when the day feels difficult. That matters.</p></div>
    <div class="mini"><div class="emoji">🦋</div><h3>So precious</h3><p>Your kindness, your smile and the person you are matter far beyond any exam.</p></div>
    <div class="mini"><div class="emoji">💪</div><h3>Stronger than you think</h3><p>You do not need to be perfect. Just take the next small step.</p></div>
  </div>
</section>

<section id="letter">
  <div class="card letter">
    <div class="center"><div class="emoji">💌</div><h2>A little letter for you</h2></div>
    <p>Hey Borsha,</p>
    <p>I know studying for medical admission can feel overwhelming. Sometimes you read a page and nothing seems to stay in your mind. Sometimes the syllabus looks endless, and it feels like everyone else is moving faster.</p>
    <p>But please don't be harsh on yourself. Forgetting something doesn't mean you are not intelligent. It means you are learning. Take a breath, revise a little, and try again. Small steps count too.</p>
    <p>You are thoughtful, capable, hardworking and full of potential. I admire the effort you put into your dream. I am proud of you—not only for what you may achieve, but for the courage it takes to keep trying.</p>
    <p>You deserve rest, kindness and a little happiness along the way. Drink some water, relax your shoulders, and give yourself permission to begin again.</p>
    <p><strong>One chapter at a time, one day at a time. I'm cheering for you, future doctor. ❤️</strong></p>
    <p class="center">Now please give me one tiny smile? 🥹🌷</p>
  </div>
</section>

<section class="center">
  <h2>Your gentle study reset 📚</h2>
  <p>No pressure to finish everything at once. Pick one small target.</p>
  <div class="card">
    <div class="grid">
      <div class="mini"><div class="emoji">🎯</div><h3>Choose one task</h3><p>One topic, a few pages, or 10 MCQs. Make it manageable.</p></div>
      <div class="mini"><div class="emoji">🧠</div><h3>Recall, don't just reread</h3><p>Close the book and explain the idea in your own words.</p></div>
      <div class="mini"><div class="emoji">🔁</div><h3>Review later</h3><p>Revisit tricky points after a break and again tomorrow.</p></div>
    </div>
    <div style="max-width:520px;margin:24px auto 0">
      <input id="task" placeholder="My small target (e.g. revise cell division)">
      <div class="timer" id="timer">25:00</div>
      <div class="progress"><div class="bar" id="bar"></div></div>
      <button class="btn" id="start" onclick="toggleTimer()">Start 25-minute focus</button>
      <button class="btn secondary" onclick="resetTimer()">Reset</button>
      <p class="small" id="timerNote">After one focus session, take a 5-minute break. Adjust the time if you need to.</p>
    </div>
  </div>
</section>

<section class="center">
  <h2>Little reminders for a big dream ✨</h2>
  <div class="quote" id="quote">“You don't have to do it all today. Just do the next kind, useful thing.”</div>
  <button class="btn secondary" style="margin-top:14px" onclick="newQuote()">Give me another reminder 💗</button>
</section>

<section class="center">
  <div class="card">
    <div class="emoji">🎁</div>
    <h2>One last little surprise</h2>
    <p>Whenever the day feels too heavy, tap here.</p>
    <button class="btn" onclick="document.getElementById('surprise').classList.toggle('hidden')">Open my surprise 💝</button>
    <div id="surprise" class="hidden">
      <div class="emoji">🧸💗🌷</div>
      <h2>You are doing better than you think!</h2>
      <p>Your worth is never measured by a test score or how many pages you finish. Rest when you need to, ask for help when you're stuck, and keep believing in the little progress you make.</p>
      <p><strong>And please don't forget to smile, Borsha. Your smile is precious. ❤️</strong></p>
    </div>
  </div>
</section>
</main>
<footer>Made with love, patience & a little bit of pink 🌸<br><span class="small">A gentle reminder: progress, not perfection.</span></footer>
<script>
let seconds=25*60, interval=null, running=false;
function paint(){let m=String(Math.floor(seconds/60)).padStart(2,'0'),s=String(seconds%60).padStart(2,'0');document.getElementById('timer').textContent=m+':'+s;document.getElementById('bar').style.width=((1500-seconds)/1500*100)+'%'}
function toggleTimer(){const b=document.getElementById('start');if(running){clearInterval(interval);running=false;b.textContent='Continue focus';return}running=true;b.textContent='Pause';interval=setInterval(()=>{if(seconds>0){seconds--;paint()}else{clearInterval(interval);running=false;b.textContent='Start another session';document.getElementById('timerNote').textContent='Lovely effort! Take a gentle 5-minute break. 🌷';alert('Focus session complete! You did it. Take a 5-minute break. 💗')}},1000)}
function resetTimer(){clearInterval(interval);running=false;seconds=25*60;paint();document.getElementById('start').textContent='Start 25-minute focus';document.getElementById('timerNote').textContent='After one focus session, take a 5-minute break. Adjust the time if you need to.'}
const quotes=['“You don’t have to do it all today. Just do the next kind, useful thing.”','“Forgetting is part of learning. Revising is how it becomes familiar.”','“A slow day is not a failed day. You still showed up.”','“Your dream deserves patience, and so do you.”','“Small consistent steps can take you a long way.”'];
function newQuote(){document.getElementById('quote').textContent=quotes[Math.floor(Math.random()*quotes.length)]}
setInterval(()=>{const h=document.createElement('div');h.className='heart';h.textContent=['💗','🌸','✨','💕'][Math.floor(Math.random()*4)];h.style.left=Math.random()*100+'vw';h.style.fontSize=(16+Math.random()*18)+'px';document.body.appendChild(h);setTimeout(()=>h.remove(),7000)},1100);
paint();
</script>
</body>
</html>
