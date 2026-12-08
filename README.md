
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Monthsary, Darling ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
    background: #fff0f3;
    color: #683b48;
    overflow-x: hidden;
}

button {
    cursor: pointer;
    border: none;
    font-family: inherit;
}

/* PASSWORD SCREEN */
#lockScreen {
    position: fixed;
    inset: 0;
    background: linear-gradient(135deg, #ffb6c9, #ffe1e8);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 100;
    padding: 20px;
}

.lock-box {
    background: white;
    padding: 40px 25px;
    border-radius: 25px;
    width: 100%;
    max-width: 380px;
    text-align: center;
    box-shadow: 0 10px 40px #a84b6533;
}

.lock-box h1 {
    color: #e75480;
    margin: 15px 0;
}

.lock-box p {
    margin-bottom: 20px;
}

.lock-box input {
    width: 100%;
    padding: 14px;
    border: 1px solid #ffc2d1;
    border-radius: 12px;
    text-align: center;
    outline: none;
    font-size: 16px;
}

.lock-box button, .main-button {
    background: #e75480;
    color: white;
    padding: 13px 25px;
    border-radius: 25px;
    margin-top: 15px;
    font-size: 15px;
}

#error {
    color: red;
    margin-top: 12px;
}

/* MAIN WEBSITE */
#website {
    display: none;
}

header {
    background: #e75480;
    color: white;
    text-align: center;
    padding: 30px 15px;
}

header h1 {
    font-size: 28px;
}

nav {
    background: #fff;
    padding: 15px;
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
    position: sticky;
    top: 0;
    z-index: 10;
    box-shadow: 0 3px 10px #0001;
}

nav a {
    text-decoration: none;
    color: #d94b70;
    font-weight: bold;
    font-size: 14px;
}

section {
    padding: 65px 20px;
    text-align: center;
    max-width: 1000px;
    margin: auto;
}

h2 {
    color: #d94b70;
    margin-bottom: 20px;
    font-size: 28px;
}

.subtitle {
    margin-bottom: 25px;
    line-height: 1.7;
}

/* HOME */
.hero {
    background: linear-gradient(#ffe1e8, #fff0f3);
    padding: 90px 20px;
}

.hero h1 {
    color: #d94b70;
    font-size: 38px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 18px;
    line-height: 1.8;
}

.big-heart {
    font-size: 75px;
    animation: heartbeat 1.3s infinite;
}

@keyframes heartbeat {
    50% { transform: scale(1.2); }
}

/* PHOTO GALLERY */
.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
    gap: 20px;
    margin-top: 30px;
}

.photo-card {
    background: white;
    padding: 12px;
    border-radius: 12px;
    box-shadow: 0 5px 15px #0001;
    transform: rotate(-1deg);
}

.photo-card:nth-child(even) {
    transform: rotate(1deg);
}

.photo-card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 8px;
}

.photo-card p {
    margin-top: 12px;
    font-style: italic;
}

.upload {
    background: white;
    padding: 15px;
    border-radius: 15px;
    margin-top: 25px;
}

.upload input {
    margin: 10px;
    max-width: 100%;
}

/* LETTERS */
.letter {
    background: #fffaf0;
    padding: 30px;
    border-radius: 15px;
    max-width: 650px;
    margin: 20px auto;
    box-shadow: 0 5px 20px #0001;
    line-height: 2;
    text-align: left;
    border: 1px solid #f7d6d8;
}

.letter h3 {
    color: #d94b70;
    text-align: center;
    margin-bottom: 20px;
}

.letter p {
    white-space: pre-line;
}

.letter button {
    display: block;
    margin: 20px auto 0;
    background: #e75480;
    color: white;
    padding: 12px 20px;
    border-radius: 20px;
}

.message {
    display: none;
    margin-top: 20px;
}

/* SURPRISE */
#surprise {
    background: #ffe1e8;
    border-radius: 20px;
    padding: 35px 20px;
}

#surprise h2 {
    font-size: 35px;
}

footer {
    background: #e75480;
    color: white;
    text-align: center;
    padding: 30px 15px;
}

#musicButton {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #e75480;
    color: white;
    padding: 14px 22px;
    border: none;
    border-radius: 30px;
    font-size: 15px;
    cursor: pointer;
    z-index: 999;
    box-shadow: 0 4px 15px #0003;
}

