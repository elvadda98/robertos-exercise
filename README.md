<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Italian Review – Homework</title>
<style>
  :root {
    --green: #15803d;
    --green-light: #dcfce7;
    --red: #b91c1c;
    --red-light: #fee2e2;
    --ink: #1f2937;
    --muted: #6b7280;
    --card: #ffffff;
    --bg: #f6f7fb;
    --accent: #0f766e;
    --accent-light: #ccfbf1;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: Inter, "Segoe UI", system-ui, sans-serif;
    background: var(--bg);
    color: var(--ink);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }
  header {
    background: linear-gradient(120deg, #0f766e, #15803d);
    color: #fff;
    padding: 20px 24px;
  }
  header h1 { margin: 0 0 4px; font-size: 1.35rem; }
  header p { margin: 0; opacity: .9; font-size: .95rem; }
  main {
    flex: 1;
    width: 100%;
    max-width: 860px;
    margin: 0 auto;
    padding: 24px 16px 40px;
  }
  .slide { display: none; animation: fade .25s ease; }
  .slide.active { display: block; }
  @keyframes fade { from { opacity: 0; transform: translateY(6px);} to { opacity: 1; transform: none; } }

  .slide-head {
    display: flex;
    align-items: baseline;
    gap: 12px;
    margin: 4px 0 14px;
  }
  .slide-head .num {
    background: var(--accent);
    color: #fff;
    border-radius: 50%;
    width: 30px; height: 30px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    flex: none;
    align-self: center;
  }
  .slide-head h2 { margin: 0; font-size: 1.25rem; }
  .instructions {
    background: var(--accent-light);
    border-left: 4px solid var(--accent);
    padding: 10px 14px;
    border-radius: 0 8px 8px 0;
    margin-bottom: 18px;
    font-size: .95rem;
  }

  .card {
    background: var(--card);
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    padding: 16px 18px;
    margin-bottom: 12px;
    box-shadow: 0 1px 3px rgba(0,0,0,.05);
  }

  /* vocabulary table */
  .vocab { border-collapse: collapse; width: 100%; }
  .vocab th {
    text-align: left;
    font-size: .8rem;
    text-transform: uppercase;
    letter-spacing: .04em;
    color: var(--muted);
    padding: 6px 10px;
    border-bottom: 2px solid #e5e7eb;
  }
  .vocab td { padding: 10px; border-bottom: 1px solid #f0f0f0; vertical-align: top; }
  .vocab .word { font-weight: 700; color: var(--accent); font-size: 1.05rem; white-space: nowrap; }
  .vocab .ex { color: #374151; font-style: italic; }
  .vocab .en { color: #374151; }

  /* exercises */
  .q { margin-bottom: 12px; }
  .q label { font-weight: 600; margin-right: 8px; }
  select.gap {
    font-family: inherit;
    font-size: .95rem;
    padding: 4px 8px;
    border: 2px solid #cbd5e1;
    border-radius: 8px;
    background: #fff;
    color: var(--ink);
  }
  select.gap.ok { border-color: var(--green); background: var(--green-light); }
  select.gap.ko { border-color: var(--red); background: var(--red-light); }

  .btn {
    font-family: inherit;
    font-size: 1rem;
    font-weight: 600;
    padding: 10px 22px;
    border-radius: 10px;
    border: none;
    cursor: pointer;
    background: var(--accent);
    color: #fff;
    transition: transform .1s ease, filter .15s ease;
  }
  .btn:hover { filter: brightness(1.08); }
  .btn:active { transform: scale(.97); }
  .btn.secondary { background: #e5e7eb; color: var(--ink); }
  .btn[disabled] { opacity: .5; cursor: not-allowed; }

  .feedback {
    margin-top: 14px;
    font-weight: 600;
    padding: 10px 14px;
    border-radius: 8px;
    display: none;
  }
  .feedback.show { display: block; }
  .feedback.good { background: var(--green-light); color: var(--green); }
  .feedback.bad { background: var(--red-light); color: var(--red); }

  /* matching */
  .match-wrap { display: flex; gap: 14px; }
  .match-col { flex: 1; }
  .match-col h3 { font-size: .85rem; text-transform: uppercase; color: var(--muted); margin: 0 0 8px; }
  .match-item {
    background: #fff;
    border: 2px solid #e5e7eb;
    border-radius: 10px;
    padding: 10px 12px;
    margin-bottom: 8px;
    cursor: pointer;
    user-select: none;
    transition: border-color .15s, background .15s;
  }
  .match-item:hover { border-color: var(--accent); }
  .match-item.sel { border-color: var(--accent); background: var(--accent-light); }
  .match-item.done { border-color: var(--green); background: var(--green-light); color: var(--green); font-weight: 600; cursor: default; }
  .match-item.shake { animation: shake .3s; border-color: var(--red); background: var(--red-light); }
  @keyframes shake { 0%,100%{transform:translateX(0)} 25%{transform:translateX(-5px)} 75%{transform:translateX(5px)} }

  /* role play */
  .line { margin-bottom: 10px; line-height: 1.9; }
  .speaker { font-weight: 700; color: var(--accent); }
  .tom .speaker { color: #b45309; }
  .hint {
    font-size: .85rem;
    color: var(--muted);
    font-style: italic;
  }

  nav.controls {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    margin-top: 20px;
  }
  .dots { display: flex; gap: 8px; }
  .dot { width: 10px; height: 10px; border-radius: 50%; background: #cbd5e1; }
  .dot.on { background: var(--accent); }
  footer { text-align: center; color: var(--muted); font-size: .8rem; padding: 10px; }
  @media (max-width: 560px) {
    .match-wrap { flex-direction: column; }
    .vocab .ex { display: block; margin-top: 4px; }
  }
</style>
</head>
<body>
<header>
  <h1>🇮🇹 Italian Review – Homework</h1>
  <p>Words from our first lesson: review them and complete the exercises below.</p>
</header>

<main>
  <!-- SLIDE 1 : vocabulary -->
  <section class="slide active" data-slide="0">
    <div class="slide-head"><span class="num">1</span><h2>Review: the words you forgot</h2></div>
    <div class="instructions">Let's refresh! Here are the 11 words from our conversation, with their meaning in English and a simple example in Italian. Read them carefully before doing the exercises.</div>
    <div class="card">
      <table class="vocab">
        <thead><tr><th>Italian</th><th>English</th><th>Example</th></tr></thead>
        <tbody>
          <tr><td class="word">ma</td><td class="en">but</td><td class="ex">Voglio venire, <b>ma</b> sono stanco.</td></tr>
          <tr><td class="word">caldo</td><td class="en">hot</td><td class="ex">In luglio fa molto <b>caldo</b> a Roma.</td></tr>
          <tr><td class="word">prima</td><td class="en">before / first</td><td class="ex"><b>Prima</b> mangiamo, poi usciamo.</td></tr>
          <tr><td class="word">migliore</td><td class="en">better / best</td><td class="ex">Questa pizza è la <b>migliore</b> della città!</td></tr>
          <tr><td class="word">economico</td><td class="en">cheap / inexpensive</td><td class="ex">Questo hotel è molto <b>economico</b>.</td></tr>
          <tr><td class="word">settimane</td><td class="en">weeks</td><td class="ex">Restiamo in Italia per due <b>settimane</b>.</td></tr>
          <tr><td class="word">aeroporto</td><td class="en">airport</td><td class="ex">L'<b>aeroporto</b> è lontano dal centro.</td></tr>
          <tr><td class="word">pensando</td><td class="en">thinking</td><td class="ex">Sto <b>pensando</b> alle vacanze.</td></tr>
          <tr><td class="word">pianificando</td><td class="en">planning</td><td class="ex">Stiamo <b>pianificando</b> un viaggio.</td></tr>
          <tr><td class="word">quindi</td><td class="en">so / therefore</td><td class="ex">Sono stanco, <b>quindi</b> vado a dormire.</td></tr>
          <tr><td class="word">nord</td><td class="en">north</td><td class="ex">Milano è nel <b>nord</b> dell'Italia.</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- SLIDE 2 : fill in the gaps -->
  <section class="slide" data-slide="1">
    <div class="slide-head"><span class="num">2</span><h2>Fill in the gaps</h2></div>
    <div class="instructions">Choose the right word for each sentence. Use the drop-down menus, then click <b>Check answers</b>.</div>
    <div class="card" id="gap-card">
      <div class="q">1. <label>Voglio andare in Italia, <select class="gap" data-answer="ma"></select> in giugno lavoro troppo.</label></div>
      <div class="q">2. <label>In agosto fa molto <select class="gap" data-answer="caldo"></select> a Roma.</label></div>
      <div class="q">3. <label>Facciamo colazione <select class="gap" data-answer="prima"></select> di visitare il museo.</label></div>
      <div class="q">4. <label>Questo ristorante è il <select class="gap" data-answer="migliore"></select> della città.</label></div>
      <div class="q">5. <label>Questo hotel è più <select class="gap" data-answer="economico"></select> di quello.</label></div>
      <div class="q">6. <label>Restiamo in Italia per due <select class="gap" data-answer="settimane"></select>.</label></div>
      <div class="q">7. <label>Il mio volo arriva all'<select class="gap" data-answer="aeroporto"></select> alle dieci di sera.</label></div>
      <div class="q">8. <label>Sto <select class="gap" data-answer="pensando"></select> a un viaggio in Italia.</label></div>
      <div class="q">9. <label>Stiamo <select class="gap" data-answer="pianificando"></select> le vacanze estive.</label></div>
      <div class="q">10. <label>Non ho tempo oggi, <select class="gap" data-answer="quindi"></select> chiamiamo Marco domani.</label></div>
      <div class="q">11. <label>Milano è nel <select class="gap" data-answer="nord"></select> dell'Italia.</label></div>
      <div style="margin-top:16px;">
        <button class="btn" onclick="checkGaps('gap-card', 'gap-feedback')">Check answers</button>
        <button class="btn secondary" onclick="resetGaps('gap-card', 'gap-feedback')">Try again</button>
      </div>
      <div class="feedback" id="gap-feedback"></div>
    </div>
  </section>

  <!-- SLIDE 3 : matching -->
  <section class="slide" data-slide="2">
    <div class="slide-head"><span class="num">3</span><h2>Match Italian and English</h2></div>
    <div class="instructions">Click an Italian word, then click its English translation. If the pair is correct, it turns green. Match all 11 pairs!</div>
    <div class="card">
      <div class="match-wrap">
        <div class="match-col"><h3>Italian</h3><div id="match-it"></div></div>
        <div class="match-col"><h3>English</h3><div id="match-en"></div></div>
      </div>
      <div class="feedback" id="match-feedback"></div>
    </div>
  </section>

  <!-- SLIDE 4 : role play -->
  <section class="slide" data-slide="3">
    <div class="slide-head"><span class="num">4</span><h2>Role play: Planning a trip</h2></div>
    <div class="instructions">Marco and Tom are friends. Tom is American and wants to visit Italy. Complete their conversation with the words from our lesson, then click <b>Check answers</b>. <span class="hint">(Tip: read the whole conversation first!)</span></div>
    <div class="card" id="rp-card">
      <div class="line marco"><span class="speaker">Marco:</span> Ciao Tom! Come va?</div>
      <div class="line tom"><span class="speaker">Tom:</span> Ciao Marco! Tutto bene. Sto <select class="gap" data-answer="pensando"></select> a un viaggio in Italia. <span class="hint">(I'm thinking about...)</span></div>
      <div class="line marco"><span class="speaker">Marco:</span> Che bello! Quando vuoi venire?</div>
      <div class="line tom"><span class="speaker">Tom:</span> A luglio. Sto <select class="gap" data-answer="pianificando"></select> tutto con un'app sul telefono.</div>
      <div class="line marco"><span class="speaker">Marco:</span> Perfetto. Quanto tempo hai?</div>
      <div class="line tom"><span class="speaker">Tom:</span> Ho due <select class="gap" data-answer="settimane"></select> di vacanza.</div>
      <div class="line marco"><span class="speaker">Marco:</span> Ottimo! E dove vuoi andare?</div>
      <div class="line tom"><span class="speaker">Tom:</span> Nel <select class="gap" data-answer="nord"></select> , credo. Milano, i laghi, Venezia...</div>
      <div class="line marco"><span class="speaker">Marco:</span> Bellissima scelta! Come arrivi?</div>
      <div class="line tom"><span class="speaker">Tom:</span> Con l'aereo. Atterro all'<select class="gap" data-answer="aeroporto"></select> di Milano.</div>
      <div class="line marco"><span class="speaker">Marco:</span> E dove dormi?</div>
      <div class="line tom"><span class="speaker">Tom:</span> Voglio qualcosa di <select class="gap" data-answer="economico"></select> , non voglio spendere troppo.</div>
      <div class="line marco"><span class="speaker">Marco:</span> Attenzione: a luglio fa <select class="gap" data-answer="caldo"></select> , quindi porta vestiti leggeri!</div>
      <div class="line tom"><span class="speaker">Tom:</span> Davvero? Pensavo che l'Italia fosse fresca, <select class="gap" data-answer="ma"></select> mi sbagliavo!</div>
      <div class="line marco"><span class="speaker">Marco:</span> Allora prenota i biglietti <select class="gap" data-answer="prima"></select> di giugno, i prezzi salgono!</div>
      <div class="line tom"><span class="speaker">Tom:</span> Ho poco tempo libero, <select class="gap" data-answer="quindi"></select> devo organizzare tutto bene. Secondo te, qual è la città <select class="gap" data-answer="migliore"></select> per iniziare?</div>
      <div class="line marco"><span class="speaker">Marco:</span> Milano, ovviamente! Poi ti scrivo tutti i posti da vedere.</div>
      <div style="margin-top:16px;">
        <button class="btn" onclick="checkGaps('rp-card', 'rp-feedback')">Check answers</button>
        <button class="btn secondary" onclick="resetGaps('rp-card', 'rp-feedback')">Try again</button>
      </div>
      <div class="feedback" id="rp-feedback"></div>
    </div>
  </section>

  <nav class="controls">
    <button class="btn secondary" id="prev" onclick="move(-1)" disabled>← Previous</button>
    <div class="dots" id="dots"></div>
    <button class="btn" id="next" onclick="move(1)">Next →</button>
  </nav>
</main>

<footer>Great work! See you at the next lesson. 👋</footer>

<script>
  var WORDS = ["ma","caldo","prima","migliore","economico","settimane","aeroporto","pensando","pianificando","quindi","nord"];

  // ---------- slide navigation ----------
  var current = 0;
  var slides = document.querySelectorAll(".slide");
  var dotsBox = document.getElementById("dots");
  slides.forEach(function (s, i) {
    var d = document.createElement("div");
    d.className = "dot" + (i === 0 ? " on" : "");
    dotsBox.appendChild(d);
  });
  function move(dir) {
    var next = current + dir;
    if (next < 0 || next >= slides.length) return;
    slides[current].classList.remove("active");
    current = next;
    slides[current].classList.add("active");
    document.getElementById("prev").disabled = current === 0;
    document.getElementById("next").disabled = current === slides.length - 1;
    dotsBox.querySelectorAll(".dot").forEach(function (d, i) {
      d.classList.toggle("on", i === current);
    });
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  // ---------- shuffle helper ----------
  function shuffle(arr) {
    var a = arr.slice();
    for (var i = a.length - 1; i > 0; i--) {
      var j = Math.floor(Math.random() * (i + 1));
      var t = a[i]; a[i] = a[j]; a[j] = t;
    }
    return a;
  }

  // ---------- gap exercises (slides 2 and 4) ----------
  document.querySelectorAll(".gap").forEach(function (sel) {
    var opts = ['<option value="">– choose –</option>'];
    shuffle(WORDS).forEach(function (w) {
      opts.push('<option value="' + w + '">' + w + "</option>");
    });
    sel.innerHTML = opts.join("");
  });

  function checkGaps(cardId, fbId) {
    var card = document.getElementById(cardId);
    var fb = document.getElementById(fbId);
    var total = 0, right = 0;
    card.querySelectorAll("select.gap").forEach(function (sel) {
      total++;
      sel.classList.remove("ok", "ko");
      if (sel.value === sel.dataset.answer) { right++; sel.classList.add("ok"); }
      else { sel.classList.add("ko"); }
    });
    fb.classList.remove("good", "bad");
    if (right === total) {
      fb.textContent = "🎉 Perfetto! " + right + "/" + total + " correct. Ben fatto!";
      fb.classList.add("good");
    } else {
      fb.textContent = "You got " + right + "/" + total + ". The green ones are correct – check the red ones and try again!";
      fb.classList.add("bad");
    }
    fb.classList.add("show");
  }

  function resetGaps(cardId, fbId) {
    var card = document.getElementById(cardId);
    document.getElementById(fbId).classList.remove("show", "good", "bad");
    card.querySelectorAll("select.gap").forEach(function (sel) {
      sel.value = "";
      sel.classList.remove("ok", "ko");
    });
  }

  // ---------- matching exercise (slide 3) ----------
  var PAIRS = [
    ["ma", "but"],
    ["caldo", "hot"],
    ["prima", "before / first"],
    ["migliore", "better / best"],
    ["economico", "cheap"],
    ["settimane", "weeks"],
    ["aeroporto", "airport"],
    ["pensando", "thinking"],
    ["pianificando", "planning"],
    ["quindi", "so / therefore"],
    ["nord", "north"]
  ];
  var selIt = null, selEn = null, matched = 0;

  function buildMatch() {
    selIt = null; selEn = null; matched = 0;
    document.getElementById("match-feedback").classList.remove("show", "good", "bad");
    var itBox = document.getElementById("match-it");
    var enBox = document.getElementById("match-en");
    itBox.innerHTML = ""; enBox.innerHTML = "";
    shuffle(PAIRS).forEach(function (p) {
      var el = document.createElement("div");
      el.className = "match-item";
      el.textContent = p[0];
      el.dataset.key = p[0];
      el.onclick = function () { pickIt(el); };
      itBox.appendChild(el);
    });
    shuffle(PAIRS).forEach(function (p) {
      var el = document.createElement("div");
      el.className = "match-item";
      el.textContent = p[1];
      el.dataset.key = p[0];
      el.onclick = function () { pickEn(el); };
      enBox.appendChild(el);
    });
  }

  function pickIt(el) {
    if (el.classList.contains("done")) return;
    itBoxSel("remove");
    selIt = el; el.classList.add("sel");
    tryMatch();
  }
  function itBoxSel(action) {
    document.querySelectorAll("#match-it .match-item.sel").forEach(function (e) { e.classList.remove("sel"); });
  }

  function pickEn(el) {
    if (el.classList.contains("done")) return;
    document.querySelectorAll("#match-en .match-item.sel").forEach(function (e) { e.classList.remove("sel"); });
    selEn = el; el.classList.add("sel");
    tryMatch();
  }

  function tryMatch() {
    if (!selIt || !selEn) return;
    var fb = document.getElementById("match-feedback");
    if (selIt.dataset.key === selEn.dataset.key) {
      selIt.classList.remove("sel"); selEn.classList.remove("sel");
      selIt.classList.add("done"); selEn.classList.add("done");
      selIt.onclick = null; selEn.onclick = null;
      selIt = null; selEn = null;
      matched++;
      if (matched === PAIRS.length) {
        fb.textContent = "🎉 Tutte le coppie sono corrette! Perfect!";
        fb.classList.add("good", "show");
      }
    } else {
      selIt.classList.add("shake"); selEn.classList.add("shake");
      var a = selIt, b = selEn;
      setTimeout(function () {
        a.classList.remove("shake", "sel"); b.classList.remove("shake", "sel");
        selIt = null; selEn = null;
      }, 350);
    }
  }

  buildMatch();
</script>
</body>
</html>
