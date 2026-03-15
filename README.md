<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Justin Day – Resume</title>

<style>
/* === GLOBAL === */
body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #dfe9f3, #ffffff);
    margin: 0;
    padding: 20px;
}

.hidden {
    display: none;
}

/* === BOOT SCREEN === */
#boot-screen {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: black;
    color: #00ff99;
    font-family: "Courier New", monospace;
    padding: 40px;
    animation: fadeIn 0.5s ease-out;
    z-index: 9999;
}

.boot-text {
    opacity: 0;
    animation: bootLine 1s forwards;
}

.boot-text:nth-child(1) { animation-delay: 0.2s; }
.boot-text:nth-child(2) { animation-delay: 0.7s; }
.boot-text:nth-child(3) { animation-delay: 1.2s; }
.boot-text:nth-child(4) { animation-delay: 1.7s; }
.boot-text:nth-child(5) { animation-delay: 2.2s; }

@keyframes bootLine {
    from { opacity: 0; }
    to { opacity: 1; }
}

/* === SHUTDOWN SCREEN === */
#shutdown-screen {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: black;
    color: #00ff99;
    font-family: "Courier New", monospace;
    padding: 40px;
    z-index: 99999;
}

.shutdown-text {
    opacity: 0;
    animation: shutdownLine 1s forwards;
}

.shutdown-text:nth-child(1) { animation-delay: 0.2s; }
.shutdown-text:nth-child(2) { animation-delay: 0.7s; }
.shutdown-text:nth-child(3) { animation-delay: 1.2s; }
.shutdown-text:nth-child(4) { animation-delay: 1.7s; }

@keyframes shutdownLine {
    from { opacity: 0; }
    to { opacity: 1; }
}

