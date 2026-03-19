<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Lumora – Smart Focus Lampe</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, sans-serif;
      background: #000;
      color: #fff;
    }

    /* HERO */
    header {
      height: 200vh;
      position: relative;
    }

    .hero-container {
      position: sticky;
      top: 0;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .hero-text {
      position: absolute;
      font-size: 10vw;
      font-weight: bold;
      text-shadow: 0 0 30px rgba(255,255,255,0.4);
    }

    .hero-img {
      position: absolute;
      width: 320px;
      opacity: 0;
      transform: scale(0.5);
      filter: drop-shadow(0 0 30px rgba(255,255,255,0.4));
    }

    section {
      padding: 80px 20px;
      text-align: center;
    }

    h2 {
      margin-bottom: 20px;
    }

    p {
      margin: 10px 0;
    }

    .price {
      font-size: 2em;
      margin-top: 10px;
    }

    .price.big {
      font-size: 2.5em;
    }

    .btn {
      display: inline-block;
      margin-top: 20px;
      background: #007BFF;
      padding: 15px 30px;
      color: white;
      text-decoration: none;
      border-radius: 5px;
    }

    .box {
      background: #111;
      margin: 30px auto;
      padding: 40px;
      width: 80%;
      border-radius: 15px;
    }

    .shop {
      background: #111;
    }

    .product-img {
      width: 250px;
      margin: 20px 0;
      border-radius: 10px;
    }

    .buy-btn {
      margin-top: 20px;
      background: green;
      color: white;
      padding: 15px 30px;
      border: none;
      border-radius: 5px;
      font-size: 1.2em;
    }

    footer {
      padding: 30px;
      text-align: center;
      border-top: 1px solid #222;
    }
  </style>
</head>

<body>

<!-- HERO -->
<header id="hero">
  <div class="hero-container">
    <div class="hero-text" id="text">Lumora</div>
    <img src="IMG_6578.PNG" id="lamp" class="hero-img" alt="Lampe">
  </div>
</header>

<!-- PRODUKT -->
<section>
  <h2>Die Smart Focus Lampe</h2>
  <p>Mehr Konzentration. Bessere Noten. Weniger Ablenkung.</p>
  <h3 class="price">59,99€</h3>
  <a class="btn" href="#buy">Jetzt kaufen</a>
</section>

<!-- FEATURES -->
<section class="box">
  <h2>🔥 Features</h2>
  <p>🧠 Fokus-Timer (Pomodoro)</p>
  <p>📱 App-Steuerung</p>
  <p>💡 Anpassbares Licht</p>
</section>

<!-- KAUFSEITE -->
<section id="buy" class="shop">
  <h2>Lumora Smart Focus Lampe</h2>

  <img src="IMG_6578.PNG" class="product-img">

  <h3 class="price big">59,99€</h3>

  <p>✔ Kostenloser Versand</p>
  <p>✔ 30 Tage Rückgaberecht</p>
  <p>✔ Lieferung in 2–4 Tagen</p>

  <button class="buy-btn">Jetzt bezahlen</button>
</section>

<footer>
  <p>© 2026 Lumora</p>
</footer>

<script>
  const text = document.getElementById("text");
  const lamp = document.getElementById("lamp");
  const hero = document.getElementById("hero");

  window.addEventListener("scroll", () => {
    let scroll = window.scrollY;
    let max = hero.offsetHeight;

    let progress = scroll / max;

    if (progress > 1) progress = 1;

    text.style.opacity = 1 - progress;
    text.style.transform = "scale(" + (1 - progress * 0.5) + ")";

    lamp.style.opacity = progress;
    lamp.style.transform = "scale(" + (0.5 + progress * 0.5) + ")";
  });
</script>

</body>
</html>
