
```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
            <meta name="viewport" content="width=device-width, initial-scale=1">
                <title>Start</title>
                <style>
                    :root{
                        --ink:#f5f7fa;
                        --ink-dim:rgba(245,247,250,.62);
                        --ink-faint:rgba(245,247,250,.38);
                        --glass:rgba(255,255,255,.10);
                        --glass-brd:rgba(255,255,255,.16);
                        --accent:#8ecbff;
                        --b1:#5b8cff; --b2:#9b6bff; --b3:#3bd6c6;
                        --bg1:#0d1220; --bg2:#141a2e; --bg3:#0b0e17;
                    }
                    body.morning{ --accent:#ffcf8a; }
                    body.day{ --accent:#7ec8ff; }
                    body.evening{ --accent:#ffb37b; }
                    body.night{ --accent:#8ea9ff; }
                    
                    *{ box-sizing:border-box; }
                    html,body{ height:100%; margin:0; }
                    body{
                        font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Inter,system-ui,sans-serif;
                        color:var(--ink);
                        overflow:hidden;
                        background:#0b0e17;
                    }
                    
                    .bg{
                        position:fixed; inset:0; z-index:0;
                        background-image:url("https://raw.githubusercontent.com/MateoLopez2012/AdrielOS/b3833e45165e23513682179f946896ff50699e7f/IMG_0638%202.jpeg");
                        background-size:cover;
                        background-position:center;
                        filter:saturate(1.05);
                    }
                    .grain{ position:fixed; inset:0; z-index:1; opacity:.035; pointer-events:none;
                        background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
                    }
                    
                    main{ position:relative; z-index:2; height:100%; display:flex; flex-direction:column; align-items:center; justify-content:center; padding:6vh 6vw; text-align:center; }
                    
                    .clock{ font-size:clamp(56px,11vw,132px); font-weight:400; letter-spacing:-.02em; line-height:1; font-variant-numeric:tabular-nums; text-shadow:0 2px 24px rgba(0,0,0,.35); }
                    .clock span.sec{ font-size:.4em; color:var(--ink-faint); font-weight:500; margin-left:.15em; }
                    .date{ margin-top:10px; font-size:15px; color:var(--ink-dim); letter-spacing:.02em; text-shadow:0 1px 12px rgba(0,0,0,.35); }
                    .greet{ margin-top:2px; font-size:13px; color:var(--ink-faint); letter-spacing:.06em; text-transform:uppercase; text-shadow:0 1px 12px rgba(0,0,0,.35); }
                    
                    form.search{ margin-top:44px; width:min(560px,88vw); position:relative; }
                    .search input{
                        width:100%; padding:16px 22px 16px 50px; border-radius:999px; border:1px solid var(--glass-brd);
                        background:var(--glass); backdrop-filter:blur(18px) saturate(160%); -webkit-backdrop-filter:blur(18px) saturate(160%);
                        color:var(--ink); font-size:16px; font-family:inherit; outline:none;
                        transition:border-color .2s ease, background .2s ease, box-shadow .2s ease;
                    }
                    .search input::placeholder{ color:var(--ink-faint); }
                    .search input:focus{ border-color:var(--accent); box-shadow:0 0 0 4px color-mix(in srgb, var(--accent) 25%, transparent); }
                    .search svg{ position:absolute; left:20px; top:50%; transform:translateY(-50%); width:17px; height:17px; stroke:var(--ink-faint); pointer-events:none; }
                    
                    .links{ margin-top:38px; display:flex; flex-wrap:wrap; gap:10px; justify-content:center; width:min(640px,90vw); }
                    .links a{
                        display:flex; align-items:center; gap:8px; padding:9px 16px 9px 10px; border-radius:999px;
                        background:var(--glass); border:1px solid var(--glass-brd); color:var(--ink-dim); text-decoration:none;
                        font-size:13.5px; backdrop-filter:blur(14px); -webkit-backdrop-filter:blur(14px);
                        transition:transform .15s ease, background .15s ease, color .15s ease, border-color .15s ease;
                    }
                    .links a:hover{ background:rgba(255,255,255,.18); color:var(--ink); transform:translateY(-2px); border-color:color-mix(in srgb, var(--accent) 50%, var(--glass-brd)); }
                    .links a:focus-visible{ outline:2px solid var(--accent); outline-offset:2px; }
                    .links img{ width:16px; height:16px; border-radius:4px; }
                    
                    footer{ position:fixed; bottom:16px; left:0; right:0; z-index:2; text-align:center; font-size:11px; color:var(--ink-faint); letter-spacing:.04em; }
                    
                    @media (prefers-reduced-motion:reduce){ .blob{ animation:none !important; } }
                    @media (max-width:480px){
                        .clock{ font-size:15vw; }
                        .links{ gap:8px; }
                        .links a{ font-size:12.5px; padding:8px 12px 8px 8px; }
                    }
                </style>
    </head>
    <body>
        <div class="bg"></div>
        <div class="overlay"></div>
        <div class="grain"></div>
        
        <main>
            <div class="clock" id="clock">--:--<span class="sec" id="sec">--</span></div>
            <div class="date" id="date">Loading&hellip;</div>
            <div class="greet" id="greet">Welcome</div>
            
            <form class="search" id="searchForm" autocomplete="off">
                <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="7"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
                <input id="q" type="text" placeholder="Search or enter a URL" autofocus spellcheck="false">
            </form>
            
            <nav class="links" id="links"></nav>
        </main>
        
        <footer id="uptime"></footer>
        
        <script>
            // ---- editable quick links: {label, url, icon(optional favicon domain)} ----
            const LINKS = [
            { label:"GitHub",    url:"https://github.com" },
            { label:"YouTube",   url:"https://youtube.com" },
            { label:"Gmail",     url:"https://mail.google.com" },
            { label:"Wikipedia", url:"https://wikipedia.org" },
            { label:"Reddit",    url:"https://reddit.com" },
            { label:"Maps",      url:"https://maps.google.com" }
            ];
            
            const linksEl = document.getElementById('links');
            LINKS.forEach(l=>{
                const a = document.createElement('a');
                a.href = l.url;
                const domain = new URL(l.url).hostname;
                a.innerHTML = `<img src="https://www.google.com/s2/favicons?sz=64&domain=${domain}" alt="" loading="lazy"><span>${l.label}</span>`;
                linksEl.appendChild(a);
            });
            
            const clockEl = document.getElementById('clock');
            const secEl = document.getElementById('sec');
            const dateEl = document.getElementById('date');
            const greetEl = document.getElementById('greet');
            
            function pad(n){ return n.toString().padStart(2,'0'); }
            
            function paint(){
                const now = new Date();
                const h = now.getHours(), m = now.getMinutes(), s = now.getSeconds();
                clockEl.firstChild.nodeValue = `${pad(h)}:${pad(m)}`;
                secEl.textContent = pad(s);
                dateEl.textContent = now.toLocaleDateString(undefined, { weekday:'long', month:'long', day:'numeric' });
                
                let period, greet;
                if(h < 5){ period='night'; greet='Good night'; }
                else if(h < 12){ period='morning'; greet='Good morning'; }
                else if(h < 17){ period='day'; greet='Good afternoon'; }
                else if(h < 21){ period='evening'; greet='Good evening'; }
                else { period='night'; greet='Good night'; }
                if(document.body.className !== period) document.body.className = period;
                greetEl.textContent = greet;
            }
            paint();
            setInterval(paint, 1000);
            
            const bootTime = Date.now();
            const upEl = document.getElementById('uptime');
            function tickUptime(){
                const d = Math.floor((Date.now()-bootTime)/1000);
                const hh = pad(Math.floor(d/3600)), mm = pad(Math.floor((d%3600)/60)), ss = pad(d%60);
                upEl.textContent = `session ${hh}:${mm}:${ss}`;
            }
            tickUptime();
            setInterval(tickUptime, 1000);
            
            document.getElementById('searchForm').addEventListener('submit', e=>{
                e.preventDefault();
                const v = document.getElementById('q').value.trim();
                if(!v) return;
                const looksLikeUrl = /^https?:\/\//i.test(v) || (/^[\w-]+(\.[\w-]+)+(\/\S*)?$/i.test(v) && !v.includes(' '));
                if(looksLikeUrl){
                    window.location.href = /^https?:\/\//i.test(v) ? v : `https://${v}`;
                } else {
                    window.location.href = `https://www.google.com/search?q=${encodeURIComponent(v)}`;
                }
            });
        </script>
    </body>
</html>
```
