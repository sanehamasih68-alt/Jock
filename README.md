<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Trend Analyzer Website</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #eef2f3;
    padding: 0;
    margin: 0;
  }
  header {
    background: #111;
    color: #fff;
    padding: 20px;
    text-align: center;
    font-size: 24px;
  }
  .container {
    max-width: 500px;
    margin: 40px auto;
    background: #fff;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
  }
  input {
    width: 100%;
    padding: 12px;
    border-radius: 8px;
    border: 1px solid #aaa;
    margin-top: 10px;
  }
  button {
    width: 100%;
    padding: 12px;
    background: #111;
    border: none;
    border-radius: 8px;
    margin-top: 15px;
    color: white;
    font-size: 16px;
    cursor: pointer;
  }
  button:hover { background: #333; }
  .result {
    margin-top: 20px;
    background: #f7f7f7;
    padding: 15px;
    border-radius: 8px;
    font-weight: bold;
    min-height: 40px;
  }
</style>
  <style>
    body.dark { background:#222; color:#fff; }
    body.dark .card{ background:#333; color:#fff; }
  </style>
</head>
<body>
<header>Trend Analyzer Website</header>
<div class="container">
  <h3>Enter Numbers (comma separated)</h3>
  <input id="nums" placeholder="Example: 4,9,0,2,8" />
  <button onclick="analyze()">Analyze Trend</button>
  <div id="result" class="result"></div>
</div>

<script>
function analyze(){
  let text = document.getElementById("nums").value;
  if(!text){
    document.getElementById("result").innerHTML = "Please enter some values.";
    return;
  }
  let arr = text.split(',').map(v => parseInt(v.trim()));
  if(arr.some(isNaN)){
    document.getElementById("result").innerHTML = "Invalid number format!";
    return;
  }
  let last = arr[arr.length - 1];
  let bigCount = arr.filter(n => n >= 5).length;
  let smallCount = arr.filter(n => n < 5).length;

  let message = `Big: ${bigCount} | Small: ${smallCount}<br>`;

  if(last >= 5)
    message += "Last digit BIG tha → Next SMALL ki probability zyada ho sakti hai (trend-break logic).";
  else
    message += "Last digit SMALL tha → Next BIG ki probability zyada ho sakti hai (alternate logic).";

  document.getElementById("result").innerHTML = message;
}
</script>
  <script>
    // Dark mode toggle
    const toggleBtn = document.createElement('button');
    toggleBtn.textContent = 'Toggle Dark Mode';
    toggleBtn.className = 'btn'
    document.body.prepend(toggleBtn);
    toggleBtn.onclick = () => document.body.classList.toggle('dark');

    // History feature
    const historyDiv = document.createElement('div');
    historyDiv.innerHTML = '<h3>History</h3><ul id="hist"></ul>';
    document.body.appendChild(historyDiv);

    const histEl = document.getElementById('hist');
    function addHistory(val){
      const li = document.createElement('li');
      li.textContent = val;
      histEl.appendChild(li);
    }

    // Auto suggestion
    const input = document.querySelector('.predict-input');
    const suggestion = document.createElement('div');
    suggestion.style.marginTop='5px';
    document.querySelector('.card').appendChild(suggestion);
    input.addEventListener('input',()=>{
      suggestion.textContent = 'Suggestion: ' + (parseInt(input.value||0)+1);
    });

    // Hook history with predict button
    document.querySelector('.btn').addEventListener('click',()=>{
      const val = input.value;
      if(val) addHistory(val);
    });
  </script>
  <script>
    /* --- Trend Chart (simple line chart using Canvas) --- */
    const chartCanvas = document.createElement('canvas');
    chartCanvas.width = 300;
    chartCanvas.height = 120;
    document.body.appendChild(chartCanvas);
    const ctx = chartCanvas.getContext('2d');
    let trendData = [];

    function drawChart() {
      ctx.clearRect(0,0,300,120);
      if(trendData.length < 2) return;
      ctx.beginPath();
      ctx.moveTo(0, 120 - trendData[0]);
      for(let i=1;i<trendData.length;i++){
        ctx.lineTo(i*(300/(trendData.length-1)), 120 - trendData[i]);
      }
      ctx.stroke();
    }

    /* --- Probability Meter --- */
    const probBox = document.createElement('div');
    probBox.style.marginTop='10px';
    probBox.textContent = 'Probability: --%';
    document.body.appendChild(probBox);

    function updateProbability(val){
      const p = Math.min(100, Math.max(0, (val % 10) * 10));
      probBox.textContent = 'Probability: ' + p + '%';
    }

    /* --- Smart Pattern Detector --- */
    const patternBox = document.createElement('div');
    patternBox.style.marginTop='10px';
    patternBox.textContent = 'Pattern: None';
    document.body.appendChild(patternBox);

    function detectPattern(){
      if(trendData.length < 3) return 'Not enough data';
      const last = trendData.slice(-3);
      if(last[2] > last[1] && last[1] > last[0]) return 'Rising trend';
      if(last[2] < last[1] && last[1] < last[0]) return 'Falling trend';
      return 'Mixed pattern';
    }

    /* --- Auto Refresh Mode --- */
    let autoRefresh = false;
    setInterval(()=>{
      if(autoRefresh){ drawChart(); }
    }, 2000);

    const autoBtn = document.createElement('button');
    autoBtn.textContent = 'Toggle Auto Refresh';
    autoBtn.className='btn';
    document.body.appendChild(autoBtn);
    autoBtn.onclick = ()=> autoRefresh = !autoRefresh;

    /* --- Sound Alerts --- */
    const alertSound = new Audio();
    alertSound.src = 'data:audio/wav;base64,UklGRiQAAABXQVZFZm10IBAAAAABAAEAESsAACJWAAACABAAZGF0YQAAAAA=';

    function playBeep(){ alertSound.play(); }

    /* --- Hook into existing Predict button --- */
    const input = document.querySelector('.predict-input');
    const mainBtn = document.querySelector('.btn');
    mainBtn.addEventListener('click',()=>{
      const val = parseInt(input.value||0);
      trendData.push(val);
      if(trendData.length > 30) trendData.shift();
      drawChart();
      updateProbability(val);
      patternBox.textContent = 'Pattern: ' + detectPattern();
      playBeep();
    });
  </script>
</body>
</html>