/* === CONTAINER WITH ANIMATED BORDER === */
.animated-border {
    border: 4px solid;
    border-image: linear-gradient(90deg, #007acc, #00c6ff, #007acc) 1;
    animation: borderShift 4s linear infinite;
}

@keyframes borderShift {
    0% { border-image-source: linear-gradient(90deg, #007acc, #00c6ff, #007acc); }
    50% { border-image-source: linear-gradient(90deg, #00c6ff, #007acc, #00c6ff); }
    100% { border-image-source: linear-gradient(90deg, #007acc, #00c6ff, #007acc); }
}

/* === MAIN CONTAINER === */
.container {
    background: white;
    padding: 25px;
    max-width: 850px;
    margin: auto;
    border-radius: 10px;
    box-shadow: 0 0 15px rgba(0,0,0,0.12);
    animation: fadeIn 1.2s ease-out;
}

/* === TEXT === */
.gradient-text {
    background: linear-gradient(90deg, #007acc, #00c6ff);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.highlight {
    color: #007acc;
    font-weight: bold;
}

/* === SECTIONS === */
.section {
    margin-top: 25px;
    animation: slideUp 0.8s ease-out;
}

/* === ANIMATIONS === */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}

@keyframes slideUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

/* === JUSTIN MODE PANEL === */
#justin-mode {
    margin: 40px auto;
    max-width: 850px;
    padding: 25px;
    border-radius: 10px;
    background: linear-gradient(135deg, #ff6ec4, #7873f5);
    color: white;
    animation: fadeIn 1s ease-out;
}

.jm-title {
    font-size: 28px;
    background: linear-gradient(90deg, #fff, #ffe082, #fff);
    -webkit-background-clip: text;
    color: transparent;
    animation: gradientShift 4s linear infinite;
}

@keyframes gradientShift {
    0% { background-position: 0%; }
    100% { background-position: 200%; }
}

.jm-text {
    opacity: 0;
    animation: fadeIn 1.5s ease forwards 0.5s;
}
</style>

</head>

<body>

<!-- SOUND EFFECTS -->
<audio id="boot-beep">
    <source src="https://actions.google.com/sounds/v1/alarms/beep_short.ogg" type="audio/ogg">
</audio>

<audio id="boot-chime">
    <source src="https://actions.google.com/sounds/v1/cartoon/clang_and_wobble.ogg" type="audio/ogg">
</audio>

<audio id="shutdown-sound">
    <source src="https://actions.google.com/sounds/v1/alarms/beep_short.ogg" type="audio/ogg">
</audio>

<!-- BOOT-UP INTRO -->
<div id="boot-screen">
    <div class="boot-text">Initializing system...</div>
    <div class="boot-text">Loading resume modules...</div>
    <div class="boot-text">Applying gradient engine...</div>
    <div class="boot-text">Starting JUSTIN MODE handler...</div>
    <div class="boot-text">System Ready.</div>
</div>

<!-- SHUTDOWN SCREEN -->
<div id="shutdown-screen" class="hidden">
    <div class="shutdown-text">Saving session...</div>
    <div class="shutdown-text">Closing modules...</div>
    <div class="shutdown-text">Powering down...</div>
    <div class="shutdown-text">System Offline.</div>
</div>

<!-- MAIN CONTENT -->
<div id="content" class="hidden">

    <div class="container animated-border fade-in">

        <h1 class="gradient-text">Justin Day</h1>
        <h2>Oklahoma City, OK</h2>

        <p><b>Phone:</b> <span class="highlight">(405) 370-5200</span></p>
        <p><b>Email:</b> 
            <a href="mailto:ghostunchained@aol.com">ghostunchained@aol.com</a> |
            <a href="mailto:JSDay01@indianatech.net">JSDay01@indianatech.net</a>
        </p>

        <hr>

        <div class="section slide-up">
            <h2>Skills</h2>
            <ul>
                <li>Excellent interpersonal and communication skills</li>
                <li>Proficient in cash handling and point‑of‑sale systems</li>
                <li>Strong attention to detail and accuracy</li>
                <li>Effective in fast‑paced environments</li>
                <li>Team‑oriented and goal‑driven</li>
                <li>Problem‑solving and conflict resolution</li>
            </ul>
        </div>

        <div class="section slide-up">
            <h2>Experience</h2>

            <p><b>General Laborer</b> – Center for Employment Opportunities  
            <span class="highlight">June 2024 – Present | Oklahoma City, OK</span></p>
            <ul>
                <li>Performed landscaping, litter abatement, and maintenance tasks.</li>
                <li>Completed warehouse and custodial duties.</li>
                <li>Operated and maintained hand and power tools.</li>
                <li>Collaborated with team members to complete projects on time.</li>
            </ul>

            <p><b>Foreman</b> – ELF Home Renovations  
            <span class="highlight">Jan 2014 – Nov 2022 | Oklahoma City, OK</span></p>
            <ul>
                <li>Oversaw team operations and workflow.</li>
                <li>Performed carpentry, painting, and renovation tasks.</li>
                <li>Participated in project bidding and management.</li>
            </ul>

            <p><b>Customer Service Representative</b> – Family Dollar  
            <span class="highlight">Jan 2007 – Dec 2013 | Oklahoma City, OK</span></p>
            <ul>
                <li>Provided excellent customer service.</li>
                <li>Handled cash transactions accurately.</li>
                <li>Maintained store appearance and organization.</li>
                <li>Resolved customer issues professionally.</li>
                <li>Assisted team in meeting sales goals.</li>
            </ul>
        </div>

        <div class="section slide-up">
            <h2>Education</h2>
            <p><b>High School Diploma</b> – Lindsey High School</p>

            <p><b>Computer Skills & Coursework – Indiana Tech</b></p>
            <ul>
                <li>Cybersecurity</li>
                <li>Microsoft 365</li>
                <li>Python</li>
                <li>HTML</li>
                <li>Networking</li>
            </ul>
        </div>

    </div>

    <!-- JUSTIN MODE PANEL -->
    <div id="justin-mode" class="hidden">
        <h2 class="jm-title">JUSTIN MODE ACTIVATED</h2>
        <p class="jm-text">Gradient borders enhanced.  
        Boot sequence unlocked.  
        Developer access granted.</p>
    </div>

</div>

<script>
// Boot-up animation timing + sound
setTimeout(() => {
    document.getElementById("boot-beep").play();
}, 300);

setTimeout(() => {
    document.getElementById("boot-chime").play();
}, 2500);

setTimeout(() => {
    document.getElementById("boot-screen").style.display = "none";
    document.getElementById("content").classList.remove("hidden");
}, 3500);

// JUSTIN MODE activation: type "j99"
let buffer = "";
document.addEventListener("keydown", (e) => {
    buffer += e.key.toLowerCase();

    if (buffer.includes("j99")) {
        document.getElementById("justin-mode").classList.remove("hidden");
    }

    if (buffer.length > 10) buffer = buffer.slice(-3);
});

// SHUTDOWN MODE activation: type "sd"
let shutdownBuffer = "";
document.addEventListener("keydown", (e) => {
    shutdownBuffer += e.key.toLowerCase();

    if (shutdownBuffer.includes("sd")) {
        document.getElementById("shutdown-sound").play();
        document.getElementById("content").style.display = "none";
        document.getElementById("shutdown-screen").classList.remove("hidden");
    }

    if (shutdownBuffer.length > 10) shutdownBuffer = shutdownBuffer.slice(-2);
});
</script>

</body>
</html>
