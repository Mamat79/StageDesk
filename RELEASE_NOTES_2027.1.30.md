# StageDesk 2027.1.30 · Maintenance de sécurité

## Français

- Les échanges avec StageFlow LIVE limitent les ressources utilisées pour découvrir les sessions et lire les réponses réseau. Les réponses qui dépassent les limites sont refusées.
- L’ouverture des projets Allen & Heath GLD et SSL Live contrôle les tailles déclarées et décompressées. Les protections SSL Live s’appliquent aussi à la lecture de l’état enregistré et à la relecture des cues.
- L’export CSV Dante Config Editor signale les noms que les tableurs interprètent comme des formules. L’export XML natif permet de conserver ces noms tels quels.
- Une tentative de remplacement de licence qui échoue conserve la licence active. Une relance de la même activation réutilise l’identité d’installation en attente.

## English

- StageFlow LIVE limits the resources used for session discovery and reading network responses. Responses beyond those limits are rejected.
- Opening Allen & Heath GLD and SSL Live projects checks the declared and expanded sizes. SSL Live protection also covers saved state and cue readback.
- Dante Config Editor CSV export flags names that spreadsheets interpret as formulas. Native XML export preserves those names exactly.
- A failed attempt to replace a licence preserves the active licence. Retrying the same activation reuses its pending installation identity.
