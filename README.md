<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Randomizatore Strutture Minecraft</title>
  <style>
    :root{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;--bg:#0b1220;--card:#0f1724;--accent:#7c3aed;--muted:#94a3b8}
    body{margin:0;padding:24px;background:linear-gradient(180deg,#051021 0%,#071426 60%);color:#e6eef8}
    .card{background:var(--card);padding:18px;border-radius:12px;box-shadow:0 6px 18px rgba(2,6,23,.6);max-width:920px;margin:14px auto}
    h1{margin:0 0 8px;font-size:20px}
    .grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px}
    label{display:block;font-size:13px;margin-bottom:6px;color:var(--muted)}
    select,multi-select,input[type="text"]{width:100%;padding:8px;border-radius:8px;border:1px solid rgba(255,255,255,.06);background:transparent;color:inherit}
    .btn{display:inline-block;padding:10px 14px;border-radius:10px;border:none;background:var(--accent);color:white;cursor:pointer;font-weight:600}
    .small{font-size:13px;color:var(--muted)}
    .output{margin-top:12px;padding:12px;border-radius:10px;background:rgba(255,255,255,.03)}
    .muted{color:var(--muted)}
    .controls{display:flex;gap:8px;align-items:center}
    /* hidden cheat zone (will be revealed by typing secret code) */
    #cheatPanel{display:none;margin-top:12px;padding:12px;border-radius:10px;background:linear-gradient(90deg,rgba(124,58,237,.08),rgba(14,165,233,.04));border:1px dashed rgba(124,58,237,.18)}
    .form-row{margin-bottom:10px}
    @media (max-width:880px){.grid{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <div class="card">
    <h1>Randomizatore a 3 sezioni — Strutture Minecraft</h1>
    <p class="small">Scegli (o lascia vuoto per usare l'elenco completo). Premi <strong>Randomize</strong>.</p>

    <div class="grid">
      <div>
        <label>Colori (palette)</label>
        <select id="colors" multiple size="6">
        </select>
        <div class="small muted">Suggerimento: tieni premuto Ctrl/Cmd per selezionare più voci.</div>
      </div>

      <div>
        <label>Tipo di struttura</label>
        <select id="types" multiple size="6">
        </select>
      </div>

      <div>
        <label>Stile di costruzione</label>
        <select id="styles" multiple size="6">
        </select>
      </div>
    </div>

    <div style="margin-top:12px;display:flex;gap:8px;align-items:center;flex-wrap:wrap">
      <button id="randomize" class="btn">Randomize</button>
      <button id="randomize3" class="btn" style="background:#16a34a">Randomize x3</button>
      <button id="copy" class="btn" style="background:#0ea5e9">Copia</button>
      <div class="small muted">Risultati appariranno sotto.</div>
    </div>

    <div id="result" class="output" aria-live="polite">Nessun risultato ancora.</div>

    <!-- Nascosto: pannello per barare (sbloccabile con codice segreto) -->
    <div id="cheatPanel">
      <h3 style="margin-top:0">Modalità barare (nascosto)</h3>
      <div class="form-row">
        <label>Forza Colore (lascia vuoto per nessuna)</label>
        <input id="forceColor" placeholder="es. Ciano" />
      </div>
      <div class="form-row">
        <label>Forza Tipo struttura (lascia vuoto per nessuna)</label>
        <input id="forceType" placeholder="es. Torre" />
      </div>
      <div class="form-row">
        <label>Forza Stile (lascia vuoto per nessuno)</label>
        <input id="forceStyle" placeholder="es. Medievale" />
      </div>
      <div class="form-row controls">
        <button id="applyForce" class="btn">Applica forzatura</button>
        <button id="clearForce" class="btn" style="background:#ef4444">Pulisci</button>
        <div class="small muted">Quando forzato, il randomizer userà i valori qui inseriti.</div>
      </div>
    </div>

    <div style="margin-top:12px" class="small muted">Per sbloccare la sezione nascosta: digita la parola <strong>cheat</strong> mentre sei sulla pagina.</div>
  </div>

  <script>
    // Dati iniziali
    const DATA = {
      colors: ["Ciano","Viola","Nero","Blu","Verde","Oro","Legno chiaro","Legno scuro","Rosso","Arancione","Grigio","Bianco"],
      types: ["Casa piccola","Villa","Torre","Fortezza","Tempio","Miniera","Fattoria","Mercato","Porto","Ponte","Statua","Bioma-ruin"],
      styles: ["Medievale","Moderno","Futuristico","Rustico","Orientale","Nordico","Industrial","Magico","Minimal","Barocco","Sopravvivenza","Steampunk"]
    };

    // Popola select
    function populate(id,array){
      const el=document.getElementById(id);
      el.innerHTML='';
      array.forEach(v=>{const opt=document.createElement('option');opt.value=v;opt.textContent=v;el.appendChild(opt)});
    }
    populate('colors',DATA.colors);
    populate('types',DATA.types);
    populate('styles',DATA.styles);

    // Utility: estrai valori selezionati (o usa l'intero array se niente selezionato)
    function getSelected(id,fullArray){
      const sel=[...document.getElementById(id).selectedOptions].map(o=>o.value);
      return sel.length?sel:fullArray.slice();
    }

    // Forzature (da pannello cheat)
    let forced = {color:'',type:'',style:''};

    // Random pick
    function pickOne(arr){return arr[Math.floor(Math.random()*arr.length)];}

    function buildResult(){
      const colors = getSelected('colors',DATA.colors);
      const types = getSelected('types',DATA.types);
      const styles = getSelected('styles',DATA.styles);

      const chosen = {
        color: forced.color || pickOne(colors),
        type: forced.type || pickOne(types),
        style: forced.style || pickOne(styles)
      };
      return chosen;
    }

    // Display
    function showResult(obj,container=document.getElementById('result')){
      const html = `<strong>${obj.type}</strong> — stile: <em>${obj.style}</em> — palette: <span class="muted">${obj.color}</span>`;
      container.innerHTML = html;
    }

    document.getElementById('randomize').addEventListener('click',()=>{
      showResult(buildResult());
    });

    document.getElementById('randomize3').addEventListener('click',()=>{
      const r=[];
      for(let i=0;i<3;i++) r.push(buildResult());
      const container=document.getElementById('result');
      container.innerHTML = r.map((o,idx)=>`<div><strong>#${idx+1}</strong> ${o.type} — <em>${o.style}</em> — ${o.color}</div>`).join('');
    });

    document.getElementById('copy').addEventListener('click',()=>{
      const text = document.getElementById('result').innerText;
      navigator.clipboard?.writeText(text).then(()=>{alert('Copiato negli appunti')}).catch(()=>{alert('Impossibile copiare')});
    });

    // Cheat panel interactions
    document.getElementById('applyForce').addEventListener('click',()=>{
      forced.color = document.getElementById('forceColor').value.trim();
      forced.type  = document.getElementById('forceType').value.trim();
      forced.style = document.getElementById('forceStyle').value.trim();
      alert('Forzature applicate');
    });
    document.getElementById('clearForce').addEventListener('click',()=>{
      forced = {color:'',type:'',style:''};
      document.getElementById('forceColor').value='';
      document.getElementById('forceType').value='';
      document.getElementById('forceStyle').value='';
      alert('Forzature rimosse');
    });

    // Secret unlock: ascolta sequenza di tasti per la parola 'cheat'
    (function(){
      const secret = 'cheat';
      let buf = '';
      window.addEventListener('keydown', (e)=>{
        if(e.key && e.key.length===1){ buf += e.key.toLowerCase(); if(buf.length>secret.length) buf=buf.slice(-secret.length); }
        if(buf===secret){ document.getElementById('cheatPanel').style.display='block'; buf=''; flash(); }
      });
      // piccolo effetto visivo quando sbloccato
      function flash(){
        const el=document.getElementById('cheatPanel');
        el.style.transition='box-shadow .25s';
        el.style.boxShadow='0 8px 30px rgba(124,58,237,.25)';
        setTimeout(()=>el.style.boxShadow='none',700);
      }
    })();

    // Accessibilità: invio con Enter sulle input del cheat
    ['forceColor','forceType','forceStyle'].forEach(id=>{
      document.getElementById(id).addEventListener('keydown', (e)=>{
        if(e.key==='Enter') document.getElementById('applyForce').click();
      });
    });

    // Small helper: allow clicking a result to lock its values into cheat inputs (per barare rapido)
    document.getElementById('result').addEventListener('click',()=>{
      const txt = document.getElementById('result').innerText;
      // tenta parsare: "Tipo — stile: Stile — palette: Colore"
      const parts = txt.split('—').map(s=>s.trim());
      if(parts.length>=3){
        const type = parts[0];
        const style = parts[1].replace(/^stile:\s*/i,'');
        const color = parts[2];
        document.getElementById('forceType').value=type;
        document.getElementById('forceStyle').value=style;
        document.getElementById('forceColor').value=color;
        alert('Valori copiati nel pannello barare (se sbloccato)');
      }
    });

  </script>
</body>
</html>
