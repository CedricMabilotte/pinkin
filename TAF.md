# TAF — pinkin
Trucs à faire plus tard. Capture rapide via `taf:` (convention : ~/.claude/CLAUDE.md).
<!-- vidé le 2026-11-07 (D5-04) : les 282 lignes de restes de session (chemin critique CWS, juillet) sont dans para archives/restes/pinkin-TAF-2026-05.md ; le geste CWS vivant est D8-05 -->
## À faire
- [ ] 2026-12-25 — Décider la montée happy-dom 20 → 21.0.4 (devDependency, tests DOM seulement) : ferme les deux failles hautes restantes (GHSA-834v-8h66-3h79, GHSA-c8p4-j97h-3vg8). Seul changement cassant de la v21 : CSS et iframes ne se chargent plus par défaut, et les tests de `test/dom/` n'en chargent aucun. Geste : `happy-dom` en `^21.0.4` dans package.json, lock régénéré (`npx npm@latest install`, cf. L20), `npm test`.
- [ ] 2026-12-25 — Décider la montée vitest et @vitest/coverage-v8 4.1.12 → 5.1.2 (devDependencies, tests seulement ; aucune faille en jeu, montée de confort). Changements cassants de la 5.0 sans effet attendu sur `test/` : Node ≥ 22.12 (CI en 22), `vi.mock` au niveau racine, `rejects` attendus, `clearMocks` par défaut ; les projets inline de `vitest.config.js` héritent désormais de l'`exclude` racine (sans effet, `extends: false` sinon). Détail : `AUDIT_DEPENDANCES.md`. Geste : les deux en `^5.1.2` dans package.json, lock régénéré (`npx npm@latest install`, cf. L20), `npm test`.
## Fait
