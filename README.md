<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>CR7 - Cristiano Ronaldo</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Inter',sans-serif;
}

body{
    background:linear-gradient(
        135deg,
        #046A38 0%,
        #046A38 35%,
        #C8102E 100%
    );
    color:#ffffff;
    line-height:1.8;
    min-height:100vh;
}

header{
    background:linear-gradient(
        135deg,
        rgba(4,106,56,.95) 0%,
        rgba(4,106,56,.85) 40%,
        rgba(200,16,46,.95) 100%
    );
    text-align:center;
    padding:80px 20px;
    border-bottom:4px solid #FFD700;
    box-shadow:0 5px 20px rgba(0,0,0,.3);
}

header h1{
    font-size:3.2rem;
    font-weight:900;
    letter-spacing:2px;
    text-transform:uppercase;
}

header p{
    font-size:1.1rem;
    margin-top:10px;
    color:#f1f1f1;
}

main{
    max-width:1000px;
    margin:50px auto;
    padding:0 20px;
}

section{
    background:rgba(15,17,21,.92);
    border:1px solid rgba(255,255,255,.08);
    border-radius:18px;
    padding:35px;
    margin-bottom:25px;
    backdrop-filter:blur(10px);
    box-shadow:0 10px 30px rgba(0,0,0,.25);
}

img{
    display:block;
    width:100%;
    max-width:360px;
    margin:0 auto 30px;
    border-radius:18px;
    border:3px solid #FFD700;
    box-shadow:0 15px 35px rgba(0,0,0,.45);
    transition:.3s;
}

img:hover{
    transform:translateY(-5px);
}

h2{
    color:#FFD700;
    margin-bottom:15px;
    font-size:1.6rem;
    font-weight:700;
}

p{
    color:#e5e7eb;
}

ul{
    list-style:none;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
    gap:15px;
}

li{
    background:linear-gradient(
        135deg,
        rgba(4,106,56,.25),
        rgba(200,16,46,.25)
    );
    border:1px solid rgba(255,215,0,.25);
    padding:15px;
    border-radius:12px;
    text-align:center;
    font-weight:600;
    transition:.3s;
}

li:hover{
    transform:translateY(-3px);
    border-color:#FFD700;
}

button{
    background:linear-gradient(
        135deg,
        #046A38,
        #C8102E
    );
    color:white;
    border:none;
    padding:14px 28px;
    border-radius:10px;
    cursor:pointer;
    font-size:1rem;
    font-weight:700;
    transition:.3s;
}

button:hover{
    transform:translateY(-2px);
    box-shadow:0 8px 20px rgba(0,0,0,.3);
}

#curiosidade{
    margin-top:20px;
    background:#12151b;
    border-left:5px solid #FFD700;
    padding:18px;
    border-radius:10px;
    min-height:70px;
    display:flex;
    align-items:center;
}

footer{
    text-align:center;
    padding:35px;
    margin-top:30px;
    color:#f1f1f1;
    border-top:2px solid rgba(255,215,0,.2);
}
</style>
</head>

<body>

<header>
    <h1>CR7 - Cristiano Ronaldo</h1>
    <p>Orgulho de Portugal e uma lenda do futebol mundial</p>
</header>

<main>

    <section>
        <img
        src="https://upload.wikimedia.org/wikipedia/commons/8/8c/Cristiano_Ronaldo_2018.jpg"
        alt="Cristiano Ronaldo">

        <p>
            Cristiano Ronaldo dos Santos Aveiro, conhecido mundialmente
            como CR7, é um dos maiores jogadores da história do futebol.
            Sua carreira é marcada por recordes, títulos, disciplina e uma
            mentalidade vencedora que inspirou milhões de pessoas ao redor
            do mundo.
        </p>
    </section>

    <section>
        <h2>Clubes da Carreira</h2>

        <ul>
            <li>Sporting CP</li>
            <li>Manchester United</li>
            <li>Real Madrid</li>
            <li>Juventus</li>
            <li>Al-Nassr</li>
        </ul>
    </section>

    <section>
        <h2>História</h2>

        <p>
            Nascido na Ilha da Madeira, Portugal, Cristiano Ronaldo
            começou sua trajetória no Sporting CP. Após se destacar,
            transferiu-se para o Manchester United, onde ganhou projeção
            mundial. Depois brilhou no Real Madrid, Juventus e Al-Nassr,
            tornando-se uma das maiores figuras da história do esporte.
        </p>
    </section>

    <section>
        <h2>Descubra uma Curiosidade</h2>

        <button onclick="mostrarCuriosidade()">
            Mostrar Curiosidade
        </button>

        <p id="curiosidade">
            Clique no botão para descobrir uma curiosidade sobre CR7.
        </p>
    </section>

</main>

<footer>
    <p>Site desenvolvido por Thallysson Nogueira Ferreira</p>
</footer>

<script>
function mostrarCuriosidade() {

    const curiosidades = [
        "Cristiano Ronaldo nasceu em 5 de fevereiro de 1985.",
        "Seu apelido mais famoso é CR7.",
        "Já conquistou diversas Bolas de Ouro.",
        "É um dos maiores artilheiros da história do futebol.",
        "Começou sua carreira profissional no Sporting CP.",
        "Passou por Manchester United, Real Madrid, Juventus e Al-Nassr.",
        "Possui centenas de milhões de seguidores nas redes sociais.",
        "É capitão histórico da Seleção de Portugal.",
        "É conhecido por sua disciplina física e mental.",
        "Conquistou títulos nacionais e internacionais em vários países.",
        "Marcou mais de 900 gols na carreira profissional.",
        "Venceu a Eurocopa de 2016 com Portugal.",
        "Seu número tradicional é o 7.",
        "Foi eleito melhor jogador do mundo várias vezes.",
        "Ele não possui tatuagens.",
        "Não consome bebidas alcoólicas.",
        "Tem uma rotina rigorosa de treinos.",
        "Foi o primeiro jogador a marcar em cinco Copas do Mundo.",
        "É um dos atletas mais famosos do planeta."
    ];

    const numeroAleatorio =
        Math.floor(Math.random() * curiosidades.length);

    document.getElementById("curiosidade").textContent =
        curiosidades[numeroAleatorio];
}
</script>

</body>
</html>
```
