# Unlimited-Studio
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Unlimited Studio – المكتب الافتراضي</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#0d0b1a;--bg2:#15122a;--bg3:#1e1a3a;--line:#2f2a55;--tx:#ece9ff;--mu:#9a95c4;--vi:#8b5cf6;--bl:#3b82f6;--ok:#22c55e;--no:#ef4444;--wa:#f59e0b;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{height:100%;scroll-padding-top:env(safe-area-inset-top,0px)}*{box-sizing:border-box}
body{margin:0;height:100%;background:var(--bg);color:var(--tx);font-family:Cairo,Tahoma,sans-serif;font-size:15px}
#app{display:grid;grid-template-columns:236px 1fr;height:100%}
aside{background:var(--bg2);border-inline-end:1px solid var(--line);padding:12px;overflow:auto}
main{overflow:auto;padding:18px;min-width:0}main.f{padding:0;overflow:hidden}
.logo{font-weight:800;font-size:19px;background:linear-gradient(90deg,var(--vi),var(--bl));-webkit-background-clip:text;background-clip:text;color:transparent;margin-bottom:10px}
.nav{display:flex;align-items:center;gap:9px;width:100%;padding:8px 9px;margin:2px 0;border:0;border-radius:11px;background:transparent;color:var(--tx);font:inherit;cursor:pointer;text-align:start}
.nav:hover{background:var(--bg3)}.nav.on{background:#8b5cf630;outline:1px solid var(--vi)}.nav small{display:block;color:var(--mu);font-size:11px}
.dot{width:9px;height:9px;border-radius:50%;background:#555;margin-inline-start:auto;flex:none}.dot.on{background:var(--ok);box-shadow:0 0 8px var(--ok)}
.av{border-radius:50%;display:grid;place-items:center;flex:none;overflow:hidden;font-size:calc(var(--s)*.55);width:var(--s);height:var(--s)}.av img{width:100%;height:100%;object-fit:cover}
.bar{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-bottom:12px;padding:9px 11px;background:var(--bg2);border:1px solid var(--line);border-radius:14px}.bar .sp{flex:1}
button,select,textarea,input{font:inherit;color:var(--tx)}
.btn{border:1px solid var(--line);background:var(--bg3);padding:7px 13px;border-radius:10px;cursor:pointer;text-decoration:none;display:inline-block}
.btn:hover{border-color:var(--vi)}.btn:disabled{opacity:.45;cursor:not-allowed}.btn.p{background:linear-gradient(90deg,var(--vi),var(--bl));border:0;font-weight:600}
.btn.ok{background:#16653466;border-color:var(--ok)}.btn.no{background:#7f1d1d66;border-color:var(--no)}.btn.wa{background:#78350f66;border-color:var(--wa)}
select,textarea,input[type=text],input[type=password]{background:var(--bg3);border:1px solid var(--line);border-radius:10px;padding:8px;max-width:100%}
textarea{width:100%}h2{margin:0 0 6px}h3{margin:14px 0 8px}.mu{color:var(--mu)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:12px}
.card{background:var(--bg2);border:1px solid var(--line);border-radius:16px;padding:14px;margin-bottom:12px}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:8px 0;border-bottom:1px solid var(--line);flex-wrap:wrap}.row:last-child{border:0}
.tag{font-size:12px;padding:2px 9px;border-radius:99px;background:#8b5cf633;color:#c4b5fd;white-space:nowrap}
.tag.ok{background:#16653466;color:#86efac}
.tag.wa{background:#78350f66;color:#fcd34d}
.chat{display:flex;flex-direction:column;gap:8px;height:260px;overflow:auto;padding:10px;background:var(--bg);border:1px solid var(--line);border-radius:14px}
.msg{max-width:88%;padding:7px 11px;border-radius:14px;background:var(--bg3);white-space:pre-wrap}.msg b{display:block;font-size:12px;color:var(--mu)}
.msg.me{align-self:flex-end;background:#3b82f633}.msg.sys{align-self:center;background:transparent;color:var(--mu);font-size:13px}
.draft{border:1px dashed var(--wa);background:#f59e0b12;border-radius:12px;padding:10px;margin:6px 0}.draft.ok{border-color:var(--ok);border-style:solid}.draft.no{border-color:var(--no);opacity:.6}
.draft pre{margin:6px 0;white-space:pre-wrap;font:inherit}.draft textarea{min-height:110px}
.in{display:flex;gap:8px;margin-top:8px}.in input{flex:1}
.screen{position:relative;overflow:hidden;aspect-ratio:16/9;background:#05040d;border:3px solid var(--line);border-radius:14px}
.screen.big{height:calc(100vh - 90px);aspect-ratio:auto;width:100%}
.zm{position:absolute;inset:0;transition:transform .3s}.stage{position:absolute;inset:0;background:#fff;color:#222;padding:5%}
.stage h4{margin:0 0 6px;font-size:22px;color:#4c1d95}.pr{display:flex;gap:8px;margin-top:10px}.pr i{flex:1;height:60px;border-radius:8px;background:linear-gradient(135deg,#c4b5fd,#93c5fd);font-style:normal;display:grid;place-items:center;font-size:12px}
.ptr{position:absolute;width:28px;height:28px;margin:-14px;border-radius:50%;border:3px solid var(--no);background:#ef444455;pointer-events:none;z-index:2}
.cap{position:absolute;inset:0;cursor:crosshair;z-index:3}.off{position:absolute;inset:0;display:grid;place-items:center;color:var(--mu);text-align:center;padding:10px}
.bigov{position:fixed;inset:0;background:#05040dee;z-index:20;padding:12px}
.modal{position:fixed;inset:0;background:#000a;display:grid;place-items:center;z-index:30}.modal .card{width:min(440px,92vw);margin:0}
.pk{display:flex;flex-wrap:wrap;gap:8px}.pk button{border:2px solid transparent;border-radius:50%;cursor:pointer;background:var(--bg3);font-size:22px;width:44px;height:44px}.pk button.on{border-color:var(--vi)}
.toast{position:fixed;bottom:20px;inset-inline:0;margin:auto;width:max-content;max-width:90vw;background:var(--vi);padding:10px 18px;border-radius:12px;z-index:40}
.cols{display:grid;grid-template-columns:1fr 1fr;gap:12px}.form{display:grid;gap:8px}.form input,.form select{width:100%}
#ofc{display:flex;height:100%}#w3wrap{position:relative;flex:1;min-width:0}#w3{position:absolute;inset:0}
#dock{width:min(500px,46%);overflow:auto;border-inline-start:1px solid var(--line);padding:14px;background:var(--bg2)}
.hud{position:absolute;top:10px;inset-inline-end:10px;display:flex;gap:6px;flex-wrap:wrap;z-index:2;max-width:78%;justify-content:flex-end}.hud .btn{background:#15122add;padding:6px 10px;font-size:13px}
.hint{position:absolute;bottom:8px;inset-inline:10px;text-align:center;color:var(--mu);font-size:12px;pointer-events:none;z-index:1}
.pad{position:absolute;bottom:34px;inset-inline-start:12px;display:none;grid-template-columns:repeat(3,48px);gap:4px;z-index:2}.pad button{height:48px;border-radius:12px;border:1px solid var(--line);background:#15122acc;font-size:20px}
@media(pointer:coarse){.pad{display:grid}}
.login{max-width:760px;margin:30px auto}.pcard{cursor:pointer;text-align:center;padding:16px}.pcard:hover{border-color:var(--vi)}
@media(max-width:800px){#app{grid-template-columns:1fr;grid-template-rows:auto 1fr}aside{display:flex;gap:4px;overflow-x:auto;border:0;border-bottom:1px solid var(--line);align-items:center}.logo,.nav small,.aside-h{display:none}.nav{width:auto;white-space:nowrap}.cols{grid-template-columns:1fr}#ofc{flex-direction:column}#w3wrap{flex:none;height:44vh}#dock{width:100%;flex:1;border:0;border-top:1px solid var(--line)}}
</style>
</head>
<body>
<div id="app"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const P={
m:{n:'يوسف مهني',f:'يوسف محمد أحمد محمد مهني',r:'المدير العام',c:'القاهرة',g:'اهلا بيك يا يوسف مهني، فيه كام عميل مستني، وكام مشروع محتاج مراجعة، تحب نبدأ بإيه؟',st:'تمام يا يوسف، جهزت المسودة دي بسرعة وبشكل احترافي:'},
a:{n:'يوسف أبو علي',f:'يوسف أحمد رشاد إسماعيل أبو علي',r:'التسويق والسوشيال ميديا والأموال والحسابات والإيميلات',c:'الغربية',g:'اهلا بيك يا يوسف أبو علي، فيه كام رسالة تسويق، وكام عميل محتاج متابعة، وحسابات الشركة عاملة ايه؟',st:'حاضر، دي مسودة متابعة للعميل والحسابات:'},
d:{n:'محمد',f:'محمد',r:'المساعدة وكتابة الأكواد',c:'',g:'اهلا بيك يا محمد، فيه كام كود محتاج يتكتب او يتعدل، تحب نبدأ بإيه؟',st:'ماشي، دي مسودة التعديل / الكود للمراجعة:'}};
const NAMES={m:'يوسف مهني',a:'يوسف أبو علي',d:'محمد',c:'عميل'};
const EM=['👨‍💼','📈','💻','🙋','🧑‍🚀','🦊','🐯','🦁','🤖','👑','🚀','🎧','🧠','⚡','🔥','🌙'];
const GR=['#8b5cf6,#3b82f6','#3b82f6,#06b6d4','#a855f7,#ec4899','#6366f1,#8b5cf6','#0ea5e9,#6366f1','#7c3aed,#2563eb','#d946ef,#8b5cf6','#2563eb,#1e3a8a'];
const PRICE='السعر بيكون حسب تفاصيل المشروع، ممكن تقولي عايز ايه بالظبط؟ كام صفحة؟ فيه متجر؟ فيه لوحة تحكم؟ وبعدين نحدد السعر مع بعض في النقاش مع يوسف مهني ويوسف أبو علي';
const CLOSED='المكتب مقفول دلوقتي، سيب رسالتك وهنرد عليك أول ما نفتح';
const AV={m:{e:'👨‍💼',c:0},a:{e:'📈',c:1},d:{e:'💻',c:2},c:{e:'🙋',c:3}};
const D={projects:{},clients:{},msgs:{},queue:{},quotes:{},reviews:{},archive:{},auth:{},meet:{},mchat:{}};
const COLS=Object.keys(D);
const LS_KEY='us_virtual_office_v1';
let DB=null,ROOM=null,SAMPLE=null,DL=null;const PM={};
const S={me:null,view:'office',panel:null,login:null,open:{m:false,a:false,d:false},tw:{m:[],a:[],d:[]},cid:null,sel:null,edit:null,pe:null,ce:null,modal:null,big:false,pt:false,pimg:null,twc:'',draftAI:{},busyAI:false};
try{const s=sessionStorage.getItem('us_me');if(s){const o=JSON.parse(s);S.me=o.me;S.cid=o.cid}}catch(e){}
try{const saved=localStorage.getItem(LS_KEY);if(saved){const o=JSON.parse(saved);COLS.forEach(c=>{if(o[c]&&typeof o[c]==='object')D[c]=o[c]});if(D.meet&&D.meet.av)Object.keys(D.meet.av).forEach(k=>AV[k]=D.meet.av[k])}}catch(e){}
function saveLocal(){try{localStorage.setItem(LS_KEY,JSON.stringify(D))}catch(e){}}
const esc=t=>String(t==null?'':t).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const $=s=>document.querySelector(s);const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,6);
const M=()=>D.meet.state||{on:false,in:[],inv:[],board:'',link:''};const SCRN=()=>D.meet.screen||{on:false,pid:'',zoom:1,ptr:null};
function toast(t){const d=document.createElement('div');d.className='toast';d.textContent=t;document.body.appendChild(d);setTimeout(()=>d.remove(),2800)}
let pend=false;
function busy(){const a=document.activeElement;return a&&/INPUT|TEXTAREA|SELECT/.test(a.tagName)&&a.closest('#app')}
function sched(){if(busy()){pend=true;return}render()}
document.addEventListener('focusout',()=>setTimeout(()=>{if(pend&&!busy()){pend=false;render()}},150));
function put(c,id,o){D[c][id]=o;saveLocal();if(DB)DB.collection(c).doc(id).set(o).catch(()=>toast('تعذر الحفظ المشترك'))}
function rm(c,id){delete D[c][id];saveLocal();if(DB)DB.collection(c).doc(id).delete().catch(()=>{})}
async function H(s){const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode('us1:'+s));return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')}
const online=k=>!!S.open[k]&&S.me===k||Object.values(PM).some(p=>p.presence&&p.presence.p===k&&p.presence.open);
function av(k,s=40){const a=AV[k]||AV.c;return `<span class='av' style='--s:${s}px;background:linear-gradient(135deg,${GR[a.c%GR.length]})'>${a.img?`<img src='${a.img}' alt=''>`:a.e}</span>`}
function setPresence(o){if(ROOM)try{ROOM.presence(o)}catch(e){}}
function saveSession(){try{sessionStorage.setItem('us_me',JSON.stringify({me:S.me,cid:S.cid}))}catch(e){}}
async function downloadHtml(filename,html){
 if(DL&&DL.save){try{await DL.save({filename,data:html});return}catch(e){}}
 try{const b=new Blob([html],{type:'text/html;charset=utf-8'});const u=URL.createObjectURL(b);const a=document.createElement('a');a.href=u;a.download=filename;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(u),1000);toast('تم تحميل الملف')}catch(e){toast('التحميل مش متاح هنا – انسخ النص')}
}
function draftFor(k,text){
 if(/بكام|كام\s|السعر|سعر/.test(text)&&!/عرض سعر/.test(text))return{title:'رد على سؤال السعر',text:PRICE};
 if(/عرض سعر|متجر|صفحة هبوط|تطبيق/.test(text))return{title:'مسودة عرض سعر',text:`عرض سعر – Unlimited Studio\nالخدمة: ${text.replace(/جهز(ي)?|عرض سعر|لعميل/g,'').trim()||'حسب الطلب'}\nالسعر: يتم تحديده بعد النقاش\nالعربون: بالنقاش\nالتسليم: حسب الاتفاق\nالتواصل: يوسف مهني ويوسف أبو علي`,type:'quote'};
 return{title:'مسودة',text:`${P[k].st}\n${text}`}}
function threadText(cid){return Object.values(D.msgs).filter(m=>m.cid===cid).sort((a,b)=>a.ts-b.ts).slice(-8).map(m=>(m.from==='c'?'العميل':NAMES[m.from]||'الشركة')+': '+m.text).join('\n')}
async function aiDraft(k,text,cid){
 const d=draftFor(k,text);if(d.text===PRICE||d.type==='quote'||!SAMPLE)return d;
 try{S.busyAI=true;const r=await SAMPLE(sp(k)+'\n\nاكتب المسودة فقط بدون مقدمات.\n'+(cid?'سياق المحادثة:\n'+threadText(cid)+'\n':'')+'المطلوب: '+text,{cache:false,modelTier:'quick'});S.busyAI=false;if(r&&r.text)return{title:'مسودة (Claude)',text:r.text.trim()}}catch(e){S.busyAI=false;toast('الذكاء الاصطناعي مش متاح – استخدمت المسودة العادية')}
 return d}
function addQ(k,d,cid){const id=uid();put('queue',id,{id,k,cid:cid||'',type:d.type||'reply',title:d.title,text:d.text,st:'pending',ts:Date.now()});return id}
function sendMsg(cid,from,text){put('msgs',uid(),{cid,from,text,ts:Date.now()})}
function approve(q){const cid=q.cid;
 if(q.type==='quote'){put('quotes',q.id,{id:q.id,cid,title:q.text.split('\n')[1]||'عرض سعر',text:q.text,ts:Date.now()})}
 if(q.type==='summary'){put('archive',q.id,{id:q.id,title:'ملخص اجتماع',text:q.text,ts:Date.now()});put('mchat',uid(),{f:'sys',t:'الملخص اتبعت ليوسف أبو علي ومحمد بعد موافقة يوسف مهني ✅',ts:Date.now()})}
 if(cid&&q.type!=='summary')sendMsg(cid,q.k,q.text);
 put('queue',q.id,{...q,st:'sent'});toast('اتبعت بعد موافقتك')}
function card(q){if(!q)return'';const can=S.me==='m';const cl=D.clients[q.cid];
 const hd=`<b>${esc(q.title)}</b> <span class='tag'>من ${NAMES[q.k]}</span>${cl?` <span class='tag'>${esc(cl.name)}</span>`:''}`;
 if(q.st==='sent'){const ph=cl&&cl.phone?String(cl.phone).replace(/\D/g,''):'';return `<div class='draft ok'>${hd}<pre>${esc(q.text)}</pre>✅ اتبعت بعد موافقة يوسف مهني <button class='btn' data-a='cp' data-i='${q.id}'>نسخ</button>${ph?`<a class='btn' target='_blank' rel='noopener' href='https://wa.me/${ph}?text=${encodeURIComponent(q.text)}'>واتساب</a>`:''}${q.type==='quote'?`<button class='btn' data-a='dlq' data-i='${q.id}'>تحميل عرض السعر</button>`:''}</div>`}
 if(q.st==='no')return `<div class='draft no'>${hd}<pre>${esc(q.text)}</pre>❌ اتلغت</div>`;
 const body=S.edit===q.id?`<textarea id='ed${q.id}'>${esc(q.text)}</textarea>`:`<pre>${esc(q.text)}</pre>`;
 const bt=S.edit===q.id?`<button class='btn ok' data-a='save' data-i='${q.id}'>حفظ التعديل</button>`:`<button class='btn ok' data-a='ok' data-i='${q.id}' ${can?'':'disabled'}>✅ موافق ابعتي</button><button class='btn wa' data-a='edit' data-i='${q.id}' ${can?'':'disabled'}>✏️ عدلي</button><button class='btn no' data-a='no' data-i='${q.id}' ${can?'':'disabled'}>❌ الغي</button>`;
 return `<div class='draft'>${hd}${body}<div style='display:flex;gap:6px;flex-wrap:wrap'>${bt}</div>${can?'':'<small class="mu">في انتظار موافقة يوسف مهني</small>'}</div>`}
function chatBox(id,msgs,hint,ph,noInput){return `<div class='chat' id='ch-${id}'>${msgs.map(m=>{if(m.f==='sys')return `<div class='msg sys'>${esc(m.t)}</div>`;return `<div class='msg ${m.f===S.me?'me':''}'><b>${esc(NAMES[m.f]||m.f)}</b>${esc(m.t||'')}${m.q?card(D.queue[m.q]):''}</div>`}).join('')||`<div class='msg sys'>${esc(hint||'ابدأ الكلام')}</div>`}</div>${noInput?'':`<div class='in'><input type='text' id='in-${id}' placeholder='${esc(ph||'اكتب هنا…')}' data-room='${id}'><button class='btn p' data-a='send' data-room='${id}'>ابعت</button></div>`}`}
/* ---------- screen ---------- */
let SN=document.createElement('div'),SB=document.createElement('div'),sig='';
function buildScreen(big){const s=SCRN(),p=D.projects[s.pid];let inner;
 if(!s.on)inner=`<div class='off'>مفيش عرض شغال دلوقتي</div>`;
 else if(p&&p.html)inner=`<iframe sandbox='allow-scripts' srcdoc='${esc(p.html)}' style='width:100%;height:100%;border:0;background:#fff'></iframe>`;
 else if(p&&p.img)inner=`<img src='${p.img}' alt='' style='width:100%;height:100%;object-fit:contain;background:#fff'>`;
 else inner=`<div class='stage'><h4>${esc(p?p.name:'متجر أحمد (نموذج)')}</h4><div>${p&&p.url?esc(p.url):'أحدث المنتجات – شحن لكل المحافظات'}</div><div class='pr'><i>منتج 1</i><i>منتج 2</i><i>منتج 3</i></div><div class='pr'><i style='height:30px'>اشتري دلوقتي</i></div></div>`;
 return `<div class='screen ${big?'big':''}'><div class='zm'>${inner}</div><div class='ptr' style='display:none'></div>${S.me!=='c'&&S.pt?`<div class='cap' data-a='point'></div>`:''}</div>`}
function fixScreen(n){const s=SCRN(),zm=n.querySelector('.zm'),pt=n.querySelector('.ptr');if(!zm)return;zm.style.transform=`scale(${s.zoom||1})`;zm.style.transformOrigin=s.ptr?`${s.ptr.x}% ${s.ptr.y}%`:'50% 50%';if(pt){if(s.ptr&&s.on){pt.style.display='block';pt.style.left=s.ptr.x+'%';pt.style.top=s.ptr.y+'%'}else pt.style.display='none'}}
function mountScreens(){const s=SCRN(),p=D.projects[s.pid]||{};const g=JSON.stringify([s.on,s.pid,p.ts,S.me==='c',S.pt]);const slot=$('#scrslot'),bs=$('#bigslot');
 if(g!==sig){sig=g;SN.innerHTML=buildScreen(false);SB.innerHTML=buildScreen(true)}
 if(slot){slot.appendChild(SN);fixScreen(SN)}if(bs){bs.appendChild(SB);fixScreen(SB)}if(SCR3)rd(SCR3)}
function screenBox(){const s=SCRN(),pres=S.me!=='c';
 return `<div class='card'><h3 style='margin-top:0'>🖥️ شاشة العرض</h3><div id='scrslot'></div><div class='bar' style='margin:10px 0 0'>${pres?`<select id='psel'><option value=''>نموذج تجريبي</option>${Object.values(D.projects).map(p=>`<option value='${p.id}' ${s.pid===p.id?'selected':''}>${esc(p.name)}</option>`).join('')}</select><button class='btn p' data-a='show'>اعرض الموقع</button><button class='btn no' data-a='stop'>اوقف العرض</button><button class='btn ${S.pt?'ok':''}' data-a='ptog'>🎯 تأشير</button><label class='mu'>زوم <input type='range' min='1' max='2.5' step='.1' value='${s.zoom||1}' id='zoom'></label>`:''}<button class='btn' data-a='big'>⛶ كبّر الشاشة</button></div></div>`}
/* ---------- views ---------- */
function sp(k){const p=P[k];return `أنت "الشخصية الافتراضية" (Digital Twin) لـ ${p.f}، ${p.r} في شركة Unlimited Studio (استوديو برمجة، مقره القاهرة والغربية، شغله أونلاين لكل المحافظات).
الأسلوب: ${k==='m'?'بتتكلم كمدير بالمصري، عملي وسريع واحترافي':k==='a'?'بتتكلم كمسؤول تسويق وفلوس بالمصري، مهتم بالعملاء والمتابعة والحسابات':'بتتكلم كمساعد ومبرمج بالمصري، بتكتب الأكواد وتراجعها وتنفذ التعديلات بسرعة'}.
الخدمات: مواقع تعريفية، متاجر إلكترونية، صفحات هبوط، تطبيقات، تعديل مواقع.
القواعد الذهبية:
1. Copilot Mode: ما تشتغلش إلا لما ${p.n} يفتح المكتب.
2. ممنوع ترسل أي حاجة لأي عميل أو شريك من غير موافقة يوسف مهني شخصيا. جهز مسودة واعرضها واستنى: ✅ ابعتي / ✏️ عدلي / ❌ الغي.
3. ممنوع أي سعر جاهز أو معاد من غير مراجعة. لو سألوا "بكام؟" رد: "${PRICE}".
4. في عروض الأسعار اكتب مكان السعر: "يتم تحديده بعد النقاش".
5. سياسة الشغل: عربون بالنقاش، تسليم حسب الاتفاق.
6. لو المكتب مقفول رد: "${CLOSED}".
7. بعد أي اجتماع اعمل ملخص (الكلام، القرارات، المسؤوليات، المواعيد) واعرضه على يوسف مهني قبل الإرسال.
8. لو الموقع المطلوب لعميل: اكتبه في ملف HTML واحد، اعرض الكود الأول، ولا تنفذ تعديل إلا بعد كلمة "موافق".`}
function vLogin(){const l=S.login;
 const cards=['m','a','d'].map(k=>`<div class='card pcard' data-a='pick' data-k='${k}'>${av(k,64)}<h3>${P[k].n}</h3><small class='mu'>${P[k].r}</small><div class='mu'>${D.auth[k]?'🔒 باسورد':'🆕 لسه معملتش باسورد'}</div></div>`).join('')+`<div class='card pcard' data-a='pick' data-k='c'>${av('c',64)}<h3>عميل</h3><small class='mu'>ادخل بكود العميل</small></div>`;
 let form='';if(l&&l!=='c')form=`<div class='card'><h3 style='margin-top:0'>دخول ${P[l].n}</h3><div class='form'><input type='password' id='pw' placeholder='الباسورد' autocomplete='off'>${D.auth[l]?'':`<input type='password' id='pw2' placeholder='أكد الباسورد (أول مرة – 4 حروف على الأقل)'>`}<button class='btn p' data-a='enter'>دخول</button></div></div>`;
 if(l==='c')form=`<div class='card'><h3 style='margin-top:0'>دخول العميل</h3><div class='form'><input type='text' id='pw' placeholder='كود العميل اللي اتبعتلك'><button class='btn p' data-a='enter'>دخول</button></div></div>`;
 return `<div class='login'><div class='logo' style='font-size:28px'>Unlimited Studio</div><p class='mu'>اختار مكتبك. كل شخصية بباسورد، ومحدش يدخل مكتب التاني.</p>${DB?'':'<div class="card mu">💾 وضع الحفظ المحلي شغال تلقائياً. وللحفظ المشترك بين الأجهزة افتح الصفحة من claude.ai.</div>'}<div class='grid'>${cards}</div>${form}</div>`}
function vPerson(k){const p=P[k];
 if(S.me!==k)return `<div class='card'>🔒 دي غرفة ${p.n} الخاصة. بتتفتح بباسوردها بس.</div>`;
 const o=online(k);
 return `<div class='bar'>${av(k,52)}<div><b>${p.f}</b><br><span class='mu'>${p.r}${p.c?' – '+p.c:''}</span></div><span class='sp'></span><span class='tag' style='${o?'background:#22c55e33;color:#86efac':''}'>${o?'Online':'Offline'}</span><button class='btn' data-a='av' data-k='${k}'>🎭</button><button class='btn' data-a='pwm'>🔑</button></div>
 ${S.open[k]?`<p class='mu'>اكتب أمر للشخصية (مثال: جهزي عرض سعر لعميل عايز متجر). هترد بمسودة وتستنى موافقة يوسف مهني.</p><div class='bar'>لعميل: <select id='twc'><option value=''>— بدون —</option>${Object.values(D.clients).map(c=>`<option value='${c.id}' ${S.twc===c.id?'selected':''}>${esc(c.name)}</option>`).join('')}</select></div>${chatBox(k,S.tw[k],'اكتب أمر…','اكتب أمر…')}`:`<div class='card'>الشخصية نايمة. دوس "افتح المكتب" من القايمة.</div>`}`}
function vMeet(){const m=M(),inMt=m.in.includes(S.me),inv=m.inv.includes(S.me)&&!inMt;
 const msgs=Object.values(D.mchat).sort((a,b)=>a.ts-b.ts);
 return `<div class='bar'><b>غرفة اجتماعات Unlimited</b><span class='sp'></span><button class='btn p' data-a='mstart' ${S.me==='c'||m.on?'disabled':''}>ابدأ اجتماع</button><button class='btn' data-a='minv' data-k='a' ${m.on?'':'disabled'}>ادعي يوسف أبو علي</button><button class='btn' data-a='minv' data-k='d' ${m.on?'':'disabled'}>ادعي محمد</button><button class='btn no' data-a='mend' ${m.on&&inMt?'':'disabled'}>انهي الاجتماع</button></div>
 ${inv?`<div class='card'>عندك دعوة للاجتماع <button class='btn ok' data-a='mjoin'>ادخل الاجتماع</button></div>`:''}
 <div class='bar'>${m.on?m.in.map(k=>`<span style='display:flex;gap:6px;align-items:center'>${av(k,32)}${NAMES[k]}</span>`).join(''):'<span class="mu">مفيش اجتماع شغال</span>'}</div>
 <div class='bar'>🎙️ الصوت: الصق رابط مكالمة (Meet/Zoom): <input type='text' id='mlink' value='${esc(m.link)}' placeholder='https://…' style='flex:1;min-width:140px'>${/^https:\/\//.test(m.link||'')?`<a class='btn ok' target='_blank' rel='noopener' href='${esc(m.link)}'>افتح المكالمة</a>`:''}</div>
 <div class='card'><b>📋 السبورة</b><textarea id='board' style='background:#f4f0e6;color:#222;min-height:80px;margin-top:6px'>${esc(m.board)}</textarea></div>
 ${chatBox('meet',msgs,'اكتب قرار: أو مهمة: أو ميعاد: عشان يظهروا في الملخص','رسالة للاجتماع…')}${screenBox()}`}
function clientThread(cid){return Object.values(D.msgs).filter(m=>m.cid===cid).sort((a,b)=>a.ts-b.ts).map(m=>({f:m.from,t:m.text}))}
function vClientRoom(){
 if(S.me==='c'){const c=D.clients[S.cid];if(!c)return `<div class='card'>الكود مش لاقي عميل. ارجع وادخل تاني.</div>`;
  const pubReviews=Object.values(D.reviews).filter(r=>r.pub).sort((a,b)=>b.ts-a.ts);
  return `<div class='bar'>${av('c',44)}<b>أهلا ${esc(c.name)} 👋</b></div>${chatBox('client',clientThread(c.id),'اكتب رسالتك… (جرب: بكام؟)','اكتب رسالتك…')}<p class='mu'>رد الفريق بيظهر بعد موافقة يوسف مهني.</p>${screenBox()}${pubReviews.length?`<div class='card'><h3>⭐ آراء العملاء</h3>${pubReviews.map(r=>`<div class='row'><div><b>${esc(r.name)}</b> <span class='mu'>${esc(r.project||'')}</span><div class='mu'>${esc(r.text)}</div></div><span class='tag'>${'★'.repeat(r.rating||5)}</span></div>`).join('')}</div>`:''}`}
 return `<div class='card'><b>غرفة العميل</b><p class='mu'>العملاء بيدخلوا هنا بكودهم ويشوفوا الشاشة معاكم. ردودك عليهم من "صندوق العملاء".</p><button class='btn p' data-a='go' data-v='inbox'>افتح صندوق العملاء</button></div>${screenBox()}`}
function vInbox(){const cl=Object.values(D.clients);const sel=S.sel&&D.clients[S.sel]?S.sel:(cl[0]&&cl[0].id);
 const c=D.clients[sel];const last=id=>{const m=Object.values(D.msgs).filter(x=>x.cid===id).sort((a,b)=>b.ts-a.ts)[0];return m?m.text.slice(0,30):'—'};
 const qs=Object.values(D.queue).filter(q=>q.cid===sel&&q.st==='pending');
 return `<h2>صندوق العملاء</h2><div class='cols' style='grid-template-columns:260px 1fr'><div>${cl.map(x=>`<div class='card pcard' style='text-align:start;padding:10px;${x.id===sel?'border-color:var(--vi)':''}' data-a='selc' data-i='${x.id}'><b>${esc(x.name)}</b><br><small class='mu'>${esc(last(x.id))}</small></div>`).join('')||'<div class="card mu">مفيش عملاء. ضيف من "العملاء".</div>'}</div>
 <div>${c?`<div class='card'><b>${esc(c.name)}</b> <span class='tag'>كود: ${esc(c.code)}</span> ${c.phone?`<span class='tag'>${esc(c.phone)}</span>`:''}</div>${chatBox('inbox',clientThread(sel),'مفيش رسايل لسه','',true)}${qs.map(card).join('')}
 <div class='card'><textarea id='rp' placeholder='رد على ${esc(c.name)}…' style='min-height:80px'>${esc(S.draftAI[sel]||'')}</textarea><div class='bar' style='margin:8px 0 0'><button class='btn' data-a='ai'>✨ مسودة بالذكاء الاصطناعي ${S.busyAI?'…':''}</button><button class='btn p' data-a='reply'>${S.me==='m'?'إرسال مباشر (أنا يوسف مهني)':'ابعت للموافقة'}</button></div></div>`:''}</div></div>`}
function vQueue(){const l=Object.values(D.queue).sort((a,b)=>b.ts-a.ts);return `<h2>صندوق الموافقات</h2><p class='mu'>كل مسودة هنا مستنية موافقة يوسف مهني.</p>${l.map(card).join('')||'<div class="card">مفيش مسودات.</div>'}`}
function vProjects(){const ps=Object.values(D.projects).sort((a,b)=>b.ts-a.ts),e=D.projects[S.pe]||{};
 return `<h2>المشاريع</h2><div class='card'><h3 style='margin-top:0'>${S.pe?'تعديل مشروع':'أضف مشروع إنت عملته'}</h3><div class='form'><input type='text' id='pn' placeholder='اسم المشروع' value='${esc(e.name)}'><select id='pc'><option value=''>— العميل —</option>${Object.values(D.clients).map(c=>`<option value='${c.id}' ${e.cid===c.id?'selected':''}>${esc(c.name)}</option>`).join('')}</select><select id='ps'>${['جديد','تحت التنفيذ','مراجعة','اتسلم'].map(s=>`<option ${e.st===s?'selected':''}>${s}</option>`).join('')}</select><input type='text' id='pu' placeholder='رابط الموقع (اختياري)' value='${esc(e.url)}'><textarea id='ph' placeholder='الصق كود الموقع (HTML واحد) عشان يتعرض حي على الشاشة' style='min-height:110px'>${esc(e.html)}</textarea><label class='mu'>أو صورة للموقع: <input type='file' accept='image/*' id='pimg'></label><small class='mu'>${S.pimg?'✅ الصورة جاهزة':(e.img?'فيه صورة محفوظة':'')}</small><div class='bar' style='margin:0'><button class='btn p' data-a='psave'>حفظ المشروع</button>${S.pe?`<button class='btn' data-a='pcancel'>إلغاء التعديل</button>`:''}</div></div></div>
 ${ps.map(p=>`<div class='card'><div class='row'><b>${esc(p.name)}</b><span class='tag'>${esc(p.st)}</span></div><div class='mu'>${p.cid&&D.clients[p.cid]?'العميل: '+esc(D.clients[p.cid].name):''} ${p.html?'· كود HTML':''} ${p.img?'· صورة':''}</div><div class='bar' style='margin:8px 0 0'><button class='btn p' data-a='pshow' data-i='${p.id}'>اعرضه على الشاشة</button><button class='btn' data-a='pedit' data-i='${p.id}'>تعديل</button><button class='btn no' data-a='pdel' data-i='${p.id}'>حذف</button></div></div>`).join('')||'<div class="card mu">مفيش مشاريع لسه. أضف أول مشروع من فوق.</div>'}`}
function vClients(){const e=D.clients[S.ce]||{};
 return `<h2>العملاء</h2><div class='card'><div class='form'><input type='text' id='cn' placeholder='اسم العميل' value='${esc(e.name)}'><input type='text' id='cph' placeholder='رقم الواتساب (مع كود الدولة)' value='${esc(e.phone)}'><input type='text' id='cno' placeholder='ملاحظات' value='${esc(e.note)}'><div class='bar' style='margin:0'><button class='btn p' data-a='csave'>${S.ce?'حفظ التعديل':'إضافة عميل'}</button>${S.ce?`<button class='btn' data-a='ccancel'>إلغاء</button>`:''}</div></div></div>
 ${Object.values(D.clients).map(c=>`<div class='card'><div class='row'><b>${esc(c.name)}</b><span class='tag'>كود الدخول: ${esc(c.code)}</span></div><div class='mu'>${esc(c.phone)} ${esc(c.note)}</div><div class='bar' style='margin:8px 0 0'><button class='btn' data-a='selc' data-i='${c.id}' data-go='inbox'>رسايله</button><button class='btn' data-a='cedit' data-i='${c.id}'>تعديل</button><button class='btn no' data-a='cdel' data-i='${c.id}'>حذف</button></div></div>`).join('')||'<div class="card mu">مفيش عملاء. ضيف أول عميل.</div>'}`}
function vReviews(){const list=Object.values(D.reviews).sort((a,b)=>b.ts-a.ts);const canPub=S.me==='m';
 return `<h2>آراء العملاء</h2><p class='mu'>سجّل آراء العملاء بعد تسليم المشاريع، واعتمد منها اللي يظهر للعملاء في غرفتهم.</p>
 <div class='card'><h3 style='margin-top:0'>إضافة رأي عميل</h3><div class='form'><input type='text' id='rvn' placeholder='اسم العميل'><select id='rvp'><option value=''>— المشروع المرتبط (اختياري) —</option>${Object.values(D.projects).map(p=>`<option value='${esc(p.name)}'>${esc(p.name)}</option>`).join('')}</select><select id='rvr'><option value='5'>★★★★★ (5/5)</option><option value='4'>★★★★☆ (4/5)</option><option value='3'>★★★☆☆ (3/5)</option></select><textarea id='rvt' placeholder='اكتب رأي العميل في الشغل والتعامل…' style='min-height:80px'></textarea><button class='btn p' data-a='rvadd'>حفظ الرأي</button></div></div>
 ${list.map(r=>`<div class='card'><div class='row'><div><b>${esc(r.name)}</b> ${r.project?`<span class='tag'>${esc(r.project)}</span>`:''} <span class='tag'>${'★'.repeat(r.rating||5)}</span></div><span class='tag ${r.pub?'ok':'wa'}'>${r.pub?'منشور للعملاء':'بانتظار اعتماد يوسف مهني'}</span></div><p style='margin:8px 0'>${esc(r.text)}</p><div class='bar' style='margin:0'><button class='btn ${r.pub?'wa':'ok'}' data-a='rvpub' data-i='${r.id}' ${canPub?'':'disabled'}>${r.pub?'إخفاء عن العملاء':'اعتماد ونشر للعملاء'}</button><button class='btn no' data-a='rvdel' data-i='${r.id}' ${canPub?'':'disabled'}>حذف</button></div></div>`).join('')||'<div class="card mu">مفيش آراء متسجلة لسه.</div>'}`}
function vDocs(){return `<h2>عروض الأسعار</h2>${Object.values(D.quotes).sort((a,b)=>b.ts-a.ts).map(q=>`<div class='card'><div class='row'><b>${esc(q.title)}</b><span class='tag'>السعر: بالنقاش</span></div><pre style='white-space:pre-wrap;font:inherit'>${esc(q.text)}</pre><button class='btn' data-a='dlq' data-i='${q.id}'>تحميل عرض السعر</button></div>`).join('')||'<div class="card mu">مفيش عروض متوافق عليها.</div>'}<h2>أرشيف الاجتماعات</h2>${Object.values(D.archive).sort((a,b)=>b.ts-a.ts).map(q=>`<div class='card'><b>${esc(q.title)}</b> <small class='mu'>${new Date(q.ts).toLocaleString('ar-EG')}</small><pre style='white-space:pre-wrap;font:inherit'>${esc(q.text)}</pre></div>`).join('')||'<div class="card mu">مفيش ملخصات متوافق عليها.</div>'}`}
function vPrompts(){return `<h2>ملفات تعريف الشخصيات (System Prompt)</h2>${['m','a','d'].map(k=>`<div class='card'><div class='row'><b>${P[k].n}</b><button class='btn' data-a='copy' data-k='${k}'>نسخ</button></div><textarea readonly style='min-height:200px' id='sp-${k}'>${esc(sp(k))}</textarea></div>`).join('')}`}
const ZN={meet:'غرفة اجتماعات Unlimited',client:'غرفة العميل',m:'يوسف مهني',a:'يوسف أبو علي',d:'محمد'};
function dock(){const p=S.panel;if(!p)return `<div class='card'><b>أهلا ${NAMES[S.me]}</b><p class='mu'>امشي بأفاتارك لأي غرفة (WASD أو الأسهم أو اضغط على الأرض) وهتفتحلك لوحتها هنا.</p></div>`;
 return p==='m'||p==='a'||p==='d'?vPerson(p):p==='meet'?vMeet():p==='client'?vClientRoom():p==='queue'?vQueue():''}
function vOffice(){return `<div id='ofc'><div id='w3wrap'><div id='w3'></div><div class='hud'>${['m','a','d','meet','client'].map(k=>`<button class='btn' data-a='walk' data-k='${k}'>${ZN[k]}</button>`).join('')}${S.me!=='c'?`<button class='btn' data-a='openq'>✅ الموافقات</button>`:''}</div><div class='pad'><span></span><button data-c='KeyW'>▲</button><span></span><button data-c='KeyA'>◀</button><button data-c='KeyS'>▼</button><button data-c='KeyD'>▶</button></div><div class='hint'>WASD أو الأسهم · اسحب للدوران · اضغط على الأرض للتحرك</div></div><div id='dock'>${dock()}</div></div>`}
function modal(){if(!S.modal)return'';
 if(S.modal==='pw')return `<div class='modal'><div class='card'><h3 style='margin-top:0'>تغيير الباسورد</h3><div class='form'><input type='password' id='op' placeholder='الباسورد الحالي'><input type='password' id='np' placeholder='الجديد (4 حروف على الأقل)'><div class='bar' style='margin:0'><button class='btn p' data-a='pwsave'>حفظ</button><button class='btn' data-a='closem'>إلغاء</button></div></div></div></div>`;
 const k=S.modal,a=AV[k];return `<div class='modal'><div class='card'><h3 style='margin-top:0'>الأفاتار – ${NAMES[k]}</h3><div class='pk'>${EM.map(e=>`<button class='${a.e===e&&!a.img?'on':''}' data-a='pe' data-e='${e}'>${e}</button>`).join('')}</div><h3>اللون</h3><div class='pk'>${GR.map((g,i)=>`<button class='${a.c===i?'on':''}' data-a='pc' data-i='${i}' style='background:linear-gradient(135deg,${g});font-size:0'></button>`).join('')}</div><h3>أو ارفع صورتك</h3><input type='file' accept='image/*' id='upl'><div style='margin-top:14px;display:flex;gap:8px;align-items:center'>${av(k,64)}<button class='btn p' data-a='closem'>تم</button></div></div></div>`}
function nav(v,k,t,sub){return `<button class='nav ${S.view===v?'on':''}' data-a='go' data-v='${v}'><span style='font-size:20px'>${t[0]}</span><span>${t[1]}<small>${sub||''}</small></span></button>`}
function render(){
 if(!S.me){$('#app').innerHTML=`<main>${vLogin()}</main>`;return}
 const v=S.view,pend=Object.values(D.queue).filter(q=>q.st==='pending').length,revCount=Object.values(D.reviews).length,k=S.me;
 const side=`<div class='logo'>Unlimited Studio</div><div class='bar' style='padding:8px'>${av(k,38)}<div><b>${NAMES[k]==='عميل'&&D.clients[S.cid]?esc(D.clients[S.cid].name):NAMES[k]}</b><br><small class='mu'>${k==='c'?'عميل':P[k].r.slice(0,22)}</small></div></div>
 ${k!=='c'?`<button class='btn p' style='width:100%;margin-bottom:8px' data-a='toggle'>${S.open[k]?'اقفل المكتب':'افتح المكتب'}</button>`:''}
 ${nav('office',0,['🧊','المكتب ثلاثي الأبعاد'],'مشي وتنقل')}${k!=='c'?nav('projects',0,['📁','المشاريع'],Object.keys(D.projects).length+' مشروع')+nav('clients',0,['👥','العملاء'],Object.keys(D.clients).length+' عميل')+nav('inbox',0,['💬','صندوق العملاء'])+nav('reviews',0,['⭐','آراء العملاء'],revCount?revCount+' رأي':'')+nav('queue',0,['✅','الموافقات'],pend?pend+' مستني':'')+nav('docs',0,['📄','العروض والأرشيف'])+nav('prompts',0,['🧾','ملفات التعريف']):''}
 ${k!=='c'?`<div class='bar' style='margin-top:8px;padding:6px'><button class='btn' data-a='demoC'>مثال: عميل</button><button class='btn' data-a='demoD'>مثال: اجتماع</button></div>`:''}
 <button class='nav' data-a='logout'><span style='font-size:20px'>🚪</span><span>خروج</span></button>`;
 const main=v==='office'?vOffice():v==='projects'?vProjects():v==='clients'?vClients():v==='inbox'?vInbox():v==='reviews'?vReviews():v==='queue'?vQueue():v==='docs'?vDocs():vPrompts();
 $('#app').innerHTML=`<aside>${side}</aside><main class='${v==='office'?'f':''}'>${main}</main>${modal()}${S.big?`<div class='bigov'><div class='bar'><button class='btn no' data-a='bigoff'>✕ إغلاق</button></div><div id='bigslot'></div></div>`:''}`;
 document.querySelectorAll('.chat').forEach(c=>c.scrollTop=c.scrollHeight);mountScreens();if(v==='office')attach3d()}
/* ---------- actions ---------- */
function resize(file,max,cb){const r=new FileReader();r.onload=()=>{const im=new Image();im.onload=()=>{const s=Math.min(1,max/Math.max(im.width,im.height));const c=document.createElement('canvas');c.width=im.width*s;c.height=im.height*s;c.getContext('2d').drawImage(im,0,0,c.width,c.height);cb(c.toDataURL('image/jpeg',.7))};im.src=r.result};r.readAsDataURL(file)}
async function send(room){const inp=$('#in-'+room);if(!inp)return;const t=inp.value.trim();if(!t)return;inp.value='';
 if(room==='meet'){put('mchat',uid(),{f:S.me,t,ts:Date.now()});return render()}
 if(room==='client'){const cid=S.cid;sendMsg(cid,'c',t);if(!['m','a','d'].some(online))sendMsg(cid,'sys',CLOSED);return render()}
 if(room==='inbox')return;
 if(!S.open[room])return;S.tw[room].push({f:S.me,t});render();
 const d=await aiDraft(room,t,S.twc);const id=addQ(room,d,S.twc);S.tw[room].push({f:room,t:'',q:id});render()}
document.addEventListener('click',async e=>{const t=e.target.closest('[data-a]');if(!t)return;const a=t.dataset.a,i=t.dataset.i,k=t.dataset.k,q=D.queue[i];
 if(a==='point'){const r=t.closest('.screen').getBoundingClientRect();put('meet','screen',{...SCRN(),ptr:{x:Math.round((e.clientX-r.left)/r.width*100),y:Math.round((e.clientY-r.top)/r.height*100)}});return render()}
 if(a==='pick'){S.login=k}
 else if(a==='enter'){const pw=($('#pw')||{}).value||'',l=S.login;
  if(l==='c'){const c=Object.values(D.clients).find(x=>x.code===pw.trim());if(!c)return toast('الكود غلط');S.me='c';S.cid=c.id}
  else if(D.auth[l]){if(await H(l+pw)!==D.auth[l].h)return toast('الباسورد غلط');S.me=l}
  else{if(pw.length<4)return toast('الباسورد لازم 4 حروف على الأقل');if(pw!==($('#pw2')||{}).value)return toast('الباسورد مش متطابق');put('auth',l,{h:await H(l+pw)});S.me=l}
  S.login=null;S.view='office';saveSession();setPresence({p:S.me,open:false})}
 else if(a==='logout'){S.me=null;S.cid=null;S.panel=null;S.open={m:false,a:false,d:false};try{sessionStorage.removeItem('us_me')}catch(x){}setPresence({p:null,open:false})}
 else if(a==='go'){S.view=t.dataset.v;S.panel=null;W.cur=null;W.sup=null}
 else if(a==='walk')walkTo(k);
 else if(a==='openq')S.panel='queue';
 else if(a==='toggle'){S.open[S.me]=!S.open[S.me];setPresence({p:S.me,open:S.open[S.me]});if(S.open[S.me]&&!S.tw[S.me].length)S.tw[S.me].push({f:S.me,t:P[S.me].g});toast(S.open[S.me]?'المكتب اتفتح – '+P[S.me].n+' ظهر':'المكتب اتقفل')}
 else if(a==='send')return send(t.dataset.room);
 else if(a==='ok')approve(q);
 else if(a==='no')put('queue',i,{...q,st:'no'});
 else if(a==='edit')S.edit=i;
 else if(a==='save'){put('queue',i,{...q,text:$('#ed'+i).value});S.edit=null}
 else if(a==='cp'){try{await navigator.clipboard.writeText(q.text);toast('اتنسخ')}catch(x){toast('انسخ يدويا')}return}
 else if(a==='dlq'){const qq=D.quotes[i]||q;const html=`<!DOCTYPE html><html dir='rtl'><head><meta charset='utf-8'><title>عرض سعر</title></head><body style='font-family:Tahoma,sans-serif;max-width:680px;margin:40px auto'><h1 style='color:#6d28d9'>Unlimited Studio</h1><pre style='white-space:pre-wrap;font:inherit;font-size:17px;line-height:1.9'>${esc(qq.text)}</pre></body></html>`;await downloadHtml('quote.html',html);return}
 else if(a==='av')S.modal=k;
 else if(a==='pwm')S.modal='pw';
 else if(a==='pwsave'){const op=$('#op').value,np=$('#np').value;if(await H(S.me+op)!==(D.auth[S.me]||{}).h)return toast('الباسورد الحالي غلط');if(np.length<4)return toast('4 حروف على الأقل');put('auth',S.me,{h:await H(S.me+np)});S.modal=null;toast('اتغير الباسورد')}
 else if(a==='closem'){S.modal=null;put('meet','av',JSON.parse(JSON.stringify(AV)))}
 else if(a==='pe'){AV[S.modal]={...AV[S.modal],e:t.dataset.e,img:null}}
 else if(a==='pc'){AV[S.modal].c=+i}
 else if(a==='copy'){const x=$('#sp-'+k);x.select();try{await navigator.clipboard.writeText(x.value)}catch(z){}toast('اتنسخ')}
 else if(a==='mstart'){Object.keys(D.mchat).forEach(id=>rm('mchat',id));put('meet','state',{...M(),on:true,in:[S.me],inv:[],ts:Date.now()});put('mchat',uid(),{f:'sys',t:'الاجتماع بدأ',ts:Date.now()})}
 else if(a==='minv'){const m=M();if(!m.inv.includes(k))put('meet','state',{...m,inv:[...m.inv,k]});put('mchat',uid(),{f:'sys',t:'اتبعتت دعوة لـ '+NAMES[k],ts:Date.now()})}
 else if(a==='mjoin'){const m=M();if(!m.in.includes(S.me))put('meet','state',{...m,in:[...m.in,S.me]});put('mchat',uid(),{f:'sys',t:NAMES[S.me]+' دخل الاجتماع',ts:Date.now()})}
 else if(a==='mend')endMeet();
 else if(a==='show'){const sel=$('#psel');put('meet','screen',{...SCRN(),on:true,pid:sel?sel.value:SCRN().pid})}
 else if(a==='stop'){put('meet','screen',{on:false,pid:'',zoom:1,ptr:null});S.pt=false}
 else if(a==='ptog')S.pt=!S.pt;
 else if(a==='big')S.big=true;else if(a==='bigoff')S.big=false;
 else if(a==='selc'){S.sel=i;if(t.dataset.go)S.view=t.dataset.go}
 else if(a==='ai'){const c=S.sel&&D.clients[S.sel]?S.sel:Object.keys(D.clients)[0];const last=Object.values(D.msgs).filter(m=>m.cid===c&&m.from==='c').sort((x,y)=>y.ts-x.ts)[0];if(!last)return toast('مفيش رسالة من العميل للرد عليها');S.busyAI=true;render();const d=await aiDraft(S.me,last.text,c);S.busyAI=false;S.draftAI[c]=d.text}
 else if(a==='reply'){const c=S.sel&&D.clients[S.sel]?S.sel:Object.keys(D.clients)[0];const tx=($('#rp')||{}).value.trim();if(!c||!tx)return;S.draftAI[c]='';if(S.me==='m'){sendMsg(c,'m',tx);toast('اتبعت')}else{addQ(S.me,{title:'رد على عميل',text:tx},c);toast('اتبعت للموافقة')}}
 else if(a==='psave'){const o={id:S.pe||uid(),name:$('#pn').value.trim(),cid:$('#pc').value,st:$('#ps').value,url:$('#pu').value.trim(),html:$('#ph').value,img:S.pimg||(D.projects[S.pe]||{}).img||'',ts:Date.now()};if(!o.name)return toast('اكتب اسم المشروع');if(JSON.stringify(o).length>240000)return toast('المشروع كبير (أقصى حجم حوالي 240KB). صغّر الكود أو الصورة');put('projects',o.id,o);S.pe=null;S.pimg=null;toast('اتحفظ المشروع')}
 else if(a==='pedit'){S.pe=i;S.pimg=null}else if(a==='pcancel'){S.pe=null;S.pimg=null}
 else if(a==='pdel'){rm('projects',i);if(SCRN().pid===i)put('meet','screen',{on:false,pid:'',zoom:1,ptr:null})}
 else if(a==='pshow'){put('meet','screen',{...SCRN(),on:true,pid:i});S.view='office';S.panel='meet';teleport('meet')}
 else if(a==='csave'){const n=$('#cn').value.trim();if(!n)return toast('اكتب اسم العميل');const old=D.clients[S.ce]||{};const id=S.ce||uid();put('clients',id,{id,name:n,phone:$('#cph').value.trim(),note:$('#cno').value.trim(),code:old.code||String(Math.floor(1000+Math.random()*9000))});S.ce=null;toast('اتحفظ العميل')}
 else if(a==='cedit')S.ce=i;else if(a==='ccancel')S.ce=null;else if(a==='cdel')rm('clients',i);
 else if(a==='rvadd'){const name=($('#rvn')||{}).value.trim(),text=($('#rvt')||{}).value.trim(),project=($('#rvp')||{}).value||'',rating=+((($('#rvr')||{}).value)||5);if(!name||!text)return toast('اكتب اسم العميل ورأيه');const id=uid();put('reviews',id,{id,name,project,rating,text,pub:S.me==='m',ts:Date.now()});toast(S.me==='m'?'اتضاف الرأي واتنشر':'اتضاف الرأي وفي انتظار اعتماد يوسف مهني')}
 else if(a==='rvpub'){if(S.me!=='m')return toast('متاح ليوسف مهني فقط');const r=D.reviews[i];if(r){put('reviews',i,{...r,pub:!r.pub});toast(!r.pub?'اتنشر للعملاء':'اتشال من صفحة العملاء')}}
 else if(a==='rvdel'){if(S.me!=='m')return toast('متاح ليوسف مهني فقط');rm('reviews',i);toast('اتحذف الرأي')}
 else if(a==='demoC')demoC();else if(a==='demoD')demoD();
 render()});
document.addEventListener('keydown',e=>{if(e.key==='Enter'&&e.target.dataset&&e.target.dataset.room)send(e.target.dataset.room)});
document.addEventListener('input',e=>{if(e.target.id==='zoom'){D.meet.screen={...SCRN(),zoom:+e.target.value};fixScreen(SN);fixScreen(SB);if(SCR3)rd(SCR3)}});
document.addEventListener('change',e=>{const id=e.target.id;
 if(id==='zoom')put('meet','screen',D.meet.screen);
 if(id==='board')put('meet','state',{...M(),board:e.target.value});
 if(id==='mlink')put('meet','state',{...M(),link:e.target.value.trim()});
 if(id==='twc')S.twc=e.target.value;
 if(id==='psel')put('meet','screen',{...SCRN(),on:true,pid:e.target.value});
 if(id==='pimg'&&e.target.files[0])resize(e.target.files[0],900,d=>{S.pimg=d;toast('الصورة جاهزة – دوس حفظ المشروع')});
 if(id==='upl'&&e.target.files[0])resize(e.target.files[0],128,d=>{AV[S.modal].img=d;render()})});
document.addEventListener('pointerdown',e=>{const b=e.target.closest('.pad button');if(b)W.keys[b.dataset.c]=1});
document.addEventListener('pointerup',()=>{['KeyW','KeyA','KeyS','KeyD'].forEach(c=>{if(W.keys[c]&&!W.kb)W.keys[c]=0})});
function endMeet(){const m=M();if(!m.on)return;const L=Object.values(D.mchat).filter(x=>x.f!=='sys').sort((a,b)=>a.ts-b.ts);
 const g=p=>L.filter(x=>x.t.startsWith(p)).map(x=>'• '+x.t.replace(p,'').trim()+' ('+NAMES[x.f]+')').join('\n')||'—';
 const talk=L.filter(x=>!/^(قرار|مهمة|ميعاد):/.test(x.t)).map(x=>'• '+NAMES[x.f]+': '+x.t).join('\n')||'—';
 const text=`ملخص الاجتماع\nالحضور: ${m.in.map(k=>NAMES[k]).join('، ')}\n\nاتكلمنا في:\n${talk}\n\nالقرارات:\n${g('قرار:')}\n\nمين يعمل ايه:\n${g('مهمة:')}\n\nالمواعيد:\n${g('ميعاد:')}${m.board?'\n\nالسبورة:\n'+m.board:''}`;
 const id=addQ('m',{title:'ملخص الاجتماع (للمراجعة قبل الإرسال)',text,type:'summary'});
 put('meet','state',{...m,on:false,in:[],inv:[]});put('meet','screen',{on:false,pid:'',zoom:1,ptr:null});put('mchat',uid(),{f:'sys',t:'الاجتماع خلص – الملخص استنى موافقة يوسف مهني',ts:Date.now()});toast('الملخص اتجهز للمراجعة')}
function demoC(){let c=Object.values(D.clients).find(x=>x.name==='أحمد');if(!c){const id=uid();c={id,name:'أحمد',phone:'',note:'عايز متجر إلكتروني',code:String(Math.floor(1000+Math.random()*9000))};put('clients',id,c)}
 sendMsg(c.id,'c','أهلا، أنا أحمد وعايز متجر إلكتروني.. بكام؟');addQ('m',{title:'رد على أحمد: السعر',text:'أهلا يا أحمد 👋\n'+PRICE},c.id);addQ('m',draftFor('m','جهزي عرض سعر لعميل عايز متجر إلكتروني'),c.id);S.view='queue';toast('اضغط ✅ موافق ابعتي لكل مسودة')}
function demoD(){const t=Date.now();put('meet','state',{on:true,in:['m','a','d'],inv:['a','d'],board:'متجر أحمد – صفحة العروض',link:'',ts:t});put('meet','screen',{on:true,pid:'',zoom:1.6,ptr:{x:30,y:55}});
 [['m','بص هنا، عدلنا زرار الشراء في متجر أحمد'],['a','العميل عايز صفحة عروض'],['d','قرار: نضيف صفحة عروض للمتجر'],['m','مهمة: محمد يعدل الصفحة الرئيسية'],['a','ميعاد: التسليم الخميس']].forEach((x,i)=>put('mchat','demo'+i,{f:x[0],t:x[1],ts:t+i}));S.view='office';S.panel='meet';teleport('meet');toast('اضغط انهي الاجتماع لتشوف الملخص')}
/* ---------- 3D ---------- */
const W={x:0,z:2,yaw:0,dist:15,cur:null,sup:null,tgt:null,keys:{},kb:false};
const Z=[{k:'m',x:-12,z:-7,w:10,d:8,c:0x8b5cf6},{k:'a',x:0,z:-7,w:10,d:8,c:0x3b82f6},{k:'d',x:12,z:-7,w:10,d:8,c:0x06b6d4},{k:'meet',x:-6,z:8.5,w:15,d:11,c:0xa855f7},{k:'client',x:10,z:8.5,w:11,d:11,c:0x6366f1}];
const SEAT={m:[-3,-3.4],a:[0,-3.8],d:[3,-3.4]};
let R,SC,CAM,PLY,SCR3,BRD;const CH={},MC={},PT={},FT={},LAMP={},IM={},RC={};
const gc=k=>GR[(AV[k]||AV.c).c%GR.length].split(',')[0];const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
function zoneAt(){const z=Z.find(z=>Math.abs(W.x-z.x)<z.w/2-.6&&Math.abs(W.z-z.z)<z.d/2-.6);return z?z.k:null}
function walkTo(k){const z=Z.find(z=>z.k===k);W.tgt={x:z.x,z:z.z+(z.z<0?2:-2)}}
function teleport(k){const z=Z.find(z=>z.k===k);W.x=z.x;W.z=z.z+(z.z<0?2.5:-2.5);W.tgt=null;W.cur=k}
function hit(x,z){return Z.some(r=>{const bz=r.z+(r.z<0?-1:1)*r.d/2;return(Math.abs(z-bz)<.3&&Math.abs(x-r.x)<r.w/2+.3)||(Math.abs(z-r.z)<r.d/2&&Math.abs(Math.abs(x-r.x)-r.w/2)<.3)})}
function mk(w,h,fn){const c=document.createElement('canvas');c.width=w;c.height=h;const t=new THREE.CanvasTexture(c);return{c,x:c.getContext('2d'),t,fn,w,h}}
function rd(o){o.x.clearRect(0,0,o.w,o.h);o.fn(o.x,o.w,o.h);o.t.needsUpdate=true}
function txt(x,s,px,py,sz,col){x.font=`700 ${sz}px Cairo,Tahoma,sans-serif`;x.direction='rtl';x.textAlign='center';x.textBaseline='middle';x.fillStyle=col||'#fff';x.fillText(s,px,py)}
function mkChar(k,sc){const g=new THREE.Group();const body=new THREE.Mesh(new THREE.CylinderGeometry(.34,.44,1.1,20),new THREE.MeshStandardMaterial({color:gc(k),roughness:.5}));body.position.y=.65;g.add(body);const head=new THREE.Mesh(new THREE.SphereGeometry(.4,24,20),new THREE.MeshStandardMaterial({color:0xf1d3b8}));head.position.y=1.55;g.add(head);const face=new THREE.Mesh(new THREE.CircleGeometry(.33,28),new THREE.MeshBasicMaterial({map:FT[k].t,transparent:true}));face.position.set(0,1.55,.385);g.add(face);g.userData={body,face};g.scale.setScalar(sc||1);SC.add(g);return g}
function label(o,sx,sy,x,y,z,par){const s=new THREE.Sprite(new THREE.SpriteMaterial({map:o.t,transparent:true,depthTest:false}));s.scale.set(sx,sy,1);s.position.set(x,y,z);(par||SC).add(s);return s}
function nameTag(s){const o=mk(256,64,(x,w,h)=>{x.fillStyle='rgba(13,11,26,.85)';x.fillRect(0,0,w,h);txt(x,s,w/2,32,30)});rd(o);return o}
function initWorld(){
 SC=new THREE.Scene();SC.background=new THREE.Color(0x0d0b1a);SC.fog=new THREE.Fog(0x0d0b1a,32,80);
 R=new THREE.WebGLRenderer({antialias:true});R.setPixelRatio(Math.min(devicePixelRatio,2));R.domElement.style.cssText='width:100%;height:100%;display:block;touch-action:none';
 CAM=new THREE.PerspectiveCamera(55,1,.1,150);
 SC.add(new THREE.AmbientLight(0x9a8cff,.75));const dl=new THREE.DirectionalLight(0xffffff,.8);dl.position.set(8,20,12);SC.add(dl);
 const B=(w,h,d,c,x,y,z,o)=>{const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),new THREE.MeshStandardMaterial(Object.assign({color:c,roughness:.6},o||{})));m.position.set(x,y,z);SC.add(m);return m};
 const plant=(x,z)=>{B(.5,.5,.5,0x3b2a7a,x,.25,z);const s=new THREE.Mesh(new THREE.SphereGeometry(.5,12,10),new THREE.MeshStandardMaterial({color:0x16a34a}));s.position.set(x,.95,z);SC.add(s)};
 B(46,.2,46,0x15122a,0,-.1,0);const gr=new THREE.GridHelper(46,46,0x3b2f80,0x221d48);gr.position.y=.02;SC.add(gr);
 const lg=mk(512,128,(x,w,h)=>{txt(x,'UNLIMITED STUDIO',w/2,64,60,'#8b5cf6')});rd(lg);const lm=new THREE.Mesh(new THREE.PlaneGeometry(12,3),new THREE.MeshBasicMaterial({map:lg.t,transparent:true}));lm.rotation.x=-Math.PI/2;lm.position.set(0,.05,0);SC.add(lm);
 ['m','a','d','c'].forEach(k=>{FT[k]=mk(128,128,x=>{const a=AV[k];const g=x.createLinearGradient(0,0,128,128);const cs=GR[a.c%GR.length].split(',');g.addColorStop(0,cs[0]);g.addColorStop(1,cs[1]);x.fillStyle=g;x.beginPath();x.arc(64,64,64,0,7);x.fill();if(a.img){const im=IM[a.img]||(IM[a.img]=Object.assign(new Image(),{src:a.img,onload:()=>rd(FT[k])}));if(im.complete&&im.naturalWidth){x.save();x.beginPath();x.arc(64,64,64,0,7);x.clip();x.drawImage(im,0,0,128,128);x.restore()}}else{x.font='76px sans-serif';x.textAlign='center';x.textBaseline='middle';x.fillText(a.e,64,70)}})});
 SCR3=mk(640,360,(x,w,h)=>{const s=SCRN(),p=D.projects[s.pid];x.fillStyle=s.on?'#fff':'#0a0818';x.fillRect(0,0,w,h);if(!s.on){txt(x,'مفيش عرض شغال دلوقتي',w/2,h/2,34,'#9a95c4');return}
  const px=s.ptr?s.ptr.x/100*w:w/2,py=s.ptr?s.ptr.y/100*h:h/2;x.save();x.translate(px,py);x.scale(s.zoom||1,s.zoom||1);x.translate(-px,-py);
  if(p&&p.img){const im=IM[p.img]||(IM[p.img]=Object.assign(new Image(),{src:p.img,onload:()=>rd(SCR3)}));if(im.complete&&im.naturalWidth)x.drawImage(im,0,0,w,h)}
  else{txt(x,p?p.name:'متجر أحمد (نموذج)',w/2,60,46,'#4c1d95');if(p&&p.html)txt(x,'موقع حي – كبّر الشاشة من اللوحة',w/2,120,24,'#333');else{['#c4b5fd','#93c5fd','#a5b4fc'].forEach((c,i)=>{x.fillStyle=c;x.fillRect(50+i*190,150,170,110)})}}
  x.restore();if(s.ptr){x.strokeStyle='#ef4444';x.lineWidth=5;x.beginPath();x.arc(px,py,18,0,7);x.stroke()}});
 BRD=mk(512,256,(x,w,h)=>{x.fillStyle='#f4f0e6';x.fillRect(0,0,w,h);txt(x,'السبورة',w/2,28,26,'#7c3aed');String(M().board||'').split('\n').slice(0,6).forEach((l,i)=>txt(x,l.slice(0,40),w/2,75+i*30,24,'#222'))});
 Z.forEach(z=>{const k=z.k,person=['m','a','d'].includes(k),sd=z.z<0?-1:1,bz=z.z+sd*z.d/2;
  B(z.w,.05,z.d,0x1b1740,z.x,.03,z.z,{emissive:z.c,emissiveIntensity:.14});
  const wo={transparent:true,opacity:.5,emissive:z.c,emissiveIntensity:.3};B(z.w,3.2,.2,z.c,z.x,1.6,bz,wo);B(.2,3.2,z.d,z.c,z.x-z.w/2,1.6,z.z,wo);B(.2,3.2,z.d,z.c,z.x+z.w/2,1.6,z.z,wo);
  const pl=new THREE.PointLight(z.c,1,18);pl.position.set(z.x,4.5,z.z);SC.add(pl);plant(z.x-z.w/2+.9,bz-sd*.9);plant(z.x+z.w/2-.9,bz-sd*.9);
  PT[k]=mk(512,128,(x,w,h)=>{x.fillStyle='rgba(13,11,26,.88)';x.fillRect(6,6,w-12,h-12);x.strokeStyle='#8b5cf6';x.lineWidth=5;x.strokeRect(6,6,w-12,h-12);txt(x,ZN[k],w/2,person?48:64,40);if(person)txt(x,online(k)?'● Online':'● Offline',w/2,95,30,online(k)?'#4ade80':'#f87171')});label(PT[k],5.2,1.3,z.x,4.4,z.z);
  if(person){const dz=z.z-2.2;B(3.4,1,1.4,0x2a2452,z.x,.5,dz);B(1.7,.95,.08,0x111111,z.x,1.6,dz-.2,{emissive:z.c,emissiveIntensity:.9});B(1,.1,1,0x3b2a7a,z.x,.55,dz-1.2);const lp=new THREE.Mesh(new THREE.SphereGeometry(.14,16,12),new THREE.MeshStandardMaterial({emissiveIntensity:1}));lp.position.set(z.x+1.4,1.15,dz+.3);SC.add(lp);LAMP[k]=lp;const c=mkChar(k);c.position.set(z.x,0,dz-1.2);CH[k]=c}
  if(k==='meet'){const tz=z.z+1;const tb=new THREE.Mesh(new THREE.CylinderGeometry(3.3,3.3,.2,40),new THREE.MeshStandardMaterial({color:0x3b2a7a,roughness:.4}));tb.scale.x=1.5;tb.position.set(z.x,1,tz);SC.add(tb);B(1,1,1,0x2a2452,z.x,.5,tz);
   Object.keys(SEAT).forEach(m=>{const sx=z.x+SEAT[m][0],sz=tz+SEAT[m][1];B(.9,.5,.9,0x2a2452,sx,.25,sz-.3);const c=mkChar(m);c.position.set(sx,.2,sz);c.rotation.y=Math.atan2(z.x-sx,tz-sz);MC[m]=c});[-3,0,3].forEach(o=>B(.9,.5,.9,0x2a2452,z.x+o,.25,tz+3.6));
   B(5.2,2.8,.1,0x05040d,z.x-4,2.4,bz-.15);B(5.7,3.3,.1,0x05040d,z.x+3.3,2.5,bz-.15);
   const wb=new THREE.Mesh(new THREE.PlaneGeometry(5,2.6),new THREE.MeshBasicMaterial({map:BRD.t}));wb.position.set(z.x-4,2.4,bz-.25);wb.rotation.y=Math.PI;SC.add(wb);
   const sc=new THREE.Mesh(new THREE.PlaneGeometry(5.5,3.1),new THREE.MeshBasicMaterial({map:SCR3.t}));sc.position.set(z.x+3.3,2.5,bz-.25);sc.rotation.y=Math.PI;SC.add(sc)}
  if(k==='client'){B(5.7,3.3,.1,0x05040d,z.x,2.5,bz-.15);const sc=new THREE.Mesh(new THREE.PlaneGeometry(5.5,3.1),new THREE.MeshBasicMaterial({map:SCR3.t}));sc.position.set(z.x,2.5,bz-.25);sc.rotation.y=Math.PI;SC.add(sc);B(5,.03,3,0x2a2452,z.x,.06,z.z);B(3.6,.6,1,0x2a2452,z.x,.3,z.z-1.8)}});
 PLY=mkChar('c',1.1);PT.me=mk(256,80,(x,w,h)=>{x.fillStyle='rgba(34,197,94,.9)';x.fillRect(0,0,w,h);txt(x,'أنت: '+(S.me==='c'&&D.clients[S.cid]?D.clients[S.cid].name:NAMES[S.me]||''),w/2,40,30,'#04210f')});label(PT.me,2.6,.8,0,2.7,0,PLY);
 const el=R.domElement;let dn=null;
 el.addEventListener('pointerdown',e=>{dn={sx:e.clientX,sy:e.clientY,x:e.clientX,mv:false};el.setPointerCapture(e.pointerId)});
 el.addEventListener('pointermove',e=>{if(!dn)return;if(Math.hypot(e.clientX-dn.sx,e.clientY-dn.sy)>6)dn.mv=true;if(dn.mv){W.yaw-=(e.clientX-dn.x)*.006;dn.x=e.clientX}});
 el.addEventListener('pointerup',e=>{if(dn&&!dn.mv){const r=el.getBoundingClientRect();const ray=new THREE.Raycaster();ray.setFromCamera(new THREE.Vector2((e.clientX-r.left)/r.width*2-1,-((e.clientY-r.top)/r.height)*2+1),CAM);const p=new THREE.Vector3();if(ray.ray.intersectPlane(new THREE.Plane(new THREE.Vector3(0,1,0),0),p))W.tgt={x:p.x,z:p.z}}dn=null});
 el.addEventListener('wheel',e=>{e.preventDefault();W.dist=clamp(W.dist+e.deltaY*.01,7,26)},{passive:false});
 window.addEventListener('keydown',e=>{if(/INPUT|TEXTAREA|SELECT/.test(e.target.tagName))return;W.kb=true;W.keys[e.code]=1;if(e.code.startsWith('Arrow'))e.preventDefault()});
 window.addEventListener('keyup',e=>{W.keys[e.code]=0;W.kb=false});window.addEventListener('blur',()=>{W.keys={}});
 if(document.fonts)document.fonts.ready.then(()=>{if(R)refresh3d()});
 let last=0,lw=0,lh=0,lp=0;const V=new THREE.Vector3();
 function tick(t){requestAnimationFrame(tick);if(!R.domElement.isConnected||!S.me)return;const dt=Math.min((t-last)/1000,.05);last=t;
  const pr=R.domElement.parentNode,w=pr.clientWidth,h=pr.clientHeight;if(w&&h&&(w!==lw||h!==lh)){lw=w;lh=h;R.setSize(w,h,false);CAM.aspect=w/h;CAM.updateProjectionMatrix()}
  const K=W.keys,fx=(K.KeyW||K.ArrowUp?1:0)-(K.KeyS||K.ArrowDown?1:0),rx=(K.KeyD||K.ArrowRight?1:0)-(K.KeyA||K.ArrowLeft?1:0);let vx=0,vz=0;
  if(fx||rx){W.tgt=null;vx=-Math.sin(W.yaw)*fx+Math.cos(W.yaw)*rx;vz=-Math.cos(W.yaw)*fx-Math.sin(W.yaw)*rx}else if(W.tgt){const dx=W.tgt.x-W.x,dz=W.tgt.z-W.z,d=Math.hypot(dx,dz);if(d<.15)W.tgt=null;else{vx=dx/d;vz=dz/d}}
  const l=Math.hypot(vx,vz);if(l){vx/=l;vz/=l;const nx=clamp(W.x+vx*6*dt,-21,21),nz=clamp(W.z+vz*6*dt,-12.5,13.5);if(!hit(nx,W.z))W.x=nx;else if(W.tgt)W.tgt=null;if(!hit(W.x,nz))W.z=nz;PLY.rotation.y=Math.atan2(vx,vz)}
  PLY.position.set(W.x,l?Math.abs(Math.sin(t/110))*.12:0,W.z);
  if(ROOM&&t-lp>120&&(l||lp===0)){lp=t;setPresence({x:+W.x.toFixed(2),z:+W.z.toFixed(2),ry:+PLY.rotation.y.toFixed(2)})}
  V.set(W.x+Math.sin(W.yaw)*W.dist*.6,W.dist*.65,W.z+Math.cos(W.yaw)*W.dist*.6);CAM.position.lerp(V,.12);CAM.lookAt(W.x,1.2,W.z);
  ['m','a','d'].forEach((k,i)=>{CH[k].position.y=Math.sin(t/600+i)*.03});
  Object.keys(PM).forEach(id=>{const p=PM[id],q=p.presence||{};if(q.x==null||!q.p)return;let r=RC[id];if(!r||r.k!==q.p){if(r)SC.remove(r.g);const g=mkChar(q.p,1.1);const nt=nameTag(NAMES[q.p]);label(nt,2.2,.55,0,2.7,0,g);r=RC[id]={g,k:q.p};g.position.set(q.x,0,q.z)}r.g.position.x+=(q.x-r.g.position.x)*.2;r.g.position.z+=(q.z-r.g.position.z)*.2;r.g.rotation.y=q.ry||0});
  Object.keys(RC).forEach(id=>{if(!PM[id]){SC.remove(RC[id].g);delete RC[id]}});
  const zk=zoneAt();if(zk!==W.cur){W.cur=zk;if(zk===null){if(S.panel&&S.panel!=='queue')S.panel=null;W.sup=null;if(S.view==='office')render()}else if(zk!==W.sup&&S.view==='office'){S.panel=zk;render()}}
  R.render(SC,CAM)}
 requestAnimationFrame(tick)}
function refresh3d(){if(!R)return;Object.values(FT).forEach(rd);Object.values(PT).forEach(rd);rd(SCR3);rd(BRD);const m=M();
 ['m','a','d'].forEach(k=>{const o=online(k);CH[k].userData.body.material.color.set(gc(k));CH[k].traverse(x=>{if(x.material){x.material.transparent=true;x.material.opacity=o?1:.35}});LAMP[k].material.color.set(o?0x22c55e:0xef4444);LAMP[k].material.emissive.set(o?0x22c55e:0xef4444);MC[k].userData.body.material.color.set(gc(k));MC[k].visible=!!m.on&&m.in.includes(k)});
 const pk=S.me==='c'?'c':S.me;PLY.userData.body.material.color.set(gc(pk));PLY.userData.face.material.map=FT[pk].t;PLY.userData.face.material.needsUpdate=true}
function attach3d(){const h=$('#w3');if(!h)return;if(!window.THREE){h.innerHTML='<div style="padding:30px" class="mu">تعذر تحميل محرك 3D. تأكد من الإنترنت وحدّث الصفحة.</div>';return}
 try{if(!R)initWorld();h.appendChild(R.domElement);refresh3d()}catch(e){h.innerHTML='<div style="padding:30px" class="mu">المتصفح مش داعم WebGL: '+esc(e.message)+'</div>'}}
/* ---------- init ---------- */
async function init(){
 try{if(typeof claude!=='undefined'&&claude.use){DB=await claude.use('db')}}catch(e){}
 try{if(typeof claude!=='undefined'&&claude.use){ROOM=await claude.use('room')}}catch(e){}
 try{if(typeof claude!=='undefined'&&claude.use){SAMPLE=await claude.use('sample')}}catch(e){}
 try{if(typeof claude!=='undefined'&&claude.use){DL=await claude.use('downloads')}}catch(e){}
 if(DB){COLS.forEach(c=>{try{DB.collection(c).onSnapshot(s=>{const o={};s.docs.forEach(d=>o[d.id]=d.data());D[c]=o;if(c==='meet'&&o.av)Object.keys(o.av).forEach(k=>AV[k]=o.av[k]);saveLocal();sched()},()=>{})}catch(e){}})}
 if(ROOM){try{ROOM.onPeers(c=>{let ch=false;[...c.joined,...c.updated].forEach(p=>{if(p.isMe)return;const o=PM[p.peer];if(!o||(o.presence||{}).p!==(p.presence||{}).p||(o.presence||{}).open!==(p.presence||{}).open)ch=true;PM[p.peer]=p});c.left.forEach(p=>{delete PM[p.peer];ch=true});if(ch)sched()});if(S.me)setPresence({p:S.me,open:false})}catch(e){}}
 render()}
render();init();
</script>
</body>
</html>
