# COOL Christmas Game Night — AI Recreation Handoff

## Instructions for the receiving AI

Recreate the complete working web app described below. Treat the embedded HTML/CSS/JavaScript source as the reference implementation, not a mockup. Preserve the game mechanics, the question and prompt banks, the point system, the visual theme and the free-selection Jeopardy behavior. Output runnable source files and a preview if your platform supports it. Do not add a backend, login, subscriptions, dependencies or extra games unless asked. If an existing project is supplied, adapt the implementation to its framework while preserving the behavior. Make reasonable accessibility and bug fixes without changing the competition rules.

## Product brief

A 40-minute team-bonding game for approximately 20 church/community participants divided into three teams of 6–7. There are three sequential games and one overall winner. Scores carry forward throughout. No Jack in the Box, cup stacking, silent line-up or human knot.

### Schedule

| Activity | Rounds | Minutes |
|---|---:|---:|
| Team formation and briefing | — | 3 |
| Jeopardy | 12 (or until time expires) | 15 |
| Pictionary | 3 | 10 |
| Charades | 3 | 10 |
| Winner announcement | — | 2 |
| Total | 18 planned | 40 |

### 1. Jeopardy

- Six categories: Bible, Christmas, Movies, Weight Guess, Logic, Memory. Each has five tiles valued at 100, 200, 300, 400 and 500 points. All 30 are initially selectable.
- The moderator selects the starting team. That team may choose **any category and any remaining point value**, including the first question. No mandatory first Bible question, no compulsory category coverage, and no restriction on repeated categories.
- All teams compete simultaneously. The first correct answer receives the tile's value, and the winning team controls the next selection. If nobody answers correctly, award zero points and rotate selection to the next team in A/B/C order.
- Incorrect answers have no penalty. The MC adjudicates any steals and awards points once.
- Hide answers until the moderator clicks Reveal answer. Once scored, mark a tile used and prevent replay. A closed but unscored question remains available.
- Weight Guess: visual balanced-scale puzzles; identical objects have identical weight. Use the five original puzzles in the source, not proprietary copies from a television show.
- Memory: show instructions, reveal a 3-column grid, let the MC count ten seconds, hide the grid, then show the question. Reveal answer and original grid together.
- Suggested response times: 15–20 seconds for trivia and 30–45 seconds for brain games. Stop after 12 questions or 15 minutes; allow early end with confirmation.

### 2. Pictionary

- Three rounds: easy, medium, challenging. The team with the highest Jeopardy-only score chooses one category: Bible, Christmas, Movies, Food, Sports, Animals or Everyday Life. In a tie, the MC decides who chooses.
- Each team sends a different representative per round to draw the same secret prompt. Teams guess simultaneously, with a suggested 60-second guessing limit. No letters, numbers, speaking or gestures.
- Reveal the prompt only to representatives, then hide it. The moderator records the finishing order: first 500 points, second 300, third 100, no correct guess 0. Allow selecting fewer than three correct teams and changing the order before saving. Maximum 1,500 points per team in this game.

### 3. Charades

- Three rounds: solo acting, duo acting, reverse charades (everyone acts except one designated guesser). The highest-scoring team in Pictionary chooses one of the same seven categories. In a tie, the MC decides.
- Teams act simultaneously with the same hidden prompt, and rotate representatives where practical. No speaking, sound effects, spelling or pointing to the answer.
- Same scoring: 500/300/100/0, maximum 1,500 points per team. Suggested 60 seconds per challenge.

### Final scoreboard

- Keep editable team names and cumulative scores visible through all phases.
- Each scored challenge records a three-number array of awarded points in a ledger. Derive totals from the ledger; do not reset them between games.
- At the end, rank all three teams by total points, display the champion and allow copying results. If tied, display a tie rather than selecting a winner arbitrarily; the MC may run a separate sudden-death question.
- Provide a restart button that confirms before clearing the game. Save progress in browser local storage when available; no account or online data storage required.

## Design system

