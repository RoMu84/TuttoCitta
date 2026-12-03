# Cerca un articolo

Cerca una parola, un nome o un luogo fra i titoli degli articoli pubblicati nelle rubriche dei
TuttoCittà: quella degli anni novanta e quella, molto più breve, di fine anni duemila - inizio anni
dieci. Per ogni titolo trovato sono indicati la rubrica, il fascicolo e l'annata in cui comparve, con un
collegamento all'indice degli articoli della relativa pagina regionale.

La ricerca comprende soltanto i fascicoli presenti nella raccolta: un argomento che qui non compare
potrebbe trovarsi in uno dei fascicoli ancora mancanti.

<div class="cerca-raccolta">
<label class="largo">Parole da cercare <input type="search" id="ca-testo" autocomplete="off" placeholder="per esempio: castello, Valtellina, ricetta"></label>
<label>Regione <select id="ca-regione"><option value="">Tutte le regioni</option><option value="abruzzo">Abruzzo</option><option value="basilicata">Basilicata</option><option value="calabria">Calabria</option><option value="campania">Campania</option><option value="emilia-romagna">Emilia - Romagna</option><option value="friuli-venezia-giulia">Friuli - Venezia Giulia</option><option value="lazio">Lazio</option><option value="liguria">Liguria</option><option value="lombardia">Lombardia</option><option value="marche">Marche</option><option value="molise">Molise</option><option value="piemonte">Piemonte</option><option value="puglia">Puglia</option><option value="sardegna">Sardegna</option><option value="sicilia">Sicilia</option><option value="toscana">Toscana</option><option value="trentino-alto-adige">Trentino - Alto Adige</option><option value="umbria">Umbria</option><option value="valle-daosta">Valle d'Aosta</option><option value="veneto">Veneto</option></select></label>
<label>Provincia <select id="ca-provincia" disabled><option value="">Tutte le province</option></select></label>
<label>Rubrica <select id="ca-periodo"><option value="">Tutte</option><option value="90">Anni novanta</option><option value="00">Fine anni duemila - inizio anni dieci</option></select></label>
</div>
<div id="ca-esito" aria-live="polite"><p class="cr-nota">Caricamento dei titoli…</p></div>

<script>
(function(){
  var T = document.getElementById('ca-testo'), R = document.getElementById('ca-regione'),
      V = document.getElementById('ca-provincia'), P = document.getElementById('ca-periodo'), E = document.getElementById('ca-esito'), D = null, tempo;
  var COL = ['Titolo', 'Rubrica', 'Fascicolo', 'Annata', 'Regione'];
  function esc(s){ return String(s == null ? '' : s).replace(/[&<>"]/g, function(c){
    return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]; }); }
  // Senza accenti e senza maiuscole, lettera per lettera, così che le posizioni restino quelle del
  // titolo e si possano evidenziare le parole trovate.
  function piano(s){ var o = ''; for (var i = 0; i < s.length; i++) {
    var c = s[i].normalize ? s[i].normalize('NFD').replace(/[̀-ͯ]/g, '') : s[i];
    o += (c || s[i]).charAt(0).toLowerCase(); } return o; }
  function annata(a){ var n = parseInt(a.slice(0, 2), 10); return (n >= 80 ? 1900 + n : 2000 + n) + '/' + a.slice(3); }
  function evidenzia(t, parole){
    var p = piano(t), segni = new Array(t.length + 1).join('0').split('');
    parole.forEach(function(w){ var i = p.indexOf(w);
      while (i >= 0) { for (var k = i; k < i + w.length; k++) segni[k] = '1'; i = p.indexOf(w, i + 1); } });
    var h = '', dentro = false;
    for (var i = 0; i < t.length; i++) {
      if (segni[i] === '1' && !dentro) { h += '<mark>'; dentro = true; }
      if (segni[i] !== '1' && dentro) { h += '</mark>'; dentro = false; }
      h += esc(t[i]);
    }
    return h + (dentro ? '</mark>' : '');
  }
  function cerca(){
    if (!D) return;
    var q = piano(T.value.trim()), parole = q.split(/[^a-z0-9]+/).filter(function(w){ return w; }),
        reg = R.value, prov = V.value, per = P.value;
    if (q.replace(/[^a-z0-9]/g, '').length < 3 && !reg) {
      E.innerHTML = '<p class="cr-nota">Scrivi almeno tre lettere, oppure scegli una regione per vederne tutti i titoli.</p>';
      return;
    }
    var righe = [], fascicoli = 0;
    D.F.forEach(function(f){
      var r = D.R[f[0]];
      if (reg && r[1] !== reg) return;
      var novanta = parseInt(f[2].slice(0, 2), 10) >= 80;
      if (per === '90' && !novanta || per === '00' && novanta) return;
      var prima = righe.length;
      f[3].forEach(function(rub){ if (prov && rub[2].indexOf(prov) < 0) return; rub[1].forEach(function(t){
        var p = piano(t);
        if (parole.every(function(w){ return p.indexOf(w) >= 0; })) righe.push([t, rub[0], f, r]);
      }); });
      if (righe.length > prima) fascicoli++;
    });
    if (!righe.length) { E.innerHTML = '<p class="cr-nota">Nessun titolo trovato.</p>'; return; }
    var h = '<p class="dim">' + righe.length + (righe.length === 1 ? ' articolo' : ' articoli') + ' in '
      + fascicoli + (fascicoli === 1 ? ' fascicolo' : ' fascicoli') + '</p>'
      + '<div class="scorri"><table class="dati ca"><thead><tr>'
      + COL.map(function(c){ return '<th>' + c + '</th>'; }).join('') + '</tr></thead><tbody>';
    righe.forEach(function(x){
      var f = x[2], r = x[3];
      var cel = [evidenzia(x[0], parole), esc(x[1]), esc(f[1]), annata(f[2]),
                 '<a href="' + r[1] + '.html#articoli-' + f[2].replace('/', '-') + '">' + esc(r[0]) + '</a>'];
      h += '<tr>' + cel.map(function(c, k){ return '<td class="ca-' + k + '" data-l="' + COL[k] + '">' + c + '</td>'; }).join('') + '</tr>';
    });
    E.innerHTML = h + '</tbody></table></div>';
  }
  function presto(){ clearTimeout(tempo); tempo = setTimeout(cerca, 200); }
  // La provincia dipende dalla regione: solo quelle che hanno almeno una rubrica con articoli.
  function province(){
    var r = D && D.R.filter(function(x){ return x[1] === R.value; })[0];
    V.innerHTML = '<option value="">Tutte le province</option>' + (r ? r[2].map(function(p){
      return '<option>' + esc(p) + '</option>'; }).join('') : '');
    V.disabled = !r;
  }
  T.addEventListener('input', presto); P.addEventListener('change', cerca); V.addEventListener('change', cerca);
  R.addEventListener('change', function(){ province(); cerca(); });
  fetch('../assets/articoli.json').then(function(r){ return r.json(); })
    .then(function(d){ D = d; province(); cerca(); })
    .catch(function(){ E.innerHTML = '<p class="cr-nota">Titoli non disponibili.</p>'; });
})();
</script>
