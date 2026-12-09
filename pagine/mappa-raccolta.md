# La mappa della raccolta

Questa è la [mappa dei fascicoli](mappa.md) del censimento, aperta sulla vista della raccolta: annata per
annata, i fascicoli in raccolta, quelli pubblicati ma ancora mancanti e quelli solo probabili. Con il menu
«Colora per» si passa alle altre viste, compresa la sintesi della raccolta per provincia.

La mappa mostra, annata per annata, come il territorio italiano era diviso fra i fascicoli TuttoCittà.
Sulla carta d'Italia ogni zona colorata è un fascicolo: passandoci sopra se ne legge il nome, e con un
clic, o scegliendo la regione dal menu, la carta si ingrandisce sulla regione, con i nomi dei fascicoli,
il loro elenco e i cambiamenti rispetto all'annata precedente.

Il menu «Colora per» cambia l'informazione mostrata: come erano organizzati i fascicoli, il colore della
copertina, lo stato del censimento e della raccolta annata per annata, oppure la sintesi della raccolta
per provincia su tutto il periodo.

Le province sono quelle del 2011 (per la Sardegna, le quattro province storiche usate dal censimento).
Dove una provincia era divisa fra più fascicoli, come quelli «e dintorni» e «Provincia di…» o le due metà
Nord e Sud, la linea tratteggiata indica che la divisione c'era, ma non il suo tracciato reale.

<div class="mf-comandi">
<button type="button" id="mf-prima" class="mf-tempo" aria-label="Annata precedente">◀</button>
<div class="mf-annata mf-tempo"><span>Annata</span> <b id="mf-anno">…</b></div>
<button type="button" id="mf-dopo" class="mf-tempo" aria-label="Annata successiva">▶</button>
<input type="range" id="mf-cursore" class="mf-tempo" min="0" max="33" value="0" aria-label="Annata">
<label class="mf-scelta">Colora per <select id="mf-vista" data-vista="rac">
<option value="org">fascicolo</option><option value="col">colore della copertina</option>
<option value="rac">censimento e raccolta</option><option value="sin">raccolta, sintesi per provincia</option>
</select></label>
<label class="mf-scelta">Regione <select id="mf-regione"><option value="">Italia intera</option><option value="abruzzo">Abruzzo</option><option value="basilicata">Basilicata</option><option value="calabria">Calabria</option><option value="campania">Campania</option><option value="emilia-romagna">Emilia - Romagna</option><option value="friuli-venezia-giulia">Friuli - Venezia Giulia</option><option value="lazio">Lazio</option><option value="liguria">Liguria</option><option value="lombardia">Lombardia</option><option value="marche">Marche</option><option value="molise">Molise</option><option value="piemonte">Piemonte</option><option value="puglia">Puglia</option><option value="sardegna">Sardegna</option><option value="sicilia">Sicilia</option><option value="toscana">Toscana</option><option value="trentino-alto-adige">Trentino - Alto Adige</option><option value="umbria">Umbria</option><option value="valle-daosta">Valle d'Aosta</option><option value="veneto">Veneto</option></select></label>
<label class="mf-scelta"><input type="checkbox" id="mf-distretti"> distretti telefonici</label>
</div>
<div class="mf-corpo">
<div class="mf-carta"><button type="button" id="mf-italia" hidden>◀ Italia intera</button>
<svg id="mf-svg" class="mappa-f" role="img" aria-label="Mappa dei fascicoli"></svg>
<div class="mf-suggerimento" id="mf-sugg" hidden></div></div>
<div class="mf-lato"><h3 id="mf-tit1"></h3><ul id="mf-elenco"></ul><h3 id="mf-tit2"></h3><ul id="mf-cambi"></ul></div>
</div>
<p class="mf-legenda mf-leg-org"><span><i class="st z0"></i><i class="st z1"></i><i class="st z2"></i> un colore per fascicolo, diverso dai fascicoli vicini</span>
<span><i class="st forse"></i>uscita probabile (colore sbiadito)</span></p>
<p class="mf-legenda mf-leg-col" hidden><span>i colori delle copertine, come nelle tabelle del censimento</span>
<span><i class="st st-p"></i>colore non noto (uscita probabile)</span></p>
<p class="mf-legenda mf-leg-rac" hidden><span><i class="st st-r"></i>in raccolta</span>
<span><i class="st st-m"></i>pubblicato, non in raccolta</span><span><i class="st st-p"></i>probabile, non confermato</span></p>
<p class="mf-legenda mf-leg-sin" hidden><span>Fascicoli accertati in raccolta, su tutte le annate:</span>
<span><i class="st s0"></i>meno del 20%</span><span><i class="st s1"></i>20–39%</span><span><i class="st s2"></i>40–59%</span>
<span><i class="st s3"></i>60–79%</span><span><i class="st s4"></i>80% e oltre</span></p>
<p class="mf-legenda"><span class="mf-leg-linee"><i class="lg-f"></i>confine fra fascicoli</span>
<span class="mf-leg-linee"><i class="lg-p"></i>confine di provincia nello stesso fascicolo</span>
<span class="mf-leg-linee"><i class="lg-g"></i>divisione generica dentro una provincia</span>
<span><i class="st st-v"></i>nessun fascicolo</span><span><i class="lg-d"></i>distretto telefonico</span></p>

