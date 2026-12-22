# my-website

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>برای ستایش، زندگی من 💗</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800&display=swap');

*{box-sizing:border-box;margin:0;padding:0}
body{
font-family:'Vazirmatn',sans-serif;
min-height:100vh;
overflow-x:hidden;
text-align:center;
color:#fff8ff;
background:
radial-gradient(ellipse at 12% 15%,#70417d,transparent 36%),
radial-gradient(ellipse at 88% 78%,#8c477e,transparent 34%),
linear-gradient(145deg,#160d27,#382044 52%,#51284e);
}
button{font:inherit;cursor:pointer;border:0;transition:.3s}
.stars,.float-layer{position:fixed;inset:0;pointer-events:none;overflow:hidden}
.stars{z-index:0}
.star{position:absolute;color:white;opacity:.5;animation:twinkle 3s ease-in-out infinite}
@keyframes twinkle{50%{opacity:1;transform:scale(1.35)}}

.intro{
position:fixed;inset:0;z-index:5;
display:grid;place-items:center;padding:22px;
background:linear-gradient(145deg,#170d29,#48234f,#75416f);
transition:opacity .9s,visibility .9s;
}
.intro.hide{opacity:0;visibility:hidden}
.intro-box{max-width:390px}
.envelope{font-size:88px;filter:drop-shadow(0 0 24px #ffacd8);animation:bob 3s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(-13px) rotate(3deg)}}
h1{font-size:clamp(29px,7vw,43px);color:#ffe0f1;text-shadow:0 0 24px #ffb7df55;margin:15px 0}
.intro p,.subtitle{line-height:2.2;color:#f1dff2}
.btn{
padding:13px 27px;border-radius:40px;color:#633257;
font-weight:700;background:linear-gradient(100deg,#ffd4e9,#d9c6ff);
box-shadow:0 8px 30px #ffadd533;
}
.btn:hover{transform:translateY(-3px) scale(1.03)}
.intro .btn{margin-top:20px}

main{position:relative;z-index:1;display:none;width:min(680px,100%);margin:auto;padding:45px 20px 55px;animation:risein 1.2s ease}
main.show{display:block}
@keyframes risein{from{opacity:0;transform:translateY(25px)}to{opacity:1;transform:none}}
.eyebrow{font-size:12px;letter-spacing:2px;color:#ffd2e9}
.subtitle{font-size:15px;margin:10px auto 0}
.rule{width:90px;height:2px;margin:25px auto;background:linear-gradient(90deg,transparent,#ffc2df,transparent)}

.photo-wrap{
width:min(300px,86%);margin:38px auto 32px;
padding:12px 12px 22px;background:#fff9fc;
border-radius:4px;box-shadow:0 18px 55px #09041199;
transform:rotate(-2deg);transition:transform .4s;
}
.photo-wrap:hover{transform:rotate(0) scale(1.025)}
.photo-wrap img{display:block;width:100%;height:360px;object-fit:cover;object-position:center 35%}
.caption{padding-top:14px;color:#71476b;font-size:16px;font-weight:700}

.card{
margin-top:24px;padding:25px 22px;border-radius:25px;
background:#ffffff0d;border:1px solid #ffffff24;
backdrop-filter:blur(14px);box-shadow:0 12px 35px #10071f30;
}
.card h2{font-size:19px;color:#ffd5e9;margin:0 0 14px}
.copy{font-size:14px;line-height:2.6;color:#f9eaf6}
.accent{color:#ffd2e9}

.counter{display:flex;justify-content:center;flex-wrap:wrap;gap:10px;margin-top:18px}
.unit{min-width:78px;padding:13px 10px;border:1px solid #ffffff20;background:#ffffff0d;border-radius:17px}
.unit strong{display:block;color:#ffdaec;font-size:25px;font-variant-numeric:tabular-nums}
.unit span{font-size:11px;color:#e8d5eb}

.letter{
display:none;margin-top:18px;padding:19px;border-radius:18px;
background:linear-gradient(135deg,#fff1f8,#f0e5ff);
color:#644266;text-align:right;font-size:14px;line-height:2.5;
animation:risein .7s ease;
}
.letter.show,.secret.show{display:block}
.secret{display:none;margin-top:20px;color:#ffe0f2;font-size:15px;line-height:2.5;animation:risein .7s ease}
.btn-row{display:flex;justify-content:center;flex-wrap:wrap;gap:10px;margin-top:16px}
footer{margin-top:40px;color:#d8badd;font-size:12px;line-height:2}

.float{position:fixed;bottom:-45px;animation:up linear forwards;pointer-events:none}
@keyframes up{to{transform:translateY(-110vh) rotate(360deg);opacity:0}}

@media(max-width:420px){
main{padding:32px 16px 45px}
.photo-wrap img{height:320px}
.card{padding:21px 17px}
}
</style>
</head>
<body>

<div class="stars" id="stars"></div>
<div class="float-layer" id="floatLayer"></div>

<section class="intro" id="intro">
<div class="intro-box">
<div class="envelope">💌</div>
<h1>یه نامه برای تو...</h1>
<p>
برای کسی که بودنش<br>
دنیای منو قشنگ‌تر کرده.<br>
آماده‌ای، زندگی من؟ 🌷
</p>
<button class="btn" onclick="openSite()">باز کردن نامه من 💗</button>
</div>
</section>

<main id="main">
<div class="eyebrow">A LITTLE WORLD MADE FOR YOU ✨</div>
<h1>ستایشِ من 💗</h1>
<p class="subtitle">
برای تو، زندگی من؛<br>
که قشنگ‌ترین حس این روزهای منی.
</p>
<div class="rule"></div>

<!-- تنها عکس ستایش، داخل همین کد جاسازی شده -->
<figure class="photo-wrap">
<img src="data:image/jpeg;base64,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" alt="عکس ستایش">
<figcaption class="caption">My favorite person ♡</figcaption>
</figure>

<section class="card">
<h2>✨ شروع یه اتفاق قشنگ</h2>
<p class="copy">
شاید قشنگ‌ترین اتفاق‌های زندگی،
همون‌هایی باشن که هیچ‌وقت انتظارشون
رو نداشتیم؛ مثل آشنایی با تو...
</p>
<p class="copy accent" style="margin-top:12px">۲۵ اسفند ۱۴۰۴ 💗</p>
</section>

<section class="card">
<h2>🕰️ از اون روز تا امروز</h2>
<p class="copy">از روزی که قصه‌مون شروع شد...</p>
<div class="counter">
<div class="unit"><strong id="days">۰</strong><span>روز</span></div>
<div class="unit"><strong id="hours">۰</strong><span>ساعت</span></div>
<div class="unit"><strong id="minutes">۰</strong><span>دقیقه</span></div>
<div class="unit"><strong id="seconds">۰</strong><span>ثانیه</span></div>
</div>
<p class="copy" id="counterNote" style="font-size:12px;margin-top:12px;color:#e6cce8"></p>
</section>

<section class="card">
<h2>💌 یه حرف از قلب من</h2>
<p class="copy">
نمی‌دونم چطور باید تمام حس قشنگی که بهت دارم
رو توی چند جمله جا بدم؛ فقط می‌خوام بدونی
بودنت دلیل زنده بودن و نفس کشیدن منه.
امیدوارم همیشه لبخند روی لبت باشه،
همیشه حالتو خوب نگه دارم و بدونی
چقد عاشقتم و برام مهمی قلبم. 💗
</p>
<p class="copy accent" style="margin-top:17px">
از طرف امین، برای زندگی من؛ ستایش ♡
</p>
</section>

<section class="card">
<h2>🎁 یه سورپرایز کوچولو</h2>
<p class="copy">یه چیزی هست که می‌خوام آروم‌آروم برات بازش کنم...</p>
<div class="btn-row">
<button class="btn" onclick="toggleLetter()">نامه مخفی رو باز کن 💌</button>
<button class="btn" onclick="finalSurprise()">آخرین سورپرایز ✨</button>
</div>

<div class="letter" id="letter">
زندگی من، ستایش عزیزم...<br>
اگه قرار باشه هزار بار دیگه هم از اول شروع کنم،
باز هم دوست دارم یکی از قشنگ‌ترین اتفاق‌های
زندگیم آشنایی با تو باشه.<br>
امیدوارم روزهای قشنگ زیادی کنار هم بسازیم
و همیشه دلیلی برای لبخند زدن همدیگه باشیم.<br>
دوستت دارم، بیشتر از چیزی که بتونم با
کلمه‌ها توضیح بدم. 💗<br><br>
همیشه دوستدار تو، امین 🌙
</div>

<div class="secret" id="secret">
<div style="font-size:42px">💗🦋💗</div>
ستایش، تو یکی از قشنگ‌ترین اتفاق‌های زندگی منی.<br>
امیدوارم همیشه کنار هم خاطره‌های قشنگ بسازیم.<br>
دوستت دارم، زندگی من!
</div>
</section>

<footer>
Made with love by Amin ♡<br>
25 • 12 • 1404
</footer>
</main>

<script>
for(let i=0;i<65;i++){
const s=document.createElement('span');
s.className='star';s.textContent='✦';
s.style.left=Math.random()*100+'%';
s.style.top=Math.random()*100+'%';
s.style.fontSize=(7+Math.random()*11)+'px';
s.style.animationDelay=Math.random()*4+'s';
document.getElementById('stars').appendChild(s);
}

let heartsStarted=false;

function openSite(){
document.getElementById('intro').classList.add('hide');
document.getElementById('main').classList.add('show');
if(!heartsStarted){
heartsStarted=true;
setInterval(makeFloat,650);
}
}

function makeFloat(){
const el=document.createElement('span');
el.className='float';
el.textContent=['💗','💕','✨','🌸','🦋'][Math.floor(Math.random()*5)];
el.style.left=Math.random()*100+'vw';
el.style.fontSize=(15+Math.random()*17)+'px';
el.style.animationDuration=(6+Math.random()*5)+'s';
document.getElementById('floatLayer').appendChild(el);
setTimeout(()=>el.remove(),11500);
}

// ۲۵ اسفند ۱۴۰۴ برابر با ۱۶ مارس ۲۰۲۶

const startDate=new Date(2026,2,16,0,0,0);
const fa=n=>new Intl.NumberFormat('fa-IR').format(n);

function updateCounter(){
const now=new Date();
const diff=now-startDate;

if(diff<0){
['days','hours','minutes','seconds'].forEach(id=>{
document.getElementById(id).textContent='۰';
});
document.getElementById('counterNote').textContent='شمارش معکوس تا شروع قصه‌مون 💗';
return;
}

const sec=Math.floor(diff/1000);
document.getElementById('days').textContent=fa(Math.floor(sec/86400));
document.getElementById('hours').textContent=fa(Math.floor(sec%86400/3600));
document.getElementById('minutes').textContent=fa(Math.floor(sec%3600/60));
document.getElementById('seconds').textContent=fa(sec%60);
document.getElementById('counterNote').textContent='هر ثانیه، یه خاطره بیشتر...';
}

updateCounter();
setInterval(updateCounter,1000);

function toggleLetter(){
document.getElementById('letter').classList.toggle('show');
}

function finalSurprise(){
const box=document.getElementById('secret');
box.classList.toggle('show');

if(box.classList.contains('show')){
for(let i=0;i<28;i++){
setTimeout(()=>{
const el=document.createElement('span');
el.className='float';
el.textContent='💖';
el.style.left=Math.random()*100+'vw';
el.style.fontSize='24px';
el.style.animationDuration='4s';
document.getElementById('floatLayer').appendChild(el);
setTimeout(()=>el.remove(),4500);
},i*75);
}
}
}
</script>
</body>
</html>
file:///data/user/0/com.foxdebug.acodefree/files/public/index.html