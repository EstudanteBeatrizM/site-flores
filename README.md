<!doctype html>

<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Flores — Site Acessível</title>
  <meta name="description" content="Catálogo acessível de flores com busca, filtros, favoritos e alto contraste." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg: #ffffff;
      --text: #1c1c1c;
      --muted: #5c5c5c;
      --card: #f7f7f8;
      --accent: #3b82f6; /* azul */
      --accent-2:#16a34a; /* verde */
      --outline: #0ea5e9;
      --shadow: 0 10px 30px rgba(0,0,0,.07);
      --radius: 16px;
      --gap: 1rem;
      --focus: 3px solid var(--outline);
      --font-size: 16px;
    }
    [data-theme="escuro"]{
      --bg:#0b0c0f;
      --text:#e8e8ea;
      --muted:#a1a1aa;
      --card:#14161b;
      --shadow: 0 10px 30px rgba(0,0,0,.35);
    }
    @media (prefers-color-scheme: dark){
      :root{color-scheme: dark;}
      body:not([data-user-theme]){background: var(--bg); color: var(--text);}  
    }
    html{scroll-behavior:smooth}
    body{
      margin:0; font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif; 
      background: var(--bg); color: var(--text); font-size: var(--font-size);
      line-height:1.5;
    }
    .container{ max-width: 1100px; margin-inline:auto; padding: 1.25rem; }
    a{ color: var(--accent); }
    a:focus-visible, button:focus-visible, input:focus-visible, select:focus-visible{
      outline: var(--focus); outline-offset: 2px; border-radius: 8px;
    }
    /* Skip link */
    .skip{
      position:absolute; left:-9999px; top:0; background: var(--accent);
      color:white; padding:.5rem .75rem; border-radius: 0 0 8px 8px; z-index:9999
    }
    .skip:focus{ left:0; }header{
  position: sticky; top:0; backdrop-filter: blur(8px);
  background: color-mix(in oklab, var(--bg) 85%, transparent);
  border-bottom: 1px solid color-mix(in oklab, var(--text) 10%, transparent);
  z-index: 100;
}
.navbar{ display:flex; align-items:center; gap:var(--gap); justify-content:space-between; }
.brand{ display:flex; align-items:center; gap:.75rem; font-weight:800; letter-spacing:.3px }
.controls{ display:flex; gap:.5rem; align-items:center; flex-wrap:wrap }
.pill{ background: var(--card); border:1px solid color-mix(in oklab, var(--text) 10%, transparent);
  border-radius: 999px; padding:.4rem .75rem; display:inline-flex; align-items:center; gap:.5rem; box-shadow: var(--shadow);
}
.btn{ cursor:pointer; border:1px solid color-mix(in oklab, var(--text) 12%, transparent); padding:.55rem .75rem; border-radius: 999px; background: var(--bg); }
.btn:hover{ background: color-mix(in oklab, var(--bg) 80%, var(--card)); }

.hero{ padding: 2rem 0 1rem; }
.hero h1{ font-size: clamp(1.5rem, 3vw + 1rem, 3rem); margin: 0 0 .5rem; }
.hero p{ color:var(--muted); margin:0 }

.toolbar{ display:grid; gap:.75rem; grid-template-columns: 1fr; margin: 1rem 0 1.25rem; }
@media (min-width: 720px){
  .toolbar{ grid-template-columns: 1.3fr .9fr .9fr .7fr auto; align-items:end }
}
.control{ display:flex; flex-direction:column; gap:.35rem }
label{ font-weight:600 }
input[type="search"], select{
  border:1px solid color-mix(in oklab, var(--text) 14%, transparent); border-radius: 12px; padding:.65rem .8rem; background: var(--bg); color:var(--text)
}

