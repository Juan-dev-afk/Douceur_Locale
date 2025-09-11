<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Douceur Locale — Boulangerie Artisanale</title>
  <meta name="description" content="Pains, croissants et gâteaux frais chaque jour — Douceur Locale (Douala). Commandez via WhatsApp." />
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <div class="brand">🍞 <strong>Douceur</strong> Locale</div>
      <nav id="nav" class="nav">
        <a href="#home">Accueil</a>
        <a href="#produits">Produits</a>
        <a href="#menu">Menu</a>
        <a href="#contact">Contact</a>
        <a class="btn primary" href="https://wa.me/237691882332" target="_blank" rel="noopener">Commander</a>
      </nav>
      <button id="burger" class="burger" aria-label="Ouvrir le menu">☰</button>
    </div>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="hero-inner container">
        <h1>Le goût du <span>fait-maison</span> chaque matin</h1>
        <p>Pains croustillants, croissants au beurre et gâteaux gourmands — fraîcheur garantie.</p>
        <div class="cta">
          <a class="btn primary" href="https://wa.me/237691882332" target="_blank" rel="noopener">Commander sur WhatsApp</a>
          <a class="btn ghost" href="#produits">Voir nos produits</a>
        </div>
      </div>
    </section>

    <section id="produits" class="section container">
      <h2>Nos produits vedettes</h2>
      <p class="lead">Des recettes traditionnelles, des ingrédients locaux et du savoir-faire artisanal.</p>

      <div class="grid cards">
        <article class="card">
          <img src="https://source.unsplash.com/800x600/?croissant,breakfast" alt="Croissant au beurre">
          <div class="card-body">
            <h3>Croissant Beurre</h3>
            <p>Feuilletage doré, cœur fondant — parfait pour le petit-déjeuner.</p>
            <a class="btn" href="#contact">Commander</a>
          </div>
        </article>

        <article class="card">
          <img src="https://source.unsplash.com/800x600/?bread,bakery" alt="Pain artisanal">
          <div class="card-body">
            <h3>Pain Tradition</h3>
            <p>Pain artisanal cuit chaque matin, mie aérée et croûte croustillante.</p>
            <a class="btn" href="#contact">Commander</a>
          </div>
        </article>

        <article class="card">
          <img src="https://source.unsplash.com/800x600/?cake,chocolate" alt="Gâteau au chocolat">
          <div class="card-body">
            <h3>Gâteau Chocolat</h3>
            <p>Gâteau moelleux et généreux, idéal pour vos fêtes et anniversaires.</p>
            <a class="btn" href="#contact">Commander</a>
          </div>
        </article>
      </div>
    </section>

    <section id="menu" class="section container">
      <h2>Menu & Tarifs</h2>
      <div class="menu-grid">
        <div class="menu-item"><span>Pain complet</span><strong>500 FCFA</strong></div>
        <div class="menu-item"><span>Croissant au beurre</span><strong>300 FCFA</strong></div>
        <div class="menu-item"><span>Gâteau au chocolat (part)</span><strong>600 FCFA</strong></div>
        <div class="menu-item"><span>Baguette tradition</span><strong>250 FCFA</strong></div>
        <div class="menu-item"><span>Tarte aux fruits</span><strong>1 800 FCFA</strong></div>
      </div>
    </section>

    <section id="contact" class="section container contact-section">
      <h2>Contact</h2>
      <div class="contact-grid">
        <div class="contact-info">
          <p>📍 Douala, Bonamoussadi</p>
          <p>📞 <a href="tel:+237691882332">+237 691 88 23 32</a></p>
          <p>💬 <a href="https://wa.me/237691882332" target="_blank" rel="noopener">WhatsApp</a></p>
          <p>✉️ <a href="mailto:douceur.locale@gmail.com">douceur.locale@gmail.com</a></p>
        </div>

        <form class="contact-form" onsubmit="event.preventDefault(); alert('Merci ! Nous vous répondrons rapidement.');">
          <label><input type="text" placeholder="Votre nom" required></label>
          <label><input type="email" placeholder="Votre email" required></label>
          <label><textarea rows="4" placeholder="Votre message" required></textarea></label>
          <button class="btn primary" type="submit">Envoyer</button>
        </form>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>© 2025 Douceur Locale — Tous droits réservés.</p>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>