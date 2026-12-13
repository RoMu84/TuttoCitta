# Cerca nella raccolta

Scegli una regione, una provincia e un'annata: compare il fascicolo in cui quella provincia era
cartografata, con la copertina, i dati della tabella della raccolta, i comuni cartografati e, per gli
anni novanta e per la fine degli anni duemila, gli articoli della rubrica della provincia. Le province sono quelle attuali: per una
provincia nata più tardi, come Prato, le annate precedenti rimandano al fascicolo in cui erano i suoi
comuni. Le annate in grigio non sono selezionabili, perché il fascicolo non è in raccolta o non è mai
uscito.

<div class="cerca-raccolta">
<label>Regione <select id="cr-regione"><option value="">scegli…</option><option value="abruzzo">Abruzzo</option><option value="basilicata">Basilicata</option><option value="calabria">Calabria</option><option value="campania">Campania</option><option value="emilia-romagna">Emilia - Romagna</option><option value="friuli-venezia-giulia">Friuli - Venezia Giulia</option><option value="lazio">Lazio</option><option value="liguria">Liguria</option><option value="lombardia">Lombardia</option><option value="marche">Marche</option><option value="molise">Molise</option><option value="piemonte">Piemonte</option><option value="puglia">Puglia</option><option value="sardegna">Sardegna</option><option value="sicilia">Sicilia</option><option value="toscana">Toscana</option><option value="trentino-alto-adige">Trentino - Alto Adige</option><option value="umbria">Umbria</option><option value="valle-daosta">Valle d'Aosta</option><option value="veneto">Veneto</option></select></label>
<label>Provincia <select id="cr-provincia" disabled><option value="">—</option></select></label>
<label>Annata <select id="cr-annata" disabled><option value="">—</option></select></label>
</div>
<div id="cr-esito" aria-live="polite"></div>

