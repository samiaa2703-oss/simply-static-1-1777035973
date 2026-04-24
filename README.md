# Portfolio — Samia Laabas

Site portfolio statique exporté depuis WordPress avec Simply Static.

## 📁 Structure

```
├── index.html                    ← Page d'accueil
├── projets.html                  ← Page liste des projets
├── contact.html                  ← Page contact
├── chargee-de-communication.html ← Projet individuel
├── cheffe-de-projet.html         ← Projet individuel
├── communication.html            ← Projet individuel
├── community-manager.html        ← Projet individuel
├── assets/css/custom.css         ← CSS custom centralisé
├── wp-content/                   ← Assets WordPress (images, CSS, JS)
├── wp-includes/                  ← Librairies WordPress (jQuery, etc.)
├── sitemap.xml                   ← Sitemap pour le SEO
├── robots.txt                    ← Instructions crawlers
└── _tools/                       ← Scripts de maintenance (non déployés)
```

## 🎨 Design

- **Couleur principale** : `#C69E63` (or)
- **Fond header/nav** : `#000000`
- **Typographies** : Playfair Display, Poppins, Raleway
- **CSS custom** : Toutes les corrections sont dans `assets/css/custom.css`

## 🚀 Lancer en local

```bash
python3 -m http.server 8080
```

Puis ouvrir `http://localhost:8080`

## 🛠️ Maintenance

Les scripts de maintenance sont dans `_tools/`. Voir `_tools/README.md` pour la documentation.
