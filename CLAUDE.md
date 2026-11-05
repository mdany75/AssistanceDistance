# AssistanceDistance

Site statique (HTML/CSS/JS sans dépendance) pour l'assistance à distance avec RustDesk auto-hébergé.
- `index.html` : page unique ; `config.js` : titre, exe RustDesk et nom du fichier (serveur + clé publique).
- `rustdesk.exe` : exe portable officiel, hébergé ici pour que l'attribut `download` fixe son nom.
- Pas de build. Tester avec `python3 -m http.server`.
- Textes en français. Cible : usagers Windows seulement.
- Infra du serveur : dépôt privé `Rustdesk`.