<p class="cr-nota">Confini delle province: Fonte: ISTAT, confini delle unità amministrative a fini statistici
(2011; Sardegna 2001), versione generalizzata. Distretti telefonici ricavati dai prefissi dei comuni (Wikidata).</p>

<script>
(function(){
  var NS = 'http://www.w3.org/2000/svg', D = null, j = 0, reg = -1, dist = null;
  var vista = document.getElementById('mf-vista').getAttribute('data-vista') || 'org';
  var svg = document.getElementById('mf-svg'), C = document.getElementById('mf-cursore'),
      anno = document.getElementById('mf-anno'), el = document.getElementById('mf-elenco'),
      ca = document.getElementById('mf-cambi'), sug = document.getElementById('mf-sugg'),
      carta = document.querySelector('.mf-carta'), selV = document.getElementById('mf-vista'),
      selR = document.getElementById('mf-regione'), tit1 = document.getElementById('mf-tit1'),
      tit2 = document.getElementById('mf-tit2'), bIt = document.getElementById('mf-italia');
  function esc(s){ return String(s).replace(/[&<>"]/g, function(c){ return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]; }); }
  function lungo(a){ var n = parseInt(a.slice(0,2),10); return (n >= 80 ? 1900 + n : 2000 + n) + '/' + a.slice(3); }
  function nuovo(t, at, padre){ var e = document.createElementNS(NS, t); for (var k in at) e.setAttribute(k, at[k]); padre.appendChild(e); return e; }
  // un fascicolo: [regione, riga, nome, province, stato, ambito, colore, tipo, spessore, raccolta, tinta, pezzi, etichetta]
  function F(f){ return {reg: f[0], riga: f[1], n: D.nomi[f[2]], p: f[3], prob: f[4] === 1, amb: f[5],
    col: D.colori[f[6]], tipo: D.tipi[f[7]], sp: ['', 'spessa', 'sottile'][f[8]], r: f[9] === 1, z: f[10], pz: f[11], lab: f[12], cod: f[13]}; }
  function prov(f){ return f.p.join(', ') + (f.amb === 1 ? ' (città e dintorni)' : f.amb === 2 ? ' (resto della provincia)' : ''); }
  function stato(f){ return f.prob ? 'st-p' : f.r ? 'st-r' : 'st-m'; }
  function scuro(h){ if (!h) return false; var r = parseInt(h.slice(1,3),16), g = parseInt(h.slice(3,5),16), b = parseInt(h.slice(5,7),16); return 0.299*r + 0.587*g + 0.114*b < 140; }
  var gP, gB, gBc, gC, gE, gD, gS, PZ = [], BO = [], BC = [];
  function costruisci(){
    svg.setAttribute('viewBox', '0 0 ' + D.W + ' ' + D.H);
    // Un bordino chiaro sotto le linee, solo nella vista del colore di copertina e solo dove i fascicoli
    // da tutte e due le parti sono scuri, come il blu degli inizi anni novanta: li le linee scure
    // sparivano. Messo dappertutto impastava le viste a piu colori (Roberto, 7 dicembre 2026).
    gP = nuovo('g', {}, svg); gS = nuovo('g', {'class': 'sintesi'}, svg);
    var gL = nuovo('g', {}, svg); gBc = nuovo('g', {}, gL);
    gB = nuovo('g', {}, gL);
    D.pezzi.forEach(function(p, i){ PZ.push(nuovo('path', {d: p[3], 'data-i': i, 'class': 'pz'}, gP)); });
    D.sintesi.forEach(function(s){ nuovo('path', {d: D.pezzi[s[2]][3], 'data-s': D.sintesi.indexOf(s), 'class': 'pz s'}, gS); });
    D.bordi.forEach(function(b){ BO.push(nuovo('path', {d: b[2], 'class': 'bd'}, gB)); BC.push(nuovo('path', {d: b[2], 'class': 'bd'}, gBc)); });
    nuovo('path', {d: D.confini_reg, 'class': 'l-regione'}, gL);
    nuovo('path', {d: D.contorno, 'class': 'l-costa'}, gL);
    gD = nuovo('g', {'class': 'distretti'}, svg); gD.style.display = 'none';
    gC = nuovo('g', {}, svg); gE = nuovo('g', {}, svg);
  }
  function vb(){ return reg < 0 ? [0, 0, D.W, D.H] : D.regioni[reg].b; }
  function corpo(){ return svg.getBoundingClientRect().width || 760; }
  function mostra(){
    var A = D.annate[j], ff = A.f.map(F), sin = vista === 'sin', per = {}, vuote = {};
    anno.textContent = lungo(A.a); C.value = j;
    document.querySelector('.mf-comandi').classList.toggle('fermo', sin);
    ['mf-prima', 'mf-dopo', 'mf-cursore'].forEach(function(k){ document.getElementById(k).disabled = sin; });
    var v = vb(); svg.setAttribute('viewBox', v.join(' '));
    svg.classList.toggle('regione', reg >= 0); bIt.hidden = reg < 0;
    ff.forEach(function(f){ f.pz.forEach(function(i){ per[i] = f; }); });
    A.v.forEach(function(i){ vuote[i] = 1; });
    gP.style.display = sin ? 'none' : ''; gS.style.display = sin ? '' : 'none';
    PZ.forEach(function(p, i){
      var f = per[i], att = f || vuote[i];
      p.style.display = att ? '' : 'none'; p.style.fill = ''; p.setAttribute('class', 'pz');
      if (!att) return;
      var fuori = reg >= 0 && D.pezzi[i][0] !== reg;
      if (!f) p.classList.add('vuota');
      else if (vista === 'org') { p.classList.add('z' + f.z); if (f.prob) p.classList.add('forse'); }
      else if (vista === 'col') { if (f.col) p.style.fill = f.col; else p.classList.add('st-p'); }
      else p.classList.add(stato(f));
      if (fuori) p.classList.add('fuori');
    });
    if (sin) gS.querySelectorAll('path').forEach(function(p){
      var s = D.sintesi[+p.getAttribute('data-s')], pc = s[3] ? Math.round(100 * s[4] / s[3]) : 0;
      p.setAttribute('class', 'pz s s' + Math.min(Math.floor(pc / 20), 4) + (reg >= 0 && s[0] !== reg ? ' fuori' : ''));
    });
    D.bordi.forEach(function(b, k){
      var e = BO[k], a = b[0], c = b[1], pa = D.pezzi[a], pc = D.pezzi[c], cl = '';
      if (sin) cl = (pa[2] === 'i' && pc[2] === 'i') ? 'l-prov-s' : '';
      else if ((per[a] || vuote[a]) && (per[c] || vuote[c])) {
        if (pa[0] === pc[0] && pa[1] === pc[1]) cl = 'l-gen';
        else if (per[a] && per[a] === per[c]) cl = 'l-prov';
        else cl = 'l-fasc';
      }
      if (cl && reg >= 0 && pa[0] !== reg && pc[0] !== reg) cl = (cl === 'l-fasc' || cl === 'l-prov-s') ? 'l-fuori' : '';
      e.setAttribute('class', 'bd ' + cl); e.style.display = cl ? '' : 'none';
      var cas = vista === 'col' && cl && cl !== 'l-prov' && cl !== 'l-fuori' && per[a] && per[c] && scuro(per[a].col) && scuro(per[c].col);
      BC[k].setAttribute('class', 'bd cas ' + (pa[0] !== pc[0] ? 'l-regione' : cl)); BC[k].style.display = cas ? '' : 'none';
    });
    // capoluoghi delle province divise ed etichette, solo sulla regione
    gC.innerHTML = ''; gE.innerHTML = '';
    var fs = 12.5 * v[2] / corpo(), r0 = 2.6 * v[2] / corpo();
    if (reg >= 0 && !sin) {
      D.citta.forEach(function(c){
        if (c[0] !== reg) return;
        var div = ff.some(function(f){ return f.reg === reg && f.amb === 1 && f.p.indexOf(c[1]) >= 0; });
        if (div) nuovo('circle', {cx: c[2], cy: c[3], r: r0, 'class': 'capo'}, gC);
      });
      ff.forEach(function(f){
        if (f.reg !== reg) return;
        var nn = f.n.replace(/ - /g, ' –\n');
        if (nn.length > 14 && nn.indexOf(' –') < 0) nn = nn.replace(' e ', '\ne ');
        var righe = [];
        nn.split('\n').forEach(function(w){ if (w.length > 16 && w.indexOf(' di ') > 0) righe = righe.concat(w.replace(' di ', ' di\n').split('\n')); else righe.push(w); });
        var t = nuovo('text', {x: f.lab[0], y: f.lab[1] - fs * 0.5 * (righe.length - 1), 'class': 'etich', 'text-anchor': 'middle', 'font-size': fs.toFixed(2)}, gE);
        if (vista === 'col' ? scuro(f.col) : vista === 'rac' && stato(f) === 'st-r') t.classList.add('su-scuro');
        righe.forEach(function(w, k){ var s = nuovo('tspan', {x: f.lab[0], dy: k ? (fs * 1.05).toFixed(2) : 0}, t); s.textContent = w; });
      });
    }
    if (sin && reg >= 0) D.sintesi.forEach(function(s){
      if (s[0] !== reg) return;
      var pc = s[3] ? Math.round(100 * s[4] / s[3]) : 0;
      var t = nuovo('text', {x: s[5][0], y: s[5][1] - fs * 0.5, 'class': 'etich' + (pc >= 60 ? ' su-scuro' : ''), 'text-anchor': 'middle', 'font-size': fs.toFixed(2)}, gE);
      var a = nuovo('tspan', {x: s[5][0], dy: 0}, t); a.textContent = s[1];
      var b = nuovo('tspan', {x: s[5][0], dy: (fs * 1.05).toFixed(2), 'class': 'pc'}, t); b.textContent = pc + '%';
    });
    legenda(); lato(ff);
  }
  function legenda(){
    ['org', 'col', 'rac', 'sin'].forEach(function(k){ document.querySelector('.mf-leg-' + k).hidden = vista !== k; });
    document.querySelectorAll('.mf-leg-linee').forEach(function(e){ e.hidden = vista === 'sin'; });
  }
  function chip(f){
    return vista === 'org' ? '<span class="chip z' + f.z + '"></span>'
      : vista === 'col' ? (f.col ? '<span class="chip" style="background:' + f.col + '"></span>' : '<span class="chip st-p"></span>')
      : '<span class="chip ' + stato(f) + '"></span>';
  }
  function cambi(prima, ora){
    var p = {}, q = {}, c = [], detti = {};
    prima.forEach(function(f){ p[f.riga] = f; }); ora.forEach(function(f){ q[f.riga] = f; });
    var spariti = prima.filter(function(f){ return !q[f.riga]; }), nuovi = ora.filter(function(f){ return !p[f.riga]; });
    function tocca(a, b){ return a.p.some(function(x){ return b.p.indexOf(x) >= 0; }); }
    function b(f){ return '<b>' + esc(f.n) + '</b>'; }
    spariti.forEach(function(v){
      var e = nuovi.filter(function(f){ return tocca(v, f); });
      if (e.length > 1) { c.push(b(v) + ' si divide in ' + e.map(b).join(' e ') + '.'); e.forEach(function(f){ detti[f.riga] = 1; }); detti['x' + v.riga] = 1; }
    });
    nuovi.forEach(function(f){
      if (detti[f.riga]) return;
      var da = spariti.filter(function(v){ return !detti['x' + v.riga] && tocca(v, f); });
      if (da.length > 1) { c.push(da.map(b).join(' e ') + ' si uniscono in ' + b(f) + '.'); da.forEach(function(v){ detti['x' + v.riga] = 1; }); }
      else c.push('Nuovo fascicolo: ' + b(f) + ' (' + esc(f.p.join(', ')) + ').');
    });
    ora.forEach(function(f){ var v = p[f.riga]; if (!v) return;
      if (v.n !== f.n) c.push(b(v) + ' diventa ' + b(f) + '.');
      if (v.p.join() !== f.p.join()) c.push(b(f) + ' ora copre: ' + esc(f.p.join(', ')) + '.');
      if (v.prob !== f.prob && f.prob) c.push(b(f) + ': uscita probabile, non confermata.');
    });
    spariti.forEach(function(v){ if (!detti['x' + v.riga]) c.push('Non esce più ' + b(v) + '.'); });
    return c;
  }
  function lato(ff){
    var sin = vista === 'sin'; tit2.hidden = sin; ca.hidden = sin;
    if (sin) {
      var righe;
      if (reg < 0) {
        tit1.textContent = 'Regioni, dalla più completa';
        righe = D.regioni.map(function(R, i){ return [R.n, D.sintesi_reg[i][1], D.sintesi_reg[i][0], i]; });
      } else {
        tit1.textContent = 'Province, dalla più completa';
        righe = D.sintesi.filter(function(s){ return s[0] === reg; }).map(function(s){ return [s[1], s[4], s[3], -1]; });
      }
      righe.sort(function(x, y){ return y[1] / (y[2] || 1) - x[1] / (x[2] || 1); });
      el.innerHTML = righe.map(function(x){ var pc = x[2] ? Math.round(100 * x[1] / x[2]) : 0;
        return '<li' + (x[3] >= 0 ? ' class="vai" data-r="' + x[3] + '"' : '') + '><span class="chip st s' + Math.min(Math.floor(pc / 20), 4) + '"></span>' + esc(x[0]) + ' <b>' + pc + '%</b>' +
          '<small>' + x[1] + ' su ' + x[2] + ' fascicoli accertati</small><span class="mf-barra"><b style="width:' + pc + '%"></b></span></li>'; }).join('');
      return;
    }
    var prima = j > 0 ? D.annate[j - 1].f.map(F) : null, A = D.annate[j];
    if (reg < 0) {
      tit1.textContent = 'Fascicoli dell\'annata per regione';
      var tot = ff.length, rac = ff.filter(function(f){ return f.r; }).length, pr = ff.filter(function(f){ return f.prob; }).length;
      el.innerHTML = '<li class="tot">' + tot + ' fascicoli' + (pr ? ', di cui ' + pr + ' probabili' : '') + '; in raccolta ' + rac + '</li>' +
        D.regioni.map(function(R, i){
          var q = ff.filter(function(f){ return f.reg === i; }), r = q.filter(function(f){ return f.r; }).length;
          return '<li class="vai" data-r="' + i + '">' + esc(R.n) + ' <b>' + q.length + '</b><small>' +
            (q.length ? (q.length === 1 ? '1 fascicolo' : q.length + ' fascicoli') + ', in raccolta ' + r : 'nessun fascicolo') + '</small></li>';
        }).join('');
      tit2.textContent = 'Rispetto all\'annata prima';
      if (!prima) { ca.innerHTML = '<li>Prima annata del censimento.</li>'; return; }
      var conti = D.regioni.map(function(R, i){ return [i, cambi(prima.filter(function(f){ return f.reg === i; }), ff.filter(function(f){ return f.reg === i; })).length]; })
        .filter(function(x){ return x[1]; });
      ca.innerHTML = conti.length ? conti.map(function(x){ return '<li class="vai" data-r="' + x[0] + '">' + esc(D.regioni[x[0]].n) +
        '<small>' + (x[1] === 1 ? '1 cambiamento' : x[1] + ' cambiamenti') + '</small></li>'; }).join('') : '<li>Nessun cambiamento.</li>';
      return;
    }
    tit1.textContent = 'Fascicoli dell\'annata';
    var mie = ff.filter(function(f){ return f.reg === reg; });
    el.innerHTML = (mie.length ? mie.map(function(f){
      var st = f.prob ? ' <span class="stato">probabile</span>' : f.r ? ' <span class="stato r">in raccolta</span>' : ' <span class="stato">non in raccolta</span>';
      var cod = !f.cod ? '' : ' <span class="mf-cod">' + (f.r
        ? '<a href="cerca-raccolta.html?f=' + f.cod + '" title="La scheda del fascicolo nella raccolta">' + f.cod + '</a>' : f.cod) + '</span>';
      return '<li>' + chip(f) + esc(f.n) + cod + (vista === 'org' && f.prob ? ' <em>(probabile)</em>' : '') + (vista === 'rac' ? st : '') +
        '<small>' + esc(prov(f)) + parziali(f) + '</small>' + (vista === 'col' && f.tipo ? '<small>' + esc(f.tipo) + (f.sp ? ', copertina ' + f.sp : '') + '</small>' : '') + '</li>';
    }).join('') : '<li>Nessun fascicolo.</li>') +
      A.sp.filter(function(s){ return s[0] === reg; }).map(function(s){ return '<li><span class="chip st-v"></span>' + esc(D.nomi[s[1]]) + '<small>edizione speciale, non indicata sulla mappa</small></li>'; }).join('');
    tit2.textContent = 'Rispetto all\'annata prima';
    var c = prima ? cambi(prima.filter(function(f){ return f.reg === reg; }), mie) : ['Prima annata del censimento.'];
    ca.innerHTML = (c.length ? c : ['Nessun cambiamento.']).map(function(x){ return '<li>' + x + '</li>'; }).join('');
  }
  function parziali(f){
    var q = (D.annate[j].pz || []).filter(function(x){ return D.nomi[x[1]] === f.n && D.pezzi[x[0]][0] === f.reg; });
    return q.length ? ' e alcuni comuni di ' + q.map(function(x){ return esc(D.pezzi[x[0]][1]); }).join(', ') : '';
  }
  function aRegione(i){ reg = i; selR.value = i >= 0 ? D.regioni[i].s : ''; sug.hidden = true; mostra(); }
  function suggerisci(e){
    var t = e.target, h = '';
    if (t.hasAttribute && t.hasAttribute('data-i')) {
      var i = +t.getAttribute('data-i'), ff = D.annate[j].f.map(F), f = ff.filter(function(x){ return x.pz.indexOf(i) >= 0; })[0];
      if (f) h = '<b>' + esc(f.n) + '</b>' + (f.cod ? ' <span class="mf-cod">' + f.cod + '</span>' : '') +
        '<br>' + esc(D.regioni[f.reg].n) + ' · ' + lungo(D.annate[j].a) + '<br>' + esc(prov(f)) +
        (f.tipo ? '<br>' + esc(f.tipo) + (f.sp ? ', copertina ' + f.sp : '') : '') +
        (f.prob ? '<br><em>uscita probabile, non confermata</em>' : '<br>' + (f.r ? 'in raccolta' : 'non in raccolta'));
      else {
        h = '<b>' + esc(D.pezzi[i][1]) + '</b>: nessun fascicolo proprio';
        (D.annate[j].pz || []).forEach(function(x){ if (x[0] === i) h += '<br>alcuni comuni compresi nel fascicolo ' + esc(D.nomi[x[1]]); });
      }
    } else if (t.hasAttribute && t.hasAttribute('data-s')) {
      var s = D.sintesi[+t.getAttribute('data-s')], pc = s[3] ? Math.round(100 * s[4] / s[3]) : 0;
      h = '<b>' + esc(s[1]) + '</b><br>' + s[4] + ' su ' + s[3] + ' fascicoli accertati in raccolta (' + pc + '%)';
    }
    if (!h) { sug.hidden = true; return; }
    var r = carta.getBoundingClientRect();
    sug.innerHTML = h; sug.hidden = false;
    sug.style.left = Math.max(0, Math.min(e.clientX - r.left + 14, r.width - 270)) + 'px'; sug.style.top = (e.clientY - r.top + 14) + 'px';
  }
  function avvia(){
    costruisci();
    var q = new URLSearchParams(location.search);
    if (['org', 'col', 'rac', 'sin'].indexOf(q.get('vista')) >= 0) vista = q.get('vista');
    selV.value = vista;
    if (q.get('regione')) D.regioni.forEach(function(R, i){ if (R.s === q.get('regione')) reg = i; });
    if (reg >= 0) selR.value = D.regioni[reg].s;
    C.addEventListener('input', function(){ j = +C.value; mostra(); });
    document.getElementById('mf-prima').addEventListener('click', function(){ if (j > 0) { j--; mostra(); } });
    document.getElementById('mf-dopo').addEventListener('click', function(){ if (j < D.annate.length - 1) { j++; mostra(); } });
    selV.addEventListener('change', function(){ vista = selV.value; mostra(); });
    selR.addEventListener('change', function(){ var i = -1; D.regioni.forEach(function(R, k){ if (R.s === selR.value) i = k; }); aRegione(i); });
    bIt.addEventListener('click', function(){ aRegione(-1); });
    svg.addEventListener('click', function(e){
      var t = e.target, i = -1;
      if (t.hasAttribute('data-i')) i = D.pezzi[+t.getAttribute('data-i')][0];
      else if (t.hasAttribute('data-s')) i = D.sintesi[+t.getAttribute('data-s')][0];
      if (i >= 0 && i !== reg) aRegione(i);
    });
    document.querySelector('.mf-lato').addEventListener('click', function(e){
      var li = e.target.closest('li.vai'); if (li) aRegione(+li.getAttribute('data-r'));
    });
    document.getElementById('mf-distretti').addEventListener('change', function(e){
      if (!e.target.checked) { gD.style.display = 'none'; return; }
      gD.style.display = '';
      if (!dist) fetch('../assets/mappa-distretti.json').then(function(r){ return r.json(); }).then(function(x){
        dist = x; nuovo('path', {d: x.d, 'class': 'l-dist'}, gD); });
    });
    carta.addEventListener('mousemove', suggerisci);
    carta.addEventListener('mouseleave', function(){ sug.hidden = true; });
    window.addEventListener('resize', function(){ if (reg >= 0) mostra(); });
    mostra();
  }
  fetch('../assets/mappa.json').then(function(r){ return r.json(); }).then(function(d){ D = d; avvia(); })
    .catch(function(){ document.querySelector('.mf-carta').innerHTML = '<p class="cr-nota">Mappa non disponibile.</p>'; });
})();
</script>
