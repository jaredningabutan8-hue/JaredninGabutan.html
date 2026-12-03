<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="Personal portfolio of Jared Nin A. Gabutan">
<title>Jared Nin A. Gabutan | Portfolio</title>
<style>}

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