- Minimalistic, festive, elegant and fun; not overly decorated. Forest green background `#102C25`; green panels `#1D3B32`; tile green `#285343`; warm gold `#F3D8A1`; cream `#FFF5DE`; muted sage `#B5C8BA`; subtle festive red `#BD655C`.
- Header: COOL CHRISTMAS / Game Night / Three teams. One champion. Use sparse stars, simple Christmas emoji and a serif display heading. Avoid busy backgrounds and unnecessary animation.
- Three equal scoreboard cards and three game progress markers at the top. Six-column Jeopardy board, five rows, prominent gold point values. On smaller screens, retain all six columns with compact typography and tap-friendly tiles. Used tiles are dimmed with a check mark.
- Question panel shows category, points, prompt, optional visuals, answer reveal, then award controls. Mini-games show three progress cards and a gift icon for hidden prompts. Final screen uses a trophy and ranked results.
- Responsive layout for desktop/projector and phone; no external fonts/images required. Use accessible buttons, visible keyboard focus, readable contrast, meaningful labels and safe HTML escaping for entered team names.

## Technical requirements and limitations

- Single `index.html` with embedded CSS and vanilla JavaScript. No frameworks, CDN, API calls, assets, build step or backend. Deploy directly to GitHub Pages or any static host.
- Single host-controlled browser. Participants are not connected from separate phones. Timing is manual. Secret prompts are hidden in the interface, not cryptographically protected; the moderator should pause projection or turn the screen away when showing them.
- The included question and prompt banks contain 30 Jeopardy challenges and 42 Pictionary/Charades prompts. Keep them embedded so the app works offline after loading.
- The source is a standalone recreation of the interactive chat version, not an export of the chat runtime. The implementation adds local browser persistence, an early-end confirmation and accessible controls.

## Acceptance tests for the receiving AI

1. Start fresh; check three team cards, all 30 tiles enabled and selectable, including non-Bible tiles.
2. Select Team B to start, choose a Movies 500 tile, reveal the answer and award Team C. Team C gains 500, takes control, and the tile cannot be reused.
3. Play a weight tile and verify the visual values and answer. For a memory tile, verify memorize → hide → question → reveal answer → award.
4. Score a no-correct-answer tile; totals remain unchanged and control rotates.
5. Complete 12 Jeopardy challenges; remaining tiles are disabled. Early end is possible after at least one scored question, with confirmation.
6. Complete all three Pictionary rounds; validate finishing-order scoring and that unused teams receive zero. Repeat for Charades with solo, duo and reverse formats.
7. Verify final totals equal the sum of all ledger entries, tie handling is explicit, and restart requires confirmation. Refresh during a game to verify local persistence where supported.
8. Verify desktop and mobile layouts, keyboard accessibility, answer visibility and that no network dependencies are needed.

## Complete reference source — `index.html`

