<template>
  <div class="home">
    <div class="hero-section">
      <div class="hero-bg">
        <img
          src="../assets/p19.png"
          alt=""
          class="hero-img"
          loading="eager"
        />
      </div>
      <div class="hero-header">
        <img src="../assets/Logo.png" alt="Logo" class="hero-logo" />
        <nav class="hero-nav">
          <router-link to="/">HOME</router-link>
          <router-link to="/projects">NOS PRODUITS</router-link>
          <router-link to="/about">FICHES TECHNIQUE</router-link>
          <router-link to="/services">CONTACT</router-link>
        </nav>
      </div>
      <span class="hero-label">PLASTIC SKHIRAT</span>
      <div class="hero-content">
        <div class="hero-text">
          <!-- hero-label moved above -->
        </div>
      </div>
    </div>
    <div class="hero-info">
      <div class="hero-info-block">
        <h2 class="hero-info-title">PLASTIC<br>SKHIRAT</h2>
        <button class="hero-info-btn">NOS PRODUITS</button>
      </div>
      <div class="hero-info-features">
        <div class="feature">
          <span class="feature-icon" style="background:#FF9900"></span>
          <h3>PROFESSIONAL TEAM</h3>
          <p>Equipe professionnelle et expérimentée.</p>
        </div>
        <div class="feature">
          <span class="feature-icon" style="background:#FF9900"></span>
          <h3>WE BUILD WITH LOVE</h3>
          <p>Nous construisons avec passion et précision.</p>
        </div>
        <div class="feature">
          <span class="feature-icon" style="background:#FF9900"></span>
          <h3>WE DELIVER ON TIME</h3>
          <p>Livraison dans les délais garantis.</p>
        </div>
      </div>
    </div>

    <!-- Section produits PVC -->
    <section class="products-section">
      <h2 class="products-title">NOS PRODUITS PVC</h2>
      <div class="products-list">
        <div class="product-item product-item-large">
          <div class="product-desc product-desc-large">
            <h2 class="product-title">TUBES PVC</h2>
            
            <p class="product-note">
              Nos tubes en PVC (polychlorure de vinyle) sont conçus pour offrir résistance, durabilité et fiabilité dans vos installations hydrauliques et industrielles. Ils conviennent parfaitement aux réseaux d’adduction d’eau, à la distribution d’eau potable, au transport de fluides alimentaires ou industriels, ainsi qu’aux systèmes d’irrigation et de piscines.
            </p>

            <p>Nos tubes garantissent :</p>
            <ul class="product-list">
              <li>Une excellente résistance à la pression et à la corrosion.</li>
              <li>Une longue durée de vie, même en conditions difficiles.</li>
              <li>Une parfaite étanchéité pour éviter toute fuite.</li>
              <li>Une installation simple et rapide.</li>
              <li>Une compatibilité avec les normes internationales de qualité.</li>
            </ul>

            <button class="product-btn">LIRE PLUS</button>
          </div>

          <div class="product-imgs">
            <img src="../assets/pvc-press.webp" alt="Tubes PVC pression" class="product-img-large" />
          </div>
        </div>

        <div class="product-item">
          <img src="../assets/pvc-assai.jpg" alt="Tubes PVC assainissement" class="product-img" />
          <div class="product-desc">
            <h3>TUBES PVC ASSAINISSEMENT</h3>
            <p>
              Nos tubes en PVC pour assainissement sont spécialement conçus pour le transport des eaux usées et pluviales dans les réseaux d’évacuation gravitaires.
              Fabriqués à partir de PVC rigide (PVC-U), ils offrent une grande résistance aux chocs, à la corrosion et aux agents chimiques, garantissant une longévité élevée même dans des conditions d’enfouissement difficiles.
            </p>
            <p>Nos tubes garantissent :</p>
            <ul>
              <li>Une excellente résistance à la pression et à la corrosion.</li>
              <li>Une parfaite étanchéité des jonctions grâce à des emboîtures à joints intégrés.</li>
              <li>Une pose facile et rapide sur chantier.</li>
              <li>Une excellente résistance mécanique et chimique.</li>
              <li>Une conformité aux normes NM ISO 4435 / EN 1401-1 pour les systèmes d’assainissement sans pression.</li>
            </ul>
          </div>
        </div>

        <div class="product-item reverse">
          <img src="../assets/pvc-evac.jpg" alt="Tubes PVC évacuation" class="product-img" />
          <div class="product-desc">
            <h3>TUBES PVC ÉVACUATION</h3>
            <p>
              Nos tubes en PVC pour évacuation sont destinés au transport des eaux usées domestiques et pluviales en régime gravitaire.
              Légers, durables et faciles à installer, ils assurent un écoulement optimal grâce à leur surface intérieure lisse, limitant ainsi les risques d’obstruction.
            </p>
            <p>Nos tubes garantissent :</p>
            <ul>
              <li>Une grande résistance aux chocs et à la corrosion.</li>
              <li>Une parfaite étanchéité des assemblages par emboîture à joint.</li>
              <li>Une pose rapide et un entretien minimal.</li>
              <li>Une excellente durabilité dans le temps.</li>
              <li>Une conformité aux normes NM ISO 3633 / EN 1329-1 pour les systèmes d’évacuation sans pression.</li>
            </ul>
          </div>
        </div>

        <div class="product-item">
          <img src="../assets/pvc-forra.png" alt="Tubes PVC forage" class="product-img" />
          <div class="product-desc">
            <h3>TUBES PVC FORAGE</h3>
             
    <p>
        Nos tubes PVC de forage sont conçus pour le captage et la remontée d’eau dans les puits et forages profonds. 
        Fabriqués en PVC rigide (PVC-U) de haute qualité, ils résistent parfaitement à la pression interne, 
        à la corrosion et aux agents chimiques présents dans le sol.<br><br>
        Nos tubes garantissent :
    </p>
    <ul>
        <li>Une excellente résistance mécanique et chimique.</li>
        <li>Une grande stabilité dimensionnelle pour les forages profonds.</li>
        <li>Une parfaite étanchéité entre les éléments de la colonne.</li>
        <li>Une installation simple, rapide et sécurisée.</li>
        <li>Une conformité aux normes NM ISO 4422 / EN ISO 1452 pour les applications sous pression.</li>
    </ul>
