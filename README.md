<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="Personal portfolio of Jared Nin A. Gabutan">
<title>Jared Nin A. Gabutan | Portfolio</title>
<style>}
section.content{padding:65px 0;scroll-margin-top:85px}.heading{margin-bottom:28px}.heading h2,.goal h2{font-size:clamp(2.1rem,4vw,3.2rem);margin:8px 0;letter-spacing:-.05em}.about{display:grid;grid-template-columns:80px 1fr;gap:22px;padding:32px;border:1px solid var(--line);border-radius:16px;background:var(--panel)}.number{color:var(--teal);font:600 1.4rem 'Space Grotesk'}.about p,.card p,.goal p{color:var(--muted)}.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}.card{padding:24px 21px;border:1px solid var(--line);border-radius:14px;background:var(--panel);transition:.2s}.card:hover{transform:translateY(-5px);border-color:#8b7cff99}.icon{font-size:1.6rem}.card h3{font-size:1.08rem;margin:15px 0 7px}.card p{font-size:.92rem}.goal{padding:42px;border-radius:18px;background:linear-gradient(120deg,#17172b,#10252b);border:1px solid var(--line)}.goal p{max-width:650px}.goal .note{color:var(--teal);font-weight:600}footer{border-top:1px solid var(--line);color:var(--muted)}.foot{min-height:85px;display:flex;align-items:center;justify-content:space-between}
@media(max-width:800px){.hero{grid-template-columns:1fr;text-align:center}.hero p:not(.eyebrow){margin-inline:auto}.art{min-height:280px}.grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:560px){.container{width:calc(100% - 32px)}.menu{display:block}.nav-links{display:none;position:absolute;top:76px;left:0;right:0;background:#101420;padding:20px 24px;flex-direction:column;gap:14px}.nav-links.open{display:flex}.grid{grid-template-columns:1fr}.about{grid-template-columns:1fr}.goal{padding:27px}.foot{flex-direction:column;justify-content:center;gap:0;padding:15px}}
</style>
</head>
<body>
<header><nav class="container"><a class="logo" href="#home">J<span>.</span>G</a><button class="menu" id="menu" aria-label="Open menu" aria-expanded="false">☰</button><ul class="nav-links" id="links"><li><a href="#home">Home</a></li><li><a href="#about">About</a></li><li><a href="#interests">Interests</a></li><li><a href="#goals">Goals</a></li></ul></nav></header>
<main>
<section class="hero container" id="home"><div><p class="eyebrow">PERSONAL PORTFOLIO</p><h1>Hello, I'm <span>Jared Nin A. Gabutan.</span></h1><p>A student at CTU who enjoys gaming, music, hiking, singing, and dancing.</p><a class="button" href="#about">Discover my portfolio&nbsp; ↘</a></div><div class="art" aria-label="Decorative JG initials"><div class="orbit"></div><div class="orbit two"></div><div class="initials">JG</div></div></section>
<section class="content container" id="about"><div class="heading"><p class="eyebrow">A LITTLE INTRODUCTION</p><h2>About <span>Me</span></h2></div><div class="about"><div class="number">01</div><div><h3>Getting to know me</h3><p>Hi! My name is Jared Nin A. Gabutan. I am a student at CTU. I enjoy learning, exploring my interests, and discovering new things.</p><p>This portfolio shares a little about who I am and the activities I enjoy.</p></div></div></section>
<section class="content container" id="interests"><div class="heading"><p class="eyebrow">WHAT I ENJOY</p><h2>Hobbies &amp; <span>Talents</span></h2></div><div class="grid">
<article class="card"><div class="icon">🎮</div><h3>Playing Games</h3><p>I enjoy playing games during my free time.</p></article>
<article class="card"><div class="icon">♫</div><h3>Listening to Music</h3><p>Music is one of the things I enjoy in my everyday life.</p></article>
<article class="card"><div class="icon">⛰</div><h3>Hiking</h3><p>I enjoy hiking and exploring the outdoors.</p></article>
<article class="card"><div class="icon">♪</div><h3>Singing &amp; Dancing</h3><p>Singing and dancing are two of my talents.</p></article>
</div></section>
<section class="content container" id="goals"><div class="goal"><p class="eyebrow">LOOKING AHEAD</p><h2>My <span>Goals</span></h2><p>I want to keep learning, improve my abilities, and make the most of the opportunities that come my way.</p><p class="note">Every new experience is a chance to grow.</p></div></section>
</main>
<footer><div class="foot container"><p>© <span id="year"></span> Jared Nin A. Gabutan</p><a href="#home">Back to top ↑</a></div></footer>
<script>
const menu=document.getElementById('menu'),links=document.getElementById('links');
menu.addEventListener('click',()=>{const open=links.classList.toggle('open');menu.setAttribute('aria-expanded',open?'true':'false');menu.setAttribute('aria-label',open?'Close menu':'Open menu')});
links.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>{links.classList.remove('open');menu.setAttribute('aria-expanded','false')}));
document.getElementById('year').textContent=new Date().getFullYear();
</script>
</body></html>
