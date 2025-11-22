<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- Fonte profissional (Inter) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    
    <!-- O Flask vai ligar o seu ficheiro de design aqui -->
    <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
    
    <title>{% block title %}Arley Barbearia{% endblock %}</title>
</head>
<body>

    <!-- Cabeçalho Fixo -->
    <header class="navbar">
        <div class="container">
            <h1 class="logo">Arley Barbearia</h1>
            <nav class="nav-links">
                <a href="#cortes">Nossos Cortes</a>
                <a href="#agendamento">Agendar</a>
                <a href="#localizacao">Localização</a>
            </nav>
        </div>
    </header>

    <!-- O conteúdo principal de cada página será injetado aqui -->
    <main>
        {% block content %}{% endblock %}
    </main>

    <!-- Rodapé -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2025 Arley Barbearia. Todos os direitos reservados.</p>
        </div>
    </footer>

    <!-- O Flask vai ligar o seu ficheiro JavaScript aqui -->
    <script src="{{ url_for('static', filename='script.js') }}"></script>
</body>
</html>
