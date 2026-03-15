<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu Site</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    
    <header>
        
        <nav>
            <div class="logo">MeuSite</div>
            <div class="menu-toggle">☰</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#sobre">Sobre</a></li>
                <li><a href="#servicos">Serviços</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
        </nav>
    </header>

    <main>

        <section id="home" class="hero">
             <img src="sua-imagem.jpg" alt="Imagem de capa do site" class="hero-image">
    <div class="hero-content">

            <h1>Bem-vindo ao Meu Site</h1>
            <p>Um site moderno e responsivo. </p>
            <a href="#contato" class="btn">Entre em Contato</a>
        </section>

        <section id="servicos">
            <h2 class="text-center mb-2">Nossos Serviços</h2>
            <div class="cards">
                <div class="card">
                    <h3>Web Design</h3>
                    <p>Criação de sites modernos e responsivos com as melhores práticas de design.</p>
                </div>
                <div class="card">
                    <h3>Desenvolvimento</h3>
                    <p>Desenvolvimento de aplicações web personalizadas para sua necessidade.</p>
                </div>
                <div class="card">
                    <h3>SEO</h3>
                    <p>Otimização para mecanismos de busca e melhores posições no Google.</p>
                </div>
            </div>
        </section>

        <section id="sobre" class="sobre">
            <div>
                <h2>Sobre Nós</h2>
                <p style="margin: 1rem 0;">Somos uma empresa dedicada a criar soluções digitais incríveis para nossos clientes. Com anos de experiência no mercado, entregamos projetos de alta qualidade que superam as expectativas.</p>
                <p>Nossa equipe é formada por profissionais apaixonados por tecnologia e design, sempre atualizados com as últimas tendências do mercado.</p>
            </div>
            <div class="sobre-imagem">
                <span>Nossa Equipe</span>
            </div>
        </section>

        <section id="contato" class="contato">
            <h2>Entre em Contato</h2>
            <form>
                <input type="text" placeholder="Seu nome" required>
                <input type="email" placeholder="Seu e-mail" required>
                <textarea placeholder="Sua mensagem" required></textarea>
                <button type="submit">Enviar Mensagem</button>
            </form>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 MeuSite. Todos os direitos reservados para luiz posan.</p>
    </footer>

    <script>
        // Menu responsivo simples
        document.querySelector('.menu-toggle').addEventListener('click', function() {
            const navLinks = document.querySelector('.nav-links');
            if (navLinks.style.display === 'flex') {
                navLinks.style.display = 'none';
            } else {
                navLinks.style.display = 'flex';
                navLinks.style.flexDirection = 'column';
                navLinks.style.position = 'absolute';
                navLinks.style.top = '60px';
                navLinks.style.left = '0';
                navLinks.style.width = '100%';
                navLinks.style.background = '#667eea';
                navLinks.style.padding = '1rem';
            }
        });
    </script>
</body>
</html>
