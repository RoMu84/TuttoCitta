# Cerca le copertine per provincia

Scegli una regione e una provincia: compaiono allineate tutte le copertine della provincia selezionata.
Le province sono quelle attuali: per una provincia nata più tardi, come Prato, le annate precedenti
rimandano al fascicolo in cui erano i suoi comuni.

<div class="cerca-raccolta">
<label>Regione <select id="cp-regione"><option value="">scegli…</option><option value="abruzzo">Abruzzo</option><option value="basilicata">Basilicata</option><option value="calabria">Calabria</option><option value="campania">Campania</option><option value="emilia-romagna">Emilia - Romagna</option><option value="friuli-venezia-giulia">Friuli - Venezia Giulia</option><option value="lazio">Lazio</option><option value="liguria">Liguria</option><option value="lombardia">Lombardia</option><option value="marche">Marche</option><option value="molise">Molise</option><option value="piemonte">Piemonte</option><option value="puglia">Puglia</option><option value="sardegna">Sardegna</option><option value="sicilia">Sicilia</option><option value="toscana">Toscana</option><option value="trentino-alto-adige">Trentino - Alto Adige</option><option value="umbria">Umbria</option><option value="valle-daosta">Valle d'Aosta</option><option value="veneto">Veneto</option></select></label>
<label>Provincia <select id="cp-provincia" disabled><option value="">—</option></select></label>
</div>
<div id="cp-esito" aria-live="polite"></div>

<script>
(function(){
  var R = document.getElementById('cp-regione'), P = document.getElementById('cp-provincia'),
      E = document.getElementById('cp-esito'), D = null;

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

  var Q = new URLSearchParams(location.search), DAL_LINK = {r: Q.get('regione') || '', p: Q.get('provincia') || ''};
  function aggiornaLink(){ scriviLink([['regione', R.value], ['provincia', P.value ? slugLink(P.value) : '']]); }
  function esc(s){ return String(s == null ? '' : s).replace(/[&<>"]/g, function(c){
    return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]; }); }
  R.addEventListener('change', function(){ sceltaRegione(); aggiornaLink(); });
  P.addEventListener('change', function(){ sceltaProvincia(); aggiornaLink(); });
  function sceltaRegione(){
    P.innerHTML = '<option value="">—</option>'; P.disabled = true; E.innerHTML = ''; D = null;
    if (!R.value) return;
    P.innerHTML = '<option value="">caricamento…</option>';
    fetch('../assets/province-raccolta/' + R.value + '.json').then(function(r){ return r.json(); })
      .then(function(d){
        D = d;
        P.innerHTML = '<option value="">scegli…</option>' + d.province.map(function(p){
          return '<option>' + esc(p) + '</option>'; }).join('');
        P.disabled = false;
        if (DAL_LINK.p) {
          var p = DAL_LINK.p; DAL_LINK.p = '';
          var nome = d.province.filter(function(x){ return slugLink(x) === slugLink(p); })[0];
          if (nome) { P.value = nome; sceltaProvincia(); }
          else E.innerHTML = avviso('Il link porta a una provincia che qui non trovo (' + esc(p)
            + '): forse il nome è cambiato. Scegli la provincia dalla tendina.');
        }
      }).catch(function(){ P.innerHTML = '<option value="">dati non disponibili</option>'; });
  }
  function sceltaProvincia(){
    E.innerHTML = '';
    if (!P.value || !D) return;
    var lista = D.P[P.value] || [];
    if (!lista.length) { E.innerHTML = '<p class="cr-nota">Nessun fascicolo per questa provincia.</p>'; return; }
    // Dove ci sono anche i fascicoli «Provincia di», due filoni: prima tutti quelli del capoluogo,
    // poi, staccati da un filetto dorato, quelli della provincia (Roberto, 13 novembre 2026).
    // Dal 14 novembre anche «Provincia di Milano Nord» e «Sud» fanno filone a se, staccati fra loro e
    // dai «Provincia di Milano» fino al 1998: capoluogo, provincia, Nord, Sud, in quest'ordine.
    var chiavi = ['', 'p', 'pNord', 'pSud'], gruppi = {};
    lista.forEach(function(i){ var f = D.F[i], k = f.pv ? 'p' + (f.sub || '') : '';
      (gruppi[k] = gruppi[k] || []).push(i); });
    var filoni = chiavi.filter(function(k){ return gruppi[k]; }).map(function(k){ return gruppi[k]; });
    E.innerHTML = filoni.map(function(l){ return '<div class="cp-copertine">' + l.map(function(i){
      var f = D.F[i], cl = f.rid ? ' class="ridotta"' : '', img, alt;
      if (f.s === 'r' || f.s === 'i') {
        alt = 'Copertina del fascicolo ' + f.t;
        img = '<a href="../immagini/' + esc(f.img) + '"><img' + cl + ' src="../immagini/' + esc(f.img)
          + '" alt="' + esc(alt) + '" loading="lazy"></a>';
      } else {
        alt = (f.s === 'p' ? 'Segnaposto per il fascicolo ' + f.t + ', di pubblicazione probabile'
                           : 'Copertina non reperita del fascicolo ' + f.t);
        img = '<img' + cl + ' src="../immagini/' + esc(f.img) + '" alt="' + esc(alt) + '" loading="lazy">';
      }
      return '<figure class="' + (f.s === 'r' || f.s === 'i' ? '' : 'cp-manca') + (f.rid ? ' cp-ridotta' : '')
        + (f.f97 ? ' cp-97' : '')
        + '">' + img + '<figcaption>' + esc(f.t) + '</figcaption></figure>';
    }).join('') + '</div>'; }).join('<hr class="cp-separa">')
      + pulsanteLink('provincia')
      + '<p class="cr-rimando">Tutti i fascicoli della regione: <a href="' + D.slug + '.html">'
      + esc(D.regione) + '</a></p>';
  }
  if (DAL_LINK.r) {
    var opR = [].filter.call(R.options, function(o){ return o.value && o.value === slugLink(DAL_LINK.r); })[0];
    if (opR) { R.value = opR.value; sceltaRegione(); }
    else { DAL_LINK.p = ''; E.innerHTML = avviso('Il link porta a una regione che qui non trovo ('
      + esc(DAL_LINK.r) + '). Scegli la regione dalla tendina.'); }
  }
})();
</script>
