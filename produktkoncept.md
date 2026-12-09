# Playbetter — produktkoncept for individuel fodboldtræning

## Kort fortalt

Playbetter hjælper unge fodboldspillere med at træne teknik på egen hånd gennem korte, tydelige øvelser. Spilleren ser en demonstration, prøver øvelsen, registrerer sin indsats og låser gradvist op for nye udfordringer. Træneren kan følge progressionen og senere godkende videoklip.

## Målgruppe og pilot

- **Primær bruger:** unge spillere, først med fokus på U13.
- **Sekundær bruger:** træneren, som vælger relevante øvelser og følger udviklingen.
- **Pilot:** ét hold, én træningskategori og et lille bibliotek på 5–10 øvelser.
- **Første kategori:** boldkontrol og jonglering, fordi øvelserne er lette at forklare og kan opdeles i tydelige niveauer.

## Spillerens første oplevelse

1. Spilleren åbner sin træningssti og ser næste tilgængelige udfordring.
2. En øvelsesside viser mål, udstyr, varighed, trinvis instruktion og kort video/illustration.
3. Spilleren træner og markerer forsøget som gennemført. I pilotfasen kan gennemførelse registreres uden automatisk AI-vurdering.
4. Spilleren optjener XP, ser sin fremgang og låser næste øvelse op efter et klart kriterium.
5. Hvis en øvelse kræver vurdering, kan spilleren indsende et klip til træneren.

## Eksempel på progression

| Niveau | Øvelse | Beståelseskriterium | Belønning |
|---|---|---|---|
| 1 · Starter | Jongler med hop mellem berøringer | 5 kontrollerede berøringer | 50 XP |
| 2 · På vej | Jongler med begge fødder | 10 berøringer i alt | 75 XP + nyt niveau |
| 3 · Tekniker | Skift fod efter hver berøring | 8 skift uden at miste kontrol | 100 XP + badge |

Kriterierne er eksempler og bør justeres med trænere, så de passer til spillernes alder og niveau.

## MVP — det vi bygger først

- Spillerprofil med fornavn/kaldenavn, hold og niveau.
- Træningssti med låste og åbne øvelser.
- Øvelsesdetalje med instruktion, demonstration, kriterier og sikkerhedstip.
- XP, badges og enkel oversigt over gennemførte øvelser.
- Trænerens mulighed for at oprette/tildele øvelser og følge holdets status.
- Manuel gennemførelse i første udgave; videoklip og trænergodkendelse kan være næste trin.

## AI og video — trinvis indfasning

1. **Først:** ingen automatisk bedømmelse. Validér om øvelserne og progressionen skaber lyst til at træne.
2. **Dernæst:** frivillig videoaflevering med trænergodkendelse. Giv spilleren feedback og en ny chance, ikke kun et binært afslag.
3. **Pilotér én målbar øvelse:** fx tælling af jongleringer. AI kan lettere vurdere antal/sekvens end teknisk kvalitet eller om en bevægelse er “rigtig”.
4. **Hold mennesket i løkken:** vis AI-resultat som forslag med sikkerhedsniveau; træneren kan rette det. Gør manuel gennemførelse mulig ved fejl eller dårlige optagelser.

## Tryghed og privatliv fra starten

- Video er privat som udgangspunkt og deles kun med den relevante træner.
- Ingen offentlige profiler, åbne ranglister eller social deling i MVP.
- Indsaml kun de oplysninger, der er nødvendige for træning og holdtilknytning.
- Fastlæg slettefrist for klip, adgangsstyring og samtykkeproces med klubben/forældre før video-pilot.
- Lad belønninger fokusere på egen fremgang og indsats frem for sammenligning mellem børn.

## Hvordan vi ved, om piloten virker

- Hvor mange spillere starter deres første øvelse?
- Hvor mange gennemfører mindst to øvelser i løbet af de første to uger?
- Kommer spillerne tilbage til en ny træningssession?
- Kan spillerne selv forstå instruktion og beståelseskriterier?
- Oplever trænerne, at overblikket er nyttigt uden at skabe ekstra administration?

## Foreslået næste forløb

1. Vælg pilotkategori og få træneren til at godkende 5–10 øvelser og kriterier.
2. Skitsér spillerens skærme: træningssti, øvelse, gennemført og progression.
3. Afprøv en klikbar prototype med 3–5 spillere og en træner.
4. Byg MVP'en uden AI-godkendelse, men med en tydelig plads til videoaflevering i et senere trin.
5. Brug pilotens data og feedback til at vælge, om AI-tælling af én øvelse er værd at udvikle.

## Åbne produktvalg

- Skal spilleren have egen konto, eller starter pilot med en holdkode og enkel profil?
- Skal øvelser vælges individuelt af træneren eller være ens for hele holdet?
- Er første version primært en mobil webapp, så den kan bruges direkte på banen?
- Hvilken kategori har HIF U13-træneren mest brug for at understøtte først?
