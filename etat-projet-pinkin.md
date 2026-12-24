# État projet Pinkin — 2026-10-31 (OAuth approuvé, v1.0.1 prête)
**Mise à jour 2026-12-25 (relais dépendances)** : [VÉRIFIÉ 2026-12-25] `npm audit` passe de 7 failles (1 critique, 2 hautes, 4 modérées) à 1 haute ; montées dans les plages de `package.json`, qui est inchangé : vitest et @vitest/* 4.1.11 → 4.1.12, vite 8.3.3 → 8.3.8, ws 8.22.0 → 8.23.4, semver 7.8.5 → 7.8.6, happy-dom 20.14.5 → 20.14.6, @playwright/test 1.63.0 → 1.66.1 (`bc13677`) ; `npm test` 165/165 ; `manifest.json` inchangé ; Leaflet vendu dans `lib/` (1.9.4, à jour) non touché. Seules des dépendances de développement bougent (dont 7 paquets transitifs optionnels nouveaux, le repli WASM de rolldown 1.2.19, sans réseau et non installé sur Linux x64), rien n'entre dans le paquet de l'extension ni dans la PWA. Reste : happy-dom (haute, GHSA-834v-8h66-3h79 et GHSA-c8p4-j97h-3vg8) n'est corrigé qu'en 21.0.4, une montée majeure laissée à la décision de Cedric (voir TAF), comme vitest et @vitest/coverage-v8 5.1.2 (sans faille en jeu) ; tableau avant/après, chemins des failles et analyse de vitest 5 dans `AUDIT_DEPENDANCES.md` ; `npm ci` puis `npm test` rejoués sur le lock commité (165/165) ; E2E Playwright 1.66 non lancés en local (le navigateur chromium 1260 n'est pas installé), à lancer depuis Actions (workflow_dispatch).
**Mise à jour 2026-12-16 (session COD10.011, bilan + site)** : [VÉRIFIÉ 2026-12-16] `npm test` 165/165 ; pinkin.org, /privacy, /terms, /pwa/ en 200 ; fiche CWS en 200, version 1.0.1 ; issues GitHub : 0 ouverte (API, lu le 16/12) ; `main` = `origin/main` (9e8b47f). Écart trouvé et corrigé dans l'arbre de travail (non commité) : le bouton principal de `index.html` affichait encore « Installer pour Chrome (bientôt) », désactivé, `href="#"`, alors que la fiche est publique depuis le 31/10 ; il pointe maintenant vers la fiche CWS, dans les trois langues. Contrat de vie : la mention « pas d'adresse de contact sur pinkin.org » est fausse pour le site (lien Contact `mailto` dans le pied de `index.html`), reste vraie à confirmer pour la fiche CWS [SUPPOSÉ]. Ajout validé par Cedric le 16/12 : paragraphe « Sur téléphone » (ajout de la PWA à l'écran d'accueil, FR/EN/ES) sous « Comment ça marche » ; installation sur téléphone non testée (icônes du manifeste limitées à 128 px, décision de Cedric de ne pas tester ; iPhone volontairement non mentionné ; pas de TWA ni de fiche Google Play, déconseillé pour l'instant). Reste : formule « maintenu quand Cedric le peut ; une faille de sécurité d'abord » absente de README et de la fiche CWS ; commit et push du site (accord de Cedric).
**Mise à jour 2026-11-07 (session Refonte, D8-05)** : l'extension est **publiée sur le Chrome Web Store** [VÉRIFIÉ 2026-11-07, curl de la fiche https://chromewebstore.google.com/detail/pinkin/amcfdgfoihfhcdononldbgpoeafgpdpo : publique, version 1.0.1, mise à jour le 31 octobre 2026, 2,38 MiB, français]. Les lignes « CWS brouillon / jamais soumise / importer v1.0.1 » ci-dessous sont périmées. Reste (para, D8-05 §3) : un contrat de vie « produit » (ce que l'extension collecte, qui peut la retirer — Google, CWS, OSM — et ce qu'on fait alors ; ligne de santé tenue à la main).
**Mise à jour 2026-11-08 (session Refonte, D8-05 close)** : contrat de vie « produit » adopté (para `resources/shared/contrats-de-vie/pinkin-produit.md`, règles reprises dans CLAUDE.md §Produit). Champs tenus à la main : **store : publié 1.0.1 (31/10), vu le 08/11** [VÉRIFIÉ `pinkin-produit.py --check` 7/7] · **issues : 0 ouverte, dernière lecture le 08/11** [VÉRIFIÉ `gh api`]. Reste du contrat : formule « maintenu quand Cedric le peut ; une faille de sécurité d'abord » à écrire dans README et fiche CWS ; tuiles de secours non codées ; pas d'adresse de contact sur le site ni la fiche (issues GitHub + SECURITY.md seulement).

## Point de reprise

Projet en pause depuis le 2026-07-18 (fin de la revue de durcissement).
Re-vérifié ce jour [VÉRIFIÉ] :

- `main` propre, synchronisé avec `origin/main` (`a90b4c3`).
- `npm test` : **165/165** (14 fichiers) ; `check:quotes` propre.
- `dist/pinkin-v1.0.0.zip` = sources actuelles octet par octet → prêt tel quel.
- Production pinkin.org = dépôt (`index`, `/privacy`, `/terms` identiques),
  `/pwa/` et fichier Search Console en 200. `.html` → 307 vers l'URL
  propre : utiliser `/privacy` et `/terms` dans les formulaires.
- Dépôt GitHub public.

Rafraîchi ce jour : `FICHE_CWS.md`, `JUSTIFICATION_OAUTH.md`,
`PLAN_VIDEO_OAUTH.md`, `CHECKLIST_LANCEMENT.md`.

## Vérification OAuth Google — APPROUVÉE le 2026-10-14 [VÉRIFIÉ Gmail 2026-10-31]
- Réponse envoyée le 2026-10-12 20:07 (vidéo v2 https://youtu.be/EE179m5hiKo + argumentaire
  « pas de scope d'écriture par champ dans People API »), fil « OAuth Verification Request
  Acknowledgement ».
- Google (Third Party Data Safety Team) approuve le 2026-10-14 09:23 UTC les deux scopes
  `contacts` et `contacts.readonly`, projet 915913862394 (`pinkin-497020`).
- Conséquences : plus d'écran « unverified app » ; tout nouveau scope ou modification de
  l'écran de consentement redéclenche une vérification.
- CWS 2026-10-31 : la fiche était restée en **brouillon** depuis le 07/10 (jamais soumise) ;
  Ced l'a passée en visibilité **Public**. Reste : confirmer « Envoyer pour examen » dans le
  dashboard, puis suivre la revue (mail CWS). Première soumission = directement publique.
- **v1.0.1 empaquetée le 2026-10-31** (`abb51c2`) : `dist/pinkin-v1.0.1.zip` (2,4 Mo, 49 fichiers,
  `key` retiré, 165/165 tests, check:quotes propre). Seul changement fonctionnel : meta
  `referrer strict-origin-when-cross-origin` dans `extension/popup/popup.html`, aligné sur la
  PWA. Test curl du 31/10 : `tile.openstreetmap.org` répond 200 avec ou sans Referer, avec
  Origin `chrome-extension://` — le risque de carte grise dans l'extension paraît faible.
  Reste (opérateur) : dashboard CWS → Paquet → importer `dist/pinkin-v1.0.1.zip` à la place
  du 1.0.0 → Envoyer pour examen.
- Point historique : le fix referrer du 08/10 (`cc037f6`) ne touche que
  `pwa/index.html` ; le paquet `dist/pinkin-v1.0.0.zip` (07/10) et le popup de l'extension
  n'ont pas de meta referrer. Non testé en conditions réelles : si les tuiles OSM sont
  bloquées dans l'extension, prévoir une v1.0.1 (voir « À vérifier » du 08/10).

## Avancement 2026-10-12 — vidéo OAuth v2 (après rejet Google du 2026-10-10)
- Rejet : vidéo jugée insuffisante pour justifier `contacts` (moindre privilège) ;
  consentements à montrer dépliés, scopes = ceux du Console, instructions pas à pas.
- **Vidéo v2** : `marketing/cws/pinkin-oauth-demo-v2.webm` (6 min 39, 1280x1000 :
  navigateur jamais recouvert, sous-titres en bandeau dessous, cartons « scopes
  demandés », « why no narrower scope », résumé). Démontre : consentement #1 + « See
  access details », usages readonly, ajout d'adresse d'Élise Perrin depuis sa fiche →
  consentement #2 incrémental + détails + « 1 service » → écriture adresse + GEO →
  preuve dans Google Contacts → page Linked apps. Sources : `marketing/cws/video2/`.
- Compte de test : contacts réimportés le 2026-10-11 (vcf) ; Google impose un défi SMS
  (ancien numéro de récupération) à chaque connexion OAuth en session Xvfb.
- **Reste (opérateur)** : upload YouTube non répertorié → remplacer YOUTUBE_LINK_HERE
  dans le brouillon Gmail de réponse (fil « OAuth Verification Request
  Acknowledgement ») → envoyer ; mettre à jour le lien vidéo dans le formulaire.

## Avancement 2026-10-08

- **Vidéo de démo OAuth faite** : `marketing/cws/pinkin-oauth-demo.webm` (3 min 12, 9 Mo,
  sous-titres EN, zoom sur le client_id). PWA pinkin.org, compte de test, contacts
  fictifs (`marketing/cws/contacts-demo-google.vcf` — le CSV ne passait pas les adresses).
  Parcours : connexion → avertissement « unverified app » → consentement readonly →
  carte → fiche → carnet → opt-in écriture → consentement `contacts` → écriture GEO →
  champ GEO visible dans Google Contacts → déconnexion. Sources : `marketing/cws/video/`.
- **Bug corrigé et déployé** : la PWA envoyait `no-referrer` → tuiles OSM bloquées
  (403 « Access blocked »). Passé en `strict-origin-when-cross-origin`.
- **À vérifier** : l'extension (popup sans meta referrer) — tuiles OK en conditions réelles ?
- **Amélioration possible** : recadrer la carte (`fitBounds`) à la fin du géocodage
  progressif, aujourd'hui elle reste sur la vue monde jusqu'au prochain Sync.
- **Reste** : upload YouTube non répertorié → formulaire de validation OAuth.

## Point de reprise — fin de session 2026-10-07

- **CWS** : fiche complète (textes, icône, 5 captures, vignette, Confidentialité,
  Non répertorié) ; compte développeur complet (nom, e-mail `cedric@mabilotte.com`
  validé, non professionnel, adresse). Reste : « Envoyer pour examen » (opérateur).
- **Cloud Console** : test user `thelittlefrenchy2010@gmail.com` ajouté [VÉRIFIÉ] ;
  un seul secret par client (rien à désactiver) [VÉRIFIÉ].
- **Site** : contact `cedric@mabilotte.com` sur accueil/privacy/terms, déployé (wrangler).
- **Vidéo OAuth — à faire demain** : profil Chrome de démo dans
  `~/.local/pinkin-tools/demo-profile` (lancé en `--lang=en-US`). L'opérateur s'y
  connecte au compte de test, importe `marketing/cws/contacts-demo-google.csv`,
  ferme la fenêtre. Puis : Xvfb `:99` + Chrome sur ce profil (barre d'adresse
  visible, client_id lisible) piloté en CDP, capture `~/.local/pinkin-tools/video/rec.py`
  (PIL ImageGrab), sous-titres EN incrustés avec PIL, encodage webm via le ffmpeg
  de Playwright (`~/.cache/ms-playwright/ffmpeg-1011/ffmpeg-linux`, mjpeg → vp8).
  Scénario : `PLAN_VIDEO_OAUTH.md` sur la PWA pinkin.org.
- **Puis** : YouTube non répertorié → formulaire de validation OAuth (textes dans
  `JUSTIFICATION_OAUTH.md`) → passage en production.

## Avancement 2026-10-07

- **Fiche CWS créée** (brouillon, ID `amcfdgfoihfhcdononldbgpoeafgpdpo`) : zip importé
  (sans `key`, cf. `scripts/pack-extension.sh`), description FR + EN, catégorie
  Communication, langue français, URL officielle/accueil pinkin.org, assistance
  GitHub issues, onglet Confidentialité complet, visibilité Non répertorié.
  Restent : icône 128 (`assets/icons/icon128.png`), 5 captures et petite vignette
  (`marketing/cws/`) — import manuel —, puis « Envoyer pour examen ».
- **`manifest.json`** : `key` = clé publique du Store → l'ID dev = l'ID Store.
- **Cloud Console** : redirect `https://amcfdgfoihfhcdononldbgpoeafgpdpo.chromiumapp.org/`
  ajouté au client « Pinkin Extension » ; branding complété (accueil, `/privacy`,
  `/terms`) ; scopes `contacts.readonly` + `contacts` déclarés dans Accès aux données.
  Anciens secrets : vérifié 2026-10-07, un seul secret par client (rien à désactiver). Restent (opérateur) : ajouter le test user
  `thelittlefrenchy2010@gmail.com`, logo éventuel, puis vidéo et soumission à validation.
- Captures CWS + script de rendu (contacts fictifs) : `marketing/cws/`.

## Reste à faire — tout est opérateur

Ordre et détail : `CHECKLIST_LANCEMENT.md`. Résumé : désactiver les anciens
secrets → compte de test + captures + vidéo → soumission CWS (Non-listé) →
consentement OAuth en production + vérification Google → passage en Listé.

## Points d'attention relevés le 2026-10-06 (non bloquants, à arbitrer)

1. **Fiche CWS mono-langue** : pas de `_locales/` dans le paquet, donc pas
   d'onglets en/es dans le dashboard. Ajout possible en V1.0.1.
2. ~~**Politique de confidentialité et hébergeur**~~ **Fait 2026-10-06** — paragraphe « Hébergement du site » fr/en/es ajouté (`278fc8d`), déployé par `wrangler deploy` (version `3743c855`), vérifié en ligne. Webhook GitHub → Cloudflare toujours muet : déployer avec `~/.local/pinkin-tools/node_modules/.bin/wrangler deploy`. Constat initial : elle dit « aucune donnée
   n'est transmise à pinkin.org » ; c'est vrai pour les contacts, mais
   Cloudflare voit l'IP et l'en-tête des visiteurs de la PWA, et la PWA
   appelle `/api/oauth-config`. Une phrase sur l'hébergeur rendrait la
   politique irréprochable (modif + redéploiement).
3. Vidéo à tourner sur la PWA (client ID visible dans l'URL), pas sur
   l'extension.

---


*Historique (état au 2026-06-19, S10 : fait, état technique, décisions ouvertes, repères) : `etat-projet-pinkin-archive.md`.*
