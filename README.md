
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Our Family | Official Website</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #050505;
    color: white;
    font-family: Arial, sans-serif;
}

/* NAVIGATION */

header {
    height: 72px;
    background: #050505;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 9%;
    position: sticky;
    top: 0;
    z-index: 10;
    border-bottom: 1px solid #222;
}

.logo {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 17px;
    font-weight: bold;
    letter-spacing: 1px;
}

.logo img {
    width: 42px;
    height: 42px;
    object-fit: contain;
}

nav {
    display: flex;
    gap: 35px;
}

nav a {
    color: #ddd;
    text-decoration: none;
    font-size: 12px;
    letter-spacing: 1px;
    transition: 0.3s;
}

nav a:hover {
    color: white;
}

/* HERO */

.hero {
    min-height: 560px;
    position: relative;
    display: flex;
    align-items: center;
    padding: 60px 10%;
    background:
    linear-gradient(90deg, rgba(0,0,0,.85),
    rgba(0,0,0,.25)),
    linear-gradient(0deg, #050505, transparent 45%),
    url("YOUR-BACKGROUND-IMAGE-URL") center/cover;
}

.hero-content {
    max-width: 600px;
    position: relative;
    z-index: 1;
}

.hero h1 {
    font-size: clamp(38px, 6vw, 65px);
    letter-spacing: 3px;
    margin-bottom: 18px;
    text-transform: uppercase;
}

.hero p {
    color: #ccc;
    line-height: 1.8;
    max-width: 450px;
    font-size: 14px;
}

.hero-button {
    display: inline-block;
    margin-top: 28px;
    padding: 15px 30px;
    background: white;
    color: black;
    text-decoration: none;
    font-size: 12px;
    font-weight: bold;
    letter-spacing: 1px;
    transition: .3s;
}

.hero-button:hover {
    background: #bdbdbd;
    transform: translateY(-3px);
}

/* FEATURED GAME */

.featured {
    padding: 65px 10%;
    display: grid;
    grid-template-columns: 1.1fr 1fr;
    align-items: center;
    gap: 45px;
}

.featured img {
    width: 100%;
    height: 300px;
    object-fit: cover;
    border-radius: 5px;
}

.featured h2 {
    font-size: 28px;
    margin-bottom: 15px;
}

.featured p {
    color: #aaa;
    line-height: 1.8;
    font-size: 14px;
}

.play-button {
    display: inline-block;
    margin-top: 22px;
    padding: 13px 35px;
    background: #315eea;
    color: white;
    text-decoration: none;
    font-weight: bold;
    font-size: 13px;
    border-radius: 4px;
    transition: .3s;
}

.play-button:hover {
    background: #5279ff;
    transform: translateY(-3px);
}

/* GAMES */

.games {
    padding: 80px 10%;
    background: #0a0a0a;
}

.section-title {
    font-size: 27px;
    margin-bottom: 12px;
    letter-spacing: 2px;
}

.section-description {
    color: #888;
    font-size: 13px;
    margin-bottom: 35px;
}

.game-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

.game-card {
    background: #151515;
    border: 1px solid #252525;
    transition: .3s;
    overflow: hidden;
}

.game-card:hover {
    transform: translateY(-6px);
    border-color: #555;
}

.game-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.game-info {
    padding: 20px;
}

.game-info h3 {
    font-size: 17px;
    margin-bottom: 10px;
}

.game-info p {
    color: #999;
    font-size: 12px;
    line-height: 1.6;
}

.game-link {
    display: inline-block;
    margin-top: 18px;
    color: white;
    text-decoration: none;
    font-size: 12px;
    border-bottom: 1px solid white;
    padding-bottom: 5px;
}

/* CONTACT */

.contact {
    padding: 85px 20px;
    display: flex;
    justify-content: center;
}

.contact-box {
    width: 100%;
    max-width: 480px;
    background: #0c1b31;
    padding: 38px;
    border-radius: 12px;
}

.contact-box h2 {
    text-align: center;
    margin-bottom: 30px;
}

.contact-box label {
    display: block;
    font-size: 12px;
    margin-bottom: 8px;
    margin-top: 17px;
}

.contact-box input,
.contact-box textarea {
    width: 100%;
    border: none;
    outline: none;
    padding: 13px;
    border-radius: 9px;
    font-family: Arial;
    background: #fff;
    color: #111;
}

.contact-box textarea {
    height: 115px;
    resize: vertical;
}

.contact-box button {
    margin-top: 22px;
    padding: 13px 30px;
    border: none;
    border-radius: 30px;
    background: white;
    color: black;
    font-weight: bold;
    cursor: pointer;
    transition: .3s;
}

.contact-box button:hover {
    background: #ccc;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 35px;
    background: #050505;
    border-top: 1px solid #222;
    color: #777;
    font-size: 11px;
}

.socials {
    margin-bottom: 20px;
}

.socials a {
    color: white;
    text-decoration: none;
    margin: 0 12px;
}

/* MOBILE */

@media(max-width: 750px) {
    header {
        padding: 0 5%;
    }

    nav {
        gap: 12px;
    }

    nav a {
        font-size: 10px;
    }

    .logo {
        font-size: 11px;
    }

    .hero {
        min-height: 480px;
        padding: 40px 7%;
    }

    .featured {
        grid-template-columns: 1fr;
        padding: 45px 7%;
    }

    .game-grid {
        grid-template-columns: 1fr;
    }

    .games {
        padding: 55px 7%;
    }

    .contact-box {
        padding: 25px;
    }
}
</style>
</head>

<body>

<!-- HEADER -->

<header>
    <div class="logo">
        <img src="YOUR-LOGO-IMAGE-URL" alt="Group Logo">
        <span>YOUR GROUP NAME</span>
    </div>

    <nav>
        <a href="#home">HOME</a>
        <a href="#games">GAMES</a>
        <a href="#contact">CONTACT</a>
    </nav>
</header>

<!-- HOMEPAGE -->

<section class="hero" id="home">
    <div class="hero-content">
        <h1>Welcome.</h1>
        <p>
            Welcome to our official website.
            Discover our experiences, explore our
            creations, and become part of our world.
        </p>

        <a href="#games" class="hero-button">
            EXPLORE OUR GAMES
        </a>
    </div>
</section>

<!-- FEATURED GAME -->

<section class="featured">

    <img src="YOUR-FEATURED-GAME-IMAGE" alt="Featured game">

    <div>
        <h2>Featured Experience</h2>

        <p>
            Discover one of our latest Roblox experiences.
            Explore the environment, meet other players,
            and experience what we have created.
        </p>

        <a href="YOUR-ROBLOX-GAME-LINK"
           class="play-button" target="_blank">
            ▶ PLAY NOW
        </a>
    </div>

</section>

<!-- ALL GAMES -->

<section class="games" id="games">

    <h2 class="section-title">OUR EXPERIENCES</h2>

    <p class="section-description">
        Explore the games and projects created by our group.
    </p>

    <div class="game-grid">

        <!-- GAME 1 -->
        <div class="game-card">
            <img src="GAME-1-IMAGE-URL" alt="Game 1">

            <div class="game-info">
                <h3>Game One</h3>
                <p>
                    Discover our first Roblox experience.
                </p>

                <a href="GAME-1-ROBLOX-LINK"
                   class="game-link" target="_blank">
                    PLAY EXPERIENCE →
                </a>
            </div>
        </div>

        <!-- GAME 2 -->
        <div class="game-card">
            <img src="GAME-2-IMAGE-URL" alt="Game 2">

            <div class="game-info">
                <h3>Game Two</h3>
                <p>
                    Explore another world created by our team.
                </p>

                <a href="GAME-2-ROBLOX-LINK"
                   class="game-link" target="_blank">
                    PLAY EXPERIENCE →
                </a>
            </div>
        </div>

        <!-- GAME 3 -->
        <div class="game-card">
            <img src="GAME-3-IMAGE-URL" alt="Game 3">

            <div class="game-info">
                <h3>Game Three</h3>
                <p>
                    Discover more of our Roblox creations.
                </p>

                <a href="GAME-3-ROBLOX-LINK"
                   class="game-link" target="_blank">
                    PLAY EXPERIENCE →
                </a>
            </div>
        </div>

    </div>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">

    <div class="contact-box">

        <h2>Contact Us</h2>

        <form action="https://formsubmit.co/indiantaco19@gmail.com"
              method="POST">

            <input type="hidden" name="_subject"
                   value="New Website Contact Message">

            <label>Name</label>
            <input type="text" name="name"
                   placeholder="Your name" required>

            <label>Email *</label>
            <input type="email" name="email"
                   placeholder="Your email address" required>

            <label>Write a message</label>
            <textarea name="message"
                      placeholder="Write your message..."
                      required></textarea>

            <button type="submit">Submit</button>

        </form>

    </div>

</section>

<!-- FOOTER -->

<footer>

    <div class="socials">
        <a href="YOUR-YOUTUBE-LINK">YOUTUBE</a>
        <a href="YOUR-DISCORD-LINK">DISCORD</a>
        <a href="YOUR-ROBLOX-GROUP-LINK">ROBLOX</a>
    </div>

    <p>© 2026 YOUR GROUP NAME. All Rights Reserved.</p>

</footer>

</body>
</html>
