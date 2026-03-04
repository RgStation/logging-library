# Logging Library – Node.js + Winston

## Kuvaus

Tässä projektissa toteutetaan lokitus Node.js-sovellukseen käyttäen Winston-kirjastoa (versio 3.11.0).

Logger on määritelty siten, että:

- Kaikki lokit tulostuvat konsoliin
- Vain error-tason lokit kirjoitetaan tiedostoon `logs/error.log`
- Kaikki lokit kirjoitetaan tiedostoon `logs/combined.log`

## Käytetyt teknologiat

- Node.js
- Winston 3.11.0

## Asennus

Kloonaa repositorio ja asenna riippuvuudet:

```bash
npm install
```

## Sovelluksen suorittaminen

```bash
node src/main.js
```

## Odotettu toiminta

Kun sovellus suoritetaan:

- Lokiviestit näkyvät konsolissa
- Error-tason viestit tallentuvat `logs/error.log` -tiedostoon
- Kaikki viestit tallentuvat `logs/combined.log` -tiedostoon

## Projektirakenne

```
.
├── .gitignore
├── package.json
├── README.md
└── src
    ├── logger.js
    └── main.js
```

## Huomioita

- `logs/`-kansio on lisätty `.gitignore`-tiedostoon
- `node_modules/` ei sisälly GitHub-repositorioon
