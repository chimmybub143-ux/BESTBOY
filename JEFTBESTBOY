
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#030b1c">
<meta name="description" content="A little corner of the internet dedicated to reminding you how amazing you are. Padayon, Future Engineer!">
<title>JEFTYMAZING ⚡</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;500;600;700;800&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --navy: #030b1c;
    --deep-blue: #061a38;
    --blue: #078bff;
    --cyan: #54d5ff;
    --light-blue: #b9e9ff;
    --white: #f5faff;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    min-height: 100vh;
    overflow-x: hidden;
    background: var(--navy);
    color: var(--white);
    font-family: 'Poppins', sans-serif;
    position: relative;
    isolation: isolate;
}

/* BACKGROUND EFFECTS */

.background {
    position: fixed;
    inset: 0;
    z-index: -2;
    overflow: hidden;
    pointer-events: none;
    background:
        radial-gradient(ellipse at 15% 15%, rgba(0, 91, 210, .25), transparent 45%),
        radial-gradient(ellipse at 85% 75%, rgba(0, 174, 255, .16), transparent 45%),
        linear-gradient(145deg, #020817, #061a38 55%, #020817);
}

.grid {
    position: absolute;
    inset: 0;
    background-image:
        linear-gradient(rgba(42, 149, 255, .055) 1px, transparent 1px),
        linear-gradient(90deg, rgba(42, 149, 255, .055) 1px, transparent 1px);
    background-size: 45px 45px;
    mask-image: linear-gradient(to bottom, black, transparent 90%);
}

.glow {
    position: absolute;
    border-radius: 50%;
    filter: blur(100px);
    opacity: .35;
    animation: float 9s ease-in-out infinite alternate;
}

.glow.one {
    width: 300px;
    height: 300px;
    background: #006eff;
    top: -150px;
    left: -100px;
}

.glow.two {
    width: 320px;
    height: 320px;
    background: #007bdb;
    bottom: -170px;
    right: -100px;
    animation-delay: -4s;
}

@keyframes float {
    from { transform: translate(0, 0); }
    to { transform: translate(35px, 45px); }
}

/* ELECTRIC DECORATIONS */

.electric-line {
    position: absolute;
    width: 2px;
    height: 130px;
    background: linear-gradient(transparent, var(--cyan), transparent);
    opacity: .6;
    filter: drop-shadow(0 0 7px var(--blue));
}

.line-left {
    top: 15%;
    left: 5%;
    transform: rotate(35deg);
}

.line-right {
    bottom: 12%;
    right: 6%;
    transform: rotate(-35deg);
}

.spark {
    position: absolute;
    color: var(--cyan);
    text-shadow: 0 0 12px var(--blue);
    animation: blink 2s infinite alternate;
}

.spark.one {
    top: 18%;
    right: 12%;
}

.spark.two {
    bottom: 22%;
    left: 9%;
    animation-delay: .8s;
}

@keyframes blink {
    from { opacity: .25; transform: scale(.8); }
    to { opacity: 1; transform: scale(1.3); }
}

/* HEADER */

header {
    text-align: center;
    padding: 65px 20px 20px;
}

.eyebrow {
    color: var(--cyan);
    font-size: 10px;
    font-weight: 500;
    letter-spacing: 5px;
    text-transform: uppercase;
}

.logo {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(36px, 8vw, 76px);
    font-weight: 800;
    letter-spacing: 3px;
    margin: 22px 0 12px;
    color: #ffffff;
    text-shadow:
        0 0 10px #008cff,
        0 0 25px #008cff,
        0 0 55px rgba(0, 119, 255, .7);
}

.subtitle {
    color: #a7d9ff;
    font-size: 12px;
    letter-spacing: 3px;
}

/* MAIN CONTENT */

main {
    width: min(100% - 32px, 850px);
    margin: 0 auto;
    padding-bottom: 25px;
}

.hero-heart {
    text-align: center;
    padding: 32px 0 25px;
}

.heart {
    display: inline-block;
    font-size: 76px;
    filter: drop-shadow(0 0 15px #008dff);
    animation: heartbeat 1.7s ease-in-out infinite;
}

@keyframes heartbeat {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.12); }
}

.hero-label {
    margin-top: 15px;
    color: var(--cyan);
    font-family: 'Orbitron', sans-serif;
    font-size: 12px;
    letter-spacing: 3px;
}

/* GLASS CARDS */

.card {
    position: relative;
    padding: 40px 35px;
    margin: 24px 0;
    background: linear-gradient(
        145deg,
        rgba(11, 48, 94, .82),
        rgba(3, 19, 46, .9)
    );
    border: 1px solid rgba(67, 176, 255, .38);
    border-radius: 22px;
    box-shadow:
        0 0 30px rgba(0, 119, 255, .13),
        inset 0 0 25px rgba(0, 142, 255, .04);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    overflow: hidden;
}

