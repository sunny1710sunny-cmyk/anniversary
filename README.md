# anniversary
index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Anniversary ❤️</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  text-align: center;
  background: linear-gradient(to right, #ff758c, #ff7eb3);
  color: white;
}

h1 {
  margin-top: 40px;
  font-size: 28px;
}

p {
  font-size: 18px;
}

.cake {
  font-size: 90px;
  margin-top: 30px;
}

#flame {
  font-size: 35px;
}

button {
  padding: 12px 20px;
  font-size: 18px;
  border: none;
  border-radius: 10px;
  background: white;
  color: #ff4d6d;
  margin-top: 20px;
  cursor: pointer;
}

.message {
  display: none;
  font-size: 22px;
  margin-top: 25px;
}
</style>
</head>

<body>

<h1>💖 Happy Anniversary My Love 💖</h1>

<p>Tap below & blow candles 🎂💨</p>

<div class="cake">
  🎂 <br>
  <span id="flame">🕯️🕯️🕯️</span>
</div>

<button onclick="startMic()">Start 🎤</button>

<div class="message" id="msg">
  ❤️ You blew away my heart ❤️ <br>
  Forever yours 💕
</div>

<script>
let started = false;

async function startMic() {
  if (started) return;
  started = true;

  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    const audioContext = new (window.AudioContext || window.webkitAudioContext)();
    const mic = audioContext.createMediaStreamSource(stream);
    const analyser = audioContext.createAnalyser();

    mic.connect(analyser);
    analyser.fftSize = 256;

    const dataArray = new Uint8Array(analyser.frequencyBinCount);

    function detect() {
      analyser.getByteFrequencyData(dataArray);

      let volume = dataArray.reduce((a, b) => a + b) / dataArray.length;

      if (volume > 75) {
        blowCandles();
      }

      requestAnimationFrame(detect);
    }

    detect();

  } catch (err) {
    alert("Please allow microphone 🎤");
  }
}

function blowCandles() {
  document.getElementById("flame").innerHTML = "💨💨💨";
  document.getElementById("msg").style.display = "block";
}
</script>

</body>
</html>