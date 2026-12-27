# silver-octo-spork
secret-message
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080609">
<title>Секретное сообщение</title>
<style>
  *{box-sizing:border-box}
  body{margin:0;min-height:100vh;overflow:hidden;background:radial-gradient(ellipse at 50% 42%,#29101b 0%,#100910 42%,#050407 100%);color:#fff;font-family:system-ui,-apple-system,Segoe UI,sans-serif;display:grid;place-items:center}
  .glow{position:fixed;inset:0;pointer-events:none;background:radial-gradient(circle at 50% 48%,#ff17441c,transparent 42%)}
  .wrap{position:relative;width:min(94vw,650px);min-height:620px;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:24px}
  .tag{font-size:12px;letter-spacing:.32em;text-transform:uppercase;color:#e9a7b8;margin-bottom:18px}
  h1{font-size:clamp(30px,7vw,54px);line-height:1.05;margin:0 0 14px;font-weight:750}
  .sub{color:#cbbac2;margin:0 0 28px;font-size:15px}
  button{border:1px solid #ff6b8d;background:linear-gradient(135deg,#ff315e,#b90d3c);color:white;padding:15px 27px;border-radius:999px;font-size:16px;font-weight:700;box-shadow:0 0 35px #ff17444a;cursor:pointer;transition:.2s}
  button:active{transform:scale(.97)}
  #scene{display:none;width:100%;animation:appear 1.2s ease both}
  #scene.show{display:block}
  .heart{position:relative;width:min(78vw,390px);height:min(70vw,350px);margin:10px auto 12px}
  .word{position:absolute;white-space:nowrap;color:#ff829b;text-shadow:0 0 12px #ff1744a8;font-size:clamp(10px,2.3vw,14px);font-weight:650;animation:pulse 2.8s ease-in-out infinite}
  .message{font-size:clamp(24px,6vw,42px);font-weight:800;margin-top:8px;text-shadow:0 0 22px #ff1744a8}
  .small{color:#e5b7c4;margin-top:10px;font-size:14px}
  .hidden{display:none}
  .particle{position:fixed;bottom:-20px;color:#ff557a;opacity:.7;animation:float 8s linear infinite;pointer-events:none}
  @keyframes appear{from{opacity:0;transform:translateY(18px) scale(.96)}to{opacity:1;transform:none}}
  @keyframes pulse{0%,100%{opacity:.55;transform:scale(.96)}50%{opacity:1;transform:scale(1.06)}}
  @keyframes float{to{transform:translateY(-110vh) rotate(360deg);opacity:0}}
  @media(max-height:700px){.wrap{min-height:100vh}.heart{height:250px}}
</style>
</head>
<body>
<div class="glow"></div>
<main class="wrap">
  <div id="intro">
    <div class="tag">для тебя · 01</div>
    <h1>У тебя одно<br>секретное сообщение</h1>
    <p class="sub">Кажется, его давно пора открыть…</p>
    <button id="open">Открыть сообщение ♥</button>
  </div>
  <section id="scene" aria-live="polite">
    <div class="tag">маленькое напоминание</div>
    <div class="heart" id="heart"></div>
    <div class="message">Я тебя люблю</div>
    <div class="small">I love you · Je t’aime · Te amo · Я тебя люблю</div>
  </section>
</main>
<script>
const phrases=["Я тебя люблю","I love you","Je t’aime","Te amo","Ti amo","愛してる","사랑해","Ich liebe dich","Я люблю тебя","ты особенная","♥"];
const heart=document.getElementById('heart');
const points=[];
for(let y=-1.15;y<=1.15;y+=.105){
  for(let x=-1.25;x<=1.25;x+=.085){
    const eq=Math.pow(x*x+y*y-1,3)-x*x*y*y*y;
    if(eq<=0) points.push([x,y]);
  }
}
points.forEach((p,i)=>{
  const el=document.createElement('span');el.className='word';el.textContent=phrases[i%phrases.length];
  const x=(p[0]+1.25)/2.5*100, y=(p[1]+1.15)/2.3*100;
  el.style.left=x+'%';el.style.top=y+'%';
  el.style.animationDelay=(i%17)*.09+'s';
  heart.appendChild(el);
});
document.getElementById('open').addEventListener('click',()=>{
  document.getElementById('intro').classList.add('hidden');
  document.getElementById('scene').classList.add('show');
  for(let i=0;i<24;i++){
    const s=document.createElement('span');s.className='particle';s.textContent=i%2?'♥':'✦';
    s.style.left=Math.random()*100+'vw';s.style.animationDelay=Math.random()*5+'s';
    s.style.fontSize=(12+Math.random()*18)+'px';document.body.appendChild(s);
  }
});
</script>
</body>
</html>
