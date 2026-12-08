<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Michael Mao | Personal Website</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #0b0e14;
    color: #f5f5f5;
    font-family: Arial, Helvetica, sans-serif;
    line-height: 1.7;
}

nav {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 20px 9%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(11,14,20,0.92);
    backdrop-filter: blur(12px);
    z-index: 100;
    border-bottom: 1px solid #242832;
}

.logo {
    font-size: 21px;
    font-weight: bold;
    letter-spacing: 3px;
    color: #d6b675;
}

nav a {
    color: #ddd;
    text-decoration: none;
    margin-left: 25px;
    font-size: 14px;
    transition: 0.3s;
}

nav a:hover {
    color: #d6b675;
}

.hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 120px 12% 80px;
    background:
      radial-gradient(ellipse at 80% 40%, #263044 0%, transparent 50%),
      #0b0e14;
}

.hero-label {
    color: #d6b675;
    letter-spacing: 4px;
    font-size: 13px;
    margin-bottom: 20px;
}

.hero h1 {
    font-size: clamp(55px, 9vw, 105px);
    line-height: 1.05;
    letter-spacing: -4px;
    margin-bottom: 25px;
}

.hero h1 span {
    color: #d6b675;
}

.hero p {
    color: #a6aab4;
    max-width: 600px;
    font-size: 18px;
}

.btn {
    display: inline-block;
    margin-top: 35px;
    padding: 13px 28px;
    border: 1px solid #d6b675;
    color: #d6b675;
    text-decoration: none;
    width: fit-content;
    transition: 0.3s;
}

.btn:hover {
    background: #d6b675;
    color: #0b0e14;
}

section {
    padding: 100px 12%;
}

.section-label {
    color: #d6b675;
    font-size: 12px;
    letter-spacing: 4px;
    margin-bottom: 12px;
}

section h2 {
    font-size: 38px;
    margin-bottom: 30px;
}

.about p {
    color: #a6aab4;
    max-width: 800px;
    font-size: 17px;
}

.divider {
    border: none;
    border-top: 1px solid #242832;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}

.card {
    padding: 30px;
    background: #141923;
    border: 1px solid #242832;
    border-radius: 12px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-6px);
    border-color: #d6b675;
}

.card h3 {
    color: #d6b675;
    margin-bottom: 12px;
}

.card p {
    color: #a6aab4;
    font-size: 14px;
}

.interests {
    background: #10151e;
}

.contact p {
    color: #a6aab4;
}

footer {
    text-align: center;
    padding: 30px;
    color: #737987;
    font-size: 13px;
    border-top: 1px solid #242832;
}

@media(max-width: 650px) {
    nav {
        padding: 16px 5%;
    }

    nav a {
        margin-left: 10px;
        font-size: 11px;
    }

    .hero {
        padding-left: 7%;
        padding-right: 7%;
    }

    section {
        padding: 75px 7%;
    }

    section h2 {
        font-size: 30px;
    }
}
</style>
</head>

<body>

<nav>
    <div class="logo">MICHAEL MAO.</div>
    <div>
        <a href="#about">About</a>
        <a href="#journey">Journey</a>
        <a href="#interests">Interests</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<!-- HOME -->
<header class="hero">
    <div class="hero-label">WELCOME TO MY PERSONAL WEBSITE</div>

    <h1>MICHAEL<br><span>MAO.</span></h1>

    <p>
        Student. Entrepreneurial thinker. Community builder.
        Always curious, always learning, and always looking
        for the next opportunity to grow.
    </p>

    <a href="#about" class="btn">DISCOVER MY STORY →</a>
</header>

<hr class="divider">

<!-- ABOUT -->
<section class="about" id="about">
    <div class="section-label">01 / INTRODUCTION</div>
    <h2>About Me.</h2>

    <p>
        My name is Michael Mao. I am a Chinese international
        student currently studying in the United States.
        Growing up between different cultures has shaped
        the way I see the world and approach new challenges.
        <br><br>
        I am someone who enjoys exploring ideas, meeting
        people, and turning opportunities into meaningful
        experiences. I believe personal growth comes from
        stepping outside of your comfort zone, taking
        initiative, and being willing to try something new.
        <br><br>
        My interests center around business, entrepreneurship,
        leadership, technology, and building connections
        with people from different backgrounds.
    </p>
</section>

<hr class="divider">

<!-- JOURNEY -->
<section id="journey">
    <div class="section-label">02 / MY JOURNEY</div>
    <h2>Experiences & Leadership.</h2>

    <div class="grid">

        <div class="card">
            <h3>Business Club Founder</h3>
            <p>
                Founded my school's first Business Club,
                creating opportunities for students to
                explore entrepreneurship, marketing,
                finance, and business competitions.
            </p>
        </div>

        <div class="card">
            <h3>DECA Chapter</h3>
            <p>
                Helped establish my school's first DECA
                chapter, encouraging students to develop
                business knowledge, communication,
                and leadership skills.
            </p>
        </div>

        <div class="card">
            <h3>Chinese Club Founder</h3>
            <p>
                Created a community where students can
                experience Chinese culture through food,
                traditional activities, and cultural events.
            </p>
        </div>

        <div class="card">
            <h3>Community Volunteer</h3>
            <p>
                Participated in community events and
                supported local small-business vendors
                through communication and event organization.
            </p>
        </div>

    </div>
</section>

<hr class="divider">

<!-- INTERESTS -->
<section class="interests" id="interests">
    <div class="section-label">03 / BEYOND THE CLASSROOM</div>
    <h2>What I Am Passionate About.</h2>

    <div class="grid">

        <div class="card">
            <h3>Business & Entrepreneurship</h3>
            <p>
                Exploring business models, marketing,
                financial markets, and the process of
                building something from an idea.
            </p>
        </div>

        <div class="card">
            <h3>Basketball & Sports</h3>
            <p>
                Staying active, developing discipline,
                challenging myself, and learning the
                importance of teamwork.
            </p>
        </div>

        <div class="card">
            <h3>Music & DJing</h3>
            <p>
                Exploring music, mixing tracks, discovering
                new sounds, and bringing people together
                through music.
            </p>
        </div>

        <div class="card">
            <h3>Culture & Travel</h3>
            <p>
                Discovering new places, experiencing
                different cultures, and connecting
                with people around the world.
            </p>
        </div>

    </div>
</section>

<hr class="divider">

<!-- FUTURE -->
<section>
    <div class="section-label">04 / LOOKING FORWARD</div>
    <h2>Always Moving Forward.</h2>

    <p style="color:#a6aab4; max-width:750px;">
        I am excited about the opportunities ahead.
        My goal is to continue learning, develop a deeper
        understanding of business, build meaningful
        relationships, and eventually create something
        that makes a positive impact.
        <br><br>
        I believe the best opportunities come from
        curiosity, persistence, and the courage to begin.
    </p>
</section>

<hr class="divider">

<!-- CONTACT -->
<section class="contact" id="contact">
    <div class="section-label">05 / GET IN TOUCH</div>
    <h2>Let's Connect.</h2>

    <p>
        Interested in connecting, collaborating,
        or simply having a conversation?
    </p>

    <!-- Replace with your real email -->
    <a href="mailto:YOUR_EMAIL@example.com" class="btn">
        CONTACT ME →
    </a>
</section>

<footer>
    © 2026 MICHAEL MAO. ALL RIGHTS RESERVED.
    <br>
    Built with curiosity and ambition.
</footer>

</body>
</html>
