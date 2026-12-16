# ATOM-LAB
原子の構造と電子配置を楽しく学べるサイト
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#071426">
<title>ATOM LAB | Atomic Research Project</title>
<style>
:root{--bg:#071426;--panel:#10243c;--panel2:#163653;--cyan:#48dcf5;--text:#edf8ff;--muted:#9bb9ce;--green:#5de5ac;--pink:#ff708b}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse at top,#153553 0,#071426 55%,#040b16 100%);color:var(--text);font-family:system-ui,-apple-system,sans-serif;min-height:100vh}
button,input{font:inherit}
button{cursor:pointer}
header{position:sticky;top:0;z-index:5;background:#071426ed;border-bottom:1px solid #28506d;padding:12px max(16px,calc((100% - 850px)/2));display:flex;justify-content:space-between;align-items:center;backdrop-filter:blur(12px)}
.logo{font-weight:900;letter-spacing:2px;color:var(--cyan);font-size:20px}
.xp{font-size:12px;color:var(--green)}
main{max-width:850px;margin:auto;padding:20px 15px 100px}
.panel{background:linear-gradient(145deg,#112b46,#0b1d32);border:1px solid #28506c;border-radius:17px;padding:19px;margin:14px 0;box-shadow:0 10px 35px #0003}
.hero{background:linear-gradient(135deg,#123d5c,#101c39 70%);overflow:hidden}
.eyebrow{color:var(--cyan);font-size:11px;letter-spacing:2px;font-weight:bold}
h1{font-size:clamp(28px,7vw,48px);margin:10px 0}
h2{font-size:21px;margin:5px 0 13px}
p{color:#c4d9e9;line-height:1.75}
.muted{color:var(--muted);font-size:13px}
button.primary{background:linear-gradient(100deg,#16a9d0,#3576db);color:white;border:0;border-radius:11px;padding:14px 18px;font-weight:bold;width:100%;margin-top:10px}
button.secondary{background:#183b58;color:white;border:1px solid #37617d;border-radius:10px;padding:12px;width:100%}
button:disabled{opacity:.4;cursor:not-allowed}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.tile{background:#122e49;border:1px solid #2b516d;border-radius:13px;padding:15px;text-align:left;color:white;min-height:95px}
.tile strong{display:block;margin:7px 0}
.tile span{font-size:12px;color:var(--muted)}
.bigicon{font-size:26px}
.stat{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.stat div{background:#183650;padding:12px;border-radius:10px;text-align:center}
.stat strong{display:block;font-size:21px;color:var(--cyan)}
label{display:block;margin:15px 0 6px;color:#c5e5f5;font-size:14px}
input[type=range]{width:100%;accent-color:var(--cyan)}
.atom{width:100%;max-width:300px;display:block;margin:auto}
.choice{display:block;width:100%;text-align:left;margin:9px 0;padding:14px;background:#142f4a;color:white;border:1px solid #355875;border-radius:11px;transition:0.15s}
.choice.chosen{border:2px solid var(--cyan);background:#174563}
.choice.correct{border:2px solid var(--green);background:#143d36}
.choice.wrong{border:2px solid var(--pink);background:#3d1a2a}
.feedback{padding:13px;background:#163d42;border-radius:10px;margin-top:12px;line-height:1.7}
progress{width:100%;height:9px;accent-color:var(--cyan)}
.nav{position:fixed;bottom:0;left:0;right:0;z-index:6;display:flex;justify-content:center;background:#071426f5;border-top:1px solid #28506d;padding:8px 3px calc(8px + env(safe-area-inset-bottom));backdrop-filter:blur(12px)}
.nav button{background:none;border:0;color:#a9c5d9;flex:1;font-size:10px;padding:7px 1px}
.nav button span{display:block;font-size:20px;margin-bottom:3px}
.nav button.active{color:var(--cyan)}
footer{text-align:center;color:#62839b;font-size:10px;margin:25px}
@media(min-width:650px){.grid{grid-template-columns:repeat(3,minmax(0,1fr))}main{padding-top:30px}}
</style>
</head>
<body>
<header>
  <div class="logo">⚛ ATOM LAB</div>
  <div class="xp">RESEARCHER <strong id="xp">0</strong> XP</div>
</header>
<main id="app"></main>
<nav class="nav">
  <button data-page="home" class="active"><span>⌂</span>HOME</button>
  <button data-page="story"><span>▣</span>STORY</button>
  <button data-page="lab"><span>⚛</span>LAB</button>
  <button data-page="quiz"><span>▤</span>QUIZ</button>
  <button data-page="collection"><span>🏆</span>AWARDS</button>
</nav>
<footer>ATOM LAB / EDUCATIONAL SYSTEM v1.1</footer>

<script>
const $=id=>document.getElementById(id);
const elements=["","水素","ヘリウム","リチウム","ベリリウム","ホウ素","炭素","窒素","酸素","フッ素","ネオン","ナトリウム","マグネシウム","アルミニウム","ケイ素","リン","硫黄","塩素","アルゴン"];
const questions=[
  ["原子核を構成する粒子は？",["陽子と中性子","陽子と電子","中性子と電子"],0,"原子核は陽子と中性子からできている。電子は原子核の外側に存在する。"],
  ["原子番号を決めるものは？",["中性子の数","陽子の数","電子の数"],1,"原子番号は陽子の数で決まる。"],
  ["ナトリウム原子の電子配置は？",["2,8,1","2,7,2","2,8,8"],0,"ナトリウムの原子番号は11。電子11個はK殻に2、L殻に8、M殻に1と配置される。"],
  ["質量数を表す式は？",["陽子＋電子","中性子－陽子","陽子＋中性子"],2,"質量数は陽子数と中性子数の合計。"],
  ["電子を1個失った原子は？",["1−のイオン","1＋のイオン","中性の原子"],1,"負の電荷を持つ電子を失うと、正の電荷が1つ多く残るため1＋の陽イオンになる。"],
  ["同位体の関係は？",["陽子数が同じで中性子数が異なる","電子数が同じで陽子数が異なる","質量数が同じ"],0,"同位体（アイソトープ）は陽子数が同じで中性子数が異なる原子。"],
  ["塩素原子の原子番号は17。電子配置は？",["2,8,7","2,7,8","2,8,8"],0,"塩素の電子数は17個なのでK殻から順に2、8、7。"],
  ["電子を1個受け取った原子の電荷は？",["1＋","0","1−"],2,"電子は負の電荷を持つため、1個受け取ると1−の陰イオンになる。"]
];

const defaultState=()=>({xp:0,correct:0,done:[],name:"研究員",best:0});
let state=defaultState();
try{state={...state,...JSON.parse(localStorage.getItem("atomlab")||"{}")}}catch(e){}

let page="home",q=0,answer=null,checked=false,bossDone=false;
let p=11,n=12,e=11;

function save(){localStorage.setItem("atomlab",JSON.stringify(state));$("xp").textContent=state.xp}
function award(id,points){if(!state.done.includes(id)){state.done.push(id);state.xp+=points;save()}}
function nav(name){page=name;document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===name));render()}
document.querySelectorAll(".nav button").forEach(b=>b.addEventListener("click",()=>nav(b.dataset.page)));

function home(){return `
  <section class="panel hero">
    <div class="eyebrow">ATOMIC RESEARCH PROJECT / 001</div>
    <h1>原子の謎を<br>解明せよ。</h1>
    <p>未来の研究施設を復旧し、原子の構造と電子配置の秘密を解き明かそう。</p>
    <div class="stat"><div><strong>${state.xp}</strong>XP</div><div><strong>${state.done.length}</strong>MISSIONS</div><div><strong>${state.correct}</strong>正解数</div></div>
    <button class="primary" onclick="nav('story')">▶ ミッションを開始する</button>
  </section>
  <h2>RESEARCH MODULES</h2>
  <div class="grid">
    <button class="tile" onclick="nav('story')"><div class="bigicon">📡</div><strong>01 ストーリー</strong><span>研究施設の謎を解け</span></button>
    <button class="tile" onclick="nav('lab')"><div class="bigicon">⚛️</div><strong>02 原子シミュレーター</strong><span>粒子を操作しよう</span></button>
    <button class="tile" onclick="nav('quiz')"><div class="bigicon">🧠</div><strong>03 知識クイズ</strong><span>8問の研究テスト</span></button>
    <button class="tile" onclick="nav('boss')"><div class="bigicon">👾</div><strong>04 最終ミッション</strong><span>総合問題に挑戦</span></button>
    <button class="tile" onclick="nav('collection')"><div class="bigicon">🏆</div><strong>05 コレクション</strong><span>実績を集めよう</span></button>
  </div>
  <div class="panel"><div class="eyebrow">SYSTEM MESSAGE</div><p>「研究員へ。中央コンピューターが停止した。原子を構成する粒子を調べ、研究所を復旧させてくれ。」</p></div>`}

function story(){return `
  <div class="eyebrow">MISSION 01 / STORY</div><h2>失われた原子データ</h2>
  <div class="panel"><div style="font-size:65px;text-align:center">🔬⚛️</div><h2>CENTRAL SYSTEM</h2><p>研究施設の中央コンピューターが破損した。原子を構成する3種類の粒子を特定し、原子モデルを復元せよ。</p><hr style="border-color:#31516c"><p>OBJECTIVES</p><p>🔴 陽子の役割を理解する<br>🟡 中性子の役割を理解する<br>🔵 電子配置を解析する</p>
  <button class="primary" onclick="award('story',50);nav('lab')">研究室へ進む ＋50 XP</button></div>`}

function atomSVG(){
  const radii=[50,80,110];
  let out='<svg class="atom" viewBox="0 0 260 260">';
  // K, L, M殻の同心円軌道を描画
  radii.forEach((r,idx)=>{
    out+=`<circle cx="130" cy="130" r="${r}" fill="none" stroke="#28506d" stroke-width="1.5" stroke-dasharray="4 3"/>`;
    out+=`<text x="130" y="${130-r-4}" fill="#62839b" font-size="9" text-anchor="middle">${["K","L","M"][idx]}</text>`;
  });
  // 電子の配置
  let shells=[Math.min(e,2),Math.min(Math.max(e-2,0),8),Math.min(Math.max(e-10,0),8)];
  shells.forEach((count,s)=>{
    for(let i=0;i<count;i++){
      let a=(i*2*Math.PI/Math.max(count,1)) - Math.PI/2;
      let x=130+radii[s]*Math.cos(a);
      let y=130+radii[s]*Math.sin(a);
      out+=`<circle cx="${x}" cy="${y}" r="5.5" fill="#48dcf5"/>`;
    }
  });
  // 原子核（陽子・中性子）を中央に配置
  let totalNuc=p+n;
  for(let i=0;i<totalNuc;i++){
    let isProton = i < p;
    let angle = i * 2.39996; // 黄金角でバランスよく配置
    let dist = Math.min(20, Math.sqrt(i) * 3.3);
    let cx = 130 + dist * Math.cos(angle);
    let cy = 130 + dist * Math.sin(angle);
    out+=`<circle cx="${cx}" cy="${cy}" r="4.5" fill="${isProton?'#ff708b':'#f5c45c'}" stroke="#071426" stroke-width="0.8"/>`;
  }
  return out+'</svg>';
}

function labDisplay(){
  let z=p;
  let k=Math.min(e,2), l=Math.min(Math.max(e-2,0),8), m=Math.min(Math.max(e-10,0),8);
  return `
    ${atomSVG()}
    <div class="stat"><div><strong>${p}</strong>陽子</div><div><strong>${n}</strong>中性子</div><div><strong>${e}</strong>電子</div></div>
    <div class="stat" style="margin-top:8px"><div><strong>${elements[z]}</strong>元素</div><div><strong>${p+n}</strong>質量数</div><div><strong>${p-e===0?"0":Math.abs(p-e)+(p>e?"+":"−")}</strong>電荷</div></div>
    <p style="text-align:center;margin-bottom:0;font-size:14px">電子配置：<b>K殻 ${k}個</b> ／ <b>L殻 ${l}個</b> ／ <b>M殻 ${m}個</b></p>`;
}

function lab(){return `
  <div class="eyebrow">LAB MODULE 01</div><h2>ATOMIC SIMULATOR</h2>
  <p>粒子の数を変えて、原子やイオンを作ろう。</p>
  <div class="panel" id="lab-display">${labDisplay()}</div>
  <div class="panel">
    <label>🔴 陽子（原子番号）：<b id="pv">${p}</b></label><input type="range" min="1" max="18" value="${p}" id="pr">
    <label>🟡 中性子：<b id="nv">${n}</b></label><input type="range" min="0" max="22" value="${n}" id="nr">
    <label>🔵 電子：<b id="ev">${e}</b></label><input type="range" min="0" max="18" value="${e}" id="er">
    <p class="muted">高校化学基礎の電子殻モデル（K・L・M殻）で表示。中性原子では陽子数と電子数が等しくなります。</p>
  