</div>
        </div>
      </div>
    </section>

    <!-- Footer inspiré de ton screenshot -->
    <footer class="site-footer">
      <div class="footer-cta">
        <p>Une question sur nos produits ? Notre équipe est là pour vous aider.</p>
        <a class="cta-btn" href="/contact">CONTACTEZ-NOUS</a>
      </div>

      <div class="footer-main">
        <div class="footer-col footer-about">
          <img src="../assets/Logo.png" alt="Logo" class="footer-logo" />
          <p>
            Fondée en 1992, Plastic Skhirat met son expertise au service de la production de tubes en PVC pour l’assainissement, le forage et l’évacuation. Alliant innovation et durabilité, l’entreprise s’engage à fournir des produits fiables répondant aux exigences les plus strictes du secteur.
          </p>
        </div>

        <div class="footer-col footer-contacts">
          <h4>SIÈGE ET USINE:</h4>
          <ul>
            <li>Sud Route Principale N 1. Ain Bouyba N° 4397 - Skhirate (M)</li>
            <li>📞 +212 5-37-74-25-90</li>
            <li>📠 +212 5-37-74-25-38</li>
            <li>✉ plastic_skhirat@yahoo.fr</li>
          </ul>
        </div>

        
      </div>

      <div class="footer-bottom">
        <p>© Plastic Skhirat — Tous droits réservés</p>
      </div>
    </footer>
  </div>
</template>

<style>
/* reset global pour enlever tout espace blanc en haut */
html, body, #app {
  margin: 0;
  padding: 0;
  height: 100%;
  box-sizing: border-box;
}

/* s'assurer que la racine du composant n'ajoute pas d'espace */
.home {
  margin: 0;
  padding: 0;
  width: 100%;
  overflow-x: hidden;
}
.hero-section {
  margin-top: 0;
  padding-top: 0;
}
</style>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700&family=Open+Sans:wght@300;400;600&display=swap');

:root{
  --title-font: 'Montserrat', sans-serif;
  --text-font: 'Open Sans', sans-serif;
  --brand-blue: #0D3B66;
  --text-dark: #444;
}

