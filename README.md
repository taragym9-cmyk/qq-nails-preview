[qq-nails-milano.html](https://github.com/user-attachments/files/29965894/qq-nails-milano.html)
# qq-nails-preview<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QQ Nails — Manicure &amp; Pedicure Milano</title>
<meta name="description" content="QQ Nails Beauty Salon, Via Bergamo 12, Milano. Manicure, pedicure e nail art. Prenota il tuo appuntamento in pochi secondi.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,450;0,9..144,600;1,9..144,400;1,9..144,500&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --porcelain:#FBF5F1;
    --porcelain-deep:#F3E9E1;
    --ink:#2A2119;
    --ink-soft:#6E6157;
    --lacquer:#A62639;
    --lacquer-deep:#8A1E30;
    --rose:#D98E9B;
    --gold:#B8925A;
    --line:rgba(42,33,25,0.12);
    --accent: var(--lacquer);
    --radius: 2px;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--porcelain);
    color:var(--ink);
    font-family:'Inter', sans-serif;
    font-size:16px;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  img{max-width:100%; display:block;}
  a{color:inherit; text-decoration:none;}
  .wrap{max-width:1180px; margin:0 auto; padding:0 32px;}
  .eyebrow{
    font-family:'JetBrains Mono', monospace;
    font-size:11px;
    letter-spacing:0.18em;
    text-transform:uppercase;
    color:var(--ink-soft);
  }
  .eyebrow em{color:var(--accent); font-style:normal;}
  h1,h2,h3{font-family:'Fraunces', serif; font-weight:450; letter-spacing:-0.01em;}
  .serif-italic{font-style:italic; font-weight:400; color:var(--accent);}

  /* ===== NAV ===== */
  header{
    position:sticky; top:0; z-index:50;
    background:rgba(251,245,241,0.86);
    backdrop-filter:blur(10px);
    border-bottom:1px solid var(--line);
  }
  nav.wrap{
    display:flex; align-items:center; justify-content:space-between;
    height:76px;
  }
  .logo{
    font-family:'Fraunces', serif; font-weight:600; font-size:20px; letter-spacing:0.02em;
    display:flex; align-items:center; gap:10px;
  }
  .logo .dot{width:9px; height:9px; border-radius:50%; background:var(--accent); transition:background .4s ease;}
  .navlinks{display:flex; gap:36px; align-items:center;}
  .navlinks a{
    font-size:13px; letter-spacing:0.03em; color:var(--ink-soft);
    position:relative; padding:4px 0;
    transition:color .25s ease;
  }
  .navlinks a:hover{color:var(--ink);}
  .navlinks a:focus-visible, a:focus-visible, button:focus-visible{
    outline:2px solid var(--accent); outline-offset:3px;
  }
  .btn{
    font-family:'JetBrains Mono', monospace;
    font-size:12px; letter-spacing:0.06em; text-transform:uppercase;
    padding:13px 24px;
    background:var(--ink);
    color:var(--porcelain);
    border:1px solid var(--ink);
    border-radius:var(--radius);
    cursor:pointer;
    transition:background .3s ease, color .3s ease, border-color .3s ease, transform .2s ease;
    display:inline-block;
  }
  .btn:hover{background:var(--accent); border-color:var(--accent); transform:translateY(-1px);}
  .btn-ghost{
    background:transparent; color:var(--ink); border:1px solid var(--line);
  }
  .btn-ghost:hover{background:var(--ink); color:var(--porcelain); border-color:var(--ink);}

  /* ===== HERO ===== */
  .hero{
    position:relative;
    padding:96px 0 80px;
    overflow:hidden;
  }
  .hero-grid{
    display:grid; grid-template-columns:1.15fr 0.85fr; gap:56px; align-items:center;
  }
  .hero h1{
    font-size:clamp(40px, 5.4vw, 68px);
    line-height:1.04;
    margin-bottom:26px;
  }
  .hero p.lede{
    font-size:17px; color:var(--ink-soft); max-width:440px; margin-bottom:34px;
  }
  .hero-cta{display:flex; gap:14px; align-items:center; flex-wrap:wrap;}
  .rating-chip{
    display:flex; align-items:center; gap:10px; margin-top:38px;
    font-family:'JetBrains Mono', monospace; font-size:12px; color:var(--ink-soft);
  }
  .rating-chip .stars{color:var(--gold); letter-spacing:2px;}
  .rating-chip strong{color:var(--ink); font-size:14px;}

  .swatch-wall{
    position:relative; aspect-ratio:1/1; display:grid;
    grid-template-columns:repeat(4, 1fr); gap:14px;
  }
  .swatch{
    border-radius:50%;
    aspect-ratio:1/1;
    box-shadow: inset 0 -6px 14px rgba(0,0,0,0.14), 0 8px 18px rgba(42,33,25,0.10);
    transition:transform .5s cubic-bezier(.2,.8,.2,1);
  }
  .swatch:hover{transform:translateY(-6px) scale(1.04);}
  .swatch:nth-child(1){background:#C94E5D; align-self:end;}
  .swatch:nth-child(2){background:#E8CDBE; margin-top:30px;}
  .swatch:nth-child(3){background:#8A1E30; align-self:end; margin-top:-10px;}
  .swatch:nth-child(4){background:#D9A6A0;}
  .swatch:nth-child(5){background:#2A2119; margin-top:-20px;}
  .swatch:nth-child(6){background:#F3E9E1; border:1px solid var(--line); align-self:end;}
  .swatch:nth-child(7){background:#B8925A;}
  .swatch:nth-child(8){background:#6E1620; margin-top:20px;}
  .swatch:nth-child(9){background:#D98E9B; align-self:start;}
  .swatch:nth-child(10){background:#EFE0D6;}
  .swatch:nth-child(11){background:#A62639; margin-top:-14px;}
  .swatch:nth-child(12){background:#3B2A22;}

  /* ===== SECTION SHARED ===== */
  section{padding:100px 0;}
  .section-head{
    display:flex; justify-content:space-between; align-items:flex-end; gap:24px;
    margin-bottom:56px; border-bottom:1px solid var(--line); padding-bottom:28px;
  }
  .section-head h2{font-size:clamp(30px,3.4vw,42px);}
  .section-head p{color:var(--ink-soft); max-width:320px; font-size:14px;}

  /* ===== ABOUT ===== */
  .about{background:var(--porcelain-deep); border-top:1px solid var(--line); border-bottom:1px solid var(--line);}
  .about-grid{display:grid; grid-template-columns:0.9fr 1.1fr; gap:64px; align-items:center;}
  .about-figure{
    aspect-ratio:4/5; border-radius:var(--radius);
    background:
      radial-gradient(circle at 30% 20%, rgba(255,255,255,0.5), transparent 40%),
      linear-gradient(160deg, #C94E5D 0%, #A62639 42%, #6E1620 100%);
    position:relative; overflow:hidden;
  }
  .about-figure::after{
    content:"QQ";
    position:absolute; right:24px; bottom:20px;
    font-family:'Fraunces', serif; font-style:italic; font-size:64px; color:rgba(255,255,255,0.35);
  }
  .about-copy p{color:var(--ink-soft); margin-bottom:18px; font-size:15px;}
  .stat-row{display:flex; gap:44px; margin-top:36px;}
  .stat{}
  .stat .num{font-family:'Fraunces', serif; font-size:34px; color:var(--accent);}
  .stat .label{font-family:'JetBrains Mono', monospace; font-size:11px; letter-spacing:0.08em; text-transform:uppercase; color:var(--ink-soft);}

  /* ===== SWATCH SELECTOR (signature) ===== */
  .selector{
    padding:52px 0; border-bottom:1px solid var(--line);
  }
  .selector .wrap{display:flex; align-items:center; gap:28px; flex-wrap:wrap;}
  .selector-label{font-family:'JetBrains Mono', monospace; font-size:12px; letter-spacing:0.08em; text-transform:uppercase; color:var(--ink-soft); white-space:nowrap;}
  .selector-row{display:flex; gap:18px; flex-wrap:wrap;}
  .selector-swatch{
    display:flex; flex-direction:column; align-items:center; gap:10px;
    cursor:pointer; background:none; border:none; font-family:inherit;
  }
  .selector-swatch .dot{
    width:34px; height:34px; border-radius:50%;
    border:2px solid transparent;
    box-shadow: inset 0 -4px 8px rgba(0,0,0,0.15);
    transition:border-color .3s ease, transform .3s ease;
  }
  .selector-swatch span{font-size:12px; color:var(--ink-soft); letter-spacing:0.02em; transition:color .3s ease;}
  .selector-swatch.active .dot{border-color:var(--ink); transform:scale(1.12);}
  .selector-swatch.active span{color:var(--ink); font-weight:500;}
  .selector-swatch:hover .dot{transform:scale(1.08);}

  /* ===== SERVICES ===== */
  .services-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:1px; background:var(--line); border:1px solid var(--line);}
  .service-card{
    background:var(--porcelain); padding:34px 28px; min-height:260px;
    display:flex; flex-direction:column; justify-content:space-between;
    transition:background .35s ease;
  }
  .service-card:hover{background:var(--porcelain-deep);}
  .service-card .idx{font-family:'JetBrains Mono', monospace; font-size:11px; color:var(--accent); letter-spacing:0.1em;}
  .service-card h3{font-size:22px; margin:18px 0 10px; font-weight:450;}
  .service-card p{font-size:13.5px; color:var(--ink-soft); margin-bottom:20px;}
  .service-card .price{font-family:'JetBrains Mono', monospace; font-size:13px; color:var(--ink); margin-top:auto;}

  /* ===== REVIEWS ===== */
  .reviews{background:var(--ink); color:var(--porcelain);}
  .reviews .section-head{border-bottom:1px solid rgba(251,245,241,0.15);}
  .reviews .section-head p{color:rgba(251,245,241,0.6);}
  .reviews .eyebrow{color:rgba(251,245,241,0.55);}
  .review-track{display:grid; grid-template-columns:repeat(3,1fr); gap:1px; background:rgba(251,245,241,0.15); border:1px solid rgba(251,245,241,0.15);}
  .review-card{background:var(--ink); padding:32px 28px;}
  .review-card .stars{color:var(--gold); letter-spacing:2px; font-size:14px; margin-bottom:18px;}
  .review-card p{font-size:14.5px; color:rgba(251,245,241,0.82); margin-bottom:22px;}
  .review-card .who{font-family:'JetBrains Mono', monospace; font-size:11px; letter-spacing:0.06em; color:rgba(251,245,241,0.5); text-transform:uppercase;}

  /* ===== BOOKING ===== */
  .booking-grid{display:grid; grid-template-columns:0.85fr 1.15fr; gap:64px;}
  .booking-info h2{font-size:clamp(30px,3.4vw,42px); margin-bottom:22px;}
  .booking-info p{color:var(--ink-soft); font-size:15px; margin-bottom:28px; max-width:380px;}
  .info-line{display:flex; gap:14px; padding:14px 0; border-top:1px solid var(--line); font-size:14px;}
  .info-line:last-child{border-bottom:1px solid var(--line);}
  .info-line .k{font-family:'JetBrains Mono', monospace; font-size:11px; text-transform:uppercase; letter-spacing:0.06em; color:var(--ink-soft); width:110px; flex-shrink:0;}

  form.booking{background:var(--porcelain-deep); padding:40px; border:1px solid var(--line); border-radius:var(--radius);}
  .field-row{display:grid; grid-template-columns:1fr 1fr; gap:18px; margin-bottom:18px;}
  .field{display:flex; flex-direction:column; gap:8px;}
  .field label{font-family:'JetBrains Mono', monospace; font-size:11px; text-transform:uppercase; letter-spacing:0.06em; color:var(--ink-soft);}
  .field input, .field select{
    font-family:'Inter', sans-serif; font-size:14.5px;
    padding:12px 14px; border:1px solid var(--line); background:var(--porcelain);
    border-radius:var(--radius); color:var(--ink);
  }
  .field input:focus, .field select:focus{outline:none; border-color:var(--accent);}
  .service-pills{display:flex; flex-wrap:wrap; gap:10px; margin-bottom:22px;}
  .pill{
    font-family:'JetBrains Mono', monospace; font-size:12px;
    padding:9px 16px; border:1px solid var(--line); border-radius:20px;
    cursor:pointer; background:var(--porcelain); color:var(--ink-soft);
    transition:all .25s ease;
  }
  .pill.active{background:var(--ink); color:var(--porcelain); border-color:var(--ink);}
  .submit-row{display:flex; align-items:center; gap:16px; margin-top:8px;}
  .form-note{font-size:12px; color:var(--ink-soft);}
  .confirm-box{
    display:none; margin-top:22px; padding:20px 22px; background:var(--porcelain);
    border:1px solid var(--line); border-left:3px solid var(--accent); font-size:13.5px; color:var(--ink-soft);
  }
  .confirm-box strong{color:var(--ink);}

  /* ===== FOOTER ===== */
  footer{padding:64px 0 40px; border-top:1px solid var(--line);}
  .footer-grid{display:flex; justify-content:space-between; align-items:flex-end; flex-wrap:wrap; gap:24px;}
  footer .logo{margin-bottom:8px;}
  footer .fine{font-size:12px; color:var(--ink-soft); font-family:'JetBrains Mono', monospace;}
  .footer-links{display:flex; gap:26px;}
  .footer-links a{font-size:13px; color:var(--ink-soft);}
  .footer-links a:hover{color:var(--ink);}

  /* ===== RESPONSIVE ===== */
  @media (max-width: 880px){
    .navlinks{display:none;}
    .hero-grid, .about-grid, .booking-grid{grid-template-columns:1fr;}
    .swatch-wall{order:-1; max-width:340px; margin:0 auto 20px;}
    .services-grid{grid-template-columns:repeat(2,1fr);}
    .review-track{grid-template-columns:1fr;}
    .field-row{grid-template-columns:1fr;}
    .section-head{flex-direction:column; align-items:flex-start;}
  }
  @media (prefers-reduced-motion: reduce){
    *{transition:none !important; scroll-behavior:auto !important;}
  }
</style>
</head>
<body>

<header>
  <nav class="wrap">
    <div class="logo"><span class="dot" id="logoDot"></span>QQ NAILS</div>
    <div class="navlinks">
      <a href="#servizi">Servizi</a>
      <a href="#recensioni">Recensioni</a>
      <a href="#prenota">Prenota</a>
      <a href="#contatti">Contatti</a>
    </div>
    <a href="#prenota" class="btn">Prenota ora</a>
  </nav>
</header>

<section class="hero">
  <div class="wrap hero-grid">
    <div>
      <div class="eyebrow">Milano · Via Bergamo 12 · <em>4.6 su Google</em></div>
      <h1>La precisione è<br><span class="serif-italic">il nostro colore</span> preferito.</h1>
      <p class="lede">QQ Nails è un salone di manicure e pedicure nel cuore di Milano. Mani curate, gesti puliti, tempo per te — senza fretta e senza compromessi sul dettaglio.</p>
      <div class="hero-cta">
        <a href="#prenota" class="btn">Prenota il tuo appuntamento</a>
        <a href="#servizi" class="btn btn-ghost">Scopri i servizi</a>
      </div>
      <div class="rating-chip">
        <span class="stars">★★★★★</span>
        <strong>4.6</strong> — basato su 58 recensioni Google
      </div>
    </div>
    <div class="swatch-wall" aria-hidden="true">
      <div class="swatch"></div><div class="swatch"></div><div class="swatch"></div><div class="swatch"></div>
      <div class="swatch"></div><div class="swatch"></div><div class="swatch"></div><div class="swatch"></div>
      <div class="swatch"></div><div class="swatch"></div><div class="swatch"></div><div class="swatch"></div>
    </div>
  </div>
</section>

<section class="about">
  <div class="wrap about-grid">
    <div class="about-figure"></div>
    <div class="about-copy">
      <div class="eyebrow">Chi siamo</div>
      <h2 style="font-size:clamp(28px,3vw,38px); margin:14px 0 20px;">Un salone pensato per la <span class="serif-italic">cura del dettaglio</span></h2>
      <p>Da anni ci prendiamo cura delle mani e dei piedi delle nostre clienti con un approccio meticoloso: ambienti puliti, strumenti sterilizzati e tecniche precise, dalla manicure classica alla nail art più elaborata.</p>
      <p>Ogni trattamento è pensato per durare: dalla scelta dello smalto alla stesura finale, ogni passaggio viene curato con la stessa attenzione, senza fretta.</p>
      <div class="stat-row">
        <div class="stat"><div class="num">58</div><div class="label">Recensioni</div></div>
        <div class="stat"><div class="num">4.6</div><div class="label">Valutazione</div></div>
        <div class="stat"><div class="num">7</div><div class="label">Giorni su 7</div></div>
      </div>
    </div>
  </div>
</section>

<section class="selector">
  <div class="wrap">
    <span class="selector-label">Scegli una nuance —</span>
    <div class="selector-row" id="selectorRow">
      <button class="selector-swatch active" data-color="#A62639" data-scroll="servizi"><span class="dot" style="background:#A62639"></span><span>Rosso lacca</span></button>
      <button class="selector-swatch" data-color="#D98E9B" data-scroll="servizi"><span class="dot" style="background:#D98E9B"></span><span>Rosa cipria</span></button>
      <button class="selector-swatch" data-color="#B8925A" data-scroll="servizi"><span class="dot" style="background:#B8925A"></span><span>Oro caldo</span></button>
      <button class="selector-swatch" data-color="#8A1E30" data-scroll="servizi"><span class="dot" style="background:#8A1E30"></span><span>Bordeaux</span></button>
      <button class="selector-swatch" data-color="#2A2119" data-scroll="servizi"><span class="dot" style="background:#2A2119"></span><span>Nero opaco</span></button>
      <button class="selector-swatch" data-color="#EFE0D6" style="border:1px solid var(--line); border-radius:50%;" data-scroll="servizi"><span class="dot" style="background:#EFE0D6; border:1px solid var(--line);"></span><span>Nude</span></button>
    </div>
  </div>
</section>

<section id="servizi">
  <div class="wrap">
    <div class="section-head">
      <div>
        <div class="eyebrow">Servizi</div>
        <h2>Trattamenti su misura</h2>
      </div>
      <p>Ogni servizio è disponibile su prenotazione, con tempi dedicati a ciascuna cliente.</p>
    </div>
    <div class="services-grid">
      <div class="service-card">
        <div><span class="idx">01</span><h3>Manicure</h3><p>Cura delle cuticole, forma dell'unghia e finitura a scelta tra smalto classico o gel.</p></div>
        <div class="price">da 20 €</div>
      </div>
      <div class="service-card">
        <div><span class="idx">02</span><h3>Pedicure</h3><p>Trattamento completo con scrub, cura della pelle e smalto semipermanente.</p></div>
        <div class="price">da 30 €</div>
      </div>
      <div class="service-card">
        <div><span class="idx">03</span><h3>Nail art</h3><p>Decorazioni personalizzate, dal minimal al dettaglio più elaborato, su richiesta.</p></div>
        <div class="price">da 10 €</div>
      </div>
      <div class="service-card">
        <div><span class="idx">04</span><h3>Ricostruzione</h3><p>Allungamento e rinforzo in gel o acrilico, con forma e lunghezza a scelta.</p></div>
        <div class="price">da 35 €</div>
      </div>
    </div>
  </div>
</section>

<section class="reviews" id="recensioni">
  <div class="wrap">
    <div class="section-head">
      <div>
        <div class="eyebrow">Recensioni</div>
        <h2>Quello che dicono le nostre clienti</h2>
      </div>
      <p>Una sintesi dei commenti più ricorrenti lasciati su Google.</p>
    </div>
    <div class="review-track">
      <div class="review-card">
        <div class="stars">★★★★★</div>
        <p>Ambiente pulito e ordinato, personale molto preciso nei dettagli. Il risultato finale è sempre curato e duraturo.</p>
        <div class="who">Cliente abituale</div>
      </div>
      <div class="review-card">
        <div class="stars">★★★★★</div>
        <p>Pedicure impeccabile e staff gentile, disponibile a consigliare la forma e il colore più adatti.</p>
        <div class="who">Cliente locale</div>
      </div>
      <div class="review-card">
        <div class="stars">★★★★☆</div>
        <p>Un salone che si nota per l'attenzione al dettaglio e per la rapidità con cui risponde a dubbi o richieste.</p>
        <div class="who">Cliente locale</div>
      </div>
    </div>
  </div>
</section>

<section id="prenota">
  <div class="wrap booking-grid">
    <div class="booking-info">
      <div class="eyebrow">Prenotazione</div>
      <h2>Prenota il tuo<br><span class="serif-italic">appuntamento</span></h2>
      <p>Compila il modulo: la richiesta verrà inviata direttamente al salone via WhatsApp, con tutti i dettagli già pronti. Riceverai una conferma dallo staff.</p>
      <div class="info-line"><div class="k">Indirizzo</div><div>Via Bergamo, 12 — 20135 Milano MI</div></div>
      <div class="info-line"><div class="k">Telefono</div><div>+39 331 358 2868</div></div>
      <div class="info-line"><div class="k">Orari</div><div>Tutti i giorni, chiusura ore 21:00</div></div>
    </div>

    <div>
      <form class="booking" id="bookingForm">
        <div class="field" style="margin-bottom:22px;">
          <label>Servizio</label>
          <div class="service-pills" id="servicePills">
            <div class="pill active" data-service="Manicure">Manicure</div>
            <div class="pill" data-service="Pedicure">Pedicure</div>
            <div class="pill" data-service="Nail art">Nail art</div>
            <div class="pill" data-service="Ricostruzione">Ricostruzione</div>
          </div>
        </div>
        <div class="field-row">
          <div class="field">
            <label for="fname">Nome</label>
            <input id="fname" type="text" placeholder="Il tuo nome" required>
          </div>
          <div class="field">
            <label for="fphone">Telefono</label>
            <input id="fphone" type="tel" placeholder="+39 ..." required>
          </div>
        </div>
        <div class="field-row">
          <div class="field">
            <label for="fdate">Data</label>
            <input id="fdate" type="date" required>
          </div>
          <div class="field">
            <label for="ftime">Ora</label>
            <select id="ftime" required>
              <option value="">Seleziona</option>
              <option>09:00</option><option>10:00</option><option>11:00</option>
              <option>12:00</option><option>14:00</option><option>15:00</option>
              <option>16:00</option><option>17:00</option><option>18:00</option>
              <option>19:00</option><option>20:00</option>
            </select>
          </div>
        </div>
        <div class="submit-row">
          <button type="submit" class="btn">Invia richiesta su WhatsApp</button>
          <span class="form-note">Nessun addebito ora</span>
        </div>
        <div class="confirm-box" id="confirmBox"></div>
      </form>
    </div>
  </div>
</section>

<footer id="contatti">
  <div class="wrap footer-grid">
    <div>
      <div class="logo"><span class="dot"></span>QQ NAILS</div>
      <div class="fine">Via Bergamo, 12 · 20135 Milano MI · +39 331 358 2868</div>
    </div>
    <div class="footer-links">
      <a href="#servizi">Servizi</a>
      <a href="#recensioni">Recensioni</a>
      <a href="#prenota">Prenota</a>
    </div>
  </div>
</footer>

<script>
  // Signature swatch selector — tints accent color across the page
  const swatches = document.querySelectorAll('.selector-swatch');
  const root = document.documentElement;
  swatches.forEach(sw => {
    sw.addEventListener('click', () => {
      swatches.forEach(s => s.classList.remove('active'));
      sw.classList.add('active');
      const color = sw.getAttribute('data-color');
      root.style.setProperty('--accent', color);
      const target = sw.getAttribute('data-scroll');
      if(target){
        document.getElementById(target).scrollIntoView({behavior:'smooth', block:'start'});
      }
    });
  });

  // Service pill selection
  let selectedService = 'Manicure';
  const pills = document.querySelectorAll('.pill');
  pills.forEach(p => {
    p.addEventListener('click', () => {
      pills.forEach(x => x.classList.remove('active'));
      p.classList.add('active');
      selectedService = p.getAttribute('data-service');
    });
  });

  // Booking form -> WhatsApp handoff
  const form = document.getElementById('bookingForm');
  const confirmBox = document.getElementById('confirmBox');
  form.addEventListener('submit', function(e){
    e.preventDefault();
    const name = document.getElementById('fname').value.trim();
    const phone = document.getElementById('fphone').value.trim();
    const date = document.getElementById('fdate').value;
    const time = document.getElementById('ftime').value;

    if(!name || !phone || !date || !time){
      confirmBox.style.display = 'block';
      confirmBox.innerHTML = '<strong>Manca qualche informazione.</strong> Compila tutti i campi per continuare.';
      return;
    }

    const dateObj = new Date(date + 'T00:00:00');
    const dateFormatted = dateObj.toLocaleDateString('it-IT', {day:'numeric', month:'long', year:'numeric'});

    const message = `Ciao! Vorrei prenotare un appuntamento da QQ Nails.%0A%0AServizio: ${encodeURIComponent(selectedService)}%0AData: ${encodeURIComponent(dateFormatted)}%0AOra: ${encodeURIComponent(time)}%0ANome: ${encodeURIComponent(name)}%0ATelefono: ${encodeURIComponent(phone)}`;
    const waNumber = '393313582868';
    const waUrl = `https://wa.me/${waNumber}?text=${message}`;

    confirmBox.style.display = 'block';
    confirmBox.innerHTML = `<strong>Richiesta pronta.</strong> Stiamo per aprire WhatsApp con i dettagli precompilati: ${selectedService}, ${dateFormatted} alle ${time}.`;

    window.open(waUrl, '_blank');
  });

  // Set min date to today
  document.getElementById('fdate').min = new Date().toISOString().split('T')[0];
</script>

</body>
</html>
