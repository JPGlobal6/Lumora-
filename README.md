# Lumora-<!DOCTYPE html>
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
      overflow: hidden;
    }

    .hero-text {
      position: absolute;
      font-size: 10vw;
      font-weight: bold;
      color: #fff;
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
      font-size: 2em;
    }

    p {
      margin: 10px 0;
      font-size: 1.1em;
    }

    .btn {
      background: #007BFF;
      color: #fff;
      padding: 15px 30px;
      border-radius: 5px;
      text-decoration: none;
      display: inline-block;
      margin-top: 20px;
      transition: 0.3s;
    }

    .btn:hover {
      background: #0056b3;
    }

    .box {
      background: #111;
      margin: 30px auto;
      padding: 40px;
      width: 80%;
      border-radius: 15px;
      box-shadow: 0 0 20px rgba(255,255,255,0.05);
    }

    video {
      max-width: 400px;
      border-radius: 10px;
      margin-top: 20px;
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
  <a class="btn" href="#">Jetzt kaufen – 39,99€</a>
</section>

<!-- FEATURES -->
<section class="box">
  <h2>🔥 Features</h2>
  <p>🧠 Fokus-Timer (Pomodoro)</p>
  <p>🗣️ Sprachsteuerung (Alexa, Siri, Google Assistant)</p>
  <p>📱 App-Steuerung</p>
  <p>💡 Anpassbares Licht</p>
</section>

<!-- WHY -->
<section class="box">
  <h2>🎯 Warum Lumora?</h2>
  <p>✔ Mehr Fokus beim Lernen</p>
  <p>✔ Strukturierter Tagesablauf</p>
  <p>✔ Weniger Ablenkung</p>
</section>

<!-- VIDEO -->
<section class="box">
  <h2>🎬 Demo-Video</h2>
  <video controls>
    <source src="demo.mp4" type="video/mp4">
    Dein Browser unterstützt das Video nicht.
  </video>
</section>

<!-- REVIEW -->
<section class="box">
  <h2>⭐ Kundenmeinung</h2>
  <p>„Seit ich Lumora nutze, bin ich viel konzentrierter und schreibe bessere Noten!“</p>
</section>

<footer>
  <p>©️ 2026 Lumora</p>
</footer>

<!-- SCRIPT -->
<script>
  const text = document.getElementById("text");
  const lamp = document.getElementById("lamp");
  const hero = document.getElementById("hero");

  window.addEventListener("scroll", () => {
    let scroll = window.scrollY;
    let max = hero.offsetHeight;

    let progress = scroll / max;

    if (progress > 1) progress = 1;

    // TEXT verschwindet
    text.style.opacity = 1 - progress;
    text.style.transform = "scale(" + (1 - progress * 0.5) + ")";

    // LAMPE erscheint
    lamp.style.opacity = progress;
    lamp.style.transform = "scale(" + (0.5 + progress * 0.5) + ")";
  });
</script>

</body>
</html>