/* Appliquer Open Sans au texte de la page (composant scoped) */
.home,
.hero-section,
.products-section,
.product-desc,
.product-list,
p,
ul,
li,
button {
  font-family: var(--text-font);
}

/* Titres utilisent Montserrat */
.products-title,
.product-title,
.products-list .product-desc h3,
.products-list .product-desc h2,
.products-list .product-desc .card-title {
  color: #0D3B66;
}

/* Paragraphes et items de liste en gris foncé */
.product-desc p,
.product-note,
.products-list .product-desc p,
.products-list .product-desc li,
.product-list li,
.card-intro,
.card-text,
.card-list li {
  color: #444;
}

/* Titres en bleu foncé */
.products-title,
.product-title,
.products-list .product-desc h3,
.product-desc p,
.product-list li {
  /* pas d'!important par défaut, mais disponible si besoin */
}

body {
  background: #AFAFAF;
}

/* remove default browser gaps and ensure hero starts at the very top */
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  box-sizing: border-box;
}

/* ensure component root and hero have no top margin/padding */
.home {
  margin: 0;
  padding: 0;
  width: 100%;
  overflow-x: hidden;
}
.hero-section {
  margin-top: 0;
  padding-top: 0;
}

.hero-section {
  position: relative;
  width: 100%;             /* remplacer 100vw par 100% */
  height: 100vh;
  min-height: 600px;
  overflow: hidden;
  background: #fff;
}
.hero-bg {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background-color: #000; /* fallback si l'image met du temps à charger */
  z-index: 1;
}
/* image réelle pour profiter de srcset / object-fit */
.hero-bg .hero-img {
  width: 100%;
  height: 100%;
  object-fit: cover;           /* remplit horizontalement en centrant */
  object-position: center center;
  display: block;
  -webkit-transform: translateZ(0);
  transform: translateZ(0);
  image-rendering: auto;
  filter: none; /* retire filtres qui dégradent la photo */
}
.hero-header {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  padding: 24px 48px 0 48px;
}
.hero-logo {
  width: 100px;
  margin-bottom: 16px;
}
.hero-nav {
  display: flex;
  gap: 32px;
  font-size: 1.1rem;
  font-weight: bold;
}
.hero-nav a {
  color: #222;
  text-decoration: none;
  padding: 8px 16px;
  border-radius: 4px;
  transition: background 0.2s;
}
.hero-nav a.router-link-exact-active {
  background: #FF9900;
  color: #fff;
}
.hero-content {
  position: absolute;
  top: 50%;
  left: 10%;
  transform: translateY(-50%);
  z-index: 3;
  color: #fff;
  text-align: left;
}
.hero-label {
  display: inline-block;
  background: #0080FF;
  color: #fff;
  font-weight: bold;
  padding: 4px 16px;
  border-radius: 4px;
  margin-bottom: 16px;
  font-size: 5rem;
  margin-left: -180px;
}
.hero-info {
  display: flex;
  background: #AFAFAF;
  padding: 48px 0 0 0;
  justify-content: center;
  gap: 48px;
}
.hero-info-block {
  background: #f7f7f7;
  padding: 32px 40px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  text-align: left;
  margin-bottom: 30px;
}
.hero-info-title {
  font-size: 2.2rem;
  font-weight: bold;
  margin-bottom: 16px;
}
.hero-info-btn {
  background: #ff9900;
  color: #fff;
  border: none;
  padding: 10px 28px;
  font-size: 1rem;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}
.hero-info-features {
  display: flex;
  gap: 32px;
  align-items: flex-start;
  background: #AFAFAF;
}
.feature {
  background: #f7f7f7;
  padding: 24px 32px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  text-align: left;
  min-width: 180px;
}
.feature-icon {
  display: inline-block;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  margin-bottom: 12px;
}

