<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Poyraz Dice</title>

<link href="https://fonts.googleapis.com/css2?family=Fredoka+One&display=swap" rel="stylesheet">

<style>

body{
    margin:0;
    padding:0;
    background:#9fc0eb;
    font-family:'Fredoka One', cursive;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
}

.container{
    background:#5aa0f0;
    width:700px;
    padding:30px;
    border-radius:20px;
    border:5px solid white;
    text-align:center;
    box-shadow:0 0 20px rgba(0,0,0,0.2);
}

h1{
    color:white;
    font-size:50px;
    margin-bottom:20px;
    text-shadow:3px 3px #4b79b8;
}

.top{
    display:flex;
    gap:20px;
    justify-content:center;
    margin-bottom:30px;
}

select{
    padding:15px;
    border-radius:10px;
    border:none;
    font-size:20px;
    width:250px;
    font-family:'Fredoka One';
}

.dice-area{
    display:flex;
    justify-content:center;
    gap:15px;
    margin-bottom:25px;
    flex-wrap:wrap;
}

.dice{
    width:80px;
    height:80px;
    border-radius:15px;
    border:5px solid white;
    box-shadow:0 0 15px rgba(255,255,255,0.8);
    position:relative;
}

.dot{
    width:18px;
    height:18px;
    background:white;
    border-radius:50%;
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
}

button{
    background:#ffe22b;
    border:none;
    padding:18px 40px;
    font-size:30px;
    border-radius:12px;
    font-family:'Fredoka One';
    cursor:pointer;
    color:white;
    text-shadow:2px 2px #b59a00;
    box-shadow:0 0 15px rgba(255,255,255,0.8);
}

button:hover{
    transform:scale(1.03);
}

.info{
    margin-top:20px;
    background:#3498ff;
    padding:12px;
    border-radius:10px;
    color:white;
}

.filters{
    margin-top:25px;
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:10px;
}

.filters label{
    background:white;
    padding:10px;
    border-radius:10px;
    font-size:14px;
}

</style>
</head>
<body>

<div class="container">

    <h1>POYRAZ DICE</h1>

    <div class="top">

        <select id="diceCount">
            <option value="1">1 Dice</option>
            <option value="2">2 Dice</option>
            <option value="3">3 Dice</option>
            <option value="4" selected>4 Dice</option>
            <option value="5">5 Dice</option>
            <option value="6">6 Dice</option>
        </select>

        <select>
            <option>Color Dice</option>
        </select>

    </div>

    <div class="dice-area" id="diceArea"></div>

    <button onclick="rollDice()">ROLL AGAIN!</button>

    <div class="info">
        Possible colors are:
        <span style="color:red;">Red</span>,
        <span style="color:orange;">Orange</span>,
        <span style="color:yellow;">Yellow</span>,
        <span style="color:green;">Green</span>,
        <span style="color:blue;">Blue</span>,
        <span style="color:purple;">Purple</span>
    </div>

    <div class="filters">
        <label><input type="checkbox" checked value="red"> RED</label>
        <label><input type="checkbox" checked value="orange"> ORANGE</label>
        <label><input type="checkbox" checked value="yellow"> YELLOW</label>
        <label><input type="checkbox" checked value="green"> GREEN</label>
        <label><input type="checkbox" checked value="blue"> BLUE</label>
        <label><input type="checkbox" checked value="purple"> PURPLE</label>
    </div>

</div>

<script>

const colors = {
    red:"#ff1e1e",
    orange:"#ff9d00",
    yellow:"#ffd900",
    green:"#00c853",
    blue:"#0066ff",
    purple:"#8e24aa"
};

function getSelectedColors(){
    const checked = document.querySelectorAll('.filters input:checked');
    return [...checked].map(c => c.value);
}

function rollDice(){

    const area = document.getElementById("diceArea");
    area.innerHTML = "";

    const diceCount = parseInt(document.getElementById("diceCount").value);

    const selectedColors = getSelectedColors();

    if(selectedColors.length === 0){
        alert("En az 1 renk seç!");
        return;
    }

    for(let i=0;i<diceCount;i++){

        const colorName = selectedColors[Math.floor(Math.random()*selectedColors.length)];

        const dice = document.createElement("div");
        dice.className = "dice";
        dice.style.background = colors[colorName];

        const dot = document.createElement("div");
        dot.className = "dot";

        dice.appendChild(dot);

        area.appendChild(dice);
    }
}

rollDice();

</script>

</body>
</html>
