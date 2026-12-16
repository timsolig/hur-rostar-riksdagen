# Vem röstar med vem

Statisk sida som visar hur riksdagens partier röstar i voteringar och hur ofta de röstar lika.

Tre vyer:

* **Voteringar.** Riksmöten till vänster, voteringar i mitten. Hovra för att se kammaren och mandaten per parti, klicka för att låsa. När en votering är låst visas varje ledamots röst, grupperad per parti, med sökning och ett filter för dem som röstade mot partiets linje.
* **Samarbete.** Matris med andel lika röster för varje partipar, avgränsad på riksmöten.
* **Egen majoritet.** Välj partier och se mandat, hur ofta de röstat lika per riksmöte, vilka par som drar isär och var de röstat olika.

## Köra lokalt

```sh
python build_data.py          # första gången hämtas alla riksmöten från 2002/03
python -m http.server
```

Öppna http://localhost:8000. Sidan läser `data/` med fetch, så den måste serveras över http.

Senare körningar uppdaterar bara innevarande och föregående riksmöte. `--all` hämtar om allt, `--rm 2019/20` ett enskilt riksmöte. Skriptet använder bara standardbiblioteket.

## GitHub Pages

1. Lägg repot på GitHub.
2. Settings, Pages, Source: **GitHub Actions**.
3. Workflowen hämtar data varje natt, sparar den i `data/` och publicerar sidan. Den körs också vid push och kan startas för hand under Actions.

Workflowen har två jobb: `build` hämtar och sparar data och laddar upp sidan, `deploy` publicerar den. Om bara `deploy` faller, till exempel av ett tillfälligt fel hos GitHub, väljer du **Re-run failed jobs** på körningen. Då publiceras det redan uppladdade paketet utan att data hämtas igen.

## Så räknas det

Ett partis linje i en votering är det alternativ (ja, nej eller avstår) som flest av partiets närvarande ledamöter valde. Två partier är överens när deras linjer är samma. Frånvarande räknas inte, och oavgjort inom ett parti gör att voteringen inte räknas för det partiet.

Bara huvudvoteringar finns med. Omröstningar som inte hör till ett betänkande, till exempel statsministeromröstningar och misstroendeförklaringar, är med och får titel och datum från voteringens eget dokument. Beslut utan omröstning syns inte, så den verkliga samsynen är större än siffrorna. Folkpartiet räknas som Liberalerna.

## Datafiler

* `data/<riksmöte>.json` har voteringarna med röstsummor per parti. Alla vyer läser dem.
* `data/ledamoter/<riksmöte>.json` har varje ledamots röst. `m` är ledamöterna (id, namn, parti, valkrets, sorterade efter parti och namn) och `v` har en sträng per votering, i samma ordning som voteringarna i huvudfilen, med ett tecken per ledamot: `J` ja, `N` nej, `A` avstår, `F` frånvarande, `-` satt inte i riksdagen då. Sidan hämtar filen först när en votering låses.

Källa: Sveriges riksdag, [data.riksdagen.se](https://data.riksdagen.se).
