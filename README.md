# nature-surveillance
Mechanism Model of Natural Surveillance Activation Based on Visibility-Oriented Street Environmental Elements
[surveillance.html](https://github.com/user-attachments/files/27539791/surveillance.html)
<style>
h2.sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0,0,0,0)}
.fw{padding:8px 0 4px;font-family:var(--font-sans)}
.fw-title{font-size:13px;font-weight:500;color:var(--color-text-primary);text-align:center;margin-bottom:10px}
.legend{display:flex;justify-content:center;gap:14px;flex-wrap:wrap;margin-bottom:10px}
.leg{display:flex;align-items:center;gap:4px;font-size:10px;color:var(--color-text-secondary)}
.leg-d{width:9px;height:9px;border-radius:50%}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.col-hdr{font-size:10px;font-weight:500;color:var(--color-text-secondary);text-align:center;padding:4px 2px 6px;border-bottom:2px solid;margin-bottom:8px;line-height:1.4}
.hdr-0{border-color:#185FA5}.hdr-1{border-color:#0F6E56}.hdr-2{border-color:#BA7517}.hdr-3{border-color:#534AB7}
.nd{display:block;width:100%;text-align:center;padding:7px 4px;border-radius:6px;cursor:pointer;font-size:11px;font-weight:500;line-height:1.35;border:0.5px solid var(--color-border-secondary);background:var(--color-background-secondary);color:var(--color-text-primary);margin-bottom:6px;transition:background .15s,color .15s,opacity .15s,border-color .15s;box-sizing:border-box}
.nd-s{display:block;font-size:10px;font-weight:400;color:var(--color-text-secondary);margin-top:1px}
.nd:hover:not(.dim){opacity:.82}
.nd.dim{opacity:.14}
.nd.a0{background:#185FA5;border-color:#185FA5;color:#E6F1FB}.nd.a0 .nd-s{color:#85B7EB}
.nd.a1{background:#0F6E56;border-color:#0F6E56;color:#E1F5EE}.nd.a1 .nd-s{color:#5DCAA5}
.nd.a2{background:#BA7517;border-color:#BA7517;color:#FAEEDA}.nd.a2 .nd-s{color:#FAC775}
.nd.a3{background:#534AB7;border-color:#534AB7;color:#EEEDFE}.nd.a3 .nd-s{color:#AFA9EC}
@media(prefers-color-scheme:dark){
  .nd.a0{background:#0C447C;border-color:#378ADD;color:#B5D4F4}.nd.a0 .nd-s{color:#85B7EB}
  .nd.a1{background:#085041;border-color:#1D9E75;color:#9FE1CB}.nd.a1 .nd-s{color:#5DCAA5}
  .nd.a2{background:#633806;border-color:#BA7517;color:#FAC775}.nd.a2 .nd-s{color:#EF9F27}
  .nd.a3{background:#3C3489;border-color:#7F77DD;color:#CECBF6}.nd.a3 .nd-s{color:#AFA9EC}
}
.wrap{position:relative}
#svg-ov{position:absolute;top:0;left:0;pointer-events:none;overflow:visible}
.info-bar{min-height:26px;font-size:11px;color:var(--color-text-secondary);text-align:center;padding:6px 8px;border-top:1px solid var(--color-border-tertiary);margin-top:6px;line-height:1.5}
</style>
<h2 class="sr-only">자연감시 활성화 메커니즘: 물리적 환경 요소부터 자연감시 속성까지 4단계 경로를 보여주는 인터랙티브 다이어그램</h2>
<div class="fw">
  <div class="fw-title">Natural surveillance activation mechanism</div>
  <div class="legend">
    <div class="leg"><div class="leg-d" style="background:#185FA5"></div>Physical elements</div>
    <div class="leg"><div class="leg-d" style="background:#0F6E56"></div>Visibility</div>
    <div class="leg"><div class="leg-d" style="background:#BA7517"></div>Activation strategy</div>
    <div class="leg"><div class="leg-d" style="background:#534AB7"></div>Natural surveillance</div>
  </div>
  <div class="wrap" id="fw-wrap">
    <svg id="svg-ov"></svg>
    <div class="grid">
      <div data-col="0">
        <div class="col-hdr hdr-0">Physical<br>environmental<br>elements</div>
        <button class="nd" data-id="p1" data-col="0" onclick="activate(this)">Public facilities</button>
        <button class="nd" data-id="p2" data-col="0" onclick="activate(this)">Block layout</button>
        <button class="nd" data-id="p3" data-col="0" onclick="activate(this)">Mixed-use space</button>
        <button class="nd" data-id="p4" data-col="0" onclick="activate(this)">Windows</button>
        <button class="nd" data-id="p5" data-col="0" onclick="activate(this)">Lighting</button>
        <button class="nd" data-id="p6" data-col="0" onclick="activate(this)">Balconies</button>
        <button class="nd" data-id="p7" data-col="0" onclick="activate(this)">Barriers</button>
        <button class="nd" data-id="p8" data-col="0" onclick="activate(this)">Roads</button>
        <button class="nd" data-id="p9" data-col="0" onclick="activate(this)">Entrances</button>
      </div>
      <div data-col="1">
        <div class="col-hdr hdr-1">Visibility<br>characteristics</div>
        <button class="nd" data-id="v1" data-col="1" onclick="activate(this)">Openness</button>
        <button class="nd" data-id="v2" data-col="1" onclick="activate(this)">Connectivity</button>
        <button class="nd" data-id="v3" data-col="1" onclick="activate(this)">Dynamism</button>
        <button class="nd" data-id="v4" data-col="1" onclick="activate(this)">Proximity</button>
        <button class="nd" data-id="v5" data-col="1" onclick="activate(this)">Stability</button>
      </div>
      <div data-col="2">
        <div class="col-hdr hdr-2">Activation<br>strategy</div>
        <button class="nd" data-id="a1" data-col="2" onclick="activate(this)">Elimination / Blurring</button>
        <button class="nd" data-id="a2" data-col="2" onclick="activate(this)">Arrangement / Repetition</button>
        <button class="nd" data-id="a3" data-col="2" onclick="activate(this)">Overlapping / Intersection</button>
        <button class="nd" data-id="a4" data-col="2" onclick="activate(this)">Regulation / Transformation</button>
        <button class="nd" data-id="a5" data-col="2" onclick="activate(this)">Control / Balance</button>
      </div>
      <div data-col="3">
        <div class="col-hdr hdr-3">Natural<br>surveillance</div>
        <button class="nd" data-id="s1" data-col="3" onclick="activate(this)">Naturalness</button>
        <button class="nd" data-id="s2" data-col="3" onclick="activate(this)">Deterrence</button>
        <button class="nd" data-id="s3" data-col="3" onclick="activate(this)">Penetrability</button>
        <button class="nd" data-id="s4" data-col="3" onclick="activate(this)">Continuity</button>
      </div>
    </div>
  </div>
  <div class="info-bar" id="info-bar">Click any node to trace its connections through the mechanism</div>
</div>
<script>
const CONNS=[
  // Physical elements -> Visibility characteristics (fw:true 表示第一层级连接)
  {f:'p1',t:'v1',cs:['A','E','H'],fw:true},
  {f:'p1',t:'v2',cs:['A','H'],fw:true},
  {f:'p1',t:'v4',cs:['E'],fw:true},
  {f:'p2',t:'v1',cs:['C'],fw:true},
  {f:'p2',t:'v2',cs:['D','F'],fw:true},
  {f:'p2',t:'v3',cs:['F'],fw:true},
  {f:'p2',t:'v4',cs:['D'],fw:true},
  {f:'p2',t:'v5',cs:['C'],fw:true},
  {f:'p3',t:'v1',cs:['A','E'],fw:true},
  {f:'p3',t:'v2',cs:['A'],fw:true},
  {f:'p3',t:'v4',cs:['E'],fw:true},
  {f:'p4',t:'v1',cs:['C'],fw:true},
  {f:'p4',t:'v2',cs:['B','F'],fw:true},
  {f:'p4',t:'v3',cs:['F'],fw:true},
  {f:'p4',t:'v4',cs:['B'],fw:true},
  {f:'p4',t:'v5',cs:['C'],fw:true},
  {f:'p5',t:'v2',cs:['G','H'],fw:true},
  {f:'p5',t:'v3',cs:['G','H'],fw:true},
  {f:'p6',t:'v2',cs:['B'],fw:true},
  {f:'p6',t:'v4',cs:['B'],fw:true},
  {f:'p7',t:'v1',cs:['C'],fw:true},
  {f:'p7',t:'v5',cs:['C'],fw:true},
  {f:'p8',t:'v2',cs:['D'],fw:true},
  {f:'p8',t:'v4',cs:['D'],fw:true},
  {f:'p9',t:'v2',cs:['G'],fw:true},
  {f:'p9',t:'v3',cs:['G'],fw:true},
  
  // Visibility characteristics -> Activation strategy
  {f:'v1',t:'a1',cs:['A','C','E','H']},
  {f:'v2',t:'a2',cs:['A','B','D','F','G','H']},
  {f:'v3',t:'a4',cs:['F','G']},
  {f:'v4',t:'a3',cs:['B','D','E']},
  {f:'v5',t:'a5',cs:['C']},
  
  // Activation strategy -> Natural surveillance
  {f:'a1',t:'s1',cs:['A','C','H']},
  {f:'a1',t:'s2',cs:['E']},
  {f:'a2',t:'s1',cs:['D']},
  {f:'a2',t:'s2',cs:['B']},
  {f:'a2',t:'s3',cs:['A','F']},
  {f:'a2',t:'s4',cs:['G','H']},
  {f:'a3',t:'s1',cs:['E']},
  {f:'a3',t:'s3',cs:['B','D']},
  {f:'a4',t:'s2',cs:['F','G']},
  {f:'a5',t:'s4',cs:['C']}
];
const CC=['#185FA5','#0F6E56','#BA7517','#534AB7'];
const CA=['a0','a1','a2','a3'];
function ci(id){return{p:0,v:1,a:2,s:3}[id[0]];}
let activeId=null;
function rc(id){
  const el=document.querySelector(`[data-id="${id}"]`);
  const wrap=document.getElementById('fw-wrap');
  if(!el||!wrap)return null;
  const wr=wrap.getBoundingClientRect();
  const er=el.getBoundingClientRect();
  return{rx:er.right-wr.left,lx:er.left-wr.left,y:er.top-wr.top+er.height/2};
}
function draw(hid){
  const svg=document.getElementById('svg-ov');
  const wrap=document.getElementById('fw-wrap');
  if(!wrap)return;
  svg.setAttribute('width',wrap.offsetWidth);
  svg.setAttribute('height',wrap.offsetHeight);
  svg.innerHTML='';
  CONNS.forEach(c=>{
    const f=rc(c.f),t=rc(c.t);
    if(!f||!t)return;
    const x1=f.rx,y1=f.y,x2=t.lx,y2=t.y,mx=(x1+x2)/2;
    let op=c.fw?0.1:0.18,sw='1',stroke=CC[ci(c.f)];
    let isHi=false;
    if(hid){
      if(c.f===hid||c.t===hid){isHi=true;op=c.fw?0.4:0.85;sw='2.2';}
      else{op=0.03;}
    }
    const p=document.createElementNS('http://www.w3.org/2000/svg','path');
    p.setAttribute('d',`M${x1},${y1} C${mx},${y1} ${mx},${y2} ${x2},${y2}`);
    p.setAttribute('fill','none');
    p.setAttribute('stroke',stroke);
    p.setAttribute('stroke-width',sw);
    p.setAttribute('opacity',op);
    if(c.fw)p.setAttribute('stroke-dasharray','3 3');
    svg.appendChild(p);
    if(isHi&&c.cs&&c.cs.length>0){
      const tx=document.createElementNS('http://www.w3.org/2000/svg','text');
      const lx=(x1+x2)/2,ly=(y1+y2)/2;
      tx.setAttribute('x',lx);tx.setAttribute('y',ly-5);
      tx.setAttribute('text-anchor','middle');tx.setAttribute('font-size','9');
      tx.setAttribute('fill',stroke);tx.setAttribute('font-weight','600');
      tx.setAttribute('font-family','var(--font-sans,sans-serif)');
      tx.textContent=c.cs.join(' ');
      svg.appendChild(tx);
    }
  });
}
function getLabel(id){
  const el=document.querySelector(`[data-id="${id}"]`);
  if(!el)return id;
  return el.childNodes[0]?el.childNodes[0].textContent.trim():id;
}
function activate(el){
  const id=el.dataset.id;
  if(activeId===id){
    activeId=null;
    document.querySelectorAll('.nd').forEach(n=>n.classList.remove(...CA,'dim'));
    draw(null);
    document.getElementById('info-bar').textContent='Click any node to trace its connections through the mechanism';
    return;
  }
  activeId=id;
  const connected=new Set([id]);
  CONNS.filter(c=>c.f===id).forEach(c=>connected.add(c.t));
  CONNS.filter(c=>c.t===id).forEach(c=>connected.add(c.f));
  document.querySelectorAll('.nd').forEach(n=>{
    n.classList.remove(...CA,'dim');
    const nid=n.dataset.id;
    if(connected.has(nid))n.classList.add(CA[ci(nid)]);
    else n.classList.add('dim');
  });
  draw(id);
  const fwd=CONNS.filter(c=>c.f===id&&c.cs&&c.cs.length>0);
  const bk=CONNS.filter(c=>c.t===id&&c.cs&&c.cs.length>0);
  const allC=[...new Set([...fwd.flatMap(c=>c.cs),...bk.flatMap(c=>c.cs)])];
  const bar=document.getElementById('info-bar');
  if(allC.length>0)bar.textContent=`${getLabel(id)} — empirical evidence: cases ${allC.join(', ')} (Table 7)`;
  else bar.textContent=`${getLabel(id)} — analytical framework element (Table 6)`;
}
setTimeout(()=>{draw(null);window.addEventListener('resize',()=>draw(activeId));},160);
</script>
