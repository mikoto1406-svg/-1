<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>接続詞ゲーム</title>

<style>
body{
    font-family: "Yu Gothic", sans-serif;
    background:#e8f5e9;
    text-align:center;
    margin:0;
}

header{
    background:#2e7d32;
    color:white;
    padding:20px;
    font-size:32px;
    font-weight:bold;
}

#game{
    background:white;
    max-width:700px;
    margin:30px auto;
    padding:30px;
    border-radius:20px;
    box-shadow:0 0 15px rgba(0,0,0,0.15);
}

#question{
    font-size:26px;
    margin-bottom:30px;
    line-height:1.8;
}

button{
    width:85%;
    margin:10px;
    padding:15px;
    font-size:22px;
    border:none;
    border-radius:15px;
    background:#4caf50;
    color:white;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    background:#2e7d32;
}

#result{
    font-size:26px;
    margin-top:20px;
    font-weight:bold;
}

#score{
    margin-top:20px;
    font-size:24px;
    color:#1b5e20;
}

#next{
    display:none;
    background:#81c784;
}
</style>
</head>

<body>

<header>
🌿 接続詞ゲーム 🌿
</header>

<div id="game">

<div id="question"></div>

<div id="choices"></div>

<div id="result"></div>

<div id="score">
得点：0
</div>

<button id="next" onclick="nextQuestion()">次の問題</button>

</div>

<script>

const questions=[

{
text:"今日はめっちゃ雨です。＿＿＿、たかたんとの遠足は中止になりました。",
choices:["しかし","だから","たとえば"],
answer:1
},

{
text:"私は犬が好きです。＿＿＿、リンダせ先生も好きです。",
choices:["また","しかし","だから"],
answer:0
},

{
text:"たかたんぐらいおっきいおにぎりを食べました。＿＿＿、お腹がいっぱいです。",
choices:["だから","しかし","つまり"],
answer:0
},

{
text:"すとぷりの勉強をしました。＿＿＿、むくちゃんからのテストでいい点を取れました。",
choices:["すると","だから","しかし"],
answer:1
},

{
text:"今日は寒いです。＿＿＿、かっちゃんは半袖、半ズボンで出かけました。",
choices:["だから","しかし","そして"],
answer:1
},

{
text:"すとぷりには、＿＿＿、りいぬくんやころんくんがいます。",
choices:["たとえば","だから","しかし"],
answer:0
},

{
text:"今日は晴れています。＿＿＿、公園へ行きスケボーをします。",
choices:["だから","しかし","つまり"],
answer:0
},

{
text:"塾長は走るのが速いです。＿＿＿、リンダ先生はあまり速くありません。",
choices:["しかし","そして","だから"],
answer:0
}

];

let current=0;
let score=0;

function showQuestion(){

document.getElementById("result").textContent="";

document.getElementById("next").style.display="none";

const q=questions[current];

document.getElementById("question").textContent=
"問題 "+(current+1)+"\n\n"+q.text;

const choices=document.getElementById("choices");

choices.innerHTML="";

q.choices.forEach((choice,index)=>{

const btn=document.createElement("button");

btn.textContent=choice;

btn.onclick=()=>checkAnswer(index);

choices.appendChild(btn);

});

}

function checkAnswer(index){

const q=questions[current];

const result=document.getElementById("result");

if(index===q.answer){

result.textContent="⭕ 正解！";

result.style.color="green";

score++;

}else{

result.textContent="❌ 不正解！ 正解は「"+q.choices[q.answer]+"」";

result.style.color="red";

}

document.getElementById("score").textContent="得点："+score;

document.querySelectorAll("#choices button").forEach(btn=>{
btn.disabled=true;
});

document.getElementById("next").style.display="inline-block";

}

function nextQuestion(){

current++;

if(current<questions.length){

showQuestion();

}else{

document.getElementById("game").innerHTML=
"<h2>🎉ゲーム終了！</h2>"+
"<h1>"+score+" / "+questions.length+" 点！</h1>"+
"<button onclick='location.reload()'>もう一度遊ぶ</button>";

}

}

showQuestion();

</script>

</body>
</html>
