# han-bday-pages

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy ur day, hann sayaangg ♡</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Playfair+Display:wght@600;700&family=Pacifico&display=swap');

:root {
  --lav: #b9a4ed;
  --pink: #f3a9c5;
  --deep: #7656a8;
  --ink: #59476f;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: 'DM Sans', sans-serif;
  color: var(--ink);
  background: linear-gradient(
    145deg,
    #f9f1ff,
    #fff2f6 52%,
    #f0eaff
  );
  overflow-x: hidden;
}

.stars {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

.star {
  position: absolute;
  color: #b59be9;
  animation: twinkle 2.5s infinite alternate;
}

@keyframes twinkle {
  to {
    opacity: .2;
    transform: scale(.65) rotate(25deg);
  }
}

.container {
  position: relative;
  z-index: 1;
  width: min(760px, 100%);
  margin: auto;
  padding: 35px 18px 55px;
}

.hero {
  text-align: center;
  padding: 35px 8px 22px;
}

.tag {
  display: inline-block;
  padding: 8px 15px;
  border: 1px solid #e8dafa;
  background: #ffffff9c;
  border-radius: 50px;
  color: var(--deep);
  font-size: .75rem;
  letter-spacing: 1.6px;
  font-weight: 700;
}

h1 {
  font: 700 clamp(2.5rem, 9vw, 4.7rem)/1.12 'Playfair Display', serif;
  color: var(--deep);
  margin: 22px 0 12px;
}

h1 em {
  display: block;
  font: 400 .67em Pacifico, cursive;
  color: #df82ad;
  margin-top: 13px;
}

.hero p {
  max-width: 470px;
  margin: auto;
  line-height: 1.8;
  color: #806e91;
}

.card {
  background: #ffffffb8;
  border: 1px solid #fff;
  border-radius: 28px;
  padding: clamp(22px, 5vw, 34px);
  margin: 18px 0;
  box-shadow: 0 18px 55px #8f72b51c;
  backdrop-filter: blur(10px);
}

.center {
  text-align: center;
}

.section-title {
  color: var(--deep);
  font-weight: 700;
  font-size: 1.12rem;
  margin: 0 0 8px;
}

.small {
  font-size: .92rem;
  line-height: 1.8;
  color: #8c789d;
}

button {
  border: 0;
  border-radius: 50px;
  padding: 13px 21px;
  background: linear-gradient(120deg, #b9a4ed, #ed9fc1);
  color: white;
  font: 700 .94rem 'DM Sans', sans-serif;
  cursor: pointer;
  box-shadow: 0 8px 18px #b59be94d;
  transition: .2s;
}

button:hover {
  transform: translateY(-3px);
  filter: saturate(1.1);
}

.gift {
  font-size: 6rem;
  display: inline-block;
  cursor: pointer;
  filter: drop-shadow(0 10px 10px #bda6d655);
  animation: float 2.5s ease-in-out infinite;
}

@keyframes float {
  50% {
    transform: translateY(-10px) rotate(3deg);
  }
}

.hidden {
  display: none !important;
}

.note {
  background: #fff8fc;
  border: 1px dashed #d8bce9;
  border-radius: 20px;
  padding: 22px;
  line-height: 1.9;
  text-align: left;
  margin-top: 20px;
  white-space: pre-line;
}

.note strong {
  color: var(--deep);
}

.memory-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin: 18px 0;
}

.memory {
  min-height: 95px;
  border-radius: 17px;
  background: linear-gradient(145deg, #f8e8f3, #eee8ff);
  display: grid;
  place-items: center;
  font-size: 2rem;
  border: 1px solid white;
}

.memory span {
  font-size: .7rem;
  color: #806e91;
  display: block;
  margin-top: 4px;
}

.divider {
  color: #c5a9df;
  letter-spacing: 8px;
  margin: 18px;
}

footer {
  text-align: center;
  color: #a18eaf;
  font-size: .78rem;
  margin-top: 24px;
}

.heart {
  position: fixed;
  bottom: -35px;
  pointer-events: none;
  animation: rise 8s linear forwards;
  z-index: 3;
}

@keyframes rise {
  to {
    transform: translateY(-110vh) rotate(30deg);
    opacity: 0;
  }
}

@media(max-width:450px) {
  .memory-grid {
    grid-template-columns: 1fr 1fr;
  }

  .memory:last-child {
    grid-column: span 2;
  }
}
</style>
</head>

<body>

<div class="stars" id="stars"></div>

<main class="container">

<header class="hero">

  <div class="tag">
    A DAY MADE JUST FOR YOU ✧
  </div>

  <h1>
    happy ur day
    <em>hann sayaangg ♡</em>
  </h1>

  <p>
    Today is all about you. Jadi, siap-siap yaa...
    ada sedikit kejutan yang udah disiapin khusus
    buat kamu. 🌷
  </p>

</header>

<!-- HADIAH -->
<section class="card center" id="giftCard">

  <p class="section-title">
    ✦ your little present ✦
  </p>

  <p class="small">
    Katanya, hadiah paling manis harus dibuka pelan-pelan...
  </p>

  <div class="gift" id="gift"
       role="button" tabindex="0">
    🎁
  </div>

  <br>

  <button id="openGift">
    unwrap your gift ♡
  </button>

  <div id="giftResult" class="hidden">

    <div class="divider">✧ ♡ ✧</div>

    <p class="small">
      SURPRISEEE! Ini bukan hadiah biasa,
      tapi satu halaman kecil yang isinya
      doa-doa baik buat kamu. 💌
    </p>

    <button id="toWish">
      lihat birthday wishes →
    </button>

  </div>

</section>

<!-- BIRTHDAY WISHES -->
<section class="card hidden" id="wishes">

  <p class="section-title center">
    a few wishes for you 🌙
  </p>

  <p class="small center">
    Ada tiga hal yang semoga selalu
    menyertai langkahmu.
  </p>

  <div class="memory-grid">

    <div class="memory">
      🌷
      <span>happiness</span>
    </div>

    <div class="memory">
      🕊️
      <span>peace</span>
    </div>

    <div class="memory">
      ✨
      <span>good things</span>
    </div>

  </div>

  <div class="note">

    <strong>Dear hann sayaangg,</strong>

    Semoga umur baru ini membawa lebih banyak
    alasan untuk tersenyum. Semoga semua yang
    sedang kamu perjuangkan diberi jalan terbaik,
    semua doa baikmu perlahan menjadi nyata,
    dan kamu selalu dikelilingi orang-orang
    yang tulus menyayangimu.

    Jangan lupa untuk bangga sama diri sendiri,
    ya. Kamu sudah melewati banyak hal sampai
    bisa ada di titik ini.

    Nggak harus selalu sempurna,
    nggak harus selalu kuat.

    Take your time, enjoy your journey,
    and keep shining in your own way. ♡

  </div>

  <div class="center" style="margin-top:20px">

    <button id="toSecret">
      ada satu pesan lagi... →

    </button>

  </div>

</section>

<!-- PESAN RAHASIA -->
<section class="card center hidden" id="secret">

  <div style="font-size:3rem">
    💌
  </div>

  <p class="section-title">
    one last thing...
  </p>

  <p class="small">
    Sebelum halaman ini berakhir,
    ada satu pesan yang cuma boleh
    dibuka sama kamu.
  </p>

  <button id="openSecret">
    open my little message ♡
  </button>

  <div id="secretNote" class="note hidden">

    <strong>
      HAPPY BIRTHDAY, HANN SAYAANGGG! 🥹💗
    </strong>

    I hope this new chapter treats you gently.

    Semoga hari-harimu dipenuhi hal sederhana
    yang bikin bahagia, tawa yang tulus,
    dan kejutan-kejutan baik yang nggak disangka.

    Kalau nanti ada hari yang terasa berat,
    ingat kalau kamu nggak harus menghadapi
    semuanya dengan buru-buru.

    Pelan-pelan aja, satu langkah dalam satu waktu.

    You deserve kindness, patience,
    and all the beautiful things life can offer.

    Thank you for being you.

    Semoga hari ini kamu merasa spesial,
    karena memang kamu sepantas itu
    untuk dirayakan.

    Once again, happy ur day hann sayaangg.

    Sending you the warmest hug,
    a pocket full of stars,
    and endless good wishes. 🌙🌷

    <strong>
      with love, always ♡
    </strong>

  </div>

  <div id="restartWrap" class="hidden"
       style="margin-top:20px">

    <button id="restart">
      replay the surprise ↻
    </button>

  </div>

</section>

<footer>
  made with love, just for hann sayaangg ♡
</footer>

</main>

<script>

// MEMBUAT BINTANG
for (let i = 0; i < 55; i++) {

  let s = document.createElement('span');

  s.className = 'star';

  s.textContent = ['✦', '✧', '·', '⋆'][
    Math.floor(Math.random() * 4)
  ];

  s.style.left = Math.random() * 100 + '%';
  s.style.top = Math.random() * 100 + '%';

  s.style.fontSize =
    (10 + Math.random() * 17) + 'px';

  s.style.animationDelay =
    Math.random() * 3 + 's';

  document.getElementById('stars').appendChild(s);
}


// ANIMASI HATI
function hearts() {

  let h = document.createElement('span');

  h.className = 'heart';

  h.textContent = ['♡', '💗', '✧', '🌷'][
    Math.floor(Math.random() * 4)
  ];

  h.style.left = Math.random() * 100 + 'vw';

  h.style.fontSize =
    (16 + Math.random() * 18) + 'px';

  document.body.appendChild(h);

  setTimeout(() => h.remove(), 8500);
}

setInterval(hearts, 700);


// HADIAH INTERAKTIF
function openGift() {

  document.getElementById('gift').textContent = '💝';

  document.getElementById('giftResult')
    .classList.remove('hidden');

  document.getElementById('openGift')
    .classList.add('hidden');

  for (let i = 0; i < 12; i++) {
    setTimeout(hearts, i * 100);
  }

}

document.getElementById('openGift')
  .onclick = openGift;

document.getElementById('gift')
  .onclick = openGift;

document.getElementById('gift')
  .onkeydown = e => {

    if (e.key === 'Enter' || e.key === ' ') {

      e.preventDefault();
      openGift();

    }

  };


// PINDAH SECTION
function reveal(id) {

  document.getElementById(id)
    .classList.remove('hidden');

  document.getElementById(id)
    .scrollIntoView({
      behavior: 'smooth',
      block: 'center'
    });

}

document.getElementById('toWish')
  .onclick = () => reveal('wishes');

document.getElementById('toSecret')
  .onclick = () => reveal('secret');


// PESAN RAHASIA
document.getElementById('openSecret')
  .onclick = () => {

    document.getElementById('secretNote')
      .classList.remove('hidden');

    document.getElementById('restartWrap')
      .classList.remove('hidden');

    document.getElementById('openSecret')
      .classList.add('hidden');

    for (let i = 0; i < 30; i++) {
      setTimeout(hearts, i * 80);
    }

  };


// ULANG WEBSITE
document.getElementById('restart')
  .onclick = () => {

    ['wishes', 'secret'].forEach(id => {
      document.getElementById(id)
        .classList.add('hidden');
    });

    document.getElementById('gift')
      .textContent = '🎁';

    document.getElementById('giftResult')
      .classList.add('hidden');

    document.getElementById('openGift')
      .classList.remove('hidden');

    document.getElementById('secretNote')
      .classList.add('hidden');

    document.getElementById('restartWrap')
      .classList.add('hidden');

    document.getElementById('openSecret')
      .classList.remove('hidden');

    window.scrollTo({
      top: 0,
      behavior: 'smooth'
    });

  };

</script>

</body>
</html>
