# medecinbraine.be

Site statique du cabinet du Dr Aude Van Ooteghem, médecin généraliste à Braine-l'Alleud.

Hébergé sur GitHub Pages, DNS via Cloudflare. Domaine canonique : `www.medecinbraine.be`.

## Stack

- Static HTML, no framework
- Single CSS dans `assets/styles.css` (Lora + Inter, palette ivory/sage/terracotta)
- Schema markup MedicalClinic + Physician + FAQPage + BreadcrumbList
- Booking via Rosa (link externe)

## Pages

- `index.html` — Accueil
- `a-propos.html` — Parcours du Dr Van Ooteghem
- `services.html` — 12 services médicine générale
- `infos-pratiques.html` — Horaires, accès, garde
- `faq.html` — Questions fréquentes
- `contact.html` — Coordonnées et plan
- `mentions-legales.html` — RGPD et droits du patient

## Local preview

```bash
python3 -m http.server 8080
# ouvrir http://localhost:8080
```

## Déploiement

### GitHub Pages

Settings → Pages :
- Source : `main` branch, `/` (root)
- Custom domain : `www.medecinbraine.be` (rempli auto via le file `CNAME`)
- "Enforce HTTPS" coché

### Cloudflare DNS

Records à créer dans la zone `medecinbraine.be` :

| Type  | Name | Value | Proxy |
|-------|------|-------|-------|
| A     | @    | 185.199.108.153 | DNS only |
| A     | @    | 185.199.109.153 | DNS only |
| A     | @    | 185.199.110.153 | DNS only |
| A     | @    | 185.199.111.153 | DNS only |
| CNAME | www  | `nifinet.github.io` | DNS only |

SSL/TLS : Full. "Always Use HTTPS" activé.

### Mise à jour du site

```bash
git add .
git commit -m "describe change"
git push
```

GitHub Pages redéploie automatiquement (~30s).

## À compléter avant mise en production

- [ ] Numéro INAMI Dr Van Ooteghem (Physician schema + footer + mentions légales)
- [ ] Numéro Ordre des Médecins
- [ ] Embed Google Maps avec coordonnées exactes (placeholder dans contact.html)
- [ ] Photos cabinet réelles (entrée, salle d'attente)
