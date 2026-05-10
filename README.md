<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Website</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Poppins',sans-serif;
}

body{
  background:#0f0f0f;
  color:white;
  overflow-x:hidden;
}

header{
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  flex-direction:column;
  text-align:center;
  background:linear-gradient(135deg,#111,#1d1d1d,#ff7b00);
}

header h1{
  font-size:60px;
  margin-bottom:10px;
}

header p{
  font-size:20px;
  opacity:0.8;
}

.btn{
  margin-top:25px;
  padding:14px 30px;
  border:none;
  border-radius:30px;
  background:#ff7b00;
  color:white;
  font-size:18px;
  cursor:pointer;
  transition:0.3s;
}

.btn:hover{
  transform:scale(1.1);
  background:#ff9500;
}

section{
  padding:80px 10%;
}

.cards{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:20px;
}

.card{
  background:#1b1b1b;
  padding:30px;
  border-radius:20px;
  transition:0.3s;
}

.card:hover{
  transform:translateY(-10px);
  box-shadow:0 0 20px rgba(255,123,0,0.4);
}

.card h2{
  margin-bottom:10px;
  color:#ff7b00;
}

footer{
  text-align:center;
  padding:30px;
  background:#111;
  opacity:0.8;
}

img.profile{
  width:140px;
  height:140px;
  border-radius:50%;
  object-fit:cover;
  margin-bottom:20px;
  border:4px solid #ff7b00;
}
</style>
</head>
<body>

<header>
  <img src="https://picsum.photos/300" class="profile">
  <h1>Welcome</h1>
  <p>Modern Personal Website</p>
  <button class="btn" onclick="showMessage()">Explore</button>
</header>

<section>
  <h1 style="text-align:center;margin-bottom:40px;">Features</h1>

  <div class="cards">

    <div class="card">
      <h2>Fast</h2>
      <p>Lightweight and mobile friendly website design.</p>
    </div>

    <div class="card">
      <h2>Modern</h2>
      <p>Orange stylish UI with smooth animations.</p>
    </div>

    <div class="card">
      <h2>Responsive</h2>
      <p>Works perfectly on Android, iPhone, tablets and PC.</p>
    </div>

  </div>
</section>

<footer>
  © 2026 My Website
</footer>

<script>
function showMessage(){
  alert('Welcome to your website!');
}
</script>

</body>
</html>