/* Styles produits PVC */
.products-section {
  background: #fff;
  margin: 48px 0 0 0;
  padding: 32px 0;
  width: 100vw;
  max-width: none;
  border-radius: 0;
  box-shadow: none;
}
.products-title {
  text-align: center;
  font-size: 2.5rem;
  font-weight: bold;
  margin-bottom: 32px;
  color: #222;
}
.products-list {
  display: flex;
  flex-direction: column;
  gap: 64px;
  align-items: stretch;
}
.product-item,
.product-item-large {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  background: #ffffff;                     /* fond blanc */
  border-radius: 16px;                     /* coins arrondis */
  box-shadow: 0 8px 24px rgba(13, 59, 102, 0.08); /* légère ombre */
  padding: 48px;
  margin: 0 auto;
  max-width: 1200px;
  width: 100%;
  min-height: 350px;
  transition: transform 0.28s ease, box-shadow 0.28s ease;
  will-change: transform, box-shadow;
}

/* Prevent accidental clipping and allow smooth horizontal move */
.product-item,
.product-item-large {
  overflow: visible;
}

/* Hover: move image slightly outward to avoid covering text
   - when image is on the left (reverse), shift it further left
   - when image is on the right (normal), shift it slightly right
*/
.product-item:hover .product-img-large,
.product-item:hover .product-img {
  transform: translateX(10px) scale(1.04);
  transition: transform 0.4s ease;
}

.product-item.reverse:hover .product-img-large,
.product-item.reverse:hover .product-img {
  transform: translateX(-22px) scale(1.04);
  transition: transform 0.4s ease;
}

/* Disable horizontal shift on small screens (stacked layout) */
@media (max-width: 900px) {
  /* Empiler les cartes : image au-dessus du texte sur mobile */
  .product-item,
  .product-item-large {
    flex-direction: column-reverse; /* par défaut image au-dessus */
    align-items: center;
    padding: 28px;
    min-height: auto;
  }

  /* Si la carte a la classe reverse (image déjà à gauche sur desktop),
     garder l'image en haut aussi (colonne normale) */
  .product-item.reverse,
  .product-item.reverse.product-item-large {
    flex-direction: column;
  }

  /* Texte : occupe toute la largeur sous l'image */
  .product-desc,
  .product-desc-large {
    padding-right: 0;
    width: 100%;
    order: 2;
  }

  /* Image : occupe la largeur disponible et apparaît en premier */
  .product-imgs,
  .product-item > img,
  .product-img,
  .product-img-large {
    width: 100%;
    max-width: 420px;
    order: 1;
    transform: none !important;
    margin: 0 0 18px 0;
    display: block;
  }

  .product-imgs {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 0;
    box-sizing: border-box;
  }

  /* Annuler tout déplacement/zoom horizontal à l'état hover sur mobile */
  .product-item:hover .product-img,
  .product-item:hover .product-img-large,
  .product-item.reverse:hover .product-img,
  .product-item.reverse:hover .product-img-large {
    transform: none !important;
  }
}

.product-item:hover,
.product-item-large:hover {
  transform: translateY(-10px); /* élévation */
  box-shadow: 0 20px 40px rgba(13,59,102,0.12); /* ombre plus marquée */
}

.product-img-large,
.product-img {
  transition: transform 0.4s ease; /* douceur du zoom */
  transform-origin: center center;
}

.product-item:hover .product-img-large,
.product-item:hover .product-img {
  transform: scale(1.04); /* léger zoom */
}

