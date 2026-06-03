<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>gov.br - Carteira Digital</title>
    <style>
        :root {
            --azul-gov: #1351B4;
            --azul-escuro: #004085;
            --cinza-fundo: #E5E5E5;
            --cinza-card: #F8F9FA;
            --cinza-escuro: #333333;
            --branco: #FFFFFF;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: var(--cinza-fundo);
            color: var(--cinza-escuro);
            padding-bottom: 80px;
            perspective: 1000px;
        }

        /* Cabeçalho Oficial com Logo */
        .header-gov {
            background-color: var(--azul-gov);
            color: var(--branco);
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .logo-container {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* Usando a imagem oficial da logo do gov.br */
        .logo-gov-img {
            height: 28px;
            filter: brightness(0) invert(1); /* Deixa a logo inteira branca */
        }

        .avatar-simulado {
            width: 35px;
            height: 35px;
            background-color: rgba(255, 255, 255, 0.2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 18px;
        }

        /* Container Principal */
        .container-documentos {
            padding: 20px;
        }

        .titulo-secao {
            font-size: 16px;
            font-weight: bold;
            margin-bottom: 20px;
            color: #444444;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        /* Efeito Flip 3D */
        .flip-container {
            width: 100%;
            height: 210px;
            margin-bottom: 25px;
            cursor: pointer;
        }

        .flipper {
            width: 100%;
            height: 100%;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.5s ease;
        }

        .flipper.virado {
            transform: rotateY(180deg);
        }

        .front, .back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            border-radius: 12px;
            padding: 20px;
            box-sizing: border-box;
            box-shadow: 0 4px 10px rgba(0,0,0,0.08);
        }

        /* Frente do RG (CIN) - Padrão Verde/Azul do Governo */
        .front-cin {
            background: linear-gradient(135deg, #1d528f 0%, #0c2c54 100%);
            color: white;
        }

        /* Frente do CPF - Padrão Verde */
        .front-cpf {
            background: linear-gradient(135deg, #148444 0%, #0b4b26 100%);
            color: white;
        }

        /* Verso dos Cards */
        .back {
            background: var(--branco);
            color: var(--cinza-escuro);
            transform: rotateY(180deg);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border: 1px solid #ccc;
        }

        /* Detalhes internos dos documentos */
        .doc-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255,255,255,0.2);
            padding-bottom: 8px;
            margin-bottom: 15px;
        }

        .brasao-img {
            height: 30px;
        }

        .doc-titulo-interno {
            font-size: 11px;
            font-weight: bold;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            opacity: 0.9;
        }

        .doc-label {
            font-size: 10px;
            text-transform: uppercase;
            opacity: 0.7;
            margin-top: 10px;
        }

        .doc-valor {
            font-size: 16px;
            font-weight: bold;
            margin-top: 2px;
        }

        .qr-code {
            width: 120px;
            height: 120px;
            background: #333;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 11px;
            font-weight: bold;
            text-align: center;
        }

        /* Menu Inferior Oficial */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            height: 65px;
            background-color: var(--branco);
            display: flex;
            justify-content: space-around;
            align-items: center;
            box-shadow: 0 -2px 10px rgba(0,0,0,0.05);
            border-top: 1px solid #E0E0E0;
        }

        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            color: #666666;
            background: none;
            border: none;
            font-size: 11px;
            font-weight: 500;
        }

        .nav-item.active {
            color: var(--azul-gov);
            font-weight: bold;
        }

        .nav-icon {
            font-size: 22px;
            margin-bottom: 2px;
        }
    </style>
</head>
<body>

    <header class="header-gov">
        <div class="logo-container">
            <img src="https://cdngovbr.azureedge.net/design-system/images/logo-govbr.svg" alt="Logo gov.br" class="logo-gov-img">
        </div>
        <div class="avatar-simulado">👤</div>
    </header>

    <main class="container-documentos">
        <div class="titulo-secao">Meus Documentos</div>

        <div class="flip-container" onclick="virarCard(this)">
            <div class="flipper">
                <div class="front front-cin">
                    <div class="doc-header">
                        <span class="doc-titulo-interno">Carteira de Identidade Nacional</span>
                        <img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Coat_of_arms_of_Brazil.svg" alt="Brasão do Brasil" class="brasao-img">
                    </div>
                    <div class="doc-label">Nome Completo</div>
                    <div class="doc-valor">FULANO DE TAL DA SILVA</div>
                    
                    <div class="doc-label">Registro Geral (RG/CIN)</div>
                    <div class="doc-valor" style="font-family: monospace; letter-spacing: 1px;">000.000.000-0</div>
                </div>
                <div class="back">
                    <div class="qr-code">QR CODE<br>SEGURANÇA</div>
                    <p style="font-size: 11px; color: #666; margin-top: 10px; font-weight: bold;">VALIDO EM TODO O TERRITÓRIO NACIONAL</p>
                </div>
            </div>
        </div>

        <div class="flip-container" onclick="virarCard(this)">
            <div class="flipper">
                <div class="front front-cpf">
                    <div class="doc-header">
                        <span class="doc-titulo-interno">Comprovante de Inscrição CPF</span>
                        <span style="font-size: 24px;">🇧🇷</span>
                    </div>
                    <div class="doc-label">Nome do Titular</div>
                    <div class="doc-valor">FULANO DE TAL DA SILVA</div>
                    
                    <div class="doc-label">Número de Inscrição</div>
                    <div class="doc-valor" style="font-family: monospace; letter-spacing: 1px;">123.456.789-00</div>
                </div>
                <div class="back">
                    <div class="qr-code" style="background-color: #0b4b26;">QR CODE<br>RECEITA</div>
                    <p style="font-size: 11px; color: #666; margin-top: 10px; font-weight: bold;">MINISTÉRIO DA FAZENDA</p>
                </div>
            </div>
        </div>

    </main>

    <nav class="bottom-nav">
        <button class="nav-item">
            <span class="nav-icon">🏠</span>
            <span>Início</span>
        </button>
        <button class="nav-item active">
            <span class="nav-icon">🪪</span>
            <span>Documentos</span>
        </button>
        <button class="nav-item">
            <span class="nav-icon">🛠️</span>
            <span>Serviços</span>
        </button>
        <button class="nav-item">
            <span class="nav-icon">⚙️</span>
            <span>Ajustes</span>
        </button>
    </nav>

    <script>
        function virarCard(elemento) {
            const flipper = elemento.querySelector('.flipper');
            flipper.classList.toggle('virado');
        }
    </script>
</body>
</html>
