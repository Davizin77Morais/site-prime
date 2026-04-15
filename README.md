# site-prime
site prime
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Prime Higienização</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f4f8ff;
}

/* MENU */
nav {
    background: white;
    padding: 15px 30px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

nav img {
    height: 50px;
}

/* HERO */
.hero {
    background: linear-gradient(135deg, #0a4da3, #1e90ff);
    color: white;
    text-align: center;
    padding: 90px 20px;
}

.hero h2 {
    font-size: 38px;
}

.hero p {
    margin-top: 15px;
    font-size: 18px;
}

.btn {
    display: inline-block;
    margin-top: 25px;
    padding: 15px 30px;
    background: #25D366;
    color: white;
    text-decoration: none;
    border-radius: 8px;
    font-weight: bold;
}

/* SEÇÕES */
section {
    padding: 60px 20px;
    text-align: center;
}

h3 {
    color: #0a4da3;
    margin-bottom: 20px;
    font-size: 28px;
}

/* SERVIÇOS */
.services {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.1);
}

/* GALERIA */
.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 15px;
}

.gallery img {
    width: 100%;
    border-radius: 10px;
}

/* CTA */
.cta {
    background: #0a4da3;
    color: white;
    padding: 50px 20px;
}

/* WHATSAPP */
.whatsapp {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #25D366;
    color: white;
    padding: 15px 18px;
    border-radius: 50%;
    font-size: 20px;
    text-decoration: none;
}

/* FOOTER */
footer {
    background: #001f4d;
    color: white;
    text-align: center;
    padding: 20px;
}
</style>

</head>

<body>

<!-- MENU COM LOGO -->
<nav>
    <img src="logo.png" alt="Prime Higienização">
</nav>

<!-- HERO -->
<div class="hero">
    <h2>Seu estofado novo de novo</h2>
    <p>Higienização profissional que elimina sujeira, ácaros e odores</p>
    <a class="btn" href="https://wa.me/5561998555709">Solicitar Orçamento</a>
</div>

<!-- SERVIÇOS -->
<section>
    <h3>Nossos Serviços</h3>
    <div class="services">
        <div class="card">Higienização de Sofás</div>
        <div class="card">Limpeza de Colchões</div>
        <div class="card">Cadeiras</div>
        <div class="card">Bancos Automotivos</div>
    </div>
</section>

<!-- DIFERENCIAL -->
<section>
    <h3>Garantia Prime</h3>
    <p>Se você não gostar do resultado, voltamos e refazemos o serviço.</p>
</section>

<!-- GALERIA -->
<section>
    <h3>Antes e Depois</h3>
    <div class="gallery">
        <img src="antes1.jpg">
        <img src="depois1.jpg">
        <img src="antes2.jpg">
    </div>
</section>

<!-- AVALIAÇÕES -->
<section>
    <h3>Clientes satisfeitos</h3>
    <div class="services">
        <div class="card">⭐⭐⭐⭐⭐<br>Excelente serviço, recomendo!</div>
        <div class="card">⭐⭐⭐⭐⭐<br>Sofá ficou novo mesmo!</div>
        <div class="card">⭐⭐⭐⭐⭐<br>Atendimento rápido e profissional</div>
    </div>
</section>

<!-- CTA FINAL -->
<div class="cta">
    <h3>Agende agora mesmo</h3>
    <a class="btn" href="https://wa.me/5561998555709">Falar no WhatsApp</a>
</div>

<!-- BOTÃO WHATSAPP -->
<a class="whatsapp" href="https://wa.me/5561998555709">📲</a>

<footer>
    <p>Prime Higienização © 2026</p>
</footer>

</body>
</html>
