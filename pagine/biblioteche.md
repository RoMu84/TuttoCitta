# Per biblioteche e archivi

Questa pagina raccoglie i dati del censimento in formati pronti per essere caricati nei sistemi di
biblioteche e archivi. Il catalogo descrive tutti i **2.011 fascicoli** TuttoCittà accertati o
probabili, dal 1981 al 2014, ciascuno con un [codice stabile](edizioni.md#i-codici-dei-fascicoli); per i
1.339 fascicoli presenti nella raccolta riporta anche pagine, formato e il collegamento alla loro
scheda. La raccolta nel suo insieme è descritta nella [scheda archivistica](scheda-raccolta.md), secondo
lo standard ISAD(G).

## I file

<div class="scorri"><table class="schede-tel biblio-file">
<thead><tr><th>File</th><th>Formato</th><th>Contenuto</th><th>Peso</th></tr></thead><tbody>
<tr><td class="tit"><a href="../dati/catalogo.csv">catalogo.csv</a></td><td data-t="Formato">CSV, UTF-8, separato da virgole</td><td class="riga">una riga per fascicolo, coi campi descritti qui sotto</td><td class="ann">624 kB</td></tr>
<tr><td class="tit"><a href="../dati/catalogo.xlsx">catalogo.xlsx</a></td><td data-t="Formato">Excel</td><td class="riga">lo stesso catalogo, con il dizionario dei campi in un foglio a parte</td><td class="ann">249 kB</td></tr>
<tr><td class="tit"><a href="../dati/catalogo-marc.xml">catalogo-marc.xml</a></td><td data-t="Formato">MARCXML (MARC 21)</td><td class="riga">un record bibliografico per fascicolo, come materiale cartografico</td><td class="ann">3,8 MB</td></tr>
<tr><td class="tit"><a href="../dati/fascicoli_lungo.csv">fascicoli_lungo.csv</a></td><td data-t="Formato">CSV, UTF-8</td><td class="riga">il censimento completo, una riga per serie e annata, compresi i fascicoli non pubblicati</td><td class="ann">425 kB</td></tr>
</tbody></table></div>

I file sono aggiornati all'11 dicembre 2026 e si rigenerano a ogni aggiornamento del censimento; i loro indirizzi
non cambiano, e i codici dei fascicoli nemmeno.

## Il dizionario dei campi

Le colonne del catalogo, nell'ordine, con la corrispondenza nelle aree ISBD e nei campi MARC 21 in cui
sono riportate.

<div class="scorri"><table class="schede-tel dizionario">
<thead><tr><th>Campo</th><th>Contenuto</th><th>Esempio</th><th>Corrispondenza</th></tr></thead><tbody>
<tr><td class="tit"><code>codice</code></td><td class="riga">Codice stabile del fascicolo: serie e annata. Non cambia anche se il censimento viene corretto.</td><td data-t="Esempio">TC-MID-9091</td><td data-t="Corrispondenza">MARC 001, 024 8#</td></tr>
<tr><td class="tit"><code>titolo</code></td><td class="riga">Titolo in forma uniforme: il nome del fascicolo nel censimento e l’anno come è stampato in copertina. Le diciture delle copertine cambiano molto da un fascicolo all’altro, e una forma unica tiene il catalogo coerente; sottotitolo e titolo in seconda lingua sono nelle tre colonne seguenti.</td><td data-t="Esempio">Milano e dintorni 1990</td><td data-t="Corrispondenza">ISBD area 1; MARC 245 $a</td></tr>
<tr><td class="tit"><code>complemento_titolo</code></td><td class="riga">Sottotitolo stampato in copertina sotto «TuttoCittà» e l’anno: c’è in tutte le copertine degli anni ottanta, da Milano 81 ad Asti 90, tranne quelle della serie edifici.</td><td data-t="Esempio">Una guida utile e completa della tua città</td><td data-t="Corrispondenza">ISBD area 1; MARC 245 $b</td></tr>
<tr><td class="tit"><code>titolo_parallelo</code></td><td class="riga">Titolo in seconda lingua dei fascicoli bilingui, con l’anno come accanto a «TuttoCittà»: «Die ganze Stadt» (Bolzano - Trento 81-83), «ToutVille» (Aosta 81-83), «Städteführer» (Bolzano 84-89), «TuttoCittà - Städteführer» (Bolzano dal 92; nel 90/91 e nel 91 solo il titolo italiano).</td><td data-t="Esempio">Städteführer 86</td><td data-t="Corrispondenza">ISBD area 1; MARC 246 31 $a</td></tr>
<tr><td class="tit"><code>complemento_parallelo</code></td><td class="riga">Sottotitolo in seconda lingua, dove c’è: Bolzano - Trento 81-83, Bolzano 84-89, Aosta 81-83 (senza accenti, come in copertina).</td><td data-t="Esempio">Nützliches und Wissenswertes über Deine Stadt</td><td data-t="Corrispondenza">ISBD area 1; MARC 246 31 $b</td></tr>
<tr><td class="tit"><code>edizione</code></td><td class="riga">Dicitura di edizione della copertina, dove c’è: i fascicoli del nuovo layout di inizio anni novanta, da Cuneo 1990 ad Asti 1991, portano «NUOVO! Edizione 1990», «Edizione 90/91» o «Edizione 1991».</td><td data-t="Esempio">Edizione 1990</td><td data-t="Corrispondenza">ISBD area 2; MARC 250 $a</td></tr>
<tr><td class="tit"><code>serie</code></td><td class="riga">Serie, cioè la linea di fascicoli che continua di anno in anno.</td><td data-t="Esempio">Milano e dintorni</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>collana</code></td><td class="riga">Sempre TuttoCittà.</td><td data-t="Esempio">TuttoCittà</td><td data-t="Corrispondenza">ISBD area 6; MARC 490 $a</td></tr>
<tr><td class="tit"><code>regione</code></td><td class="riga">Regione del fascicolo.</td><td data-t="Esempio">Lombardia</td><td data-t="Corrispondenza">MARC 651 $a</td></tr>
<tr><td class="tit"><code>annata</code></td><td class="riga">Annata editoriale.</td><td data-t="Esempio">1990/91</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>anno_copertina</code></td><td class="riga">Anno come è stampato in copertina («1990», «90/91», «1999/2000»); fra parentesi, «(98)», quando non è stampato ed è desunto, come nelle copertine riformate del 1997–1998.</td><td data-t="Esempio">1990</td><td data-t="Corrispondenza">MARC 264 $c, 008/07-10</td></tr>
<tr><td class="tit"><code>aggiornamento</code></td><td class="riga">Mese di aggiornamento indicato nel fascicolo, se noto.</td><td data-t="Esempio">gennaio 1990</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>luogo</code></td><td class="riga">Luogo di pubblicazione: sempre Torino, indicato nel colophon.</td><td data-t="Esempio">Torino</td><td data-t="Corrispondenza">ISBD area 4; MARC 264 $a</td></tr>
<tr><td class="tit"><code>editore</code></td><td class="riga">Editore, in forma normalizzata; «A oppure B» se non è ancora verificato.</td><td data-t="Esempio">STET S.p.A.</td><td data-t="Corrispondenza">ISBD area 4; MARC 264 $b</td></tr>
<tr><td class="tit"><code>dicitura_editore</code></td><td class="riga">L’editore come è scritto nel colophon.</td><td data-t="Esempio">EDITORE STET S.p.A.</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>direttore</code></td><td class="riga">Direttore responsabile indicato nel colophon.</td><td data-t="Esempio">Michele Torre</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>stampatore</code></td><td class="riga">Lo stampatore come è scritto nel colophon: sempre la ILTE di Moncalieri, dal 2013 col nome Rotosud.</td><td data-t="Esempio">Stampa ILTE - Moncalieri (Torino)</td><td data-t="Corrispondenza">ISBD area 4; MARC 264 #3</td></tr>
<tr><td class="tit"><code>scala</code></td><td class="riga">Sempre «Scale varie»: la scala non è indicata e cambia da tavola a tavola.</td><td data-t="Esempio">Scale varie</td><td data-t="Corrispondenza">ISBD area 3; MARC 255 $a</td></tr>
<tr><td class="tit"><code>pagine</code></td><td class="riga">Numero delle pagine, per i fascicoli in raccolta.</td><td data-t="Esempio">160</td><td data-t="Corrispondenza">ISBD area 5; MARC 300 $a</td></tr>
<tr><td class="tit"><code>dimensioni</code></td><td class="riga">Formato, per i fascicoli in raccolta.</td><td data-t="Esempio">246 x 280 mm</td><td data-t="Corrispondenza">ISBD area 5; MARC 300 $c</td></tr>
<tr><td class="tit"><code>copertina</code></td><td class="riga">Spessore della copertina: grossa o sottile.</td><td data-t="Esempio">grossa</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>layout</code></td><td class="riga">Impostazione grafica del fascicolo, secondo la classificazione del censimento.</td><td data-t="Esempio">TuttoCittà &#x27;90 classico iniziale</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>esistenza</code></td><td class="riga">«accertato» se la pubblicazione è documentata, «probabile» se è dedotta.</td><td data-t="Esempio">accertato</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>in_raccolta</code></td><td class="riga">«sì» se un esemplare è nella Raccolta TuttoCittà R. Mura.</td><td data-t="Esempio">sì</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>da_verificare</code></td><td class="riga">Campi il cui valore attende la verifica sul colophon.</td><td data-t="Esempio">direttore</td><td data-t="Corrispondenza">MARC 500</td></tr>
<tr><td class="tit"><code>scheda</code></td><td class="riga">Indirizzo della scheda del fascicolo sul sito, per i fascicoli in raccolta.</td><td data-t="Esempio">indirizzo della scheda</td><td data-t="Corrispondenza">MARC 856 $u</td></tr>
</tbody></table></div>

## I record MARC 21

Il file MARCXML contiene un record per fascicolo, con il tipo di record del materiale cartografico
(leader 06 = e, 007 e 008 per un atlante a stampa). I record sono a livello minimo (leader 17 = 7) e
senza punteggiatura ISBD (leader 18 = c): vanno rivisti secondo le regole del catalogo che li accoglie.
Il codice del fascicolo è nel campo 001 e nel 024; il titolo, in forma uniforme, nel 245, col sottotitolo in $b dove c'è; il titolo parallelo dei fascicoli bilingui (tedesco per Bolzano, francese per Aosta) nel 246, la dicitura di edizione (dove c'è) nel 250, la scala nel 255, editore e data nel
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
