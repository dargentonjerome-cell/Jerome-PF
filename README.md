# Jerome-PF
Portfolio frist try with AI
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Thème de base</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@400;500;600&display=swap');

/* ===== 1. LES COULEURS DU THÈME =====
   Change juste ces valeurs pour changer toute l'ambiance du site.
   Astuce : "ink" = fond très foncé, "panel" = un ton un peu plus clair
   pour les cartes/blocs, "accent" = la couleur qui attire l'œil. */
:root{
  --bg-ink:#0F1B2D;        /* fond principal (bleu nuit) */
  --bg-panel:#16283F;      /* fond des blocs/cartes */
  --text-paper:#E8E4D8;    /* couleur du texte (blanc cassé) */
  --text-muted:#8FA0B8;    /* texte secondaire, plus discret */
  --accent-copper:#C9803F; /* couleur d'accent principale (cuivre) */
  --accent-cyan:#5FB3AA;   /* couleur d'accent secondaire */
  --border-soft:rgba(232,228,216,0.12); /* bordures discrètes */
}

*{box-sizing:border-box; margin:0; padding:0;}

/* ===== 2. LE FOND =====
   Une couleur de fond + une grille très légère façon "plan technique".
   Tu peux juste garder background-color et virer le reste si tu veux un fond uni. */
body{
  background-color:var(--bg-ink);
  background-image:
    linear-gradient(rgba(232,228,216,0.06) 1px, transparent 1px),
    linear-gradient(90deg, rgba(232,228,216,0.06) 1px, transparent 1px);
  background-size:32px 32px;
  color:var(--text-paper);
  font-family:'IBM Plex Sans', sans-serif;
  line-height:1.6;
  min-height:100vh;
  padding:40px 24px;
}

/* ===== 3. LES TITRES =====
   Une police "monospace" (façon code) pour les titres = look technique.
   Une police normale pour le texte courant = plus lisible. */
h1, h2, h3{
  font-family:'IBM Plex Mono', monospace;
  font-weight:600;
}
h1{ font-size:36px; margin-bottom:12px; }
h2{ font-size:22px; margin-bottom:10px; }

/* ===== 4. UN BLOC / CARTE =====
   Réutilisable pour n'importe quel contenu que tu veux mettre en valeur. */
.card{
  background:var(--bg-panel);
  border:1px solid var(--border-soft);
  border-radius:6px;
  padding:24px;
  margin-bottom:20px;
}

/* ===== 5. UN BOUTON =====
   Version pleine (accent) et version discrète (contour). */
.btn{
  display:inline-block;
  font-family:'IBM Plex Mono', monospace;
  font-size:13px;
  text-decoration:none;
  padding:11px 20px;
  border-radius:3px;
  border:1px solid var(--accent-copper);
  background:var(--accent-copper);
  color:var(--bg-ink);
  font-weight:500;
}
.btn-ghost{
  background:transparent;
  color:var(--text-paper);
  border-color:var(--border-soft);
}

/* ===== 6. UN BADGE/PASTILLE =====
   Pour afficher un statut, une étiquette, etc. */
.pill{
  display:inline-block;
  font-family:'IBM Plex Mono', monospace;
  font-size:11px;
  text-transform:uppercase;
  letter-spacing:0.04em;
  padding:4px 10px;
  border-radius:3px;
  border:1px solid var(--accent-cyan);
  color:var(--accent-cyan);
  background:rgba(95,179,170,0.08);
}
</style>
</head>
<body>

  <h1>Titre principal</h1>
  <p style="color:var(--text-muted); margin-bottom:24px;">Un sous-texte discret pour donner le contexte.</p>

  <span class="pill">Statut : exemple</span>

  <div class="card" style="margin-top:24px;">
    <h2>Un bloc de contenu</h2>
    <p>Voici à quoi ressemble une carte avec le thème appliqué. Tu peux mettre du texte, une image, une liste, etc. à l'intérieur.</p>
  </div>

  <a class="btn" href="#">Bouton principal</a>
  <a class="btn btn-ghost" href="#">Bouton discret</a>

</body>
</html>
