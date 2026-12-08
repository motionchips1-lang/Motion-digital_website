
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="Motion Digital & Accounts Services in Mutare, Zimbabwe. Document support, CV services, research guidance, bookkeeping and business administration.">
<meta name="theme-color" content="#0b1b35">
<title>Motion Digital & Accounts Services | Mutare, Zimbabwe</title>

<style>
:root{
--navy:#0b1b35;
--navy2:#142b4e;
--gold:#d6ad55;
--cream:#f7f8fb;
--ink:#17243a;
--muted:#64748b;
--white:#fff
}

*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
margin:0;
font-family:Arial,Helvetica,sans-serif;
color:var(--ink);
line-height:1.6;
background:#fff
}

a{color:inherit;text-decoration:none}
.container{width:min(1120px,92%);margin:auto}

header{
background:var(--navy);
color:#fff;
position:sticky;
top:0;
z-index:20;
box-shadow:0 4px 18px #07132630
}

.nav{
display:flex;
align-items:center;
justify-content:space-between;
gap:18px;
min-height:76px
}

.brand{
display:flex;
align-items:center;
gap:12px;
font-weight:800;
letter-spacing:.2px
}

.logo{
width:45px;
height:45px;
border:2px solid var(--gold);
border-radius:12px;
display:grid;
place-items:center;
color:var(--gold);
font-size:25px;
font-weight:900
}

.brand small{
display:block;
color:#d8e0ed;
font-size:11px;
font-weight:500;
letter-spacing:1.1px
}

nav{display:flex;gap:22px;align-items:center;font-size:14px}
nav a:hover{color:var(--gold)}

.menu{
display:none;
background:transparent;
border:1px solid #ffffff55;
color:white;
padding:8px 11px;
border-radius:8px
}

