# Estratto Open Food Facts usato da Rituario

File: `rituario_open_food_facts_estratto.json` (UTF-8, JSON compatto). È lo stesso file che l'app contiene come `alimenti_marca.json`.

## Licenza e attribuzione
- **Banca dati**: Open Database License (ODbL) 1.0 — https://opendatacommons.org/licenses/odbl/1-0/
- **Contenuti dei singoli prodotti**: Database Contents License (DbCL) 1.0 — https://opendatacommons.org/licenses/dbcl/1-0/
- **Attribuzione**: «© Open Food Facts contributors, ODbL» — fonte: https://world.openfoodfacts.org
- Questo estratto è una banca dati derivata: chi lo riusa o lo modifica deve pubblicarlo con la stessa licenza (ODbL) e citare Open Food Facts.
- I dati sono inseriti da volontari e possono contenere errori: vanno confrontati con l'etichetta.

## Contenuto
- Prodotti venduti in Italia con marchio o insegna Lidl (compresi i marchi propri Lidl) ed Esselunga.
- Scaricati con l'API v2 di ricerca di Open Food Facts il 2026-12-10/11 (data nell'intestazione del file: `data`).
- 2802 voci, valori per 100 g (o 100 ml se così in etichetta).

## Formato
In testa: `versione`, `fonte`, `licenza`, `attribuzione`, `data`, `per`, `campi`, `legenda`. Le righe sono in `alimenti`, una per prodotto:

`[id, nome, marca, kcal, f, s, c, z, fi, p, sa, altri_codici?]`

| Campo | Significato |
|---|---|
| `id` | `off-` + codice a barre (8–14 cifre) |
| `nome` | nome italiano (`product_name_it`), senza la marca ripetuta; se più prodotti con stesso nome e marca hanno valori diversi, il nome è completato con il formato o con le kcal |
| `marca` | marca normalizzata (marchio proprio Lidl, oppure "Lidl" o "Esselunga") |
| `kcal` | energia, kcal |
| `f`, `s` | grassi, di cui saturi (g) |
| `c`, `z` | carboidrati, di cui zuccheri (g) |
| `fi` | fibre (g) |
| `p` | proteine (g) |
| `sa` | sale (g) |
| `altri_codici` | facoltativo: altri codici a barre dello stesso prodotto (stesso nome e marca, valori uguali entro il 2%) |

`null` = valore non indicato in Open Food Facts (mai sostituito da 0).

## Come è stato prodotto
Con gli script del repository dell'app:
1. `tools/alimenti/off_scarica.py`: scarica le pagine dell'API (una richiesta ogni 8 s, nessun dato personale).
2. `tools/alimenti/off_costruisci.py`: tiene solo i prodotti con nome italiano e tabella completa (kcal, grassi, carboidrati, proteine, sale), controlla la coerenza delle kcal, normalizza marche e nomi, riunisce i doppi.

Descrizione completa: `docs/alimenti/formato_dati.md`.
