# tap to score 
<button id="tap">Tap me</button>
<p id="score">Score: 0</p>

<script>
  let score = 0;
  document.getElementById("tap").onclick = function () {
    score++;
    document.getElementById("score").textContent = "Score: " + score;
  };
</script>