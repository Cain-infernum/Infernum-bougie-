<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Les Mots qui Aident</title>
    <style>
        body { font-family: 'Georgia', serif; background-color: #f4f1ea; color: #333; line-height: 1.6; padding: 20px; }
        .container { max-width: 800px; margin: auto; text-align: center; }
        h1 { color: #5d4037; border-bottom: 2px solid #5d4037; display: inline-block; padding-bottom: 10px; }
        
        /* Grille des émotions */
        .emotions-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 20px; margin-top: 50px; }
        
        .emotion-card { 
            background: white; padding: 20px; border-radius: 15px; cursor: pointer;
            transition: transform 0.3s; border: 1px solid #ddd;
        }
        .emotion-card:hover { transform: translateY(-10px); box-shadow: 0 10px 20px rgba(0,0,0,0.1); }
        .emoji { font-size: 3rem; display: block; }
        
        /* Section Boris Cyrulnik */
        .intro-section { margin-top: 60px; font-style: italic; background: #e7e3d7; padding: 30px; border-radius: 10px; }
    </style>
</head>
<body>

<div class="container">
    <h1>Les Mots qui Aident</h1>
    <p><em>"La littérature pour réparer le monde"</em> - Boris Cyrulnik</p>

    <div class="emotions-grid">
        <div class="emotion-card" onclick="alert('Lien vers la page Solitude')">
            <span class="emoji">🫥</span>
            <h3>Solitude</h3>
            <p>S'effacer pour mieux se retrouver.</p>
        </div>

        <div class="emotion-card">
            <span class="emoji">🌒</span>
            <h3>Deuil</h3>
            <p>Transformer l'absence en mémoire.</p>
        </div>
        
        </div>

    <div class="intro-section">
        <h2>Pourquoi ce site ?</h2>
        <p>Écrire et lire deviennent des gestes de réparation. Ici, la souffrance trouve un langage. Vous n'êtes pas seuls.</p>
    </div>

    <footer>
        <p>Par Anaïs Massot, Douae Sahraoui & Kahin Ghebrioua - L2 Lettres Modernes</p>
    </footer>
</div>

</body>
</html>
