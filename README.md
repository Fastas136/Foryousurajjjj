<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Suraj 🌷</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(#fdeff2, #fff);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Georgia', serif;
      overflow: hidden;
    }

    /* 🌸 Falling petals */
    .petal {
      position: fixed;
      top: -10%;
      font-size: 22px;
      animation: fall linear infinite;
      opacity: 0.8;
      pointer-events: none;
    }

    @keyframes fall {
      0% { transform: translateY(0) rotate(0deg); }
      100% { transform: translateY(110vh) rotate(360deg); }
    }

    .card {
      background: white;
      padding: 40px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.1);
      max-width: 420px;
      z-index: 2;
      animation: fadeIn 1s ease;
    }

    h1 {
      color: #e75480;
      margin-bottom: 15px;
    }

    p {
      color: #555;
      font-size: 18px;
      line-height: 1.6;
    }

    .step {
      font-size: 22px;
      margin: 25px 0;
    }

    button {
      margin-top: 15px;
      padding: 10px 28px;
      font-size: 16px;
      border: none;
      border-radius: 20px;
      cursor: pointer;
    }

    .yes {
      background: #e75480;
      color: white;
    }

    .no {
      background: #ccc;
      color: #333;
      position: absolute;
    }

    .bouquet {
      font-size: 44px;
      line-height: 1.4;
      animation: bloom 2s infinite alternate;
      margin: 20px 0;
    }

    .signature {
      margin-top: 25px;
      font-style: italic;
      color: #888;
    }

    @keyframes bloom {
      from { transform: scale(1); }
      to { transform: scale(1.2); }
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(15px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <div class="card" id="content">
    <h1>Hi Suraj 🌸</h1>
    <p>Do you want some flowers?</p>

    <button class="yes" onclick="startSteps()">Yes 💐</button>
    <button class="no" id="noBtn">No 🙈</button>
  </div>

  <script>
    /* 🌸 Create falling petals */
    const petals = ["🌸","🌷","🌼","🌺"];
    for (let i = 0; i < 30; i++) {
      const petal = document.createElement("div");
      petal.className = "petal";
      petal.innerText = petals[Math.floor(Math.random() * petals.length)];
      petal.style.left = Math.random() * 100 + "vw";
      petal.style.animationDuration = 6 + Math.random() * 6 + "s";
      petal.style.fontSize = 16 + Math.random() * 16 + "px";
      document.body.appendChild(petal);
    }

    /* 🙈 Runaway No button */
    const noBtn = document.getElementById("noBtn");
    noBtn.addEventListener("mouseover", () => {
      const x = Math.random() * 260 - 130;
      const y = Math.random() * 260 - 130;
      noBtn.style.transform = `translate(${x}px, ${y}px)`;
    });

    /* 💐 Step logic */
    let step = 0;

    function startSteps() {
      step = 1;
      showStep();
    }

    function showStep() {
      const c = document.getElementById("content");

      const steps = [
        "Step 1: Take a calm breath 🌿",
        "Step 2: Relax your shoulders ✨",
        "Step 3: Smile just a little 😊",
        "Step 4: Think of something that makes you happy 🌈",
        "Step 5: Remember you matter 💖",
        "Step 6: Get ready for something made just for you 🌸",
        "Step 7: Open your bouquet 💐"
      ];

      if (step <= 7) {
        c.innerHTML = `
          <h1>Almost there 🌷</h1>
          <div class="step">${steps[step - 1]}</div>
          <button class="yes" onclick="nextStep()">
            ${step === 7 ? "Open 💖" : "Next ➡️"}
          </button>
        `;
      }
    }

    function nextStep() {
      if (step === 7) {
        showBouquet();
      } else {
        step++;
        showStep();
      }
    }

    function showBouquet() {
      document.getElementById("content").innerHTML = `
        <h1>For You, Suraj 🌷</h1>

        <div class="bouquet">
          🌸 🌷 🌼 🌹 🌺<br>
          🌷 🌸 🌹 🌼 🌺<br>
          🌼 🌺 🌸 🌷 🌹
        </div>

        <p>
          These flowers may be virtual,<br>
          but the thought behind them is real.<br><br>

          I wanted to remind you that you’re appreciated,
          valued, and capable of brightening days —
          sometimes without even realizing it.<br><br>

          Whenever things feel heavy,
          I hope this little bouquet reminds you
          that someone took time just to make you smile 🌼
        </p>

        <div class="signature">— Tejas</div>
      `;
    }
  </script>

</body>
</html>
