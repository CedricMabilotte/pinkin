# Audit des dépendances — 2026-12-25

Relais `r-2026-12-24` : dépendances à jour et sans faille connue, sans rien changer à ce que fait le produit.
Seules des dépendances de développement (tests) sont en cause ; aucune n'entre dans le paquet de l'extension
ni dans la PWA. Leaflet est vendu dans `lib/` (1.9.4, à jour) et n'a pas été touché.

Avant = lock de `55a272a` ; après = lock de `bc13677` (HEAD de la branche).

## Failles `npm audit`

Commande : `npm audit --package-lock-only --json` sur chacun des deux locks.
Chemin = paquet vulnérable ← paquet qui l'apporte ← dépendance directe.

| Paquet | Gravité | Avis | Chemin | Avant | Après |
|---|---|---|---|---|---|
| vite | critique | GHSA-p4f5-76q4-ffq7 (`>=8.3.0 <8.3.7`) | vite ← vitest (et ← @vitest/mocker ← vitest) | 8.3.3 | 8.3.8, fermée |
| ws | haute | GHSA-37g9-w4hg-h9qr (`>=8.0.0 <8.23.0`) | ws ← happy-dom (directe) | 8.22.0 | 8.23.4, fermée |
| happy-dom | haute | GHSA-834v-8h66-3h79 (`>=17.0.0 <=21.0.3`) | happy-dom (directe) | 20.14.5 | 20.14.6, **reste** |
| happy-dom | haute | GHSA-c8p4-j97h-3vg8 (`<=20.14.6`) | happy-dom (directe) | 20.14.5 | 20.14.6, **reste** |
| happy-dom | haute | GHSA-5fpq-26gf-qwcr (`<=20.14.5`) | happy-dom (directe) | 20.14.5 | 20.14.6, fermée |
| @vitest/mocker | modérée | GHSA-qxg6-89mg-rqv8, GHSA-xp26-3454-mjgp (`<4.1.12`) | @vitest/mocker ← vitest (directe) | 4.1.11 | 4.1.12, fermée |
| semver | modérée | GHSA-rfgr-cjwv-66j6 (`>=7.0.0 <7.8.6`) | semver ← make-dir ← istanbul-lib-report ← @vitest/coverage-v8 (directe) | 7.8.5 | 7.8.6, fermée |
| vitest | modérée (héritée) | via @vitest/mocker et @vitest/coverage-v8 | vitest (directe) | 4.1.11 | 4.1.12, fermée |
| @vitest/coverage-v8 | modérée (héritée) | via vitest | @vitest/coverage-v8 (directe) | 4.1.11 | 4.1.12, fermée |

Total `npm audit` : avant 7 (1 critique, 2 hautes, 4 modérées) ; après 1 haute (happy-dom, deux avis).
Correctif proposé par npm pour la faille restante : `happy-dom@21.0.4`, `isSemVerMajor: true`.

## Versions avant / après

`package.json` est inchangé : toutes les montées sont dans les plages déjà déclarées.

| Paquet | Type | Avant | Après | Dernière | Reste |
|---|---|---|---|---|---|
| vitest | directe (dev) | 4.1.11 | 4.1.12 | 5.1.2 | montée majeure, à décider |
| @vitest/coverage-v8 | directe (dev) | 4.1.11 | 4.1.12 | 5.1.2 | suit vitest |
| happy-dom | directe (dev) | 20.14.5 | 20.14.6 | 21.0.4 | montée majeure, à décider (faille) |
| @playwright/test | directe (dev) | 1.63.0 | 1.66.1 | 1.66.1 | — |
| vite | transitive | 8.3.3 | 8.3.8 | — | — |
| ws | transitive | 8.22.0 | 8.23.4 | — | — |
| semver | transitive | 7.8.5 | 7.8.6 | — | — |
| rolldown, repli WASM (7 paquets, optionnels, dev) : @rolldown/binding-wasm32-wasi, @emnapi/core, @emnapi/runtime, @emnapi/wasi-threads, @napi-rs/wasm-runtime, @tybys/wasm-util, tslib | transitive | absent | 1.2.19, 2.0.0-beta.2, 2.0.0-beta.2, 2.2.0, 1.2.6, 0.10.5, 2.9.1 | — | — |
| leaflet | directe (vendue dans `lib/`) | 1.9.4 | 1.9.4 | 1.9.4 | — |

## Vérifications sur le lock commité

- `npm ci` (npm 9.2.0, Node 22.22.1) : `added 78 packages, and audited 79 packages in 1s`, code de sortie 0 ;
  dernière ligne : ``Run `npm audit` for details.`` Les entrées du lock écrites à la main (vite et famille vitest,
  cf. `bc13677`) passent donc le contrôle d'intégrité.
- `npm test` juste après : `Tests  165 passed (165)` (14 fichiers) ; dernière ligne :
  `Duration  955ms (transform 2.31s, setup 0ms, import 3.38s, tests 351ms, environment 379ms)`.
