# Opskriftsprogram

En personlig opskriftsbog i browseren: opskrifter med billeder og kategorier, skalering af portioner, madlavning trin for trin med timere, madplan for ugen og en samlet indkøbsliste.

Siden ligger på **https://daugaard92.github.io/Opskriftsprogram/**.

## Filer

| Fil | Indhold |
|---|---|
| `index.html` | Hele programmet i én fil (HTML, CSS og JavaScript). Al tekst er på dansk. |
| `library.json` | Opskrifterne fra kogebøgerne: ingredienser i danske mål, sidehenvisning, kategorier og kost. |
| `photos/` | Billeder til bogopskrifterne: enkeltbilleder og samlede billedark (`pk1.webp` osv.) med fotografens navn og licens i `library.json`. |
| `privatliv.html` | Privatlivspolitik, som Googles samtykkeskærm kan linke til. |
| `.nojekyll` | Får GitHub Pages til at servere filerne, som de er. |

## Synkronisering

Med "Log ind med Google" gemmes alt i programmets skjulte app-mappe på brugerens Google Drive (tilladelsen `drive.appdata`): opskrifterne i `opskrifter.json` og hvert billede i sin egen fil, `img-<id>.txt`. Uden login gemmes alt kun i browseren (localStorage og IndexedDB til billeder).

Google-klient-id'et står i konstanten `CLIENT` i `index.html`. Indtil videre bruges det samme klient-id som Bokseprogram, fordi begge sider ligger på `daugaard92.github.io`. Sådan får programmet sit eget:

1. Opret et projekt på https://console.cloud.google.com, og slå **Google Drive API** til.
2. Under **Google Auth Platform**: udfyld samtykkeskærmen (navn: Opskriftsprogram, privatlivspolitik: `https://daugaard92.github.io/Opskriftsprogram/privatliv.html`), tilføj scope `.../auth/drive.appdata`, og tilføj din egen Google-konto som testbruger.
3. Opret en **OAuth-klient** af typen *Webapplikation* med `https://daugaard92.github.io` under *Godkendte JavaScript-oprindelser*.
4. Sæt det nye klient-id ind i `CLIENT` i `index.html`.

Bemærk: med et nyt klient-id hører data til en ny app-mappe på Drive. Tag en sikkerhedskopi under Mere først, og hent den ind igen efter skiftet.
