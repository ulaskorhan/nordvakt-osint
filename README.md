# Nordvakt

OSINT-plattform for Norge, bygget på åpne offentlige data.

**Demo:** https://ulaskorhan.github.io/nordvakt-osint/ (statisk øyeblikksbilde av oversikten, oppdatert hver time)

## Arkitektur: entiteter, connectors og visninger

Alt er en **entitet** med en id på formen `<prefiks>:<nøkkel>`:

| Type | Id-eksempel | Kilde |
|---|---|---|
| Organisasjon | `org:983452841`, `orgnavn:Gassco` | Enhetsregisteret, nyheter |
| Fartøy | `vessel:257130600` | Kystverket AIS |
| Overvåkingssone | `zone:karsto` | `data/zones.json` |
| Sted | `place:Bodø` | Kartverket stedsnavn |
| Nyhetssak | `article:<hash>` | RSS |
| Person (bare som rolle) | `person:<hash>` | Enhetsregisteret |

Hver datakilde er en **connector** i `app/connectors/`. En connector kan søke, slå opp entiteter den eier, og utvide *hvilken som helst* entitet med det kilden vet om den. AIS-connectoren finner for eksempel fartøy nær et sted fra nyhetene, og nyhets-connectoren finner saker som nevner et selskap fra registeret. En ny kilde er én ny fil som arver fra `Connector` i `base.py` og legges til i `CONNECTORS` i `app/core.py`.

**Søk**-fanen (`/api/search`, `/api/entity`) går mot alle connectors samtidig. Entitetssiden viser alt som er funnet på kart, i graf og på tidslinje. Alle entiteter og relasjoner som slås opp, lagres i `data/entiteter.sqlite`, unntatt personer.

## Forhåndsdefinerte visninger

**Oversikt.** Startsiden i appen (`/api/dashboard`), i rekkefølgen nyheter, selskaper og organisasjoner, maritim. Den åpner i en enkel visning som beskriver situasjonen i klartekst. «Full oversikt» viser nøkkeltall, kart, grafer og kildelogg. Oppdateres hvert minutt.

**Sammenhenger.** Oversikten kobler kildene mot hverandre: organisasjoner og steder som nevnes i de samme sakene (med sakene bak hver kobling), organisasjonsnavn slått opp i Enhetsregisteret (bare entydige treff), og land i nyhetene ved siden av antall fartøy under samme flagg. En kobling er en indikator, ikke en påvist forbindelse. Organisasjoner må være nevnt i minst to saker for å tas med.

**Trender.** Fanen «Trender» (`/api/trends`, `app/trends.py`) følger 24 ord i nyhetene over 26 uker, f.eks. Russland, Kina, KI, Nvidia, drone, cyberangrep og Trump. Ordlisten og mønstrene ligger i `data/trends.json`. Den viser andelen av sakene som nevner hvert ord (per dag med tre dagers snitt, eller per uke), hvilke ord som står i de samme sakene oftere enn tilfeldig, og utslag: uker der et ord brått nevnes minst dobbelt så ofte som før, med sakene bak. Grunnlaget er Nordvakts eget nyhetsarkiv, som startet i november 2026. Ukene før vises som ikke samlet til arkivet har vokst. I den statiske demoen tas ukeshistorikken vare på ved at hvert øyeblikksbilde fletter inn forrige publiserte `trends.json`.

**Scenarier.** Fanen «Scenarier» (`/api/scenarios`, `app/scenarios.py`) stiller ett spørsmål per kort, for eksempel om krigen i Ukraina går mot en slutt, en frossen konflikt eller en opptrapping. Hvert kort har historiske paralleller med kilde (Store norske leksikon, Norges Bank, Wikipedia), tre mulige utfall og tegnene man ville sett i nyhetene om hvert utfall er på vei. Norske temaer står først, som forholdet til Russland i nordområdene. Kortene og mønstrene skrives for hånd i `data/scenarier.json`. Et kort kan ha to kontekstmønstre (`kontekst` og `kontekst_også`), og da må saken treffe begge, for eksempel et sted i nord og et sikkerhetstema; det eneste som beregnes, er hvor ofte hvert tegn nevnes siste 14 dager, og om det er mer enn de fire ukene før. Scenariene rangeres ikke, og siden gir ingen sannsynligheter. Det er historisk kontekst, ikke prognose eller investeringsråd.

