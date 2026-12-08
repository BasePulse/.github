# .github

Standaardbestanden voor alle repositories in de GitHub-organisatie van Rebrave/BasePulse.

## Wat staat hier

| Bestand | Doel |
| --- | --- |
| [`SECURITY.md`](SECURITY.md) | Beveiligingsbeleid in het Nederlands en Engels. Meldingen gaan naar security@rebrave.nl. GitHub toont dit bestand in elke repository zonder eigen `SECURITY.md`. |
| [`.github/CODEOWNERS`](.github/CODEOWNERS) | Maakt `@basepulse/engineering` eigenaar van deze repository. |
| [`.github/workflows/codeowners-check.yml`](.github/workflows/codeowners-check.yml) | Zet een waarschuwing op een pull request als `CODEOWNERS` ontbreekt. De check slaagt altijd. Hij draait in alle repositories via een ruleset op organisatieniveau. |

## Goed om te weten

- GitHub leest `CODEOWNERS` alleen uit de repository zelf. Elke repository heeft dus een eigen `.github/CODEOWNERS` nodig met `* @basepulse/engineering`.
- Wijzigingen aan `SECURITY.md` gelden meteen voor alle repositories die geen eigen versie hebben.
- Deze repository moet publiek blijven, anders gebruikt GitHub de standaardbestanden niet.
