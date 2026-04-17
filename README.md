<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Cursed System // FINAL BUILD</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body {
  margin:0;
  background:black;
  color:#0f0;
  font-family:monospace;
  overflow:hidden;
}

#game {
  height:75vh;
  padding:20px;
  overflow-y:auto;
}

#choices {
  position:fixed;
  bottom:0;
  width:100%;
  display:flex;
  flex-wrap:wrap;
  gap:10px;
  padding:10px;
  border-top:1px solid #0f0;
}

.choice {
  padding:10px;
  border:1px solid #0f0;
  background:black;
  color:#0f0;
  cursor:pointer;
  flex:1;
  min-width:120px;
}

.glitch {
  animation:glitch .08s infinite;
}

@keyframes glitch {
  0%{transform:translate(2px,-2px)}
  50%{transform:translate(-2px,2px)}
  100%{transform:translate(2px,2px)}
}

#jumpscare {
  position:fixed;
  top:0;
  left:0;
  width:100%;
  height:100%;
  display:none;
  z-index:999;
}

#jumpscare img {
  width:100%;
  height:100%;
  object-fit:cover;
}

#glitchOverlay {
  position:fixed;
  top:0;
  left:0;
  width:100%;
  height:100%;
  pointer-events:none;
  background:rgba(255,0,0,0.05);
  display:none;
  animation:shake .2s infinite;
}

@keyframes shake {
  0%{transform:translate(1px,1px)}
  50%{transform:translate(-1px,-1px)}
  100%{transform:translate(1px,1px)}
}
</style>
</head>
<body>

<div id="game"></div>
<div id="choices"></div>

<div id="jumpscare">
  <img src="https://i.imgur.com/8Q2Q6Xg.png">
  <audio id="scream" src="https://www.myinstants.com/media/sounds/movie_1.mp3"></audio>
</div>

<div id="glitchOverlay"></div>

<script>
let game=document.getElementById("game");
let choicesDiv=document.getElementById("choices");
let clicks=0;

function write(t){
  let p=document.createElement("p");
  p.innerText=t;
  game.appendChild(p);
  game.scrollTop=game.scrollHeight;
}

function entity(t){
  let p=document.createElement("p");
  p.innerHTML="<span class='glitch'>ENTITY:</span> "+t;
  game.appendChild(p);
}

function setChoices(arr){
  choicesDiv.innerHTML="";
  arr.forEach(o=>{
    let b=document.createElement("button");
    b.className="choice";
    b.innerText=o.text;
    b.onclick=o.fn;
    choicesDiv.appendChild(b);
  });
}

function enableGlitch(){
  document.getElementById("glitchOverlay").style.display="block";
}

function jumpscare(){
  let j=document.getElementById("jumpscare");
  j.style.display="block";
  document.getElementById("scream").play();
}

function lockGame(){
  localStorage.setItem("locked","true");
}

function clickHandler(){
  clicks++;
  entity("...");

  enableGlitch();

  if(clicks===4){
    jumpscare();
    lockGame();
    setChoices([]);
  }
}

function start(){
  if(localStorage.getItem("locked")){
    write("You cannot return.");
    return;
  }

  entity("Do not continue.");

  setChoices([
    {text:"Continue",fn:clickHandler},
    {text:"Ignore",fn:clickHandler},
    {text:"Stay",fn:clickHandler}
  ]);
}

start();
</script>

</body>
</html>
