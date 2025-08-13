<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Moviesweb — Upload & Discover Movies</title>
  <meta name="description" content="Moviesweb — a sleek, responsive movies website template with upload form, search, filters, and beautiful cards. Front‑end only (no backend)." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0b0e14;           /* deep space */
      --bg-soft:#0f1320;      /* card base */
      --glass:rgba(255,255,255,.06);
      --glass-strong:rgba(255,255,255,.12);
      --accent:#7c5cff;       /* violet */
      --accent-2:#00e0ff;     /* cyan */
      --text:#e6e9ef;         /* primary text */
      --muted:#a2a9b4;        /* secondary text */
      --danger:#ff5563;       /* warning */
      --ok:#35d399;           /* success */
      --shadow: 0 10px 30px rgba(0,0,0,.35);
      --radius: 18px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,"Helvetica Neue",Arial,sans-serif;
      color:var(--text); background:radial-gradient(1200px 800px at 10% -10%, rgba(124,92,255,.12), transparent 60%),
                         radial-gradient(900px 700px at 110% 10%, rgba(0,224,255,.10), transparent 60%),
                         var(--bg);
      overflow-x:hidden;
    }
    a{color:inherit; text-decoration:none}
    .container{max-width:1200px; margin:0 auto; padding:0 24px}
    /* Header */
    header{
      position:sticky; top:0; z-index:50; backdrop-filter:saturate(130%) blur(10px);
      background:linear-gradient(180deg, rgba(11,14,20,.85), rgba(11,14,20,.65));
      border-bottom:1px solid rgba(255,255,255,.06);
    }
    .nav{display:flex; align-items:center; justify-content:space-between; padding:16px 0}
    .brand{display:flex; align-items:center; gap:12px; font-weight:800; letter-spacing:.3px}
    .brand .logo{width:36px; height:36px; display:grid; place-items:center; border-radius:12px; background:linear-gradient(135deg,var(--accent),var(--accent-2)); box-shadow:0 8px 20px rgba(124,92,255,.35)}
    .brand span{font-size:1.2rem}
    .navlinks{display:flex; align-items:center; gap:18px; color:var(--muted)}
    .navlinks a{padding:8px 12px; border-radius:12px}
    .navlinks a:hover{background:var(--glass); color:var(--text)}
    .btn{display:inline-flex; align-items:center; gap:10px; padding:10px 16px; border-radius:14px; border:1px solid rgba(255,255,255,.09);
      background:linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.03));
      box-shadow: var(--shadow); cursor:pointer; color:var(--text); font-weight:600}
    .btn:hover{transform:translateY(-1px); background:linear-gradient(180deg, rgba(255,255,255,.1), rgba(255,255,255,.04))}
    .btn.primary{background:linear-gradient(135deg,var(--accent),var(--accent-2)); border:0}
    .btn.icon{padding:10px; border-radius:12px}
    .mobile{display:none}
    /* Hero */
    .hero{padding:52px 0 24px}
    .hero-wrap{display:grid; grid-template-columns:1.2fr .8fr; gap:28px}
    .hero-card{position:relative; overflow:hidden; border-radius:24px; background:linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.02));
      border:1px solid rgba(255,255,255,.08); box-shadow:var(--shadow)}
    .hero-card .content{padding:36px}
    .kicker{color:var(--muted); font-weight:600; text-transform:uppercase; letter-spacing:.12em; font-size:.78rem}
    h1{margin:6px 0 12px; font-size:clamp(1.8rem, 3vw, 3rem)}
    .subtitle{color:var(--muted); max-width:60ch}
    .hero-actions{display:flex; gap:12px; margin-top:18px}
    .badge{display:inline-flex; align-items:center; gap:8px; padding:8px 12px; border-radius:999px; background:var(--glass)}
    .metric{display:flex; align-items:center; gap:10px}
    .hero-art{position:relative; border-radius:24px; overflow:hidden; background:linear-gradient(160deg, rgba(124,92,255,.25), rgba(0,224,255,.18));
      border:1px solid rgba(255,255,255,.08); box-shadow:var(--shadow); display:grid; place-items:center}
    .hero-art svg{opacity:.9; width:75%; max-width:420px}

    /* Search */
    .searchbar{margin:26px 0 10px; display:flex; gap:12px; flex-wrap:wrap}
    .input, select{flex:1; min-width:220px; background:var(--glass); border:1px solid rgba(255,255,255,.08); color:var(--text);
      padding:12px 14px; border-radius:14px; outline:none}
    .input::placeholder{color:var(--muted)}

    /* Chips */
    .chips{display:flex; gap:10px; flex-wrap:wrap; margin:8px 0 0}
    .chip{padding:8px 12px; border-radius:999px; background:var(--glass); color:var(--muted); cursor:pointer; border:1px solid rgba(255,255,255,.06)}
    .chip.active{background:linear-gradient(135deg, rgba(124,92,255,.25), rgba(0,224,255,.25)); color:var(--text); border-color:transparent}

    /* Grid */
    .section{margin:28px 0}
    .section h2{font-size:1.35rem; margin:0 0 14px}
    .grid{display:grid; grid-template-columns:repeat(6,1fr); gap:16px}
    @media (max-width:1200px){.grid{grid-template-columns:repeat(5,1fr)}}
    @media (max-width:992px){.grid{grid-template-columns:repeat(4,1fr)} .hero-wrap{grid-template-columns:1fr}}
    @media (max-width:768px){.grid{grid-template-columns:repeat(3,1fr)} .navlinks{display:none} .mobile{display:flex; gap:8px}}
    @media (max-width:520px){.grid{grid-template-columns:repeat(2,1fr)}}

    .card{position:relative; overflow:hidden; border-radius:18px; background:var(--bg-soft);
      border:1px solid rgba(255,255,255,.08); box-shadow:var(--shadow)}
    .thumb{position:relative; aspect-ratio:2/3; overflow:hidden}
    .thumb img{width:100%; height:100%; object-fit:cover; display:block; filter:saturate(1.05) contrast(1.05)}
    .overlay{position:absolute; inset:0; background:linear-gradient(180deg, transparent 40%, rgba(0,0,0,.75)); opacity:.0; transition:.25s}
    .card:hover .overlay{opacity:1}
    .meta{position:absolute; left:10px; right:10px; bottom:10px; display:flex; align-items:flex-end; justify-content:space-between}
    .title{font-weight:700; font-size:.95rem; text-shadow:0 2px 10px rgba(0,0,0,.6)}
    .rating{display:flex; align-items:center; gap:6px; padding:6px 10px; border-radius:999px; background:rgba(0,0,0,.5); font-weight:700}

    .card-body{padding:10px 12px; display:flex; align-items:center; justify-content:space-between}
    .pill{font-size:.75rem; color:var(--muted)}
    .actions{display:flex; gap:8px}

    /* Modal */
    .modal-backdrop{position:fixed; inset:0; background:rgba(0,0,0,.5); display:none; align-items:center; justify-content:center; z-index:80}
    .modal{width:min(680px, 92vw); background:linear-gradient(180deg, rgba(255,255,255,.08), rgba(255,255,255,.04));
      border:1px solid rgba(255,255,255,.12); border-radius:22px; box-shadow:0 20px 60px rgba(0,0,0,.6); overflow:hidden}
    .modal header{position:relative; inset:auto; background:transparent; border-bottom:1px solid rgba(255,255,255,.08)}
    .modal .content{padding:18px 20px 24px}
    .grid-form{display:grid; grid-template-columns:1fr 1fr; gap:14px}
    .grid-full{grid-column:1 / -1}
    label{font-size:.9rem; color:var(--muted); margin-bottom:6px; display:block}
    input[type="text"], input[type="url"], input[type="number"], textarea, input[type="file"], select{
      width:100%; background:var(--glass); border:1px solid rgba(255,255,255,.1); color:var(--text); padding:12px 14px; border-radius:12px; outline:none
    }
    textarea{min-height:110px; resize:vertical}
    .terms{display:flex; gap:10px; align-items:flex-start; font-size:.9rem; color:var(--muted)}

    /* Footer */
    footer{margin-top:40px; border-top:1px solid rgba(255,255,255,.08); background:linear-gradient(180deg, rgba(255,255,255,.02), transparent)}
    .foot{display:grid; grid-template-columns:2fr 1fr 1fr 1fr; gap:20px; padding:26px 0}
    .foot h4{margin:0 0 10px; font-size:1rem}
    .legal{font-size:.85rem; color:var(--muted); line-height:1.5}
    @media (max-width:900px){.foot{grid-template-columns:1fr 1fr}}
    @media (max-width:560px){.foot{grid-template-columns:1fr}}

    /* Toast */
    .toast{position:fixed; right:16px; bottom:16px; padding:12px 16px; border-radius:12px; background:rgba(0,0,0,.7); border:1px solid rgba(255,255,255,.12); box-shadow:var(--shadow); display:none}

    /* Tiny animations */
    .fade-in{animation:fade .5s ease both}
    @keyframes fade{from{opacity:0; transform:translateY(6px)} to{opacity:1; transform:none}}
  </style>
