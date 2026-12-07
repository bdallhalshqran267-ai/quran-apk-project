<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>القرآن الكريم</title>
<link href="https://fonts.googleapis.com/css2?family=Amiri+Quran&family=Tajawal:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#f3f7f5;--card:#fff;--ink:#12302b;--main:#0f5c50;--gold:#a67c1f;--line:#d5e3de}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#0d1f1c;--card:#142b27;--ink:#e8f1ee;--main:#5cc2ae;--gold:#d9b45a;--line:#27463f}}
body{margin:0;background:var(--bg);color:var(--ink);font-family:Tajawal,sans-serif;padding-bottom:150px}
main{max-width:700px;margin:auto;padding:12px}
h1{text-align:center;color:var(--main)}
nav{position:sticky;top:0;background:var(--bg);display:flex;gap:4px;padding:8px;justify-content:center;flex-wrap:wrap}
button,input,select,textarea{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:8px;padding:8px 12px}
button{cursor:pointer}button.on{border-color:var(--gold);color:var(--gold)}
input,textarea{width:100%;box-sizing:border-box}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:12px;border-bottom:1px solid var(--line)}
.aya{font-family:'Amiri Quran',serif;font-size:1.7rem;line-height:2.4;padding:8px;border-bottom:1px solid var(--line)}
.aya.on{background:var(--card);border-right:4px solid var(--gold)}
#bar{position:fixed;bottom:0;left:0;right:0;background:var(--card);border-top:1px solid var(--line);padding:8px;text-align:center}
audio{width:100%;max-width:600px}
</style>
</head>
<body>
<h1>القرآن الكريم</h1>
<nav id="nav"></nav>
<main id="view"></main>
<div id="bar">
<select id="reciter" aria-label="القارئ">
<option value="Abdul_Basit_Murattal_192kbps">عبد الباسط عبد الصمد</option>
<option value="Yasser_Ad-Dussary_128kbps">ياسر الدوسري</option>
<option value="Minshawy_Murattal_128kbps">محمد صديق المنشاوي</option>
</select>
<audio id="au" controls></audio>
</div>
<script>
const $=s=>document.querySelector(s), view=$('#view'), au=$('#au');
const store={get(k,d){try{return JSON.parse(localStorage.getItem(k))??d}catch{return d}},set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch{}}};
const el=(tag,text,cls)=>{const e=document.createElement(tag);if(text)e.textContent=text;if(cls)e.className=cls;return e};
const btn=(t,f)=>{const b=el('button',t);b.onclick=f;return b};
const getJSON=async u=>{const r=await fetch(u);if(!r.ok)throw 0;return (await r.json()).data};
const fail=()=>view.append(el('p','تعذر التحميل. تأكد من الاتصال بالإنترنت ثم حاول مرة أخرى.'));
let surahs=[],cur=null,idx=0,page=0,blobUrl='';
const dbp=new Promise((ok,no)=>{const r=indexedDB.open('quran',1);r.onupgradeneeded=()=>r.result.createObjectStore('c');r.onsuccess=()=>ok(r.result);r.onerror=no});
const db=async(mode,fn)=>{const d=await dbp;return new Promise((ok,no)=>{const t=d.transaction('c',mode),r=fn(t.objectStore('c'));t.oncomplete=()=>ok(r.result);t.onerror=t.onabort=no})};
const load=k=>db('readonly',o=>o.get(k)).catch(()=>null), save=(k,v)=>db('readwrite',o=>o.put(v,k));
const API='https://api.alquran.cloud/v1/';
const textURL=n=>API+`surah/${n}/quran-uthmani`;
const cached=async u=>{let v=await load(u);if(!v){v=await getJSON(u);save(u,v).catch(()=>{})}return v};
const audioURL=(r,s,a)=>`https://everyayah.com/data/${r}/${String(s).padStart(3,'0')}${String(a).padStart(3,'0')}.mp3`;
async function saveText(b){
 b.textContent='جارٍ التنزيل…';
 try{await cached(API+'surah');const q=await getJSON(API+'quran/quran-uthmani');
  for(const x of q.surahs)await save(textURL(x.number),{...x,numberOfAyahs:x.ayahs.length});
  b.textContent='تم حفظ المصحف كاملًا'}catch{b.textContent='فشل التنزيل، اضغط للمحاولة مجددًا'}
}
async function saveAudio(b){
 const s=cur,r=$('#reciter').value;
 try{for(let a=1;a<=s.ayahs.length;a++){
   const u=audioURL(r,s.number,a);b.textContent=`تنزيل ${a} من ${s.ayahs.length}`;
   if(!await load(u)){const f=await fetch(u);if(!f.ok)throw 0;await save(u,await f.blob())}}
  b.textContent='تم حفظ صوت السورة'}catch{b.textContent='تعذر حفظ الصوت، اضغط للمحاولة مجددًا'}
}
function share(text){
 if(navigator.share) navigator.share({text}).catch(()=>{});
 else window.open('https://wa.me/?text='+encodeURIComponent(text));
}
async function index(){
 const p=++page;view.replaceChildren(el('p','جارٍ التحميل…'));
 try{surahs=surahs.length?surahs:await cached(API+'surah')}catch{if(p===page)fail();return}
 if(p!==page)return;
 const q=el('input');q.placeholder='ابحث باسم السورة أو رقمها';
 const list=el('div');
 const plain=s=>s.normalize('NFD').replace(/[\u064B-\u065F\u0670\u06D6-\u06ED\u0653-\u0655]/g,'').replace(/ٱ/g,'ا');
 const draw=()=>{list.replaceChildren();surahs.filter(s=>plain(s.name).includes(plain(q.value))||String(s.number)===q.value).forEach(s=>{
  const r=el('div','','row');r.append(el('span',s.number+'. '+s.name),el('small',s.numberOfAyahs+' آية'));r.onclick=()=>open_(s.number);list.append(r)})};
 q.oninput=draw;view.replaceChildren(btn('تنزيل المصحف للقراءة بدون نت',e=>saveText(e.target)),q,list);
 const last=store.get('last');if(last)view.prepend(btn('متابعة القراءة',()=>open_(last.s,last.a)));
 draw();
}
async function open_(n,start=0){
 const p=++page;view.replaceChildren(el('p','جارٍ التحميل…'));
 let s;try{s=await cached(textURL(n))}catch{if(p===page)fail();return}
 if(p!==page)return;
 cur=s;view.replaceChildren(el('h2',s.name),btn('تنزيل صوت السورة للقارئ المختار',e=>saveAudio(e.target)));
 s.ayahs.forEach((a,i)=>{
  const d=el('div',a.text+' ﴿'+a.numberInSurah.toLocaleString('ar-EG')+'﴾','aya');d.id='a'+i;
  const tools=el('div');tools.style.font='0.9rem Tajawal';
  tools.append(btn('استماع',()=>play(i)),btn('مشاركة',()=>share(a.text+'\n['+s.name+' '+a.numberInSurah+']')));
  d.append(tools);view.append(d)});
 idx=start;scrollTo(0,0);if(start)$('#a'+start)?.scrollIntoView();
}
async function play(i){
 idx=i;const s=cur,u=audioURL($('#reciter').value,s.number,i+1);
 const f=await load(u);if(s!==cur||i!==idx)return;
 URL.revokeObjectURL(blobUrl);blobUrl=f?URL.createObjectURL(f):'';
 au.src=blobUrl||u;au.play().catch(()=>{});
 document.querySelectorAll('.aya').forEach((e,j)=>e.classList.toggle('on',j===i));
 $('#a'+i)?.scrollIntoView({block:'center'});store.set('last',{s:cur.number,a:i});
}
au.onended=()=>{if(cur&&idx+1<cur.ayahs.length)play(idx+1)};
$('#reciter').onchange=()=>{if(au.src&&cur)play(idx)};
const azkar=['أستغفر الله العظيم وأتوب إليه','سبحان الله وبحمده','لا إله إلا الله','اللهم صل وسلم على نبينا محمد'];
const duas=['رَبَّنَا آتِنَا فِي الدُّنْيَا حَسَنَةً وَفِي الْآخِرَةِ حَسَنَةً وَقِنَا عَذَابَ النَّارِ','رَبِّ اشْرَحْ لِي صَدْرِي وَيَسِّرْ لِي أَمْرِي','رَبِّ زِدْنِي عِلْمًا','اللهم إنك عفو تحب العفو فاعف عني','اللهم أنت ربي لا إله إلا أنت، خلقتني وأنا عبدك، وأنا على عهدك ووعدك ما استطعت، أعوذ بك من شر ما صنعت، أبوء لك بنعمتك علي، وأبوء بذنبي فاغفر لي، فإنه لا يغفر الذنوب إلا أنت'];
function dhikr(){
 view.replaceChildren(el('h2','الاستغفار والأذكار'));
 azkar.forEach((z,i)=>{let c=store.get('z'+i,0);const r=el('div','','row');
  const b=btn(c,()=>{b.textContent=++c;store.set('z'+i,c)});
  r.append(el('span',z),b,btn('تصفير',()=>{c=0;b.textContent=0;store.set('z'+i,0)}));view.append(r)});
 view.append(el('h2','أدعية'));
 duas.forEach(d=>{const r=el('div','','row');r.append(el('span',d),btn('مشاركة',()=>share(d)));view.append(r)});
}
function notes(){
 const t=el('textarea');t.rows=10;t.placeholder='اكتب ملاحظاتك هنا';t.value=store.get('notes','');t.oninput=()=>store.set('notes',t.value);
 view.replaceChildren(el('h2','ملاحظاتي'),t,btn('مشاركة',()=>t.value&&share(t.value)));
}
let times=store.get('times'),fired='';
const names={Fajr:'الفجر',Dhuhr:'الظهر',Asr:'العصر',Maghrib:'المغرب',Isha:'العشاء'};
const today=()=>new Date().toLocaleDateString('en-GB').replace(/\//g,'-');
async function loadTimes(pos){
 const n=new Date();
 const month=await getJSON(`https://api.aladhan.com/v1/calendar/${n.getFullYear()}/${n.getMonth()+1}?latitude=${pos.lat}&longitude=${pos.lon}`);
 times={d:today(),pos,month,t:month[n.getDate()-1].timings};store.set('times',times);
 schedule().catch(()=>{});
}
const LN=window.Capacitor?.Plugins?.LocalNotifications;
async function schedule(){
 if(!LN||!times?.month)return;
 if((await LN.requestPermissions()).display!=='granted')return;
 const old=await LN.getPending();if(old.notifications.length)await LN.cancel(old);
 const list=[];
 for(const day of times.month){
  const g=day.date.gregorian;
  for(const k in names){
   const [h,m]=day.timings[k].slice(0,5).split(':');
   const at=new Date(+g.year,g.month.number-1,+g.day,+h,+m);
   if(at>new Date())list.push({id:list.length+1,title:'مواقيت الصلاة',body:'حان الآن وقت صلاة '+names[k],schedule:{at,allowWhileIdle:true}});
  }
 }
 if(list.length)await LN.schedule({notifications:list});
}
schedule().catch(()=>{});
function refresh(){
 if(!times||times.d===today())return true;
 const n=new Date(),day=times.month?.[n.getDate()-1];
 if(!day||Number(day.date.gregorian.month.number)!==n.getMonth()+1)return false;
 times.d=today();times.t=day.timings;store.set('times',times);return true;
}
function prayer(){
 ++page;view.replaceChildren(el('h2','مواقيت الصلاة'));
 view.append(btn('تحديد موقعي وتفعيل التنبيه',()=>{
  if(window.Notification)Notification.requestPermission();
  if(!navigator.geolocation)return fail();
  navigator.geolocation.getCurrentPosition(async p=>{try{await loadTimes({lat:p.coords.latitude,lon:p.coords.longitude});prayer()}catch{fail()}},()=>view.append(el('p','اسمح للمتصفح بالوصول إلى الموقع ثم حاول مرة أخرى.')));
 }));
 if(times&&refresh())for(const k in names){const r=el('div','','row');r.append(el('span',names[k]),el('b',times.t[k].slice(0,5)));view.append(r)}
 view.append(el('p','تُجدول التنبيهات حتى نهاية الشهر، فافتح التطبيق مع النت أول كل شهر. تحقق من المواقيت مع مسجد منطقتك.'));
}
setInterval(async()=>{
 if(!times)return;
 if(!refresh()){try{await loadTimes(times.pos)}catch{return}}
 const now=new Date().toTimeString().slice(0,5);
 for(const k in names)if(!LN&&times.t[k].slice(0,5)===now&&fired!==today()+k){
  fired=today()+k;const m='حان الآن وقت صلاة '+names[k];
  try{new Notification(m)}catch{}alert(m);
 }
},20000);
const tabs=[['الفهرس',index],['الأذكار',dhikr],['ملاحظاتي',notes],['الصلاة',prayer],['شارك التطبيق',null]];
tabs.forEach(([t,f],i)=>{const b=btn(t,()=>{
 if(!f)return share(location.protocol.startsWith('http')?location.href:'أنصحك بقراءة القرآن الكريم والمداومة على الأذكار');
 ++page;document.querySelectorAll('nav button').forEach(x=>x.classList.toggle('on',x===b));f()});if(!i)b.className='on';$('#nav').append(b)});
index();
</script>
</body>
</html>
