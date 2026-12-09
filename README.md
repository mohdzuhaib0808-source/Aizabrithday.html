# Aizabrithday.html
<!DOCTYPE html>  <html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>For My Aizaaa 💗</title>  <link rel="preconnect" href="https://fonts.googleapis.com">  
<link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Poppins:wght@400;500;600;700;800&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">  <style>  
:root{  
  --pink:#ed78a7;  
  --dark:#a83d6b;  
  --light:#fff0f6;  
  --text:#78334f;  
  --white:#fffafd;  
}  
*{box-sizing:border-box;margin:0;padding:0}  
body{  
  min-height:100vh;  
  font-family:'Poppins',sans-serif;  
  color:var(--text);  
  background:  
    radial-gradient(circle at 10% 10%,#fff 0 2px,transparent 3px),  
    linear-gradient(135deg,#ffe4ef,#fff1f7,#ffd8e8);  
  background-size:35px 35px,cover;  
  overflow-x:hidden;  
}  
button{font-family:inherit;cursor:pointer}  
.page{  
  display:none;  
  min-height:100vh;  
  width:100%;  
  padding:35px 17px;  
  align-items:center;  
  justify-content:center;  
  flex-direction:column;  
  text-align:center;  
  animation:pageIn .65s ease both;  
}  
.page.active{display:flex}  
@keyframes pageIn{  
  from{opacity:0;transform:translateY(18px)}  
  to{opacity:1;transform:translateY(0)}  
}  
h1{  
  font-family:'Pacifico',cursive;  
  color:#e45d94;  
  font-size:clamp(2rem,8vw,3.2rem);  
  line-height:1.35;  
  margin-bottom:12px;  
}  
h2{  
  font-family:'Playfair Display',serif;  
  color:#c94d80;  
  margin-bottom:13px;  
}  
p{line-height:1.8}  
.card{  
  width:min(100%,450px);  
  background:#ffffffc9;  
  border:2px solid #fff;  
  border-radius:28px;  
  padding:25px 20px;  
  box-shadow:0 12px 35px #b74b7820;  
  backdrop-filter:blur(8px);  
}  
.subtitle{font-size:14px;color:#a65b7b;margin-bottom:18px}  
.btn{  
  border:0;  
  border-radius:30px;  
  padding:13px 23px;  
  margin:7px;  
  background:linear-gradient(135deg,#f18bb5,#df6096);  
  color:white;  
  font-size:14px;  
  font-weight:700;  
  box-shadow:0 6px 16px #df609644;  
  transition:.25s;  
}  
.btn:hover{transform:translateY(-3px) scale(1.03)}  
.btn:active{transform:scale(.96)}  
.btn.secondary{  
  background:#fff;  
  color:#ce5a8a;  
  border:1px solid #f3b5ce;  
}  
.cat{  
  font-size:85px;  
  margin:10px 0;  
  animation:catBounce 2s infinite;  
}  
@keyframes catBounce{  
  0%,100%{transform:translateY(0) rotate(0)}  
  50%{transform:translateY(-12px) rotate(3deg)}  
}  
.emoji-big{font-size:75px;margin:12px}  
.hidden{display:none!important}  
.tiny{font-size:12px;color:#ad7290}  
.heart{  
  position:fixed;  
  bottom:-30px;  
  z-index:0;  
  pointer-events:none;  
  animation:floatUp linear forwards;  
  opacity:.7;  
}  
@keyframes floatUp{  
  to{transform:translateY(-110vh) rotate(30deg);opacity:0}  
}  
.page>*{position:relative;z-index:1}  
  
/* ROSOGULLA */  
.sweet{  
  display:inline-flex;  
  align-items:center;  
  justify-content:center;  
  font-size:95px;  
  cursor:pointer;  
  filter:drop-shadow(0 8px 8px #c77a9744);  
  animation:sweetBounce 1.5s infinite;  
}  
@keyframes sweetBounce{  
  50%{transform:translateY(-10px) rotate(5deg)}  
}  
.reveal{  
  background:#fff6fa;  
  border:1px dashed #e78caf;  
  padding:16px;  
  border-radius:18px;  
  margin:15px 0;  
  animation:pageIn .5s ease;  
}  
  
/* QUIZ */  
.quiz-card{text-align:left}  
.quiz-top{  
  display:flex;  
  justify-content:space-between;  
  font-size:12px;  
  font-weight:700;  
  color:#b55b80;  
  margin-bottom:10px;  
}  
.progress{  
  height:9px;  
  background:#f8d5e3;  
  border-radius:20px;  
  overflow:hidden;  
  margin-bottom:22px;  
}  
.progress-fill{  
  height:100%;  
  width:0;  
  background:linear-gradient(90deg,#f4a0c1,#dc5790);  
  border-radius:20px;  
  transition:width .4s ease;  
}  
#questionText{  
  font-size:18px;  
  font-weight:700;  
  color:#a63f6c;  
  margin-bottom:18px;  
  animation:questionIn .35s ease;  
}  
@keyframes questionIn{  
  from{opacity:0;transform:translateX(15px)}  
  to{opacity:1;transform:translateX(0)}  
}  
.option{  
  display:block;  
  width:100%;  
  text-align:left;  
  padding:13px 15px;  
  margin:9px 0;  
  border:1.5px solid #f1c0d3;  
  border-radius:15px;  
  background:#fff8fb;  
  color:#89435f;  
  font-size:14px;  
  transition:.2s;  
  animation:optionIn .35s ease both;  
}  
.option:nth-child(2){animation-delay:.04s}  
.option:nth-child(3){animation-delay:.08s}  
.option:nth-child(4){animation-delay:.12s}  
.option:nth-child(5){animation-delay:.16s}  
@keyframes optionIn{  
  from{opacity:0;transform:translateY(9px)}  
  to{opacity:1;transform:translateY(0)}  
}  
.option.selected{  
  background:#ffe0ed;  
  border-color:#e76d9f;  
  transform:scale(1.02);  
}  
.option:disabled{cursor:default}  
.quiz-result{  
  max-height:55vh;  
  overflow:auto;  
  text-align:left;  
  margin:15px 0;  
}  
.answer-row{  
  background:#fff4f8;  
  border:1px solid #f3cada;  
  border-radius:14px;  
  padding:11px;  
  margin:9px 0;  
  font-size:13px;  
}  
.score{  
  font-family:'Pacifico',cursive;  
  color:#df5c94;  
  font-size:38px;  
  animation:scorePop .7s ease;  
}  
@keyframes scorePop{  
  0%{transform:scale(.3);opacity:0}  
  70%{transform:scale(1.2)}  
  100%{transform:scale(1);opacity:1}  
}  
  
/* CALCULATOR */  
.calc-display{  
  width:100%;  
  padding:17px;  
  border:0;  
  border-radius:16px;  
  background:#fff1f7;  
  color:#a33f6b;  
  font-size:25px;  
  text-align:right;  
  margin-bottom:13px;  
  outline:none;  
}  
.calc-grid{  
  display:grid;  
  grid-template-columns:repeat(4,1fr);  
  gap:9px;  
}  
.calc-key{  
  border:0;  
  border-radius:15px;  
  padding:16px 5px;  
  background:#ffe1ed;  
  color:#a74670;  
  font-weight:700;  
  font-size:17px;  
}  
.calc-key.operator{background:#f6b6ce}  
.calc-key.equal{background:#df6597;color:white}  
.calc-key:active{transform:scale(.94)}  
.calc-note{font-size:12px;margin-top:12px;color:#a65b7b}  
  
/* LETTER */  
.letter{  
  text-align:left;  
  line-height:2;  
  font-size:14px;  
  white-space:pre-line;  
  color:#79405a;  
  max-height:60vh;  
  overflow:auto;  
  padding:18px;  
  border-radius:18px;  
  background:#fff8fb;  
  border:1px solid #f4c7d9;  
}  
.letter-title{  
  font-family:'Pacifico',cursive;  
  text-align:center;  
  color:#df6397;  
  font-size:24px;  
  margin-bottom:12px;  
}  
  
/* GALLERY */  
.gallery-page{width:min(100%,950px)}  
.gallery-heading{margin-bottom:5px}  
.gallery-sub{font-size:13px;margin-bottom:23px;color:#a65b7b}  
.gallery{  
  display:grid;  
  grid-template-columns:repeat(2,minmax(0,1fr));  
  gap:17px;  
  width:100%;  
}  
.photo-card{  
  position:relative;  
  background:#fff;  
  padding:9px 9px 27px;  
  border-radius:7px;  
  box-shadow:0 7px 18px #a94c7130;  
  border:1px solid #f8d5e2;  
  transform:rotate(var(--tilt));  
  transition:transform .35s,box-shadow .35s;  
  animation:photoIn .7s ease both;  
  cursor:pointer;  
}  
.photo-card:hover{  
  transform:rotate(0deg) translateY(-7px) scale(1.035);  
  box-shadow:0 13px 25px #a94c7140;  
  z-index:3;  
}  
@keyframes photoIn{  
  from{opacity:0;transform:translateY(25px) rotate(var(--tilt))}  
  to{opacity:1;transform:rotate(var(--tilt))}  
}  
.photo-card img{  
  display:block;  
  width:100%;  
  aspect-ratio:4/5;  
  object-fit:cover;  
  border-radius:4px;  
  background:#ffe6ef;  
}  
.photo-caption{  
  font-family:'Pacifico',cursive;  
  font-size:13px;  
  color:#cf6190;  
  padding-top:9px;  
}  
.sticker{  
  position:absolute;  
  z-index:2;  
  font-size:23px;  
  filter:drop-shadow(0 2px 2px #b65b7b22);  
  animation:stickerFloat 2.5s ease-in-out infinite;  
}  
.sticker.top{top:-13px;right:-8px}  
.sticker.bottom{bottom:8px;left:-10px}  
.sticker.side{top:45%;left:-12px;font-size:19px}  
@keyframes stickerFloat{  
  50%{transform:translateY(-5px) rotate(10deg)}  
}  
.tape{  
  position:absolute;  
  top:-8px;  
  left:35%;  
  width:50px;  
  height:17px;  
  background:#f7b9d0a8;  
  transform:rotate(-8deg);  
  z-index:3;  
}  
.gallery-footer{margin-top:25px}  
  
/* PHOTO VIEWER */  
.viewer{  
  display:none;  
  position:fixed;  
  inset:0;  
  z-index:99;  
  background:#381b2bdc;  
  align-items:center;  
  justify-content:center;  
  padding:20px;  
}  
.viewer.show{display:flex}  
.viewer-inner{  
  position:relative;  
  background:white;  
  border-radius:18px;  
  padding:12px 12px 24px;  
  width:min(90vw,480px);  
  animation:pageIn .3s ease;  
}  
.viewer-inner img{  
  width:100%;  
  max-height:72vh;  
  object-fit:contain;  
  display:block;  
  border-radius:10px;  
  background:#ffeaf2;  
}  
.viewer-caption{  
  font-family:'Pacifico',cursive;  
  color:#d65c91;  
  padding-top:12px;  
}  
.close-viewer{  
  position:absolute;  
  top:-15px;  
  right:-12px;  
  width:38px;height:38px;  
  border:0;border-radius:50%;  
  background:#e76d9e;color:white;  
  font-size:20px;  
}  
.viewer-nav{  
  display:flex;  
  justify-content:space-between;  
  margin-top:8px;  
}  
.viewer-nav button{padding:9px 16px}  
  
/* FINAL */  
.final-heart{  
  font-size:85px;  
  animation:heartBeat 1.2s infinite;  
}  
@keyframes heartBeat{  
  0%,100%{transform:scale(1)}  
  50%{transform:scale(1.17)}  
}  
.final-message{  
  font-family:'Pacifico',cursive;  
  font-size:clamp(25px,7vw,42px);  
  color:#e45d94;  
  margin:15px 0;  
}  
@media(min-width:650px){  
  .gallery{grid-template-columns:repeat(3,minmax(0,1fr));gap:22px}  
}  
@media(min-width:900px){  
  .gallery{grid-template-columns:repeat(4,minmax(0,1fr))}  
}  
@media(max-width:360px){  
  .gallery{gap:12px}  
  .photo-card{padding:7px 7px 22px}  
  .photo-caption{font-size:11px}  
}  
</style>  </head>  <body>  <!-- PAGE 1: WELCOME -->  <section class="page active" id="page1">  
  <div class="card">  
    <div class="cat">🐱🎀</div>  
    <h1>Hiii Aizaaa!</h1>  
    <p class="subtitle">I have a little surprise for youuu 💗</p>  
    <h2>Do you love me? 🥺</h2>  
    <button class="btn" onclick="goTo(2)">YES 💗</button>  
    <button class="btn secondary" onclick="goTo(2)">YESSSS 🎀</button>  
    <p class="tiny">Hehe, I knew it! 😭💕</p>  
  </div>  
</section>  <!-- PAGE 2: ROSOGULLA -->  <section class="page" id="page2">  
  <div class="card">  
    <h1>A sweet surprise!</h1>  
    <p class="subtitle">For my sweetest girl 🍬</p>  
    <div class="sweet" onclick="openSweet()">🍡</div>  
    <h2>Tap the rosogulla!</h2>  
    <div id="sweetMessage" class="reveal hidden">  
      <h2>Surpriseeee! 💗</h2>  
      <p>You are sweeter than every sweet in this world. 😭🎀</p>  
      <p>Happy Birthday, my Aizaaa! 🧿</p>  
    </div>  
    <button class="btn" onclick="goTo(3)">Next surprise →</button>  
  </div>  
</section>  <!-- PAGE 3: QUIZ -->  <section class="page" id="page3">  
  <div class="card quiz-card">  
    <h1>Little Quiz 🎀</h1>  
    <p class="subtitle">Let's see your answers, Aizaaa! 👀</p>  <div id="quizArea">  
  <div class="quiz-top">  
    <span id="questionNumber">QUESTION 1/5</span>  
    <span>💗 AIZAAA QUIZ</span>  
  </div>  
  <div class="progress"><div class="progress-fill" id="progressFill"></div></div>  
  <div id="questionText">Question</div>  
  <div id="optionsArea"></div>  
  <button class="btn" id="nextQuestion" onclick="nextQuestion()" disabled>Next →</button>  
</div>  

<div id="quizResult" class="hidden">  
  <h2>Quiz Completed! 🎉</h2>  
  <div class="score" id="scoreText">5/5 💗</div>  
  <p class="subtitle">All answers are correct because this is your quiz! 😭</p>  
  <div class="quiz-result" id="answerSummary"></div>  
  <button class="btn" onclick="goTo(4)">Next surprise →</button>  
</div>

  </div>  
</section>  <!-- PAGE 4: LOVE CALCULATOR -->  <section class="page" id="page4">  
  <div class="card">  
    <h1>Love Calculator 💗</h1>  
    <p class="subtitle">Let's calculate our love!</p>  
    <input class="calc-display" id="calcDisplay" value="0" readonly>  
    <div class="calc-grid">  
      <button class="calc-key" onclick="calcInput('7')">7</button>  
      <button class="calc-key" onclick="calcInput('8')">8</button>  
      <button class="calc-key" onclick="calcInput('9')">9</button>  
      <button class="calc-key operator" onclick="calcInput('/')">÷</button>  
      <button class="calc-key" onclick="calcInput('4')">4</button>  
      <button class="calc-key" onclick="calcInput('5')">5</button>  
      <button class="calc-key" onclick="calcInput('6')">6</button>  
      <button class="calc-key operator" onclick="calcInput('*')">×</button>  
      <button class="calc-key" onclick="calcInput('1')">1</button>  
      <button class="calc-key" onclick="calcInput('2')">2</button>  
      <button class="calc-key" onclick="calcInput('3')">3</button>  
      <button class="calc-key operator" onclick="calcInput('-')">−</button>  
      <button class="calc-key" onclick="calcInput('0')">0</button>  
      <button class="calc-key" onclick="calcInput('.')">.</button>  
      <button class="calc-key" onclick="calcClear()">C</button>  
      <button class="calc-key operator" onclick="calcInput('+')">+</button>  
      <button class="calc-key equal" style="grid-column:span 4" onclick="calcEqual()">=</button>  
    </div>  
    <p class="calc-note">Some calculations have only one answer: ∞ 💗</p>  
    <button class="btn" onclick="unlockLove()">∞ UNLOCK OUR LOVE 💍</button>  
    <div id="loveUnlocked" class="reveal hidden">  
      <h2>1000000% LOVE! 💗</h2>  
      <p>Our love is beyond calculation. ♾️</p>  
    </div>  
    <button class="btn secondary" onclick="goTo(5)">Continue →</button>  
  </div>  
</section>  <!-- PAGE 5: LOVE LETTER -->  <section class="page" id="page5">  
  <div class="card">  
    <div class="letter-title">A little letter for you 💌</div>  
    <div class="letter">Happy Birthdayyy bebbiii 👀💕🎀  Haaa toh aaj apka birthday haiii!! Aaj aap ek saal aur bade ho gaye ho, damn grullll 😭💗 Areyyy woh sab chhoro, pehle aap mujhe ye batao ki bade hoke mujhse shaadi karogiii naaa?? 👀💍😭

Arey birthday hai aapka, toh happy birthdayyy meri jaan!! 🥹💕 Aise hi haste raho, khush raho aur har saal aur bade hote jao... bas mera bawarchi banke rehnaaa 😭🤌🏻💗

Meri zindagi ho aap, aur haan chhote-mote jhagde hone se rishte thodi khatam ho jaate hain. Hamara rishta koi itni aasani se khatam hone wala nahi haiii. Janmo-janmo ka rishta hai humara, samjhi?? 🫵🏻🥹❤️

Aur bhoolna mat humne kya promise kiya tha... ki hum kabhi alag nahi honge. Toh aaj phir yaad dila deta hoon apko ki aap meri ho aur meri hi rahogiii!! 😭💕

Bas hamesha mere saath aise hi rehna, mujhe pareshan karte rehna aur apni cute si harkaton se mera dimag kharab karte rehna. 😭🎀

Once again, happiest birthdayyy januuuu!! I hope apka ye saal bohot saari khushiyan lekar aaye. Love youuu so muchhh, bebbiii!! 🥹💗🧿</div>
<button class="btn" onclick="goTo(6)">Our memories →</button>

  </div>  
</section>  <!-- PAGE 6: PHOTO GALLERY -->  <section class="page" id="page6">  
  <div class="gallery-page">  
    <h1 class="gallery-heading">Our Little Memories 📸</h1>  
    <p class="gallery-sub">17 little pieces of happiness, just for you 💗🎀</p>  <div class="gallery" id="gallery"></div>  

<div class="gallery-footer">  
  <p>Every picture has a little piece of my heart. 🥹</p>  
  <button class="btn" onclick="goTo(7)">One last surprise →</button>  
</div>

  </div>  
</section>  <!-- PAGE 7: FINAL -->  <section class="page" id="page7">  
  <div class="card">  
    <div class="final-heart">💗</div>  
    <div class="final-message">I LOVE YOU AIZAAA!</div>  
    <h2>Happy Birthday, my girl! 🎂</h2>  
    <p>Stay happy, keep smiling and never stop being you. 🧿</p>  
    <p style="margin-top:15px">Forever sending you hugs, kisses and lots of love. 🎀</p>  
    <div style="font-size:38px;margin:18px">💐🧸💌</div>  
    <p class="tiny">Made with lots of love, just for you.</p>  
    <button class="btn" onclick="goTo(1)">Replay our surprise ↻</button>  
  </div>  
</section>  <!-- FULLSCREEN PHOTO VIEWER -->  <div class="viewer" id="viewer" onclick="closeViewer(event)">  
  <div class="viewer-inner" onclick="event.stopPropagation()">  
    <button class="close-viewer" onclick="closeViewer()">×</button>  
    <img id="viewerImage" src="" alt="Our memory">  
    <div class="viewer-caption" id="viewerCaption"></div>  
    <div class="viewer-nav">  
      <button class="btn secondary" onclick="changePhoto(-1)">← Previous</button>  
      <button class="btn" onclick="changePhoto(1)">Next →</button>  
    </div>  
  </div>  
</div>  <script>  
/* PAGE NAVIGATION */  
function goTo(number){  
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));  
  document.getElementById('page'+number).classList.add('active');  
  window.scrollTo({top:0,behavior:'smooth'});  
  if(number===3) startQuiz();  
}  
  
/* FLOATING HEARTS */  
const heartSymbols=['💗','💕','💖','🎀','✨','🌸'];  
function createHeart(){  
  const heart=document.createElement('div');  
  heart.className='heart';  
  heart.textContent=heartSymbols[Math.floor(Math.random()*heartSymbols.length)];  
  heart.style.left=Math.random()*100+'vw';  
  heart.style.fontSize=(13+Math.random()*18)+'px';  
  heart.style.animationDuration=(5+Math.random()*5)+'s';  
  document.body.appendChild(heart);  
  setTimeout(()=>heart.remove(),10000);  
}  
setInterval(createHeart,650);  
  
/* ROSOGULLA */  
function openSweet(){  
  document.getElementById('sweetMessage').classList.remove('hidden');  
}  
  
/* QUIZ */  
const questions=[  
  {  
    q:"1. Aiza kiski biwi hai? 💍",  
    options:["Zuhaib","Zubi"]  
  },  
  {  
    q:"2. Aiza kisse shaadi karegi? 👀",  
    options:["Zuhaib","Zubi"]  
  },  
  {  
    q:"3. Aiza kisse pyar karti hai? 💗",  
    options:["Apne dosto se","Apne pati se","Apni family se","Kisi se nhi"]  
  },  
  {  
    q:"4. Aap kiski jannu ho? 🎀",  
    options:["Zuhaib","Zubi"]  
  },  
  {  
    q:"5. Aapko ye surprise kaisa laga ji? 🥹",  
    options:["Bahut bahut acha","Thik hi tha"]  
  }  
];  
  
let currentQuestion=0;  
let selectedAnswers=[];  
let quizStarted=false;  
  
function startQuiz(){  
  if(quizStarted) return;  
  quizStarted=true;  
  currentQuestion=0;  
  selectedAnswers=[];  
  document.getElementById('quizArea').classList.remove('hidden');  
  document.getElementById('quizResult').classList.add('hidden');  
  renderQuestion();  
}  
  
function renderQuestion(){  
  const q=questions[currentQuestion];  
  document.getElementById('questionNumber').textContent=  
    'QUESTION '+(currentQuestion+1)+'/5';  
  document.getElementById('progressFill').style.width=  
    ((currentQuestion)/questions.length*100)+'%';  
  
  const questionText=document.getElementById('questionText');  
  questionText.style.animation='none';  
  void questionText.offsetWidth;  
  questionText.style.animation='questionIn .35s ease';  
  questionText.textContent=q.q;  
  
  const optionsArea=document.getElementById('optionsArea');  
  optionsArea.innerHTML='';  
  q.options.forEach((option,index)=>{  
    const btn=document.createElement('button');  
    btn.className='option';  
    btn.textContent=String.fromCharCode(65+index)+'. '+option;  
    btn.onclick=()=>selectAnswer(index,btn);  
    optionsArea.appendChild(btn);  
  });  
  
  const next=document.getElementById('nextQuestion');  
  next.disabled=true;  
  next.textContent=currentQuestion===4?'See my result 💗':'Next →';  
}  
  
function selectAnswer(index,button){  
  selectedAnswers[currentQuestion]=index;  
  document.querySelectorAll('.option').forEach(option=>{  
    option.classList.remove('selected');  
    option.disabled=true;  
  });  
  button.classList.add('selected');  
  document.getElementById('nextQuestion').disabled=false;  
}  
  
function nextQuestion(){  
  if(selectedAnswers[currentQuestion]===undefined)return;  
  if(currentQuestion<questions.length-1){  
    currentQuestion++;  
    renderQuestion();  
  }else{  
    showQuizResult();  
  }  
}  
  
function showQuizResult(){  
  document.getElementById('progressFill').style.width='100%';  
  document.getElementById('quizArea').classList.add('hidden');  
  document.getElementById('quizResult').classList.remove('hidden');  
  document.getElementById('scoreText').textContent='5/5 💗';  
  
  const summary=document.getElementById('answerSummary');  
  summary.innerHTML='';  
  
  questions.forEach((q,index)=>{  
    const chosen=q.options[selectedAnswers[index]];  
    const row=document.createElement('div');  
    row.className='answer-row';  
    row.innerHTML=  
      '<strong>Q'+(index+1)+'. '+escapeHTML(q.q)+'</strong><br>'+  
      '<span>💗 Your answer: '+escapeHTML(chosen)+'</span>';  
    summary.appendChild(row);  
  });  
  
  for(let i=0;i<12;i++){  
    setTimeout(createHeart,i*100);  
  }  
}  
  
function escapeHTML(text){  
  return text.replace(/[&<>"']/g,char=>({  
    '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#039;'  
  })[char]);  
}  
  
/* CALCULATOR - SAFE BASIC OPERATIONS */  
let calcValue='0';  
let calcStored=null;  
let calcOperator=null;  
let calcFresh=false;  
  
function updateDisplay(){  
  document.getElementById('calcDisplay').value=calcValue;  
}  
function calcInput(value){  
  if('0123456789.'.includes(value)){  
    if(calcFresh){calcValue='0';calcFresh=false;}  
    if(value==='.' && calcValue.includes('.'))return;  
    calcValue=calcValue==='0' && value!=='.'?value:calcValue+value;  
  }else{  
    calcStored=Number(calcValue);  
    calcOperator=value;  
    calcFresh=true;  
  }  
  updateDisplay();  
}  
function calcEqual(){  
  if(calcStored===null || !calcOperator)return;  
  const second=Number(calcValue);  
  let result=0;  
  if(calcOperator==='+')result=calcStored+second;  
  if(calcOperator==='-')result=calcStored-second;  
  if(calcOperator==='*')result=calcStored*second;  
  if(calcOperator==='/')result=second===0?'Error':calcStored/second;  
  calcValue=String(result);  
  calcStored=null;  
  calcOperator=null;  
  calcFresh=true;  
  updateDisplay();  
}  
function calcClear(){  
  calcValue='0';  
  calcStored=null;  
  calcOperator=null;  
  calcFresh=false;  
  updateDisplay();  
}  
function unlockLove(){  
  document.getElementById('loveUnlocked').classList.remove('hidden');  
}  
  
/* GALLERY: 17 PHOTOS */  
const gallery=document.getElementById('gallery');  
const captions=[  
  'My favourite memory 💗','Cutest moment 🎀','Little happiness 🌸',  
  'Forever special 🧸','Sweet memories 💕','My sunshine ☀️',  
  'A little magic ✨','Pretty moments 💐','Always smiling 💗',  
  'My favourite girl 🎀','Made with love 💌','Precious memory 🦋',  
  'One of a kind 🌷','A special day 💞','My happy place 🧸',  
  'Endless memories 💖','Just us forever ♾️'  
];  
const stickers=['🎀','💗','🦋','🌸','✨','💌','🧸','💕','🌷'];  
  
for(let i=1;i<=17;i++){  
  const card=document.createElement('div');  
  card.className='photo-card';  
  card.style.setProperty('--tilt',((i%2===0)?2.2:-2.2)+'deg');  
  card.style.animationDelay=(i*.035)+'s';  
  
  const tape=document.createElement('div');  
  tape.className='tape';  
  
  const image=document.createElement('img');  
  image.src='photo'+i+'.jpg';  
  image.alt='Memory '+i;  
  image.loading='lazy';  
  image.onerror=()=>{  
    image.style.opacity='.35';  
    image.alt='Add photo'+i+'.jpg to your folder';  
  };  
  
  const caption=document.createElement('div');  
  caption.className='photo-caption';  
  caption.textContent=captions[i-1];  
  
  const sticker1=document.createElement('span');  
  sticker1.className='sticker top';  
  sticker1.textContent=stickers[(i-1)%stickers.length];  
  
  const sticker2=document.createElement('span');  
  sticker2.className='sticker bottom';  
  sticker2.textContent=i%2===0?'✨':'💕';  
  
  card.append(tape,sticker1,image,sticker2,caption);  
  card.addEventListener('click',()=>openViewer(i));  
  gallery.appendChild(card);  
}  
  
/* PHOTO VIEWER */  
let activePhoto=1;  
function openViewer(number){  
  activePhoto=number;  
  updateViewer();  
  document.getElementById('viewer').classList.add('show');  
}  
function updateViewer(){  
  document.getElementById('viewerImage').src='photo'+activePhoto+'.jpg';  
  document.getElementById('viewerCaption').textContent=  
    captions[activePhoto-1]+'  ('+activePhoto+'/17)';  
}  
function changePhoto(direction){  
  activePhoto+=direction;  
  if(activePhoto>17)activePhoto=1;  
  if(activePhoto<1)activePhoto=17;  
  updateViewer();  
}  
function closeViewer(event){  
  if(event && event.target!==document.getElementById('viewer'))return;  
  document.getElementById('viewer').classList.remove('show');  
}  
document.addEventListener('keydown',event=>{  
  const viewer=document.getElementById('viewer');  
  if(!viewer.classList.contains('show'))return;  
  if(event.key==='Escape')closeViewer();  
  if(event.key==='ArrowRight')changePhoto(1);  
  if(event.key==='ArrowLeft')changePhoto(-1);  
});  
</script>  </body>  
</html>  
