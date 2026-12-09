# <!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#ffe4ef">
<title>My Little Surprise 🎁</title>
<style>
:root{--r:#ec4899;--t:#6b2d4a;--m:#a8688a}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;font:16px/1.5 'Noto Sans Thai','Sarabun',system-ui,sans-serif;color:var(--t);background:linear-gradient(160deg,#fff0f6,#ffe0ee 50%,#f3e5ff);min-height:100vh}
body.lock{overflow:hidden}
header{text-align:center;padding:12px 12px 4px;font-weight:700;font-size:21px;color:var(--r);letter-spacing:.3px}
#pv{position:sticky;top:0;z-index:5;background:#fff0f6ee;padding:0 8px 8px;text-align:center;backdrop-filter:blur(6px)}
#stage{height:36vh;min-height:190px;cursor:pointer}
svg{width:100%;height:100%;overflow:visible}
.btn{border:0;border-radius:999px;padding:10px 18px;background:var(--r);color:#fff;font:inherit;font-weight:600;box-shadow:0 4px 12px #ec489944}
.btn.s{background:#fff;color:var(--r);border:2px solid #fbcfe8;box-shadow:none}
.tabs{display:flex;gap:6px;padding:8px 10px;overflow-x:auto}
.tabs button{flex:1;white-space:nowrap;border:0;border-radius:14px;padding:9px 8px;background:#ffffff88;color:var(--m);font:inherit;font-weight:600}
.tabs .on{background:#fff;color:var(--r);box-shadow:0 2px 8px #ec489933}
.pn{display:none;margin:0 10px 40px;padding:14px;background:#ffffffcc;border-radius:22px;box-shadow:0 6px 24px #ec489922}
.pn.on{display:block}
h3{margin:16px 0 8px;font-size:15px;color:var(--m)}h3:first-child{margin-top:0}
.row{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.chip{border:2px solid #fbcfe8;background:#fff;border-radius:999px;padding:7px 13px;font:inherit;color:var(--t)}
.chip.on{background:var(--r);border-color:var(--r);color:#fff}
.sw{width:38px;height:38px;border-radius:50%;border:3px solid #fff;box-shadow:0 0 0 2px #fbcfe8;padding:0}
.sw.on{box-shadow:0 0 0 3px var(--r)}
input[type=color]{width:38px;height:38px;border:0;padding:0;background:none}
input[type=text],textarea{width:100%;border:2px solid #fbcfe8;border-radius:14px;padding:10px 12px;font:inherit;color:var(--t);background:#fff;margin-bottom:10px}
textarea{min-height:96px;resize:vertical}
canvas#qrc{display:block;margin:6px auto;max-width:100%;border-radius:12px;background:#fff;padding:0}
.note{font-size:13px;color:var(--m);margin:8px 0 0}
#view{position:fixed;inset:0;z-index:20;overflow:auto;background:radial-gradient(circle at 50% 18%,#fff5f9,#ffd9e8 60%,#ead7ff);text-align:center;padding:16px 16px 48px}
#view[hidden],[hidden]{display:none!important}
#bk{position:absolute;left:12px;top:12px;padding:7px 14px;font-size:14px}
#vTo{margin:52px 0 0;font-size:24px;color:var(--r)}
#vSt{height:46vh;min-height:240px;max-width:420px;margin:0 auto;cursor:pointer}
#vSt svg:not(.open){animation:fl 2.4s ease-in-out infinite}
@keyframes fl{50%{transform:translateY(-8px) rotate(1.2deg)}}
.fl,.ld{transform-box:fill-box;transform-origin:center;transition:transform 1s cubic-bezier(.3,1.35,.5,1)}
.open .ld{transform:translate(48px,-115px) rotate(20deg)}
.open .fl{transform:translateY(-100px);transition-delay:.25s}
#vH{color:var(--m);animation:pulse 1.6s infinite}
@keyframes pulse{50%{opacity:.4}}
#card{max-width:420px;margin:8px auto 0;padding:22px 20px;border-radius:26px;background:#fff;box-shadow:0 10px 36px #ec489940;text-align:left;animation:rise .9s both}
@keyframes rise{from{transform:translateY(40px);opacity:0}}
#cTo{font-weight:700;color:var(--r)}#cMs{white-space:pre-wrap;margin:8px 0;font-size:18px}#cFr{text-align:right;color:var(--m)}#cSt{font-size:26px;text-align:right}
#sec h4{margin:14px 0 6px;color:var(--m)}
.sbox{position:relative;border-radius:16px;background:#fff0f6;border:2px dashed #f9a8d4;overflow:hidden;min-height:90px}
#scT{padding:20px 16px;white-space:pre-wrap;font-size:17px;text-align:center}
#scc{position:absolute;inset:0;width:100%;height:100%;touch-action:none;transition:opacity .6s}
.lnk{background:none;border:0;color:var(--m);text-decoration:underline;font:inherit;font-size:13px;padding:6px}
.hr{position:fixed;bottom:28%;z-index:30;font-size:24px;pointer-events:none;animation:up 2.4s ease-out forwards}
@keyframes up{to{transform:translate(var(--x),-55vh) scale(1.5);opacity:0}}
#toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:#6b2d4a;color:#fff;padding:9px 18px;border-radius:999px;z-index:50;font-size:14px;opacity:0;transition:opacity .3s;pointer-events:none}
#toast.on{opacity:1}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div id="app">
<header>🎁 My Little Surprise</header>
<div id="pv"><div id="stage"></div><button class="btn" id="try">▶ ดูแบบที่แฟนจะเห็น</button></div>
<nav class="tabs"><button class="on">🎁 กล่อง</button><button>🌸 ตกแต่ง</button><button>💌 ข้อความ</button><button>🔗 แชร์</button></nav>
<div class="pn on"><h3>สีกล่อง</h3><div class="row" id="cSw"></div><h3>รูปทรงกล่อง</h3><div class="row" id="shC"></div></div>
<div class="pn"><h3>ดอกไม้</h3><div class="row" id="flC"></div><h3>โบว์</h3><div class="row" id="bwC"></div><h3>สีโบว์</h3><div class="row" id="bcSw"></div><h3>กระดาษห่อ</h3><div class="row" id="ppC"></div><h3>สติกเกอร์ (เลือกได้ 4)</h3><div class="row" id="stC"></div></div>
<div class="pn"><h3>ถึง</h3><input type="text" id="iTo" maxlength="60" placeholder="ชื่อคนที่รัก"><h3>ข้อความ</h3><textarea id="iMs" maxlength="1000" placeholder="เขียนข้อความหวาน ๆ ถึงเธอ..."></textarea><h3>จาก</h3><input type="text" id="iFr" maxlength="60" placeholder="ชื่อของคุณ"><h3>🤫 Secret Message (ต้องขูดถึงจะเห็น)</h3><textarea id="iSc" maxlength="500" placeholder="ความลับที่อยากบอกเธอ..."></textarea></div>
<div class="pn"><h3>ลิงก์ของขวัญ</h3><input type="text" id="lnk" readonly><div class="row"><button class="btn" id="cp">📋 คัดลอกลิงก์</button><button class="btn s" id="shr">📤 แชร์</button></div><h3>QR Code</h3><canvas id="qrc"></canvas><div class="row" style="justify-content:center"><button class="btn s" id="dl">⬇ บันทึกรูป QR</button></div><p class="note" id="nt"></p><p class="note">ข้อมูลของขวัญทั้งหมดถูกเก็บไว้ในลิงก์ ไม่มีเซิร์ฟเวอร์ ใครมีลิงก์ก็เปิดได้ (ข้อความลับไม่ได้เข้ารหัส)</p></div>
</div>
<div id="view" hidden>
<button class="btn s" id="bk"></button>
<h2 id="vTo"></h2><div id="vSt"></div><p id="vH">👆 แตะกล่องเพื่อเปิดของขวัญ</p>
<div id="card" hidden><div id="cTo"></div><p id="cMs"></p><div id="cFr"></div><div id="cSt"></div>
<div id="sec" hidden><h4>🤫 Secret Message</h4><div class="sbox"><div id="scT"></div><canvas id="scc"></canvas></div><button class="lnk" id="skp">แตะเพื่อเปิดทันที</button></div>
<div style="text-align:center;margin-top:14px"><button class="btn s" id="rp">🔁 เปิดอีกครั้ง</button></div></div>
</div>
<div id="toast"></div>
<script>
'use strict';
const $=id=>document.getElementById(id);
/* ---------- QR encoder (byte mode, ECC M→L, auto version) ---------- */
function qr(text){
const D=[...new TextEncoder().encode(text)];
const EC=[[7,10,15,20,26,18,20,24,30,18,20,24,26,30,22,24,28,30,28,28,28,28,30,30,26,28,30,30,30,30,30,30,30,30,30,30,30,30,30,30],[10,16,26,18,24,16,18,22,22,26,30,22,22,24,24,28,28,26,26,26,26,28,28,28,28,28,28,28,28,28,28,28,28,28,28,28,28,28,28,28]];
const NB=[[1,1,1,1,1,2,2,2,2,4,4,4,4,4,6,6,6,6,7,8,8,9,9,10,12,12,12,13,14,15,16,17,18,19,19,20,21,22,24,25],[1,1,1,2,2,4,4,4,5,5,5,8,9,9,10,10,11,13,14,16,17,17,18,20,21,23,25,26,28,29,31,33,35,37,38,40,43,45,47,49]];
const raw=v=>{let r=(16*v+128)*v+64;if(v>=2){const a=Math.floor(v/7)+2;r-=(25*a-10)*a-55;if(v>=7)r-=36}return r};
let v=0,e=0;
outer:for(const k of[1,0])for(let i=1;i<=40;i++)if(((raw(i)>>3)-EC[k][i-1]*NB[k][i-1])*8>=12+8*D.length+(i<10?0:8)){v=i;e=k;break outer}
if(!v)throw new Error('too long');
const B=[],P=(x,n)=>{for(let i=n-1;i>=0;i--)B.push((x>>>i)&1)};
P(4,4);P(D.length,v<10?8:16);D.forEach(x=>P(x,8));
const cap=((raw(v)>>3)-EC[e][v-1]*NB[e][v-1])*8;
P(0,Math.min(4,cap-B.length));while(B.length%8)B.push(0);
for(let p=0xEC;B.length<cap;p^=0xFD)P(p,8);
const cw=[];for(let i=0;i<B.length;i+=8)cw.push(parseInt(B.slice(i,i+8).join(''),2));
const mul=(x,y)=>{let z=0;for(let i=7;i>=0;i--){z=(z<<1)^((z>>>7)*0x11D);z^=((y>>>i)&1)*x}return z};
const nb=NB[e][v-1],el=EC[e][v-1];
const dv=Array(el).fill(0);dv[el-1]=1;
for(let i=0,r=1;i<el;i++){for(let j=0;j<el;j++){dv[j]=mul(dv[j],r);if(j+1<el)dv[j]^=dv[j+1]}r=mul(r,2)}
const rsr=d=>{const r=dv.map(()=>0);for(const b of d){const f=b^r.shift();r.push(0);dv.forEach((c,i)=>r[i]^=mul(c,f))}return r};
const rc=raw(v)>>3,ns=nb-rc%nb,sl=Math.floor(rc/nb),bl=[];
for(let i=0,k=0;i<nb;i++){const d=cw.slice(k,k+sl-el+(i<ns?0:1));k+=d.length;const r=rsr(d);if(i<ns)d.push(0);bl.push(d.concat(r))}
const out=[];for(let i=0;i<bl[0].length;i++)bl.forEach((b,j)=>{if(i!=sl-el||j>=ns)out.push(b[i])});
const N=v*4+17,M=[],F=[];
for(let i=0;i<N;i++){M.push(Array(N).fill(false));F.push(Array(N).fill(false))}
const sf=(x,y,d)=>{if(x>=0&&y>=0&&x<N&&y<N){M[y][x]=d;F[y][x]=true}};
for(let i=0;i<N;i++){sf(6,i,i%2==0);sf(i,6,i%2==0)}
[[3,3],[N-4,3],[3,N-4]].forEach(([x,y])=>{for(let dy=-4;dy<=4;dy++)for(let dx=-4;dx<=4;dx++){const d=Math.max(Math.abs(dx),Math.abs(dy));sf(x+dx,y+dy,d!=2&&d!=4)}});
const na=v>1?Math.floor(v/7)+2:0,st=v==32?26:Math.ceil((v*4+4)/(na*2-2))*2,ap=[6];
for(let i=0,p=N-7;i<na-1;i++,p-=st)ap.splice(1,0,p);
ap.forEach((x,i)=>ap.forEach((y,j)=>{if(!(i==0&&j==0||i==0&&j==ap.length-1||i==ap.length-1&&j==0))for(let dy=-2;dy<=2;dy++)for(let dx=-2;dx<=2;dx++)sf(x+dx,y+dy,Math.max(Math.abs(dx),Math.abs(dy))!=1)}));
const fmt=m=>{const d=((e?0:1)<<3)|m;let r=d;for(let i=0;i<10;i++)r=(r<<1)^((r>>>9)*0x537);const b=((d<<10)|r)^0x5412,g=i=>((b>>>i)&1)!=0;
for(let i=0;i<=5;i++)sf(8,i,g(i));sf(8,7,g(6));sf(8,8,g(7));sf(7,8,g(8));for(let i=9;i<15;i++)sf(14-i,8,g(i));
for(let i=0;i<8;i++)sf(N-1-i,8,g(i));for(let i=8;i<15;i++)sf(8,N-15+i,g(i));sf(8,N-8,true)};
fmt(0);
if(v>=7){let r=v;for(let i=0;i<12;i++)r=(r<<1)^((r>>>11)*0x1F25);const b=(v<<12)|r;for(let i=0;i<18;i++){const t=((b>>>i)&1)!=0,a=N-11+i%3,c=Math.floor(i/3);sf(a,c,t);sf(c,a,t)}}
let bi=0;
for(let right=N-1;right>=1;right-=2){if(right==6)right=5;for(let vert=0;vert<N;vert++)for(let j=0;j<2;j++){const x=right-j,up=((right+1)&2)==0,y=up?N-1-vert:vert;if(!F[y][x]&&bi<out.length*8){M[y][x]=((out[bi>>>3]>>>(7-(bi&7)))&1)!=0;bi++}}}
const mk=(m,x,y)=>[(x+y)%2,y%2,x%3,(x+y)%3,(Math.floor(x/3)+(y>>1))%2,x*y%2+x*y%3,(x*y%2+x*y%3)%2,((x+y)%2+x*y%3)%2][m]==0;
const am=m=>{for(let y=0;y<N;y++)for(let x=0;x<N;x++)if(!F[y][x]&&mk(m,x,y))M[y][x]=!M[y][x]};
const pen=()=>{let p=0;for(let t=0;t<2;t++)for(let a=0;a<N;a++){let run=1;for(let b=1;b<N;b++){const c=t?M[b][a]:M[a][b],q=t?M[b-1][a]:M[a][b-1];if(c==q){run++;if(run==5)p+=3;else if(run>5)p++}else run=1}}
for(let y=0;y<N-1;y++)for(let x=0;x<N-1;x++)if(M[y][x]==M[y][x+1]&&M[y][x]==M[y+1][x]&&M[y][x]==M[y+1][x+1])p+=3;return p};
let best=0,bp=1e9;
for(let m=0;m<8;m++){am(m);fmt(m);const p=pen();am(m);if(p<bp){bp=p;best=m}}
am(best);fmt(best);
return{n:N,g:(x,y)=>M[y][x]}}
function drawQR(cv,text){const q=qr(text),n=q.n,s=Math.max(3,Math.floor(320/(n+8))),z=(n+8)*s;cv.width=cv.height=z;const x=cv.getContext('2d');x.fillStyle='#fff';x.fillRect(0,0,z,z);x.fillStyle='#4a1d33';for(let j=0;j<n;j++)for(let i=0;i<n;i++)if(q.g(i,j))x.fillRect((i+4)*s,(j+4)*s,s,s)}
/* ---------- Data / encoding ---------- */
const SHN=['สี่เหลี่ยม','ผืนผ้า','ทรงกลม','หัวใจ'],BWN=['คลาสสิก','โบว์ใหญ่','โบว์หัวใจ','ไม่มี'],FLN=['🌹 กุหลาบ','🌸 ซากุระ','🌼 เดซี่','🌷 ทิวลิป','💐 ช่อรวม','ไม่มี'],PPN=['เรียบ','จุด','ลายทาง','หัวใจ','ตาราง','ดาว'],STK=['💗','💌','🧸','🦋','🌙','⭐','🍓','🐰','🎀','💍','🌈','☁️'];
const BOXC=['#f9a8c4','#fbcfe8','#fda4af','#e9d5ff','#bae6fd','#fde68a','#bbf7d0','#ffffff'],BOWC=['#ec4899','#f43f5e','#c084fc','#fbbf24','#ffffff','#7dd3fc'];
const hx=s=>/^#[0-9a-f]{6}$/i.test(s)?s:'#f9a8c4',cl=(n,m)=>Math.max(0,Math.min(m-1,n|0));
let S={c:'#f9a8c4',sh:0,bw:0,bc:'#ec4899',fl:1,pp:1,st:[0],to:'',fr:'',ms:'',sc:''};
const arr=d=>[1,d.c,d.sh,d.bw,d.bc,d.fl,d.pp,d.st,d.to,d.fr,d.ms,d.sc];
const fromArr=a=>({c:hx(a[1]),sh:cl(a[2],4),bw:cl(a[3],4),bc:hx(a[4]),fl:cl(a[5],6),pp:cl(a[6],6),st:(Array.isArray(a[7])?a[7]:[]).map(n=>cl(n,STK.length)).slice(0,4),to:String(a[8]||'').slice(0,60),fr:String(a[9]||'').slice(0,60),ms:String(a[10]||'').slice(0,1000),sc:String(a[11]||'').slice(0,500)});
const b2s=b=>{let s='';b.forEach(x=>s+=String.fromCharCode(x));return btoa(s).replace(/\+/g,'-').replace(/\//g,'_').replace(/=+$/,'')};
const s2b=s=>Uint8Array.from(atob(s.replace(/-/g,'+').replace(/_/g,'/')),c=>c.charCodeAt(0));
async function enc(d){const by=new TextEncoder().encode(JSON.stringify(arr(d)));let p='1',o=by;
if(window.CompressionStream){try{const z=new Uint8Array(await new Response(new Blob([by]).stream().pipeThrough(new CompressionStream('deflate'))).arrayBuffer());if(z.length<by.length){p='2';o=z}}catch(e){}}
return p+b2s(o)}
async function dec(s){let by=s2b(s.slice(1));if(s[0]=='2')by=new Uint8Array(await new Response(new Blob([by]).stream().pipeThrough(new DecompressionStream('deflate'))).arrayBuffer());return JSON.parse(new TextDecoder().decode(by))}
/* ---------- Drawing the gift ---------- */
const H=(x,y,w,h)=>`M${x+w/2} ${y+h}C${x-w*.1} ${y+h*.55} ${x-w*.05} ${y} ${x+w/2} ${y+h*.25}C${x+w*1.05} ${y} ${x+w*1.1} ${y+h*.55} ${x+w/2} ${y+h}Z`;
const rr=(x,y,w,h,r)=>`M${x+r} ${y}h${w-2*r}a${r} ${r} 0 0 1 ${r} ${r}v${h-2*r}a${r} ${r} 0 0 1 -${r} ${r}h-${w-2*r}a${r} ${r} 0 0 1 -${r} -${r}v-${h-2*r}a${r} ${r} 0 0 1 ${r} -${r}z`;
const SH=[{b:rr(60,180,180,140,12),l:rr(48,148,204,46,12),fy:172,bo:150,st:232},{b:rr(30,200,240,120,12),l:rr(18,168,264,44,12),fy:192,bo:170,st:250},{b:'M62 190V290Q62 322 150 322Q238 322 238 290V190Z',l:rr(50,150,200,46,23),fy:174,bo:152,st:232},{b:H(45,185,210,150),l:H(35,120,230,100),fy:185,bo:140,st:245}];
const PW=[0,20,16,28,24,26];
const PI=(i,c)=>['',`<circle cx="10" cy="10" r="3.5" fill="${c}"/>`,`<rect width="8" height="16" fill="${c}"/>`,`<path d="${H(7,8,14,12)}" fill="${c}"/>`,`<rect width="12" height="12" fill="${c}"/><rect x="12" y="12" width="12" height="12" fill="${c}"/>`,`<text x="13" y="19" font-size="14" text-anchor="middle" fill="${c}">✦</text>`][i];
function flower(t,x,y,s){let h='';
if(t==0)h='<circle r="17" fill="#f9a8d4"/><circle r="12" fill="#f472b6"/><path d="M-7 1a7 7 0 1 1 8 6" fill="none" stroke="#be185d" stroke-width="2"/>';
else if(t==1){for(let i=0;i<5;i++)h+=`<ellipse cy="-11" rx="8" ry="11" fill="#fbcfe8" stroke="#f9a8d4" transform="rotate(${i*72})"/>`;h+='<circle r="4" fill="#f472b6"/>'}
else if(t==2){for(let i=0;i<8;i++)h+=`<ellipse cy="-12" rx="4.5" ry="11" fill="#fff" stroke="#e9d5ff" transform="rotate(${i*45})"/>`;h+='<circle r="6" fill="#fcd34d"/>'}
else h='<path d="M-14 -4C-14 16 14 16 14 -4L8 -18L0 -8L-8 -18Z" fill="#fb7185"/>';
return `<g transform="translate(${x} ${y}) scale(${s})"><path d="M0 0Q6 70 0 150" stroke="#86c28b" stroke-width="4" fill="none"/>${h}</g>`}
function bow(s,c,y){if(s==3)return'';const a='stroke="#0002" stroke-width="1.5"';let h=`<path d="M0 0L-26 42L-10 36L-2 50ZM0 0L26 42L10 36L2 50Z" fill="${c}" ${a}/>`;
if(s==2)h+=`<path d="${H(-52,-34,52,44)}" transform="rotate(-14 -26 -10)" fill="${c}" ${a}/><path d="${H(0,-34,52,44)}" transform="rotate(14 26 -10)" fill="${c}" ${a}/>`;
else{h+=`<ellipse cx="-27" cy="-9" rx="28" ry="15" transform="rotate(-18 -27 -9)" fill="${c}" ${a}/><ellipse cx="27" cy="-9" rx="28" ry="15" transform="rotate(18 27 -9)" fill="${c}" ${a}/>`;
if(s==1)h+=`<ellipse cx="-17" cy="-26" rx="20" ry="12" transform="rotate(-50 -17 -26)" fill="${c}" ${a}/><ellipse cx="17" cy="-26" rx="20" ry="12" transform="rotate(50 17 -26)" fill="${c}" ${a}/>`}
return `<g transform="translate(150 ${y})">${h}<circle r="9" fill="${c}" ${a}/></g>`}
function box(d,k){const sp=SH[d.sh],c=d.c,bc=d.bc;
const pt=d.pp?`<pattern id="${k}p" width="${PW[d.pp]}" height="${PW[d.pp]}" patternUnits="userSpaceOnUse"><g opacity=".55">${PI(d.pp,'#fff')}</g></pattern>`:'';
let fl='';if(d.fl<5)[[110,.9,0],[150,1.15,1],[192,.9,2]].forEach(([x,s,i])=>fl+=flower(d.fl==4?i:d.fl,x,sp.fy,s));
const P=[[-58,0,-12],[58,8,10],[-52,50,8],[56,54,-8]];
const sk=d.st.map((n,i)=>`<text x="${150+P[i][0]}" y="${sp.st+P[i][1]}" font-size="34" text-anchor="middle" transform="rotate(${P[i][2]} ${150+P[i][0]} ${sp.st+P[i][1]})">${STK[n]}</text>`).join('');
return `<svg viewBox="-30 -70 360 440" xmlns="http://www.w3.org/2000/svg"><defs>${pt}<clipPath id="${k}b"><path d="${sp.b}"/></clipPath><clipPath id="${k}l"><path d="${sp.l}"/></clipPath></defs>
<g class="fl">${fl}</g>
<path d="${sp.b}" fill="${c}"/>${d.pp?`<path d="${sp.b}" fill="url(#${k}p)"/>`:''}
<g clip-path="url(#${k}b)"><rect x="136" y="0" width="28" height="460" fill="${bc}"/><path d="${sp.b}" fill="#000" opacity=".05"/></g>${sk}
<g class="ld"><path d="${sp.l}" fill="${c}" stroke="#0001"/>${d.pp?`<path d="${sp.l}" fill="url(#${k}p)"/>`:''}<g clip-path="url(#${k}l)"><rect x="136" y="100" width="28" height="130" fill="${bc}"/></g>${bow(d.bw,bc,sp.bo)}</g></svg>`}
/* ---------- Editor UI ---------- */
function chips(id,list,get,set){const e=$(id);e.innerHTML='';list.forEach((t,i)=>{const b=document.createElement('button');b.className='chip'+(get(i)?' on':'');b.textContent=t;b.onclick=()=>{set(i);upd()};e.append(b)})}
function sw(id,list,key){const e=$(id);e.innerHTML='';list.forEach(c=>{const b=document.createElement('button');b.className='sw'+(S[key]==c?' on':'');b.style.background=c;b.setAttribute('aria-label',c);b.onclick=()=>{S[key]=c;upd()};e.append(b)});const i=document.createElement('input');i.type='color';i.value=S[key];i.oninput=()=>{S[key]=i.value;upd(false)};e.append(i)}
function ui(){sw('cSw',BOXC,'c');sw('bcSw',BOWC,'bc');
chips('shC',SHN,i=>S.sh==i,i=>S.sh=i);chips('flC',FLN,i=>S.fl==i,i=>S.fl=i);chips('bwC',BWN,i=>S.bw==i,i=>S.bw=i);chips('ppC',PPN,i=>S.pp==i,i=>S.pp=i);
chips('stC',STK,i=>S.st.includes(i),i=>{S.st=S.st.includes(i)?S.st.filter(x=>x!=i):S.st.length<4?[...S.st,i]:(toast('เลือกได้สูงสุด 4 ชิ้น'),S.st)})}
let isOpen=false,tm;
function prev(){$('stage').innerHTML=box(S,'p');if(isOpen)$('stage').firstChild.classList.add('open')}
function upd(r=true){if(r)ui();prev();try{localStorage.mls=JSON.stringify(arr(S))}catch(e){}clearTimeout(tm);tm=setTimeout(share,300)}
async function share(){const u=location.href.split('#')[0]+'#g='+await enc(S);$('lnk').value=u;$('nt').textContent='ความยาวลิงก์ '+u.length+' ตัวอักษร';
try{drawQR($('qrc'),u);$('qrc').hidden=false}catch(e){$('qrc').hidden=true;$('nt').textContent+=' — ยาวเกินไปสำหรับ QR ลองย่อข้อความ (ลิงก์ยังใช้ได้)'}}
function toast(t){const e=$('toast');e.textContent=t;e.classList.add('on');setTimeout(()=>e.classList.remove('on'),1800)}
const tabs=document.querySelectorAll('.tabs button'),pns=document.querySelectorAll('.pn');
tabs.forEach((b,i)=>b.onclick=()=>{tabs.forEach((x,j)=>x.classList.toggle('on',i==j));pns.forEach((x,j)=>x.classList.toggle('on',i==j));if(i==3)share()});
[['iTo','to'],['iMs','ms'],['iFr','fr'],['iSc','sc']].forEach(([id,k])=>$(id).oninput=e=>{S[k]=e.target.value;upd(false)});
$('stage').onclick=()=>{isOpen=!isOpen;$('stage').firstChild.classList.toggle('open',isOpen)};
$('try').onclick=()=>showView(S,true);
$('cp').onclick=async()=>{try{await navigator.clipboard.writeText($('lnk').value)}catch(e){$('lnk').select();document.execCommand('copy')}toast('คัดลอกลิงก์แล้ว 💗')};
$('shr').onclick=()=>{if(navigator.share)navigator.share({title:'My Little Surprise',text:'มีของขวัญมาให้เธอ 🎁',url:$('lnk').value}).catch(()=>{});else $('cp').click()};
$('dl').onclick=()=>{const a=document.createElement('a');a.href=$('qrc').toDataURL();a.download='my-little-surprise-qr.png';a.click()};
/* ---------- Viewer (what your partner sees) ---------- */
let VD,fromEd=false;
function showView(d,ed){VD=d;fromEd=ed;$('view').hidden=false;document.body.classList.add('lock');$('view').scrollTop=0;
$('vTo').textContent=d.to?'ถึง '+d.to+' 💗':'มีของขวัญมาให้เธอ 💗';$('vSt').innerHTML=box(d,'v');$('vH').hidden=false;$('card').hidden=true;
$('bk').textContent=ed?'← กลับไปแก้ไข':'💝 สร้างของขวัญของฉัน'}
function burst(){for(let i=0;i<16;i++){const h=document.createElement('i');h.className='hr';h.textContent=['💗','💖','🌸','✨','💕'][i%5];h.style.left=(10+Math.random()*80)+'%';h.style.setProperty('--x',(Math.random()*120-60)+'px');h.style.animationDelay=(Math.random()*.5)+'s';document.body.append(h);setTimeout(()=>h.remove(),3200)}}
function openGift(){const s=$('vSt').firstChild;if(!s||s.classList.contains('open'))return;s.classList.add('open');burst();$('vH').hidden=true;
setTimeout(()=>{const d=VD;$('cTo').textContent=d.to?'ถึง '+d.to:'';$('cMs').textContent=d.ms||'💗';$('cFr').textContent=d.fr?'จาก '+d.fr:'';$('cSt').textContent=d.st.map(i=>STK[i]).join(' ');
const w=PW[d.pp];$('card').style.backgroundImage=d.pp?`url("data:image/svg+xml,${encodeURIComponent(`<svg xmlns='http://www.w3.org/2000/svg' width='${w}' height='${w}'><g opacity='.2'>${PI(d.pp,d.c)}</g></svg>`)}")`:'none';
$('scT').textContent=d.sc;$('sec').hidden=!d.sc;$('card').hidden=false;if(d.sc)scratch();$('card').scrollIntoView({behavior:'smooth',block:'center'})},1300)}
$('vSt').onclick=openGift;
$('rp').onclick=()=>showView(VD,fromEd);
$('bk').onclick=()=>{if(fromEd){$('view').hidden=true;document.body.classList.remove('lock')}else location.hash=''};
const rev=()=>{$('scc').style.opacity=0;$('scc').style.pointerEvents='none';burst()};
$('skp').onclick=rev;
function scratch(){const cv=$('scc'),w=cv.parentNode.clientWidth,h=cv.parentNode.clientHeight;cv.width=w;cv.height=h;cv.style.opacity=1;cv.style.pointerEvents='auto';
const x=cv.getContext('2d');x.globalCompositeOperation='source-over';const g=x.createLinearGradient(0,0,w,h);g.addColorStop(0,'#f9a8d4');g.addColorStop(.5,'#fbcfe8');g.addColorStop(1,'#d8b4fe');x.fillStyle=g;x.fillRect(0,0,w,h);
x.fillStyle='#fff';x.font='600 16px sans-serif';x.textAlign='center';x.fillText('✨ ขูดเพื่อเปิดความลับ ✨',w/2,h/2+5);
let dn=0,c=0;const chk=()=>{const a=x.getImageData(0,0,w,h).data;let n=0;for(let i=3;i<a.length;i+=64)if(!a[i])n++;if(n/(a.length/64)>.45)rev()};
const P=e=>{const r=cv.getBoundingClientRect();x.globalCompositeOperation='destination-out';x.beginPath();x.arc(e.clientX-r.left,e.clientY-r.top,20,0,7);x.fill();if(++c%6==0)chk()};
cv.onpointerdown=e=>{dn=1;cv.setPointerCapture(e.pointerId);P(e)};cv.onpointermove=e=>dn&&P(e);cv.onpointerup=()=>dn=0}
/* ---------- Router ---------- */
async function route(){const m=location.hash.match(/^#g=(.+)$/);
if(m){try{showView(fromArr(await dec(m[1])),false);return}catch(e){toast('ลิงก์ไม่ถูกต้อง')}}
$('view').hidden=true;document.body.classList.remove('lock')}
addEventListener('hashchange',route);
try{S=fromArr(JSON.parse(localStorage.mls))}catch(e){}
$('iTo').value=S.to;$('iMs').value=S.ms;$('iFr').value=S.fr;$('iSc').value=S.sc;
upd();route();
</script>
</body>
</html>
my-little-surprise