<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Mandalorian Craft</title>

<style>
body{
background:#111;
color:white;
text-align:center;
font-family:Arial;
}

button{
font-size:18px;
padding:10px;
margin:10px;
}

#game{
margin-top:20px;
}
</style>

</head>

<body>

<h1>Mandalorian Craft</h1>
<p>Eres un Mandaloriano. Mina Beskar y derrota mobs.</p>

<div id="game">

<button onclick="minar()">⛏️ Minar Beskar</button>
<button onclick="pelear()">⚔️ Pelear con mob</button>

<h2 id="beskar">Beskar: 0</h2>
<h2 id="vida">Vida: 100</h2>
<h2 id="enemigos">Enemigos derrotados: 0</h2>

</div>

<script>

let beskar = 0;
let vida = 100;
let enemigos = 0;

function minar(){
let encontrado = Math.floor(Math.random()*5)+1;

beskar += encontrado;

document.getElementById("beskar").innerText =
"Beskar: " + beskar;
}

function pelear(){

let daño = Math.floor(Math.random()*20);

vida -= daño;

if(vida <= 0){
alert("Perdiste! Los mobs te derrotaron.");
vida = 100;
enemigos = 0;
beskar = 0;
}

else{

enemigos++;

}

document.getElementById("vida").innerText =
"Vida: " + vida;

document.getElementById("enemigos").innerText =
"Enemigos derrotados: " + enemigos;

}

</script>

</body>
</html>
