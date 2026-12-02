<!DOCTYPE html>
<html lang="ko"><head><meta charset="utf-8"><title>젤리 대시</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#8fd3ff;font-family:system-ui,sans-serif;touch-action:none;user-select:none;-webkit-user-select:none}
canvas{display:block}
#hud{position:fixed;left:0;right:0;top:0;display:flex;justify-content:space-between;padding:calc(env(safe-area-inset-top,0px) + 10px) 16px 0;font:800 22px system-ui;color:#fff;text-shadow:0 2px 0 #0006;pointer-events:none}
#msg{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;font:900 80px system-ui;color:#fff;text-shadow:0 4px 0 #ff4fa3;pointer-events:none}
#joy{position:fixed;left:calc(env(safe-area-inset-left,0px) + 24px);bottom:calc(env(safe-area-inset-bottom,0px) + 28px);width:120px;height:120px;border-radius:50%;background:#ffffff55;border:3px solid #fff9}
#knob{position:absolute;left:40px;top:40px;width:40px;height:40px;border-radius:50%;background:#fff}
#jb{position:fixed;right:calc(env(safe-area-inset-right,0px) + 24px);bottom:calc(env(safe-area-inset-bottom,0px) + 40px);width:96px;height:96px;border-radius:50%;border:0;background:#ff4fa3;color:#fff;font:800 20px system-ui;box-shadow:0 5px 0 #b0286f}
.ov{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;background:#1b1140cc;color:#fff;text-align:center;padding:24px}
.ov h1{margin:0;font:900 44px system-ui}
.ov p{margin:0;max-width:320px;line-height:1.5}
.ov button{font:800 22px system-ui;padding:14px 36px;border:0;border-radius:30px;background:#ff4fa3;color:#fff;box-shadow:0 5px 0 #b0286f}
.row{display:flex;flex-wrap:wrap;justify-content:center;gap:10px}
#menu{justify-content:flex-end;background:linear-gradient(#0000 22%,#1b1140ee 55%);padding-bottom:calc(env(safe-area-inset-bottom,0px) + 20px)}
.skins{display:grid;grid-template-columns:repeat(6,1fr);gap:8px;width:100%;max-width:340px}
.ov .sk{padding:3px 1px;font:700 11px/1.2 system-ui;border-radius:14px;background:#ffffff22;box-shadow:none}
.ov .sk.on{background:#ff4fa3}
.ov .sk span{font-size:20px!important}
#maps{flex-wrap:wrap;justify-content:center;max-width:340px}
.ov .mp{font:700 14px system-ui;padding:8px 12px;background:#6b5bd6;box-shadow:0 4px 0 #0004}
.ov .mp.on{background:#ff4fa3}
.rc{padding:8px 2px;border-radius:14px;background:#ffffff22;font:700 12px/1.4 system-ui;transition:transform .08s}
.rc.on{background:#ff4fa3;transform:scale(1.12)}
#rlc{grid-template-columns:repeat(5,1fr);max-width:360px}
#pb{position:fixed;right:calc(env(safe-area-inset-right,0px) + 12px);top:calc(env(safe-area-inset-top,0px) + 46px);width:44px;height:44px;border-radius:50%;border:0;background:#0006;color:#fff;font:20px system-ui}
#ab{position:fixed;right:calc(env(safe-area-inset-right,0px) + 33px);bottom:calc(env(safe-area-inset-bottom,0px) + 150px);width:78px;height:78px;border-radius:50%;border:0;background:#9b5de5;color:#fff;font:800 14px system-ui;box-shadow:0 5px 0 #6a2fb0}
#sb{position:fixed;right:calc(env(safe-area-inset-right,0px) + 132px);bottom:calc(env(safe-area-inset-bottom,0px) + 28px);width:76px;height:76px;border-radius:50%;border:0;background:#4cc9f0;color:#fff;font:800 16px system-ui;box-shadow:0 5px 0 #2b8bb0}
.ov .dif{font:700 16px system-ui;padding:10px 14px;background:#6b5bd6;box-shadow:0 4px 0 #0004}
.ov .dif.on{background:#ff4fa3}
#multi{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;max-width:360px}
#multi input{width:125px;padding:12px;border:0;border-radius:20px;font:700 15px system-ui;text-align:center}
#multi button{font:800 15px system-ui;padding:11px 16px;border:0;border-radius:22px;background:#4cc9f0;color:#17324a;box-shadow:0 4px 0 #2386a5}
#netstatus{font-size:13px;min-height:1.2em;color:#fff}
[hidden]{display:none!important}
</style></head><body>
<div id="hud"><span id="rk">1/16</span><span id="rd" style="font-size:13px"></span><span id="tm">0.0</span></div>
<div id="msg"></div>
<div id="joy"><div id="knob"></div></div>
<button id="pb" hidden>⏸</button><button id="jb">점프</button><button id="sb">슬라이드</button><button id="ab"></button>
<div class="ov" id="end" hidden><h1 id="et"></h1><p id="es" style="white-space:pre-line"></p><button id="nx" hidden>다음 라운드</button><button id="re">다시 하기</button><button id="mn">난이도 변경</button></div>
<div class="ov" id="ps" hidden><h1>일시정지</h1><button id="rs">계속하기</button><button id="rt">다시 시작</button><button id="ex">나가기</button></div>
<div class="ov" id="rl" hidden><h1 id="rlt">맵을 고르는 중...</h1><div class="skins" id="rlc"></div></div>
<div class="ov" id="menu"><h1>젤리 대시</h1><p>PC: WASD 이동 · 스페이스 점프 · Shift 슬라이드 · 방향키로 화면 조정 · 친구와 2인 온라인 가능</p><div class="row" id="maps"></div><div id="multi"><button id="hostBtn">방 만들기</button><input id="roomInput" maxlength="16" placeholder="방 코드"><button id="joinBtn">참가하기</button></div><p id="netstatus">혼자 시작하면 기존처럼 봇 15명과 플레이합니다.</p><div class="skins" id="skins"></div><p id="abil" style="font-weight:700;min-height:1.3em"></p><div class="row"><button class="dif" data-d="0">쉬움</button><button class="dif on" data-d="1">보통</button><button class="dif" data-d="2">어려움</button><button class="dif" data-d="3">매우 어려움</button></div><button id="go">시작</button></div>
<script>window.onerror=function(m,s,l,c){var d=document.createElement('div');d.style.cssText='position:fixed;left:0;right:0;top:0;z-index:99;background:#b00020;color:#fff;padding:8px;font:12px monospace';d.textContent='오류: '+m+' ('+l+':'+c+')';document.body.appendChild(d)}</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>if(!window.THREE)document.write('<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"><\/script>')</script>
<script>
const T=THREE,$=id=>document.getElementById(id);
const R=new T.WebGLRenderer({antialias:true});R.setPixelRatio(Math.min(devicePixelRatio,2));R.setSize(innerWidth,innerHeight);document.body.prepend(R.domElement);
const S=new T.Scene();S.background=new T.Color(0x8fd3ff);S.fog=new T.Fog(0x8fd3ff,40,130);
const C=new T.PerspectiveCamera(60,innerWidth/innerHeight,.1,250);
S.add(new T.AmbientLight(0xffffff,.75));const DL=new T.DirectionalLight(0xffffff,.8);DL.position.set(10,20,10);S.add(DL);
addEventListener('resize',()=>{R.setSize(innerWidth,innerHeight);C.aspect=innerWidth/innerHeight;C.updateProjectionMatrix()});
const sea=new T.Mesh(new T.PlaneGeometry(600,600),new T.MeshLambertMaterial({color:0x3a7bd5}));sea.rotation.x=-Math.PI/2;sea.position.set(0,-9,-100);S.add(sea);
// ---- course
const PL=[],SP=[],cols=[0xff7ab6,0x7affc8,0xffd37a,0x9a8bff];const CG=new T.Group();S.add(CG);let CP=[0],FIN=-161,FY=3.5,NW=[1,2],CPQ=[],curMap=0;
function P(x,z,w,d,top,o={}){const m=new T.Mesh(new T.BoxGeometry(w,1,d),new T.MeshLambertMaterial({color:o.c||0xffffff}));m.position.set(x,top-.5,z);CG.add(m);const p={m,x,x0:x,z,w,d,top,alive:true,t:0,st:0,dx:0,hit:0,...o};PL.push(p)}
function SPN(x,z,L,sp,top=0){const m=new T.Mesh(new T.BoxGeometry(L*2,1.2,.7),new T.MeshLambertMaterial({color:0xff5a5a}));m.position.set(x,top+.6,z);CG.add(m);SP.push({x,z,L,sp,top,a:0,m})}
function CV(z0,N,amp,w,c1,c2,o,top=0){for(let n=0;n<N;n++)P(amp*Math.sin(2*Math.PI*n/N),z0-1.8*n,w,1.8,top,{c:n%4<2?c1:c2,...o})}
function PATH(z0,segs,w,c1,c2,o,top=0){let z=z0,x=0,k=0;for(const [len,dx] of segs){const n=Math.round(len/1.8);for(let i=0;i<n;i++){P(x+dx*(i+1)/n,z,w,1.8,top,{c:(k++)%4<2?c1:c2,...o});z-=1.8}x+=dx}return z+1.8}
const MAPS=[];MAPS.push({n:'스타디움',e:'🏟️',sky:0x8fd3ff,build(){
P(0,0,18,14,0,{c:0xffd37a});
for(let i=0;i<6;i++)for(let c=0;c<4;c++){if((i*3+c*5)%7==0)continue;P(-6+c*4,-12-i*4,3.4,3.4,0,{f:1,c:cols[(i+c)%4]})}
P(0,-42,18,10,0,{c:0xffd37a});
P(0,-60,18,26,0,{c:0x7affc8});SPN(0,-53,8,1.6);SPN(0,-67,8,-1.8);
for(let i=0;i<4;i++)P(0,-79-i*6,4,4,0,{c:cols[i],mv:{a:5,s:1+.2*i,ph:i*1.7}});
P(0,-106,18,10,0,{c:0xffd37a});
P(0,-124,2.2,20,0,{c:0xffffff});SPN(0,-124,4,2);
P(0,-141,18,10,0,{c:0xffd37a});
CV(-147.2,24,6,5,0x7affc8,0x5de0b0);SPN(0,-168.8,3.3,2.2);
P(0,-195,18,10,0,{c:0xffd37a});
const e=PATH(-201.2,[[16,0],[12,12],[12,0],[12,-12],[10,0]],5,0x7ab8ff,0x5d9be0);const R=e-7;P(0,R,18,10,0,{c:0xffd37a});
for(let i=0;i<5;i++)P(0,R-10-i*4,8,3.5,.8*(i+1),{c:cols[i%4]});
P(0,R-37,18,14,4,{c:0xffd37a});


CP=[0,-42,-106,-141,-195,R];FIN=R-32;FY=3.5;NW=[-112,-136];ARCH(R-33,4)}});
MAPS.push({n:'회전 정글',e:'🌀',sky:0xffb3a7,build(){
P(0,0,18,14,0,{c:0xffd37a});P(0,-20,18,26,0,{c:0x7affc8});SPN(0,-14,8,1.8);SPN(0,-26,8,-2.2);
[[-4,-37],[4,-42],[-4,-47]].forEach(([x,z],i)=>P(x,z,4,4,0,{c:cols[i]}));
P(0,-56,18,10,0,{c:0xffd37a});P(0,-70,18,18,0,{c:0x7affc8});SPN(-4.5,-66,5,2.4);SPN(4.5,-66,5,-2.4);SPN(0,-74,8,1.5);
P(0,-90,2.6,20,0,{c:0xffffff});SPN(0,-90,4.5,-2.4);
P(0,-108,18,12,0,{c:0xffd37a});
for(let i=0;i<3;i++)P(0,-120-i*6,4,4,0,{c:cols[i],mv:{a:6,s:1.2+.3*i,ph:i*2}});
P(0,-142,18,10,0,{c:0xffd37a});
CV(-148.2,26,6.5,4.4,0xff7ab6,0xff9ccc);SPN(0,-171.6,3,-2.4);
P(0,-205,18,18,0,{c:0x7affc8});SPN(-4.5,-201,5,2.6);SPN(4.5,-201,5,-2.6);SPN(0,-209,8,-1.8);
P(0,-222,18,10,0,{c:0xffd37a});
const e=PATH(-228.2,[[12,0],[10,10],[10,0],[10,-10],[8,0]],4.6,0xffb86b,0xffd9a3);SPN(0,-235.4,2.6,2.2);const R=e-7;P(0,R,18,10,0,{c:0xffd37a});
for(let i=0;i<5;i++)P(0,R-10-i*4,8,3.5,.8*(i+1),{c:cols[i%4]});
P(0,R-37,18,14,4,{c:0xffd37a});CP=[0,-56,-108,-142,-222,R];FIN=R-33;FY=3.5;NW=[-80,-100];ARCH(R-33,4)}});
MAPS.push({n:'타일 지옥',e:'🧊',sky:0xcdb4ff,build(){
P(0,0,18,14,0,{c:0xffd37a});
for(let i=0;i<10;i++)for(let c=0;c<5;c++){if((i*7+c*3)%5==0)continue;P(-8+c*4,-12-i*4,3.4,3.4,0,{f:1,c:cols[(i+c)%4]})}
P(0,-56,18,10,0,{c:0xffd37a});
for(let i=0;i<10;i++)for(let c=0;c<4;c++){if((i*3+c*5)%7==0)continue;P(-6+c*4,-66-i*4,2.6,2.6,0,{f:1,c:cols[(i+c)%4]})}
P(0,-110,18,10,0,{c:0xffd37a});
CV(-116.2,24,6,4.2,0xff7ab6,0xff9ccc,{f:1});
P(0,-165,18,10,0,{c:0xffd37a});
for(let i=0;i<8;i++)for(let c=0;c<4;c++){if((i*3+c*5)%7==0)continue;P(-6+c*4,-175-i*4,2.6,2.6,0,{f:1,c:cols[(i+c)%4]})}
P(0,-211,18,10,0,{c:0xffd37a});
const e=PATH(-217.2,[[14,0],[10,10],[12,0],[10,-10],[8,0]],4.6,0xff7ab6,0xff9ccc,{f:1});const R=e-7;P(0,R,18,10,0,{c:0xffd37a});
for(let i=0;i<5;i++)P(0,R-10-i*4,10,3.5,.8*(i+1),{c:cols[i%4]});
P(0,R-37,18,14,4,{c:0xffd37a});CP=[0,-56,-110,-165,-211,R];FIN=R-33;FY=3.5;ARCH(R-33,4)}});
MAPS.push({n:'구름 타워',e:'☁️',sky:0x2a2f6b,build(){
P(0,0,18,14,0,{c:0xffd37a});
for(let i=0;i<4;i++){const r=i%4==3;P(r?0:(i%2?3.5:-3.5),-12-i*6,r?10:4,4,.7*(i+1),{c:cols[i%4],...(!r&&i%3==2?{mv:{a:1.5,s:1.4,ph:i}}:{})})}
for(let j=0;j<5;j++)P(j%2?1.5:-1.5,-36-j*5,3.4,3.4,3.2+.4*j,{f:1,rs:.6,c:cols[j%4]});
P(0,-63,10,5,5.2,{c:0xffd37a});
P(0,-80,14,22,5.2,{c:0xcfe8ff});SPN(0,-74,6,2,5.2);SPN(0,-86,6,-2.2,5.2);
for(let j=0;j<6;j++)P(j%2?3:-3,-96-j*5,4.4,4,5.2+.9*(j+1),{c:cols[j%4],...(j%3==1?{mv:{a:2,s:1.3,ph:j}}:{})});
P(0,-130,10,6,11,{c:0xffd37a});
CV(-134.2,16,4.5,4,0xffffff,0xcfe8ff,{},11);SPN(0,-148.6,3,2.4,11);
P(0,-167,12,6,11,{c:0xffd37a});
for(let j=0;j<3;j++)P(0,-175-j*6,4,4,12+j,{c:cols[j],mv:{a:5,s:1.2+.2*j,ph:j*2}});
const e=PATH(-190.2,[[10,0],[8,8],[8,0],[8,-8],[6,0]],4.4,0xffffff,0xcfe8ff,{},14);const R=e-8;P(0,R,18,14,14,{c:0xffd37a});CP=[0,-30,-63,-130,-167];FIN=R-2;FY=13.5;ARCH(R-2,14)}});
MAPS.push({n:'곡선 질주',e:'🌈',sky:0xffd6a5,build(){
P(0,0,18,14,0,{c:0xffd37a});
const CV=(z0,N,amp,w,c1,c2,o)=>{for(let n=0;n<N;n++)P(amp*Math.sin(2*Math.PI*n/N),z0-1.8*n,w,1.8,0,{c:n%4<2?c1:c2,...o})};
CV(-8.2,26,6,5.6,0x7affc8,0x5de0b0);SPN(0,-31.6,3.6,2);
P(0,-59,18,10,0,{c:0xffd37a});
CV(-65,28,6.5,4.4,0xff7ab6,0xff9ccc,{f:1});
P(0,-120,18,10,0,{c:0xffd37a});
CV(-126,22,5,3.8,0x9a8bff,0xb9aeff);SPN(0,-145.8,2.5,2.4);
P(0,-170,18,10,0,{c:0xffd37a});
const e=PATH(-176.2,[[14,0],[10,10],[10,0],[10,-10],[12,0]],5,0xffa94d,0xffc77a);const R2=e-7;P(0,R2,18,10,0,{c:0xffd37a});
CV(R2-6.2,26,6,4.2,0x9a8bff,0xb9aeff,{f:1,rs:.8});SPN(0,R2-6.2-23.4,2.8,2.6);
const e2=R2-6.2-45,R3=e2-8;P(0,R3,18,14,0,{c:0xffd37a});CP=[0,-59,-120,-170,R2];FIN=R3-1;FY=-.5;ARCH(R3-1,0)}});
function ARCH(z,top){const mt=new T.MeshLambertMaterial({color:0xff4fa3});[-6,6].forEach(x=>{const m=new T.Mesh(new T.BoxGeometry(1,7,1),mt);m.position.set(x,top+3.5,z);CG.add(m)});const m=new T.Mesh(new T.BoxGeometry(13,1.4,1),new T.MeshLambertMaterial({color:0xffffff}));m.position.set(0,top+6.5,z);CG.add(m)}
function loadMap(k){while(CG.children.length)CG.remove(CG.children[0]);PL.length=0;SP.length=0;curMap=k;const m=MAPS[k];S.background=new T.Color(m.sky);S.fog.color.set(m.sky);NW=[1,2];m.build();
CPQ=CP.map((z,i)=>{const q=PL.find(q=>q.z==z&&q.x0==0);q.cpi=i;if(i>0){const fx=q.x0+Math.min(7.5,q.w/2-1);const po=new T.Mesh(new T.CylinderGeometry(.05,.05,3,6),new T.MeshLambertMaterial({color:0xffffff}));po.position.set(fx,q.top+1.5,q.z);const fl=new T.Mesh(new T.PlaneGeometry(1.2,.8),new T.MeshLambertMaterial({color:0xdddddd,side:T.DoubleSide}));fl.position.set(fx+.6,q.top+2.6,q.z);CG.add(po,fl);q.flag=fl}
let best=null,bs=-99;for(const x of [0,-3,3,-6,6,-4.5,4.5]){if(Math.abs(x)>q.w/2-1.2)continue;for(const dz of [0,-2,2]){if(Math.abs(dz)>q.d/2-1.2)continue;let sc=9;for(const s of SP)if(s.top==q.top)sc=Math.min(sc,Math.hypot(x-s.x,q.z+dz-s.z)-s.L);if(sc>bs+.01){bs=sc;best={x,z:q.z+dz}}}}
q.sp=best||{x:0,z:q.z};return q})}
loadMap(0);
// ---- beans
const lm=(c,o)=>new T.MeshLambertMaterial({color:c,...o}),mk=(ge,c,x=0,y=0,z=0,o)=>{const m=new T.Mesh(ge,lm(c,o));m.position.set(x,y,z);return m};
const CY=(a,b,h,s=12)=>new T.CylinderGeometry(a,b,h,s),CN=(r,h,s=12)=>new T.ConeGeometry(r,h,s),SH=(r)=>new T.SphereGeometry(r,10,8);
const SK=[
{n:'토끼',d:'슈퍼 점프',x:'높이 뛰어올라요',cd:4,e:'🐰',c:0xffc8dd,a:g=>[-.22,.22].forEach(x=>{g.add(mk(CY(.1,.13,.8,10),0xffc8dd,x,2.2).rotateZ(-x*.6));g.add(mk(CY(.05,.07,.6,8),0xff7aa8,x,2.2,.07).rotateZ(-x*.6))})},
{n:'왕관',d:'방어막',x:'3초간 장애물을 막고 닿는 상대를 밀쳐요',cd:8,e:'👑',c:0xffe066,a:g=>{g.add(mk(CY(.4,.42,.2),0xff9f1c,0,1.92));for(let i=0;i<5;i++){const q=i*1.2566;g.add(mk(CN(.09,.3,8),0xff9f1c,Math.cos(q)*.38,2.12,Math.sin(q)*.38))}g.add(mk(SH(.07),0xff3366,0,1.92,.42))}},
{n:'고양이',d:'더블 점프',x:'공중에서 한 번 더 점프해요',cd:2.5,e:'🐱',c:0xff9f43,a:g=>{[-1,1].forEach(x=>g.add(mk(CN(.17,.38,4),0xff9f43,x*.3,1.95).rotateZ(-x*.35)));g.add(mk(CY(.07,.07,.7,8),0xff9f43,0,.7,-.65).rotateX(-.8))}},
{n:'우주인',d:'둥둥',x:'2.5초간 천천히 떠요',cd:7,e:'👨‍🚀',c:0xe8f1ff,a:g=>{g.add(mk(new T.SphereGeometry(.62,16,12),0x8fdcff,0,1.3,0,{transparent:true,opacity:.3}));g.add(mk(CY(.03,.03,.4,6),0xcccccc,0,2.05));g.add(mk(SH(.08),0xff3355,0,2.28))}},
{n:'닌자',d:'대시',x:'앞으로 순간 돌진해요',cd:4,e:'🥷',c:0x3a3f5c,a:g=>{const h=mk(new T.TorusGeometry(.4,.07,8,20),0xe63946,0,1.64);h.rotation.x=Math.PI/2;g.add(h);[-1,1].forEach(x=>g.add(mk(new T.BoxGeometry(.1,.07,.45),0xe63946,x*.12,1.64,-.5).rotateY(x*.4)))}},
{n:'공룡',d:'쿡!',x:'주변 상대를 밀쳐 날려요',cd:6,e:'🦖',c:0x57cc99,a:g=>{[1.75,1.4,1.05,.7].forEach((y,i)=>g.add(mk(CN(.14,.32-.03*i,6),0xf9844a,0,y,-.5).rotateX(-1.2)));g.add(mk(CY(.08,.16,.7,8),0x57cc99,0,.45,-.7).rotateX(-1.2))}},
{n:'카우보이',d:'발사',x:'앞의 상대를 쎴서 뒤로 밀어요',cd:5,e:'🤠',c:0xffcb77,a:g=>{g.add(mk(CY(.8,.8,.07,20),0x8d5524,0,1.86));g.add(mk(CY(.38,.44,.4,16),0xa86b32,0,2.05));g.add(mk(CY(.45,.45,.07,16),0xd62828,0,1.93))}},
{n:'히어로',d:'초고속',x:'2초간 아주 빠르게 달려요',cd:8,e:'🦸',c:0xe63946,a:g=>{g.add(mk(new T.PlaneGeometry(1.1,1.3),0x1d3557,0,1,-.55,{side:T.DoubleSide}).rotateX(.12));g.add(mk(SH(.12),0xffd23f,0,1,.46))}}];
SK.push(
{n:'강아지',e:'🐶',k:8,d:'짖기',x:'주변 상대를 2초간 느리게 만들어요',cd:6,c:0xd9a066,a:g=>[-1,1].forEach(x=>{const e=mk(SH(.25),0x8d5524,x*.5,1.55,0);e.scale.set(.6,1.3,.5);g.add(e)})},
{n:'판다',e:'🐼',k:9,d:'굴러가기',x:'1.2초간 굴러가며 닿는 상대를 밀쳐요',cd:6,c:0xffffff,a:g=>[-1,1].forEach(x=>{g.add(mk(SH(.17),0x222222,x*.38,1.78,0));const p=mk(SH(.2),0x222222,x*.18,1.45,.33);p.scale.set(1,1.2,.5);g.add(p)})},
{n:'개구리',e:'🐸',k:10,d:'멀리뛰기',x:'앞으로 아주 멀리 뛰어올라요',cd:4,c:0x80ed99,a:g=>[-1,1].forEach(x=>g.add(mk(SH(.2),0x80ed99,x*.28,1.78,.1)))},
{n:'펭귄',e:'🐧',k:11,d:'얼리기',x:'가장 가까운 상대 한 명을 1.5초간 얼려요',cd:7,c:0x2b2d42,a:g=>{const b=mk(SH(.4),0xffffff,0,.9,.3);b.scale.set(1,1.5,.6);g.add(b);g.add(mk(CN(.08,.2,6),0xffa63d,0,1.28,.55).rotateX(Math.PI/2))}},
{n:'로봇',e:'🤖',k:12,d:'자석',x:'앞의 상대들을 내 쪽으로 끌어당겨요',cd:7,c:0xb0b8c4,a:g=>{g.add(mk(CY(.03,.03,.35,6),0x666666,0,2.05));g.add(mk(SH(.08),0xff3355,0,2.28));[-1,1].forEach(x=>g.add(mk(CY(.12,.12,.15,10),0x6a7280,x*.55,1.3,0).rotateZ(Math.PI/2)))}},
{n:'마법사',e:'🧙',k:13,d:'순간이동',x:'앞으로 순간이동해요',cd:5,c:0x6a4c93,a:g=>{g.add(mk(CY(.7,.7,.05,20),0x3a2a63,0,1.86));g.add(mk(CN(.45,1,16),0x3a2a63,0,2.35));g.add(mk(SH(.09),0xffd23f,0,2.88))}},
{n:'유령',e:'👻',k:14,d:'자리 바꾸기',x:'앞의 상대와 자리를 바꿔요',cd:8,c:0xf1f1ff,a:g=>{[-1,1].forEach(x=>g.add(mk(SH(.08),0xff9ecb,x*.3,1.22,.42)));const h=mk(new T.TorusGeometry(.3,.04,6,20),0xffd23f,0,2.1);h.rotation.x=Math.PI/2;g.add(h)}},
{n:'여우',e:'🦊',k:15,d:'지루',x:'바닥에 지루를 설치해 밟은 상대를 날려요',cd:6,c:0xff8c42,a:g=>{[-1,1].forEach(x=>g.add(mk(CN(.16,.5,4),0xff8c42,x*.3,2.05).rotateZ(-x*.3)));g.add(mk(CY(.12,.16,.7,8),0xff8c42,0,.7,-.7).rotateX(-.8));g.add(mk(SH(.15),0xffffff,0,.45,-1));const m=mk(SH(.2),0xffffff,0,1.2,.42);m.scale.set(1,.7,.6);g.add(m)}});
SK.push({n:'도박꾼',e:'🎰',k:16,d:'랜덤 스폰',x:'맵의 땅 아무 곳에나 랜덤으로 순간이동해요 (20초 뒤, 한 번만)',cd:10,c:0x7a1f2b,a:g=>{g.add(mk(CY(.7,.7,.05,20),0x111111,0,1.86));g.add(mk(CY(.4,.42,.55,16),0x111111,0,2.12));g.add(mk(CY(.43,.43,.12,16),0xd62828,0,1.98));const o=mk(CY(.14,.14,.04,16),0xffd23f,0,1,.5);o.rotation.x=Math.PI/2;g.add(o)}});
function buildG(s){const g=new T.Group(),c=s.c;
g.add(mk(CY(.5,.5,.8,16),c,0,.9),mk(new T.SphereGeometry(.5,16,12),c,0,1.3),mk(new T.SphereGeometry(.5,16,12),c,0,.5));
const bl=mk(SH(.38),0xffffff,0,.85,.3,{transparent:true,opacity:.35});bl.scale.set(1,1.1,.5);g.add(bl);
[-1,1].forEach(x=>{g.add(mk(SH(.16),c,x*.55,.95,.05));const f=mk(SH(.22),0x333344,x*.24,.1,.12);f.scale.set(1,.6,1.4);g.add(f);
const w=new T.Mesh(SH(.15),new T.MeshBasicMaterial({color:0xffffff}));w.position.set(x*.18,1.45,.4);const q=new T.Mesh(SH(.08),new T.MeshBasicMaterial({color:0x222222}));q.position.set(x*.18,1.45,.53);g.add(w,q)});
const sm=new T.Mesh(new T.TorusGeometry(.1,.025,6,12,Math.PI),new T.MeshBasicMaterial({color:0x222222}));sm.position.set(0,1.3,.49);sm.rotation.z=Math.PI;g.add(sm);
s.a(g);S.add(g);return g}
function setSkin(b,k){S.remove(b.g);b.g=buildG(SK[k]);b.st={j:11,g:32,s:1,sc:1,sd:.55,sm:1.9,kb:1,a:4,imm:0,...SK[k].st};b.sid=k;b.kd=SK[k].k??k;b.fx=new T.Mesh(new T.SphereGeometry(1.15,16,12),new T.MeshBasicMaterial({color:0xffe066,transparent:true,opacity:.28}));b.fx.position.y=1;b.fx.visible=false;b.g.add(b.fx);b.g.position.copy(b.p);b.g.rotation.y=Math.PI}
const BUL=[],FXR=[],TRP=[];function ring(x,y,z,c,a,b,d){const m=new T.Mesh(new T.RingGeometry(.85,1.1,32),new T.MeshBasicMaterial({color:c,transparent:true,opacity:.85,side:T.DoubleSide}));m.rotation.x=-Math.PI/2;m.position.set(x,y+.15,z);S.add(m);FXR.push({m,t:0,a,b,d})}
function useSkill(b){const s=b.kd;b.acd=s==16?1e9:SK[b.sid].cd;const fx=Math.sin(b.g.rotation.y),fz=Math.cos(b.g.rotation.y);
if(s==0){b.v.y=23;b.on=false}else if(s==1)b.sh=3;else if(s==2){b.v.y=11;b.on=false}else if(s==3)b.fl=2.5;
else if(s==4){const h=Math.hypot(b.v.x,b.v.z);b.ddx=h>1?b.v.x/h:fx;b.ddz=h>1?b.v.z/h:fz;b.ds=.22}
else if(s==5){ring(b.p.x,b.p.y,b.p.z,0xf9844a);B.forEach(o=>{if(o===b)return;const dx=o.p.x-b.p.x,dz=o.p.z-b.p.z,d=Math.hypot(dx,dz);if(d<6&&Math.abs(o.p.y-b.p.y)<2.5){o.v.x=dx/(d||1)*16;o.v.z=dz/(d||1)*16;o.v.y=9;o.on=false;o.kb=.6;o.sl=0}})}
else if(s==6){const hit=new Set();[-.22,0,.22].forEach(a=>{const ca=Math.cos(a),sa=Math.sin(a),gx=fx*ca+fz*sa,gz=fz*ca-fx*sa;let rg=24;B.forEach(o=>{if(o===b)return;const dx=o.p.x-b.p.x,dz=o.p.z-b.p.z,pr=dx*gx+dz*gz,pe=dx*gz-dz*gx;if(pr>0&&pr<24&&Math.abs(pe)<1.2+pr*.05){rg=Math.min(rg,pr);if(!hit.has(o)){hit.add(o);o.v.x=-gx*16;o.v.z=-gz*16;o.v.y=7;o.on=false;o.kb=.6;o.sl=0}}});const m=new T.Mesh(new T.SphereGeometry(.2,8,8),new T.MeshBasicMaterial({color:0xffd23f}));m.scale.set(1,1,2.5);m.position.set(b.p.x+gx*.7,b.p.y+1,b.p.z+gz*.7);m.rotation.y=Math.atan2(gx,gz);S.add(m);BUL.push({m,fx:gx,fz:gz,t:rg/32})})}
else if(s==7)b.bs=2;
else if(s==8){ring(b.p.x,b.p.y,b.p.z,0x66ccff);B.forEach(o=>{if(o===b||o.out)return;const dx=o.p.x-b.p.x,dz=o.p.z-b.p.z;if(Math.hypot(dx,dz)<9&&Math.abs(o.p.y-b.p.y)<3)o.slow=2})}
else if(s==9){b.ddx=fx;b.ddz=fz;b.rl=1.2}
else if(s==10){b.v.x=fx*15;b.v.z=fz*15;b.v.y=10;b.on=false;b.kb=.7}
else if(s==11||s==14){let t=null,d=s==11?14:25;const cs=[];B.forEach(o=>{if(o===b||o.out||(s==11&&o.stn>0))return;const dx=o.p.x-b.p.x,dz=o.p.z-b.p.z,dd=Math.hypot(dx,dz);if((s==11||dx*fx+dz*fz>0)&&dd<d){cs.push(o);if(!t||dd<Math.hypot(t.p.x-b.p.x,t.p.z-b.p.z))t=o}});if(t){if(s==11)t.stn=1.5;else{ring(b.p.x,b.p.y,b.p.z,0xffffff);const px=b.p.x,py=b.p.y,pz=b.p.z;b.p.set(t.p.x,t.p.y,t.p.z);t.p.set(px,py,pz);b.v.set(0,0,0);t.v.set(0,0,0);ring(b.p.x,b.p.y,b.p.z,0xffffff)}}}
else if(s==12){ring(b.p.x,b.p.y,b.p.z,0x4d8cff,14,1,.5);ring(b.p.x,b.p.y,b.p.z,0xc77dff,9,1,.5);B.forEach(o=>{if(o===b||o.out)return;const dx=b.p.x-o.p.x,dz=b.p.z-o.p.z,dd=Math.hypot(dx,dz);if(-(dx*fx+dz*fz)>0&&dd<14&&dd>1.5){o.v.x=dx/dd*14;o.v.z=dz/dd*14;o.v.y=4;o.on=false;o.kb=.5;o.sl=0;o.mg=.6}})}
else if(s==13){ring(b.p.x,b.p.y,b.p.z,0xb388ff);for(const L of [8,6,4,2]){const nx=b.p.x+fx*L,nz=b.p.z+fz*L;if(gAt(nx,nz,b.p.y)){b.p.x=nx;b.p.z=nz;ring(nx,b.p.y,nz,0xb388ff);break}}}
else if(s==16){const qs=PL.filter(q=>q.alive&&q.w>=2.4&&q.z>FIN+3);if(qs.length){const q=qs[Math.floor(Math.random()*qs.length)];ring(b.p.x,b.p.y,b.p.z,0xffd23f);b.p.set(q.x+(Math.random()-.5)*(q.w-1),q.top+.1,q.z+(Math.random()-.5)*(q.d-1));b.v.set(0,0,0);ring(b.p.x,b.p.y,b.p.z,0xffd23f)}}
else if(s==15){const m=new T.Mesh(new T.SphereGeometry(.35,10,8),new T.MeshBasicMaterial({color:0xff4d4d}));m.scale.y=.5;m.position.set(b.p.x,b.p.y+.2,b.p.z);S.add(m);TRP.push({m,x:b.p.x,z:b.p.z,y:b.p.y,t:12,o:b})}}
function assignSkins(s){setSkin(me,s);const pool=SK.map((_,i)=>i).filter(i=>i!==s);for(let i=pool.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[pool[i],pool[j]]=[pool[j],pool[i]]}let n=0;B.forEach(b=>{if(b===me)return;setSkin(b,pool[n++])})}
const bc=[0xffb703,0x4cc9f0,0x80ed99,0xc77dff,0xff6b6b,0xf72585,0x90be6b,0xf9c74f];
function Bean(col,i){const g=new T.Group(),mt=new T.MeshLambertMaterial({color:col});
const b=new T.Mesh(new T.CylinderGeometry(.5,.5,.8,16),mt);b.position.y=.9;
const t=new T.Mesh(new T.SphereGeometry(.5,16,12),mt);t.position.y=1.3;const u=t.clone();u.position.y=.5;g.add(b,t,u);
const e=new T.MeshBasicMaterial({color:0xffffff}),k=new T.MeshBasicMaterial({color:0x222222});
[-.18,.18].forEach(x=>{const w=new T.Mesh(new T.SphereGeometry(.14,8,8),e);w.position.set(x,1.45,.4);const q=new T.Mesh(new T.SphereGeometry(.07,8,8),k);q.position.set(x,1.45,.52);g.add(w,q)});
return{g:buildG(SK[i%SK.length]),p:new T.Vector3(),v:new T.Vector3(),on:false,cp:0,fin:0,sl:0,cd:0,kb:0,inv:0,acd:0,sh:0,fl:0,bs:0,ds:0,ddx:0,ddz:1,sdx:0,sdz:1,id:i,sk:.72+Math.random()*.22}}
const B=Array.from({length:16},(_,i)=>Bean(0,i));let me=B[3];let sel=0;assignSkins(0);
let diff=1,round=1,usedMaps=[],lastCp=0,t=0,last=performance.now(),state='menu',cd=0,run=0,done=0,jh=false,sh=false,ah=false,jx=0,jz=0;const keys={};
// ---- PeerJS multiplayer: host is player 1, guest is player 2; remaining slots stay bots.
let netMode='solo',peer=null,conn=null,roomCode='',remoteInput={x:0,z:0,jump:false,slide:false,skill:false},netTick=0,lastNetState='';
const guestPlayer=B[4];
function netStatus(v){$('netstatus').textContent=v}
function cleanupNet(){try{if(conn)conn.close()}catch(e){}try{if(peer)peer.destroy()}catch(e){}conn=null;peer=null;netMode='solo';roomCode='';remoteInput={x:0,z:0,jump:false,slide:false,skill:false};}
function makeRoomCode(){return Math.random().toString(36).slice(2,7).toUpperCase()}
function setupHost(){
 cleanupNet();roomCode=makeRoomCode();netMode='host';
 peer=new Peer('jellydash-'+roomCode);
 peer.on('open',()=>netStatus('방 코드: '+roomCode+' · 친구에게 코드를 알려주세요.'));
 peer.on('connection',c=>{if(conn){c.close();return}conn=c;netStatus('친구가 참가했습니다! 2명이 함께 플레이합니다.');wireConnection();});
 peer.on('error',e=>netStatus('연결 오류: '+e.type+' · 다시 방을 만들어 주세요.'));
}
function setupGuest(code){
 cleanupNet();roomCode=code.toUpperCase();netMode='guest';me=B[4];
 peer=new Peer();
 peer.on('open',()=>{conn=peer.connect('jellydash-'+roomCode,{reliable:true});conn.on('open',()=>{netStatus('방에 연결됐습니다. 방장이 시작할 때까지 기다리세요.');wireConnection();});conn.on('error',()=>netStatus('방 연결에 실패했습니다. 코드와 방장 상태를 확인하세요.'));});
 peer.on('error',e=>netStatus('연결 오류: '+e.type));
}
function wireConnection(){
 conn.on('data',data=>{
  if(netMode==='host'&&data.type==='input')remoteInput=data.input;
  if(netMode==='guest'&&data.type==='state')applyNetState(data);
  if(netMode==='guest'&&data.type==='hello')netStatus('방에 연결됐습니다. 방장이 시작할 때까지 기다리세요.');
 });
 conn.on('close',()=>{netStatus('친구와 연결이 끊겼습니다. 혼자 계속할 수 있습니다.');if(netMode==='guest'){state='menu';$('menu').hidden=false;netMode='solo';me=B[3];}conn=null;});
 if(netMode==='host'){conn.send({type:'hello'});sendNetState(true);}
}
function sendNetState(force=false){
 if(netMode!=='host'||!conn||!conn.open)return;
 const now=performance.now();if(!force&&now-netTick<50)return;netTick=now;
 const data={type:'state',map:curMap,round,state,run,cd,done,players:B.map(b=>({x:b.p.x,y:b.p.y,z:b.p.z,vx:b.v.x,vy:b.v.y,vz:b.v.z,rotation:b.g.rotation.y,cp:b.cp,fin:b.fin,out:!!b.out,skin:b.sid,scale:b.g.scale.y})),message:$('msg').textContent};
 try{conn.send(data)}catch(e){}
}
function applyNetState(d){
 if(d.map!==curMap)loadMap(d.map);
 if(d.state!==state){state=d.state;if(state==='menu'){$('menu').hidden=false;$('end').hidden=true}else{$('menu').hidden=true;$('end').hidden=true}}
 round=d.round;run=d.run;cd=d.cd;done=d.done;
 d.players.forEach((v,i)=>{const b=B[i];if(!b)return;if(b.sid!==v.skin)setSkin(b,v.skin);b.p.set(v.x,v.y,v.z);b.v.set(v.vx,v.vy,v.vz);b.g.rotation.y=v.rotation;b.cp=v.cp;b.fin=v.fin;b.out=v.out;b.g.visible=!v.out;b.g.scale.y=v.scale});
 msg(d.message||'');$('rd').textContent=round+'라운드 · '+MAPS[curMap].e+' '+MAPS[curMap].n;
 $('rk').textContent=(me.fin||1+B.filter(o=>o!==me&&!o.out&&(o.fin||o.p.z<me.p.z)).length)+'/16';$('tm').textContent=run.toFixed(1);
 if(state==='res'){$('et').textContent='라운드 결과';$('es').textContent='방장이 다음 라운드를 진행합니다.';$('end').hidden=false;$('nx').hidden=true}
}
function sendGuestInput(){
 if(netMode!=='guest'||!conn||!conn.open)return;
 const ax=jx+(keys.d?1:0)-(keys.a?1:0),az=jz+(keys.s?1:0)-(keys.w?1:0);
 conn.send({type:'input',input:{x:ax,z:az,jump:jh||keys[' '],slide:sh||keys.shift||keys.c,skill:ah||keys.f}});
 ah=false;
}

function reset(){done=0;lastCp=0;TRP.splice(0).forEach(u=>S.remove(u.m));PL.forEach(q=>{q.alive=true;q.st=0;q.hit=0;q.m.position.y=q.top-.5});
const sl=B.map((_,i)=>i);for(let i=sl.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[sl[i],sl[j]]=[sl[j],sl[i]]}
B.forEach((b,i)=>{const s=sl[i];if(b.out){b.g.visible=false;b.p.set(0,-100,0);return}b.g.visible=true;b.p.set(-7.7+(s%8)*2.2,0,3-Math.floor(s/8)*3);b.v.set(0,0,0);b.cp=0;b.fin=0;b.sl=0;b.kb=0;b.cd=0;b.inv=0;b.acd=b.kd==16?20:0;b.sh=0;b.fl=0;b.bs=0;b.ds=0;b.slow=0;b.stn=0;b.rl=0;b.g.rotation.y=Math.PI;if(b!==me){const L=[[.55,.7],[.9,1.05],[1.05,1.15],[1.15,1.25]][diff];b.sk=L[0]+Math.random()*(L[1]-L[0]);b.sm=[1,1,1.04,1.18][diff]}})}
reset();
function step(b,dt,ix,iz,jmp,sld,abl){if(b.stn>0){b.stn-=dt;ix=0;iz=0;jmp=false;sld=false;abl=false;b.sl=0;b.rl=0}if(sld&&b.sl<=0&&b.cd<=0){const h=Math.hypot(b.v.x,b.v.z);b.sdx=h>1?b.v.x/h:Math.sin(b.g.rotation.y);b.sdz=h>1?b.v.z/h:Math.cos(b.g.rotation.y);b.sl=b.st.sd;b.cd=b.st.sc;if(!b.on)b.v.y=3}
b.cd-=dt;b.acd-=dt;b.sh-=dt;b.fl-=dt;b.bs-=dt;if(b.slow>0)b.slow-=dt;if(b.mg>0)b.mg-=dt;if(b.rl>0){b.rl-=dt;ix=b.ddx;iz=b.ddz}if(b.sl>0){b.sl-=dt;ix=b.sdx;iz=b.sdz}const sp=(b.sl>0?b.st.sm:1)*(b.sm||1)*b.st.s*(b.bs>0?1.8:1)*(b.slow>0?.45:1)*(b.rl>0?2.1:1);b.g.scale.y=b.sl>0?.55:1;if(b.kb>0)b.kb-=dt;b.g.rotation.x=(b.kb>0&&!b.on)||b.rl>0?b.g.rotation.x+dt*14:0;
const l=Math.hypot(ix,iz);if(l>1){ix/=l;iz/=l}
const k=Math.min(1,dt*(b.sl>0?10:b.on?12:b.kb>0?.8:b.st.a));b.v.x+=(ix*8*sp-b.v.x)*k;b.v.z+=(iz*8*sp-b.v.z)*k;
if(jmp&&b.on){b.v.y=b.st.j;b.on=false}
if(abl&&b.acd<=0&&(b.kd!=0||b.on||b.v.y>=b.st.j-.01))useSkill(b);if(b.ds>0){b.ds-=dt;b.v.x=b.ddx*34;b.v.z=b.ddz*34;b.v.y=0}else b.v.y-=(b.fl>0?7:b.st.g)*dt;if(b.fl>0&&b.v.y<-3)b.v.y=-3;const py=b.p.y;b.p.addScaledVector(b.v,dt);b.on=false;
for(const q of PL){if(!q.alive)continue;
if(Math.abs(b.p.x-q.x)<q.w/2+.3&&Math.abs(b.p.z-q.z)<q.d/2+.3&&b.v.y<=0&&py>=q.top-.9&&b.p.y<=q.top){b.p.y=q.top;b.v.y=0;b.on=true;b.gq=q;b.p.x+=q.dx;if(q.f)q.hit=1}}
if(b.on&&b.gq&&b.gq.cpi>=0)b.cp=Math.max(b.cp,b.gq.cpi);
if(Math.hypot(b.v.x,b.v.z)>1)b.g.rotation.y=Math.atan2(b.v.x,b.v.z);if(b.pc>0)b.pc-=dt;if(b.sh>0||b.rl>0)B.forEach(o=>{if(o===b||o.pc>0||o.out)return;const dx=o.p.x-b.p.x,dz=o.p.z-b.p.z,d=Math.hypot(dx,dz);if(d<1.6&&Math.abs(o.p.y-b.p.y)<2){o.v.x=dx/(d||1)*10;o.v.z=dz/(d||1)*10;o.v.y=4;o.on=false;o.kb=.3;o.sl=0;o.pc=.5}});b.fx.visible=b.sh>0||b.fl>0||b.bs>0||b.stn>0||b.slow>0||b.mg>0;if(b.fx.visible)b.fx.material.color.setHex(b.mg>0?0xc77dff:b.stn>0?0xaee9ff:b.slow>0?0x4d8cff:b.sh>0?0xffe066:b.fl>0?0x9ee7ff:0xffa040)}
function gAt(x,z,y){return PL.some(q=>q.alive&&Math.abs(x-q.x)<q.w/2&&Math.abs(z-q.z)<q.d/2&&q.top<=y+.9&&q.top>=y-3)}
function ai(b,dt){const amp=b.p.z<NW[0]&&b.p.z>NW[1]?0:1.5;let tx=Math.sin(t*.7+b.id*2)*amp;
let nx=null,nd=99;for(const q of PL){if(q.alive&&q.w<8&&q.z<b.p.z-1&&q.top<=b.p.y+1.7){const d=b.p.z-q.z;if(d<9&&(d<nd-.01||(Math.abs(d-nd)<.01&&Math.abs(q.x-b.p.x)<Math.abs(nx.x-b.p.x)))){nd=d;nx=q}}}if(nx)tx=nx.x;
let ix=Math.max(-1,Math.min(1,(tx-b.p.x)*.6)),jmp=false;
if(b.on){if(!gAt(b.p.x+b.v.x*.2,b.p.z-[.8,1.8,2.3,2.8][diff],b.p.y)||Math.random()<.004)jmp=true}
if(b.on&&!jmp&&SP.some(s=>Math.abs(s.top-b.p.y)<1&&b.p.z-s.z>0&&b.p.z-s.z<2.5&&Math.abs(b.p.x-s.x)<s.L+.5)&&Math.random()<[.03,.06,.1,.14][diff])jmp=true;
let ab=false;if(b.acd<=0){const s=b.kd,r=Math.random()<dt*[1.2,2,3,4.5][diff];
if(s==0)ab=jmp&&Math.random()<[.3,.5,.7,.9][diff];else if(s==2||s==3)ab=!b.on&&b.v.y<-2&&Math.random()<dt*[1,2,3,4][diff];
else if(s==5)ab=r&&B.some(o=>o!==b&&Math.hypot(o.p.x-b.p.x,o.p.z-b.p.z)<5);
else if(s==6)ab=r&&B.some(o=>o!==b&&o.p.z<b.p.z-1&&o.p.z>b.p.z-22&&Math.abs(o.p.x-b.p.x)<3);
else if(s==10)ab=jmp&&Math.random()<[.3,.5,.7,.9][diff];else if(s==8||s==11||s==12||s==14)ab=r&&B.some(o=>!o.out&&o!==b&&o.p.z<b.p.z-1&&o.p.z>b.p.z-12);else ab=r}
step(b,dt,ix,-b.sk,jmp,b.on&&!jmp&&(!nx||nd>6)&&b.sl<=0&&b.cd<=0&&gAt(b.p.x+b.v.x*.9,b.p.z-4.5,b.p.y)&&Math.random()<dt*[2.5,6,10,15][diff],ab)}
function world(dt){for(const q of PL){q.dx=0;
if(q.mv){const nx=q.x0+Math.sin(t*q.mv.s+q.mv.ph)*q.mv.a;q.dx=nx-q.x;q.x=nx;q.m.position.x=nx}
if(q.f){if(q.hit&&q.st==0){q.st=1;q.t=[.75,.45,.3,.2][diff]}q.hit=0;
if(q.st==1){q.t-=dt;q.m.position.x=q.x+(Math.random()-.5)*.12;if(q.t<=0){q.st=2;q.t=q.rs||1.5;q.alive=false}}
else if(q.st==2){q.m.position.y-=dt*20;q.t-=dt;if(q.t<=0){q.st=0;q.alive=true;q.m.position.set(q.x,q.top-.5,q.z)}}}}
for(const s of SP){s.a+=s.sp*[.9,1.25,1.6,2][diff]*dt;s.m.rotation.y=s.a;const dx=Math.cos(s.a),dz=-Math.sin(s.a),nx=Math.sin(s.a),nz=Math.cos(s.a),sg=-Math.sign(s.sp);
for(const b of B){const rx=b.p.x-s.x,rz=b.p.z-s.z,al=rx*dx+rz*dz,pe=rx*nx+rz*nz;
if(!(b.sh>0)&&b.inv<=0&&Math.abs(al)<s.L&&Math.abs(pe)<.85&&b.p.y<s.top+1.2&&b.p.y>s.top-1){b.v.x=nx*sg*18*b.st.kb;b.v.z=nz*sg*18*b.st.kb;b.v.y=11*Math.max(.7,b.st.kb);b.p.x+=nx*sg*.5;b.p.z+=nz*sg*.5;b.on=false;b.kb=.7*b.st.kb;b.sl=0}}}}
function msg(s){$('msg').textContent=s}
function loop(n){requestAnimationFrame(loop);const dt=Math.min(.033,(n-last)/1000);last=n;if(paused){R.render(S,C);return}if(netMode==='guest'){sendGuestInput();t+=dt;const p=me.p,cp=Math.cos(camPitch),D=11;C.position.lerp(new T.Vector3(p.x+Math.sin(camYaw)*cp*D,p.y+1.2+Math.sin(camPitch)*D,p.z+Math.cos(camYaw)*cp*D),Math.min(1,dt*8));C.lookAt(p.x,p.y+1.2,p.z);R.render(S,C);return}t+=dt;
if(state=='cd'){cd-=dt;msg(cd>0?Math.ceil(cd):'출발!');if(cd<=0){state='run';run=0;setTimeout(()=>{if(state!='cd')msg('')},800)}}
else if(state=='run'){run+=dt;if(run>=900)endRound()}
world(dt);for(let i=FXR.length-1;i>=0;i--){const u=FXR[i];u.t+=dt;const k=u.t/(u.d||.45),sc=(u.a??1)+((u.b??5.5)-(u.a??1))*k;u.m.scale.set(sc,sc,1);u.m.material.opacity=.85*(1-k);if(k>=1){S.remove(u.m);FXR.splice(i,1)}}for(let i=TRP.length-1;i>=0;i--){const u=TRP[i];u.t-=dt;let hit=false;if(state=='run')for(const o of B){if(o.out||o===u.o)continue;if(Math.hypot(o.p.x-u.x,o.p.z-u.z)<1.1&&Math.abs(o.p.y-u.y)<1.5){hit=true;const dx=o.p.x-u.x,dz=o.p.z-u.z,dd=Math.hypot(dx,dz)||1;o.v.x=dx/dd*10;o.v.z=dz/dd*10;o.v.y=12;o.on=false;o.kb=.7;o.sl=0}}if(hit)ring(u.x,u.y,u.z,0xff4d4d);if(hit||u.t<=0){S.remove(u.m);TRP.splice(i,1)}}
for(let i=BUL.length-1;i>=0;i--){const u=BUL[i];u.m.position.x+=u.fx*32*dt;u.m.position.z+=u.fz*32*dt;u.t-=dt;if(u.t<=0){S.remove(u.m);BUL.splice(i,1)}}const live=state=='run'||state=='end';
for(const b of B){
if(b.out)continue;if(b===me){const go=state=='run'&&!b.fin;const ax=jx+(keys.d?1:0)-(keys.a?1:0),az=jz+(keys.s?1:0)-(keys.w?1:0),cy=Math.cos(camYaw),sy=Math.sin(camYaw);step(b,dt,go?ax*cy+az*sy:0,go?-ax*sy+az*cy:0,go&&(jh||keys[' ']),go&&(sh||keys.shift||keys.c),go&&ah);ah=false}
else if(live&&!b.fin&&netMode==='host'&&b===guestPlayer&&conn&&conn.open){
 const r=remoteInput;step(b,dt,r.x,-r.z,r.jump,r.slide,r.skill);remoteInput.skill=false;
 }else if(live&&!b.fin&&!(netMode==='guest'))ai(b,dt);else step(b,dt,0,0,0);
if(b.p.y<-8){const q=CPQ[b.cp]||CPQ[0];b.p.set(q.sp.x+(Math.random()-.5),q.top+1.5,q.sp.z);b.v.set(0,0,0);b.kb=0;b.sl=0;b.ds=0;b.fl=0;b.rl=0;b.stn=0}
if(!b.fin&&b.p.z<FIN&&b.p.y>FY){b.fin=++done;if(b===me){msg('골인! '+b.fin+'등');setTimeout(()=>{if(state=='run')msg('')},1500);if(0){$('et').textContent=b.fin==1?'🥇 1등! 우승!':b.fin+'등';$('es').textContent='기록 '+run.toFixed(1)+'초';setTimeout(()=>$('end').hidden=false,900)}}if((netMode==='host'&&done>=QN[round-1])||(netMode!=='host'&&((done>=QN[round-1]&&round<3)||b===me)))endRound()}
b.g.position.copy(b.p);if(b.inv>0)b.inv-=dt;if(state=='menu'&&b===me)b.g.rotation.y=t*1.2}
const act=B.filter(b=>!b.out),rank=me.fin||1+act.filter(o=>o!==me&&(o.fin||o.p.z<me.p.z)).length;
PL.forEach(q=>{if(q.flag)q.flag.material.color.setHex(me.cp>=q.cpi?0x4cff6a:0xdddddd)});if(me.cp>lastCp)lastCp=me.cp;
$('pb').hidden=!(state=='cd'||state=='run');const abn=$('ab');abn.textContent=me.acd>1e6?'사용 완료':me.acd>0?Math.ceil(me.acd):SK[me.sid].d;abn.style.opacity=me.acd>0?.5:1;
$('rk').textContent=rank+'/'+act.length;$('tm').textContent=run.toFixed(1);
camYaw+=((keys.q||keys.arrowleft?1:0)-(keys.e||keys.arrowright?1:0))*dt*2;camPitch=Math.max(.15,Math.min(1.3,camPitch+((keys.arrowdown?1:0)-(keys.arrowup?1:0))*dt*1.5));const mn=state=='menu',p=me.p,cp=Math.cos(mn?.2:camPitch),D=mn?6.5:11;C.position.lerp(new T.Vector3(p.x+Math.sin(camYaw)*cp*D,p.y+1.2+Math.sin(camPitch)*D,p.z+Math.cos(camYaw)*cp*D),Math.min(1,dt*8));C.lookAt(p.x,p.y+1.2,p.z);
R.render(S,C);sendNetState()}
requestAnimationFrame(loop);
// ---- input
let camYaw=0,camPitch=.55,cid=null,lx=0,ly=0;const cv=R.domElement;
cv.addEventListener('pointerdown',e=>{cid=e.pointerId;lx=e.clientX;ly=e.clientY;cv.setPointerCapture(cid)});
cv.addEventListener('pointermove',e=>{if(e.pointerId!=cid)return;camYaw-=(e.clientX-lx)*.008;camPitch=Math.max(.15,Math.min(1.3,camPitch+(e.clientY-ly)*.006));lx=e.clientX;ly=e.clientY});
['pointerup','pointercancel'].forEach(k=>cv.addEventListener(k,()=>cid=null));
const joy=$('joy'),kn=$('knob');let jid=null;
function jm(e){const r=joy.getBoundingClientRect();let dx=e.clientX-(r.left+60),dz=e.clientY-(r.top+60);const l=Math.hypot(dx,dz);if(l>50){dx=dx/l*50;dz=dz/l*50}
jx=dx/50;jz=dz/50;kn.style.transform=`translate(${dx}px,${dz}px)`}
joy.addEventListener('pointerdown',e=>{jid=e.pointerId;joy.setPointerCapture(jid);jm(e)});
joy.addEventListener('pointermove',e=>{if(e.pointerId==jid)jm(e)});
['pointerup','pointercancel'].forEach(k=>joy.addEventListener(k,()=>{jid=null;jx=jz=0;kn.style.transform=''}));
const jb=$('jb');jb.addEventListener('pointerdown',()=>jh=true);['pointerup','pointercancel','pointerleave'].forEach(k=>jb.addEventListener(k,()=>jh=false));
addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;if(e.key.toLowerCase()=='f')ah=true;if((state=='cd'||state=='run')&&(e.key=='Escape'||e.key.toLowerCase()=='p'))pz(!paused);if(e.key==' '||e.key.startsWith('Arrow'))e.preventDefault()});
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
let bag=[],lastPick=-1;
function pickMap(){if(!bag.length){bag=MAPS.map((_,i)=>i);for(let i=bag.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[bag[i],bag[j]]=[bag[j],bag[i]]}if(bag[bag.length-1]==lastPick)bag.unshift(bag.pop())}return lastPick=bag.pop()}
function spin(list,k,title,done,loops){const rl=$('rl'),box=$('rlc');$('menu').hidden=true;$('end').hidden=true;rl.hidden=false;$('rlt').textContent=title;box.innerHTML='';box.style.gridTemplateColumns='repeat('+(list.length>5?4:list.length)+',1fr)';
const cs=list.map(m=>{const d=document.createElement('div');d.className='rc';d.innerHTML='<span style="font-size:26px">'+m.e+'</span><br>'+m.n;box.appendChild(d);return d});
const n=list.length*loops+k;let i=0;
(function tick(){cs.forEach((c,j)=>c.classList.toggle('on',j==i%list.length));
if(i>=n){$('rlt').textContent=list[k].e+' '+list[k].n+'!';setTimeout(()=>{rl.hidden=true;box.style.gridTemplateColumns='';done()},900);return}
const d=35+Math.pow(i/n,3)*420;i++;setTimeout(tick,d)})()}
const QN=[10,6,3];
function endRound(){if(state!='run')return;state='res';msg('');
const act=B.filter(b=>!b.out),Q=QN[round-1];
const ord=act.slice().sort((a,b)=>a.fin&&b.fin?a.fin-b.fin:a.fin?-1:b.fin?1:a.p.z-b.p.z);
ord.forEach((b,i)=>b.rk=i+1);
const win=ord.slice(0,Q),lose=ord.slice(Q);lose.forEach(b=>b.out=true);
const em=a=>a.map(b=>SK[b.sid].e).join(' '),ok=!me.out;let t1,t2;
if(round<3){t1=ok?'🎉 '+round+'라운드 통과! ('+me.rk+'등)':'😢 탈락… ('+me.rk+'등)';t2='생존 '+win.length+'명\n'+em(win)+(lose.length?'\n\n탈락 '+lose.length+'명\n'+em(lose):'')}
else{t1=['🥇 우승!','🥈 2등!','🥉 3등!'][me.rk-1]||me.rk+'등';t2=win.map((b,i)=>['🥇','🥈','🥉'][i]+' '+SK[b.sid].e+' '+SK[b.sid].n+(b===me?' (나)':'')).join('\n')}
$('nx').hidden=!(ok&&round<3);
setTimeout(()=>{$('et').textContent=t1;$('es').textContent=t2;$('end').hidden=false},900)}
function nextRound(){if(netMode==='guest')return;round++;const pool=MAPS.map((_,i)=>i).filter(i=>!usedMaps.includes(i));const k=pool.length?pool[Math.floor(Math.random()*pool.length)]:curMap;usedMaps.push(k);loadMap(k);begin()}
function start(){if(netMode==='guest')return;if(netMode==='solo')netStatus('혼자 플레이 · 봇 15명');round=1;B.forEach(b=>b.out=false);const go=()=>{if(mapSel>=0)return begin();roulette()};
if(skRand){let k;do k=Math.floor(Math.random()*SK.length);while(k==sel);spin(SK,k,'캐릭터를 고르는 중...',()=>{sel=k;assignSkins(k);go()},1)}else go()}
function begin(){reset();if(round==1)usedMaps=[curMap];$('rd').textContent=round+'라운드 · '+MAPS[curMap].e+' '+MAPS[curMap].n;$('menu').hidden=true;$('end').hidden=true;run=0;cd=3;state='cd'}
function roulette(){const rl=$('rl'),box=$('rlc');$('menu').hidden=true;$('end').hidden=true;rl.hidden=false;$('rlt').textContent='맵을 고르는 중...';box.innerHTML='';
const cs=MAPS.map(m=>{const d=document.createElement('div');d.className='rc';d.innerHTML='<span style="font-size:26px">'+m.e+'</span><br>'+m.n;box.appendChild(d);return d});
const k=pickMap(),n=MAPS.length*4+k;let i=0;
(function tick(){cs.forEach((c,j)=>c.classList.toggle('on',j==i%MAPS.length));
if(i>=n){$('rlt').textContent=MAPS[k].e+' '+MAPS[k].n+'!';setTimeout(()=>{rl.hidden=true;loadMap(k);begin()},1000);return}
const d=50+i*i*.5;i++;setTimeout(tick,d)})()}
$('go').onclick=start;$('re').onclick=start;$('nx').onclick=nextRound;
$('hostBtn').onclick=()=>setupHost();
$('joinBtn').onclick=()=>{const code=$('roomInput').value.trim();if(!code){netStatus('친구에게 받은 방 코드를 입력하세요.');return}setupGuest(code)};
let paused=false;
function pz(v){paused=v;$('ps').hidden=!v;if(v){jx=jz=0;jh=sh=ah=false;kn.style.transform=''}}
$('pb').onclick=()=>pz(true);$('rs').onclick=()=>pz(false);$('rt').onclick=()=>{pz(false);begin()};$('ex').onclick=()=>{pz(false);$('mn').onclick()};
$('ab').addEventListener('pointerdown',()=>ah=true);const sb=$('sb');sb.addEventListener('pointerdown',()=>sh=true);['pointerup','pointercancel','pointerleave'].forEach(k=>sb.addEventListener(k,()=>sh=false));
$('mn').onclick=()=>{B.forEach(b=>b.out=false);reset();state='menu';$('end').hidden=true;$('menu').hidden=false;msg('')};
let mapSel=0;const mpd=$('maps');MAPS.forEach((m,i)=>{const b=document.createElement('button');b.className='mp'+(i==0?' on':'');b.textContent=m.e+' '+m.n;b.onclick=()=>{mapSel=i;loadMap(i);reset();mpd.querySelectorAll('.mp').forEach(x=>x.classList.toggle('on',x===b))};mpd.appendChild(b)});
const rb=document.createElement('button');rb.className='mp';rb.textContent='🎲 랜덤';rb.onclick=()=>{mapSel=-1;mpd.querySelectorAll('.mp').forEach(x=>x.classList.toggle('on',x===rb))};mpd.appendChild(rb);
const skd=$('skins');$('abil').textContent=SK[0].e+' '+SK[0].n+': '+SK[0].d+' · '+SK[0].x;SK.forEach((s,i)=>{const b=document.createElement('button');b.className='sk'+(i==0?' on':'');b.dataset.s=i;b.innerHTML='<span style="font-size:26px">'+s.e+'</span><br>'+s.n;skd.appendChild(b)});
document.querySelectorAll('.sk').forEach(b=>b.onclick=()=>{skRand=false;sel=+b.dataset.s;assignSkins(sel);$('abil').textContent=SK[sel].e+' '+SK[sel].n+': '+SK[sel].d+' · '+SK[sel].x;document.querySelectorAll('.sk').forEach(x=>x.classList.toggle('on',x===b))});
let skRand=false;
function pickSkin(){let k;do k=Math.floor(Math.random()*SK.length);while(k==sel);sel=k;assignSkins(k);$('abil').textContent=SK[k].e+' '+SK[k].n+': '+SK[k].d+' · '+SK[k].x}
const rsb=document.createElement('button');rsb.className='sk';rsb.innerHTML='<span style="font-size:26px">🎲</span><br>랜덤';rsb.onclick=()=>{skRand=true;$('abil').textContent='🎲 시작할 때 캐릭터가 랜덤으로 정해져요';document.querySelectorAll('.sk').forEach(x=>x.classList.toggle('on',x===rsb))};skd.appendChild(rsb);
document.querySelectorAll('.dif').forEach(b=>b.onclick=()=>{diff=+b.dataset.d;document.querySelectorAll('.dif').forEach(x=>x.classList.toggle('on',x===b))});
</script></body></html>
