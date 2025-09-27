<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Click Me 😏</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      background: linear-gradient(135deg, #ff0080, #7928ca);
      color: white;
      font-family: Arial, sans-serif;
      cursor: pointer;
      text-align: center;
    }
    h1 {
      font-size: 2.5rem;
      animation: pulse 2s infinite;
    }
    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.1); }
      100% { transform: scale(1); }
    }
  </style>
</head>
<body>
  <h1>Click anywhere 👆</h1>
  
  <audio id="rickroll">
    <source src="https://www.myinstants.com/media/sounds/rick-roll.mp3" type="audio/mpeg">
  </audio>

  <script>
    const audio = document.getElementById("rickroll");
    document.body.addEventListener("click", () => {
      audio.play();
    });
  </script>
</body>
</html>
