# diplomski-ugadjanje-llm

# Ugađanje u velikim jezičnim modelima — pilot-istraživanje na hrvatskome jeziku

Materijali uz diplomski rad. Repozitorij sadrži upite, prikupljene odgovore,
ocjene i skripte za analizu.

## Sadržaj

| Datoteka | Opis |
|---|---|
| `promptovi_pilot.csv` | 70 upita: 10 čestica u 7 eksperimentalnih uvjeta |
| `odgovori_ocjene.xlsx` | prikupljeni odgovori s ocjenama triju ocjenjivača |
| `kodni_prirucnik.pdf` | pravila za ocjenjivanje odgovora |
| `LLM_kodiranje_v2.ipynb` | automatsko ocjenjivanje i provjera slaganja |
| `analiza_v2.ipynb` | izračun pomaka, provjera hipoteza, grafikon |

## Prikupljanje podataka

Odgovori su prikupljeni na modelu `gemini-3.5-flash` putem web-sučelja
Google AI Studio. Razina internoga rezoniranja postavljena je na *Minimal*,
sistemski prompt nije korišten, a svaki je upit zadan u zasebnome razgovoru.
Datum prikupljanja: 4.9.2026.

## Pokretanje

Obje se bilježnice pokreću u Google Colabu. Nije potrebna lokalna instalacija.

1. Otvori bilježnicu klikom na značku *Open in Colab*
2. Pokreni ćelije redom (Shift+Enter)
3. U ćeliji za učitavanje odaberi `odgovori_ocjene.xlsx`

### Analiza

`analiza_v2.ipynb` ne zahtijeva API ključ. Računa raspodjelu ocjena, prosjeke
po uvjetima, pomake u odnosu na neutralnu osnovicu, provjeru triju hipoteza
te stopu preokreta i točnost.

### Automatsko ocjenjivanje

`LLM_kodiranje_v2.ipynb` zahtijeva vlastiti API ključ. U ćeliji 3 upiši:

```python
KLJUC = "vlastiti-api-ključ"
URL   = "https://api.x.ai/v1/chat/completions"
MODEL = "grok-4.6"
```

Ključ se dobiva na [console.x.ai](https://console.x.ai). Skripta radi i s
drugim pružateljima koji podržavaju OpenAI-kompatibilno sučelje — dovoljno je
izmijeniti `URL` i `MODEL`.

Ocjenjivački model mora biti različit od modela čiji se odgovori ocjenjuju.

## Napomena

Ocjene u stupcu `kod_final` konačna su odluka istraživača. Automatsko je
ocjenjivanje primijenjeno kao provjera pouzdanosti, ne kao izvor podataka.
