# 🔍 Guide pratique : bien référencer son site web
## Exemple concret : depannage.rennesdev.fr

*Document type réutilisable — Emmanuel Ruaudel, rennesdev.fr — 22 décembre 2026*

---

## 📋 Pourquoi le référencement technique compte

Un site peut être beau et rapide, s'il manque les balises essentielles, Google ne comprend pas de quoi il parle. Résultat : le site apparaît mal (ou pas) dans les résultats de recherche, et les aperçus de partage sur LinkedIn/Facebook sont vides ou laids.

Ce guide déroule **toutes les étapes techniques** à vérifier sur un site vitrine, avec l'exemple réel de `depannage.rennesdev.fr` (mis en ligne le 22/12/2026).

---

## ÉTAPE 1 — L'audit initial : quoi vérifier dans le code

Avant toute correction, on audite le `<head>` du fichier `index.html` :

```bash
grep -n '<title>\|<meta\|<link rel\|og:\|twitter:\|ld+json\|canonical\|favicon\|author' index.html
```

### ✅ Ce qu'il faut trouver (et ce qui manquait sur depannage.rennesdev.fr avant le 22/12)

| Balise | Rôle | Exemple depannage.rennesdev.fr | Avant | Après |
|--------|------|------------------------------|-------|-------|
| `<title>` | Titre affiché dans l'onglet + résultats Google | `Dépannage informatique à domicile · Emmanuel Ruaudel` | ✅ | ✅ |
| `meta description` | Résumé sous le titre dans Google | `Dépannage informatique sous 48 h à Rennes...` | ✅ | ✅ |
| `meta robots` | Autorise l'indexation | `index,follow` | ❌ | ✅ |
| `link canonical` | Évite le contenu dupliqué | `https://depannage.rennesdev.fr/` | ❌ | ✅ |
| `meta author` | Identifie l'auteur | `Emmanuel Ruaudel` | ❌ | ✅ |
| `og:title` / `og:description` / `og:image` / `og:type` / `og:url` | Aperçu de partage (LinkedIn, Facebook, WhatsApp) | voir ci-dessous | ✅ partiel | ✅ complet |
| `twitter:card` / `twitter:title` / `twitter:image` | Carte Twitter/X | `summary_large_image` | ❌ | ✅ |
| JSON-LD `LocalBusiness` | Données structurées pour Google (résultats enrichis) | voir étape 4 | ❌ | ✅ |
| `favicon` | Icône de l'onglet | 🛠️ (data-URI) | ✅ | ✅ |
| `sitemap.xml` | Plan du site pour Google | voir étape 5 | ❌ | ✅ |

---

## ÉTAPE 2 — Les balises essentielles (title, description, canonical, robots)

### Le `<title>`
- Unique par page, 50-60 caractères max
- Contient le mot-clé principal + la localisation + le nom
- **Exemple** : `Dépannage informatique à domicile · 40 € / 60 € — Rennes | Emmanuel Ruaudel`

### La `meta description`
- 150-160 caractères max, c'est le pitch qui apparaît sous le titre dans Google
- **Exemple** : `Dépannage informatique sous 48 h à Rennes : PC, imprimante, Wi-Fi, e-mails. Deux prix affichés : 40 € ou 60 €. Emmanuel Ruaudel, 06 71 45 76 33.`

### La balise `canonical`
```html
<link rel="canonical" href="https://depannage.rennesdev.fr/">
```
Elle dit à Google : « cette page est la version officielle, ne pas chercher de doublons ailleurs ».

### La balise `robots`
```html
<meta name="robots" content="index,follow">
```
Autorise Google à indexer la page et à suivre ses liens.

---

## ÉTAPE 3 — Open Graph & Twitter Cards (l'aperçu de partage)

Quand quelqu'un partage ton lien sur LinkedIn, Facebook ou WhatsApp, ces balises contrôlent ce qui s'affiche.

```html
<!-- Open Graph (LinkedIn, Facebook, WhatsApp, iMessage) -->
<meta property="og:locale" content="fr_FR">
<meta property="og:type" content="website">
<meta property="og:title" content="Dépannage informatique à domicile — 40 € / 60 € | Emmanuel Ruaudel">
<meta property="og:description" content="Intervention sous 48 h à Rennes. PC, imprimante, Wi-Fi, e-mails. Deux prix affichés, sans surprise.">
<meta property="og:url" content="https://depannage.rennesdev.fr/">
<meta property="og:site_name" content="Emmanuel Ruaudel — Rennes">
<meta property="og:image" content="https://depannage.rennesdev.fr/og-depannage.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">

<!-- Twitter / X -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Dépannage informatique à domicile — 40 € / 60 €">
<meta name="twitter:description" content="Intervention sous 48 h à Rennes. Prix affichés, sans surprise.">
<meta name="twitter:image" content="https://depannage.rennesdev.fr/og-depannage.jpg">
```

**Règles d'or** :
- `og:image` en **1200 × 630 px**, poids < 300 Ko, URL absolue en `https://`
- `og:url` identique à la canonical
- Tester avec le [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) après chaque changement

---

## ÉTAPE 4 — JSON-LD Schema.org (les données structurées)

