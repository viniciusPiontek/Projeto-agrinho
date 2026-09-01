# Projeto-de-acessibilidade
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Proteja-se contra golpes</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f4f6f8;
            color: #222;
            line-height: 1.6;
        }

        header {
            background: #3157a6;
            color: white;
            padding: 30px 20px;
            text-align: center;
        }

        header h1 {
            margin: 0;
            font-size: 2rem;
        }

        header p {
            font-size: 1.1rem;
        }

        main {
            max-width: 900px;
            margin: 30px auto;
            padding: 0 20px;
        }

        section {
            background: white;
            margin-bottom: 25px;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 2px 8px #0002;
        }

        h2 {
            color: #3157a6;
        }

        .alerta {
            border-left: 6px solid #d62828;
            background: #fff0f0;
        }

        .exemplo {
            background: #eef4ff;
            padding: 15px;
            margin: 15px 0;
            border-radius: 8px;
        }

        .botoes {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 15px;
        }

        button {
            border: none;
            border-radius: 8px;
            padding: 12px 18px;
            background: #3157a6;
            color: white;
            font-size: 1rem;
            cursor: pointer;
        }

        button:hover,
        button:focus {
            outline: 3px solid #ffcc00;
        }

        ul {
            padding-left: 25px;
        }

        li {
            margin: 10px 0;
        }

        footer {
            text-align: center;
            background: #222;
            color: white;
            padding: 20px;
        }

        .grande {
            font-size: 1.3em;
        }

        .contraste {
            background: #000;
            color: #fff;
        }

        .contraste section {
            background: #111;
            color: #fff;
        }

        .contraste h2 {
            color: #ffeb3b;
        }
    </style>
</head>

<body>

<header>
    <h1>🚨 Proteja-se contra golpes</h1>
    <p>Aprenda a identificar mensagens suspeitas e links perigosos.</p>

    <div class="botoes">
        <button onclick="aumentarFonte()">
            Aumentar fonte
        </button>

        <button onclick="diminuirFonte()">
            Diminuir fonte
        </button>

        <button onclick="lerPagina()">
            🔊 Ler página
        </button>

        <button onclick="pararLeitura()">
            ⏹️ Parar leitura
        </button>

        <button onclick="alternarContraste()">
            Alto contraste
        </button>
    </div>
</header>

<main>

    <section>
        <h2>O que é um golpe?</h2>

        <p>
            Golpes digitais são tentativas de enganar uma pessoa para conseguir
            informações, dinheiro ou acesso a contas. Eles podem chegar por
            mensagens, e-mails, redes sociais ou aplicativos.
        </p>
    </section>

    <section class="alerta">
        <h2>⚠️ Atenção aos links suspeitos</h2>

        <p>
            Nunca clique rapidamente em um link recebido por uma mensagem
            desconhecida. Antes, verifique quem enviou e para onde o link leva.
        </p>
    </section>

    <section>
        <h2>📩 Exemplo de mensagem suspeita</h2>

        <div class="exemplo">
            <strong>Mensagem:</strong>

            <p>
                "URGENTE! Sua conta será bloqueada hoje.
                Clique no link abaixo para confirmar seus dados."
            </p>

            <p>
                🔗 Link desconhecido
            </p>
        </div>

        <p>
            Essa mensagem apresenta sinais de golpe porque tenta causar
            preocupação e pressiona a pessoa a clicar rapidamente.
        </p>
    </section>

    <section>
        <h2>🚩 Sinais de alerta</h2>

        <ul>
            <li>Mensagens que criam urgência ou ameaçam bloquear uma conta.</li>

            <li>Links desconhecidos ou com endereços estranhos.</li>

            <li>Pedidos de senha, código de segurança ou dados pessoais.</li>

            <li>Erros de escrita ou informações que parecem estranhas.</li>

            <li>Ofertas ou prêmios bons demais para serem verdade.</li>
        </ul>
    </section>

    <section>
        <h2>🛡️ Como se proteger?</h2>

        <ol>
            <li>Não clique em links suspeitos.</li>

            <li>Confira o endereço do site antes de colocar seus dados.</li>

            <li>Não compartilhe senhas ou códigos de segurança.</li>

            <li>Em caso de dúvida, procure o site ou aplicativo oficial.</li>

            <li>Peça ajuda a um adulto de confiança quando não tiver certeza.</li>
        </ol>
    </section>

    <section>
        <h2>♿ Acessibilidade</h2>

        <p>
            Este site foi desenvolvido pensando em diferentes usuários.
            Possui textos claros, botões acessíveis, possibilidade de aumentar
            e diminuir o tamanho da fonte, alto contraste e leitura do conteúdo
            em voz alta.
        </p>
    </section>

</main>

<footer>
    <p>Site educativo sobre segurança digital e acessibilidade.</p>
</footer>

<script>

    let tamanhoFonte = 100;

    function aumentarFonte() {
        tamanhoFonte += 10;
        document.body.style.fontSize = tamanhoFonte + "%";
    }

    function diminuirFonte() {
        if (tamanhoFonte > 70) {
            tamanhoFonte -= 10;
            document.body.style.fontSize = tamanhoFonte + "%";
        }
    }

    function alternarContraste() {
        document.body.classList.toggle("contraste");
    }

    function lerPagina() {

        window.speechSynthesis.cancel();

        const texto = document.querySelector("main").innerText;

        const leitura = new SpeechSynthesisUtterance(texto);

        leitura.lang = "pt-BR";
        leitura.rate = 1;

        window.speechSynthesis.speak(leitura);
    }

    function pararLeitura() {
        window.speechSynthesis.cancel();
    }

</script>

</body>
</html>
