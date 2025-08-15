# S-m<!DOCTYPE html><html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>S&M Bar</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #1a1a1a;
            color: white;
        }
        header {
            background-color: #cc5500; /* laranja escuro */
            padding: 20px;
            text-align: center;
        }
        header h1 {
            margin: 0;
            font-size: 2.5em;
        }
        nav {
            display: flex;
            justify-content: center;
            background-color: #e65c00;
        }
        nav a {
            color: white;
            padding: 15px 20px;
            text-decoration: none;
            font-weight: bold;
        }
        nav a:hover {
            background-color: #ff751a;
        }
        .hero {
            text-align: center;
            padding: 60px 20px;
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://via.placeholder.com/1200x500') center/cover no-repeat;
        }
        .hero h2 {
            font-size: 2.5em;
            margin-bottom: 20px;
        }
        .hero p {
            font-size: 1.2em;
        }
        .section {
            padding: 40px 20px;
            max-width: 1000px;
            margin: auto;
        }
        footer {
            background-color: #cc5500;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>
<body>
    <header>
        <h1>S&M Bar</h1>
        <p>O lugar onde a noite nunca acaba</p>
    </header>
    <nav>
        <a href="#home">Home</a>
        <a href="#cardapio">Cardápio</a>
        <a href="#eventos">Eventos</a>
        <a href="#contato">Contato</a>
    </nav>
    <section class="hero" id="home">
        <h2>Bem-vindo ao S&M Bar</h2>
        <p>Drinks incríveis, música boa e uma vibe inesquecível</p>
    </section>
    <section class="section" id="cardapio">
        <h2>Cardápio</h2>
        <p>Em breve você poderá conferir nossos drinks e petiscos especiais.</p>
    </section>
    <section class="section" id="eventos">
        <h2>Eventos</h2>
        <p>Fique ligado nas nossas festas, shows e promoções especiais.</p>
    </section>
    <section class="section" id="contato">
        <h2>Contato</h2>
        <p>Email: contato@smbar.com | WhatsApp: (99) 99999-9999</p>
        <p>Endereço: Rua Exemplo, 123 - Cidade/Estado</p>
    </section>
    <footer>
        <p>&copy; 2025 S&M Bar - Todos os direitos reservados</p>
    </footer>
</body>
</html>