</head>
<body>
  <!-- Header -->
  <header>
    <div class="container nav">
      <a class="brand" href="#">
        <div class="logo" aria-hidden="true">
          <!-- Film reel icon -->
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <circle cx="7" cy="7" r="2.5" fill="white"/>
            <circle cx="17" cy="7" r="2.5" fill="white"/>
            <circle cx="7" cy="17" r="2.5" fill="white"/>
            <circle cx="17" cy="17" r="2.5" fill="white"/>
            <rect x="3" y="3" width="18" height="18" rx="4" stroke="white" stroke-width="1.6"/>
          </svg>
        </div>
        <span>Moviesweb</span>
      </a>
      <nav class="navlinks">
        <a href="#home">Home</a>
        <a href="#explore">Explore</a>
        <a href="#legal">Legal</a>
        <a href="#" id="signInLink">Sign in</a>
        <button class="btn primary" id="openUpload"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg> Upload</button>
      </nav>
      <div class="mobile">
        <button class="btn icon" id="openUploadM" title="Upload"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg></button>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero container" id="home">
    <div class="hero-wrap">
      <div class="hero-card">
        <div class="content">
          <div class="badge"><span class="kicker">New</span> Curate your collection in style</div>
          <h1>Upload, showcase & discover movies — beautifully.</h1>
          <p class="subtitle">Moviesweb is a sleek, responsive front‑end template for film creators, reviewers and studios. Add posters, trailers and metadata with an elegant UI. <strong>Note:</strong> This demo is client‑side only. You must add your own backend/storage to actually store uploads.</p>
          <div class="hero-actions">
            <button class="btn primary" id="openUpload2">Start Uploading</button>
            <a class="btn" href="#explore">Explore Library</a>
          </div>
          <div class="chips" style="margin-top:14px">
            <div class="chip active">Action</div>
            <div class="chip">Drama</div>
            <div class="chip">Sci‑Fi</div>
            <div class="chip">Comedy</div>
            <div class="chip">Thriller</div>
          </div>
        </div>
      </div>
      <div class="hero-art">
        <!-- Decorative camera + clapperboard illustration -->
        <svg viewBox="0 0 300 300" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="g1" x1="0" x2="1" y1="0" y2="1">
              <stop stop-color="#7c5cff" offset="0"/>
              <stop stop-color="#00e0ff" offset="1"/>
            </linearGradient>
          </defs>
          <g opacity="0.65">
            <circle cx="150" cy="150" r="120" fill="url(#g1)" opacity=".22" />
            <rect x="60" y="110" width="180" height="110" rx="16" fill="url(#g1)" opacity=".2"/>
            <rect x="80" y="100" width="140" height="20" rx="6" fill="url(#g1)"/>
            <circle cx="110" cy="168" r="24" fill="none" stroke="white" stroke-width="4"/>
            <circle cx="190" cy="168" r="24" fill="none" stroke="white" stroke-width="4"/>
            <rect x="125" y="170" width="50" height="16" rx="8" fill="white"/>
          </g>
        </svg>
      </div>
    </div>

    <!-- Search & Filter -->
    <div class="searchbar">
      <input id="search" class="input" type="text" placeholder="Search movies, cast, genres…" />
      <select id="sort">
        <option value="trending">Trending</option>
        <option value="latest">Latest</option>
        <option value="rating">Top Rated</option>
        <option value="az">A → Z</option>
      </select>
      <button class="btn" id="clearFilters">Reset</button>
    </div>
    <div class="chips" id="genreChips">
      <div class="chip active" data-genre="all">All</div>
      <div class="chip" data-genre="Action">Action</div>
      <div class="chip" data-genre="Drama">Drama</div>
      <div class="chip" data-genre="Comedy">Comedy</div>
      <div class="chip" data-genre="Sci‑Fi">Sci‑Fi</div>
      <div class="chip" data-genre="Thriller">Thriller</div>
      <div class="chip" data-genre="Animation">Animation</div>
    </div>
  </section>

  <!-- Library Grid -->
  <section class="container section" id="explore">
    <h2>Featured</h2>
    <div class="grid" id="grid"></div>
  </section>

  <!-- Footer -->
  <footer id="legal">
    <div class="container foot">
      <div>
        <h4>Moviesweb</h4>
        <p class="legal">Moviesweb is a front‑end template for legitimate content creators and rights holders. Do not upload copyrighted material unless you own the rights or have explicit permission. Add your own server/backend (e.g., Firebase, Supabase, S3, or WordPress plugin) to store uploads.</p>
      </div>
      <div>
        <h4>Company</h4>
        <a href="#">About</a><br/>
        <a href="#">Contact</a><br/>
        <a href="#">Careers</a>
      </div>
      <div>
        <h4>Resources</h4>
        <a href="#">Guides</a><br/>
        <a href="#">API</a><br/>
        <a href="#">Support</a>
      </div>
      <div>
        <h4>Legal</h4>
        <a href="#">Terms</a><br/>
        <a href="#">Privacy</a><br/>
        <a href="#">DMCA</a>
      </div>
    </div>
  </footer>

  <!-- Upload Modal -->
  <div class="modal-backdrop" id="backdrop" role="dialog" aria-modal="true" aria-labelledby="uploadTitle">
    <div class="modal fade-in">
      <header>
        <div class="container" style="padding:14px 20px; display:flex; align-items:center; justify-content:space-between">
          <h3 id="uploadTitle" style="margin:0">Upload a Movie</h3>
          <button class="btn icon" id="closeModal" aria-label="Close">
            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
          </button>
        </div>
      </header>
      <div class="content">
        <form id="uploadForm">
          <div class="grid-form">
            <div>
              <label for="title">Title</label>
              <input id="title" type="text" placeholder="e.g., The Silent Night" required />
            </div>
            <div>
              <label for="year">Year</label>
              <input id="year" type="number" min="1888" max="2100" placeholder="2025" required />
            </div>
            <div>
              <label for="genre">Genre</label>
              <input id="genre" type="text" placeholder="Action, Drama" />
            </div>
            <div>
              <label for="rating">Rating (0–10)</label>
              <input id="rating" type="number" min="0" max="10" step="0.1" placeholder="8.5" />
            </div>
            <div class="grid-full">
              <label for="poster">Poster Image</label>
              <input id="poster" type="file" accept="image/*" />
            </div>
            <div class="grid-full">
              <label for="trailer">Trailer URL (YouTube/Vimeo)</label>
              <input id="trailer" type="url" placeholder="https://www.youtube.com/watch?v=…" />
            </div>
            <div class="grid-full">
              <label for="desc">Description</label>
              <textarea id="desc" placeholder="Write a short synopsis…"></textarea>
            </div>
            <div class="grid-full terms">
              <input id="agree" type="checkbox" required />
              <label for="agree">I confirm I own the rights to this content or have permission to upload it. I agree not to upload pirated or infringing material.</label>
            </div>
          </div>
          <div style="display:flex; gap:12px; justify-content:flex-end; margin-top:16px">
            <button type="button" class="btn" id="cancelUpload">Cancel</button>
            <button type="submit" class="btn primary">Upload</button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div class="toast" id="toast" role="status" aria-live="polite">Uploaded (demo). Connect a backend to persist files.</div>

  <script>
    // --- Demo data ---
    const demoMovies = [
      {title:"Neon Skies", year:2024, genre:["Sci‑Fi","Action"], rating:8.7, poster:"https://images.unsplash.com/photo-1542204165-65bf26472b9b?q=80&w=1000&auto=format&fit=crop", color:"#5f77ff"},
      {title:"Quiet Echoes", year:2023, genre:["Drama"], rating:7.9, poster:"https://images.unsplash.com/photo-1524985069026-dd778a71c7b4?q=80&w=1000&auto=format&fit=crop", color:"#ff7272"},
      {title:"Orbit Nine", year:2025, genre:["Sci‑Fi","Thriller"], rating:8.3, poster:"https://images.unsplash.com/photo-1497032628192-86f99bcd76bc?q=80&w=1000&auto=format&fit=crop", color:"#25e0ff"},
      {title:"Laugh Lines", year:2022, genre:["Comedy"], rating:7.4, poster:"https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?q=80&w=1000&auto=format&fit=crop", color:"#ffc857"},
      {title:"Paper Tigers", year:2021, genre:["Action"], rating:7.2, poster:"https://images.unsplash.com/photo-1517604931442-7e0c8ed2963f?q=80&w=1000&auto=format&fit=crop", color:"#7c5cff"},
      {title:"Midnight Metro", year:2020, genre:["Thriller"], rating:8.1, poster:"https://images.unsplash.com/photo-1517959105821-eaf2591984e2?q=80&w=1000&auto=format&fit=crop", color:"#00e0ff"},
      {title:"Byte Me", year:2025, genre:["Comedy"], rating:7.6, poster:"https://images.unsplash.com/photo-1510936111840-65e151ad71bb?q=80&w=1000&auto=format&fit=crop", color:"#00e0ff"},
      {title:"Painted Worlds", year:2024, genre:["Animation","Drama"], rating:8.9, poster:"https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?q=80&w=1000&auto=format&fit=crop", color:"#9d7cff"},
      {title:"Last Stand", year:2023, genre:["Action","Thriller"], rating:8.0, poster:"https://images.unsplash.com/photo-1502136969935-8d07105a3a38?q=80&w=1000&auto=format&fit=crop", color:"#ff8b5f"},
      {title:"Wavelength", year:2021, genre:["Sci‑Fi"], rating:7.8, poster:"https://images.unsplash.com/photo-1440404653325-ab127d49abc1?q=80&w=1000&auto=format&fit=crop", color:"#25e0ff"},
      {title:"Afterlight", year:2022, genre:["Drama"], rating:7.1, poster:"https://images.unsplash.com/photo-1478720568477-152d9b164e26?q=80&w=1000&auto=format&fit=crop", color:"#7c5cff"},
      {title:"Punchline", year:2020, genre:["Comedy"], rating:6.9, poster:"https://images.unsplash.com/photo-1581905764498-f1b60bae941a?q=80&w=1000&auto=format&fit=crop", color:"#ffc857"}
    ];

    const grid = document.getElementById('grid');
    const searchInput = document.getElementById('search');
    const sortSelect = document.getElementById('sort');
    const chips = document.querySelectorAll('#genreChips .chip');

    function cardTemplate(m){
      return `
        <article class="card fade-in" data-title="${m.title.toLowerCase()}" data-genre='${JSON.stringify(m.genre)}' data-rating="${m.rating}" data-year="${m.year}">
          <div class="thumb">
            <img src="${m.poster}" alt="${m.title} poster" loading="lazy"/>
            <div class="overlay"></div>
            <div class="meta">
              <div>
                <div class="title">${m.title}</div>
                <div class="pill">${m.genre.join(' • ')} · ${m.year}</div>
              </div>
              <div class="rating" title="Rating">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 .587l3.668 7.431 8.214 1.193-5.941 5.79 1.402 8.168L12 18.896l-7.343 3.873 1.402-8.168L.118 9.211l8.214-1.193z"/></svg>
                ${m.rating}
              </div>
            </div>
          </div>
          <div class="card-body">
            <span class="pill">${m.genre[0]}</span>
            <div class="actions">
              <button class="btn icon" title="Play trailer" onclick="alert('Trailer modal demo — connect YouTube/Vimeo embed')">
                <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="5 3 19 12 5 21 5 3"></polygon></svg>
              </button>
              <button class="btn icon" title="Add to list" onclick="alert('Saved to list (demo)')">
                <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20l9-5-9-5-9 5 9 5z"/><path d="M12 12l9-5-9-5-9 5 9 5z"/></svg>
              </button>
            </div>
          </div>
        </article>`
    }

    function render(list){
      grid.innerHTML = list.map(cardTemplate).join('');
    }

    function filterAndSort(){
      const q = searchInput.value.trim().toLowerCase();
      const activeChip = document.querySelector('#genreChips .chip.active');
      const activeGenre = activeChip ? activeChip.dataset.genre : 'all';
      let results = demoMovies.filter(m => {
        const inGenre = activeGenre === 'all' || m.genre.includes(activeGenre);
        const inText = !q || m.title.toLowerCase().includes(q) || m.genre.join(' ').toLowerCase().includes(q);
        return inGenre && inText;
      });
      const s = sortSelect.value;
      if(s==='latest'){ results.sort((a,b)=> b.year - a.year); }
      if(s==='rating'){ results.sort((a,b)=> b.rating - a.rating); }
      if(s==='az'){ results.sort((a,b)=> a.title.localeCompare(b.title)); }
      if(s==='trending'){ results.sort((a,b)=> b.rating + b.year/1000 - (a.rating + a.year/1000)); }
      render(results);
    }

    // Initial
    filterAndSort();

    // Search & sort listeners
    searchInput.addEventListener('input', filterAndSort);
    sortSelect.addEventListener('change', filterAndSort);
    chips.forEach(ch => ch.addEventListener('click', () => {
      chips.forEach(c=>c.classList.remove('active'));
      ch.classList.add('active');
      filterAndSort();
    }));

    // --- Modal logic ---
    const backdrop = document.getElementById('backdrop');
    const openers = [document.getElementById('openUpload'), document.getElementById('openUpload2'), document.getElementById('openUploadM')].filter(Boolean);
    const closeBtn = document.getElementById('closeModal');
    const cancelBtn = document.getElementById('cancelUpload');

    function openModal(){backdrop.style.display='flex';}
    function closeModal(){backdrop.style.display='none';}

    openers.forEach(btn=>btn.addEventListener('click', openModal));
    closeBtn.addEventListener('click', closeModal);
    cancelBtn.addEventListener('click', closeModal);
    backdrop.addEventListener('click', (e)=>{ if(e.target===backdrop) closeModal(); });

    // --- Upload form (demo only) ---
    const form = document.getElementById('uploadForm');
    const toast = document.getElementById('toast');
    form.addEventListener('submit', (e)=>{
      e.preventDefault();
      const title = document.getElementById('title').value.trim();
      const year = parseInt(document.getElementById('year').value || '0', 10);
      const genre = document.getElementById('genre').value.split(',').map(s=>s.trim()).filter(Boolean);
      const rating = parseFloat(document.getElementById('rating').value || '0');
      const file = document.getElementById('poster').files[0];

      // Basic validation
      if(!title || !year || isNaN(year)) return alert('Please enter a valid title and year.');
      if(rating < 0 || rating > 10) return alert('Rating must be between 0 and 10.');
      if(!document.getElementById('agree').checked) return alert('You must confirm rights/permissions to upload.');

      // Create a local preview entry (no actual file upload)
      const newItem = {
        title, year, genre: genre.length?genre:["Uncategorized"], rating: rating||0,
        poster: file ? URL.createObjectURL(file) : "https://images.unsplash.com/photo-1524985069026-dd778a71c7b4?q=80&w=1000&auto=format&fit=crop",
      };
      demoMovies.unshift(newItem);
      filterAndSort();
      closeModal();
      // Toast
      toast.style.display='block';
      setTimeout(()=> toast.style.display='none', 2200);
      form.reset();
    });
  </script>
</body>
</html>