Copy the entire following code block to a file named `index.html`, or use it as the source of truth for recreating the app.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>COOL Christmas Game Night</title>
<style>
:root{color-scheme:dark;--bg:#102c25;--panel:#1d3b32;--tile:#285343;--gold:#f3d8a1;--cream:#fff5de;--muted:#b5c8ba;--line:#36584a;--red:#bd655c}*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--cream);font:16px/1.45 system-ui,sans-serif}main{max-width:1100px;margin:auto;padding:24px 18px 40px}header{text-align:center;margin:0 0 24px}header .stars{color:var(--gold);letter-spacing:12px;font-size:22px}header small{letter-spacing:4px;color:var(--gold);font-weight:600}h1{font-size:clamp(34px,6vw,58px);line-height:1.05;margin:8px 0;font-family:Georgia,serif}h2{margin:0;font-size:clamp(20px,3vw,30px)}p{margin:8px 0}small,.muted{color:var(--muted)}.scores,.steps,.mini-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px}.score{background:var(--panel);border-radius:12px;padding:12px;text-align:center;min-width:0}.score strong{display:block;color:var(--gold);font-size:clamp(22px,4vw,38px);font-variant-numeric:tabular-nums}.score input{width:100%;text-align:center;background:transparent;border:1px solid var(--line);border-radius:6px;padding:7px;color:var(--cream);font:inherit;min-width:0}.score small{font-size:11px;letter-spacing:2px}.steps{margin:18px 0 24px}.step{text-align:center;border-bottom:3px solid var(--line);padding:6px;font-size:clamp(11px,2vw,16px);color:var(--muted)}.step.on{border-color:var(--gold);color:var(--gold)}.section-head{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:12px}.chooser,.panel{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:14px;margin-bottom:16px}.chooser{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}.chooser strong{color:var(--gold)}select{max-width:100%;font:inherit;background:#153c30;color:var(--cream);padding:8px;border:1px solid #527461;border-radius:7px}.board{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:6px;margin:12px 0 18px}.category{text-align:center;font-size:clamp(10px,1.8vw,17px);font-weight:650;display:flex;flex-direction:column;justify-content:center;min-height:66px;overflow-wrap:anywhere}.category span{font-size:clamp(18px,3vw,29px)}button{font:inherit;font-weight:650;cursor:pointer;border:1px solid transparent;border-radius:8px;padding:12px 15px;color:var(--cream);background:var(--tile);transition:background .15s,transform .15s}button:hover:not(:disabled){background:#396c53}button:focus-visible,input:focus-visible,select:focus-visible{outline:3px solid var(--gold);outline-offset:2px}button:disabled{cursor:default;opacity:.48}.tile{padding:0;height:clamp(46px,7vw,82px);font-size:clamp(16px,3vw,30px);color:var(--gold);font-variant-numeric:tabular-nums}.tile.used{background:#19392f;color:#789987;opacity:.7}.primary{background:var(--gold);color:var(--bg)}.primary:hover:not(:disabled){background:#fff0cd}.outline{background:transparent;border-color:#527461}.danger{border-color:var(--red)}.wide{width:100%;margin-top:8px}.question{text-align:center;font-size:clamp(22px,4vw,38px);font-weight:700;margin:20px 0;white-space:pre-wrap;overflow-wrap:anywhere}.answer{border-top:1px solid var(--line);padding:16px;text-align:center;color:var(--gold);font-size:clamp(20px,3vw,30px);font-weight:700}.panel-head{display:flex;justify-content:space-between;align-items:center;gap:10px;color:var(--gold)}.award{display:grid;gap:8px;margin-top:12px}.award button{display:flex;justify-content:space-between;text-align:left;gap:10px}.selected{border-color:var(--gold);background:#396c53}.memory{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;max-width:460px;margin:20px auto}.memory div{background:var(--cream);color:var(--bg);text-align:center;border-radius:8px;padding:14px;font-size:clamp(24px,5vw,44px);font-weight:bold}.scales{max-width:640px;margin:12px auto}.scales svg{width:100%;height:auto;display:block;max-height:150px}.mini{background:var(--panel);padding:15px 5px;border-radius:8px;text-align:center;color:var(--muted)}.mini.current{background:var(--tile);color:var(--cream);border:1px solid var(--gold)}.mini strong{display:block;color:var(--gold)}.center{text-align:center}.row{display:flex;justify-content:space-between;gap:10px;align-items:center}.ranking{max-width:480px;margin:auto}.ranking .row{border-bottom:1px solid var(--line);padding:12px}.ranking strong{color:var(--gold)}footer{margin-top:30px;border-top:1px solid var(--line);padding-top:16px;text-align:center}footer button{font-size:13px}footer p{font-size:12px;color:var(--muted);letter-spacing:2px}.notice{font-size:13px;color:var(--muted);margin:8px 0}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.actions button{flex:1}.gift{font-size:48px}.trophy{font-size:65px}.sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%)}@media(max-width:420px){main{padding:15px 10px 25px}.board{gap:4px}.score{padding:8px 5px}.category{min-height:62px}.scores,.steps,.mini-grid{gap:5px}.chooser,.panel{padding:10px}}@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body><main><header><div class="stars" aria-hidden="true">✦ ✧ ✦</div><small>COOL CHRISTMAS</small><h1>Game Night</h1><p class="muted">Three teams. One champion.</p></header><div id="app"></div><footer><button class="outline" data-action="reset">↻ Restart game</button><p>✧ Merry Christmas ✧</p></footer></main>
<script>
'use strict';
const cats=['Bible','Christmas','Movies','Weight Guess','Logic','Memory'];
const icons=['📖','🎄','🎬','⚖️','🧩','🧠'];
const questions=[
[["Who was swallowed by a large fish?","Jonah"],["👨‍🦳 🚢 🐘 🌧️ 🌈 — Name the Bible story.","Noah's Ark"],["Who fell asleep and fell out of a window while Paul was preaching?","Eutychus"],["Arrange chronologically: David, Abraham, Moses, Noah.","Noah → Abraham → Moses → David"],["How many wise men visited Jesus?","The Bible does not specify a number."]],
[["Guess the Christmas song: 🔔 🔔 🔔 🛷","Jingle Bells"],["Unscramble: T I S M E L T O E","MISTLETOE"],["Name the three gifts brought by the wise men.","Gold, frankincense and myrrh"],["Which country is widely credited with originating the modern Christmas tree tradition?","Germany"],["How many gifts are received in The Twelve Days of Christmas, counting repetitions?","364"]],
[["🦁 👑 — Guess the movie.","The Lion King"],["🏠 👦 🎄 🪤 — Guess the movie.","Home Alone"],["🐀 👨‍🍳 🇫🇷 — Guess the movie.","Ratatouille"],["A businessman brings extinct animals back to life, but his amusement park has terrible safety standards.","Jurassic Park"],["A man enters other people's dreams to plant an idea in someone's mind.","Inception"]],
[["How much does one banana weigh?","2 kg"],["How much does one dog weigh?","10 kg"],["How much does one snowman weigh?","6 kg"],["How much does one rabbit weigh?","3 kg"],["What is the combined weight of one apple, one pear and one watermelon?","19 kg"]],
[["You overtake the person in second place. What position are you in?","Second place"],["Two fathers and two sons share three burgers. Each gets exactly one. How?","A grandfather, a father and a son."],["A clock takes 5 seconds to strike 6 times. How long does it take to strike 12 times, assuming equal intervals?","11 seconds"],["Anna is left of Ben. Chris is immediately right of Ben. Dana is left of Anna. Arrange all four from left to right.","Dana, Anna, Ben, Chris"],["Find the next number: 1, 11, 21, 1211, 111221, ?","312211"]],
[["Which symbol was in the fourth position, reading left to right, top to bottom?","🎁"],["How many Christmas trees appeared?","4"],["Which number was directly below 7?","9"],["What was the sum of the four corner numbers?","19"],["Which horizontal or vertical line adds up to 20?","7 + 8 + 5 — bottom row"]]];
const weights=[[['🍎 🍎',6],['🍎 🍌',5]],[['🐱 🐱',12],['🐱 🐶',16]],[['🎁 🎁',16],['🎁 🎄',20],['🎄 ⛄',18]],[['🐱 🐶',18],['🐶 🐰',14],['🐱 🐰',10]],[['🍎 🍎 🍐',16],['🍎 🍐 🍐',14],['🍐 🍉',13]]];
const weightExplain=['Apple = 3; banana = 5 − 3 = 2 kg.','Cat = 6; dog = 16 − 6 = 10 kg.','Gift = 8; tree = 12; snowman = 6 kg.','All three weigh 21 kg; rabbit = 21 − 18 = 3 kg.','Apple = 6; pear = 4; watermelon = 9; total = 19 kg.'];
const memories=[['🎄','⭐','🔔','🎁','⛄','🦌'],['🎄','🎁','🎄','🔔','⭐','🎄','⛄','🎄','🦌'],['3','7','2','5','9','1','8','4','6'],['4','8','6','1','9','3','2','5','7'],['3','4','2','1','6','9','7','8','5']];
const miniCats=['Bible','Christmas','Movies','Food','Sports','Animals','Everyday Life'];
const draw=[["Noah's Ark","Burning Bush","Tower of Babel"],["Snow globe","Gingerbread house","Santa's sleigh"],["Titanic","Finding Nemo","Jurassic Park"],["Bubble tea","Hotpot","Chocolate fountain"],["Bowling","Figure skating","Synchronized swimming"],["Kangaroo","Octopus","Chameleon"],["Washing machine","Traffic jam","Robot vacuum"]];
const act=[["Jonah and the big fish","David and Goliath","The walls of Jericho falling down"],["Wrapping a present","Santa stuck in a chimney","Reindeer pulling Santa's sleigh"],["Spider-Man","Titanic","The Lion King"],["Eating spicy noodles","Making pizza together","A chaotic restaurant kitchen"],["Weightlifting","Playing doubles tennis","A soccer match"],["Penguin","Kangaroo and its baby","Monkeys stealing food"],["Killing a cockroach","Assembling IKEA furniture","Being stuck in a crowded elevator"]];
const key='cool-christmas-game-v1';
const fresh=()=>({names:['Team A','Team B','Team C'],game:0,ledger:{},chooser:0,active:null,show:false,mem:0,cat:'Christmas',started:false,order:[]});
let s=fresh();try{const saved=JSON.parse(localStorage.getItem(key));if(saved&&Array.isArray(saved.names)&&saved.names.length===3&&saved.ledger&&Number.isInteger(saved.game)&&saved.game>=0&&saved.game<=3)s={...s,...saved};}catch(e){}
const app=document.getElementById('app');
const esc=x=>String(x).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const count=(g=s.game)=>Object.keys(s.ledger).filter(k=>k.startsWith(g+'-')).length;
const total=(j,g=null)=>Object.entries(s.ledger).reduce((a,[k,r])=>a+(g===null||k.startsWith(g+'-')?r[j]:0),0);
const maxTeam=g=>{const a=s.names.map((_,j)=>total(j,g));const m=Math.max(...a);return a.filter(v=>v===m).length===1?a.indexOf(m):null};
const fmt=n=>n.toLocaleString('en-CA');
const save=()=>{try{localStorage.setItem(key,JSON.stringify(s));}catch(e){}};
function btn(label,action,cls='',disabled=false,attrs=''){return `<button type="button" class="${cls}" data-action="${action}" ${disabled?'disabled':''} ${attrs}>${label}</button>`}
function select(values,current,id,disabled=false){return `<select id="${id}" aria-label="${id==='chooser'?'Starting team':'Category'}" ${disabled?'disabled':''}>${values.map(([v,l])=>`<option value="${esc(v)}" ${String(v)===String(current)?'selected':''}>${esc(l)}</option>`).join('')}</select>`}
function scale(w){return `<svg role="img" aria-label="${esc(w[0])} weighs ${w[1]} kilograms" viewBox="0 0 320 88"><path d="M160 22 L135 80 H185 Z" fill="#9bb7a5"/><line x1="65" y1="20" x2="255" y2="20" stroke="#e8d6b0" stroke-width="3"/><circle cx="160" cy="20" r="4" fill="#f3d8a1"/>${[65,255].map(x=>`<path d="M${x} 20 L${x-54} 65 H${x+54} Z" fill="none" stroke="#9bb7a5"/><path d="M${x-56} 65 Q${x} 88 ${x+56} 65 Z" fill="#9bb7a5"/>`).join('')}<rect x="8" y="31" width="114" height="34" rx="4" fill="#fff5de"/><text x="65" y="55" text-anchor="middle" font-size="21">${w[0]}</text><rect x="211" y="33" width="88" height="32" rx="4" fill="#fff5de"/><text x="255" y="55" font-size="17" font-weight="bold" text-anchor="middle" fill="#163b2c">${w[1]} kg</text></svg>`}
function memoryGrid(i){return `<div class="memory">${memories[i].map(v=>`<div>${esc(v)}</div>`).join('')}</div>`}
function jeopardy(){let n=count();let a=s.active;let out=`<div class="section-head"><h2>01 / Jeopardy</h2><small>${n}/12 rounds</small></div><div class="chooser"><div><small>TEAM CHOOSING THE NEXT TILE</small><br>${n===0&&!a?select(s.names.map((v,j)=>[j,v]),s.chooser,'chooser'):`<strong>${esc(s.names[s.chooser])}</strong>`}</div><small>Any category · Any point value</small></div><div class="board" aria-label="Jeopardy board">${cats.map((c,j)=>`<div class="category"><span aria-hidden="true">${icons[j]}</span>${c}</div>`).join('')}${[100,200,300,400,500].map((p,i)=>cats.map((c,j)=>{const used=Object.hasOwn(s.ledger,`0-${j}-${i}`);return btn(used?'✓':p,'tile','tile'+(used?' used':''),used||!!a||n>=12,`data-c="${j}" data-i="${i}" aria-label="${esc(c)} ${p}${used?', played':''}"`)}).join('')).join('')}</div>`;
if(a){let {c,i}=a;let body='';if(c===5&&s.mem<2){body=s.mem===0?`<div class="question">Memorize the board in 10 seconds.</div><p class="center muted">No writing or photos.</p>${btn('Show memory board','memory-show','primary wide')}`:`<p class="center muted">MEMORIZE!</p>${memoryGrid(i)}${btn('Hide board &amp; reveal question','memory-hide','primary wide')}`;}else{if(c===3)body+=`<p class="center muted">Identical objects have identical weights.</p><div class="scales">${weights[i].map(scale).join('')}</div>`;body+=`<div class="question">${esc(questions[c][i][0])}</div>`;if(s.show){body+=`<div class="answer">${esc(questions[c][i][1])}</div>${c===3?`<p class="center muted">${weightExplain[i]}</p>`:''}${c===5?memoryGrid(i):''}<p class="muted">Who answered correctly first?</p><div class="award">${s.names.map((name,j)=>btn(`${esc(name)} <span>+${(i+1)*100}</span>`,'jeopardy-award','',false,`data-j="${j}"`)).join('')}${btn('Nobody answered correctly','jeopardy-award','outline',false,'data-j="-1"')}</div>`;}else body+=btn('Reveal answer','reveal','primary wide');}out+=`<section class="panel" id="active-panel"><div class="panel-head"><strong>${cats[c]} · ${(i+1)*100} pts</strong>${btn('×','close','outline',false,'aria-label="Close question"')}</div>${body}</section>`;}
return out+btn(n===12?'Continue to Pictionary':'End Jeopardy / continue to Pictionary','next',n===12?'primary wide':'outline wide',!!a||n===0);}
function mini(){const g=s.game,n=count(),title=g===1?'Pictionary':'Charades',formats=g===1?['Easy','Medium','Hard']:['Solo','Duo','Reverse'];let out=`<div class="section-head"><h2>0${g+1} / ${title}</h2><small>${n}/3 rounds</small></div><div class="mini-grid">${formats.map((v,i)=>`<div class="mini ${n===i?'current':''}"><strong>${n>i?'✓ ':''}Round ${i+1}</strong>${v}</div>`).join('')}</div>`;if(n>=3)return out+`<div class="panel center" style="margin-top:16px"><h2>Game complete!</h2>${btn(g===1?'Continue to Charades':'Reveal overall winner','next','primary wide')}</div>`;
const w=maxTeam(g-1);out+=`<div class="chooser" style="margin-top:16px"><div><small>${w===null?'Choose a category':esc(s.names[w])+' chooses the category'}</small></div>${select(miniCats.map(c=>[c,c]),s.cat,'category',n>0)}</div><section class="panel center"><small>ROUND ${n+1} · ${g===1?formats[n]:['One actor','Two actors','Everyone acts except one guesser'][n]}</small>${s.show?`<div class="question">${esc((g===1?draw:act)[miniCats.indexOf(s.cat)][n])}</div>`:`<div class="gift">🎁</div><h2>Secret prompt</h2>`}<p class="notice">Show only to the representatives. Hide before the guessing begins.</p>${btn(s.show?'Hide prompt':'Reveal to representatives','secret','outline wide')}</section>`;if(s.started)out+=`<p class="muted">Select teams in the order they guessed correctly.</p><div class="award">${s.names.map((v,j)=>{let k=s.order.indexOf(j);return btn(`${k>=0?'✓ ':'○ '}${esc(v)} <span>+${k>=0?[500,300,100][k]:0}</span>`,'order',k>=0?'selected':'',false,`data-j="${j}" aria-pressed="${k>=0}"`)}).join('')}</div>${btn('Save scores','mini-save','primary wide')}`;return out;}
function final(){const rank=s.names.map((n,j)=>({n,p:total(j)})).sort((a,b)=>b.p-a.p),tie=rank.filter(r=>r.p===rank[0].p).length>1;return `<div class="panel center"><div class="trophy">🏆</div><small>CHRISTMAS GAME NIGHT CHAMPION</small><div class="question">${tie?"It's a tie!":esc(rank[0].n)+' wins!'}</div><div class="ranking">${rank.map((r,i)=>`<div class="row"><span>${i+1}. ${esc(r.n)}</span><strong>${fmt(r.p)} pts</strong></div>`).join('')}</div>${tie?'<p class="notice">Use a sudden-death question to determine the winner if desired.</p>':''}${btn('Copy final results','copy','outline wide')}<p id="copy-status" aria-live="polite" class="notice"></p></div>`}
function render(){app.innerHTML=`<section class="scores" aria-label="Cumulative scores">${s.names.map((n,j)=>`<div class="score"><label class="sr-only" for="team${j}">Team ${j+1} name</label><input id="team${j}" data-team="${j}" maxlength="40" value="${esc(n)}"><strong>${fmt(total(j))}</strong><small>POINTS</small></div>`).join('')}</section><nav class="steps" aria-label="Game progress">${['Jeopardy','Pictionary','Charades'].map((n,j)=>`<div class="step ${s.game>=j?'on':''}">${s.game>j?'✓ ':''}${n}</div>`).join('')}</nav>${s.game===0?jeopardy():s.game<3?mini():final()}`;save()}
app.addEventListener('input',e=>{if(e.target.matches('[data-team]')){s.names[Number(e.target.dataset.team)]=e.target.value;save()}});
app.addEventListener('change',e=>{if(e.target.matches('[data-team]')){const j=Number(e.target.dataset.team);s.names[j]=e.target.value.trim()||`Team ${'ABC'[j]}`;render()}else if(e.target.id==='chooser'){s.chooser=Number(e.target.value);save()}else if(e.target.id==='category'){s.cat=e.target.value;render()}});
document.addEventListener('click',async e=>{const b=e.target.closest('button[data-action]');if(!b||b.disabled)return;const a=b.dataset.action;let scroll=false;const focusSel=`button[data-action="${a}"]`+['c','i','j'].filter(k=>b.dataset[k]!==undefined).map(k=>`[data-${k}="${b.dataset[k]}"]`).join('');switch(a){case 'tile':s.active={c:Number(b.dataset.c),i:Number(b.dataset.i)};s.show=false;s.mem=0;scroll=true;break;case 'close':s.active=null;s.show=false;s.mem=0;break;case 'memory-show':s.mem=1;scroll=true;break;case 'memory-hide':s.mem=2;scroll=true;break;case 'reveal':s.show=true;scroll=true;break;case 'jeopardy-award':{if(!s.active||!s.show)return;const j=Number(b.dataset.j),{c,i}=s.active;s.ledger[`0-${c}-${i}`]=s.names.map((_,k)=>k===j?(i+1)*100:0);s.chooser=j>=0?j:(s.chooser+1)%3;s.active=null;s.show=false;s.mem=0;break}case 'secret':s.show=!s.show;s.started=true;break;case 'order':{let j=Number(b.dataset.j);s.order=s.order.includes(j)?s.order.filter(k=>k!==j):[...s.order,j];break}case 'mini-save':{if(!s.started||count()>=3)return;s.ledger[`${s.game}-${count()}`]=s.names.map((_,j)=>s.order.includes(j)?[500,300,100][s.order.indexOf(j)]:0);s.show=false;s.started=false;s.order=[];break}case 'next':if(s.game===0&&(s.active||count()===0))return;if(s.game===0&&count()<12&&!confirm('End Jeopardy before all 12 rounds are played?'))return;if(s.game>0&&count()<3)return;s.game++;s.show=false;s.started=false;s.order=[];s.active=null;s.cat=s.game===2?'Movies':'Christmas';break;case 'reset':if(!confirm('Reset all three games and scores?'))return;s=fresh();break;case 'copy':{const text=s.names.map((n,j)=>({n,p:total(j)})).sort((a,b)=>b.p-a.p).map(r=>`${r.n}: ${r.p} points`).join('\n');try{await navigator.clipboard.writeText(text);document.getElementById('copy-status').textContent='Results copied.'}catch(e){document.getElementById('copy-status').textContent='Copy unavailable. Select the results above to copy manually.'}return}default:return}render();[focusSel,'#active-panel .primary','#active-panel [data-action=jeopardy-award]','#app button'].flatMap(q=>[...document.querySelectorAll(q)]).find(x=>!x.disabled)?.focus({preventScroll:true});if(scroll)document.getElementById('active-panel')?.scrollIntoView({block:'nearest'});});
render();
</script></body></html>

```

## Deployment

Create a GitHub repository and upload `index.html` to its root. In Settings → Pages, select Deploy from a branch, then choose the `main` branch and `/ (root)` and save. Use the URL GitHub displays. No environment variables or build command are needed. A normal public repository works for GitHub Pages; private repository support depends on the account plan. Do not assume a Pages site is private just because its source repository is private.
