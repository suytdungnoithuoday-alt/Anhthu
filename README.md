<!DOCTYPE html><html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Tarot Ultimate Pro</title><style>
body{
margin:0;
font-family: Arial, sans-serif;
background: radial-gradient(circle at top,#2b1a4a,#090312);
color:white;
text-align:center;
}

header{
padding:18px;
font-size:24px;
font-weight:bold;
}

input,select{
padding:10px;
border-radius:8px;
border:none;
margin:5px;
}

.controls{
padding:10px;
}

button{
padding:9px 12px;
border:none;
border-radius:10px;
background:#ffd166;
font-weight:bold;
cursor:pointer;
margin:4px;
}

.board{
display:flex;
justify-content:center;
gap:16px;
padding:20px;
flex-wrap:wrap;
}

.card{
width:110px;
height:180px;
perspective:1000px;
}

.inner{
position:relative;
width:100%;
height:100%;
transition:transform .7s;
transform-style:preserve-3d;
}

.card.flip .inner{
transform:rotateY(180deg);
}

.front,.back{
position:absolute;
width:100%;
height:100%;
backface-visibility:hidden;
border-radius:12px;
display:flex;
align-items:center;
justify-content:center;
padding:6px;
box-sizing:border-box;
}

.front{
background:linear-gradient(135deg,#6a4c93,#3a0ca3);
}

.back{
background:white;
color:black;
transform:rotateY(180deg);
font-size:11px;
flex-direction:column;
}

.back img{
width:100%;
border-radius:8px;
margin-bottom:4px;
}

.reversed img{
transform:rotate(180deg);
}

.result{
max-width:900px;
margin:auto;
background:rgba(255,255,255,.08);
padding:15px;
border-radius:12px;
margin-bottom:30px;
}

.label{
font-size:11px;
opacity:.7;
}

.history{
max-width:900px;
margin:10px auto;
text-align:left;
font-size:13px;
opacity:.8;
}

</style></head>
<body><header>🔮 Tarot Ultimate Pro</header><div>
<input id="question" placeholder="Nhập câu hỏi..." />
<select id="topic">
<option value="">Chủ đề</option>
<option value="Tình cảm">Tình cảm</option>
<option value="Học tập">Học tập</option>
<option value="Tương lai">Tương lai</option>
<option value="Họ nghĩ gì">Họ nghĩ gì</option>
</select>
</div><div class="controls">
<button onclick="draw(1)">1 lá</button>
<button onclick="draw(3)">3 lá</button>
<button onclick="love()">Tình cảm</button>
<button onclick="crush()">Họ nghĩ gì</button>
<button onclick="future()">Tương lai</button>
<button onclick="yesno()">Yes / No</button>
<button onclick="celtic()">Celtic</button>
<button onclick="shuffleAnim()">Xào bài</button>
</div><div class="board" id="board"></div><div class="result" id="result">Nhập câu hỏi và chọn kiểu trải bài...</div><div class="history" id="history"></div><audio id="flipSound" src="https://assets.mixkit.co/active_storage/sfx/2005/2005-preview.mp3"></audio>

<script>
const deck=[
{name:"The Fool",img:"https://upload.wikimedia.org/wikipedia/commons/9/90/RWS_Tarot_00_Fool.jpg",up:"Khởi đầu mới",rev:"Thiếu suy nghĩ"},
{name:"The Magician",img:"https://upload.wikimedia.org/wikipedia/commons/d/de/RWS_Tarot_01_Magician.jpg",up:"Bạn có khả năng",rev:"Thiếu tự tin"},
{name:"The High Priestess",img:"https://upload.wikimedia.org/wikipedia/commons/8/88/RWS_Tarot_02_High_Priestess.jpg",up:"Trực giác mạnh",rev:"Bỏ qua linh cảm"},
{name:"The Empress",img:"https://upload.wikimedia.org/wikipedia/commons/d/d2/RWS_Tarot_03_Empress.jpg",up:"Phát triển",rev:"Thiếu chăm sóc"},
{name:"The Emperor",img:"https://upload.wikimedia.org/wikipedia/commons/c/c3/RWS_Tarot_04_Emperor.jpg",up:"Ổn định",rev:"Kiểm soát"},
{name:"The Lovers",img:"https://upload.wikimedia.org/wikipedia/commons/3/3a/TheLovers.jpg",up:"Kết nối tình cảm",rev:"Mâu thuẫn"},
{name:"The Tower",img:"https://upload.wikimedia.org/wikipedia/commons/5/53/RWS_Tarot_16_Tower.jpg",up:"Biến động",rev:"Tránh né"},
{name:"The Star",img:"https://upload.wikimedia.org/wikipedia/commons/d/db/RWS_Tarot_17_Star.jpg",up:"Hy vọng",rev:"Thiếu niềm tin"},
{name:"Death",img:"https://upload.wikimedia.org/wikipedia/commons/d/d7/RWS_Tarot_13_Death.jpg",up:"Tái sinh",rev:"Chưa buông"},
{name:"The Sun",img:"https://upload.wikimedia.org/wikipedia/commons/1/17/RWS_Tarot_19_Sun.jpg",up:"Niềm vui",rev:"Trì hoãn"},
{name:"Justice",img:"https://upload.wikimedia.org/wikipedia/commons/e/e0/RWS_Tarot_11_Justice.jpg",up:"Cân bằng",rev:"Thiên vị"},
{name:"The Moon",img:"https://upload.wikimedia.org/wikipedia/commons/7/7f/RWS_Tarot_18_Moon.jpg",up:"Mơ hồ",rev:"Rõ ràng dần"}
];

function pick(n){
return [...deck]
.sort(()=>Math.random()-0.5)
.slice(0,n)
.map(c=>({...c,reversed:Math.random()>.5}))
}

function draw(n){render(pick(n))}
function love(){render(pick(3),["Quá khứ","Hiện tại","Tương lai"])}
function crush(){render(pick(3),["Họ nghĩ","Họ cảm xúc","Hành động"])}
function future(){render(pick(3),["Hiện tại","Sắp tới","Kết quả"])}

function yesno(){ render(pick(1)) }

function celtic(){
render(pick(10),[
"Hiện tại","Thử thách","Quá khứ","Tương lai gần",
"Ý thức","Tiềm thức","Bạn","Môi trường",
"Hy vọng","Kết quả"
])
}

function interpret(cards,question,topic){
let text="<h3>Luận giải chi tiết</h3>";

if(question) text+=`<p>Câu hỏi của bạn liên quan đến: <b>${question}</b>. Các lá bài cho thấy năng lượng hiện tại đang thay đổi và bạn cần chú ý đến thông điệp bên dưới.</p>`;

cards.forEach(c=>{
let meaning=c.reversed?c.rev:c.up;
text+=`<p><b>${c.name}</b> cho thấy ${meaning.toLowerCase()}. Lá bài này nhấn mạnh rằng bạn nên nhìn vào tình huống một cách bình tĩnh và không vội vàng quyết định. `;

if(c.reversed){
text+=`Ở vị trí ngược, năng lượng của lá bài có thể đang bị chặn hoặc diễn ra chậm hơn mong đợi.`;
}else{
text+=`Ở vị trí xuôi, năng lượng đang diễn ra thuận lợi và có thể mang lại kết quả tích cực.`;
}

text+="</p>";
});

text+="<p>Tổng thể, trải bài cho thấy mọi thứ chưa hoàn toàn cố định. Quyết định của bạn trong thời gian tới sẽ ảnh hưởng lớn đến kết quả. Hãy tin vào trực giác và hành động phù hợp.</p>";

return text;
}

function shuffleAnim(){
const board=document.getElementById("board");
board.innerHTML="";
for(let i=0;i<8;i++){
const c=document.createElement("div");
c.className="card";
c.innerHTML=`<div class="inner"><div class="front">🃏</div></div>`;
board.appendChild(c);
}
}

function render(cards,labels=[]){
const board=document.getElementById("board");
const result=document.getElementById("result");
const history=document.getElementById("history");
const q=document.getElementById("question").value;
const topic=document.getElementById("topic").value;

board.innerHTML="";

let text=q?`<b>Câu hỏi:</b> ${q}<br>`:"";
if(topic) text+=`<b>Chủ đề:</b> ${topic}<br>`;
text+="<h3>Thông điệp</h3>";

cards.forEach((c,i)=>{
const card=document.createElement("div");
card.className="card";

let reversedClass=c.reversed?"reversed":"";

card.innerHTML=`
<div class="inner">
<div class="front">Tarot</div>
<div class="back ${reversedClass}">
<img src="${c.img}"/>
<b>${c.name}</b>
<div class="label">${c.reversed?"Ngược":"Xuôi"}</div>
</div>
</div>`;

card.onclick=()=>{
card.classList.toggle("flip");
document.getElementById("flipSound").play();
};

board.appendChild(card);

let meaning=c.reversed?c.rev:c.up;
let title=labels[i]?`<b>${labels[i]}</b>: `:"";
text+=`<p>${title}${c.name} (${c.reversed?"Ngược":"Xuôi"}) — ${meaning}</p>`;
});

text+=interpret(cards,q,topic);

result.innerHTML=text;

let time=new Date().toLocaleTimeString();
history.innerHTML=`<div>🕒 ${time} — ${q||"Trải bài"}</div>`+history.innerHTML;
}
</script></body>
</html># Anhthu