.grid{ display:grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1rem; }
.card{ background: var(--card); border:1px solid color-mix(in oklab, var(--text) 10%, transparent); border-radius: var(--radius); overflow: clip; box-shadow: var(--shadow); display:flex; flex-direction:column }
.card figure{ margin:0; aspect-ratio: 4/3; display:grid; place-items:center; background: color-mix(in oklab, var(--card) 60%, var(--bg)); }
.card .body{ padding: .9rem }
.badge{ display:inline-block; font-size:.8rem; padding:.25rem .5rem; border-radius:999px; background: #e5f0ff; color:#1e3a8a }
[data-theme="escuro"] .badge{ background:#102235; color:#93c5fd }

.meta{ color:var(--muted); font-size:.95rem; }

footer{ margin: 2.5rem 0 3rem; color: var(--muted); }

/* Dialog (modal) */
dialog{ border:none; border-radius: 16px; padding:0; box-shadow: var(--shadow); background: var(--bg); color: var(--text); width:min(680px, 90vw) }
dialog::backdrop{ background: rgba(0,0,0,.45) }
.dialog-header{ padding: 1rem 1rem 0; }
.dialog-body{ padding: 0 1rem 1rem; }

/* Focus ring for cards used as buttons */
.card[tabindex="0"]:focus-visible{ outline: var(--focus); outline-offset: 2px; }

/* Visually hidden utility */
.sr-only{ position:absolute!important; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0,0,0,0); white-space:nowrap; border:0 }

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  *{ animation: none !important; transition: none !important }
}

  </style>
</head>
<body>
  <a class="skip" href="#conteudo">Ir para o conteúdo principal</a>
  <header role="banner" aria-label="Topo do site">
    <nav class="container navbar" aria-label="Navegação principal">
      <div class="brand" aria-label="Marca: Flores Acessíveis">
        <svg aria-hidden="true" width="28" height="28" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c1.4 0 2.6.9 3 2.3A3.2 3.2 0 0 1 18.8 7 3.2 3.2 0 0 1 21 10.5 3.5 3.5 0 0 1 17.5 14a5.5 5.5 0 0 1-11 0A3.5 3.5 0 0 1 3 10.5 3.2 3.2 0 0 1 5.2 7 3.2 3.2 0 0 1 9 4.3 3.1 3.1 0 0 1 12 2Z"/></svg>
        <span>Flores</span>
      </div>
      <div class="controls" role="group" aria-label="Controles de exibição">
        <span class="pill" role="status" aria-live="polite" id="statusContagem">Carregando flores…</span>
        <button class="btn" id="temaBtn" aria-pressed="false" aria-label="Alternar tema claro/escuro">🌗 Tema</button>
        <button class="btn" id="contrasteBtn" aria-pressed="false" aria-label="Ativar alto contraste">⬛ Alto contraste</button>
        <div class="pill" aria-label="Tamanho da fonte">
          <button class="btn" id="fontMenos" aria-label="Diminuir fonte">A-</button>
          <button class="btn" id="fontMais" aria-label="Aumentar fonte">A+</button>
        </div>
      </div>
    </nav>
  </header>  <main id="conteudo" class="container" role="main">
    <section class="hero" aria-label="Apresentação">
      <h1>Catálogo de flores acessível 🌸</h1>
      <p>Use a busca e os filtros abaixo. Todo o site foi pensado com acessibilidade: navegação por teclado, alto contraste, tema escuro, preferências salvas e leitores de tela em mente.</p>
    </section><section class="toolbar" aria-labelledby="filtrosTitulo">
  <h2 id="filtrosTitulo" class="sr-only">Busca e filtros</h2>
  <div class="control">
    <label for="q">Buscar por nome ou significado</label>
    <input id="q" type="search" placeholder="Ex.: rosa, pureza, amor" autocomplete="off" />
  </div>
  <div class="control">
    <label for="cor">Cor</label>
    <select id="cor">
      <option value="">Todas</option>
      <option>vermelho</option>
      <option>amarelo</option>
      <option>rosa</option>
      <option>branco</option>
      <option>roxo</option>
      <option>azul</option>
      <option>laranja</option>
    </select>
  </div>
  <div class="control">
    <label for="estacao">Estação de floração</label>
    <select id="estacao">
      <option value="">Todas</option>
      <option>primavera</option>
      <option>verão</option>
      <option>outono</option>
      <option>inverno</option>
    </select>
  </div>
  <div class="control">
    <label for="ordenar">Ordenar</label>
    <select id="ordenar">
      <option value="nome">Nome (A–Z)</option>
      <option value="cor">Cor</option>
      <option value="estacao">Estação</option>
    </select>
  </div>
  <div class="control">
    <label for="somenteFav"><input id="somenteFav" type="checkbox" /> Mostrar apenas favoritos</label>
  </div>