- Pas de script `build` dans `package.json`.
- `manifest.json` et `package.json` : `git diff 55a272a HEAD` vide. Aucune nouvelle dépendance directe, aucun
  nouvel hôte, aucun nouveau scope ; 7 nouveaux paquets transitifs optionnels de dev, apportés par rolldown 1.2.19
  (← vite ← vitest) : @rolldown/binding-wasm32-wasi, @emnapi/core et @emnapi/runtime (2.0.0-beta.2),
  @emnapi/wasi-threads, @napi-rs/wasm-runtime, @tybys/wasm-util, tslib. Ce sont le repli WASM du binaire natif de
  rolldown, non installé sur Linux x64 (absent de node_modules après npm ci : aucun fichier de ces paquets, npm 9
  ne laisse que les dossiers de portée `@emnapi`, `@napi-rs`, `@tybys` vides). Aucun ne fait de requête réseau et
  aucun n'entre dans l'extension ni dans la PWA.
- Non lancés : E2E Playwright 1.66 (navigateur chromium de cette version absent en local), à lancer depuis Actions.

## Montées majeures non appliquées

### happy-dom 20 → 21.0.4

Ferme les deux failles hautes restantes. Seul changement cassant annoncé : CSS et iframes ne se chargent plus par
défaut ; les tests de `test/dom/` n'en chargent aucun. Risque faible. Ligne de décision dans `TAF.md`.

### vitest 4 → 5 et @vitest/coverage-v8 4 → 5

Aucune faille connue ne l'exige : c'est une montée de confort, pas de sécurité. Les deux paquets montent ensemble
(`@vitest/coverage-v8@5.1.2` exige `vitest@5.1.2`).

Sources : notes de version de la 5.0.0 (github.com/vitest-dev/vitest/releases/tag/v5.0.0, liste « Breaking
Changes ») et guide « Migrating to Vitest 5.0 » (vitest.dev/guide/migration), lus le 2026-12-25.

Changements cassants annoncés, et leur effet ici :

| Domaine | Changement (PR) | Effet sur pinkin |
|---|---|---|
| Node, Vite | Node ≥ 22.12 et Vite ≥ 6.4 (#10178) ; `vite` devient une dépendance pair | Aucun : Node 22.22.1 en local, `node-version: '22'` en CI ; vite 8.3.8 déjà au lock, npm installe les pairs. |
| API | `vi.mock`/`vi.unmock`/`vi.hoisted` hors du niveau racine lèvent une erreur (#10460) | Aucun : les 11 `vi.mock` de `test/` sont au niveau racine. |
| API | `resolves`/`rejects` non attendus font échouer le test (#10868) | Aucun : les 5 `.rejects` sont précédés d'`await`. |
| API | `clearMocks: true` par défaut (#10613) | Faible : les mocks sont recréés par test ou vidés en `beforeEach` ; un test qui compterait des appels cumulés entre deux tests casserait (`test/dom/carnet.test.js` et `test/pkce-auth.test.js` à surveiller). |
| API | `sequential` supprimé (#10198), `expect.poll` (#10233), `toThrow("")` (#9643), titres `test.each`/`test.for` (#10170), pretty-format (#9609) | Aucun : rien de cela dans `test/`, aucun snapshot. |
| Configuration | Les projets inline étendent la config racine par défaut (#10750) | `vitest.config.js` : l'`exclude` racine (`node_modules`, `e2e/**`, `lib/**`, `dist/**`) se fusionne dans chaque projet ; les fichiers retenus ne changent pas, `include` étant limité à `test/**`. `extends: false` rétablit l'ancien comportement si besoin. |
| Configuration | Serveur Vite partagé entre projets (#10848), pas de recherche de config dans les dossiers parents (#10428), points d'entrée `vitest/*` retirés (#10222) | Aucun : la config importe seulement `vitest/config`. |
| happy-dom | Aucune version minimale annoncée ; les mutations de `window`/`globalThis` se répercutent sur happy-dom (#10373) | Aucun constaté : `test/dom/` n'utilise pas `vi.stubGlobal`. |
| Couverture v8 | Motifs `include`/`exclude` appliqués au chemin relatif à la racine (#9818) ; `thresholds.perFile` par motif (#10190) | Faible : aucune config de couverture, seul `npm run test:coverage` peut lister d'autres fichiers. |

Risque : faible. Aucune modification de `test/` attendue, au plus `extends: false` dans `vitest.config.js`.
Le geste reste un changement de `package.json` et du lock, à faire avec le npm récent (L20). Ligne de décision
dans `TAF.md`.

## À décider par Cedric

1. happy-dom 21.0.4 (ferme la dernière faille haute) — `TAF.md`.
2. vitest et @vitest/coverage-v8 5.1.2 (pas de faille en jeu) — `TAF.md`.
3. Lancer les E2E Playwright 1.66 depuis Actions (workflow_dispatch).
