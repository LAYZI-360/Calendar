[index-2.html](https://github.com/user-attachments/files/36267820/index-2.html)
<!DOCTYPE html>
<html lang="ru"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<title>Рабочий календарь</title>
<style>
:root{--bg:#fff;--fg:#000;--mut:#8e8e93;--line:#e5e5ea;--card:#f2f2f7;--red:#ff3b30;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#000;--fg:#fff;--line:#2c2c2e;--card:#1c1c1e;--red:#ff453a}}
:root[data-theme="dark"]{--bg:#000;--fg:#fff;--line:#2c2c2e;--card:#1c1c1e;--red:#ff453a}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:var(--bg);color:var(--fg);font:16px -apple-system,"SF Pro Text",Helvetica,Arial,sans-serif}
#app{max-width:480px;margin:0 auto;padding:8px 12px 220px}
button{font:inherit;color:var(--fg);background:var(--card);border:0;border-radius:20px;height:36px;min-width:36px;padding:0 12px;cursor:pointer}
input{font:inherit;background:var(--bg);color:var(--fg);border:1px solid var(--line);border-radius:8px;height:34px;padding:0 8px;min-width:0}
.top{display:flex;justify-content:flex-end;margin-bottom:6px}
.nav{position:relative;min-height:36px;display:flex;align-items:center;justify-content:space-between;margin-bottom:6px}
.nav .mt{position:absolute;left:50%;transform:translateX(-50%);font-size:22px;font-weight:700;white-space:nowrap;pointer-events:none}.nav .l,.nav .r{display:flex;gap:6px}.nav button{font-size:20px}.pill{font-size:15px!important}
.wd,.grid{display:grid;grid-template-columns:repeat(7,1fr)}
.wd div{text-align:center;color:var(--mut);font-size:12px;padding:4px 0;border-bottom:1px solid var(--line)}
.c{position:relative;min-height:78px;border-top:1px solid var(--line);display:flex;flex-direction:column;align-items:center;padding-top:6px;cursor:pointer}
.c .n{width:30px;height:30px;line-height:30px;text-align:center;border-radius:50%;font-size:18px}
.c.we .n{color:var(--mut)}.c.td .n{background:var(--red);color:#fff;font-weight:700}.c.sel .n{outline:2px solid var(--mut)}
.dot{position:absolute;top:6px;right:7px;width:8px;height:8px;border-radius:50%}
.c small{font-size:10px;color:var(--mut);line-height:1;margin-top:3px;white-space:nowrap}
.am{margin-top:3px;font-size:11px;font-weight:600;line-height:1.1;padding:2px 6px;border-radius:6px;background:color-mix(in srgb,var(--oc,#888) 30%,transparent);pointer-events:none}
.tot{margin-top:10px;border-top:1px solid var(--line);padding-top:8px;font-size:14px}
.to{margin-bottom:14px}.t1{display:grid;grid-template-columns:minmax(0,1fr) auto minmax(0,1fr);align-items:center;gap:6px;font-size:15px}
.tn{justify-self:start;max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.mid{justify-self:center}
.ab{display:flex;flex-wrap:nowrap;align-items:center;justify-content:center;gap:4px;color:var(--mut);font-size:13px}.t1.ed{grid-template-columns:minmax(0,auto) 1fr auto}.t1.ed .tn{max-width:80px}.abt .gb,.abt .rb{width:28px;height:28px;min-width:28px}.abt{margin-left:2px}
.av{width:54px;text-align:right}.ad{width:34px;height:34px;border-radius:50%;padding:0;text-align:center}
.av.err{border-color:#ff453a}
.tt{justify-self:end;text-align:right;display:flex;flex-direction:column;line-height:1.15}.tt small{font-size:11px;color:var(--mut)}.tt b{font-size:15px}
.t4{text-align:right;font-size:12px;color:var(--mut);margin-top:4px}.t4 b{color:var(--fg);font-weight:600}
.t3{display:flex;justify-content:space-between;align-items:center;gap:8px;font-size:13px;color:var(--mut);margin-top:6px;text-align:left}.t3 b{color:var(--fg)}
.pb{height:30px;font-size:13px;padding:0 10px}.pb.on{background:#30d158;color:#000}.to.pd .t1,.to.pd .t3 span{opacity:.5}
.wb,.add{background:#fff;color:#000;border:1px solid #d1d1d6;height:30px;font-size:13px;padding:0 12px}
.add{width:100%;height:36px;margin-top:4px}
.leg{margin-top:18px;background:var(--card);border-radius:14px;padding:10px 12px}
.leg h4{margin:0 0 8px;font-size:13px;color:var(--mut);font-weight:500}
.row{display:flex;align-items:flex-end;gap:8px;margin-bottom:8px}
.row .nm{flex:1;align-self:flex-end;min-width:0}
.rw{display:flex;flex-direction:column}.rw small{font-size:10px;color:var(--mut);margin:0 0 2px 2px}
.rt{width:70px;text-align:right}.sc{width:54px;text-align:center}
.cd{width:26px;height:26px;border-radius:50%;padding:0;min-width:26px;flex:none;margin-bottom:4px}
.r2{align-items:center;padding-left:34px;font-size:13px;color:var(--mut);flex-wrap:wrap;margin-bottom:12px}
.bt,.abt{display:flex;gap:4px}.bt{margin-bottom:2px}.tt .abt{justify-content:flex-end;margin-top:4px}.abt:empty{display:none}
.sb,.gb,.rb{width:30px;height:30px;min-width:30px;padding:0;border-radius:50%;font-size:13px}
.sb{background:var(--bg)}.gb{background:#30d158;color:#fff}.rb{background:#ff453a;color:#fff}
.fb{margin-left:auto;display:flex;gap:6px}.fin{height:30px;font-size:13px;padding:0 10px;background:var(--bg)}.fin.on{background:#30d158;color:#fff}.ob.dn .nm,.ob.dn .rt{opacity:.55}button:disabled,input:disabled{opacity:.5;cursor:not-allowed}
.un{font-size:10px;height:18px;padding:0 6px;border-radius:9px;background:var(--bg);color:var(--mut);margin:0 0 2px;min-width:0;white-space:nowrap}
.ti.sm{width:92px}.nt{flex:1;min-width:0;height:34px;padding:0 8px}
.dot.ring{background:transparent;border:2px solid var(--fg);width:9px;height:9px}.rg{display:inline-block;width:11px;height:11px;border:2px solid var(--fg);border-radius:50%;margin-right:6px;vertical-align:-1px}
.dots .ringb{border:2px solid var(--fg);background:transparent}
.nt2{display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;font-size:9px;line-height:1.1;color:var(--mut);max-width:100%;padding:0 2px;margin-top:2px;text-align:center;word-break:break-word;pointer-events:none}
.nt2.wh{background:#fff;color:#000;border-radius:4px;padding:1px 3px}
.gt{display:flex;justify-content:space-between;font-size:15px;margin-bottom:12px;padding-bottom:8px;border-bottom:1px solid var(--line)}.gt b{font-weight:700}
.fn{width:120px;height:30px;font-size:15px;padding:0 6px}
.fgrp{display:flex;align-items:center;justify-content:center;gap:12px;margin-top:10px;padding-top:8px;border-top:1px solid var(--line);font-size:12px;color:var(--mut)}
.fgrp .ringb{width:24px;height:24px;min-width:24px;padding:0;border-radius:50%;border:2px solid var(--fg);background:transparent}.fgrp .ringb.on{outline:3px solid var(--mut);outline-offset:2px}
.ym{display:grid;grid-template-columns:repeat(3,1fr);gap:14px 8px;margin-top:10px}
.ym h5{margin:0 0 4px;font-size:15px}.ym h5.cur{color:var(--red)}
.mg{display:grid;grid-template-columns:repeat(7,1fr);font-size:9px;text-align:center;row-gap:3px}
.mg .t{background:var(--red);color:#fff;border-radius:50%}.mg .w{color:var(--mut)}.mm{cursor:pointer}
#sheet{position:fixed;left:0;right:0;bottom:0;background:var(--card);border-radius:20px 20px 0 0;padding:14px 16px calc(14px + env(safe-area-inset-bottom,0px));transform:translateY(110%);transition:transform .25s;box-shadow:0 -4px 20px rgba(0,0,0,.25);max-width:480px;margin:0 auto}
#sheet.on{transform:none}#sheet{max-height:78vh;overflow-y:auto}.sh2{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-top:10px;font-size:14px;color:var(--mut)}.ctl{display:flex;align-items:center;gap:8px}.ctl .ti{width:76px}.sh2 b{color:var(--fg);font-size:16px}
.dots{display:flex;gap:16px;justify-content:center;flex-wrap:wrap;min-height:34px}
.dots button{width:34px;height:34px;border-radius:50%;padding:0}.dots button.on{outline:3px solid var(--mut);outline-offset:2px}
.sx{display:flex;gap:8px;margin-top:12px;align-items:center;justify-content:center;font-size:13px;color:var(--mut)}
.ti{width:64px;text-align:center}.ph{height:34px;font-size:13px}.ok,.no{background:#30d158;color:#fff;padding:0;width:34px}.no{background:#ff453a}
#dr{position:fixed;inset:0;background:rgba(0,0,0,.4);display:none}#dr.on{display:block}
#dr div{position:absolute;right:0;top:0;bottom:0;width:260px;background:var(--card);padding:calc(20px + env(safe-area-inset-top,0px)) 16px}
#dr p{margin:0 0 6px;padding:12px;border-radius:10px}#dr p.a{background:var(--bg)}#dr p.m{color:var(--mut)}
.sg{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:10px 0}.sk{background:var(--card);border-radius:14px;padding:10px 12px}.sk.w{grid-column:1/-1}.sk small{display:block;font-size:11px;color:var(--mut)}.sk b{font-size:19px}
.sr{display:grid;grid-template-columns:38px 1fr auto;gap:10px;align-items:center;padding:8px 0;border-top:1px solid var(--line);font-size:14px;cursor:pointer}.sr small{display:block;font-size:11px}.bar{height:8px;border-radius:4px;background:var(--red);min-width:2px}.up{color:#30d158}.dw{color:#ff453a}
#dr p[data-a]{cursor:pointer}
#pv{position:fixed;inset:0;background:rgba(0,0,0,.88);display:none;flex-direction:column;align-items:center;justify-content:center;gap:14px;z-index:9;padding:16px}#pv.on{display:flex}#pv img{max-width:100%;max-height:75vh;border-radius:12px}#pv p{color:#fff}
html,body{overscroll-behavior:none;overflow-x:hidden;touch-action:pan-y;-webkit-text-size-adjust:100%}body{-webkit-user-select:none;user-select:none;-webkit-touch-callout:none}input,textarea{-webkit-user-select:text;user-select:text}.ta{width:100%;height:96px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--fg);padding:8px;font:16px ui-monospace,monospace;display:block;margin-bottom:8px}.dg button{margin:4px 8px 4px 0;background:var(--bg)}.dg label{display:inline-block}.hn{margin:8px 0 0;font-size:12px;color:var(--mut)}
</style></head><body>
<div id="app"></div><div id="sheet"></div>
<div id="dr"><div><p class="a" data-a="cal">Рабочий календарь</p><p data-a="stats">Статистика</p><p data-a="data">Данные: копия и импорт</p><p class="m">Скоро: заметки</p></div></div><div id="pv"></div>
<script>
const FC=['#2ec4b6','#f72585','#c8b6ff'];
const RU=['Январь','Февраль','Март','Апрель','Май','Июнь','Июль','Август','Сентябрь','Октябрь','Ноябрь','Декабрь'];
const PAL=['#af52de','#0a84ff','#e5e5ea','#ff453a','#ffd60a','#30d158','#ff9f0a','#64d2ff','#ff6482','#a2845e','#5e5ce6','#bfe33c'];
const now=new Date();
let S={y:now.getFullYear(),m:now.getMonth(),v:'m',sel:null,free:{name:'Подработка'},open:{},st:{},adv:{},adf:{},snap:null,snapK:null,
 mo:{},
 d:{}};
try{const s=localStorage.getItem('wc2');if(s){const p=JSON.parse(s);if(!p.v){const f=k=>{const[y,m]=k.split('-').map(Number);return y*12+m},seen=new Set();Object.keys(p.mo).sort((a,b)=>f(a)-f(b)).forEach(k=>{p.mo[k].o.forEach(o=>{if(!seen.has(o.id))o.own=true});p.mo[k].o.forEach(o=>seen.add(o.id))})}S.mo=p.mo;S.d=p.d;if(p.free)S.free=p.free}}catch(e){}
Object.values(S.d).forEach(x=>{if(x.fc){const i=['#ff9f0a','#64d2ff','#ff6482'].indexOf(x.fc);if(i>=0)x.fc=FC[i]}});
let H=[JSON.stringify({mo:S.mo,d:S.d,free:S.free})];
const persist=()=>{const j=JSON.stringify({v:2,ts:Date.now(),mo:S.mo,d:S.d,free:S.free});try{localStorage.setItem('wc2',j)}catch(e){}cloudSave(j)};
const save=()=>{if(S.v==='m'){const m0=S.mo[K(S.y,S.m)];if(m0)m0.auto=false}const j=JSON.stringify({mo:S.mo,d:S.d,free:S.free});if(j!==H[H.length-1]){H.push(j);if(H.length>100)H.shift()}persist()};
const K=(y,m)=>y+'-'+(m+1),$=s=>document.querySelector(s);
const isFree=x=>!!x&&!x.o&&(x.o===0||x.m!=null);
const hasDays=(k,id)=>{for(let d=1;d<=31;d++){const x=S.d[k+'-'+d];if(x&&(id==null?x.o:x.o===id))return true}return false};
const emptyM=k=>{for(let d=1;d<=31;d++)if(S.d[k+'-'+d])return false;return true};
function MO(y,m){const k=K(y,m),M=S.mo[k]||(S.mo[k]={o:[]});let yy=y,mm=m-1;if(mm<0){mm=11;yy--}
 const pk=K(yy,mm),p=S.mo[pk]?MO(yy,mm):null,keep=M.o.filter(o=>o.own||o.av||o.done||o.paid||hasDays(k,o.id));
 if(p)for(const o of p.o){if(o.done||!hasDays(pk,o.id)||(M.rm||[]).includes(o.id)||keep.some(x=>x.id===o.id||x.c===o.c))continue;keep.push({id:o.id,c:o.c,n:o.n,r:o.r,u:o.u,s:o.s,e:o.e})}
 M.o=keep;return M}
const dk=d=>K(S.y,S.m)+'-'+d;
const E=s=>String(s).replace(/&/g,'&amp;').replace(/"/g,'&quot;').replace(/</g,'&lt;');
const fmt=n=>Math.round(n).toLocaleString('ru-RU').replace(/\u00a0/g,' ');
const pt=v=>{const s=String(v||'').replace(/\D/g,'');if(!s)return;let h,m=0;if(s.length<=2)h=+s;else{h=+s.slice(0,-2);m=+s.slice(-2)}if(h>24||m>59)return;return h*60+m};
const tm=n=>{n%=1440;const h=Math.floor(n/60),m=n%60;return String(h).padStart(2,'0')+(m?':'+String(m).padStart(2,'0'):'')};
const sch=o=>[o.s??480,o.e??1020];
const win=(x,o)=>{const[s,e]=sch(o);return[x.f??s,x.t??e]};
const pay=(x,o)=>{const[s,e]=sch(o),[a,b]=win(x,o);if(o.u==='p')return Math.round(o.r*(x.q||0));if(o.u==='%')return Math.round((x.q||0)*o.r/100);if(o.u==='c'||e<=s)return 0;const w=Math.max(0,b-a);if(o.u==='h')return Math.ceil(o.r*w/60);if(w===e-s)return o.r;return Math.round(o.r*w/(e-s)/50)*50};
const dp=(x,o)=>(o.u==='c'?(x.m||0):pay(x,o))+(x.bp||0)-(x.bm||0);
const money=n=>{n=Math.round(n);return n>=1000&&n%100==0?+(n/1000).toFixed(1)+'к':String(n)};
const bts=(o,i)=>{const t=S.st[o.id];return t?'<button class="gb" data-a="'+(t==='del'?'delok':'save')+'" data-i="'+i+'">✓</button><button class="rb" data-a="cancel" data-i="'+i+'">✕</button>':'<button class="sb" data-a="exp" data-i="'+i+'">'+(S.open[o.id]?'▴':'▾')+'</button><button class="sb" data-a="delq" data-i="'+i+'"'+(o.done?' disabled':'')+'>🗑</button>'};
const advBts=(o,i)=>S.adv[o.id]==='edit'?'<button class="gb" data-a="advok" data-i="'+i+'">✓</button><button class="rb" data-a="advno" data-i="'+i+'">✕</button>':'';
const mkeys=()=>{const f=k=>{const[y,m]=k.split('-').map(Number);return y*12+m};return Object.keys(S.mo).sort((a,b)=>f(a)-f(b))};
const allT=(k0,o0)=>{let e=0,av=0;for(const k in S.mo)for(const o of S.mo[k].o){if(o.id!==o0.id)continue;av+=o.av||0;for(let d=1;d<=31;d++){const x=S.d[k+'-'+d];if(x&&x.o===o.id)e+=dp(x,o)}}return{e,av}};
const free=(M,o)=>{const u=M.o.filter(q=>q!==o).map(q=>q.c),st=o?PAL.indexOf(o.c):-1;for(let k=1;k<=PAL.length;k++){const c=PAL[(st+k)%PAL.length];if(!u.includes(c))return c}return o?o.c:null};
const ghosts=M=>[];
const UL={d:'Ставка/день',h:'Ставка/час',p:'За единицу','%':'Процент',c:'Вручную'};
const mInc=k=>{const M=S.mo[k],r={t:0,w:0,sj:0,bn:0,ob:{}};if(!M)return r;const add=(n,v)=>{r.ob[n]=(r.ob[n]||0)+v};for(let d=1;d<=31;d++){const x=S.d[k+'-'+d];if(!x)continue;const o=x.o&&M.o.find(q=>q.id===x.o);if(o){const v=dp(x,o);r.t+=v;r.w++;r.bn+=(x.bp||0)-(x.bm||0);add(o.n,v);if(x.sj){r.t+=x.sj;r.sj+=x.sj;add(S.free.name,x.sj)}}else if(isFree(x)){const v=x.m||0;r.t+=v;r.sj+=v;if(v)add(S.free.name,v)}}return r};
const dlt=(c,p)=>{if(!c&&!p)return'';const d=c-p;return'<small class="'+(d>=0?'up':'dw')+'">'+(d>=0?'▲ +':'▼ −')+fmt(Math.abs(d))+' ₽'+(p>0?' · '+Math.round(Math.abs(d)/p*100)+'%':'')+'</small>'};
function stats(){
 const y=S.y,ms=[...Array(12)].map((_,i)=>({i,...mInc(K(y,i))})),ys=ms.reduce((a,x)=>a+x.t,0),Y=ys||1,act=ms.filter(x=>x.t>0),avg=act.length?ys/act.length:0,mx=Math.max(1,...ms.map(x=>x.t)),wd=ms.reduce((a,x)=>a+x.w,0),sj=ms.reduce((a,x)=>a+x.sj,0),bn=ms.reduce((a,x)=>a+x.bn,0),py=mInc(K(y-1,11)).t,ob={};
 ms.forEach(x=>{for(const n in x.ob)ob[n]=(ob[n]||0)+x.ob[n]});
 const bs=act.length?act.reduce((a,x)=>x.t>a.t?x:a):null,ws=act.length>1?act.reduce((a,x)=>x.t<a.t?x:a):null,card=(l,v,s,w)=>'<div class="sk'+(w?' w':'')+'"><small>'+l+'</small><b>'+v+'</b>'+(s?'<small>'+s+'</small>':'')+'</div>';
 let h='<div class="top" style="justify-content:space-between"><b style="font-size:22px">Статистика</b><button data-a="menu">☰</button></div><div class="nav"><div class="l"><button data-a="prev">‹</button><button class="pill" data-a="month">Календарь</button></div><div class="mt" style="color:var(--red)">'+y+'</div><div class="r"><button data-a="next">›</button></div></div>';
 h+='<div class="sg">'+card('Доход за '+y+' год',fmt(ys)+' ₽','',1)+card('Среднее в месяц',fmt(avg)+' ₽','по '+act.length+' мес. с доходом')+card('Подработка',fmt(sj)+' ₽',ys?Math.round(sj/ys*100)+'% от дохода':'')+card('Доплаты и штрафы',(bn>0?'+':'')+fmt(bn)+' ₽','за год')+card('Средний рабочий день',wd?fmt((ys-sj)/wd)+' ₽':'—',wd+' смен')+card('Лучший месяц',bs?RU[bs.i]:'—',bs?fmt(bs.t)+' ₽':'')+(ws?card('Слабый месяц',RU[ws.i],fmt(ws.t)+' ₽'):'')+'</div>';
 const pm=ms.map((_,i)=>mInc(K(y-1,i)).t),cm=Math.max(1,...ms.map(x=>x.t),...pm),ln=(arr,c,dash)=>{const l=arr.reduce((r,v,i)=>v>0?i:r,-1);if(l<0)return'';const P=arr.slice(0,l+1).map((v,i)=>[(12+i*28.7).toFixed(1),(130-v/cm*110).toFixed(1)]);return'<polyline fill="none" stroke="'+c+'" stroke-width="2.2" stroke-linejoin="round"'+(dash?' stroke-dasharray="5 4"':'')+' points="'+P.map(q=>q.join(',')).join(' ')+'"/>'+(dash?'':P.map(q=>'<circle cx="'+q[0]+'" cy="'+q[1]+'" r="3" fill="'+c+'"/>').join(''))};
 h+='<div class="leg"><h4>График по месяцам</h4><div style="font-size:12px;margin-bottom:4px"><span style="color:var(--red)">● '+y+'</span> &nbsp; <span style="color:var(--mut)">┅ '+(y-1)+'</span></div><svg viewBox="0 0 340 158" width="100%" style="display:block">'+[130,75,20].map((yy,i)=>'<line x1="0" x2="340" y1="'+yy+'" y2="'+yy+'" stroke="var(--line)"/><text x="2" y="'+(yy-3)+'" font-size="8" fill="var(--mut)">'+(i?money(cm/(i==1?2:1)):'0')+'</text>').join('')+ms.map(x=>'<text x="'+(12+x.i*28.7).toFixed(1)+'" y="151" font-size="8.5" text-anchor="middle" fill="var(--mut)">'+RU[x.i].slice(0,3)+'</text>').join('')+ln(pm,'var(--mut)',1)+ln(ms.map(x=>x.t),'var(--red)')+'</svg></div>';
 h+='<div class="leg"><h4>Месяц к месяцу (нажми, чтобы открыть)</h4>'+ms.map(x=>{const p=x.i?ms[x.i-1].t:py;return'<div class="sr" data-a="pick" data-i="'+x.i+'"><span>'+RU[x.i].slice(0,3)+'</span><div><div class="bar" style="width:'+Math.round(x.t/mx*100)+'%"></div></div><span style="text-align:right"><b>'+(x.t?fmt(x.t)+' ₽':'—')+'</b>'+(x.t?dlt(x.t,p):'')+'</span></div>'}).join('')+'</div>';
 const ol=Object.entries(ob).sort((a,b)=>b[1]-a[1]).slice(0,6);
 if(ol.length)h+='<div class="leg"><h4>По работам за год</h4>'+ol.map(([n,v])=>'<div class="sr" style="cursor:default;grid-template-columns:1fr auto"><span>'+E(n)+'<div class="bar" style="width:'+Math.round(v/Y*100)+'%;margin-top:4px"></div></span><span style="text-align:right"><b>'+fmt(v)+' ₽</b><small>'+Math.round(v/Y*100)+'%</small></span></div>').join('')+'</div>';
 return h+'<p style="color:var(--mut);font-size:11px;margin:10px 4px">Считается заработок по отметкам в календаре, авансы не вычитаются. Сравнение для января — с декабрём прошлого года.</p>'}
const expData=()=>{const d=JSON.parse(JSON.stringify(S.d));for(const k in d)delete d[k].p;return JSON.stringify({app:'swm',v:2,ts:Date.now(),mo:S.mo,d,free:S.free})};
const dmsg=s=>{const e=$('#dmsg');if(e)e.textContent=s};
const copyTxt=s=>navigator.clipboard&&window.isSecureContext?navigator.clipboard.writeText(s):new Promise((ok,no)=>{const a=document.createElement('textarea');a.value=s;a.style.cssText='position:fixed;opacity:0';document.body.appendChild(a);a.select();try{document.execCommand('copy')?ok():no()}catch(x){no(x)}a.remove()});
function dataView(){return'<div class="top" style="justify-content:space-between"><b style="font-size:22px">Данные</b><button data-a="menu">☰</button></div><button class="pill" data-a="month" style="margin:4px 0 8px">‹ Календарь</button>'
+'<div class="leg dg"><h4>Для чего это нужно</h4><p style="margin:0;font-size:14px;line-height:1.4">Резервная копия — это снимок всех твоих работ, дней, сумм и заметок к дням. Сохрани её, если меняешь бота или адрес приложения, боишься случайно удалить данные или хочешь перенести их на другой телефон. Фото в копию не входят.</p></div>'
+'<div class="leg dg"><h4>Сохранить копию</h4><button data-a="expcopy">Скопировать данные</button><button data-a="expfile">Скачать файл</button><p class="hn">Лучше всего вставить скопированный текст в «Избранное» Telegram: так он не потеряется.</p></div>'
+'<div class="leg dg"><h4>Загрузить копию</h4><textarea id="imp" class="ta" placeholder="Вставь сюда скопированные данные"></textarea><button data-a="impgo">Загрузить из текста</button><label><input type="file" accept=".json,.txt,application/json" data-a="impfile" hidden><button style="pointer-events:none">Выбрать файл</button></label><p class="hn">Загрузка заменит текущие данные на этом устройстве. Сначала сохрани копию.</p></div><p id="dmsg" style="margin:10px 4px;font-size:13px"></p>'}
function upDT(){const e=$('#dt');if(!e||!S.sel)return;const x=S.d[dk(S.sel)]||{},o=MO(S.y,S.m).o.find(q=>q.id===x.o);if(o)e.textContent=fmt(dp(x,o))+' ₽'}
function after(){upDT();const am={cal:S.v==='m'||S.v==='y',stats:S.v==='s',data:S.v==='d'};document.querySelectorAll('#dr p[data-a]').forEach(p=>p.classList.toggle('a',!!am[p.dataset.a]));if(tg&&tg.isVersionAtLeast('6.1'))S.v==='m'?tg.BackButton.hide():tg.BackButton.show()}
function render(){render0();after()}
function render0(){
 const y=S.y,m=S.m,t=$('#app');if(S.v==='s'){t.innerHTML=stats();return}if(S.v==='d'){t.innerHTML=dataView();return}
 if(S.v==='y'){
  let h='<div class="top"><button data-a="menu">☰</button></div><div class="nav"><div class="l"><button data-a="prev">‹</button><button class="pill" data-a="month">Месяц</button></div><div class="mt" style="color:var(--red)">'+y+'</div><div class="r"><button data-a="undo"'+(H.length<2?' disabled':'')+'>↶</button><button data-a="next">›</button></div></div><div class="ym">';
  for(let i=0;i<12;i++){
   const n=new Date(y,i+1,0).getDate(),off=(new Date(y,i,1).getDay()+6)%7,cur=y==now.getFullYear()&&i==now.getMonth();
   let g='';for(let k=0;k<off;k++)g+='<span></span>';
   for(let d=1;d<=n;d++){const wd=(off+d-1)%7>4,td=cur&&d==now.getDate();g+='<span class="'+(td?'t':wd?'w':'')+'">'+d+'</span>'}
   h+='<div class="mm" data-a="pick" data-i="'+i+'"><h5 class="'+(cur?'cur':'')+'">'+RU[i]+'</h5><div class="mg">'+g+'</div></div>'}
  t.innerHTML=h+'</div>';return}
 const M=MO(y,m),n=new Date(y,m+1,0).getDate(),off=(new Date(y,m,1).getDay()+6)%7,sum={};
 let h='<div class="top"><button data-a="menu">☰</button></div><div class="nav"><div class="l"><button data-a="prev">‹</button><button class="pill" data-a="year">Год</button></div><div class="mt">'+RU[m]+' '+y+'</div><div class="r"><button data-a="undo"'+(H.length<2?' disabled':'')+'>↶</button><button data-a="next">›</button></div></div><div class="wd">'+'пвсчпсв'.split('').map(x=>'<div>'+x+'</div>').join('')+'</div><div class="grid">';
 for(let k=0;k<off;k++)h+='<div class="c" style="cursor:default"></div>';
 for(let d=1;d<=n;d++){
  const x=S.d[dk(d)]||{},o=M.o.find(q=>q.id===x.o),wd=(off+d-1)%7>4,td=y==now.getFullYear()&&m==now.getMonth()&&d==now.getDate();
  const fr=!o&&isFree(x),pv=o?dp(x,o):(fr?(x.m||0):0);if(o)sum[o.id]=(sum[o.id]||0)+pv;if(fr)sum.f=(sum.f||0)+pv;if(o&&x.sj)sum.f=(sum.f||0)+x.sj;
  const tl=o?(((o.u&&o.u!=='d'&&o.u!=='h')||(false))?'':win(x,o).map(tm).join('–')):(fr&&(x.f!=null||x.t!=null)?(x.f!=null?tm(x.f):'…')+'–'+(x.t!=null?tm(x.t):'…'):'');
  h+='<div class="c'+(wd?' we':'')+(td?' td':'')+(S.sel==d?' sel':'')+'" data-a="day" data-d="'+d+'"><span class="n">'+d+'</span>'+((o||fr)?'<i class="dot'+(o?'':' ring')+'"'+(o?' style="background:'+o.c+'"':(x.fc?' style="border-color:'+x.fc+'"':''))+'></i><small>'+tl+(x.p?' 📎':'')+'</small>'+((o||x.m!=null)?'<span class="am" style="--oc:'+(o?o.c:(x.fc||'#8e8e93'))+'">'+money(pv)+'</span>':'')+(o&&x.sj?'<span class="am" style="--oc:#8e8e93">+'+money(x.sj)+'</span>':'')+(x.nt?'<span class="nt2'+(o?'':' wh')+'">'+E(x.nt)+'</span>':''):'')+'</div>'}
 const fm=sum.f||0,fa=Object.values(S.d).reduce((a,x)=>a+(isFree(x)?x.m||0:0),0),tot=Object.keys(sum).filter(k=>k!=='f').reduce((a,k)=>a+sum[k],0)+fm;
 const gtHtml=tot?'<div class="gt"><span>Всего за месяц</span><b>'+fmt(tot)+' ₽</b></div>':'';
 const freeHtml=(fm||Array.from({length:n},(_,i)=>isFree(S.d[dk(i+1)])).some(Boolean))?'<div class="to"><div class="t1"><span class="tn"><span class="rg"></span><input class="fn" data-fn="1" maxlength="30" value="'+E(S.free.name)+'"></span><div class="mid"><span class="abt fbt"></span></div><div class="tt"><small>Итого:</small><b>'+fmt(fm)+' ₽</b></div></div></div>':'';
 h+='</div><div class="tot">'+gtHtml+(M.o.map((o,i)=>{const e=sum[o.id]||0,ed=S.adv[o.id]==='edit',at=allT(K(S.y,S.m),o);if(!e&&!o.av&&!ed&&!at.e)return'';const nm='<span class="tn"><span style="color:'+o.c+'">●</span> '+E(o.n)+'</span>',tt=x=>'<div class="tt"><small>Итого:</small><b>'+fmt(e)+' ₽</b>'+x+'</div>';if(o.paid)return'<div class="to"><div class="t1">'+nm+'<div class="mid"></div>'+tt('')+'</div><div class="t3"><span></span><button class="pb on" data-a="paid" data-i="'+i+'">✓ Выплачено</button></div></div>';return'<div class="to"><div class="t1'+((o.av||ed)?' ed':'')+'">'+nm+'<div class="mid">'+((o.av||ed)?'<div class="ab">Аванс:<input class="av" inputmode="numeric" data-ag="'+i+'" data-k="av" value="'+(o.av||'')+'" placeholder="0"'+(o.done?' disabled':'')+'><input class="ad" inputmode="numeric" maxlength="2" data-ag="'+i+'" data-k="ad" value="'+(o.ad||S.adf[o.id]||'')+'" placeholder="дд"'+(o.done?' disabled':'')+'><span class="abt">'+advBts(o,i)+'</span></div>':'<button class="wb" data-a="advadd" data-i="'+i+'"'+(o.done?' disabled':'')+'>Добавить аванс</button>')+'</div>'+tt('')+'</div><div class="t3"><span>К получению с учётом аванса за все месяцы: <b>'+fmt(at.e-at.av)+' ₽</b></span><button class="pb" data-a="paid" data-i="'+i+'">Выплачено</button></div></div>'}).join('')+ghosts(M).map(g=>{const at=allT(g.k,g.o);return'<div class="to"><div class="t1"><span class="tn"><span style="color:'+g.o.c+'">○</span> '+E(g.o.n)+'</span><div class="mid"></div><div class="tt"><small>Итого:</small><b>0 ₽</b></div></div><div class="t3"><span>К получению с учётом аванса за все месяцы: <b>'+fmt(at.e-at.av)+' ₽</b></span><button class="pb" data-a="gpaid" data-gk="'+g.k+'" data-id="'+g.o.id+'">Выплачено</button></div></div>'}).join('')||(freeHtml?'':'<span style="color:var(--mut)">Итоги появятся после отметок</span>'))+freeHtml+'</div>';
 h+='<div class="leg"><h4>Работы (этот месяц)</h4>'+M.o.map((o,i)=>'<div class="ob'+(o.done?' dn':'')+'"><div class="row"><button class="cd" style="background:'+o.c+'" data-a="col" data-i="'+i+'"'+(o.done?' disabled':'')+'></button><input class="nm" data-g="'+i+'" data-k="nm" value="'+E(o.n)+'"'+(o.done?' disabled':'')+'><div class="rw"><button class="un" data-a="unit" data-i="'+i+'" data-g="'+i+'" data-k="u" data-v="'+(o.u||'d')+'"'+(o.done?' disabled':'')+'>'+UL[o.u||'d']+'</button><input class="rt" inputmode="numeric" data-g="'+i+'" data-k="rt" value="'+o.r+'"'+(o.u==='c'?' style="visibility:hidden"':'')+(o.done?' disabled':'')+'></div><div class="bt">'+bts(o,i)+'</div></div>'+(S.open[o.id]?'<div class="row r2">График с <input class="sc" inputmode="numeric" data-g="'+i+'" data-k="ss" value="'+tm(sch(o)[0])+'"'+(o.done?' disabled':'')+'> до <input class="sc" inputmode="numeric" data-g="'+i+'" data-k="se" value="'+tm(sch(o)[1])+'"'+(o.done?' disabled':'')+'><span class="fb"><button class="fin'+(o.done?' on':'')+'" data-a="fin" data-i="'+i+'">'+(o.done?'✓ Завершено':'Завершено')+'</button></span></div>':'')+'</div>').join('')+'<button class="add" data-a="add"'+(free(M,null)?'>+ Добавить работу':' disabled style="opacity:.5">Нет свободных цветов')+'</button></div>';
 t.innerHTML=h}
function sheet(){
 const sh=$('#sheet');
 if(!S.sel){sh.classList.remove('on');return}
 const M=MO(S.y,S.m),x=S.d[dk(S.sel)]||{},o=M.o.find(q=>q.id===x.o),r=o||M.o.find(q=>!q.done)||{},[s,e]=sch(r),cr=o&&o.u&&o.u!=='d'&&o.u!=='h';
 const row=(l,c)=>'<div class="sh2"><span>'+l+'</span><div class="ctl">'+c+'</div></div>',inp=(a,v,ph)=>'<input class="ti" inputmode="numeric" data-a="'+a+'" value="'+v+'" placeholder="'+ph+'">',hasT=x.o===0||(o&&(!o.u||o.u==='d'||o.u==='h'));
 sh.innerHTML='<div class="dots">'+M.o.filter(q=>!q.done).map(q=>'<button data-a="setc" data-id="'+q.id+'" class="'+(x.o===q.id?'on':'')+'" style="background:'+q.c+'"></button>').join('')+'</div><div class="fgrp"><span>Подработка</span><button data-a="setf" class="ringb'+(x.o===0&&!x.fc?' on':'')+'"></button>'+FC.map(c=>'<button data-a="setf" data-fc="'+c+'" class="ringb'+(x.o===0&&x.fc===c?' on':'')+'" style="border-color:'+c+'"></button>').join('')+'</div>'
 +(hasT?row('Время',inp('f',x.f!=null?tm(x.f):'',o?tm(s):'')+'<span>–</span>'+inp('t',x.t!=null?tm(x.t):'',o?tm(e):'')):'')
 +(x.o===0||(o&&o.u==='c')?row(o?'Сумма за день, ₽':'Сумма подработки, ₽',inp('m',x.m!=null?x.m:'',o?'0':'Сумма')):'')
 +(o&&(o.u==='p'||o.u==='%')?row(o.u==='%'?'Оборот за день, ₽':'Количество',inp('q',x.q!=null?x.q:'','0')):'')
 +(x.o?row('Доплата / штраф','<span>+</span>'+inp('bp',x.bp||'','0')+'<span>−</span>'+inp('bm',x.bm||'','0')):'')
 +(x.o?row('Подработка в этот день, ₽',inp('sj',x.sj!=null?x.sj:'','0')):'')
 +(o?row('Итого за работу','<b id="dt">'+fmt(dp(x,o))+' ₽</b>'):'')
 +'<div class="sx"><input class="nt" data-a="nt" maxlength="120" value="'+E(x.nt||'')+'" placeholder="Заметка: за что"><label><input type="file" accept="image/*" data-a="ph" hidden><button class="ph" style="pointer-events:none">'+(x.p?'📎 ✓':'📎')+'</button></label>'+(x.p?'<button class="ph" data-a="vph">👁</button>':'')+'<button class="ok" data-a="done">✓</button><button class="no" data-a="cancelday">✕</button></div>';
 sh.classList.add('on')}
const rndC=M=>{let f=PAL.filter(c=>!M.o.some(q=>q.c===c));if(!f.length)return null;const g=f.filter(c=>c!==S.lastc);if(g.length)f=g;const c=f[Math.floor(Math.random()*f.length)];S.lastc=c;return c};
const recolor=o=>{const ms=Object.keys(S.mo).filter(k=>S.mo[k].o.some(q=>q.id===o.id)),used=new Set();ms.forEach(k=>S.mo[k].o.forEach(q=>{if(q.id!==o.id)used.add(q.c)}));const st=PAL.indexOf(o.c);let c=null;for(let j=1;j<=PAL.length&&!c;j++){const x=PAL[(st+j)%PAL.length];if(!used.has(x))c=x}if(!c)return;ms.forEach(k=>S.mo[k].o.forEach(q=>{if(q.id===o.id)q.c=c}));o.own=true};
const idxK=k=>{const[y,m]=k.split('-').map(Number);return y*12+m};
const setDone=(o,v)=>{const ix=idxK(K(S.y,S.m));for(const kk in S.mo){const mi=idxK(kk),M2=S.mo[kk];if(!M2.o.some(q=>q.id===o.id))continue;if(v&&mi>ix&&!hasDays(kk,o.id))M2.o=M2.o.filter(q=>q.id!==o.id);else M2.o.forEach(q=>{if(q.id===o.id)q.done=v})}if(!v&&Object.keys(S.mo).some(k=>S.mo[k].o.some(q=>q.id===o.id)&&S.mo[k].o.some(q=>q.id!==o.id&&q.c===o.c)))recolor(o)};
const setPaid=(o,v)=>{for(const kk in S.mo)S.mo[kk].o.forEach(q=>{if(q.id===o.id)q.paid=v})};
const delAll=id=>{for(const k in S.mo)S.mo[k].o=S.mo[k].o.filter(q=>q.id!==id);for(const k in S.d)if(S.d[k].o===id)delete S.d[k]};
const saveObj=(M,i)=>{const o=M.o[i],q=k=>document.querySelector('[data-g="'+i+'"][data-k="'+k+'"]');o.n=q('nm').value||o.n;o.r=+q('rt').value.replace(/\D/g,'')||0;const ub=q('u');if(ub){o.u=ub.dataset.v||'d';for(const k in S.mo)S.mo[k].o.forEach(z=>{if(z.id===o.id)z.u=o.u})}if(!o.done&&q('ss')){const x=pt(q('ss').value);let y=pt(q('se').value);if(y===0)y=1440;if(x!=null&&y!=null&&y>x){o.s=x;o.e=y}}o.own=true;delete S.st[o.id]};
const day=()=>S.d[dk(S.sel)]||(S.d[dk(S.sel)]={});
function closeS(){if(S.sel){const k=dk(S.sel),x=S.d[k];if(x&&!x.o&&!isFree(x))delete S.d[k]}S.sel=null;sheet();render()}
document.addEventListener('click',e=>{
 if(e.target.id==='dr'){$('#dr').classList.remove('on');return}
 if(e.target.id==='pv'){e.target.classList.remove('on');e.target.innerHTML='';return}
 const b=e.target.closest('[data-a]');
 if(!b){if(!e.target.closest('#sheet,#pv')&&S.sel)closeS();return}
 const a=b.dataset.a,M=MO(S.y,S.m),i=+b.dataset.i;
 if(a==='menu')$('#dr').classList.add('on');
 else if(a==='prev'||a==='next'){closeS();const s=a==='next'?1:-1;if(S.v==='y'||S.v==='s')S.y+=s;else{S.m+=s;if(S.m<0){S.m=11;S.y--}if(S.m>11){S.m=0;S.y++}}render()}
 else if(a==='year'){closeS();S.v='y';render()}
 else if(a==='stats'||a==='cal'||a==='data'){closeS();$('#dr').classList.remove('on');S.v={stats:'s',data:'d'}[a]||'m';S.cf=0;render()}
 else if(a==='expcopy'){copyTxt(expData()).then(()=>dmsg('Скопировано. Вставь текст в «Избранное» Telegram или в заметки телефона.')).catch(()=>dmsg('Не удалось скопировать. Попробуй «Скачать файл».'))}
 else if(a==='expfile'){try{const u=URL.createObjectURL(new Blob([expData()],{type:'application/json'})),l=document.createElement('a');l.href=u;l.download='swm-backup-'+new Date().toISOString().slice(0,10)+'.json';document.body.appendChild(l);l.click();l.remove();dmsg('Если файл не сохранился, используй «Скопировать данные».')}catch(x){dmsg('Скачивание не поддерживается, используй «Скопировать данные».')}}
 else if(a==='impgo'){let q;try{q=JSON.parse(($('#imp').value||'').trim())}catch(x){}if(!q||!q.mo||!q.d)return dmsg('Не похоже на данные приложения. Проверь текст.');if(!S.cf){S.cf=1;return dmsg('Это заменит текущие данные. Нажми «Загрузить из текста» ещё раз для подтверждения.')}S.cf=0;S.mo=q.mo;S.d=q.d;if(q.free)S.free=q.free;H=[JSON.stringify({mo:S.mo,d:S.d,free:S.free})];save();render();dmsg('Готово: данные загружены.')}
 else if(a==='vph'){const k=dk(S.sel);pget(k).then(r=>{const pv=$('#pv');pv.dataset.k=k;pv.innerHTML=r?'<img src="'+URL.createObjectURL(r.b)+'"><button data-a="phdel">🗑 Удалить фото</button>':'<p>Фото нет на этом устройстве</p><button data-a="phdel">Убрать отметку</button>';pv.classList.add('on')}).catch(()=>{})}
 else if(a==='phdel'){const pv=$('#pv'),k=pv.dataset.k;pdel(k).catch(()=>{});if(S.d[k]){delete S.d[k].p;save()}pv.classList.remove('on');pv.innerHTML='';sheet();render()}
 else if(a==='month'){S.v='m';render()}
 else if(a==='pick'){S.m=i;S.v='m';render()}
 else if(a==='day'){const dd=+b.dataset.d,xx=S.d[dk(dd)],oo=xx&&M.o.find(q=>q.id===xx.o);if(oo&&oo.done){if(S.sel)closeS();return}if(S.sel){const k=dk(S.sel),x=S.d[k];if(x&&!x.o&&!isFree(x))delete S.d[k]}S.sel=+b.dataset.d;S.snapK=dk(S.sel);S.snap=S.d[S.snapK]?JSON.stringify(S.d[S.snapK]):null;render();sheet();$('.c.sel').scrollIntoView({block:'center',behavior:'smooth'})}
 else if(a==='done')closeS();
 else if(a==='cancelday'){const cur=S.d[S.snapK]?JSON.stringify(S.d[S.snapK]):null;if(S.snap)S.d[S.snapK]=JSON.parse(S.snap);else delete S.d[S.snapK];S.sel=null;if(cur!==S.snap)save();sheet();render()}
 else if(a==='setc'){const id=+b.dataset.id,k=dk(S.sel),x=S.d[k]||{};if(x.o===id)delete S.d[k];else S.d[k]={...x,o:id};save();sheet();render()}
 else if(a==='setf'){const k=dk(S.sel),x=S.d[k]||{},c=b.dataset.fc||'';if(x.o===0&&(x.fc||'')===c)delete S.d[k];else{const n={...x,o:0};delete n.sj;delete n.bp;delete n.bm;if(c)n.fc=c;else delete n.fc;S.d[k]=n}save();sheet();render()}
 else if(a==='fnok'){const v=document.querySelector('.fn').value.trim();if(v)S.free.name=v;save();render()}
 else if(a==='fnno')render();
 else if(a==='unit'){const o=M.o[i];if(o.done)return;const v={d:'h',h:'p',p:'%','%':'c',c:'d'}[b.dataset.v]||'h';b.dataset.v=v;b.textContent=UL[v];b.closest('.row').querySelector('.rt').style.visibility=v==='c'?'hidden':'';if(S.st[o.id]!=='edit'){S.st[o.id]='edit';b.closest('.ob').querySelector('.bt').innerHTML=bts(o,i)}}
 else if(a==='undo'){if(H.length<2)return;H.pop();const q=JSON.parse(H[H.length-1]);S.mo=q.mo;S.d=q.d;S.free=q.free||S.free;S.sel=null;S.st={};S.adv={};S.adf={};persist();sheet();render()}
 else if(a==='paid'){const o=M.o[i];if(o.paid)setPaid(o,false);else{setPaid(o,true);setDone(o,true)}save();render()}
 else if(a==='col'){const o=M.o[i];if(o.done)return;recolor(o);save();render()}
 else if(a==='exp'){const o=M.o[i];S.open[o.id]=!S.open[o.id];render()}
 else if(a==='delq'){if(M.o[i].done)return;S.st[M.o[i].id]='del';render()}
 else if(a==='cancel'){delete S.st[M.o[i].id];render()}
 else if(a==='delok'){const o=M.o[i];delete S.st[o.id];delAll(o.id);save();render()}
 else if(a==='save'){saveObj(M,i);save();render()}
 else if(a==='add'){const c=rndC(M);if(!c)return;const o={id:Date.now(),c,n:'Новая работа',r:4000,own:true};M.o.push(o);S.open[o.id]=true;save();render()}
 else if(a==='advadd'){const o=M.o[i];if(o.done)return;const n=new Date(S.y,S.m+1,0).getDate();S.adf[o.id]=Math.min(now.getDate(),n);S.adv[o.id]='edit';render()}
 else if(a==='advno'){const o=M.o[i];delete S.adv[o.id];delete S.adf[o.id];render()}
 else if(a==='advok'){const o=M.o[i],q=k=>document.querySelector('[data-ag="'+i+'"][data-k="'+k+'"]'),raw=q('av').value.replace(/\D/g,''),n=new Date(S.y,S.m+1,0).getDate();let ad=+q('ad').value.replace(/\D/g,'');if(!ad||ad>n)ad=Math.min(now.getDate(),n);
  if(raw===''){q('av').classList.add('err');q('av').focus();return}
  const av=+raw;if(av){o.av=av;o.ad=ad}else{delete o.av;delete o.ad}
  delete S.adv[o.id];delete S.adf[o.id];save();render()}
 else if(a==='fin'){const o=M.o[i];if(S.st[o.id]==='edit')saveObj(M,i);setDone(o,!o.done);save();render()}
 else if(a==='unpaid'){M.o[i].paid=false;save();render()}
 else if(a==='gpaid'){const o=S.mo[b.dataset.gk].o.find(q=>q.id===+b.dataset.id);if(o){o.paid=true;save()}render()}
});
document.addEventListener('change',e=>{
 const a=e.target.dataset.a,M=MO(S.y,S.m),v=e.target.value,i=+e.target.dataset.i;

 if(e.target.dataset.g!=null)return;
 if(e.target.dataset.ag!=null){if(e.target.dataset.k==='ad'){const n=new Date(S.y,S.m+1,0).getDate();if(!+v||+v>n)e.target.value=Math.min(now.getDate(),n)}return}
 if(a==='f'||a==='t'){let n=pt(v);if(a==='t'&&n===0)n=1440;day()[a]=n;render()}
 else if(a==='ph'){const f=e.target.files[0],k=dk(S.sel);if(f)shrink(f).then(b=>pput(k,{b,ts:Date.now()})).then(()=>{(S.d[k]||(S.d[k]={})).p=Date.now();save();sheet();render()}).catch(()=>{});e.target.value=''}
 else if(a==='impfile'){const f=e.target.files[0];if(f){const r=new FileReader();r.onload=()=>{$('#imp').value=r.result;dmsg('Файл прочитан. Нажми «Загрузить из текста».')};r.readAsText(f)}e.target.value=''}
 else if(a==='q'){const n=v.replace(/\D/g,'');day().q=n===''?undefined:+n;render()}
 else if(a==='bp'||a==='bm'){const n=v.replace(/\D/g,''),d=day();if(n==='')delete d[a];else d[a]=+n;render()}
 else if(a==='sj'){const n=v.replace(/\D/g,'');day().sj=n===''?undefined:+n;render()}
 else if(a==='m'){const n=v.replace(/\D/g,'');day().m=n===''?undefined:+n;render()}
 else if(a==='nt'){day().nt=v.trim()||undefined;render()}
 save()});
document.addEventListener('input',e=>{const t=e.target,M=MO(S.y,S.m);
 if(t.dataset.fn!=null){t.closest('.to').querySelector('.fbt').innerHTML='<button class="gb" data-a="fnok">✓</button><button class="rb" data-a="fnno">✕</button>';return}
 if(t.dataset.g!=null){const i=+t.dataset.g,o=M.o[i];if(S.st[o.id]!=='edit'){S.st[o.id]='edit';t.closest('.ob').querySelector('.bt').innerHTML=bts(o,i)}}
 else if(t.dataset.ag!=null){const i=+t.dataset.ag,o=M.o[i],to=t.closest('.to');if(t.dataset.k==='ad'){const n=new Date(S.y,S.m+1,0).getDate(),v=t.value.replace(/\D/g,'');if(v&&+v>n)t.value=Math.min(now.getDate(),n)}if(S.adv[o.id]!=='edit'){S.adv[o.id]='edit';to.querySelector('.abt').innerHTML=advBts(o,i)}to.querySelectorAll('.err').forEach(n=>n.classList.remove('err'))}});
const tg=window.Telegram&&Telegram.WebApp&&Telegram.WebApp.initData?Telegram.WebApp:null;
const cs=tg&&typeof tg.isVersionAtLeast==='function'&&tg.isVersionAtLeast('6.9')?tg.CloudStorage:null;
let ct=0,cok=false,cloudBusy=false,cloudPending=null;
const cloudCall=(method,...args)=>new Promise((resolve,reject)=>{
 if(!cs||typeof cs[method]!=='function')return reject(new Error('Telegram CloudStorage method unavailable: '+method));
 cs[method](...args,(err,result)=>{if(err)return reject(err);if(result===false)return reject(new Error('Telegram CloudStorage operation failed: '+method));resolve(result)});
});
function cloudChunks(j){const data=JSON.parse(j);for(const k in data.d||{})delete data.d[k].p;const raw=JSON.stringify(data),out=[];
 for(let i=0;i<raw.length;){let e=Math.min(i+3000,raw.length);const c=raw.charCodeAt(e-1);if(c>=0xD800&&c<=0xDBFF)e--;out.push(raw.slice(i,e));i=e}
 if(out.length>1023)throw new Error('Данные превышают лимит Telegram CloudStorage (1024 ключа)');return out;
}
function cloudSave(j){if(!cs||!cok)return;clearTimeout(ct);ct=setTimeout(()=>{cloudPending=j;cloudWrite()},700)}
async function cloudWrite(){if(cloudBusy||!cloudPending||!cs||!cok)return;cloudBusy=true;
 try{while(cloudPending){const j=cloudPending;cloudPending=null;const chunks=cloudChunks(j);
  for(let i=0;i<chunks.length;i++)await cloudCall('setItem','wc_'+i,chunks[i]);
  await cloudCall('setItem','wc_n',String(chunks.length));
  try{localStorage.setItem('wc_n',String(chunks.length))}catch(e){}
 }}catch(e){console.warn('CloudStorage save failed:',e);cok=false}
 finally{cloudBusy=false;if(cloudPending&&cok)cloudWrite()}
}
function cloudLoad(done){if(!cs)return done('none');
 cloudCall('getItem','wc_n').then(async n=>{
  n=Number(n)||0;if(!n)return done('empty');if(n<1||n>1023)throw new Error('Некорректное количество частей CloudStorage');
  const ks=Array.from({length:n},(_,i)=>'wc_'+i),r=await cloudCall('getItems',ks);
  const raw=ks.map(k=>r&&r[k]!=null?r[k]:'').join('');if(ks.some(k=>!r||typeof r[k]!=='string'))throw new Error('Не все части календаря найдены в облаке');
  const p=JSON.parse(raw);if(!p||p.v!==2||!p.mo||!p.d||!Number.isFinite(Number(p.ts)))throw new Error('Некорректный формат данных календаря');
  let local={};try{local=JSON.parse(localStorage.getItem('wc2')||'{}')}catch(e){}
  if(Number(p.ts)>Number(local.ts||0)){
   const photoMarks={};for(const k in S.d)if(S.d[k]&&S.d[k].p)photoMarks[k]=S.d[k].p;
   S.mo=p.mo;S.d=p.d;for(const k in photoMarks)if(S.d[k])S.d[k].p=photoMarks[k];if(p.free)S.free=p.free;
   H=[JSON.stringify({mo:S.mo,d:S.d,free:S.free})];try{localStorage.setItem('wc2',JSON.stringify({v:2,ts:p.ts,mo:S.mo,d:S.d,free:S.free}))}catch(e){}
  }
  done('loaded');
 }).catch(e=>{console.warn('CloudStorage load failed:',e);done('err')});
}
const idb=()=>new Promise((ok,no)=>{const r=indexedDB.open('wcp',1);r.onupgradeneeded=()=>r.result.createObjectStore('p');r.onsuccess=()=>ok(r.result);r.onerror=()=>no(r.error)});
const pdo=(m,f)=>idb().then(db=>new Promise((ok,no)=>{const t=db.transaction('p',m),q=f(t.objectStore('p'));t.oncomplete=()=>{db.close();ok(q&&q.result)};t.onerror=()=>no(t.error)}));
const pput=(k,v)=>pdo('readwrite',s=>s.put(v,k)),pget=k=>pdo('readonly',s=>s.get(k)),pdel=k=>pdo('readwrite',s=>s.delete(k)),pkeys=()=>pdo('readonly',s=>s.getAllKeys());
const shrink=f=>new Promise((ok,no)=>{const u=URL.createObjectURL(f),im=new Image();im.onload=()=>{const z=Math.min(1,1280/Math.max(im.width,im.height)),c=document.createElement('canvas');c.width=Math.round(im.width*z);c.height=Math.round(im.height*z);c.getContext('2d').drawImage(im,0,0,c.width,c.height);URL.revokeObjectURL(u);c.toBlob(b=>b?ok(b):no(),'image/jpeg',.72)};im.onerror=no;im.src=u});
async function purge(){try{const lim=Date.now()-183*864e5;let ch=0;for(const k in S.d){const x=S.d[k];if(x.p===true||(x.p&&x.p<lim)){delete x.p;pdel(k);ch=1}}for(const k of await pkeys())if(!S.d[k]||!S.d[k].p)pdel(k);if(ch){save();render()}}catch(e){}}
if(tg){tg.ready();tg.expand();const th=()=>{document.documentElement.dataset.theme=tg.colorScheme};th();tg.onEvent('themeChanged',th);if(tg.isVersionAtLeast('7.7'))tg.disableVerticalSwipes();if(tg.isVersionAtLeast('6.1')){tg.BackButton.onClick(()=>{S.v='m';render()});document.addEventListener('click',e=>{if(e.target.closest('[data-a]'))tg.HapticFeedback.selectionChanged()})}}
['gesturestart','gesturechange','gestureend'].forEach(n=>document.addEventListener(n,e=>e.preventDefault()));
document.addEventListener('touchmove',e=>{if(e.touches.length>1)e.preventDefault()},{passive:false});
render();
cloudLoad(st=>{cok=st==='empty'||st==='loaded';render();purge();if(cok)persist()});
</script></body></html>