.card::before {
    content: "";
    position: absolute;
    top: 0;
    left: 15%;
    width: 70%;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--cyan), transparent);
    box-shadow: 0 0 12px var(--cyan);
}

.card-heading {
    font-family: 'Orbitron', sans-serif;
    color: var(--cyan);
    text-align: center;
    font-size: clamp(17px, 3vw, 22px);
    line-height: 1.6;
    letter-spacing: 2px;
}

.divider {
    width: 75px;
    height: 2px;
    margin: 24px auto;
    background: var(--cyan);
    box-shadow: 0 0 12px var(--blue);
}

.message {
    max-width: 650px;
    margin: auto;
    color: #d6eaff;
    text-align: center;
    font-size: 14px;
    font-weight: 300;
    line-height: 2.1;
}

.message strong {
    color: var(--cyan);
    font-weight: 600;
}

.highlight {
    color: #7ddaff;
    text-shadow: 0 0 10px rgba(0, 153, 255, .4);
}

.engineer {
    color: var(--cyan);
    font-family: 'Orbitron', sans-serif;
    font-size: 13px;
    text-align: center;
    line-height: 1.8;
    letter-spacing: 2px;
    text-shadow: 0 0 12px var(--blue);
}

/* MOTIVATIONAL QUOTES */

.quote-card {
    padding: 28px 25px;
    margin: 20px 0;
    text-align: center;
    border: 1px solid rgba(63, 157, 255, .28);
    border-radius: 18px;
    background: rgba(3, 31, 70, .6);
    box-shadow: 0 0 25px rgba(0, 114, 255, .08);
}

.quote-icon {
    font-size: 25px;
    margin-bottom: 14px;
}

.quote-text {
    color: #cce7ff;
    font-size: 14px;
    line-height: 2;
    font-style: italic;
}

.quote-author {
    color: var(--cyan);
    margin-top: 15px;
    font-size: 10px;
    letter-spacing: 3px;
}

/* BUTTON */

.motivation-button {
    display: inline-block;
    margin-top: 24px;
    border: 1px solid rgba(136, 220, 255, .6);
    border-radius: 50px;
    padding: 14px 25px;
    background: linear-gradient(90deg, #006dff, #00bfff);
    color: white;
    font-family: 'Poppins', sans-serif;
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 1px;
    cursor: pointer;
    box-shadow: 0 0 20px rgba(0, 145, 255, .35);
    transition: transform .25s ease, box-shadow .25s ease;
}

.motivation-button:hover {
    transform: translateY(-3px);
    box-shadow: 0 0 30px rgba(0, 178, 255, .7);
}

.motivation-button:focus-visible {
    outline: 3px solid white;
    outline-offset: 5px;
}

.button-area {
    text-align: center;
}

#encouragement {
    min-height: 65px;
    max-width: 550px;
    margin: 22px auto 0;
    color: #8edcff;
    font-size: 13px;
    line-height: 1.9;
    text-align: center;
    transition: opacity .3s ease;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 35px 15px 45px;
    color: #789fc7;
    font-size: 10px;
    letter-spacing: 2px;
    line-height: 2.3;
}

footer .footer-heart {
    color: #59caff;
}

/* MOBILE RESPONSIVENESS */

@media (max-width: 600px) {
    header {
        padding-top: 50px;
    }

    .logo {
        letter-spacing: 1px;
    }

    .subtitle {
        font-size: 9px;
        letter-spacing: 2px;
        line-height: 1.9;
    }

    .eyebrow {
        font-size: 9px;
        letter-spacing: 3px;
    }

    .hero-heart {
        padding-top: 25px;
    }

    .heart {
        font-size: 65px;
    }

    .hero-label {
        font-size: 10px;
        letter-spacing: 1.5px;
    }

    .card {
        padding: 32px 21px;
        border-radius: 18px;
    }

    .message {
        font-size: 13px;
        line-height: 2;
    }

    .quote-card {
        padding: 24px 19px;
    }

    .quote-text {
        font-size: 13px;
    }

    .engineer {
        font-size: 11px;
        letter-spacing: 1.5px;
    }
}

/* ACCESSIBILITY */

@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        scroll-behavior: auto !important;
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: .01ms !important;
    }
}
</style>
</head>

<body>

<!-- BACKGROUND -->
<div class="background" aria-hidden="true">
    <div class="grid"></div>
    <div class="glow one"></div>
    <div class="glow two"></div>
    <div class="electric-line line-left"></div>
    <div class="electric-line line-right"></div>
    <div class="spark one">✦</div>
    <div class="spark two">✧</div>
</div>

<!-- HEADER -->
<header>
    <p class="eyebrow">A little something for someone amazing</p>

    <h1 class="logo">JEFTYMAZING</h1>

    <p class="subtitle">
        BUILT WITH ADMIRATION & A LITTLE ELECTRICITY
    </p>
