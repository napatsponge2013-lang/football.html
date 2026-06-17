# football.html
football.html
<!DOCTYPE html>
<html>
<head>
<title>Football Game</title>

<style>
body{
    margin:0;
    background:#111;
    text-align:center;
    color:white;
    font-family:Arial;
}

canvas{
    background:#159447;
    border:5px solid white;
}

</style>
</head>

<body>

<h1>⚽ Football Game</h1>

<p>
W A S D = เดิน |
SPACE = ยิง
</p>

<canvas id="game" width="800" height="500"></canvas>

<h2 id="score">
0 - 0
</h2>


<script>

const canvas =
document.getElementById("game");

const ctx =
canvas.getContext("2d");


// นักเตะ

let player={
x:100,
y:250,
size:25,
speed:5
};


// AI

let enemy={
x:650,
y:250,
size:25,
speed:2
};


// บอล

let ball={
x:400,
y:250,
r:12,
dx:0,
dy:0
};


let scoreA=0;
let scoreB=0;


let keys={};


document.addEventListener(
"keydown",
e=>{
keys[e.key]=true;

if(e.code=="Space")
shoot();

});


document.addEventListener(
"keyup",
e=>{
keys[e.key]=false;
});



// เดิน

function move(){

if(keys["w"])
player.y-=player.speed;

if(keys["s"])
player.y+=player.speed;

if(keys["a"])
player.x-=player.speed;

if(keys["d"])
player.x+=player.speed;


}



// ยิงบอล

function shoot(){

let dx =
ball.x-player.x;

let dy =
ball.y-player.y;


let distance =
Math.sqrt(dx*dx+dy*dy);


if(distance<60){

ball.dx =
dx/distance*10;

ball.dy =
dy/distance*10;

}

}



// AI

function ai(){

if(enemy.y < ball.y)
enemy.y+=enemy.speed;

if(enemy.y > ball.y)
enemy.y-=enemy.speed;


}



// ฟิสิกส์บอล

function updateBall(){

ball.x+=ball.dx;
ball.y+=ball.dy;


ball.dx*=0.98;
ball.dy*=0.98;


// ชนขอบ

if(ball.y<0 || ball.y>500)
ball.dy*=-1;


// ประตู

if(ball.x<0){

scoreB++;
reset();

}


if(ball.x>800){

scoreA++;
reset();

}


}



// รีเซ็ต

function reset(){

ball.x=400;
ball.y=250;
ball.dx=0;
ball.dy=0;

document.getElementById("score")
.innerHTML=
scoreA+" - "+scoreB;

}



// วาดสนาม

function draw(){

ctx.clearRect(
0,0,
800,
500
);


// เส้นกลาง

ctx.strokeStyle="white";
ctx.beginPath();
ctx.moveTo(400,0);
ctx.lineTo(400,500);
ctx.stroke();


// ผู้เล่น

ctx.fillStyle="blue";

ctx.fillRect(
player.x,
player.y,
25,
25
);


// AI

ctx.fillStyle="red";

ctx.fillRect(
enemy.x,
enemy.y,
25,
25
);


// บอล

ctx.fillStyle="white";

ctx.beginPath();

ctx.arc(
ball.x,
ball.y,
12,
0,
Math.PI*2
);

ctx.fill();


}



// loop เกม

function gameLoop(){

move();

ai();

updateBall();

draw();

requestAnimationFrame(
gameLoop
);

}


gameLoop();


</script>

</body>
</html>