.hero{
background:linear-gradient(120deg,#0b1b35 0%,#142b4e 70%,#1b355a 100%);
color:white;
padding:88px 0 82px;
position:relative;
overflow:hidden
}

.hero:after{
content:"M";
position:absolute;
right:7%;
top:-100px;
font-size:440px;
font-weight:900;
color:#ffffff08;
pointer-events:none
}

.hero-grid{
display:grid;
grid-template-columns:1.35fr .65fr;
gap:44px;
align-items:center;
position:relative;
z-index:1
}

.eyebrow{
color:var(--gold);
font-size:13px;
font-weight:800;
letter-spacing:2px;
text-transform:uppercase
}

h1{
font-size:clamp(38px,5.5vw,62px);
line-height:1.08;
margin:15px 0 20px;
max-width:760px
}

.hero p{font-size:18px;color:#dce5f1;max-width:650px}

.actions{display:flex;gap:13px;flex-wrap:wrap;margin-top:28px}

.btn{
display:inline-flex;
align-items:center;
justify-content:center;
padding:13px 20px;
border-radius:9px;
font-weight:800;
font-size:14px;
border:1px solid transparent;
cursor:pointer;
transition:.2s
}

.btn-gold{background:var(--gold);color:#101d31}
.btn-outline{border-color:#ffffff80;color:#fff}
.btn-whatsapp{background:#16834a;color:#fff}
.btn-email{background:#2563eb;color:#fff}
.btn-call{background:#fff;color:var(--navy);border-color:#d8e0e9}

.btn:hover{transform:translateY(-1px);filter:brightness(1.04)}

.hero-card{
background:#ffffff12;
border:1px solid #ffffff30;
border-radius:18px;
padding:26px;
backdrop-filter:blur(4px)
}

.hero-card strong{font-size:21px;color:var(--gold)}
.hero-card p{font-size:15px;margin-bottom:0}

section{padding:72px 0}

.section-head{
text-align:center;
max-width:720px;
margin:0 auto 38px
}

.section-head h2{
font-size:34px;
color:var(--navy);
margin:8px 0
}

.section-head p{color:var(--muted);margin:0}

.kicker{
font-size:12px;
letter-spacing:1.8px;
color:#a47a2e;
font-weight:800;
text-transform:uppercase
}

.grid{
display:grid;
grid-template-columns:repeat(4,1fr);
gap:18px
}

.service{
padding:24px;
border:1px solid #e5eaf1;
border-radius:15px;
background:#fff;
box-shadow:0 8px 24px #0b1b3509
}

.service .ico{
width:43px;
height:43px;
border-radius:12px;
background:#f6edda;
color:#91691f;
display:grid;
place-items:center;
font-size:21px;
margin-bottom:15px
}

.service h3{font-size:18px;color:var(--navy);margin:0 0 8px}
.service p{font-size:14px;color:var(--muted);margin:0}

.about{background:var(--cream)}

.about-grid{
display:grid;
grid-template-columns:1fr 1fr;
gap:45px;
align-items:center
}

.about h2{
font-size:34px;
color:var(--navy);
line-height:1.2
}

.about p{color:#526176}

.ticks{padding:0;list-style:none}
.ticks li{padding:8px 0}
.ticks li:before{
content:"✓";
color:#a47a2e;
font-weight:900;
margin-right:10px
}

.price-grid{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:18px
}

.price-card{
border:1px solid #e4e9f0;
border-radius:15px;
padding:24px
}

.price-card h3{margin:0 0 12px;color:var(--navy)}
.price-card ul{padding-left:18px;color:#526176;font-size:14px}
.price-card li{padding:4px 0}

.note{
background:#fff8e9;
border-left:4px solid var(--gold);
padding:14px 17px;
border-radius:7px;
color:#5d4b2a;
font-size:13px;
margin-top:22px
}

.process{background:var(--navy);color:#fff}
.process .section-head h2{color:#fff}
.process .section-head p{color:#c5d0df}

.steps{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:20px
}

.step{
border:1px solid #ffffff2c;
border-radius:14px;
padding:22px
}

.num{color:var(--gold);font-weight:900;font-size:24px}
.step h3{margin:6px 0}
.step p{color:#c5d0df;font-size:14px;margin:0}

.contact-grid{
display:grid;
grid-template-columns:.9fr 1.1fr;
gap:32px
}

.contact-panel{
background:var(--navy);
color:white;
border-radius:17px;
padding:28px
}

.contact-panel h3{color:var(--gold);margin-top:0}
.contact-panel p{color:#d4deeb}

.contact-line{
padding:10px 0;
border-bottom:1px solid #ffffff22;
font-size:15px;
overflow-wrap:anywhere
}

.contact-line b{
display:block;
color:var(--gold);
font-size:12px;
text-transform:uppercase;
letter-spacing:1px
}

form{display:grid;gap:13px}

label{
font-size:13px;
font-weight:700;
color:var(--navy)
}

input,textarea,select{
width:100%;
padding:13px;
border:1px solid #d8e0e9;
border-radius:8px;
font:inherit;
background:white
}

textarea{min-height:120px;resize:vertical}

.contact-actions{
display:flex;
gap:12px;
flex-wrap:wrap
}

.contact-actions-stacked{
flex-direction:column;
width:100%
}

.contact-actions-stacked .btn{width:100%}

.small{font-size:12px;color:var(--muted)}

.form-status{
padding:12px;
border-radius:8px;
background:#eef6ff;
color:#173b68;
font-size:13px;
display:none
}

footer{
background:#071326;
color:#c5d0df;
padding:25px 0;
font-size:13px
}

footer .foot{
display:flex;
justify-content:space-between;
gap:20px;
flex-wrap:wrap
}

@media(max-width:850px){
.grid{grid-template-columns:repeat(2,1fr)}
.hero-grid,.about-grid,.contact-grid{grid-template-columns:1fr}
.price-grid{grid-template-columns:1fr 1fr}
}

@media(max-width:620px){
.nav{min-height:68px}

nav{
display:none;
position:absolute;
top:68px;
left:0;
right:0;
background:var(--navy);
padding:18px 4%;
flex-direction:column;
align-items:flex-start
}

nav.open{display:flex}
.menu{display:block}
.hero{padding:65px 0}
.hero-card{max-width:440px}
.grid,.price-grid,.steps{grid-template-columns:1fr}
.section-head h2,.about h2{font-size:29px}
section{padding:56px 0}
}
</style>
</head>

<body>

<header>
<div class="container nav">

<a class="brand" href="#home" aria-label="Motion Digital home">
<span class="logo">M</span>
<span>Motion Digital<small>& ACCOUNTS SERVICES</small></span>
</a>

<button class="menu" id="menuBtn" aria-label="Open navigation" aria-expanded="false">
Menu ☰
</button>

<nav id="navLinks">
<a href="#home">Home</a>
<a href="#services">Services</a>
<a href="#about">About</a>
<a href="#prices">Prices</a>
<a href="#contact">Contact</a>
</nav>

</div>
</header>

<main>

<section class="hero" id="home">
<div class="container hero-grid">

<div>
<div class="eyebrow">Professional digital & business support · Mutare, Zimbabwe</div>

<h1>Your documents. Our expertise. Your success.</h1>

<p>
Practical document, research-support, bookkeeping and business administration services to help individuals, students and growing businesses work with confidence.
</p>

<div class="actions">
<a class="btn btn-gold" href="https://wa.me/263788915666?text=Hello%20Motion%20Digital%2C%20I%20would%20like%20to%20enquire%20about%20your%20services." target="_blank" rel="noopener">
Chat on WhatsApp
</a>

<a class="btn btn-outline" href="#services">Explore our services</a>
</div>
</div>

<div class="hero-card">
<strong>Reliable support. Clear communication.</strong>
<p>
From a polished CV to organised business records, we help you present your work professionally and keep your information in order.
</p>
</div>

</div>
</section>

<section id="services">
<div class="container">

<div class="section-head">
<div class="kicker">What we do</div>
<h2>Services designed around your needs</h2>
<p>Choose a service or contact us for a tailored quotation. Final pricing depends on the scope and complexity of the work.</p>
</div>

<div class="grid">

<article class="service">
<div class="ico">▤</div>
<h3>Digital & Documents</h3>
<p>CV preparation and editing, cover letters, typing, proofreading, PDF editing, business profiles, invoices and presentations.</p>
</article>

<article class="service">
<div class="ico">⌕</div>
<h3>Research Support</h3>
<p>Topic development guidance, proposal feedback, research tools, data preparation, analysis guidance, referencing and formatting.</p>
</article>

<article class="service">
<div class="ico">▦</div>
<h3>Accounting & Finance</h3>
<p>Bookkeeping, cashbooks, bank reconciliations, budgets, payroll preparation support and financial reports from supplied records.</p>
</article>

<article class="service">
<div class="ico">▣</div>
<h3>Business & Admin</h3>
<p>Business plans and proposals, quotations, stock trackers, sales and expense spreadsheets, forms and business records.</p>
</article>

</div>
</div>
</section>

<section class="about" id="about">
<div class="container about-grid">

<div>
<div class="kicker">About our business</div>
<h2>Professional support that makes work easier.</h2>

<p>
Motion Digital & Accounts Services is a Mutare-based service business offering practical digital, administrative and accounting support. We focus on clear communication, careful handling of information and work that is organised to meet each client's needs.
</p>

<p><b>Our slogan:</b> Your documents. Our expertise. Your success.</p>
</div>

<div>
<h3 style="color:var(--navy)">Our commitment</h3>

<ul class="ticks">
<li>Professional and confidential handling of client information</li>
<li>Clear quotations before work begins</li>
<li>Careful formatting and attention to detail</li>
<li>Practical support for individuals, students and businesses</li>
<li>Honest timelines and communication</li>
</ul>
</div>

</div>
</section>

<section id="prices">
<div class="container">

<div class="section-head">
<div class="kicker">Indicative starting prices</div>
<h2>Affordable service options</h2>
<p>Prices are in US dollars (USD). These are guide prices, not fixed quotations.</p>
</div>

<div class="price-grid">

<div class="price-card">
<h3>Documents</h3>
<ul>
<li>CV editing — from $1</li>
<li>CV preparation — from $3</li>
<li>Cover letter — from $1</li>
<li>CV + cover letter — from $4</li>
<li>Typing / proofreading — from $1 per page</li>
<li>Invoice or receipt — from $1</li>
<li>Business profile — from $5</li>
</ul>
</div>

<div class="price-card">
<h3>Research support</h3>
<ul>
<li>Topic guidance — from $3</li>
<li>Proposal feedback — from $5</li>
<li>Questionnaire review — from $5</li>
<li>Data entry — from $2</li>
<li>Excel analysis support — from $5</li>
<li>SPSS descriptive analysis support — from $10</li>
<li>Proofreading / formatting — quoted by length</li>
</ul>
</div>

<div class="price-card">
<h3>Accounting & business</h3>
<ul>
<li>Cashbook setup — from $3</li>
<li>Bank reconciliation — from $3</li>
<li>Basic bookkeeping — from $5</li>
<li>Budget preparation — from $5</li>
<li>Cash-flow forecast — from $10</li>
<li>Payroll support — from $5</li>
<li>Business records support — from $20</li>
</ul>
</div>

</div>

<div class="note">
<b>Important:</b> Research services provide guidance, feedback, editing, formatting and analysis support. Clients remain responsible for their own assessed academic work and submitted findings. Accounting services are based on records supplied by the client and do not constitute statutory audit or regulated assurance services.
</div>

<p class="small" style="text-align:center;margin-top:18px">
Ask for a quotation for urgent work, large documents, complex analysis or ongoing monthly support.
</p>

</div>
</section>

<section class="process">
<div class="container">

<div class="section-head">
<div class="kicker">Simple process</div>
<h2>Getting started is easy</h2>
<p>Tell us what you need and we'll guide you through the next steps.</p>
</div>

<div class="steps">

<div class="step">
<div class="num">01</div>
<h3>Send an enquiry</h3>
<p>Contact us on WhatsApp or email and briefly explain the service you need.</p>
</div>

<div class="step">
<div class="num">02</div>
<h3>Receive a quotation</h3>
<p>We'll confirm the scope, price, required information and expected turnaround.</p>
</div>

<div class="step">
<div class="num">03</div>
<h3>We get to work</h3>
<p>Once the details are agreed, we'll complete the service and communicate with you.</p>
</div>

</div>
</div>
</section>

<section id="contact">
<div class="container">

<div class="section-head">
<div class="kicker">Get in touch</div>
<h2>Let's discuss what you need</h2>
<p>We welcome enquiries from Mutare and elsewhere in Zimbabwe.</p>
</div>

<div class="contact-grid">

<div class="contact-panel">

<h3>Motion Digital & Accounts Services</h3>
<p>Your documents. Our expertise. Your success.</p>

<div class="contact-line">
<b>WhatsApp</b>
<a href="https://wa.me/263788915666" target="_blank" rel="noopener">+263 788 915 666</a>
</div>

<div class="contact-line">
<b>Phone calls</b>
<a href="tel:+263789978466">+263 789 978 466</a>
</div>

<div class="contact-line">
<b>Email</b>
<a href="mailto:motionchips1@gmail.com">motionchips1@gmail.com</a>
</div>

<div class="contact-line">
<b>Location</b>
Mutare, Zimbabwe
</div>

<div class="actions">
<a class="btn btn-whatsapp" href="https://wa.me/263788915666" target="_blank" rel="noopener">WhatsApp us</a>
<a class="btn btn-email" href="mailto:motionchips1@gmail.com">Email us</a>
<a class="btn btn-call" href="tel:+263789978466">Call us</a>
</div>

</div>

<div>

<form id="enquiryForm">

<div>
<label for="name">Your name</label>
<input id="name" name="name" autocomplete="name" required placeholder="Enter your name">
</div>

<div>
<label for="service">Service you are interested in</label>
<select id="service" name="service">
<option>CV / document services</option>
<option>Research support</option>
<option>Accounting / bookkeeping</option>
<option>Business / administration</option>
<option>Other enquiry</option>
</select>
</div>

<div>
<label for="message">How can we help?</label>
<textarea id="message" name="message" required placeholder="Briefly describe what you need..."></textarea>
</div>

<div class="contact-actions contact-actions-stacked">

<button class="btn btn-gold" type="button" id="sendCall">
Send enquiry via Direct Call
</button>

<button class="btn btn-gold" type="button" id="sendWhatsApp">
Send enquiry via WhatsApp
</button>

<button class="btn btn-gold" type="button" id="sendEmail">
Send enquiry via Email
</button>

</div>

<div id="formStatus" class="form-status" role="status" aria-live="polite"></div>

<p class="small">
WhatsApp opens a prepared message. Email opens your email app with the enquiry ready to send. Direct Call opens your phone dialler. This website does not store enquiries or send emails automatically.
</p>

</form>

</div>
</div>
</div>
</section>

</main>

<footer>
<div class="container foot">
<span>© <span id="year"></span> Motion Digital & Accounts Services</span>
<span>Mutare, Zimbabwe · Your documents. Our expertise. Your success.</span>
</div>
</footer>

<script>

// MOBILE NAVIGATION

const menuBtn = document.getElementById('menuBtn');
const nav = document.getElementById('navLinks');

menuBtn.addEventListener('click', () => {
const opened = nav.classList.toggle('open');
menuBtn.setAttribute('aria-expanded', String(opened));
});

nav.querySelectorAll('a').forEach(a => {
a.addEventListener('click', () => {
nav.classList.remove('open');
menuBtn.setAttribute('aria-expanded', 'false');
});
});

// AUTOMATIC COPYRIGHT YEAR

document.getElementById('year').textContent = new Date().getFullYear();

// GET CUSTOMER ENQUIRY

function getEnquiry() {

const name = document.getElementById('name').value.trim();
const service = document.getElementById('service').value;
const message = document.getElementById('message').value.trim();
const status = document.getElementById('formStatus');

if (!name || !message) {

status.style.display = 'block';
status.textContent = 'Please enter your name and enquiry before continuing.';

return null;
}

return `Hello Motion Digital & Accounts Services.

My name is ${name}.

I am enquiring about: ${service}.

Details: ${message}`;

}

// WHATSAPP FUNCTION

function whatsappEnquiry(text) {

const url = 'https://wa.me/263788915666?text=' + encodeURIComponent(text);

window.open(url, '_blank');

}

// EMAIL FUNCTION

function emailEnquiry(text) {

const subject = encodeURIComponent('Website enquiry - Motion Digital & Accounts Services');

const body = encodeURIComponent(text);

const url = 'mailto:motionchips1@gmail.com?subject=' + subject + '&body=' + body;

window.location.href = url;

}

// DIRECT CALL BUTTON

document.getElementById('sendCall').addEventListener('click', () => {

const text = getEnquiry();

if (!text) return;

const status = document.getElementById('formStatus');

status.style.display = 'block';

status.textContent = 'Your phone dialler will open. Call us on +263 789 978 466 and explain your enquiry.';

window.location.href = 'tel:+263789978466';

});

// WHATSAPP BUTTON

document.getElementById('sendWhatsApp').addEventListener('click', () => {

const text = getEnquiry();

if (!text) return;

const status = document.getElementById('formStatus');

status.style.display = 'block';

status.textContent = 'Your WhatsApp message is ready. Review it and tap Send in WhatsApp.';

whatsappEnquiry(text);

});

// EMAIL BUTTON

document.getElementById('sendEmail').addEventListener('click', () => {

const text = getEnquiry();

if (!text) return;

const status = document.getElementById('formStatus');

status.style.display = 'block';

status.textContent = 'Your email is ready. Review it and tap Send in your email app.';

emailEnquiry(text);

});

</script>

</body>
</html>