</header>

<main>

    <!-- HEART -->
    <section class="hero-heart">
        <div class="heart" aria-hidden="true">💙</div>
        <p class="hero-label">
            ⚡ A MAN OF GREAT POTENTIAL ⚡
        </p>
    </section>

    <!-- MAIN DEDICATION -->
    <section class="card">

        <h2 class="card-heading">
            TO THE FUTURE ENGINEER
        </h2>

        <div class="divider"></div>

        <div class="message">

            Some people are amazing not because they
            have everything figured out, but because
            they keep showing up, keep learning, and
            never stop dreaming.

            <br><br>

            A good man is defined not only by what he
            achieves, but also by the character he
            carries, the kindness he gives, and the
            courage he shows even when life gets hard.

            <br><br>

            There will be difficult days, sleepless
            nights, challenging problems, and moments
            when everything feels uncertain.

            <br><br>

            But remember, every great engineer once
            started with a dream, a little courage,
            and the determination to make it happen.

            <br><br>

            So keep believing in yourself.
            Keep learning. Keep building.
            Keep becoming the person you aspire to be.

            <br><br>

            <strong class="highlight">
                Never underestimate how amazing you are,
                how much you are capable of,
                and how far your potential can take you.
            </strong>

        </div>

        <div class="divider"></div>

        <p class="engineer">
            ⚡ PADAYON, FUTURE ENGINEER! ⚡
        </p>

    </section>

    <!-- QUOTE ONE -->
    <section class="quote-card">

        <div class="quote-icon">⚡</div>

        <p class="quote-text">
            "You don't have to be the best today.
            You just have to be better than yesterday.
            One step, one lesson, and one achievement
            at a time. Your dreams are worth the hard work."
        </p>

        <p class="quote-author">KEEP MOVING FORWARD</p>

    </section>

    <!-- QUOTE TWO -->
    <section class="quote-card">

        <div class="quote-icon">💙</div>

        <p class="quote-text">
            "Dili tanan adlaw sayon, pero ayaw gyud undang.
            When things get difficult, remember why you
            started. Your future self will be proud
            that you never gave up."
        </p>

        <p class="quote-author">ONE DAY AT A TIME</p>

    </section>

    <!-- FINAL REMINDER -->
    <section class="card">

        <div class="heart" aria-hidden="true">♡</div>

        <h2 class="card-heading">
            A LITTLE REMINDER
        </h2>

        <div class="divider"></div>

        <p class="message">

            You are capable of more than you think.
            You are doing better than you realize.

            <br><br>

            Take your time. Trust your journey.
            Rest when you need to, but never lose sight
            of the dreams that make you excited for tomorrow.

            <br><br>

            <strong class="highlight">
                The world is waiting for what you'll build.
            </strong>

        </p>

        <div class="button-area">

            <button
                class="motivation-button"
                id="quoteButton"
                type="button"
            >
                A LITTLE MOTIVATION ⚡
            </button>

            <p id="encouragement" aria-live="polite">
                Whenever you need a reminder,
                here's one waiting for you. 💙
            </p>

        </div>

    </section>

</main>

<!-- FOOTER -->
<footer>

    <p>JEFTYMAZING © 2026</p>

    <p class="footer-heart">
        MADE WITH ADMIRATION 💙
    </p>

    <p>
        DREAM BIG. BUILD BIGGER. NEVER GIVE UP.
    </p>

    <p>⚡ ENDLESS POSSIBILITIES AHEAD ⚡</p>

</footer>

<script>
const quotes = [
    "Padayon lang. Your hard work will eventually turn into something beautiful. 💙",

    "One day, you'll look back and realize that every struggle was preparing you for something greater. ⚡",

    "Future Engineer, ayaw kawad-i ug pagtuo sa imong kaugalingon. Kaya nimo! 💙",

    "Small progress is still progress. Keep going, even when nobody sees your effort.",

    "You were not made to give up on your dreams. Keep building your future, one day at a time. ⚡",

    "Someday, the title Engineer will be beside your name. Until then, keep working for it. 💙",

    "Rest when you need to, but never forget the dreams you're working towards.",

    "You don't need to have everything figured out. Just keep learning, growing, and believing.",

    "Dili kinahanglan perpekto ka kada adlaw. Ang importante, wala ka niundang. Padayon! 💙",

    "Your dream deserves your patience, your effort, and your courage. Keep going!"
];

let currentQuote = -1;

const quoteButton = document.getElementById("quoteButton");
const encouragement = document.getElementById("encouragement");

quoteButton.addEventListener("click", function () {

    currentQuote = (currentQuote + 1) % quotes.length;

    encouragement.style.opacity = "0";

    setTimeout(function () {
        encouragement.textContent = quotes[currentQuote];
        encouragement.style.opacity = "1";
    }, 200);

});

</script>

</body>
</html>