Google adore les données structurées : elles permettent d'afficher des **résultats enrichis** (étoiles, prix, horaires, adresse directement dans les résultats).

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Emmanuel Ruaudel — Dépannage informatique Rennes",
  "description": "Dépannage informatique à domicile et à distance à Rennes. Forfaits 40 € / 60 €.",
  "url": "https://depannage.rennesdev.fr/",
  "telephone": "+33671457633",
  "email": "ruaudel.emmanuel@orange.fr",
  "priceRange": "40€-60€",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Rennes",
    "addressRegion": "Bretagne",
    "addressCountry": "FR"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 48.1173,
    "longitude": -1.6778
  },
  "areaServed": { "@type": "City", "name": "Rennes" },
  "openingHours": "Mo-Fr 09:00-19:00"
}
</script>
```

Valider avec le [Google Rich Results Test](https://search.google.com/test/rich-results).

---

## ÉTAPE 5 — robots.txt et sitemap.xml

### `robots.txt` (à la racine du site)
```
User-agent: *
Allow: /
Sitemap: https://depannage.rennesdev.fr/sitemap.xml
```
> ⚠️ Le fichier doit être servi en `text/plain` avec un vrai contenu texte, pas la page HTML du site (vérifier avec `curl -sI https://.../robots.txt`).

### `sitemap.xml` (à la racine du site)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://depannage.rennesdev.fr/</loc>
    <lastmod>2026-12-22</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
</urlset>
```

**Vérification** : `curl -sI https://depannage.rennesdev.fr/sitemap.xml` doit renvoyer `HTTP/2 200` + `content-type: text/xml`.

---

## ÉTAPE 6 — Vérification dans Google Search Console

1. Aller sur [search.google.com/search-console](https://search.google.com/search-console)
2. **Ajouter une propriété** → saisir l'URL du site (ex: `https://depannage.rennesdev.fr`)
3. Choisir la méthode **Fichier HTML** : télécharger `googleXXXX.html`, le placer à la racine du site (chmod 644), puis cliquer **Vérifier**
4. Une fois vérifié, aller dans **Indexation → Sitemaps** → saisir `sitemap.xml` → **Envoyer**
5. Attendre quelques minutes, l'état passe à **« Opération effectuée »** avec le nombre de pages découvertes

> 💡 Astuce : la méthode **DNS TXT** (une seule entrée chez Cloudflare) valide tout le domaine et tous ses sous-domaines d'un coup.

---

## ÉTAPE 7 — Rafraîchir le cache des réseaux sociaux

Après chaque modification des balises OG, passer l'URL dans :
- [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) (pour LinkedIn, Facebook, WhatsApp)
- [Twitter Card Validator](https://cards-dev.twitter.com/validator) (pour X)

Cela force le réseau à re-lire les balises à jour.

---

## ÉTAPE 8 — Checklist finale de vérification

Pour chaque site, exécuter et tout doit être ✅ :

```bash
# 1. Le site répond
curl -sI https://depannage.rennesdev.fr/ | head -3        # → HTTP/2 200

# 2. Le sitemap est un vrai XML
curl -sI https://depannage.rennesdev.fr/sitemap.xml | head -3  # → 200 text/xml

# 3. Le robots.txt est un vrai texte
curl -sI https://depannage.rennesdev.fr/robots.txt | head -3    # → 200 text/plain

# 4. Toutes les balises sont présentes dans le HTML
curl -s https://depannage.rennesdev.fr/ | grep -c '<meta\|<link\|ld+json'   # → 15+
curl -s https://depannage.rennesdev.fr/ | grep -o '<title>[^<]*</title>'
curl -s https://depannage.rennesdev.fr/ | grep -o 'name="description"[^>]*'
curl -s https://depannage.rennesdev.fr/ | grep -o 'property="og:title"[^>]*'
curl -s https://depannage.rennesdev.fr/ | grep -o 'name="twitter:card"[^>]*'
curl -s https://depannage.rennesdev.fr/ | grep -c 'ld+json'    # → 1
```

---

## 📊 Résultat constaté sur depannage.rennesdev.fr (22/12/2026)

| Critère | Avant | Après |
|---------|-------|-------|
| Balises `<head>` complètes | 5 | 17 |
| Sitemap.xml | ❌ 404 | ✅ HTTP 200, 1 page découverte par Google |
| Fichier vérification GSC | ❌ | ✅ HTTP 200 |
| Aperçu LinkedIn | ❌ pas de carte | ✅ carte complète avec image 1200×630 |
| JSON-LD LocalBusiness | ❌ | ✅ (téléphone, adresse, prix, horaires) |
| Canonical + robots + author | ❌ | ✅ |

---

## 🛠️ En cas de modification sur le serveur

1. **Backup** : `cp index.html index.html.bak-YYYYMMDD`
2. Modifier le fichier
3. `chmod 644` le fichier modifié (sinon le serveur web ne le lit pas)
4. Vérifier en prod avec `curl`
5. Rafraîchir le cache LinkedIn Post Inspector
6. Informer Google via GSC (soumettre l'URL dans « Inspection de l'URL »)

---

*Ce document est un exemple vivant basé sur le site depannage.rennesdev.fr audité et corrigé le 22 décembre 2026. Toute modification future du site doit suivre la même checklist.*

**Contact** : Emmanuel Ruaudel — 06 71 45 76 33 — ruaudel.emmanuel@orange.fr — rennesdev.fr
