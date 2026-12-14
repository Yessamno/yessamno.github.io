---
layout: single
title: "About"
permalink: /about/
author_profile: false
classes: wide
---

<style>
  .about-intro { display:flex; gap:2rem; align-items:center; margin:1rem 0 3rem; }
  .about-intro img { width:220px; aspect-ratio:3/4; object-fit:cover; border-radius:22px; box-shadow:0 10px 30px rgba(46,40,54,.18); flex-shrink:0; }
  .about-intro .kicker { color:#BE8A60; font-weight:700; letter-spacing:.08em; text-transform:uppercase; font-size:.75em; margin:0; }
  .about-intro h1 { margin:.2em 0 .4em; color:#2E2836; }
  .about-intro h1 span { color:#6A2E35; }
  .about-intro p { margin:0 0 .8em; }

  .tl { position:relative; margin:0 auto 3rem; }
  .tl::before { content:""; position:absolute; left:50%; top:0; bottom:0; width:4px; transform:translateX(-50%);
    background:linear-gradient(#6A2E35, #E1AA7D, #B6D094); border-radius:4px; }
  .tl-item { position:relative; display:grid; grid-template-columns:1fr 1fr; gap:4rem; align-items:center; margin-bottom:5rem; }
  .tl-item::after { content:""; position:absolute; left:50%; top:50%; width:20px; height:20px; transform:translate(-50%,-50%);
    background:#E1AA7D; border:4px solid #FBF6F0; border-radius:50%; box-shadow:0 0 0 3px #6A2E35; }
  .tl-img img { display:block; width:100%; max-width:340px; aspect-ratio:3/4; object-fit:cover; border-radius:22px;
    box-shadow:0 12px 32px rgba(46,40,54,.2); transition:transform .5s ease; }
  .tl-img img:hover { transform:scale(1.02); }
  .tl-item:nth-child(odd) .tl-img img { margin-left:auto; }
  .tl-item:nth-child(even) .tl-img { order:2; }
  .tl-item:nth-child(even) .tl-img img { margin-right:auto; }
  .tl-text { background:#fff; padding:1.6rem 1.8rem; border-radius:18px; box-shadow:0 6px 20px rgba(46,40,54,.08); border-left:5px solid #6A2E35; }
  .tl-item:nth-child(even) .tl-text { border-left:0; border-right:5px solid #6A2E35; }
  .tl-tag { display:inline-block; font-size:.7em; font-weight:700; letter-spacing:.08em; text-transform:uppercase; color:#6A2E35;
    background:rgba(182,208,148,.45); padding:.25em .8em; border-radius:999px; }
  .tl-text h2 { margin:.5em 0 .4em; font-size:1.4em; color:#2E2836; border:0; padding:0; }
  .tl-text p { font-size:.9em; margin:0 0 .8em; }
  .tl-take { font-size:.82em !important; color:#6A2E35; margin:0 !important; padding-top:.7em; border-top:1px dashed #E1AA7D; }
  .tl-take strong { color:#2E2836; }

  .about-end { text-align:center; background:#6A2E35; color:#FBF6F0; padding:2.5rem 2rem; border-radius:22px; }
  .about-end h2 { color:#FBF6F0; border:0; margin-top:0; }
  .about-end a.btn-about { display:inline-block; margin:.4rem; padding:.6em 1.4em; border-radius:999px; background:#E1AA7D; color:#2E2836; text-decoration:none; font-weight:700; }
  .about-end a.btn-about:hover { background:#B6D094; }

  /* scroll reveal (only when JS runs, so content never stays hidden) */
  .js .tl-item { opacity:0; transform:translateY(40px); transition:opacity .7s ease, transform .7s ease; }
  .js .tl-item.visible { opacity:1; transform:none; }
  @media (prefers-reduced-motion: reduce) { .js .tl-item { opacity:1; transform:none; transition:none; } }

  @media (max-width: 760px) {
    .about-intro { flex-direction:column; text-align:center; }
    .tl::before { left:14px; }
    .tl-item { grid-template-columns:1fr; gap:1.2rem; padding-left:42px; margin-bottom:3.5rem; }
    .tl-item::after { left:14px; top:24px; }
    .tl-item:nth-child(even) .tl-img { order:0; }
    .tl-img img, .tl-item:nth-child(odd) .tl-img img, .tl-item:nth-child(even) .tl-img img { max-width:100%; aspect-ratio:4/3; margin:0; }
    .tl-item:nth-child(even) .tl-text { border-right:0; border-left:5px solid #6A2E35; }
  }
</style>

<div class="about-intro">
  <img src="{{ '/assets/images/firstpic.jpg' | relative_url }}" alt="Saifeldeen">
  <div>
    <p class="kicker">About me</p>
    <h1>Hi, I'm <span>Saifeldeen</span></h1>
    <p>I'm a Software Engineering graduate from the University of Salford. My CV and projects show what I can build. This page is about who's building it.</p>
    <p>Scroll down for the different sides of me, and what each one brings to the way I work as an engineer.</p>
  </div>
</div>

<div class="tl">

  <div class="tl-item">
    <div class="tl-img"><img src="{{ '/assets/images/about/student.jpg' | relative_url }}" alt="Saifeldeen at his graduation from the University of Salford" style="object-position:50% 40%"></div>
    <div class="tl-text">
      <span class="tl-tag">Student</span>
      <h2>Software Engineering, BSc (Hons)</h2>
      <p>I graduated from the University of Salford in 2026 with a 2:1. For my dissertation I used deep learning (LSTM, GRU and ConvLSTM models) to predict rainfall from ERA5 climate data. Along the way I built full-stack apps and worked in Python, Java, JavaScript, PHP and SQL.</p>
      <p class="tl-take"><strong>What it gives me:</strong> solid fundamentals, and the habit of testing an idea against real data before trusting it.</p>
    </div>
  </div>

  <div class="tl-item">
    <div class="tl-img"><img src="{{ '/assets/images/about/sports.jpg' | relative_url }}" alt="Volleyball team huddle" style="object-position:50% 50%"></div>
    <div class="tl-text">
      <span class="tl-tag">Sports person</span>
      <h2>Volleyball, climbing and the outdoors</h2>
      <p>I play volleyball for Team Salford, and away from the court I go rock climbing, hiking and play football. Volleyball is one of the most team-dependent sports going: no one can touch the ball twice in a row, so every point is a handover.</p>
      <p class="tl-take"><strong>What it gives me:</strong> clear communication under pressure, and trust in a team where everyone owns their part.</p>
    </div>
  </div>

  <div class="tl-item">
    <div class="tl-img"><img src="{{ '/assets/images/about/youth-worker.jpg' | relative_url }}" alt="Saifeldeen at the Hideout Youth Zone" style="object-position:50% 20%"></div>
    <div class="tl-text">
      <span class="tl-tag">Youth worker</span>
      <h2>Hideout Youth Zone</h2>
      <p>I work with young people at Hideout, part of the OnSide Youth Zone network. Every session is different, so you plan ahead, read the room, and change course when the plan stops working.</p>
      <p class="tl-take"><strong>What it gives me:</strong> patience, leadership, and the ability to explain things simply to anyone.</p>
    </div>
  </div>

  <div class="tl-item">
    <div class="tl-img"><img src="{{ '/assets/images/about/advocate.jpg' | relative_url }}" alt="Saifeldeen speaking at an event" style="object-position:50% 25%"></div>
    <div class="tl-text">
      <span class="tl-tag">Youth advocate</span>
      <h2>Giving young people a voice</h2>
      <p>I speak at events and in rooms where decisions are made, making sure young people's views are heard and taken seriously.</p>
      <p class="tl-take"><strong>What it gives me:</strong> confidence presenting to stakeholders and taking questions I haven't prepared for.</p>
    </div>
  </div>

  <div class="tl-item">
    <div class="tl-img"><img src="{{ '/assets/images/about/actor.jpg' | relative_url }}" alt="Saifeldeen on set in an orange jacket" style="object-position:60% 40%"></div>
    <div class="tl-text">
      <span class="tl-tag">Actor</span>
      <h2>On set</h2>
      <p>I act in the UK with an agent, mostly background work so far while I go for bigger roles. A film set is a big, tightly timed production where dozens of people work to one schedule.</p>
      <p class="tl-take"><strong>What it gives me:</strong> professionalism, taking direction well, and being ready to do it again until it's right.</p>
    </div>
  </div>

  <div class="tl-item">
    <div class="tl-img"><img src="{{ '/assets/images/about/filmmaker.jpg' | relative_url }}" alt="Side profile portrait of Saifeldeen" style="object-position:50% 30%"></div>
    <div class="tl-text">
      <span class="tl-tag">Film maker</span>
      <h2>Telling my own stories</h2>
      <p>I write and develop my own short-film and drama ideas, taking them from a rough concept to a plan that can actually be shot.</p>
      <p class="tl-take"><strong>What it gives me:</strong> product thinking. I start from the audience, then work out the build.</p>
    </div>
  </div>

</div>

<div class="about-end">
  <h2>Where I'm heading</h2>
  <p>Next, I want to grow as a software engineer on a team that builds things that matter. Right now I'm sharpening my craft through mentorship in test-driven development, pair programming and Advent of Code.</p>
  <a class="btn-about" href="{{ '/projects/' | relative_url }}">See my projects</a>
  <a class="btn-about" href="{{ '/' | relative_url }}">Read my CV</a>
</div>

<script>
  document.documentElement.classList.add('js');
  (function () {
    var items = document.querySelectorAll('.tl-item');
    if (!('IntersectionObserver' in window)) { items.forEach(function (el) { el.classList.add('visible'); }); return; }
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) { if (e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); } });
    }, { threshold: 0.15, rootMargin: '0px 0px -60px 0px' });
    items.forEach(function (el) { io.observe(el); });
  })();
</script>