</section>

<section aria-labelledby="listaTitulo">
  <h2 id="listaTitulo" class="sr-only">Lista de flores</h2>
  <div class="grid" id="lista" role="list"></div>
</section>

<dialog id="detalheDialog" aria-labelledby="detalheTitulo" aria-describedby="detalheDesc">
  <div class="dialog-header">
    <h3 id="detalheTitulo">Detalhes</h3>
  </div>
  <div class="dialog-body">
    <div id="detalheConteudo"></div>
    <div style="display:flex; gap:.5rem; justify-content:flex-end; padding: 0 0 1rem">
      <button class="btn" id="fecharDialog">Fechar</button>
    </div>
  </div>
</dialog>

<footer role="contentinfo">
  <p>Feito com ❤️ pensando em <strong>acessibilidade</strong>. Use livremente em trabalhos e estudos.</p>
</footer>

  </main>  <template id="tpl-card">
    <article class="card" role="listitem">
      <figure aria-hidden="true"></figure>
      <div class="body">
        <h3 class="titulo"></h3>
        <p class="meta significado"></p>
        <p class="meta info"></p>
        <div style="display:flex; gap:.5rem; align-items:center; margin-top:.5rem">
          <button class="btn btn-detalhes">Ver detalhes</button>
          <button class="btn btn-fav" aria-pressed="false" aria-label="Adicionar aos favoritos">☆ Favoritar</button>
          <span class="badge estacaoBadge" aria-label="Estação"></span>
        </div>
      </div>
    </article>
  </template>  <script>
    // Dados das flores (poderia vir de API; deixamos local para facilitar)
    const FLORES = [
      {id: 'rosa', nome:'Rosa', cor:'vermelho', estacao:'primavera', significado:'amor e paixão', descricao:'Clássica e perfumada. Rosas têm dezenas de variedades e cores, cada uma com um simbolismo.', svgColor:'#ef4444'},
      {id: 'girassol', nome:'Girassol', cor:'amarelo', estacao:'verão', significado:'alegria e energia', descricao:'Gira em direção ao sol e transmite vitalidade. Ótima para jardins ensolarados.', svgColor:'#f59e0b'},
      {id: 'margarida', nome:'Margarida', cor:'branco', estacao:'primavera', significado:'pureza e inocência', descricao:'Simples e delicada, muito presente em campos e arranjos campestres.', svgColor:'#e5e7eb'},
      {id: 'orquidea', nome:'Orquídea', cor:'roxo', estacao:'verão', significado:'sofisticação e beleza', descricao:'Exóticas e elegantes, com grande diversidade de formatos.', svgColor:'#a78bfa'},
      {id: 'lirio', nome:'Lírio', cor:'branco', estacao:'outono', significado:'renovação e respeito', descricao:'Flores grandes e marcantes, frequentemente usadas em cerimônias.', svgColor:'#f3f4f6'},
      {id: 'tulipa', nome:'Tulipa', cor:'rosa', estacao:'primavera', significado:'ternura e carinho', descricao:'Ícone dos campos holandeses, surgem em várias cores.', svgColor:'#f472b6'},
      {id: 'lavanda', nome:'Lavanda', cor:'roxo', estacao:'verão', significado:'calma e tranquilidade', descricao:'Muito aromática, utilizada em chás, óleos e decoração.', svgColor:'#c4b5fd'},
      {id: 'hortensia', nome:'Hortênsia', cor:'azul', estacao:'inverno', significado:'gratidão e abundância', descricao:'Seus cachos volumosos variam do rosa ao azul conforme o solo.', svgColor:'#93c5fd'},
      {id: 'geranio', nome:'Gerânio', cor:'vermelho', estacao:'outono', significado:'amizade e proteção', descricao:'Resistente e florífera, se adapta bem a vasos e jardineiras.', svgColor:'#dc2626'},
      {id: 'cravo', nome:'Cravo', cor:'rosa', estacao:'inverno', significado:'admiração e afeto', descricao:'Tradicional em buquês, tem perfume característico.', svgColor:'#fb7185'},
      {id: 'calendula', nome:'Calêndula', cor:'laranja', estacao:'outono', significado:'otimismo e saúde', descricao:'Petálas comestíveis e uso ornamental versátil.', svgColor:'#fb923c'}
    ];

    const qs = sel => document.querySelector(sel);
    const qsa = sel => Array.from(document.querySelectorAll(sel));

    const elLista = qs('#lista');
    const elTpl = qs('#tpl-card');

    // Preferências salvas
    const prefs = {
      theme: localStorage.getItem('theme') || (window.matchMedia('(prefers-color-scheme: dark)').matches ? 'escuro' : 'claro'),
      highContrast: JSON.parse(localStorage.getItem('highContrast')||'false'),
      fontSize: Number(localStorage.getItem('fontSize')||16),
      favs: JSON.parse(localStorage.getItem('favs')||'[]'),
    };

    function applyPrefs(){
      document.body.dataset.userTheme = '1';
      document.body.setAttribute('data-theme', prefs.theme === 'escuro' ? 'escuro' : 'claro');
      document.getElementById('temaBtn').setAttribute('aria-pressed', prefs.theme==='escuro');
      document.getElementById('contrasteBtn').setAttribute('aria-pressed', prefs.highContrast);
      document.documentElement.style.setProperty('--font-size', prefs.fontSize + 'px');
      if(prefs.highContrast){
        document.documentElement.style.setProperty('--bg', prefs.theme==='escuro' ? '#000' : '#fff');
        document.documentElement.style.setProperty('--text', prefs.theme==='escuro' ? '#fff' : '#000');
        document.documentElement.style.setProperty('--card', prefs.theme==='escuro' ? '#000' : '#fff');
        document.documentElement.style.setProperty('--accent', '#000');
        document.documentElement.style.setProperty('--outline', '#ff0');
      }
    }

    applyPrefs();

    // Controles de UI
    qs('#temaBtn').addEventListener('click', () => {
      prefs.theme = prefs.theme === 'escuro' ? 'claro' : 'escuro';
      localStorage.setItem('theme', prefs.theme);
      applyPrefs();
    });
    qs('#contrasteBtn').addEventListener('click', () => {
      prefs.highContrast = !prefs.highContrast;
      localStorage.setItem('highContrast', JSON.stringify(prefs.highContrast));
      applyPrefs();
    });
    qs('#fontMais').addEventListener('click', () => {
      prefs.fontSize = Math.min(22, prefs.fontSize + 1); localStorage.setItem('fontSize', prefs.fontSize); applyPrefs();
    });
    qs('#fontMenos').addEventListener('click', () => {
      prefs.fontSize = Math.max(14, prefs.fontSize - 1); localStorage.setItem('fontSize', prefs.fontSize); applyPrefs();
    });

    // Filtros
    const filtro = { q:'', cor:'', estacao:'', ordenar:'nome', somenteFav:false };
    ['q','cor','estacao','ordenar','somenteFav'].forEach(id => {
      const el = qs('#'+id);
      el.addEventListener(id==='q'?'input':'change', () => {
        filtro[id] = id==='somenteFav' ? el.checked : el.value.toLowerCase();
        render();
      });
    });

    function svgFlor(color){
      // Ícone simples de flor como SVG inline
      return \n      <svg role="img" aria-label="Ilustração de flor" width="120" height="120" viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">\n        <title>Ilustração de flor</title>\n        <circle cx="60" cy="60" r="12" fill="#facc15"/>\n        <g fill="${color}">\n          <circle cx="60" cy="28" r="18"/>\n          <circle cx="60" cy="92" r="18"/>\n          <circle cx="28" cy="60" r="18"/>\n          <circle cx="92" cy="60" r="18"/>\n          <circle cx="35" cy="35" r="16"/>\n          <circle cx="85" cy="35" r="16"/>\n          <circle cx="35" cy="85" r="16"/>\n          <circle cx="85" cy="85" r="16"/>\n        </g>\n        <rect x="57" y="72" width="6" height="30" rx="3" fill="#16a34a"/>\n        <circle cx="60" cy="104" r="8" fill="#16a34a"/>\n      </svg>;
    }

    function montarCard(item){
      const node = elTpl.content.cloneNode(true);
      const art = node.querySelector('article');
      art.id = 'card-' + item.id;
      art.setAttribute('tabindex','0');
      art.setAttribute('aria-labelledby', art.id+'-titulo');

      const fig = node.querySelector('figure');
      fig.innerHTML = svgFlor(item.svgColor);
      const h = node.querySelector('.titulo');
      h.id = art.id+'-titulo';
      h.textContent = item.nome;
      node.querySelector('.significado').textContent = 'Significado: ' + item.significado;
      node.querySelector('.info').textContent = Cor: ${item.cor} • Estação: ${item.estacao};
      const badge = node.querySelector('.estacaoBadge');
      badge.textContent = item.estacao;

      const favBtn = node.querySelector('.btn-fav');
      const isFav = prefs.favs.includes(item.id);
      favBtn.setAttribute('aria-pressed', String(isFav));
      favBtn.textContent = isFav ? '★ Favorito' : '☆ Favoritar';
      favBtn.addEventListener('click', () => toggleFav(item.id, favBtn));

      const detBtn = node.querySelector('.btn-detalhes');
      detBtn.addEventListener('click', () => abrirDetalhe(item));
      art.addEventListener('keydown', (e)=>{ if(e.key==='Enter' || e.key===' '){ e.preventDefault(); abrirDetalhe(item); } });

      return node;
    }

    function toggleFav(id, btn){
      const idx = prefs.favs.indexOf(id);
      if(idx>-1) prefs.favs.splice(idx,1); else prefs.favs.push(id);
      localStorage.setItem('favs', JSON.stringify(prefs.favs));
      btn.setAttribute('aria-pressed', String(prefs.favs.includes(id)));
      btn.textContent = prefs.favs.includes(id) ? '★ Favorito' : '☆ Favoritar';
      atualizarStatus();
      if(filtro.somenteFav) render();
    }

    function filtrarOrdenar(dados){
      let res = dados.filter(d => {
        const termo = filtro.q.trim().toLowerCase();
        const passaQ = !termo || d.nome.toLowerCase().includes(termo) || d.significado.toLowerCase().includes(termo);
        const passaCor = !filtro.cor || d.cor===filtro.cor;
        const passaEst = !filtro.estacao || d.estacao===filtro.estacao;
        const passaFav = !filtro.somenteFav || prefs.favs.includes(d.id);
        return passaQ && passaCor && passaEst && passaFav;
      });
      const key = filtro.ordenar;
      res.sort((a,b)=> String(a[key]).localeCompare(String(b[key]), 'pt-BR'));
      return res;
    }

    function atualizarStatus(){
      const total = FLORES.length;
      const visiveis = filtrarOrdenar(FLORES).length;
      const favs = prefs.favs.length;
      const label = ${visiveis} de ${total} flores • Favoritos: ${favs};
      qs('#statusContagem').textContent = label;
    }

    function render(){
      const dados = filtrarOrdenar(FLORES);
      elLista.innerHTML = '';
      const frag = document.createDocumentFragment();
      dados.forEach(item => frag.appendChild(montarCard(item)));
      elLista.appendChild(frag);
      atualizarStatus();
    }

    // Dialog acessível
    const dialog = qs('#detalheDialog');
    const detalheConteudo = qs('#detalheConteudo');
    const fecharDialog = qs('#fecharDialog');
    function abrirDetalhe(item){
      detalheConteudo.innerHTML = `
        <div style="display:grid; gap:1rem; grid-template-columns: 120px 1fr; align-items:center; padding: 0 1rem 0 1rem">
          <div aria-hidden="true">${svgFlor(item.svgColor)}</div>
          <div>
            <p id="detalheDesc"><strong>${item.nome}</strong> — ${item.significado}.</p>
            <p><strong>Cor:</strong> ${item.cor} • <strong>Estação:</strong> ${item.estacao}</p>
            <p>${item.descricao}</p>
          </div>
        </div>`;
      dialog.showModal();
    }
    fecharDialog.addEventListener('click', ()=> dialog.close());
    dialog.addEventListener('click', (e)=> { if(e.target === dialog) dialog.close(); });
    document.addEventListener('keydown', (e)=>{ if(e.key==='Escape' && dialog.open) dialog.close(); });

    // Inicialização
    render();
  </script></body>
</html>
