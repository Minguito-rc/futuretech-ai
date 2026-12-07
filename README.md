# futuretech-ai
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FutureTech AI | The Future Starts Here</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<style>
:root{
    --bg:#050816;
    --bg2:#0b1024;
    --primary:#00c8ff;
    --secondary:#4d6bff;
    --text:#ffffff;
    --gray:#a9b3c7;
    --card:#111933;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

html{
    scroll-behavior:smooth;
}

body{
    background:var(--bg);
    color:var(--text);
    overflow-x:hidden;
}

header{
    position:fixed;
    width:100%;
    top:0;
    z-index:1000;
    backdrop-filter:blur(12px);
    background:rgba(5,8,22,.85);
    border-bottom:1px solid rgba(255,255,255,.08);
}

.navbar{
    max-width:1400px;
    margin:auto;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px;
}

.logo{
    font-size:1.7rem;
    font-weight:700;
    color:var(--primary);
}

.logo span{
    color:white;
}

nav a{
    color:white;
    text-decoration:none;
    margin-left:25px;
    transition:.3s;
}

nav a:hover{
    color:var(--primary);
}

.hero{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:120px 20px;
    background:
    radial-gradient(circle at top left,#00c8ff33,transparent 40%),
    radial-gradient(circle at bottom right,#4d6bff33,transparent 40%),
    var(--bg);
}

.hero-content{
    max-width:900px;
}

.hero h1{
    font-size:4.5rem;
    line-height:1.1;
    margin-bottom:20px;
}

.hero h1 span{
    color:var(--primary);
}

.hero p{
    color:var(--gray);
    font-size:1.25rem;
    margin-bottom:35px;
}

.buttons{
    display:flex;
    gap:20px;
    justify-content:center;
    flex-wrap:wrap;
}

.btn{
    padding:15px 35px;
    border-radius:50px;
    text-decoration:none;
    font-weight:bold;
    transition:.3s;
}

.primary{
    background:linear-gradient(45deg,var(--primary),var(--secondary));
    color:white;
}

.secondary{
    border:2px solid var(--primary);
    color:white;
}

.btn:hover{
    transform:translateY(-4px);
}

.stats{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:30px;
    max-width:1200px;
    margin:80px auto;
    padding:0 20px;
}

.stat-card{
    background:var(--card);
    padding:35px;
    text-align:center;
    border-radius:20px;
}

.stat-card h2{
    color:var(--primary);
    font-size:2.5rem;
}

section{
    padding:100px 20px;
}

.container{
    max-width:1300px;
    margin:auto;
}

.section-title{
    text-align:center;
    margin-bottom:60px;
}

.section-title h2{
    font-size:3rem;
    margin-bottom:15px;
}

.section-title p{
    color:var(--gray);
}

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:30px;
}

.service{
    background:var(--card);
    padding:35px;
    border-radius:20px;
    transition:.3s;
}

.service:hover{
    transform:translateY(-10px);
    border:1px solid var(--primary);
}

.service h3{
    margin:20px 0;
    color:var(--primary);
}

.about{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:60px;
    align-items:center;
}

.about img{
    width:100%;
    border-radius:25px;
}

.about p{
    color:var(--gray);
    line-height:1.8;
}

.testimonials{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:30px;
}

.testimonial{
    background:var(--card);
    padding:30px;
    border-radius:20px;
}

.testimonial p{
    color:var(--gray);
    margin-bottom:15px;
}

.cta{
    text-align:center;
    background:linear-gradient(
    135deg,
    rgba(0,200,255,.2),
    rgba(77,107,255,.2));
    border-radius:30px;
    padding:80px 30px;
}

.cta h2{
    font-size:3rem;
    margin-bottom:20px;
}

footer{
    background:#03050f;
    text-align:center;
    padding:40px 20px;
    color:var(--gray);
}

@media(max-width:900px){

.hero h1{
    font-size:3rem;
}

.about{
    grid-template-columns:1fr;
}

nav{
    display:none;
}

}
</style>
</head>
<body>

<header>
<div class="navbar">
<div class="logo">FutureTech <span>AI</span></div>

<nav>
<a href="#about">About</a>
<a href="#services">Services</a>
<a href="#innovation">Innovation</a>
<a href="#reviews">Reviews</a>
<a href="#contact">Contact</a>
</nav>
</div>
</header>

<section class="hero">

<div class="hero-content">

<h1>The Future of <span>Artificial Intelligence</span></h1>

<p>
Empowering businesses, students and innovators through
cutting-edge AI solutions and advanced technology.
</p>

<div class="buttons">

<a href="#services" class="btn primary">
Explore Services
</a>

<a href="#about" class="btn secondary">
Learn More
</a>

</div>

</div>
</section>

<div class="stats">

<div class="stat-card">
<h2>100+</h2>
<p>AI Tools Reviewed</p>
</div>

<div class="stat-card">
<h2>24/7</h2>
<p>Technology Content</p>
</div>

<div class="stat-card">
<h2>5000+</h2>
<p>Future Visitors Goal</p>
</div>

<div class="stat-card">
<h2>∞</h2>
<p>Innovation Potential</p>
</div>

</div>

<section id="about">

<div class="container">

<div class="section-title">
<h2>About FutureTech AI</h2>
<p>Building Tomorrow's Technology Today</p>
</div>

<div class="about">

<div>
<img src="https://images.unsplash.com/photo-1677442136019-21780ecad995?w=1200" alt="">
</div>

<div>
<p>
FutureTech AI is a visionary technology platform dedicated to
making Artificial Intelligence understandable and accessible.
Our mission is to educate, innovate and help shape a future
where AI empowers everyone.
</p>

<br>

<p>
Any revenue generated is reinvested into improving our
technology, expanding educational resources and creating new
AI-powered solutions.
</p>

</div>

</div>
</div>
</section>

<section id="services">

<div class="container">

<div class="section-title">
<h2>Our Services</h2>
<p>Powering the next generation of innovation</p>
</div>

<div class="services">

<div class="service">
<h3>AI Education</h3>
<p>
Simple explanations and learning resources for students and
beginners.
</p>
</div>

<div class="service">
<h3>AI Consulting</h3>
<p>
Helping people and businesses understand how AI can improve
their future.
</p>
</div>

<div class="service">
<h3>Technology News</h3>
<p>
Latest insights, innovations, breakthroughs and emerging
technology.
</p>
</div>

<div class="service">
<h3>Website Development</h3>
<p>
Professional websites enhanced with AI and automation tools.
</p>
</div>

<div class="service">
<h3>Productivity Tools</h3>
<p>
Discover AI tools that boost efficiency and creativity.
</p>
</div>

<div class="service">
<h3>Future Research</h3>
<p>
Exploring future technologies and their impact on society.
</p>
</div>

</div>

</div>

</section>

<section id="innovation">

<div class="container">

<div class="cta">

<h2>Innovation Never Stops</h2>

<p>
Join FutureTech AI and discover how Artificial Intelligence
is transforming our world.
</p>

<br>

<a href="#" class="btn primary">
Join Our Journey
</a>

</div>

</div>

</section>

<section id="reviews">

<div class="container">

<div class="section-title">
<h2>Testimonials</h2>
<p>What people could say about FutureTech AI</p>
</div>

<div class="testimonials">

<div class="testimonial">
<p>
"An incredible platform for understanding AI in a simple
and practical way."
</p>
<strong>Technology Enthusiast</strong>
</div>

<div class="testimonial">
<p>
"FutureTech AI makes complex technology easy to understand."
</p>
<strong>Student</strong>
</div>

<div class="testimonial">
<p>
"A futuristic vision with huge potential."
</p>
<strong>Business Owner</strong>
</div>

</div>

</div>

</section>

<section id="contact">

<div class="container">

<div class="section-title">
<h2>Get In Touch</h2>
<p>Let's build the future together</p>
</div>

<div class="cta">

<h3>Email</h3>
<p>contact@futuretechai.com</p>

<br>

<a href="mailto:contact@futuretechai.com"
class="btn primary">
Send Email
</a>

</div>

</div>

</section>

<footer>

<h3>FutureTech AI</h3>

<br>

<p>
© 2026 FutureTech AI. All Rights Reserved.
</p>

</footer>

</body>
</html>
