# fcd-pipeline

@../fcd/CLAUDE.md

Hierboven horen de gezamenlijke regels van fcd-labs te staan. Zie je ze niet, haal dan eerst `fcd` op naast deze repository (`git clone https://github.com/fcd-labs/fcd.git ../fcd`) en lees `../fcd/CLAUDE.md` voordat je iets wijzigt.

Subproduct Pipeline van het product FCD: één keer gebouwd, voor alle showcases.

- Geen showcase-specifieke code. Wat per showcase verschilt (stappen, volgorde, gates, drempels, uitrollen, releasen, afwijkingen, omgeving, vastgelegde versies) staat in de configuratie van de showcase: `fcd-<showcase>/fcd/*.fcd.yaml`, in het FCD-model.
- Kan iets niet als configuratie: een issue in `fcd` (het model is dan nog niet rijk genoeg), niet in de code oplossen.
- Een product zegt in `ci/steps.sh` hoe het gelint, getest en gebouwd wordt (feiten, geen drempels).
- Het contract van de logregel staat in `fcd-dashboard` (de aanbieder). Wijzig het daar eerst.
- Versies staan op één plek: `versions.env`. Tools met vaste versie en digest: `tools.env`.
