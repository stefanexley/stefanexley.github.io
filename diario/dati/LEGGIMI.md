# Estratto Open Food Facts usato da Rituario

File (UTF-8, JSON compatto), identici a quelli contenuti nell'app:
- `rituario_open_food_facts_estratto.json` = `alimenti_marca.json` (marche);
- `rituario_alimenti_italiani_off.json` = `alimenti_italiani.json` (30 alimenti italiani generici, valori copiati da un prodotto Open Food Facts indicato in ogni riga).

## Licenza e attribuzione
- **Banca dati**: Open Database License (ODbL) 1.0 — https://opendatacommons.org/licenses/odbl/1-0/
- **Contenuti dei singoli prodotti**: Database Contents License (DbCL) 1.0 — https://opendatacommons.org/licenses/dbcl/1-0/
- **Attribuzione**: «© Open Food Facts contributors, ODbL» — fonte: https://world.openfoodfacts.org
- Questo estratto è una banca dati derivata: chi lo riusa o lo modifica deve pubblicarlo con la stessa licenza (ODbL) e citare Open Food Facts.
- I dati sono inseriti da volontari e possono contenere errori: vanno confrontati con l'etichetta.

## Contenuto
- Versione 3 (app 0.11.0): 11621 voci, valori per 100 g (o 100 ml se così in etichetta).
- 2802 prodotti con marchio o insegna Lidl (compresi i marchi propri Lidl) ed Esselunga, scaricati con l'API v2 il 2026-12-10/11.
- 8819 prodotti venduti in Italia di tutte le marche: dall'export completo di Open Food Facts del 2026-12-13, i 9000 più scansionati (scansioni uniche) con tabella completa, dopo la pulizia, con i doppi riuniti.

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

3. `tools/alimenti/off_italia_scarica.py` e `off_italia_costruisci.py` (versione 3): leggono in streaming l'export CSV completo, tengono i prodotti venduti in Italia con tabella completa, applicano la stessa pulizia più un controllo della lingua del nome, ordinano per scansioni e tengono i primi 9000.
4. `tools/alimenti/italiani_costruisci.py`: per 30 alimenti italiani assenti in Ciqual copia i valori di un prodotto scelto (kcal più vicine alla mediana dei prodotti con lo stesso nome semplice).

Descrizione completa: `docs/alimenti/formato_dati.md`.
