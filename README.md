<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cristiano Ronaldo | GOAT</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#0d0d0d;
color:white;
overflow-x:hidden;
}

.hero{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
background:
linear-gradient(rgba(0,0,0,.7),rgba(0,0,0,.7)),
url("https://images.unsplash.com/photo-1517466787929-bc90951d0974");
background-size:cover;
background-position:center;
}

.hero h1{
font-size:4rem;
color:gold;
}

.hero p{
font-size:1.3rem;
max-width:700px;
margin-top:15px;
}

.btn{
margin-top:25px;
padding:15px 30px;
background:gold;
color:black;
text-decoration:none;
border-radius:30px;
font-weight:bold;
}

section{
padding:80px 10%;
}

h2{
text-align:center;
color:gold;
margin-bottom:40px;
font-size:2.5rem;
}

.about{
max-width:900px;
margin:auto;
text-align:center;
line-height:1.8;
}

.trophies{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.card{
background:#1a1a1a;
padding:25px;
border-radius:15px;
transition:.3s;
border:2px solid transparent;
}

.card:hover{
transform:translateY(-8px);
border-color:gold;
}

.card h3{
color:gold;
margin-bottom:10px;
}

.stats{
display:flex;
justify-content:center;
gap:30px;
flex-wrap:wrap;
}

.stat{
background:#1a1a1a;
padding:25px;
border-radius:15px;
text-align:center;
width:200px;
}

.stat h3{
font-size:2rem;
color:gold;
}

.watermark{
position:fixed;
bottom:10px;
right:10px;
opacity:.3;
font-weight:bold;
font-size:14px;
pointer-events:none;
}

footer{
text-align:center;
padding:30px;
background:#111;
}
</style>
</head>
<body>

<div class="hero">
<h1>CRISTIANO RONALDO</h1>
<p>The legendary Portuguese footballer known as CR7. One of the greatest players in football history.</p>
<a href="#trophies" class="btn">View Trophy Cabinet</a>
</div>

<section>
<h2>About Ronaldo</h2>
<div class="about">
Cristiano Ronaldo dos Santos Aveiro was born on February 5, 1985 in Madeira, Portugal.
He has played for Sporting CP, Manchester United, Real Madrid, Juventus, Al Nassr,
and the Portuguese National Team. Ronaldo is known for his incredible goalscoring,
athleticism, leadership, and unmatched dedication to football.
</div>
</section>

<section>
<h2>Career Stats</h2>
<div class="stats">
<div class="stat">
<h3>900+</h3>
<p>Goals</p>
</div>

<div class="stat">
<h3>200+</h3>
<p>International Caps</p>
</div>

<div class="stat">
<h3>5</h3>
<p>Ballon d'Or</p>
</div>

<div class="stat">
<h3>5</h3>
<p>Champions Leagues</p>
</div>
</div>
</section>

<section id="trophies">
<h2>Trophy Cabinet 🏆</h2>

<div class="trophies">

<div class="card">
<h3>UEFA Champions League</h3>
<p>5 Titles</p>
</div>

<div class="card">
<h3>Premier League</h3>
<p>3 Titles</p>
</div>

<div class="card">
<h3>La Liga</h3>
<p>2 Titles</p>
</div>

<div class="card">
<h3>Serie A</h3>
<p>2 Titles</p>
</div>

<div class="card">
<h3>FIFA Club World Cup</h3>
<p>4 Titles</p>
</div>

<div class="card">
<h3>UEFA Euro</h3>
<p>2016 Champion</p>
</div>

<div class="card">
<h3>UEFA Nations League</h3>
<p>2 Titles</p>
</div>

<div class="card">
<h3>Ballon d'Or</h3>
<p>5 Awards</p>
</div>

<div class="card">
<h3>European Golden Shoe</h3>
<p>4 Awards</p>
</div>

<div class="card">
<h3>Domestic Cups & Super Cups</h3>
<p>Multiple Titles</p>
</div>

</div>
</section>

<footer>
Cristiano Ronaldo Fan Website ⚽🐐
</footer>

<div class="watermark">
Made by soulsvxyp
</div>

</body>
</html>
