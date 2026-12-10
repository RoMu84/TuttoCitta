# Per biblioteche e archivi

Questa pagina raccoglie i dati del censimento in formati pronti per essere caricati nei sistemi di
biblioteche e archivi. Il catalogo descrive tutti i **2.011 fascicoli** TuttoCittà accertati o
probabili, dal 1981 al 2014, ciascuno con un [codice stabile](edizioni.md#i-codici-dei-fascicoli); per i
1.338 fascicoli presenti nella raccolta riporta anche pagine, formato e il collegamento alla loro
scheda. La raccolta nel suo insieme è descritta nella [scheda archivistica](scheda-raccolta.md), secondo
lo standard ISAD(G).

## I file

| File | Formato | Contenuto | Peso |
|---|---|---|---|
| [catalogo.csv](../dati/catalogo.csv) | CSV, UTF-8, separato da virgole | una riga per fascicolo, coi campi descritti qui sotto | 591 kB |
| [catalogo.xlsx](../dati/catalogo.xlsx) | Excel | lo stesso catalogo, con il dizionario dei campi in un foglio a parte | 225 kB |
| [catalogo-marc.xml](../dati/catalogo-marc.xml) | MARCXML (MARC 21) | un record bibliografico per fascicolo, come materiale cartografico | 3,7 MB |
| [fascicoli_lungo.csv](../dati/fascicoli_lungo.csv) | CSV, UTF-8 | il censimento completo, una riga per serie e annata, compresi i fascicoli non pubblicati | 425 kB |

I file sono aggiornati al 10 dicembre 2026 e si rigenerano a ogni aggiornamento del censimento; i loro indirizzi
non cambiano, e i codici dei fascicoli nemmeno.

## Il dizionario dei campi

Le colonne del catalogo, nell'ordine, con la corrispondenza nelle aree ISBD e nei campi MARC 21 in cui
sono riportate.

| Campo | Contenuto | Esempio | Corrispondenza |
|---|---|---|---|
| `codice` | Codice stabile del fascicolo: serie e annata. Non cambia anche se il censimento viene corretto. | TC-MID-9091 | MARC 001, 024 8# |
| `titolo` | Titolo come compare in copertina. | Milano e dintorni 1990 | ISBD area 1; MARC 245 $a |
| `edizione` | Dicitura di edizione della copertina, dove c’è: i fascicoli del nuovo layout di inizio anni novanta, da Cuneo 1990 ad Asti 1991, portano «NUOVO! Edizione 1990», «Edizione 90/91» o «Edizione 1991». | Edizione 1990 | ISBD area 2; MARC 250 $a |
| `serie` | Serie, cioè la linea di fascicoli che continua di anno in anno. | Milano e dintorni | MARC 500 |
| `collana` | Sempre TuttoCittà. | TuttoCittà | ISBD area 6; MARC 490 $a |
| `regione` | Regione del fascicolo. | Lombardia | MARC 651 $a |
| `annata` | Annata editoriale. | 1990/91 | MARC 500 |
| `anno_copertina` | Anno come è stampato in copertina («1990», «90/91», «1999/2000»); fra parentesi, «(98)», quando non è stampato ed è desunto, come nelle copertine riformate del 1997–1998. | 1990 | MARC 264 $c, 008/07-10 |
| `aggiornamento` | Mese di aggiornamento indicato nel fascicolo, se noto. | gennaio 1990 | MARC 500 |
| `luogo` | Luogo di pubblicazione: sempre Torino, indicato nel colophon. | Torino | ISBD area 4; MARC 264 $a |
| `editore` | Editore, in forma normalizzata; «A oppure B» se non è ancora verificato. | STET S.p.A. | ISBD area 4; MARC 264 $b |
| `dicitura_editore` | L’editore come è scritto nel colophon. | EDITORE STET S.p.A. | MARC 500 |
| `direttore` | Direttore responsabile indicato nel colophon. | Michele Torre | MARC 500 |
| `stampatore` | Lo stampatore come è scritto nel colophon: sempre la ILTE di Moncalieri, dal 2013 col nome Rotosud. | Stampa ILTE - Moncalieri (Torino) | ISBD area 4; MARC 264 #3 |
| `scala` | Sempre «Scale varie»: la scala non è indicata e cambia da tavola a tavola. | Scale varie | ISBD area 3; MARC 255 $a |
| `pagine` | Numero delle pagine, per i fascicoli in raccolta. | 160 | ISBD area 5; MARC 300 $a |
| `dimensioni` | Formato, per i fascicoli in raccolta. | 246 x 280 mm | ISBD area 5; MARC 300 $c |
| `copertina` | Spessore della copertina: grossa o sottile. | grossa | MARC 500 |
| `layout` | Impostazione grafica del fascicolo, secondo la classificazione del censimento. | TuttoCittà '90 classico iniziale | MARC 500 |
| `esistenza` | «accertato» se la pubblicazione è documentata, «probabile» se è dedotta. | accertato | MARC 500 |
| `in_raccolta` | «sì» se un esemplare è nella Raccolta TuttoCittà R. Mura. | sì | MARC 500 |
| `da_verificare` | Campi il cui valore attende la verifica sul colophon. | direttore | MARC 500 |
| `scheda` | Indirizzo della scheda del fascicolo sul sito, per i fascicoli in raccolta. | indirizzo della scheda | MARC 856 $u |

## I record MARC 21

Il file MARCXML contiene un record per fascicolo, con il tipo di record del materiale cartografico
(leader 06 = e, 007 e 008 per un atlante a stampa). I record sono a livello minimo (leader 17 = 7) e
senza punteggiatura ISBD (leader 18 = c): vanno rivisti secondo le regole del catalogo che li accoglie.
Il codice del fascicolo è nel campo 001 e nel 024; il titolo nel 245, la dicitura di edizione (dove c'è) nel 250, la scala nel 255, editore e data nel
264 (secondo indicatore 1), lo stampatore in un secondo 264 (secondo indicatore 3), pagine e formato nel 300, la collana nel 490, la regione nel 651; serie, annata, mese di
aggiornamento, direttore, dicitura del colophon, copertina e presenza nella raccolta sono note 500. Dove
la data non è nota il 264 la riporta fra parentesi quadre col punto interrogativo; dove l'editore non è
ancora verificato riporta le due possibilità.

## Licenza e citazione

I dati sono rilasciati con licenza [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.it): si
possono copiare, caricare in altri sistemi e modificare, citando la fonte. Il dataset si cita così:
Mura, Roberto (2026). *TuttoCittà: ricostruzione della storia editoriale (1981-2014)*. Zenodo.
[10.5281/zenodo.21820762](https://doi.org/10.5281/zenodo.21820762). Come citare un singolo fascicolo è
spiegato nella pagina della [licenza](licenza.md#come-citare-un-singolo-fascicolo).

## Contatti

Per domande, correzioni o dati in altri formati si può scrivere al contatto in fondo alla pagina.
Fotografie o scansioni dei fascicoli presenti nella raccolta sono disponibili su richiesta.
