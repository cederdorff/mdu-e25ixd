# Guide: Optimér uden at røre `main`

Efter afleveringen er `main` jeres afleverede version, og den må I ikke ændre. Jeres optimeringer skal stadig udvikles, testes og deployes. Derfor laver I en ny branch, `optimised`, som overtager den rolle, `main` har haft.

<img src="https://raw.githubusercontent.com/cederdorff/mdu-e25ixd/main/slides/assets/optimering-branches-foer-nu.webp" alt="Før afleveringen: feature/login-form brancher ud fra main, får en pull request og merges tilbage i main. Efter afleveringen står main stille. optimised laves fra main, og optimise/filter brancher ud fra optimised, får en pull request og merges tilbage i optimised." style="max-width: 100%; margin: 0.75rem 0;">

**Kort sagt:** I arbejder præcis som før med branch, commit, push, pull request og merge. Den eneste forskel er, at der står `optimised`, hvor der før stod `main`.

## Overblik

<img src="https://raw.githubusercontent.com/cederdorff/mdu-e25ixd/main/slides/assets/optimering-branches-overblik.webp" alt="main er afleveringen og får kun ændringer i README.md og ping.yml. optimised laves fra afleveringen. optimise/filter og optimise/animation brancher hver for sig ud fra optimised, får en pull request og merges tilbage i optimised. optimised merges aldrig ind i main." style="max-width: 100%; margin: 0.75rem 0;">

- **`main`** er det, I afleverede. Det er den version, projektet bedømmes ud fra.
- **`optimised`** er jeres nye "main". Alle optimeringer lander her.
- **`optimised` merges aldrig ind i `main`.**

### Det eneste, der må på `main`

| Fil | Hvorfor på `main`? |
| --- | --- |
| `README.md` | Opdatér dokumentationen, fx links, opsætning og demo-logins. |
| `.github/workflows/*.yml` med ping af Supabase | GitHub kører kun planlagte workflows fra `main`. Ligger filen kun på `optimised`, kører den aldrig, og Supabase sætter projektet på pause. |

Alt andet, dvs. kode, styling, komponenter og data, laver I via `optimised`.

## 1. Opret `optimised` – én gang pr. gruppe

Én i gruppen gør det. Resten henter branchen bagefter.

| Trin | GitHub Desktop | VS Code · Source Control |
| --- | --- | --- |
| Hent nyeste `main` | **Current branch** → `main` → **Fetch origin** → **Pull origin** | Branch nederst → `main` → **⋯** → **Pull** |
| Lav `optimised` | **Branch** → **New branch…** → `optimised` → **Publish branch** | Branch nederst → **Create new branch…** → `optimised` → **Publish Branch** |
| Resten af gruppen | **Fetch origin** → **Current branch** → `optimised` | **⋯** → **Fetch** → branch nederst → `origin/optimised` |

## 2. Arbejd med de seks trin, I kender

Det er de samme seks trin som fra [slides om samarbejde og deployment fra 16/11](https://cederdorff.com/mdu-e25ixd/slides/dynamic-user-interface-07/). Der står bare `optimised` i stedet for `main`:

| Trin | Før | Nu |
| --- | --- | --- |
| 1. Hent nyeste | `main` | `optimised` |
| 2. Lav en branch | fra `main` | fra `optimised`, fx `optimise/filter` |
| 3. Commit og push | i små skridt | i små skridt |
| 4. Pull request | base: `main` | **base: `optimised`** |
| 5. Merge på GitHub | ind i `main` | ind i `optimised` |
| 6. Efter merge | skift til `main` og pull | skift til `optimised` og pull |

Lav én optimering pr. branch. Så er det let at forklare til eksamen, hvad hver ændring gjorde.

## 3. Trin 4: Vælg den rigtige base

GitHub foreslår altid `main` som base. **Ret det hver gang**, før I klikker **Create pull request**:

<img src="https://raw.githubusercontent.com/cederdorff/mdu-e25ixd/main/slides/assets/optimering-pr-base.webp" alt="Comparing changes på GitHub. Forkert: base: main ← compare: optimise/filter, som ville merge optimeringen ind i main. Rigtigt: 1. klik på base og vælg optimised, 2. klik på Create pull request." style="max-width: 100%; margin: 0.75rem 0;">

Er der kommet noget ind i `main` ved en fejl, så sig det til os med det samme, og rør ikke mere ved `main`.

## 4. Vis optimeringerne

Det er helt fint at vise optimeringerne lokalt til eksamen. Skift til `optimised`, kør `npm run dev`, og vis dem i browseren. Det gælder fx, hvis I har bygget med React og React Router og publiceret på GitHub Pages. Her bliver kun `main` publiceret, og sådan skal det være.

### Bruger I Vercel?

Så får I også optimeringerne online helt automatisk. Vercel deployer stadig `main` til production, men `optimised` får sin egen preview-deployment med et fast branch-link:

<img src="https://raw.githubusercontent.com/cederdorff/mdu-e25ixd/main/slides/assets/optimering-vercel-preview.webp" alt="main deployes til Vercel production, projekt.vercel.app, som viser den afleverede version. optimised deployes til et Vercel preview med fast branch-link, projekt-git-optimised-team.vercel.app, som viser den optimerede version." style="max-width: 100%; margin: 0.75rem 0;">

Find linket i Vercel under **Deployments**: Åbn den nyeste deployment af `optimised`, og kopiér domænet med `-git-optimised-` i navnet. Åbn det derefter i et privat vindue:

- **Kræver det login hos Vercel?** Slå **Vercel Authentication** fra under **Settings → Deployment Protection**.
- **Mangler der data, eller virker login ikke?** Jeres environment variables skal også være sat til **Preview**, ikke kun til **Production**.

## 5. Til eksamen: Vis forskellen

GitHub kan vise alle jeres optimeringer samlet. Indsæt jeres eget brugernavn og repo:

```text
https://github.com/brugernavn/repo/compare/main...optimised
```

Så kan I vise præcis, hvad der er ændret siden afleveringen, og bruge jeres pull requests til at fortælle, hvorfor.

## Fejlfinding

| Problem | Løsning |
| --- | --- |
| Pull requesten viser mange ændringer, I ikke har lavet | Base står på `main`. Skift base til `optimised`. |
| En ny branch mangler de seneste optimeringer | Den er lavet fra `main`. Skift til `optimised`, pull, og lav branchen igen. |
| `optimised` står ikke i branch-listen | Klik **Fetch origin**/**Fetch** først. |
| Vercel: Preview-linket kræver login | Slå **Vercel Authentication** fra under **Settings → Deployment Protection**. |
| Vercel: Preview-linket virker, men der er ingen data | Sæt environment variables til **Preview** i Vercel, og redeploy. |
| GitHub Pages viser ikke optimeringerne | Det er meningen. Pages publicerer kun `main`. Vis optimeringerne lokalt fra `optimised`. |
| Supabase er sat på pause | Ping-workflowet ligger ikke på `main`. Læg det på `main`, og klik **Resume project** i Supabase. |

Er I i tvivl, så kom forbi, eller skriv på mail eller Teams.