<script>
(function(){
  var R = document.getElementById('cr-regione'), P = document.getElementById('cr-provincia'),
      A = document.getElementById('cr-annata'), E = document.getElementById('cr-esito'), D = null;

  function slugLink(s){ return String(s).normalize('NFD').replace(/[\u0300-\u036f]/g, '')
    .toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, ''); }
  function scriviLink(coppie){
    var q = coppie.filter(function(c){ return c[1]; })
      .map(function(c){ return c[0] + '=' + encodeURIComponent(c[1]); }).join('&');
    try { history.replaceState(null, '', location.pathname + (q ? '?' + q : '')); } catch (e) {}
  }
  function avviso(testo){ return '<p class="cr-avviso">' + testo + '</p>'; }
  function pulsanteLink(cosa){
    return '<p class="cr-link"><button type="button" class="cr-copia" data-testo="Copia il link a questa '
      + cosa + '">Copia il link a questa ' + cosa + '</button></p>'; }
  document.addEventListener('click', function(e){
    var b = e.target.closest ? e.target.closest('.cr-copia') : null; if (!b) return;
    var u = location.href, fatto = function(){
      b.textContent = 'Link copiato'; setTimeout(function(){ b.textContent = b.getAttribute('data-testo'); }, 2000); };
    function vecchioModo(){
      var t = document.createElement('textarea'); t.value = u; t.setAttribute('readonly', '');
      t.style.position = 'fixed'; t.style.opacity = '0'; document.body.appendChild(t); t.select();
      try { document.execCommand('copy'); fatto(); } catch (x) {} document.body.removeChild(t);
    }
    if (navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(u).then(fatto, vecchioModo);
    else vecchioModo();
  });

  var Q = new URLSearchParams(location.search),
      DAL_LINK = {r: Q.get('regione') || '', p: Q.get('provincia') || '', a: Q.get('annata') || ''},
      DAL_CODICE = (Q.get('f') || '').toUpperCase(), SOLO = -1;
  function etichettaAnnata(v){ var a = D && D.annate.filter(function(x){ return x[0] === v; })[0];
    return a ? a[1].replace('/', '-') : ''; }
  function aggiornaLink(){ scriviLink([['regione', R.value], ['provincia', P.value ? slugLink(P.value) : ''],
    ['annata', A.value ? etichettaAnnata(A.value) : '']]); }
  function esc(s){ return String(s == null ? '' : s).replace(/[&<>"]/g, function(c){
    return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]; }); }
  function vuota(sel, testo){ sel.innerHTML = '<option value="">' + testo + '</option>'; sel.disabled = true; }
  function sceltaRegione(){
    vuota(P, '—'); vuota(A, '—'); E.innerHTML = ''; D = null;
    if (!R.value) return;
    P.innerHTML = '<option value="">caricamento…</option>';
    fetch('../assets/ricerca-raccolta/' + R.value + '.json').then(function(r){ return r.json(); })
      .then(function(d){
        D = d;
        P.innerHTML = '<option value="">scegli…</option>' + d.province.map(function(p){
          return '<option>' + esc(p) + '</option>'; }).join('');
        P.disabled = false;
        if (DAL_CODICE) dalCodice();
        if (DAL_LINK.p) dalLinkProvincia();
      }).catch(function(){ P.innerHTML = '<option value="">dati non disponibili</option>'; });
  }
  // Link col codice (?f=TC-MID-9091): regione e annata vengono dal codice, la provincia dai dati.
  function dalCodice(){
    var c = DAL_CODICE; DAL_CODICE = '';
    var i = -1; D.F.forEach(function(f, k){ if (f.cod === c) i = k; });
    if (i < 0) { E.innerHTML = avviso('Il codice ' + esc(c) + ' non corrisponde a nessun fascicolo.'); return; }
    // fra le province in cui il fascicolo e principale, quella che ne ha meno (Monza per Milano Nord)
    var f = D.F[i], prov = D.province.filter(function(p){
      var v = D.P[p] && D.P[p][f.a]; return v && v.p && v.p.indexOf(i) >= 0; })
      .sort(function(a, b){ return D.P[a][f.a].p.length - D.P[b][f.a].p.length; })[0];
    if (!prov) { E.innerHTML = avviso('Il fascicolo ' + esc(f.t) + ' non è collegato a nessuna provincia.'); return; }
    SOLO = i; DAL_LINK.p = slugLink(prov);
    DAL_LINK.a = D.annate.filter(function(x){ return x[0] === f.a; })[0][1].replace('/', '-');
  }
  // Il link aperto: regione, poi provincia, poi annata, ognuna dopo che la tendina e pronta.
  function dalLinkProvincia(){
    var p = DAL_LINK.p, a = DAL_LINK.a; DAL_LINK.p = DAL_LINK.a = '';
    var nome = D.province.filter(function(x){ return slugLink(x) === slugLink(p); })[0];
    if (!nome) { E.innerHTML = avviso('Il link porta a una provincia che qui non trovo (' + esc(p)
      + '): forse il nome è cambiato. Scegli la provincia dalla tendina.'); return; }
    P.value = nome; sceltaProvincia();
    if (!a) return;
    var b = a.replace(/^(19|20)(?=\d\d-)/, ''), voce = D.annate.filter(function(x){
      return x[1].replace('/', '-') === a || x[0].replace('/', '-') === b; })[0];
    var opz = voce && [].filter.call(A.options, function(o){ return o.textContent.indexOf(voce[1]) === 0; })[0];
    if (opz && !opz.disabled) { A.value = voce[0]; sceltaAnnata(); }
    else E.innerHTML = avviso(opz ? 'Annata ' + esc(opz.textContent) + ': scegline un\'altra dalla tendina.'
      : 'Il link porta a un\'annata che qui non trovo (' + esc(a) + '). Scegli l\'annata dalla tendina.');
  }
  R.addEventListener('change', function(){ SOLO = -1; sceltaRegione(); aggiornaLink(); });
  P.addEventListener('change', function(){ SOLO = -1; sceltaProvincia(); aggiornaLink(); });
  A.addEventListener('change', function(){ SOLO = -1; sceltaAnnata(); aggiornaLink(); });
  function sceltaProvincia(){
    vuota(A, '—'); E.innerHTML = '';
    if (!P.value || !D) return;
    var per = D.P[P.value] || {};
    A.innerHTML = '<option value="">scegli…</option>' + D.annate.map(function(a){
      var v = per[a[0]];
      if (!v || v.z) return '<option disabled>' + a[1] + (v && v.z === 'nc'
        ? ' — nessun comune cartografato' : ' — fascicolo non pubblicato') + '</option>';
      var ok = v.p.some(function(i){ return D.F[i].r; });
      var dubbia = v.p.every(function(i){ return D.F[i].prob; });
      return ok ? '<option value="' + a[0] + '">' + a[1] + '</option>'
                : '<option disabled>' + a[1] + ' — non in raccolta' + (dubbia ? ' - esistenza dubbia' : '') + '</option>';
    }).join('');
    A.disabled = false;
  }
  function voce(et, val){ return val ? '<dt>' + et + '</dt><dd>' + esc(val) + '</dd>' : ''; }
  function scheda(i, prov){
    var f = D.F[i];
    if (!f.r) return '<div class="cr-scheda cr-assente"><p><b>' + esc(f.t) + '</b>: non in raccolta.</p></div>';
    var rid = (f.dim.indexOf('140 x 212') >= 0 ? ' ridotta' : '') + (f.f97 ? ' f97' : '');
    var h = '<div class="cr-scheda"><div class="cr-testa"><div class="cr-cop">'
      + '<a href="../immagini/' + esc(f.img) + '"><img class="copertina' + rid + '" src="../immagini/'
      + esc(f.img) + '" alt="Copertina del fascicolo ' + esc(f.t) + '"></a>'
      + '<h3>' + esc(f.t) + '</h3></div><div class="cr-dati"><dl>'
      + voce('Codice', f.cod)
      + voce('Annata', D.annate.filter(function(a){ return a[0] === f.a; })[0][1])
      + voce('Anno in copertina', f.anno)
      + voce('Spessore copertina', f.cop ? f.cop.charAt(0).toUpperCase() + f.cop.slice(1) : '')
      + voce('Formato', f.dim) + voce('Layout', f.lay)
      + voce('Sfondo mappe', f.sf)
      + voce('Pagine', f.pag) + voce('Aggiornamento', f.mese ? f.mese.charAt(0).toUpperCase() + f.mese.slice(1) : '') + voce('Note', f.note ? f.note.charAt(0).toUpperCase() + f.note.slice(1) : '')
      + '</dl></div></div>';
    if (f.c.length) {
      var ni = false;
      // un gruppo per provincia, nell'ordine in cui compaiono: ognuno va a capo
      var gruppi = [], dove = {};
      f.c.forEach(function(c){
        if (!(c[3] in dove)) { dove[c[3]] = gruppi.length; gruppi.push([]); }
        gruppi[dove[c[3]]].push(c);
      });
      h += '<h4>Comuni cartografati <span>· ' + f.c.length + '</span></h4><div class="cr-riquadro cr-comuni">'
        + gruppi.map(function(g){ return '<p>' + g.map(function(c){
            var t = esc(c[0]) + (c[4] ? ' (' + esc(c[4]) + ')' : '') + (c[2] ? '<sup>*</sup>' : ''); if (c[2]) ni = true;
            return t; }).join(' <b class="perno">&bull;</b> ') + '</p>'; }).join('')
        + '</div>'
        + '<p class="cr-nota">' + (gruppi.length > 1 ? 'Una riga per provincia.' : '')
        + (f.c.some(function(c){ return c[4]; }) ? ' Fra parentesi la sigla dei comuni di altre province.' : '')
        + (ni ? ' Con l\'asterisco i comuni cartografati ma assenti dall\'elenco delle vie.' : '') + '</p>';
    } else {
      h += '<p class="cr-nota">I comuni cartografati di questo fascicolo non sono ancora stati trascritti.</p>';
    }
    if (D.slug === 'lazio' && /^Roma( |$)/.test(f.l))
      h += '<p class="cr-nota">Per Roma città c\'è anche lo <a href="roma.html">Speciale Roma</a>, con la '
        + 'cartografia annata per annata.</p>';
    // Dati editoriali: stesso riquadro dei dati generali, a tutta larghezza, sotto comuni e articoli.
    // Luogo accanto all'editore, come nell'indicazione di pubblicazione (13 dicembre 2026).
    var ed = (f.e !== undefined && D.E) ? D.E[f.e] : null;
    var fine = ed ? '<h4>Dati editoriali</h4><div class="cr-dati cr-editoriali"><dl>'
      + voce('Editore', ed[0]) + voce('Luogo', ed[1]) + voce('Direttore', ed[2])
      + voce('Stampatore', ed[3]) + voce('Scala', ed[4]) + '</dl></div>' : '';
    (f.art || []).forEach(function(r){
      h += '<h4>Articoli <b class="perno">&bull;</b> Rubrica ' + (/^Provincia di /.test(r[0]) ? 'della ' : 'di ')
        + esc(r[0]) + '</h4>'
        + '<div class="cr-riquadro"><ul class="punti">' + r[1].map(function(x){ return '<li>' + esc(x) + '</li>'; }).join('') + '</ul></div>';
    });
    return h + fine + '</div>';
  }
  function sceltaAnnata(){
    E.innerHTML = '';
    if (!A.value || !D) return;
    var v = D.P[P.value][A.value], prov = P.value, h = '';
    // Arrivati col codice (?f=) si mostra solo quel fascicolo; gli altri della stessa provincia e
    // annata restano nominati, ciascuno col suo link (Roberto, 9 dicembre 2026).
    if (SOLO >= 0 && v.p.indexOf(SOLO) >= 0 && v.p.length > 1) {
      h += scheda(SOLO, prov);
      h += '<p class="cr-anche">Nella stessa annata la provincia di ' + esc(prov) + ' era divisa anche con: '
        + v.p.filter(function(i){ return i !== SOLO; }).map(function(i){
            var f = D.F[i];
            return f.r && f.cod ? '<a href="?f=' + f.cod + '"><b>' + esc(f.t) + '</b></a>'
              : '<b>' + esc(f.t) + '</b>, non in raccolta';
          }).join('; ') + '.</p>';
    } else {
      h += v.p.length > 1 ? '<p class="cr-nota">In questa annata la provincia era divisa fra ' + v.p.length
        + ' fascicoli.</p>' : '';
      v.p.forEach(function(i){ h += scheda(i, prov); });
    }
    if (v.x.length) {
      h += '<p class="cr-anche">Comuni della provincia di ' + esc(prov) + ' compaiono anche in: '
        + v.x.map(function(i){
            var f = D.F[i], cc = f.c.filter(function(c){ return c[1] === prov; }).map(function(c){ return c[0]; });
            return '<b>' + esc(f.t) + '</b> (' + esc(cc.join(', ')) + ')' + (f.r ? '' : ', non in raccolta');
          }).join('; ') + '.</p>';
    }
    h += pulsanteLink('scheda');
    h += '<p class="cr-rimando">Tutti i fascicoli della regione: <a href="' + D.slug + '.html">' + esc(D.regione) + '</a></p>';
    E.innerHTML = h;
  }
  if (DAL_CODICE) {
    fetch('../assets/codici.json').then(function(r){ return r.json(); }).then(function(cc){
      var d = cc[DAL_CODICE];
      if (!d) { E.innerHTML = avviso('Il codice ' + esc(DAL_CODICE) + ' non corrisponde a nessun fascicolo.'); DAL_CODICE = ''; return; }
      R.value = d[0]; sceltaRegione();
    });
  } else if (DAL_LINK.r) {
    var opR = [].filter.call(R.options, function(o){ return o.value && o.value === slugLink(DAL_LINK.r); })[0];
    if (opR && !opR.disabled) { R.value = opR.value; sceltaRegione(); }
    else { DAL_LINK.p = DAL_LINK.a = ''; E.innerHTML = avviso('Il link porta a una regione che qui non trovo ('
      + esc(DAL_LINK.r) + '). Scegli la regione dalla tendina.'); }
  }
})();
</script>
