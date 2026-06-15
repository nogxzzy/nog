<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CR7 - Cristiano Ronaldo</title>

<style>
    *{
        margin:0;
        padding:0;
        box-sizing:border-box;
        font-family: Arial, Helvetica, sans-serif;
    }

    body{
        background:#f4f4f4;
        color:#333;
        line-height:1.6;
    }

    header{
        background:#d62828;
        color:white;
        text-align:center;
        padding:30px;
    }

    main{
        max-width:900px;
        margin:30px auto;
        background:white;
        padding:25px;
        border-radius:12px;
        box-shadow:0 4px 10px rgba(0,0,0,0.1);
    }

    img{
        display:block;
        margin:20px auto;
        width:100%;
        max-width:350px;
        border-radius:10px;
    }

    h2{
        color:#d62828;
        margin-top:20px;
        margin-bottom:10px;
    }

    ul{
        margin-left:20px;
    }

    li{
        margin-bottom:5px;
    }

    button{
        background:#d62828;
        color:white;
        border:none;
        padding:12px 20px;
        border-radius:8px;
        cursor:pointer;
        font-size:16px;
        margin-top:10px;
    }

    button:hover{
        background:#b71c1c;
    }

    #curiosidade{
        margin-top:15px;
        font-weight:bold;
        font-size:18px;
        color:#333;
        min-height:40px;
    }

    footer{
        text-align:center;
        background:#222;
        color:white;
        padding:15px;
        margin-top:30px;
    }
</style>
</head>

<body>

<header>
    <h1>CR7 - Cristiano Ronaldo</h1>
    <p>Jogador de Futebol Português</p>
</header>

<main>

    <img src="https://upload.wikimedia.org/wikipedia/commons/8/8c/Cristiano_Ronaldo_2018.jpg"
         alt="Cristiano Ronaldo">

    <p>
        Cristiano Ronaldo, conhecido mundialmente como CR7,
        é considerado um dos maiores jogadores de futebol da história.
        Sua carreira é marcada por inúmeros gols, títulos e recordes.
    </p>

    <h2>Clubes</h2>

    <ul>
        <li>Sporting CP</li>
        <li>Manchester United</li>
        <li>Real Madrid</li>
        <li>Juventus</li>
        <li>Al-Nassr</li>
    </ul>

    <h2>Curiosidade</h2>

    <p>
        Nascido na Ilha da Madeira, em Portugal, Cristiano Ronaldo
        superou dificuldades na infância e se tornou um dos atletas
        mais famosos do mundo.
    </p>

    <h2>Descubra uma Curiosidade</h2>

    <button onclick="mostrarCuriosidade()">
        Mostrar Curiosidade
    </button>

    <p id="curiosidade">
        Clique no botão para descobrir uma curiosidade sobre CR7!
    </p>

</main>

<footer>
    <p>Site desenvolvido para fins educacionais © 2026</p>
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
        "É considerado um dos atletas mais famosos do planeta."
    ];

    const numeroAleatorio =
        Math.floor(Math.random() * curiosidades.length);

    document.getElementById("curiosidade").innerHTML =
        curiosidades[numeroAleatorio];
}
</script>

</body>
</html>
