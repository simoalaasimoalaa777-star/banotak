<!doctype html>  <html lang="ar" dir="rtl">  
<head>  
<meta charset="utf-8">  
<meta name="viewport" content="width=device-width, initial-scale=1">  
<meta name="theme-color" content="#171014">  
<title>بنوتك 🎀</title>  
<style>  
:root{--bg:#130f12;--panel:#21171d;--panel2:#2b1b24;--wine:#762b45;--wine2:#a44866;--cream:#fff2ec;--muted:#c7b4bc;--line:#50313f}  
*{box-sizing:border-box}  
body{margin:0;min-height:100vh;background:radial-gradient(circle at 50% 0%,#3a1d2b 0,#1b1218 36%,var(--bg) 72%);color:var(--cream);font-family:system-ui,-apple-system,"Segoe UI",Tahoma,Arial,sans-serif}  
main{width:min(100% - 28px,680px);margin:auto;padding:28px 0 54px}  
header{text-align:center;margin:10px 0 25px}  
.logo{display:inline-grid;place-items:center;width:66px;height:66px;border-radius:22px;background:linear-gradient(145deg,#a44866,#572238);font-size:31px;box-shadow:0 12px 35px #0008}  
h1{font-size:clamp(30px,7vw,43px);margin:12px 0 4px;letter-spacing:.2px}  
.sub{color:var(--muted);margin:0;font-size:15px}  
.card{background:linear-gradient(160deg,#291b23ee,#1b1419f5);border:1px solid var(--line);border-radius:24px;padding:22px;box-shadow:0 18px 55px #0005}  
.field{margin:0 0 16px}  
label{display:block;margin:0 0 8px;font-weight:650}  
input,textarea{width:100%;border:1px solid #624052;border-radius:14px;background:#140f13;color:var(--cream);padding:13px 14px;font:inherit;outline:none}  
input:focus,textarea:focus{border-color:#c06b88;box-shadow:0 0 0 3px #a448662b}  
textarea{min-height:145px;resize:vertical;line-height:1.8}  
.hint{color:var(--muted);font-size:12px;margin:7px 2px 0}  
button{border:0;border-radius:14px;padding:13px 17px;font:inherit;font-weight:750;cursor:pointer}  
.primary{width:100%;background:linear-gradient(135deg,#a44866,#70283f);color:white;box-shadow:0 8px 24px #70283f55}  
.secondary{background:#38232e;color:var(--cream);border:1px solid #694254}  
button:active{transform:translateY(1px)}  
.actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px}  
.actions button{flex:1}  
.preview{margin-top:22px;text-align:center}  
.envelope-wrap{display:grid;place-items:center;min-height:230px;padding:18px}  
.envelope{position:relative;width:min(100%,310px);height:190px;cursor:pointer;filter:drop-shadow(0 18px 18px #0006);transition:transform .25s}  
.envelope:hover{transform:translateY(-3px)}  
.env-back{position:absolute;inset:18px 0 0;background:#8c3b56;border-radius:12px}  
.env-front{position:absolute;inset:62px 0 0;background:linear-gradient(145deg,#b75b78,#7a2c47);clip-path:polygon(0 0,50% 58%,100% 0,100% 100%,0 100%);border-radius:0 0 12px 12px}  
.env-flap{position:absolute;inset:18px 0 auto;height:112px;background:linear-gradient(145deg,#d17a94,#9a405e);clip-path:polygon(0 0,100% 0,50% 100%);transform-origin:top;transition:transform .55s;z-index:2}  
.seal{position:absolute;z-index:3;top:100px;left:calc(50% - 22px);width:44px;height:44px;border-radius:50%;background:#f6dce3;color:#7a2c47;display:grid;place-items:center;font-size:22px;transition:opacity .2s}  
.envelope.open .env-flap{transform:rotateX(180deg);z-index:0}  
.envelope.open .seal{opacity:0}  
.preview-note{color:var(--muted);font-size:13px;margin:0}  
.message-view{display:none;margin-top:16px;padding:19px;border:1px solid #714356;border-radius:18px;background:#160f14;text-align:right;line-height:1.9;white-space:pre-wrap;overflow-wrap:anywhere}  
.message-view.show{display:block}  
.message-title{color:#e8a9bc;font-weight:800;margin:0 0 8px}  
.notice{display:none;margin-top:12px;padding:12px 14px;border-radius:13px;background:#34202a;color:#f6dce3;font-size:13px;line-height:1.7}  
.notice.show{display:block}  
footer{text-align:center;color:#9e8992;font-size:12px;margin:20px 8px 0;line-height:1.8}  
.hidden{display:none!important}  
@media(min-width:600px){.card{padding:28px}.envelope-wrap{min-height:260px}}  
</style>  
</head>  
<body>  
<main>  
<header>  
  <div class="logo">🎀</div>  
  <h1>بنوتك</h1>  
  <p class="sub">رسالة صغيرة… ممكن تفرّح قلب كبير.</p>  
</header>  <section id="creator" class="card">  
  <div class="field">  
    <label for="to">الرسالة لمين؟ <span style="color:#c98aa0">(اختياري)</span></label>  
    <input id="to" maxlength="45" value="ماهر" placeholder="اكتبي الاسم هنا">  
  </div>  
  <div class="field">  
    <label for="message">اكتبي رسالتك</label>  
    <textarea id="message" maxlength="1200" placeholder="اكتبي اللي في قلبك هنا…">بحبك اوي يـ my favorite player'❣️  
بتمنالك حياة سعيده دايماً، انا مجنونه وهبله بس بحبك اوي🫂🤎، متسبنيش بليز، مهما هقول مش هقدر اوصفلـڪ حبۍ ليڪ بس ڪل الـِ عيـزاك تـفـهمه انـڪ مـهم عنـدۍ اوۍ واللّٰه، متقساش عليـا انـا مـليـش غـيرڪ.  
مفيش ڪلام اقولو بـس بحبڪ واڪبر دليل انـۍ بدعـيلڪ قبلۍ💗💗. بعشقك يـ قلـب بنـوتڪ🩷.  
اتمنۍ 2027 تريحلك بالڪ وقلبگ ويارب نڪون لبعـض+احلۍ 3 سنـيـن فـحياتـۍ عشان اتـعرفـت ؏ اڪتر انسان بـعشقو فـالڪوטּ ڪڪلهه بـحبـك ﯾـ Baby❤🌗.</textarea>  
    <p class="hint">لحد 1200 حرف.</p>  
  </div>  
  <button class="primary" id="make">اعملي ظرف الرسالة 🎀</button>  
  <div id="shareArea" class="hidden">  
    <div class="actions">  
      <button class="secondary" id="copy">انسخي لينك الرسالة</button>  
      <button class="secondary" id="previewBtn">شوفي الظرف</button>  
    </div>  
    <div class="notice show">ملاحظة خصوصية: النسخة التجريبية دي بتحط نص الرسالة داخل الرابط نفسه؛ أي شخص معاه الرابط يقدر يقرأها. متكتبيش أسرار أو بيانات شخصية.</div>  
  </div>  
</section>  <section class="preview">  
  <div class="envelope-wrap">  
    <div class="envelope" id="envelope" role="button" tabindex="0" aria-label="افتحي الظرف">  
      <div class="env-back"></div><div class="env-flap"></div><div class="env-front"></div><div class="seal">♥</div>  
    </div>  
  </div>  
  <p class="preview-note" id="previewHint">اضغطي على الظرف عشان يفتح</p>  
  <article class="message-view" id="messageView">  
    <p class="message-title" id="messageTitle">رسالة ليكي 🎀</p>  
    <div id="messageText"></div>  
  </article>  
</section>  
<footer>صُنع بحب — بنوتك 🎀</footer>  
</main>  
<script>  
const $ = id => document.getElementById(id);  
const enc = obj => btoa(unescape(encodeURIComponent(JSON.stringify(obj))));  
const dec = str => JSON.parse(decodeURIComponent(escape(atob(str))));  
function openEnvelope(){  
  $('envelope').classList.add('open');  
  $('messageView').classList.add('show');  
  $('previewHint').textContent='رسالتك وصلت 🎀';  
}  
$('envelope').addEventListener('click',openEnvelope);  
$('envelope').addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();openEnvelope();}});  
$('make').addEventListener('click',()=>{  
  const message=$('message').value.trim();  
  const to=$('to').value.trim();  
  if(!message){$('message').focus();alert('اكتبي الرسالة الأول ❤️');return;}  
  const payload=enc({to,message});  
  const url=location.href.split('#')[0]+'#m='+payload;  
  history.replaceState(null,'',url);  
  $('shareArea').classList.remove('hidden');  
  $('messageTitle').textContent=to?`رسالة إلى ${to} 🎀`:'رسالة ليكي 🎀';  
  $('messageText').textContent=message;  
  $('envelope').classList.remove('open');  
  $('messageView').classList.remove('show');  
  $('previewHint').textContent='الظرف جاهز… اضغطي عليه عشان تفتحيه';  
});  
$('previewBtn').addEventListener('click',openEnvelope);  
$('copy').addEventListener('click',async()=>{  
  const link=location.href;  
  try{await navigator.clipboard.writeText(link);$('copy').textContent='اتنسخ اللينك ✓';}  
  catch(e){prompt('انسخي الرابط من هنا:',link);}  
});  
(function loadMessage(){  
  if(!location.hash.startsWith('#m='))return;  
  try{  
    const data=dec(location.hash.slice(3));  
    $('creator').classList.add('hidden');  
    $('messageTitle').textContent=data.to?`رسالة إلى ${data.to} 🎀`:'رسالة ليكي 🎀';  
    $('messageText').textContent=data.message||'';  
    $('previewHint').textContent='فيه رسالة مستنياكي… اضغطي على الظرف';  
  }catch(e){$('previewHint').textContent='الرابط مش واضح. ارجعي لصاحبة الرسالة واطلبي اللينك تاني.';}  
})();  
</script>  
</body>  
</html>