**Maritim.** Henter sanntids AIS fra Kystverkets åpne strøm (`153.44.253.27:5631`, NLOD) og viser fartøy på kart med flaggstat utledet fra MMSI. Appen varsler når:
- `flagg_i_sone`: et fartøy med flagg på overvåkingslisten (`WATCH_FLAGS` i `app/ais.py`) går inn i en sone
- `opphold`: et utenlandsk fartøy holder lav fart (< 1,5 kn) i over 20 minutter i en sone

Sonene ligger i `data/zones.json` og kan redigeres fritt. Koordinatene er omtrentlige. Varslene er indikatorer og må vurderes manuelt.

**Selskapsnettverk.** Bruker Enhetsregisterets åpne API. Du søker opp et selskap og utvider grafen selskap for selskap med rolleinnehavere (styre, daglig leder, revisor og så videre). Personer kobles på navn og fødselsdato, men bare fødselsåret vises (dataminimering).

**Nyheter.** Henter RSS fra NRK (inkludert regionkontorene langs kysten), E24, VG, Teknisk Ukeblad og regjeringen.no hvert 15. minutt. Kildene står i `data/feeds.json`. Den norske språkmodellen `nb_core_news_md` fra spaCy finner organisasjoner, steder og hendelser i tittel og ingress. Steder plasseres på kartet via Kartverkets stedsnavn-API. For å unngå feilplasseringer godtas bare større stedstyper som kommune, by, fjord og havn, og landnavn plasseres aldri. Saker som nevner et emneord fra `feeds.json` blir markert. Organisasjoner kan åpnes direkte i selskapsnettverket.

Personnavn gjenkjennes av modellen, men forkastes med vilje og lagres ikke.

**Kildelogg.** Alle oppslag mot eksterne kilder logges i `data/kildelogg.sqlite` med tidspunkt, URL og SHA-256 av svaret.

## Kjøre lokalt

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m spacy download nb_core_news_md
.venv/bin/uvicorn app.main:app --port 8000
```

Åpne http://localhost:8000.

## Statisk demo på GitHub Pages

GitHub Pages kan bare vise statiske filer, så demoen er et øyeblikksbilde. `.github/workflows/pages.yml` kjører hver time: `scripts/snapshot.py` lytter på AIS i fire minutter og henter nyhetene, og `scripts/build_site.py` bygger forsiden og oversikten med dataene som JSON. Søk, live-kart og selskapsnettverk finnes bare når du kjører Nordvakt selv.

Kystverkets TCP-strøm svarer ikke fra GitHub, så demoen henter AIS fra BarentsWatch sitt AIS-API (`app/barentswatch.py`). Det krever en gratis API-klient fra https://www.barentswatch.no/minside/ med tilgang til AIS, lagret som repo-hemmelighetene `BARENTSWATCH_CLIENT_ID` og `BARENTSWATCH_CLIENT_SECRET`.

GitHub stanser planlagte kjøringer etter 60 dager uten aktivitet i repoet. Start dem igjen under Actions.

## Avgrensning

Plattformen handler om virksomheter, infrastruktur og fartøy, ikke om å kartlegge privatpersoner. Personopplysninger fra offentlige registre brukes bare som roller i virksomheter.

## Mulige neste steg

- Saksmapper: lagre entiteter og notater i en etterforskning og eksportere med kildehenvisninger
- Generelle varselregler på tvers av kilder
- Sanksjonsscreening av selskaper og fartøy (OpenSanctions)
- Lagre AIS-historikk (PostGIS) for å oppdage AIS-brudd («dark activity») og møter mellom fartøy
- Koble fartøy til rederi og eier
- Bytte til NB-BERT (Nasjonalbiblioteket) for mer presis gjenkjenning av enheter i nyhetene
