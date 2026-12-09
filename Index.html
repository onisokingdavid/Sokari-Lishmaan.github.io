
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101a32">
<title>Grammar Academy 3D V2</title>

<script type="importmap">
{
 "imports":{
  "three":"https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
  "three/addons/":"https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
 }
}
</script>

<style>
:root{
 --bg:#101a32;--panel:#192b49;--panel2:#243b60;
 --blue:#55baff;--green:#55dda0;--gold:#ffd16a;
 --white:#f4f7ff;--muted:#b6c5dc;--red:#ff7777;
}
*{box-sizing:border-box}
body{
 margin:0;background:var(--bg);color:var(--white);
 font-family:Arial,sans-serif;
}
button,select,input{font:inherit}
button{
 border:0;border-radius:10px;padding:12px 15px;
 min-height:44px;background:var(--blue);
 color:#10213d;font-weight:bold;cursor:pointer;
}
button.secondary{background:#405777;color:white}
button.green{background:var(--green)}
button.gold{background:var(--gold)}
button.red{background:#9c4551;color:white}
button:disabled{opacity:.45;cursor:not-allowed}
header{
 display:flex;justify-content:space-between;align-items:center;
 flex-wrap:wrap;gap:12px;padding:14px 18px;
 background:#091329;border-bottom:1px solid #304365;
}
.brand{font-size:19px;font-weight:bold}
.stats{display:flex;gap:8px;flex-wrap:wrap}
.stat{background:var(--panel);padding:9px 12px;border-radius:9px;font-size:13px}
.layout{display:grid;grid-template-columns:220px minmax(0,1fr);min-height:calc(100vh - 65px)}
nav{background:#142440;padding:12px;border-right:1px solid #304365}
nav button{
 display:block;width:100%;text-align:left;margin-bottom:8px;
 background:#243b5d;color:white;
}
nav button.active{background:var(--blue);color:#10213d}
main{padding:18px;min-width:0}
.page{display:none}
.page.active{display:block}
h1{font-size:26px;margin:5px 0 12px}
h2{font-size:20px}
h3{font-size:17px}
p{line-height:1.55;color:#d1deef}
small,.muted{color:var(--muted)}
.grid{
 display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
 gap:12px;margin:15px 0;
}
.card{
 padding:16px;border:1px solid #354d70;
 border-radius:14px;background:var(--panel);
}
.card button{margin-top:8px}
#stage{display:none;margin-bottom:18px}
#stage.visible{display:block}
.stage-head{
 display:flex;justify-content:space-between;
 flex-wrap:wrap;gap:10px;align-items:center;
}
#world{
 width:100%;height:350px;display:block;
 background:#192f50;border-radius:14px;
 border:1px solid #48658c;touch-action:none;
}
.controls{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}
.lesson{
 padding:14px;background:#213b60;
 border-radius:12px;margin:12px 0;
}
label{display:inline-block;margin:8px 0 5px}
select,input{
 background:#10223f;color:white;
 border:1px solid #536b8e;border-radius:9px;
 padding:11px;min-height:44px;max-width:100%;
}
.progress{height:11px;background:#344968;border-radius:20px;overflow:hidden}
.progress div{height:100%;background:var(--green);width:0;transition:width .2s}
.question{padding:17px;background:#20385b;border-radius:13px;margin:14px 0}
.answers{display:grid;gap:9px;margin-top:14px}
.answers button{text-align:left;background:#3a5477;color:white}
.answers button.correct{background:#167c55}
.answers button.wrong{background:#a33e4c}
.feedback{display:none;padding:12px;background:#344b6c;border-radius:10px;margin-top:12px}
.word{display:inline-block;background:#36567b;padding:8px 11px;border-radius:8px;margin:4px}
.tag{display:inline-block;padding:5px 9px;background:#315477;border-radius:8px;margin:3px}
#toast{
 position:fixed;bottom:18px;left:50%;transform:translateX(-50%);
 background:#203d5e;color:white;padding:13px 18px;
 border-radius:12px;display:none;z-index:10;
 max-width:90%;text-align:center;
}
footer{text-align:center;color:var(--muted);padding:20px}
@media(max-width:700px){
 .layout{grid-template-columns:1fr}
 nav{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:7px}
 nav button{margin:0;padding:10px 5px;font-size:12px}
 main{padding:12px}
 #world{height:290px}
 h1{font-size:22px}
}
</style>
</head>

<body>
<header>
 <div class="brand">🎓 Grammar Academy 3D</div>
 <div class="stats">
  <div class="stat">⭐ XP <b id="xp">0</b></div>
  <div class="stat">🏆 Stars <b id="stars">0</b></div>
  <div class="stat">📚 Rank <b id="rank">1</b></div>
 </div>
</header>

<div class="layout">
<nav>
 <button class="active" data-page="home">🏠 Home</button>
 <button data-page="adverbs">🏃 Adverb Lab</button>
 <button data-page="prepositions">📦 Preposition Lab</button>
 <button data-page="conjunctions">🔗 Conjunction Lab</button>
 <button data-page="workshop">✍️ Sentence Workshop</button>
 <button data-page="missions">🎯 Missions</button>
 <button data-page="quiz">🧠 Quiz Centre</button>
 <button data-page="progress">🏆 Dashboard</button>
</nav>

<main>

<!-- SHARED 3D STAGE -->
<div id="stage">
 <div class="stage-head">
  <h2 id="stageTitle">3D Learning Laboratory</h2>
  <small>Drag to rotate · Scroll or pinch to zoom</small>
 </div>
 <canvas id="world"></canvas>
 <div class="controls" id="labControls"></div>
 <div class="lesson" id="sceneInfo">Select an activity to begin.</div>
</div>

<section class="page active" id="home">
 <h1>Welcome to Grammar Academy!</h1>
 <p>Learn adverbs, prepositions and conjunctions through interactive lessons, 3D activities and grammar challenges.</p>

 <div class="grid">
  <div class="card">
   <h3>🏃 Adverb Laboratory</h3>
   <p>Explore manner, time, place, frequency, degree and certainty.</p>
   <button onclick="showPage('adverbs')">Enter lab</button>
  </div>
  <div class="card">
   <h3>📦 Preposition Laboratory</h3>
   <p>Move objects and understand their positions and relationships.</p>
   <button onclick="showPage('prepositions')">Enter lab</button>
  </div>
  <div class="card">
   <h3>🔗 Conjunction Laboratory</h3>
   <p>Connect words, phrases and clauses to create sentences.</p>
   <button onclick="showPage('conjunctions')">Enter lab</button>
  </div>
  <div class="card">
   <h3>🧠 Quiz Centre</h3>
   <p>Five levels, 100 questions and instant explanations.</p>
   <button onclick="showPage('quiz')">Take quiz</button>
  </div>
 </div>

 <div class="card">
  <h2>Academy progress</h2>
  <div class="progress"><div id="homeBar"></div></div>
  <p id="homeText">Start your first lesson.</p>
 </div>
</section>

<section class="page" id="adverbs">
 <h1>🏃 Adverb Laboratory</h1>
 <div class="lesson">
  <h2>What is an adverb?</h2>
  An adverb gives more information about a verb, adjective, another adverb or sometimes a whole sentence.
  <p>Example: The boy runs <b>quickly</b>.</p>
  Quickly describes how the boy runs.
 </div>
 <div class="grid">
  <div class="card"><h3>Manner</h3><p>How? Slowly, carefully, happily, neatly.</p></div>
  <div class="card"><h3>Time</h3><p>When? Yesterday, today, tomorrow, now.</p></div>
  <div class="card"><h3>Place</h3><p>Where? Here, there, outside, upstairs.</p></div>
  <div class="card"><h3>Frequency</h3><p>How often? Always, usually, sometimes, rarely, never.</p></div>
  <div class="card"><h3>Degree</h3><p>How much? Very, extremely, quite, almost.</p></div>
  <div class="card"><h3>Certainty</h3><p>Probably, certainly, definitely.</p></div>
  <div class="card"><h3>Reason/result</h3><p>Therefore, consequently, hence.</p></div>
 </div>
 <div class="lesson">
  <h3>Identify the adverb</h3>
  <p>The girl writes neatly.</p>
  <button onclick="adverbCheck('neatly')">Neatly</button>
  <button class="secondary" onclick="adverbCheck('girl')">Girl</button>
  <button class="secondary" onclick="adverbCheck('writes')">Writes</button>
  <p id="adverbFeedback"></p>
 </div>
 <button class="green" onclick="completeLesson('adverbs')">Complete lesson · 20 XP</button>
 <button class="secondary" onclick="say('An adverb gives more information about a verb, adjective, another adverb or a whole sentence.')">🔊 Hear lesson</button>
</section>

<section class="page" id="prepositions">
 <h1>📦 Preposition Laboratory</h1>
 <div class="lesson">
  <h2>What is a preposition?</h2>
  A preposition shows the relationship between a noun or pronoun and another word.
  <p>Example: The ball is under the table.</p>
 </div>
 <div class="grid">
  <div class="card"><h3>Place</h3><p>In, on, under, beside, behind, between, above, below.</p></div>
  <div class="card"><h3>Time</h3><p>At 8 o'clock, on Monday, in December.</p></div>
  <div class="card"><h3>Movement</h3><p>Into, out of, across, through, towards, around.</p></div>
  <div class="card"><h3>Relationship</h3><p>With, without, among, opposite.</p></div>
 </div>
 <div class="lesson">
  <h3>Object placement challenge</h3>
  <p>Use the 3D controls above to move the ball. You can also drag the ball directly in the 3D scene.</p>
  <p id="placementAnswer">Choose a position.</p>
 </div>
 <button class="green" onclick="completeLesson('prepositions')">Complete lesson · 20 XP</button>
 <button class="secondary" onclick="say('A preposition shows a relationship between a noun or pronoun and another word.')">🔊 Hear lesson</button>
</section>

<section class="page" id="conjunctions">
 <h1>🔗 Conjunction Laboratory</h1>
 <div class="lesson">
  <h2>What is a conjunction?</h2>
  A conjunction connects words, phrases or clauses.
 </div>
 <div class="grid">
  <div class="card"><h3>Coordinating</h3><p>For, and, nor, but, or, yet, so.</p></div>
  <div class="card"><h3>Subordinating</h3><p>Because, although, since, unless, while, when, before, after, if.</p></div>
  <div class="card"><h3>Correlative</h3><p>Either...or, neither...nor, both...and, not only...but also.</p></div>
 </div>
 <div class="card">
  <h3>Sentence connection workshop</h3>
  <p>Idea A: I was hungry.</p>
  <p>Idea B: I ate food.</p>
  <label for="connector">Choose a conjunction</label><br>
  <select id="connector">
   <option>because</option><option>so</option><option>and</option>
   <option>but</option><option>although</option><option>yet</option>
  </select>
  <button onclick="connectSentences()">Connect ideas</button>
  <div class="lesson" id="connectionResult">Your sentence appears here.</div>
 </div>
 <button class="green" onclick="completeLesson('conjunctions')">Complete lesson · 20 XP</button>
 <button class="secondary" onclick="say('A conjunction connects words, phrases and clauses.')">🔊 Hear lesson</button>
</section>

<section class="page" id="workshop">
 <h1>✍️ Sentence Construction Workshop</h1>
 <div class="card">
  <label for="subject">Subject</label><br>
  <select id="subject">
   <option>The boy</option><option>The girl</option>
   <option>The teacher</option><option>The dog</option>
   <option>My friend</option>
  </select><br>
  <label for="verb">Verb</label><br>
  <select id="verb">
   <option>runs</option><option>walks</option><option>studies</option>
   <option>plays</option><option>reads</option>
  </select><br>
  <label for="adverbWord">Adverb</label><br>
  <select id="adverbWord">
   <option>quickly</option><option>carefully</option>
   <option>happily</option><option>slowly</option>
  </select><br>
  <label for="prepWord">Prepositional phrase</label><br>
  <select id="prepWord">
   <option>in the classroom</option><option>under the tree</option>
   <option>at school</option><option>beside the house</option>
  </select><br><br>
  <button onclick="buildSentence()">Build sentence</button>
  <div class="lesson" id="sentenceResult">Your sentence appears here.</div>
 </div>
 <button class="green" onclick="completeLesson('workshop')">Complete workshop · 20 XP</button>
</section>

<section class="page" id="missions">
 <h1>🎯 Grammar Missions</h1>
 <p>Complete the practical activities to earn rewards.</p>
 <div class="grid" id="missionList"></div>
</section>

<section class="page" id="quiz">
 <h1>🧠 Grammar Quiz Centre</h1>
 <p>Each level contains 20 questions. Pass with at least 70% to unlock the next level.</p>
 <div class="controls" id="levelButtons"></div>
 <div class="card" id="quizArea">
  <h2>Choose a quiz level</h2>
  <p>Test your grammar knowledge!</p>
 </div>
</section>

<section class="page" id="progress">
 <h1>🏆 Learning Dashboard</h1>
 <div class="grid">
  <div class="card"><h3>XP earned</h3><h2 id="dashXP">0</h2></div>
  <div class="card"><h3>Stars</h3><h2 id="dashStars">0</h2></div>
  <div class="card"><h3>Lessons</h3><h2 id="dashLessons">0</h2></div>
  <div class="card"><h3>Quiz attempts</h3><h2 id="dashAttempts">0</h2></div>
  <div class="card"><h3>Completed missions</h3><h2 id="dashMissions">0</h2></div>
  <div class="card"><h3>Highest unlocked level</h3><h2 id="dashUnlocked">1</h2></div>
 </div>
 <div class="card">
  <h2>Achievements</h2>
  <div id="badges"></div>
 </div>
 <div class="card">
  <h2>Quiz history</h2>
  <div id="history"></div>
 </div>
 <div class="card">
  <h2>Save data</h2>
  <button onclick="exportProgress()">Export progress</button>
  <button class="secondary" onclick="document.getElementById('importFile').click()">Import progress</button>
  <input type="file" id="importFile" accept=".json,application/json" hidden>
  <br><br>
  <button class="red" onclick="resetProgress()">Reset all progress</button>
 </div>
</section>

</main>
</div>

<div id="toast"></div>
<footer>3D English Grammar Academy · Version 2.0</footer>

<script type="module">
import * as THREE from "three";
import {OrbitControls} from "three/addons/controls/OrbitControls.js";

/* =========================
   SAVE SYSTEM
========================= */
const KEY="grammarAcademyV2";
const defaultData=()=>({
 xp:0,stars:0,lessons:[],missions:[],
 attempts:0,unlocked:1,records:[],
 bestScores:{}
});
function loadData(){
 try{
  const d=JSON.parse(localStorage.getItem(KEY)||"null");
  return d?{...defaultData(),...d}:defaultData();
 }catch(e){return defaultData()}
}
let data=loadData();

function save(){
 try{localStorage.setItem(KEY,JSON.stringify(data))}
 catch(e){toast("Could not save progress on this device.")}
 updateUI();
}
function award(xp,stars=0){
 data.xp+=xp;
 data.stars+=stars;
 save();
}
function toast(message){
 const t=document.getElementById("toast");
 t.textContent=message;t.style.display="block";
 clearTimeout(toast.timer);
 toast.timer=setTimeout(()=>t.style.display="none",2600);
}
function updateUI(){
 $("xp").textContent=data.xp;
 $("stars").textContent=data.stars;
 $("rank").textContent=1+Math.floor(data.xp/200);
 $("dashXP").textContent=data.xp;
 $("dashStars").textContent=data.stars;
 $("dashLessons").textContent=data.lessons.length;
 $("dashAttempts").textContent=data.attempts;
 $("dashMissions").textContent=data.missions.length;
 $("dashUnlocked").textContent=data.unlocked;
 $("homeBar").style.width=Math.min(100,data.lessons.length/4*100)+"%";
 $("homeText").textContent=data.lessons.length+" of 4 activities completed.";
 const achievements=[
  [data.lessons.length>=1,"🌟 First lesson"],
  [data.lessons.length>=3,"📚 Grammar explorer"],
  [data.missions.length>=3,"🎯 Mission master"],
  [data.attempts>=1,"🧠 First quiz"],
  [data.xp>=200,"⭐ XP collector"],
  [data.unlocked>=5,"🏆 Advanced learner"]
 ];
 $("badges").innerHTML=achievements.map(([ok,name])=>
  `<span class="tag">${ok?"🏅":"🔒"} ${name}</span>`
 ).join("");
 $("history").innerHTML=data.records.slice(0,15).map(r=>
  `<p>Level ${r.level}: ${r.score}/20 · ${r.percent}%</p>`
 ).join("")||"No attempts yet.";
 renderLevels();
}
function $(id){return document.getElementById(id)}

/* =========================
   NAVIGATION
========================= */
let currentPage="home";
const labs=["adverbs","prepositions","conjunctions"];
window.showPage=function(id){
 currentPage=id;
 document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
 $(id).classList.add("active");
 document.querySelectorAll("nav button").forEach(b=>
  b.classList.toggle("active",b.dataset.page===id)
 );
 const isLab=labs.includes(id);
 $("stage").classList.toggle("visible",isLab);
 if(isLab){
  setLab(id);
  requestAnimationFrame(resize3D);
 }
};
document.querySelectorAll("nav button").forEach(b=>
 b.addEventListener("click",()=>showPage(b.dataset.page))
);

/* =========================
   AUDIO
========================= */
window.say=function(text){
 if(!("speechSynthesis" in window)){
  toast("Speech is not supported in this browser.");
  return;
 }
 speechSynthesis.cancel();
 const u=new SpeechSynthesisUtterance(text);
 u.rate=0.85;
 speechSynthesis.speak(u);
};
let audioContext=null;
function beep(freq=650){
 try{
  audioContext??=new AudioContext();
  const o=audioContext.createOscillator();
  const g=audioContext.createGain();
  o.frequency.value=freq;
  o.connect(g);g.connect(audioContext.destination);
  g.gain.setValueAtTime(.09,audioContext.currentTime);
  g.gain.exponentialRampToValueAtTime(.001,audioContext.currentTime+.18);
  o.start();o.stop(audioContext.currentTime+.18);
 }catch(e){}
}

/* =========================
   LESSONS
========================= */
window.completeLesson=function(id){
 if(data.lessons.includes(id)){
  toast("Lesson already completed. You can practise again!");
  return;
 }
 data.lessons.push(id);
 award(20,1);
 toast("Lesson complete! +20 XP and 1 star.");
};
window.adverbCheck=function(answer){
 const f=$("adverbFeedback");
 if(answer==="neatly"){
  f.textContent="Correct! Neatly describes how the girl writes.";
  f.style.color="#55dda0";beep(850);
 }else{
  f.textContent="Try again. Find the word that describes how she writes.";
  f.style.color="#ffb5a5";beep(250);
 }
};

/* =========================
   SENTENCE WORKSHOP
========================= */
window.buildSentence=function(){
 const sentence=$("subject").value+" "+$("verb").value+" "+
 $("adverbWord").value+" "+$("prepWord").value+".";
 $("sentenceResult").textContent=sentence;
 say(sentence);
};
window.connectSentences=function(){
 const word=$("connector").value;
 const examples={
  because:"I ate food because I was hungry.",
  so:"I was hungry, so I ate food.",
  and:"I was hungry and I ate food.",
  but:"I was hungry, but I waited.",
  although:"Although I was hungry, I waited.",
  yet:"I was hungry, yet I waited."
 };
 $("connectionResult").textContent=examples[word];
 say(examples[word]);
};

/* =========================
   3D WORLD
========================= */
let scene,camera,renderer,orbit,clock;
let ball,box,character,blocks,connectorMesh;
let ready=false,activeLab="adverbs",action="slowly";
let ballTarget=new THREE.Vector3(2,.4,0);
let dragging=false;
const raycaster=new THREE.Raycaster();
const pointer=new THREE.Vector2();
const dragPlane=new THREE.Plane(new THREE.Vector3(0,1,0),-.4);
const dragPoint=new THREE.Vector3();

function init3D(){
 if(ready)return;
 try{
  const canvas=$("world");
  scene=new THREE.Scene();
  scene.background=new THREE.Color(0x192f50);
  scene.fog=new THREE.Fog(0x192f50,15,35);
  camera=new THREE.PerspectiveCamera(45,1,.1,100);
  camera.position.set(5,5,8);

  renderer=new THREE.WebGLRenderer({canvas,antialias:true});
  renderer.setPixelRatio(Math.min(window.devicePixelRatio||1,1.5));
  renderer.shadowMap.enabled=true;
  renderer.shadowMap.type=THREE.PCFSoftShadowMap;
  orbit=new OrbitControls(camera,renderer.domElement);
  orbit.enableDamping=true;
  orbit.maxPolarAngle=Math.PI/2.05;
  orbit.minDistance=3;
  orbit.maxDistance=18;

  scene.add(new THREE.HemisphereLight(0xffffff,0x344b6c,2));
  const light=new THREE.DirectionalLight(0xffffff,2.5);
  light.position.set(5,9,6);
  light.castShadow=true;
  scene.add(light);

  const floor=new THREE.Mesh(
   new THREE.PlaneGeometry(30,30),
   new THREE.MeshStandardMaterial({color:0x3b5b75,roughness:.9})
  );
  floor.rotation.x=-Math.PI/2;
  floor.position.y=-.04;
  floor.receiveShadow=true;
  scene.add(floor);

  const grid=new THREE.GridHelper(20,20,0x86b4d3,0x607d99);
  grid.position.y=-.02;
  scene.add(grid);

  box=new THREE.Mesh(
   new THREE.BoxGeometry(1.3,1.3,1.3),
   new THREE.MeshStandardMaterial({color:0xe9aa52,roughness:.55})
  );
  box.position.set(0,.65,0);
  box.castShadow=true;
  scene.add(box);

  ball=new THREE.Mesh(
   new THREE.SphereGeometry(.4,32,24),
   new THREE.MeshStandardMaterial({color:0x43c8ff,roughness:.3,metalness:.1})
  );
  ball.position.copy(ballTarget);
  ball.castShadow=true;
  scene.add(ball);

  character=new THREE.Group();
  const body=new THREE.Mesh(
   new THREE.CapsuleGeometry(.3,.7,5,12),
   new THREE.MeshStandardMaterial({color:0x55dda0})
  );
  body.position.y=.72;
  const head=new THREE.Mesh(
   new THREE.SphereGeometry(.28,24,16),
   new THREE.MeshStandardMaterial({color:0xffd3aa})
  );
  head.position.y=1.42;
  character.add(body,head);
  character.position.x=-2;
  scene.add(character);

  blocks=new THREE.Group();
  const mat1=new THREE.MeshStandardMaterial({color:0x4ab9ff});
  const mat2=new THREE.MeshStandardMaterial({color:0xffbd59});
  const a=new THREE.Mesh(new THREE.BoxGeometry(1.5,.8,.8),mat1);
  const b=new THREE.Mesh(new THREE.BoxGeometry(1.5,.8,.8),mat2);
  a.position.x=-1.3;b.position.x=1.3;
  blocks.add(a,b);
  connectorMesh=new THREE.Mesh(
   new THREE.TorusGeometry(.4,.08,12,36),
   new THREE.MeshStandardMaterial({color:0x65e5a9})
  );
  connectorMesh.rotation.y=Math.PI/2;
  blocks.add(connectorMesh);
  scene.add(blocks);

  ready=true;
  canvas.addEventListener("pointerdown",pointerDown);
  canvas.addEventListener("pointermove",pointerMove);
  canvas.addEventListener("pointerup",pointerUp);
  canvas.addEventListener("pointercancel",pointerUp);
  resize3D();
  renderer.setAnimationLoop(render3D);
 }catch(e){
  $("sceneInfo").textContent="3D graphics are unavailable in this browser. Lessons and quizzes remain usable.";
 }
}
function resize3D(){
 if(!ready)return;
 const c=$("world");
 const w=c.clientWidth,h=c.clientHeight;
 if(!w||!h)return;
 renderer.setSize(w,h,false);
 camera.aspect=w/h;
 camera.updateProjectionMatrix();
}
function render3D(){
 if(!ready)return;
 const t=clockTime();
 if(activeLab==="adverbs"){
  let speed=action==="quickly"?3.2:action==="slowly"?.5:action==="carefully"?.8:1.7;
  character.position.x=-2+Math.sin(t*speed)*1.15;
  character.position.y=action==="happily"?Math.abs(Math.sin(t*speed*2))*.35:0;
  character.rotation.z=action==="carefully"?Math.sin(t*speed)*.08:0;
 }
 if(activeLab==="prepositions"){
  ball.position.lerp(ballTarget,.18);
  ball.rotation.y+=.012;
 }
 if(activeLab==="conjunctions"){
  blocks.rotation.y=Math.sin(t*.7)*.12;
  connectorMesh.rotation.x=t;
 }
 orbit.update();
 renderer.render(scene,camera);
}
function clockTime(){return performance.now()/1000}
function setLab(id){
 activeLab=id;
 init3D();
 if(!ready)return;
 character.visible=id==="adverbs";
 box.visible=id==="prepositions";
 ball.visible=id==="prepositions";
 blocks.visible=id==="conjunctions";
 if(id==="adverbs"){
  $("stageTitle").textContent="🏃 Adverb Animation Lab";
  $("labControls").innerHTML=`
   <button onclick="setAction('slowly')">Walk slowly</button>
   <button onclick="setAction('quickly')">Move quickly</button>
   <button onclick="setAction('carefully')">Move carefully</button>
   <button onclick="setAction('happily')">Dance happily</button>
   <button class="secondary" onclick="resetCharacter()">Reset</button>`;
  $("sceneInfo").textContent="Watch the character. Select an action and identify the adverb describing how the action happens.";
 }
 if(id==="prepositions"){
  $("stageTitle").textContent="📦 Preposition Object Lab";
  $("labControls").innerHTML=`
   <button onclick="placeBall('under')">Under</button>
   <button onclick="placeBall('on')">On</button>
   <button onclick="placeBall('inside')">Inside</button>
   <button onclick="placeBall('beside')">Beside</button>
   <button onclick="placeBall('behind')">Behind</button>
   <button onclick="placeBall('front')">In front</button>
   <button onclick="placeBall('above')">Above</button>
   <button onclick="placeBall('outside')">Outside</button>`;
  $("sceneInfo").textContent="Drag the blue ball in the scene or choose a position button. Observe the spatial relationship.";
 }
 if(id==="conjunctions"){
  $("stageTitle").textContent="🔗 Conjunction Sentence Lab";
  $("labControls").innerHTML=`
   <button onclick="setConnector('AND')">AND</button>
   <button onclick="setConnector('BUT')">BUT</button>
   <button onclick="setConnector('SO')">SO</button>
   <button onclick="setConnector('OR')">OR</button>
   <button onclick="setConnector('BECAUSE')">BECAUSE</button>
   <button onclick="setConnector('ALTHOUGH')">ALTHOUGH</button>`;
  $("sceneInfo").textContent="The two blocks represent separate ideas. Select a conjunction to connect them.";
 }
 orbit.reset();
 resize3D();
}
window.setAction=function(a){
 action=a;
 $("sceneInfo").textContent="The character is moving "+a+". This is an adverb of manner.";
 say("The character is moving "+a+".");
};
window.resetCharacter=function(){
 character.position.set(-2,0,0);action="slowly";
};
window.placeBall=function(where){
 const positions={
  under:[0,-.25,0],on:[0,1.55,0],inside:[0,.65,0],
  beside:[1.5,.4,0],behind:[0,.4,-1.7],
  front:[0,.4,1.7],above:[0,2.6,0],outside:[3,.4,0]
 };
 ballTarget.set(...positions[where]);
 const sentences={
  under:"The ball is under the box.",
  on:"The ball is on top of the box.",
  inside:"The ball is inside the box (illustrative placement).",
  beside:"The ball is beside the box.",
  behind:"The ball is behind the box.",
  front:"The ball is in front of the box.",
  above:"The ball is above the box.",
  outside:"The ball is outside the box."
 };
 $("sceneInfo").textContent=sentences[where];
 $("placementAnswer").textContent=sentences[where];
 say(sentences[where]);
};
window.setConnector=function(word){
 connectorMesh.material.color.set(0x65e5a9);
 $("sceneInfo").textContent="Two sentence blocks are now connected using "+word+".";
};
function pointerDown(e){
 if(activeLab!=="prepositions"||!ready)return;
 const rect=renderer.domElement.getBoundingClientRect();
 pointer.x=((e.clientX-rect.left)/rect.width)*2-1;
 pointer.y=-((e.clientY-rect.top)/rect.height)*2+1;
 raycaster.setFromCamera(pointer,camera);
 const hits=raycaster.intersectObject(ball);
 if(hits.length){
  dragging=true;orbit.enabled=false;
  renderer.domElement.setPointerCapture(e.pointerId);
  e.preventDefault();
 }
}
function pointerMove(e){
 if(!dragging)return;
 const rect=renderer.domElement.getBoundingClientRect();
 pointer.x=((e.clientX-rect.left)/rect.width)*2-1;
 pointer.y=-((e.clientY-rect.top)/rect.height)*2+1;
 raycaster.setFromCamera(pointer,camera);
 if(raycaster.ray.intersectPlane(dragPlane,dragPoint)){
  ballTarget.set(dragPoint.x,.4,dragPoint.z);
  $("sceneInfo").textContent="You moved the ball. Observe its position relative to the box.";
 }
}
function pointerUp(){
 dragging=false;
 if(orbit)orbit.enabled=true;
}
window.addEventListener("resize",resize3D);

/* =========================
   MISSIONS
========================= */
const missions=[
 ["Find an adverb","Identify the word describing an action.","adverbs"],
 ["Move the ball","Place the ball in three different positions.","prepositions"],
 ["Connect two ideas","Build a sentence using a conjunction.","conjunctions"],
 ["Build a sentence","Construct a sentence with an adverb.","workshop"],
 ["Pass a quiz","Earn at least 70% in a quiz level.","quiz"]
];
function renderMissions(){
 $("missionList").innerHTML=missions.map((m,i)=>{
 const done=data.missions.includes(i);
 return `<div class="card">
 <h3>Mission ${i+1}</h3><b>${m[0]}</b><p>${m[1]}</p>
 <button ${done?"disabled":""} onclick="startMission(${i})">${done?"Completed":"Start mission"}</button>
 </div>`;
 }).join("");
}
window.startMission=function(i){
 if(i===4){
  showPage("quiz");
  toast("Pass any quiz level with at least 70% to complete this mission.");
  return;
 }
 if(data.missions.includes(i))return;
 showPage(missions[i][2]);
 if(i===0){
  $("adverbFeedback").textContent="Find the adverb in: The girl writes neatly.";
 }else if(i===1){
  placeBall("under");
 }else if(i===2){
  $("connectionResult").textContent="Choose a conjunction and connect the ideas.";
 }else if(i===3){
  $("sentenceResult").textContent="Create a sentence using the controls.";
 }
 toast("Complete the activity, then claim the mission reward.");
};
window.claimMission=function(i){
 if(data.missions.includes(i))return;
 data.missions.push(i);
 award(30,1);
 renderMissions();
 toast("Mission reward: 30 XP and 1 star!");
};
window.addEventListener("load",()=>{
 renderMissions();
 updateUI();
 renderLevels();
});

/* =========================
   QUIZ QUESTION BANK
   Each level contains 20 questions.
   Row format:
   question, correct, distractor A, distractor B, explanation
========================= */
const raw=[
[
["Which word is an adverb?","quickly","table","blue","Quickly describes how an action happens."],
["The ball is ___ the box.","under","happy","run","Under describes the position."],
["Which word joins ideas?","and","slowly","above","And is a conjunction."],
["She sings ___.","beautifully","beautiful","beauty","Beautifully describes how she sings."],
["The cat is ___ the chair.","on","quickly","because","On is a preposition of place."],
["I was tired, ___ I slept.","so","under","carefully","So connects a situation to its result."],
["Which is an adverb of time?","yesterday","green","beside","Yesterday tells when."],
["The book is ___ the table.","on","slowly","but","On describes position."],
["Which is a conjunction?","but","near","quietly","But joins contrasting ideas."],
["He runs ___.","quickly","quick","quickness","Quickly modifies runs."],
["The bird flew ___ the tree.","above","happily","and","Above describes position."],
["I like tea ___ coffee.","and","under","slowly","And joins words."],
["Which is an adverb of frequency?","always","yesterday","outside","Always tells how often."],
["She stayed home ___ it rained.","because","under","quickly","Because introduces a reason."],
["The boy waited ___.","patiently","patient","patience","Patiently describes how he waited."],
["The shop is ___ the school.","near","quickly","although","Near describes location."],
["Which conjunction shows choice?","or","so","because","Or presents alternatives."],
["We will leave ___.","tomorrow","beautiful","between","Tomorrow tells when."],
["The ball is ___ the two boxes.","between","slowly","and","Between describes a position separating two things."],
["She is small ___ strong.","but","under","yesterday","But expresses contrast."]
],
[
["Which is an adverb of degree?","extremely","outside","although","Extremely expresses degree."],
["He speaks ___.","quietly","quiet","quietness","Quietly modifies speaks."],
["The keys are ___ the drawer.","inside","carefully","yet","Inside describes position."],
["___ it was late, we continued.","Although","Under","Quickly","Although introduces contrast."],
["Which is an adverb of certainty?","probably","yesterday","below","Probably expresses likelihood."],
["She visits us ___.","often","near","because","Often tells frequency."],
["The train arrives ___ noon.","at","quickly","but","At is used for a specific time."],
["We walked ___ the bridge.","across","happily","nor","Across describes movement."],
["He studied hard ___ he could pass.","so","under","rarely","So introduces a result."],
["Which is a preposition?","during","slowly","therefore","During relates an event to a period."],
["She is ___ tired to continue.","too","between","and","Too modifies the adjective tired."],
["I will call you ___ I arrive.","when","under","carefully","When introduces a time clause."],
["The child looked ___.","everywhere","happy","because","Everywhere is an adverb of place."],
["He sat ___ his friends.","among","slowly","although","Among describes position within a group."],
["Neither Tom ___ Jane came.","nor","but","so","Neither...nor is a correlative pair."],
["The class begins ___ Monday.","on","in","at","On is used with days."],
["She worked ___ than before.","harder","hard","hardness","Harder modifies worked."],
["We stayed inside ___ the storm passed.","until","under","quickly","Until introduces a time boundary."],
["He is not only clever ___ hardworking.","but also","or","because","Not only...but also is a correlative pair."],
["The baby slept ___.","peacefully","peaceful","peace","Peacefully describes how the baby slept."]
],
[
["Identify the adverb: She almost fell.","almost","she","fell","Almost modifies the verb phrase."],
["The house stands ___ the river.","beside","carefully","therefore","Beside shows spatial relationship."],
["I stayed home ___ I was ill.","because","but","or","Because gives the reason."],
["Which sentence is correct?","He answered politely.","He answered polite.","He politely answer.","Politely modifies answered."],
["We have lived here ___ 2020.","since","during","at","Since introduces a starting point."],
["She ran ___ to catch the bus.","quickly","quick","quickness","Quickly modifies ran."],
["The road goes ___ the forest.","through","slowly","yet","Through describes movement within a space."],
["He is poor, ___ he is honest.","but","because","or","But shows contrast."],
["Which is an adverb of place?","upstairs","usually","quite","Upstairs tells where."],
["The meeting is ___ Friday.","on","at","in","On is used with days."],
["Nearly modifies finished. It is a/an ___.","adverb","preposition","conjunction","Nearly modifies the verb finished."],
["You may go ___ you finish.","after","under","slowly","After introduces a time relationship."],
["He neither called ___ wrote.","nor","or","but","Neither...nor joins negative alternatives."],
["The water is ___ cold.","quite","quiet","quitely","Quite modifies the adjective cold."],
["The dog ran ___ the garden.","around","carefully","although","Around describes movement."],
["I will help ___ you ask.","if","but","under","If introduces a condition."],
["She always arrives ___.","early","earliness","earlierly","Early is an adverb here."],
["The picture hangs ___ the fireplace.","above","quickly","because","Above shows position."],
["The results improved; ___, the plan worked.","therefore","under","although","Therefore expresses a result."],
["She spoke so softly ___ nobody heard.","that","but","or","So...that expresses degree and result."]
],
[
["Choose the correct sentence.","She rarely visits us.","She visits rarely us.","Rarely she visits us always.","Rarely correctly modifies visits."],
["He has worked here ___ five years.","for","since","at","For introduces a duration."],
["The child hid ___ the curtain.","behind","quickly","because","Behind gives position."],
["___ you practise, you will improve.","If","Although","But","If introduces a condition."],
["Which word modifies an adjective?","extremely","between","and","Extremely modifies adjectives."],
["The speaker answered confidently. The adverb is ___.","confidently","speaker","answered","Confidently describes manner."],
["We waited ___ the rain stopped.","until","under","therefore","Until marks an end point."],
["She is intelligent ___ modest.","yet","because","under","Yet expresses contrast."],
["He looked ___ for his keys.","everywhere","every","wherever","Everywhere is an adverb of place."],
["The event takes place ___ the evening.","in","on","at","In is used for parts of the day."],
["Which is correlative?","either...or","because","although","Either...or presents alternatives."],
["She worked hard, ___ she did not succeed.","yet","because","so","Yet expresses contrast."],
["He is ___ the two buildings.","between","among","during","Between is used for two distinct items."],
["The plan will ___ succeed.","certainly","certain","certainty","Certainly is an adverb of certainty."],
["___ he was tired, he completed the task.","Although","Because","So","Although introduces contrast."],
["The car moved ___ the tunnel.","through","above","among","Through describes movement within."],
["She has ___ completed the project.","almost","most","near","Almost modifies completed."],
["I will wait here ___ you return.","until","unless","because","Until gives the time limit."],
["Both the teacher ___ the students agreed.","and","or","nor","Both...and connects matching nouns."],
["The results were surprisingly good. Surprisingly modifies ___.","good","results","were","Surprisingly modifies the adjective good."]
],
[
["He spoke remarkably clearly. Which word modifies clearly?","remarkably","spoke","he","Remarkably modifies the adverb clearly."],
["She succeeded ___ her determination.","through","although","quickly","Through expresses the means or process."],
["___ the evidence was limited, the claim was accepted.","Although","Because","So","Although introduces a contrast."],
["Identify the adverb clause: I left when the bell rang.","when the bell rang","I left","the bell","It tells when I left."],
["The proposal was rejected; ___, a new one was prepared.","therefore","although","under","Therefore indicates a result."],
["He is neither careless ___ dishonest.","nor","or","but","Neither...nor is the correct pair."],
["The team performed better ___ expected.","than","then","that","Than introduces a comparison."],
["She has ___ finished the assignment.","already","under","because","Already modifies the verb phrase."],
["We will proceed ___ the manager approves.","provided that","despite","therefore","Provided that introduces a condition."],
["The instructions were ___ clear.","remarkably","remark","remarked","Remarkably modifies clear."],
["He acted as ___ he knew everything.","though","because","so","As though introduces an appearance or comparison."],
["The road runs parallel ___ the river.","to","with","at","Parallel is conventionally followed by to."],
["She completed the task, ___ she had little time.","even though","so","therefore","Even though introduces concession."],
["Identify the conjunction: Neither rain nor wind stopped us.","nor","rain","stopped","Nor connects the paired alternatives."],
["The more you read, the ___ you learn.","more","most","much","The comparative correlative uses more...the more."],
["He spoke ___ softly that nobody noticed.","so","such","too","So...that introduces a result."],
["We arrived ___ the performance had begun.","after","under","although","After introduces a time clause."],
["She is both a scientist ___ an artist.","and","or","nor","Both...and connects matching nouns."],
["The answer is not entirely correct. Entirely modifies ___.","correct","answer","is","Entirely modifies the adjective correct."],
["___ you disagree, please explain why.","If","Yet","Under","If introduces a conditional clause."]
]
];

const bank=raw.map(level=>level.map(r=>({
 question:r[0],answer:r[1],options:[r[1],r[2],r[3]],explanation:r[4]
})));

let quizLevel=0,quizList=[],quizIndex=0,quizScore=0,answered=false;
function shuffle(array){
 const a=[...array];
 for(let i=a.length-1;i>0;i--){
  const j=Math.floor(Math.random()*(i+1));
  [a[i],a[j]]=[a[j],a[i]];
 }
 return a;
}
function renderLevels(){
 if(!$("levelButtons"))return;
 $("levelButtons").innerHTML=Array.from({length:5},(_,i)=>{
 const level=i+1,locked=level>data.unlocked;
 return `<button class="${locked?"secondary":""}" ${locked?"disabled":""} onclick="startQuiz(${level})">Level ${level}${locked?" 🔒":""}</button>`;
 }).join("");
}
window.startQuiz=function(level){
 if(level>data.unlocked){
  toast("Pass the previous level to unlock this one.");
  return;
 }
 quizLevel=level;
 quizList=shuffle(bank[level-1]).map(q=>({...q,options:shuffle(q.options)}));
 quizIndex=0;quizScore=0;answered=false;
 renderQuestion();
};
function renderQuestion(){
 const q=quizList[quizIndex];
 $("quizArea").innerHTML=`
  <p>Level ${quizLevel} · Question ${quizIndex+1} of 20</p>
  <div class="progress"><div style="width:${quizIndex/20*100}%"></div></div>
  <div class="question">
   <h2>${q.question}</h2>
   <div class="answers">
    ${q.options.map((a,i)=>`<button data-choice="${i}">${escapeHTML(a)}</button>`).join("")}
   </div>
   <div class="feedback" id="feedback"></div>
  </div>
  <button id="next" disabled>Next question →</button>`;
 document.querySelectorAll("[data-choice]").forEach(b=>
  b.addEventListener("click",()=>checkAnswer(Number(b.dataset.choice)))
 );
 $("next").addEventListener("click",nextQuestion);
}
function escapeHTML(s){
 return String(s).replace(/[&<>"']/g,c=>({
  "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 }[c]));
}
function checkAnswer(index){
 if(answered)return;
 answered=true;
 const q=quizList[quizIndex];
 const selected=q.options[index];
 const correct=selected===q.answer;
 if(correct){quizScore++;beep(850)}else beep(250);
 document.querySelectorAll("[data-choice]").forEach(b=>{
  b.disabled=true;
  const text=q.options[Number(b.dataset.choice)];
  if(text===q.answer)b.classList.add("correct");
  else if(text===selected)b.classList.add("wrong");
 });
 const f=$("feedback");
 f.style.display="block";
 f.innerHTML=`<b>${correct?"Correct! ✓":"Not quite. Keep practising."}</b><p>${escapeHTML(q.explanation)}</p>`;
 $("next").disabled=false;
}
function nextQuestion(){
 if(!answered)return;
 quizIndex++;
 answered=false;
 if(quizIndex<20)renderQuestion();
 else finishQuiz();
}
function finishQuiz(){
 const percent=Math.round(quizScore/20*100);
 const xp=quizScore*5;
 const stars=percent>=70?Math.max(1,Math.floor(quizScore/5)):0;
 data.attempts++;
 data.records.unshift({level:quizLevel,score:quizScore,percent,date:new Date().toLocaleDateString()});
 data.records=data.records.slice(0,30);
 data.bestScores[quizLevel]=Math.max(data.bestScores[quizLevel]||0,percent);
 if(percent>=70&&quizLevel===data.unlocked&&data.unlocked<5)data.unlocked++;
 award(xp,stars);
 if(percent>=70&&!data.missions.includes(4)){
  data.missions.push(4);
  award(30,1);
  toast("Quiz mission completed! Bonus 30 XP.");
 }
 renderMissions();
 $("quizArea").innerHTML=`
  <h2>Quiz completed! 🎉</h2>
  <h1>${quizScore}/20</h1>
  <h2>${percent}% accuracy</h2>
  <p>XP earned: ${xp}</p>
  <p>Stars earned: ${stars}</p>
  <p>${percent>=70?"Excellent! You passed this level.":"Keep practising. You need 70% to pass."}</p>
  <button onclick="startQuiz(${quizLevel})">Try again</button>
  <button class="secondary" onclick="showPage('progress')">View dashboard</button>`;
 renderLevels();
}

/* =========================
   VOICE NAVIGATION
========================= */
let recognition=null;
if("SpeechRecognition" in window||"webkitSpeechRecognition" in window){
 const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
 recognition=new SR();
 recognition.lang="en-US";
 recognition.continuous=false;
 recognition.onresult=e=>{
  const words=e.results[0][0].transcript.toLowerCase();
  const routes={
   "home":"home","adverb":"adverbs","preposition":"prepositions",
   "conjunction":"conjunctions","quiz":"quiz","mission":"missions",
   "progress":"progress","sentence":"workshop"
  };
  const key=Object.keys(routes).find(k=>words.includes(k));
  if(key)showPage(routes[key]);
  else if(words.includes("zoom in"))camera.position.multiplyScalar(.8);
  else if(words.includes("zoom out"))camera.position.multiplyScalar(1.2);
  else if(words.includes("repeat"))say($("sceneInfo").textContent);
  else toast("Command not recognised. Try saying a laboratory name.");
 };
}
function addVoiceButton(){
 const b=document.createElement("button");
 b.className="secondary";b.textContent="🎤 Voice navigation";
 b.onclick=()=>{
  if(!recognition){toast("Speech recognition is not supported here.");return}
  try{recognition.start();toast("Listening for a command...")}
  catch(e){toast("Voice recognition is already active.")}
 };
 $("stage").insertBefore(b,$("world"));
}
addVoiceButton();

/* =========================
   EXPORT / IMPORT / RESET
========================= */
window.exportProgress=function(){
 const blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
 const url=URL.createObjectURL(blob);
 const a=document.createElement("a");
 a.href=url;a.download="grammar-academy-progress.json";
 a.click();URL.revokeObjectURL(url);
};
$("importFile").addEventListener("change",async e=>{
 const file=e.target.files[0];if(!file)return;
 try{
  const imported=JSON.parse(await file.text());
  if(typeof imported.xp!=="number"||!Array.isArray(imported.lessons))throw Error();
  data={...defaultData(),...imported};
  save();renderMissions();toast("Progress imported successfully.");
 }catch(e){toast("Invalid progress file.");}
 e.target.value="";
});
window.resetProgress=function(){
 if(!confirm("Delete all saved game progress?"))return;
 data=defaultData();
 save();renderMissions();
 $("quizArea").innerHTML="<h2>Progress reset.</h2>";
 toast("All progress has been reset.");
};

renderMissions();
updateUI();
renderLevels();
</script>
</body>
</html>


