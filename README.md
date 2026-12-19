
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Tamanna Pondatti ❤️</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #ffb6c1, #ffe4e1);
  text-align: center;
  color: #9c174d;
  padding: 25px 15px;
}

.container {
  background: white;
  max-width: 450px;
  margin: 60px auto;
  padding: 30px 20px;
  border-radius: 25px;
  box-shadow: 0 5px 20px #e88aa0;
}

h1 {
  color: #e91e63;
}

.heart {
  font-size: 65px;
  animation: beat 1s infinite;
}

@keyframes beat {
  50% { transform: scale(1.2); }
}

p {
  font-size: 18px;
  line-height: 1.7;
}

button {
  background: #e91e63;
  color: white;
  border: none;
  border-radius: 25px;
  padding: 14px 25px;
  font-size: 17px;
  margin-top: 15px;
}

#message {
  display: none;
  font-weight: bold;
  margin-top: 20px;
}
</style>
</head>

<body>

<div class="container">

  <div class="heart">❤️</div>

  <h1>My Tamanna Pondatti</h1>

  <h3>Welcome to My Little Love World 💗</h3>

  <p>
    Every day you become more special to me.
    You bring happiness into my life.
  </p>

  <p>
    I want to create beautiful memories
    with you every day. 🥰
  </p>

  <button onclick="showLove()">
    Open My Heart ❤️
  </button>

  <p id="message">
    I LOVE YOU SO MUCH, TAMANNA! ❤️<br>
    You are my favourite person! 💕
  </p>

</div>

<script>
function showLove() {
  document.getElementById("message").style.display = "block";
}
</script>

</body>
</html>

