# Mindz-site
Site da nova equipe de novatos de TI
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MINDZ | Dev Team</title>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        /* --- RESET & VARIÁVEIS --- */
        :root {
            --bg-color: #050505;
            --card-bg: #111111;
            --primary: #8a2be2; /* Roxo principal */
            --accent: #d946ef;  /* Roxo rosado */
            --text-main: #ffffff;
            --text-muted: #a0a0a0;
            --glow: 0 0 15px rgba(138, 43, 226, 0.5);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html { scroll-behavior: smooth; }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: 'JetBrains Mono', monospace;
            line-height: 1.6;
            overflow-x: hidden;
        }

        a { text-decoration: none; color: inherit; transition: 0.3s; }
        ul { list-style: none; }

        /* --- HEADER --- */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 5%;
            background: rgba(5, 5, 5, 0.9);
            border-bottom: 1px solid #222;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            backdrop-filter: blur(10px);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary);
            text-shadow: var(--glow);
            letter-spacing: 2px;
        }

        .logo span { color: #fff; }

        nav ul { display: flex; gap: 30px; }
        nav a:hover { color: var(--primary); text-shadow: var(--glow); }

        /* --- HERO SECTION --- */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: radial-gradient(circle at center, #1a0529 0%, var(--bg-color) 70%);
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 20px;
            background: linear-gradient(90deg, #fff, var(--primary), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: pulse 3s infinite;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-muted);
            max-width: 600px;
            margin-bottom: 40px;
        }

        .btn {
            padding: 12px 30px;
            border: 2px solid var(--primary);
            color: var(--primary);
            font-weight: bold;
            border-radius: 5px;
            background: transparent;
            cursor: pointer;
            box-shadow: var(--glow);
        }

        .btn:hover {
            background: var(--primary);
            color: #fff;
            box-shadow: 0 0 30px var(--primary);
        }

        /* --- MEMBROS (CARD SEM FOTO) --- */
        .team-section {
            padding: 100px 5%;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            margin-bottom: 60px;
            color: var(--primary);
            border-bottom: 2px solid #222;
            display: inline-block;
            padding-bottom: 10px;
            /* Centraliza o titulo com display inline */
            position: relative; 
            left: 50%;
            transform: translateX(-50%);
        }

        .team-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .member-card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 10px;
            border: 1px solid #222;
            text-align: center;
            transition: transform 0.3s, border-color 0.3s;
        }

        .member-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
        }

        .avatar-placeholder {
            width: 100px;
            height: 100px;
            background: linear-gradient(135deg, #222, #000);
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 2px solid var(--primary);
            font-size: 2rem;
            color: var(--primary);
            box-shadow: inset 0 0 20px rgba(138, 43, 226, 0.2);
        }

        .member-card h3 { margin-bottom: 5px; color: #fff; }
        .member-card span { display: block; font-size: 0.9rem; color: var(--primary); margin-bottom: 15px; }
        .member-card p { font-size: 0.85rem; color: var(--text-muted); }

        /* --- PROJETOS (Estilo Terminal) --- */
        .projects-section {
            padding: 100px 5%;
            background-color: #080808;
        }

        .project-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }

        .project-card {
            background: var(--card-bg);
            border-radius: 8px;
            overflow: hidden;
            border: 1px solid #333;
            transition: 0.3s;
            position: relative;
        }

        .project-card:hover {
            border-color: var(--primary);
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            transform: translateY(-5px);
        }

        .terminal-header {
            background: #1a1a1a;
            padding: 10px 15px;
            border-bottom: 1px solid #333;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .dot { width: 10px; height: 10px; border-radius: 50%; }
        .red { background: #ff5f56; }
        .yellow { background: #ffbd2e; }
        .green { background: #27c93f; }

        .card-content { padding: 25px; }

        .project-card h3 { font-size: 1.4rem; color: #fff; margin-bottom: 10px; }
        .project-card p { font-size: 0.9rem; color: var(--text-muted); margin-bottom: 20px; }

        .tech-stack {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 20px;
        }

        .tech {
            font-size: 0.75rem;
            padding: 4px 10px;
            border: 1px solid var(--primary);
            color: var(--primary);
            border-radius: 4px;
            background: rgba(138, 43, 226, 0.1);
        }

        .project-links { display: flex; gap: 15px; }
        .link-icon { color: #fff; font-size: 1.2rem; transition: 0.2s; }
        .link-icon:hover { color: var(--accent); }

        /* --- FOOTER --- */
        footer {
            text-align: center;
            padding: 40px;
            border-top: 1px solid #222;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        /* --- ANIMAÇÕES --- */
        @keyframes pulse {
            0% { filter: brightness(100%); }
            50% { filter: brightness(130%); text-shadow: 0 0 20px var(--primary); }
            100% { filter: brightness(100%); }
        }

        /* Responsividade */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            nav { display: none; }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">MIND<span>Z</span>_</div>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#team">Equipe</a></li>
                <li><a href="#projects">Projetos</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero" id="home">
        <h1>&lt;MINDZ /&gt;</h1>
        <p>Codificando o futuro, uma linha de cada vez. Somos um coletivo de desenvolvedores focados em inovação.</p>
        <a href="#team" class="btn">CONHECER O TIME</a>
    </section>

    <section class="team-section" id="team">
        <h2 class="section-title">Nossos Agentes</h2>
        
        <div class="team-grid">
            <div class="member-card">
                <div class="avatar-placeholder"><i class="fas fa-code"></i></div>
                <h3>Dev One</h3>
                <span>Fullstack Developer</span>
                <p>Especialista em quebrar loops infinitos e café.</p>
            </div>
            <div class="member-card">
                <div class="avatar-placeholder"><i class="fas fa-terminal"></i></div>
                <h3>Dev Two</h3>
                <span>Backend Engineer</span>
                <p>Mestre em Python e arquitetura de servidores.</p>
            </div>
            <div class="member-card">
                <div class="avatar-placeholder"><i class="fas fa-paint-brush"></i></div>
                <h3>Dev Three</h3>
                <span>UI/UX Designer</span>
                <p>Transformando wireframes em interfaces incríveis.</p>
            </div>
             <div class="member-card">
                <div class="avatar-placeholder"><i class="fas fa-bug"></i></div>
                <h3>Dev Four</h3>
                <span>Tester / QA</span>
                <p>Encontrando bugs que nem existiam ainda.</p>
            </div>
        </div>
    </section>

    <section class="projects-section" id="projects">
        <h2 class="section-title">System Logs (Projetos)</h2>

        <div class="project-grid">
            <div class="project-card">
                <div class="terminal-header">
                    <div class="dot red"></div><div class="dot yellow"></div><div class="dot green"></div>
                </div>
                <div class="card-content">
                    <h3>MINDZ Security</h3>
                    <p>Ferramenta de pentest para verificar vulnerabilidades.</p>
                    <div class="tech-stack">
                        <span class="tech">Python</span><span class="tech">Shell</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="link-icon"><i class="fab fa-github"></i></a>
                    </div>
                </div>
            </div>

            <div class="project-card">
                <div class="terminal-header">
                    <div class="dot red"></div><div class="dot yellow"></div><div class="dot green"></div>
                </div>
                <div class="card-content">
                    <h3>Neon Commerce</h3>
                    <p>E-commerce com pagamentos via criptomoedas.</p>
                    <div class="tech-stack">
                        <span class="tech">React</span><span class="tech">Node.js</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="link-icon"><i class="fab fa-github"></i></a>
                    </div>
                </div>
            </div>

            <div class="project-card">
                <div class="terminal-header">
                    <div class="dot red"></div><div class="dot yellow"></div><div class="dot green"></div>
                </div>
                <div class="card-content">
                    <h3>Discord Bot Z</h3>
                    <p>Bot para moderação e música em servidores.</p>
                    <div class="tech-stack">
                        <span class="tech">JS</span><span class="tech">Discord.js</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="link-icon"><i class="fab fa-github"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2024 MINDZ Team. All systems operational.</p>
    </footer>

</body>
</html>
      </body>
