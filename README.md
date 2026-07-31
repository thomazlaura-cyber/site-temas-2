# site-temas-2
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portal de Apoio ao Estudante - Saúde Emocional</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:#f4f9ff;
    color:#333;
    line-height:1.6;
}

header{
    background:linear-gradient(135deg,#4A90E2,#6FCF97);
    color:white;
    text-align:center;
    padding:40px 20px;
}

header h1{
    font-size:40px;
    margin-bottom:10px;
}

nav{
    background:#2F80ED;
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
}

nav a{
    color:white;
    text-decoration:none;
    padding:15px 20px;
    transition:.3s;
}

nav a:hover{
    background:#1366d6;
}

.container{
    width:90%;
    max-width:1100px;
    margin:auto;
    padding:40px 0;
}

.hero{
    text-align:center;
    background:white;
    padding:35px;
    border-radius:15px;
    box-shadow:0 5px 15px rgba(0,0,0,.1);
}

.hero h2{
    color:#2F80ED;
    margin-bottom:15px;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    margin-top:40px;
}

.card{
    background:white;
    padding:25px;
    border-radius:15px;
    box-shadow:0 5px 10px rgba(0,0,0,.1);
    transition:.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card h3{
    color:#2F80ED;
    margin-bottom:10px;
}

button{
    background:#2F80ED;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:30px;
    cursor:pointer;
    margin-top:15px;
}

button:hover{
    background:#1d63c1;
}

section{
    margin-top:50px;
}

.accordion{
    background:#2F80ED;
    color:white;
    padding:15px;
    margin-top:10px;
    cursor:pointer;
    border-radius:8px;
    font-weight:bold;
}

.panel{
    display:none;
    background:white;
    padding:15px;
    border-radius:8px;
    border-left:5px solid #2F80ED;
}

.quiz{
    background:white;
    padding:30px;
    border-radius:15px;
    box-shadow:0 5px 10px rgba(0,0,0,.1);
}

#resultado{
    margin-top:20px;
    font-weight:bold;
    font-size:18px;
}

textarea{
    width:100%;
    padding:15px;
    border-radius:10px;
    resize:none;
}

.mensagem{
    background:white;
    margin-top:15px;
    padding:15px;
    border-left:5px solid #6FCF97;
    border-radius:8px;
}

footer{
    margin-top:50px;
    background:#2F80ED;
    color:white;
    text-align:center;
    padding:20px;
}

.dark{
    background:#222;
    color:white;
}

.dark .card,
.dark .hero,
.dark .quiz,
.dark .panel,
.dark .mensagem{
    background:#333;
    color:white;
}

.dark button{
    background:#6FCF97;
}

.toggle{
    position:fixed;
    right:20px;
    bottom:20px;
    border-radius:50%;
    width:60px;
    height:60px;
    font-size:22px;
}
</style>
</head>

<body>

<header>

<h1>💙 Portal de Apoio ao Estudante</h1>

<p>
Um espaço para aprender, cuidar da saúde emocional e fortalecer o respeito,
a empatia e o acolhimento dentro da escola.
</p>

</header>

<nav>

<a href="#inicio">Início</a>
<a href="#saude">Saúde Emocional</a>
<a href="#dicas">Dicas</a>
<a href="#faq">Perguntas</a>
<a href="#quiz">Quiz</a>
<a href="#mural">Mural</a>

</nav>

<div class="container">

<section id="inicio" class="hero">

<h2>Você não está sozinho.</h2>

<p>

Todos passam por momentos difíceis em algum momento da vida.
Sentir tristeza, ansiedade, medo ou insegurança é algo que pode acontecer
com qualquer pessoa.

Cuidar da saúde emocional é tão importante quanto cuidar da saúde física.

Conversar com alguém de confiança pode fazer toda a diferença.

</p>

</section>

<section id="saude">

<h2>🌱 Saúde Emocional</h2>

<div class="cards">

<div class="card">

<h3>😊 O que é?</h3>

<p>

Saúde emocional é a capacidade de reconhecer, compreender e lidar com
as próprias emoções de maneira saudável.

</p>

</div>

<div class="card">

<h3>❤️ Por que é importante?</h3>

<p>

Ela ajuda a enfrentar desafios, melhora os relacionamentos,
a aprendizagem e contribui para uma vida mais equilibrada.

</p>

</div>

<div class="card">

<h3>🤝 Quando procurar ajuda?</h3>

<p>

Se sentimentos como tristeza, ansiedade, medo ou desânimo estiverem
prejudicando sua rotina, procure um adulto de confiança,
um professor, responsável ou profissional de saúde.

</p>

</div>

<div class="card">

<h3>💬 Você merece apoio</h3>

<p>

Pedir ajuda não é sinal de fraqueza.
É um ato de coragem e cuidado consigo mesmo.

</p>

</div>

</div>

</section>

<section id="dicas">

<h2>🌼 Hábitos que ajudam na saúde emocional</h2>

<div class="cards">

<div class="card">

<h3>😴 Durma bem</h3>

<p>Ter uma boa noite de sono melhora o humor e a concentração.</p>

</div>

<div class="card">

<h3>🥗 Alimente-se bem</h3>

<p>Uma alimentação equilibrada contribui para o bem-estar físico e mental.</p>

</div>

<div class="card">

<h3>🏃 Faça atividades físicas</h3>

<p>Movimentar o corpo ajuda a diminuir o estresse e melhora o humor.</p>

</div>

<div class="card">

<h3>👨‍👩‍👧 Converse</h3>

<p>Falar sobre seus sentimentos com alguém de confiança pode aliviar o peso das dificuldades.</p>

</div>

</div>

</section>

<section id="faq">

<h2>❓ Perguntas Frequentes</h2>

<div class="accordion">É normal sentir ansiedade?</div>

<div class="panel">
Sim. Todos podem sentir ansiedade em alguns momentos. Porém, se ela for intensa ou frequente e atrapalhar sua rotina, é importante procurar ajuda.
</div>

<div class="accordion">Pedir ajuda é vergonha?</div>

<div class="panel">
Não. Buscar ajuda demonstra coragem e cuidado consigo mesmo.
</div>

<div class="accordion">Com quem posso conversar?</div>

<div class="panel">
Pais, responsáveis, professores, coordenadores, psicólogos ou outro adulto em quem você confie.
</div>

</section>

<section id="quiz">

<div class="quiz">

<h2>📝 Quiz</h2>

<p>Qual atitude ajuda a cuidar da saúde emocional?</p>

<button onclick="certo()">Conversar com alguém de confiança</button>

<button onclick="errado()">Guardar tudo para si</button>

<h3 id="resultado"></h3>

</div>

</section>

<section id="mural">

<h2>💙 Mural de Mensagens Positivas</h2>

<p>Escreva uma mensagem que possa incentivar outra pessoa.</p>

<textarea id="texto" rows="4"></textarea>

<button onclick="publicar()">Publicar</button>

<div id="lista"></div>

</section>

<section>

<h2>📞 Onde buscar apoio?</h2>

<div class="cards">

<div class="card">

<h3>🏫 Escola</h3>

<p>
Converse com professores, coordenação ou orientação educacional.
</p>

</div>

<div class="card">

<h3>👨‍👩‍👧 Família</h3>

<p>
Compartilhe seus sentimentos com pessoas em quem você confia.
</p>

</div>

<div class="card">

<h3>🩺 Profissionais</h3>

<p>
Psicólogos, médicos e outros profissionais podem oferecer apoio especializado quando necessário.
</p>

</div>

</div>

</section>

</div>

<button class="toggle" onclick="modo()">🌙</button>

<footer>

<p>

Portal de Apoio ao Estudante • Respeito • Empatia • Acolhimento

</p>

</footer>

<script>

const perguntas=document.querySelectorAll(".accordion");

perguntas.forEach(item=>{
item.onclick=()=>{
let painel=item.nextElementSibling;
painel.style.display=painel.style.display==="block"?"none":"block";
}
})

function certo(){
resultado.innerHTML="✅ Muito bem! Conversar com alguém de confiança é uma atitude saudável.";
resultado.style.color="green";
}

function errado(){
resultado.innerHTML="❌ Nem sempre guardar tudo para si ajuda. Buscar apoio é importante.";
resultado.style.color="red";
}

function publicar(){

let texto=document.getElementById("texto").value;

if(texto==="") return;

let div=document.createElement("div");

div.className="mensagem";

div.innerHTML="💚 "+texto;

lista.prepend(div);

document.getElementById("texto").value="";

}

function modo(){
document.body.classList.toggle("dark");
}

</script>

</body>
</html>