/* FLOATING HEARTS */
.heart {
    position: fixed;
    bottom: -30px;
    color: #ff7c9d;
    pointer-events: none;
    animation: floatUp 7s linear forwards;
    z-index: 20;
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

@media(max-width: 500px) {
    .hero h1 { font-size: 30px; }
    h2 { font-size: 24px; }
    section { padding: 45px 15px; }
}
</style>
</head>

<body>

<!-- PASSWORD SCREEN -->
<div id="lockScreen">
    <div class="lock-box">
        <div class="big-heart">💗</div>
        <h1>For Someone Special</h1>
        <p>This little website is made just for you.</p>
        <p>Enter our secret password to continue 💌</p>

        <input type="password" id="password"
        placeholder="Enter secret password">

        <button onclick="unlock()">Open My Gift ❤️</button>
        <p id="error"></p>
    </div>
</div>

<!-- MAIN WEBSITE -->
<div id="website">

<header>
    <h1>💗 Happy Monthsary 💗</h1>
    <p>A special website made with love</p>
</header>

<audio id="backgroundMusic" loop>
    <source src="bg.mp3" type="audio/mpeg">
</audio>

<button id="musicButton" onclick="toggleMusic()">
    🎵 Play Music
</button>

<nav>
    <a href="#home">HOME</a>
    <a href="#memories">MEMORIES</a>
    <a href="#letters">LETTERS</a>
    <a href="#surprise">SURPRISE</a>
     <a href="#Videos">VIDEO</a>
</nav>

<!-- HOME -->
<div class="hero" id="home">
    <section>
        <div class="big-heart">❤️</div>
        <h1>Happy Monthsary, My Love!</h1>

        <p>
            Another month with you, another month of happiness,
            memories, laughter, and love.

            I'm so lucky to have you in my life.
        </p>

        <p style="margin-top:25px;">
            <strong>Every love story is beautiful,
            but ours is my favorite. 💕</strong>
        </p>

        <button class="main-button"
        onclick="document.getElementById('memories').scrollIntoView({behavior:'smooth'})">
        Explore Our Memories 💌
        </button>
    </section>
</div>

<!-- MEMORIES -->
<section id="memories">
    <h2>📸 Our Beautiful Memories</h2>

    <p class="subtitle">
        Every picture tells a story.
        These are some of my favorite moments with you.
    </p>

    <div class="gallery" id="gallery">

        <div class="photo-card">
            <img src="1.jpg"
            alt="Our first memory">
            <p>Pictures ❤️</p>
        </div>

        <div class="photo-card">
            <img src="2.jpg"
            alt="Favorite moment">
            <p>Pictures 💗</p>
        </div>

        <div class="photo-card">
            <img src="3.jpg"
            alt="Together forever">
            <p>Pictures 🥰</p>
        </div>

    </div>

    <div class="upload">
        <h3>📷 Add Your Own Pictures</h3>
        <p>Select pictures from your device.</p>
        <input type="file" id="photoUpload" accept="image/*" multiple>
    </div>
</section>

<!-- LETTERS -->
<section id="letters">
    <h2>💌 Letters For You</h2>

    <p class="subtitle">
        I have some words I want you to read.
        Open each letter. ❤️
    </p>

    <div class="letter">
        <h3>Letter No. 1 — My Baby</h3>
        <p>
Happy monthsarry darling i dont know pakananu ke sabyan ing feelings ku keka HAHHA. First shempre sobrang thankful ku kang lord dahil pekilala naka kaku, dininan nakung kasabi na makaintindi kaku, sumaup kaku gang pakananu na kasakit ing bye. Thank you dahil tinggap muku gang peglaraman daka keng age ku kasi balu munaman buri daka talaga, then thank you din kasi titiisan mu ing ugali ku lalus na immature talaga AHHA pero baby ditak ditak naman apapagrow ke sarili ku then sosopan muku mag grow babawal muku patye atin na mali diba kaya thank you so muchh puu.

Sorry baby if atin aldo na paghinalaan daka pero kayari nanita meka realize ku na enaman ustu tang paghinalaan daka eh balu kunaman na sobra muku kaluguran kaya mimimwa kudin keng sarili ku agagawa kuyta haha, pero emu sana iisipan na ala kung tiwala keka baby atin mu talagang time na mag overthink tas pag akasabi danaka milako nayta diba etalaga alako tang makantang bage haha.

Then panalangin ku keng babo na sana gabayan nakatamu keng journey tamu then sana lalus nakatang pikalugud ning babo tang lako na keng isipan tamu na mikawani kata makanta pag pray kudin na maging successful ka keng obra mu kanyan na kung okay ya mag desisyun naka nung mag stay ka or what.
        </p>
    </div>

    <div class="letter">
        <h3>Letter No. 2 — My Darling</h3>
        <p>
Then about naman ketang kekayu nitang ex mu edanakaman pangunahan keng desisyun mu eh ala ku agawa chaka future mu ing maka salalay ken buri kudin na ayabut meyta, metung yamu naman buri ku na sana naman pag abe daka eke akakit na kachat mu para ene lulub keng utak ku nene pamburen danakoman eh ali mupu sana na abe muku tas akit ke ing convo yu hehe love you

Then ita nga 2months sana paka tibe tamu kasi magsimula pa dakal tamu dalanan na kasakitan na mipapate kata hangga tang maybug kata mikawani ali naman sana emunakuman lalakwan HAHHAH sobra naku lugud keka baby ekuna buri na ekata misasabi or mipate mas buri ku na always okay kata then ing pamaglibut mu metung mu naman pakisabi ku eku buring diling mamako ka disoras payagan daka hangga 12 am pero nung mako ka 12 makanyan tas muli ka disoras shempre ekunama buri ta. Emu iisipan na paghigpitan daka sasafety dakamu migaganaka ku keka balu munaman nanu afefeel ku pag mako ka disoras diba basta paalam kang maayus baby payagan danakaman  hehe.

        </p>
    </div>

    <div class="letter">
        <h3>Letter No. 3 — My Loml</h3>

        <button onclick="showPromise()">
            Read My Letter💕
        </button>

        <div class="message" id="promise">
            <p>
Ining gift ayni sana aburyanan me, dakal lapa susunud den hahaha love you so much darling. Ahm ita nga 2months tana pakatibe ta ita mu naman panalangin ku lumwat kata at magpakumbaba kata keng isatisa. Dakal a aldo na miyabe kata baby hangga datang keng time na miyabe tana keng metung bubung na ala ng gugulu, buri ku gawan ke ing future ku na kayabe daka na mipanyaup kata keng pangarap ta para datang ing aldo masaya kata i love you so much babyyy happy 2nd monthsarry miyabe bantang matibe adapin im so lucky to have youu mwa mwa mwaaa!!!
            </p>
        </div>
    </div>

</section>



<!-- SURPRISE -->
<section id="surprise">
    <div class="big-heart">💝</div>

    <h2>A Little Surprise!</h2>

    <p class="subtitle">
        There's one more thing I want to tell you.
    </p>

    <button class="main-button"
    onclick="revealSurprise()">
        Click for a Surprise 🎁
    </button>

    <div id="surpriseMessage"
    style="display:none; margin-top:30px; line-height:2;">

        <h1 style="color:#e75480;">
            I LOVE YOU! ❤️
        </h1>

        <p>
            Happy Monthsary, my favorite person!

            Thank you for being part of my story.
            I hope this is just one of many months
            we will celebrate together.

            More memories, more laughter,
            more adventures, and more love.

            Forever grateful for you. 💗
        </p>
</section>
        <section id="Videos">
            <h2>Videos</h2>
    <div class="letter">
        <h3>Lastly — My Baby</h3>

   <video id="myvideos" width="600" controls>
        <source src="myvideos.mp4" type="video/mp4">
    </video>

    <audio id="totga" loop>
        <source src="totga.mp3" type="audio/mpeg">
    </audio>

        <div class="big-heart">💖</div>
    </div>
</section>

<footer>
    <h3>Made With Love ❤️</h3>
    <p>Happy Monthsary, My Love!</p>
    <p>Forever and Always 💕</p>
</footer>

</div>

<script>

// CHANGE YOUR PASSWORD HERE
const SECRET_PASSWORD = "darling";

function unlock() {
    let entered = document.getElementById("password").value;

    if (entered === SECRET_PASSWORD) {
        document.getElementById("lockScreen").style.display = "none";
        document.getElementById("website").style.display = "block";
        startHearts();
    } else {
        document.getElementById("error").innerText =
        "Wrong password! Try again, my love. 💔";
    }
}

// ENTER KEY
document.getElementById("password").addEventListener("keydown",
function(event) {
    if (event.key === "Enter") unlock();
});

// PROMISE LETTER
function showPromise() {
    document.getElementById("promise").style.display = "block";
}
function showVideos() {
    document.getElementById("videos").style.display = "block";
}

// SURPRISE
function revealSurprise() {
    document.getElementById("surpriseMessage").style.display = "block";
    startHearts();
}

// UPLOAD PICTURES
document.getElementById("photoUpload").addEventListener("change",
function(event) {

    const gallery = document.getElementById("gallery");

    Array.from(event.target.files).forEach(file => {
        if (!file.type.startsWith("image/")) return;

        const reader = new FileReader();

        reader.onload = function(e) {
            const card = document.createElement("div");
            card.className = "photo-card";

            const img = document.createElement("img");
            img.src = e.target.result;
            img.alt = "Our uploaded memory";

            const caption = document.createElement("p");
            caption.textContent = "Our special memory ❤️";

            card.appendChild(img);
            card.appendChild(caption);
            gallery.appendChild(card);
        };

        reader.readAsDataURL(file);
    });
});

// FLOATING HEARTS
function startHearts() {
    setInterval(() => {
        let heart = document.createElement("div");
        heart.className = "heart";
        heart.innerHTML = ["❤️","💕","💗","💖","💘"][
            Math.floor(Math.random() * 5)
        ];

        heart.style.left = Math.random() * 100 + "vw";
        heart.style.fontSize = (15 + Math.random() * 25) + "px";

        document.body.appendChild(heart);

        setTimeout(() => heart.remove(), 7000);
    }, 700);
}
        const video = document.getElementById("myvideos");
        const music = document.getElementById("totga");

        video.addEventListener("play", () => {
            music.play();
        });

        video.addEventListener("pause", () => {
            music.pause();
        });

        video.addEventListener("ended", () => {
            music.pause();
            music.currentTime = 0;
        });

const backgroundMusic =
    document.getElementById("backgroundMusic");

const musicButton =
    document.getElementById("musicButton");

function toggleMusic() {

    if (backgroundMusic.paused) {

        backgroundMusic.play();

        musicButton.innerHTML = "⏸ Pause Music";

    } else {

        backgroundMusic.pause();

        musicButton.innerHTML = "🎵 Play Music";

    }
}

</script>

</body>
</html>
