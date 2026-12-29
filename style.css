:root{
  --paper:#fbf4ec; --gold-light:#e6c795; --mauve:#7a3565; --plum:#5f1c43; --night:#48133a; --ink:#3d2236;
  --script:'Pinyon Script','Mirza',cursive; --serif:'Gilda Display','Mirza',serif;
}
*{margin:0;padding:0;box-sizing:border-box}
body{font:400 1.1rem/1.65 Mulish,Almarai,sans-serif;background:var(--paper);color:var(--ink);overflow-x:hidden}
body.closed{overflow:hidden}
h1,h2{font-weight:400;text-wrap:balance}
h2{font:400 clamp(2.1rem,5.5vw,3.4rem)/1.2 var(--serif);color:var(--night)}
button{font:inherit;color:inherit;border:0;background:none;cursor:pointer}
:focus-visible{outline:3px solid var(--mauve);outline-offset:4px}
[hidden]{display:none!important}
.button{display:inline-block;border:1px solid #cda869;margin-top:28px;padding:14px 30px;border-radius:99px;background:var(--mauve);color:#fff;font-weight:700;text-decoration:none;transition:background .25s}
.button:hover{background:var(--plum)}

/* ---------- Langue et arabe ---------- */
#lang{position:absolute;top:16px;right:16px;z-index:11;padding:9px 20px;border-radius:99px;background:#fff;color:var(--plum);font-weight:700;box-shadow:0 2px 10px #320a2833}
#lang:hover{background:var(--mauve);color:#fff}
[lang=ar] h1{line-height:1.25}
[lang=ar] h2{font-size:clamp(2.6rem,6vw,3.9rem)}
[lang=ar] .bye-text{font-size:clamp(2.5rem,6.5vw,4.2rem)}

/* ---------- Ouverture : carte ivoire et cachet de cire ---------- */
#gate{--gold:#cda869;--c:min(66vw,49vh,460px);position:fixed;inset:0;z-index:10;width:100%;overflow:hidden;visibility:hidden;opacity:0;
  background:radial-gradient(circle at 50% 42%,#642150,#48133a 55%,#320a28);transform:scale(1.5);
  transition:transform 1.3s 1.2s ease-in,opacity .8s 1.7s,visibility 0s 2.5s}
.closed #gate{visibility:visible;opacity:1;transform:none;transition:none}
#gate svg{overflow:visible}
[data-art] svg{display:block;width:100%}
.night,.sprig,.posy{position:absolute;pointer-events:none}
.night{width:min(70vw,560px);opacity:.5}
.night-a{right:-9%;top:-7%}.night-b{left:-9%;bottom:-7%;transform:rotate(180deg)}
.gilt{position:absolute;inset:16px;border:1px solid var(--gold);border-radius:4px}
.gilt::before,.gilt::after{content:'';position:absolute;inset:7px;border:solid var(--gold);border-width:0;
  background:
   radial-gradient(circle at 0 0,transparent 17px,var(--gold) 17.5px 18.5px,transparent 19px) 0 0/22px 22px no-repeat,
   radial-gradient(circle at 100% 0,transparent 17px,var(--gold) 17.5px 18.5px,transparent 19px) 100% 0/22px 22px no-repeat,
   radial-gradient(circle at 0 100%,transparent 17px,var(--gold) 17.5px 18.5px,transparent 19px) 0 100%/22px 22px no-repeat,
   radial-gradient(circle at 100% 100%,transparent 17px,var(--gold) 17.5px 18.5px,transparent 19px) 100% 100%/22px 22px no-repeat}
.gilt::after{inset:0}
.sprig{width:min(34vw,250px)}
.sprig-a{left:42px;top:36px}.sprig-b{right:42px;bottom:36px;transform:rotate(180deg)}
.folder{position:absolute;left:50%;top:46%;width:var(--c);aspect-ratio:5/7.6;transform:translate(-50%,-50%);perspective:1600px;filter:drop-shadow(0 22px 30px #1c041599)}
.page,.cover{position:absolute;inset:0;background:linear-gradient(135deg,#f6ebe0,#e6d3c6)}
.page{display:grid;place-content:center;gap:4px;font:400 calc(var(--c)*.2)/1.05 var(--script);color:#5f1c43}
.page em{font:400 .4em/1.5 var(--serif)}
.cover{overflow:hidden;transform-origin:left;backface-visibility:hidden;transform:rotateY(-125deg);transition:transform 1.5s .35s cubic-bezier(.5,0,.3,1)}
.closed .cover{transform:none;transition:none}
.closed #gate:hover .cover{transform:rotateY(-7deg);transition:transform .5s}
.cover::before{content:'';position:absolute;inset:5.5%;border:1px solid #a98450}
.cover::after{content:'';position:absolute;left:10%;right:10%;top:46%;height:1px;background:#a98450}
.posy{width:66%;z-index:1}
.posy-b{width:58%}
.posy-a{left:-5%;top:-3%}.posy-b{right:-5%;bottom:-3%;transform:rotate(180deg)}
.seal{position:absolute;z-index:2;left:50%;top:46%;width:27%;aspect-ratio:1;transform:translate(-50%,-50%);filter:drop-shadow(0 5px 6px #2a081e80);transition:transform .35s,opacity .35s;display:grid;place-items:center}
.seal>*{grid-area:1/1}.seal [data-art]{width:100%}
.seal b{font:400 calc(var(--c)*.074)/1 var(--script);color:#e6c48c;white-space:nowrap}
body:not(.closed) .seal{transform:translate(-50%,-50%) scale(1.35);opacity:0}
.cover-text{position:absolute;z-index:2;left:8%;right:8%;top:57%;text-align:center;font:400 calc(var(--c)*.042)/1.4 var(--serif);letter-spacing:.14em;text-transform:uppercase;color:#5a3345}
.gate-label{position:absolute;left:50%;top:calc(46% + var(--c)*.76 + 3.5vh);transform:translateX(-50%);display:flex;align-items:center;gap:12px;width:max-content;max-width:88vw;padding:12px 26px;border:1px solid var(--gold);border-radius:99px;background:#320a28cc;color:#f0d9b4;font:400 .92rem/1.4 var(--serif);letter-spacing:.14em;text-transform:uppercase;transition:opacity .3s;opacity:0}
.closed .gate-label{opacity:1}
.gate-label svg{width:20px;animation:pulse 1.8s ease-in-out infinite}
@keyframes pulse{50%{transform:scale(.75)}}
[lang=ar] .cover-text,[lang=ar] .gate-label{letter-spacing:0;font-size:1.15rem}
.closed #lang{top:32px;right:34px;background:#320a28;color:#f0d9b4;box-shadow:0 0 0 1px #cda869}

/* ---------- Accueil ---------- */
.hero{position:relative;height:100vh;height:100svh;min-height:600px;display:grid;grid-template-columns:1fr 1fr;overflow:hidden;background:var(--night);color:#fff}
.shot{position:relative;overflow:hidden;background:#5b2a4d}
.shot img{position:absolute;inset:-5% 0;width:100%;height:110%;object-fit:cover;translate:0 var(--shift,0);scale:1.18;transition:scale 3s .8s cubic-bezier(.2,.7,.2,1)}
body:not(.closed) .shot img{scale:1}
.names{align-self:center;padding:20px 30px;text-align:center;position:relative;z-index:1}
h1{font:400 clamp(4.4rem,10.5vw,10rem)/1 var(--script);color:var(--gold-light)}
h1 span,h1 em{display:block}
h1 em{font:400 .28em/1.5 var(--serif);color:#fff}
.names p{margin-top:26px;font:400 1.45rem/1.4 var(--serif)}
.hero-r{position:absolute;pointer-events:none;width:min(19vw,32vh,300px);right:-16px;bottom:-16px;transform:rotate(180deg)}
[lang=ar] .hero-r{right:auto;left:-16px;transform:scaleY(-1)}
@media(max-width:760px){.hero{grid-template:56% 44%/1fr}h1{font-size:clamp(3.6rem,17vw,6rem);line-height:.92}[lang=ar] h1{font-size:4.6rem;line-height:.95}.names{padding:6px 20px}.names p{margin-top:10px;font-size:1.2rem}.hero-r,[lang=ar] .hero-r{width:30vw}}

/* ---------- Enveloppe et carte ---------- */
.post{--w:min(90vw,560px);height:380vh;background:linear-gradient(#f3e6dc,var(--paper))}
.stage{position:sticky;top:0;height:100vh;height:100svh;overflow:hidden}
.env{position:absolute;top:0;left:calc(50% - var(--w)/2);width:var(--w);aspect-ratio:3/2;will-change:transform}
.env svg{display:block;width:100%;height:100%;overflow:visible}
.env-front{z-index:3;pointer-events:none;filter:drop-shadow(0 22px 26px #320a2855)}
.env-back{z-index:0}
.env-flap{z-index:4;transform-origin:top}
.pearls{fill:none;stroke:var(--gold-light);stroke-width:5;stroke-linecap:round;stroke-dasharray:0 13}
.monogram{position:absolute;left:50%;top:41%;transform:translate(-50%,-50%);font:400 calc(var(--w)*.1)/1 var(--script);color:var(--gold-light);white-space:nowrap}
.card-clip{position:absolute;inset:0;z-index:2;pointer-events:none}
.card{position:absolute;top:0;left:calc(50% - var(--w)*.44);width:calc(var(--w)*.88);padding:calc(var(--w)*.1) calc(var(--w)*.09) calc(var(--w)*.11);overflow:hidden;text-align:center;transform-origin:top;pointer-events:auto;will-change:transform;
  color:#80591a;background:#fffefb;box-shadow:0 8px 24px #320a2838;font:400 clamp(.98rem,calc(var(--w)*.031),1.1rem)/1.5 var(--serif)}
/* double filet doré */
.card::before{content:'';position:absolute;inset:calc(var(--w)*.032);border:4px double #c39a4e}
.card>*{position:relative}
.corner{position:absolute!important;width:34%;pointer-events:none}
.k1{left:-5%;top:-3%}.k2{right:-5%;top:-3%;transform:scaleX(-1)}
.k3{left:-5%;bottom:-3%;transform:scaleY(-1)}.k4{right:-5%;bottom:-3%;transform:rotate(180deg)}
.card p{text-wrap:balance}
.card p+p{margin-top:4px}
.card-ar{font-family:Mirza,serif;font-size:1.18em;line-height:1.45}
.card .basmala{font:400 calc(var(--w)*.043)/1.7 Amiri,serif;margin-bottom:6px;white-space:nowrap}
.card .verse{font:400 calc(var(--w)*.034)/1.95 Amiri,serif;color:var(--plum);padding:0 7%;margin-bottom:8px}
.card h2{margin:6px 0;font:400 calc(var(--w)*.108)/1.1 var(--script);color:var(--mauve)}
.card-ar h2{font:500 calc(var(--w)*.09)/1.25 Mirza,serif}
.card h2 em{font:400 .5em var(--serif);color:#80591a}
.flourish{display:block;width:44%;margin:12px auto;fill:none;stroke:#c39a4e;stroke-width:1.5;stroke-linecap:round}
.flourish .gem{fill:#c39a4e;stroke:none}
.card .wish{margin-top:12px;font-style:italic}
.card .card-ar .wish{font-style:normal;color:var(--plum);margin-top:8px}
.card-map{display:inline-block;margin-top:8px;color:var(--plum);font:700 .95rem Mulish,Almarai,sans-serif;text-underline-offset:5px}
.scroll-hint{position:absolute;z-index:5;inset:auto 16px 4vh;text-align:center;font-weight:700;color:var(--plum);pointer-events:none}

/* ---------- Compte à rebours ---------- */
.count{position:relative;overflow:hidden;background:var(--night);color:#fff;padding:14vh 24px;text-align:center}
.count h2{color:var(--gold-light)}
.count>:not(.night){position:relative}
.numbers{max-width:900px;margin:44px auto 0;display:grid;grid-template-columns:repeat(4,1fr);gap:28px 12px}
.numbers strong{display:block;font:400 clamp(3.2rem,9vw,6.4rem)/1.1 var(--serif);font-variant-numeric:lining-nums tabular-nums}
@media(max-width:560px){.numbers{grid-template-columns:1fr 1fr}}

/* ---------- Lieu ---------- */
.venue{display:grid;grid-template-columns:minmax(300px,2fr) 3fr;min-height:80vh;background:#fff}
.venue-text{align-self:center;padding:60px clamp(24px,5vw,80px)}
.place{margin-top:18px;font-size:1.4rem;font-weight:700}
.venue iframe{width:100%;height:100%;min-height:420px;border:0;background:#efe3da}
@media(max-width:800px){.venue{grid-template-columns:1fr}}

/* ---------- Fin ---------- */
.bye{position:relative;overflow:hidden;min-height:100vh;display:grid;place-content:center;justify-items:center;padding:80px 24px;text-align:center;color:#fff;background:#32092a}
.bye>img{object-position:26%;position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.bye::after{content:'';position:absolute;inset:0;background:#32092aa6}
.bye>:not(img){position:relative;z-index:1}
.bye-text{max-width:15em;margin-bottom:18px;font:400 clamp(2rem,6vw,3.8rem)/1.25 var(--serif);text-wrap:balance}

.js .rise{opacity:0;transform:translateY(36px);transition:opacity .9s,transform .9s cubic-bezier(.2,.7,.2,1)}
.js .rise.in{opacity:1;transform:none}
.error{position:fixed;inset:0;z-index:20;display:grid;place-content:center;padding:30px;background:#fff;text-align:center;white-space:pre-line}
@media(prefers-reduced-motion:reduce){
  *{transition:none!important;animation:none!important}
  #gate{transform:none}
  .js .rise{opacity:1;transform:none}
  .post{height:auto}.stage{position:static;height:auto;padding:60px 0}
  .env,.scroll-hint{display:none}.card-clip{position:static}.card{position:static;margin:auto}
}