.product-item.reverse {
  flex-direction: row-reverse;
}
.product-desc,
.product-desc-large {
  flex: 1;
  padding-right: 32px;
  text-align: left;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.product-title {
  /* Taille, graisse, espacement et couleur uniquement — police laissée inchangée */
  font-weight: 700;
  font-size: 36px;
  letter-spacing: 1px;
  color: #0D3B66;
  margin-bottom: 16px;
}

/* Paragraphe : taille, interligne et couleur uniquement — police laissée inchangée */
.product-desc p,
.product-note,
.product-item .product-desc p {
  font-size: 18px;
  line-height: 1.6;
  color: #555;
  margin: 0 0 16px 0;
}

/* Appliquer le même style que .product-title aux autres titres des produits */
.products-list .product-desc h3,
.products-list .product-desc h2.product-title,
.products-list .product-desc h3.product-subtitle {
  font-weight: 700;
  font-size: 36px;
  letter-spacing: 1px;
  color: #0D3B66;
  margin-bottom: 16px;
}

/* Ajuster les sous-titres spécifiques si nécessaire */
.product-subtitle {
  font-size: 36px; /* remplace l'ancienne 1.3rem si besoin */
  color: #0D3B66;
  margin-bottom: 16px;
}

.product-hr {
  width: 80px;
  border: none;
  border-top: 2px solid #1a3c6c;
  margin-bottom: 16px;
}
.product-list {
  margin-bottom: 24px;
  color: #444;
  font-size: 1.1rem;
  padding-left: 0;
  list-style: none;
}
.product-list li {
  margin-bottom: 8px;
  position: relative;
  padding-left: 12px;
}
.product-list li:before {
  content: "· ";
  color: #444;
  position: absolute;
  left: 0;
}
.product-note {
  margin-bottom: 24px;
  color: #444;
  font-size: 1rem;
}
.product-btn {
  display: inline-block;
  background: var(--brand-blue);
  color: #fff;
  border: none;
  padding: 12px 28px;
  border-radius: 6px;
  cursor: pointer;
  font-family: var(--text-font);
  font-weight: 600;
  font-size: 1rem;
  line-height: 1;
  transition: background 0.18s ease, transform 0.12s ease, box-shadow 0.12s ease;
  align-self: flex-start;
  box-shadow: 0 4px 10px rgba(13,59,102,0.08);
}
.product-btn:hover {
  background: #08304a; /* plus foncé */
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(13,59,102,0.12);
}
.product-imgs {
  flex: 0 0 48%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  box-sizing: border-box;
  background: transparent;
  margin-top: 3cm;

  /* décaler toutes les images de 0.5cm vers la gauche */
  transform: translateX(-0.5cm);
}

/* quand l'image est à gauche (reverse), appliquer le même décalage */
.product-item.reverse .product-imgs {
  align-items: center;
  margin-top: 5cm;
  transform: translateX(-0.5cm);
}

/* annuler le décalage sur petits écrans */
@media (max-width: 900px) {
  .product-imgs,
  .product-item.reverse .product-imgs {
    margin-top: 0;
    transform: none;
  }
}

/* Taille et position de l'image (place l'image dans le carré rouge) */
.product-img-large,
.product-img {
  width: 520px;
  max-width: 100%;
  max-height: 420px;
  height: auto;
  border-radius: 12px;
  object-fit: contain;        /* change en 'cover' si tu veux qu'elle remplisse en rognt */
  background: #fff;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  display: block;
  margin: 0;
}

/* Responsiveness */
@media (max-width: 1100px) {
  .product-img-large,
  .product-img { width: 420px; max-height: 360px; }
}
@media (max-width: 900px) {
  .product-item { flex-direction: column; align-items: center; }
  .product-imgs { width: 100%; align-items: center; padding: 16px 0 0 0; height: auto; }
  .product-img-large,
  .product-img { width: 80%; max-width: 360px; max-height: none; }
}

/* Paragraphes et items de liste — même style que le tube PVC */
.products-list .product-desc p,
.products-list .product-desc .product-note,
.products-list .product-desc ul,
.products-list .product-desc li,
.products-list .product-desc .product-list li,
.product-list li {
  font-family: inherit;     /* ne change pas la police globale */
  font-size: 18px;
  line-height: 1.6;
  color: #555;
  word-spacing: 0.2px;
  margin: 0 0 12px 0;
}

/* conserver l'affichage des puces existant (si vous utilisez .product-list sans puces, laissez-le) */
.products-list .product-desc ul {
  padding-left: 18px;
  list-style: disc;
}

/* trait décoratif bleu sous chaque titre (60x3px) */
.product-title::after,
.products-list .product-desc h3::after {
  content: "";
  display: block;
  width: 60px;
  height: 3px;
  background: var(--brand-blue);
  border-radius: 2px;
  margin-top: 12px;
}

/* petite variante pour titres plus serrés */
.product-title,
.products-list .product-desc h3 {
  margin-bottom: 8px; /* ajuste si besoin */
}

/* Respecter les préférences d'animation de l'utilisateur */
@media (prefers-reduced-motion: reduce) {
  .product-item,
  .product-item-large,
  .product-img-large,
  .product-img {
    transition: none !important;
    transform: none !important;
    box-shadow: none !important;
  }
}

/* Décaler toutes les images de 0.5cm vers la gauche et ajuster le hover (override) */
.product-img,
.product-img-large,
.product-item > img {
  transform: translateX(-0.5cm);
  transition: transform 0.36s ease;
  will-change: transform;
}

/* Hover : conserver le décalage initial (-0.5cm) puis ajouter un petit déplacement + zoom */
.product-item:hover .product-img,
.product-item:hover .product-img-large,
.product-item:hover > img {
  transform: translateX(calc(-0.5cm + 10px)) scale(1.04);
}

/* Pour les cartes 'reverse' (image à gauche) : accentuer le déplacement vers la gauche au hover */
.product-item.reverse:hover .product-img,
.product-item.reverse:hover .product-img-large,
.product-item.reverse:hover > img {
  transform: translateX(calc(-0.5cm - 22px)) scale(1.04);
}

/* Annuler les translations sur petits écrans (layout empilé) */
@media (max-width: 900px) {
  .product-img,
  .product-img-large,
  .product-item > img,
  .product-item:hover .product-img,
  .product-item:hover .product-img-large,
  .product-item:hover > img,
  .product-item.reverse:hover .product-img,
  .product-item.reverse:hover .product-img-large,
  .product-item.reverse:hover > img {
    transform: none;
  }
}

/* FOOTER */
.site-footer {
  background: #f7f7f7;
  color: var(--text-dark);
  font-family: var(--text-font);
  margin-top: 48px;
}

/* CTA bleu en haut du footer -> fond orange et texte centré */
.footer-cta {
  background: #FF9900; /* nouveau fond */
  color: #fff;
  display: flex;
  justify-content: center; /* centre horizontalement le contenu */
  align-items: center;
  text-align: center;      /* centre le texte à l'intérieur */
  padding: 22px 40px;
  gap: 20px;
  flex-wrap: wrap;
}

/* forcer le paragraphe à être centré */
.footer-cta p {
  margin: 0;
  font-size: 20px;
  font-style: italic;
  opacity: 0.95;
  text-align: center;
  width: 100%;
}

/* bouton centré et espacé correctement */
.cta-btn {
  border: 1px solid rgba(255,255,255,0.6);
  color: #fff;
  padding: 10px 20px;
  border-radius: 4px;
  text-decoration: none;
  font-weight: 600;
  display: inline-block;
  margin-top: 8px;
}
.cta-btn:hover { background: rgba(255,255,255,0.06); }

/* Footer main area */
.footer-main {
  max-width: 1180px;
  margin: 36px auto;
  display: flex;
  gap: 40px;
  padding: 0 20px 36px;
}
.footer-col { flex: 1; min-width: 220px; }
.footer-about { flex: 1.6; }
.footer-logo { width: 140px; display: block; margin-bottom: 12px; }
.footer-about p { color: #6b6b6b; line-height: 1.6; margin: 0 0 8px 0; }

/* Contacts / links */
.footer-contacts h4,
.footer-more h4 {
  color: var(--brand-blue);
  font-family: var(--title-font);
  margin-bottom: 12px;
  font-size: 16px;
}
.footer-contacts ul,
.footer-more ul { list-style: none; padding: 0; margin: 0; color: #666; line-height: 1.8; }
.footer-links a { color: #444; text-decoration: none; }
.footer-links a:hover { text-decoration: underline; }

/* Bottom line */
.footer-bottom {
  border-top: 1px solid rgba(0,0,0,0.06);
  padding: 14px 20px;
  text-align: center;
  font-size: 14px;
}

/* Footer small-screen adjustments */
.footer-about,
.footer-contacts,
.footer-more {
  text-align: left;
}

.footer-logo {
  margin: 0 auto 12px;
}

.footer-main {
  flex-direction: column;
  gap: 24px;
  margin: 24px auto;
  padding: 0 16px 24px;
}

.footer-cta {
  flex-direction: column;
  text-align: center;
  gap: 12px;
  padding: 18px;
}

/* Responsive footer */
@media (max-width: 900px) {
  .footer-main { padding: 0 12px; }
  .footer-col { min-width: 0; }
  .footer-logo { margin: 0 0 12px 0; }
}

/* fin des styles */
</style>
