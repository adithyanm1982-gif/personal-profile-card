# personal-profile-card

#### Developer: ADITHYA N M
#### Reg No: 212225040011

## AIM:
To design and develop a responsive personal profile card using HTML and CSS that displays personal information, hobbies, and contact details with an attractive user interface.

## PROCEDURE:
Step1 - Create a project folder and add index.html, style.css, and profile.jpg.

Step2 - Design the page structure using HTML elements.

Step3 - Add the profile image, name, introduction, and hobbies.

Step4 - Create a "Contact Me" button and social media links.

Step5 - Style the page background and center the profile card using CSS.

Step6 - Apply colors, padding, rounded corners, and shadow effects to the card.

Step7 - Style the buttons and add hover effects.

Step8 - Make the layout responsive using CSS media queries.

Step9 - Test the webpage in a browser and verify all links.

Step10 - Push the completed project to a GitHub repository.

## PROGRAM:

HTML

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Adithya N M | Personal Profile</title>

    <!-- Google Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap"
        rel="stylesheet">

    <!-- Font Awesome -->
    <link rel="stylesheet"
        href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css">

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <div class="bg-circle circle1"></div>
    <div class="bg-circle circle2"></div>

    <main class="card">

        <div class="profile">

            <img src="profile.jpg" alt="Adithya N M">

            <h4>Hello, I'm</h4>

            <h1>Adithya N M</h1>

            <p class="designation">
                Computer Science Engineering Student • Full Stack Developer
            </p>

            <div class="badges">
                <span>💻 Full Stack Developer</span>
                <span>🤖 AI Enthusiast</span>
            </div>

        </div>

        <div class="divider"></div>

        <section>

            <h2><i class="fa-solid fa-user"></i> About Me</h2>

            <p>
                Passionate Computer Science Engineering student with a strong interest
                in Web Development, Artificial Intelligence and Cloud Computing.
                I enjoy building modern websites, solving real-world problems and
                continuously learning new technologies.
            </p>

        </section>

        <div class="divider"></div>

        <section>

            <h2><i class="fa-solid fa-code"></i> Skills</h2>

            <div class="skills">

                <span>HTML</span>
                <span>CSS</span>
                <span>JavaScript</span>
                <span>Python</span>
                <span>C</span>
                <span>Git</span>
                <span>GitHub</span>
                <span>MySQL</span>

            </div>

        </section>

        <div class="divider"></div>

        <section>

            <h2><i class="fa-solid fa-heart"></i> Hobbies</h2>

            <ul class="hobbies">

                <li><i class="fa-solid fa-laptop-code"></i> Coding</li>
                <li><i class="fa-solid fa-book-open"></i> Reading</li>
                <li><i class="fa-solid fa-music"></i> Listening to Music</li>

            </ul>

        </section>

        <div class="divider"></div>

        <section>

            <h2><i class="fa-solid fa-chart-simple"></i> Highlights</h2>

            <div class="stats">

                <div class="stat">
                    <h3>5+</h3>
                    <p>Projects</p>
                </div>

                <div class="stat">
                    <h3>AI</h3>
                    <p>Enthusiast</p>
                </div>

                <div class="stat">
                    <h3>Always Learning</h3>
                    <p>New Technologies</p>
                </div>

            </div>

        </section>

        <div class="divider"></div>

        <section>

            <h2><i class="fa-solid fa-location-dot"></i> Location</h2>

            <p>Chennai, Tamil Nadu, India</p>

        </section>

        <div class="divider"></div>

        <div class="buttons">

            <a href="mailto:adithyanm1982@gmail.com" class="btn primary">
                <i class="fa-solid fa-envelope"></i>
                Contact Me
            </a>

            <a href="https://github.com/adithyanm1982-gif" target="_blank" class="btn">
                <i class="fa-brands fa-github"></i>
                GitHub
            </a>

            <a href="https://www.linkedin.com/in/adithya-nm-a397a837a/" target="_blank" class="btn">
                <i class="fa-brands fa-linkedin"></i>
                LinkedIn
            </a>

        </div>

    </main>

</body>

</html>
```

CSS

```
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Poppins',sans-serif;
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    padding:40px 20px;
    overflow-x:hidden;
    position:relative;
    background:linear-gradient(135deg,#0f172a 0%,#1e40af 50%,#3b82f6 100%);
}

.bg-circle{
    position:absolute;
    border-radius:50%;
    filter:blur(80px);
    opacity:.35;
    z-index:0;
}

.circle1{
    width:320px;
    height:320px;
    background:#60a5fa;
    top:-120px;
    left:-120px;
    animation:floatOne 10s ease-in-out infinite;
}

.circle2{
    width:360px;
    height:360px;
    background:#7c3aed;
    right:-120px;
    bottom:-120px;
    animation:floatTwo 12s ease-in-out infinite;
}

.card{

    position:relative;
    z-index:2;

    width:100%;
    max-width:720px;

    background:#ffffff;

    border-radius:28px;

    padding:45px;

    box-shadow:0 25px 60px rgba(0,0,0,.28);

    transition:.4s;

    overflow:hidden;

}

.card:hover{

    transform:translateY(-8px);

}

.card::before{

    content:"";

    position:absolute;

    inset:-2px;

    border-radius:30px;

    padding:2px;

    background:linear-gradient(
        45deg,
        #3b82f6,
        #60a5fa,
        #7c3aed,
        #3b82f6
    );

    background-size:300% 300%;

    animation:borderGlow 8s linear infinite;

    -webkit-mask:
        linear-gradient(#fff 0 0) content-box,
        linear-gradient(#fff 0 0);

    -webkit-mask-composite:xor;

    mask-composite:exclude;

    pointer-events:none;

}

.card::after{

    content:"";

    position:absolute;

    top:0;

    left:-120%;

    width:60%;

    height:100%;

    background:
    linear-gradient(
        120deg,
        transparent,
        rgba(255,255,255,.6),
        transparent
    );

    transform:skewX(-25deg);

    transition:1.2s;

}

.card:hover::after{

    left:170%;

}

.profile{

    text-align:center;

}

.profile img{

    width:180px;

    height:180px;

    border-radius:50%;

    object-fit:cover;

    border:6px solid white;

    box-shadow:
    0 0 0 8px rgba(59,130,246,.2),
    0 15px 35px rgba(0,0,0,.2);

    transition:.4s;

}

.profile img:hover{

    transform:scale(1.05);

}

.profile h4{

    margin-top:22px;

    color:#64748b;

    font-weight:500;

}

.profile h1{

    margin-top:8px;

    font-size:48px;

    color:#0f172a;

    font-weight:800;

}

.designation{

    margin-top:12px;

    color:#2563eb;

    font-size:18px;

    font-weight:600;

}

.badges{

    margin-top:24px;

    display:flex;

    justify-content:center;

    flex-wrap:wrap;

    gap:12px;

}

.badges span{

    padding:10px 18px;

    border-radius:40px;

    background:#eff6ff;

    color:#2563eb;

    border:1px solid #bfdbfe;

    font-size:14px;

    font-weight:600;

    transition:.3s;

}

.badges span:hover{

    background:#2563eb;

    color:white;

    transform:translateY(-4px);

}

.divider{

    height:1px;

    background:#e2e8f0;

    margin:35px 0;

}

/* ---------- Sections ---------- */

section h2{

    color:#0f172a;

    font-size:22px;

    margin-bottom:18px;

    display:flex;

    align-items:center;

    gap:10px;

}

section h2 i{

    color:#2563eb;

}

section h2::after{

    content:"";

    flex:1;

    height:2px;

    margin-left:12px;

    background:linear-gradient(to right,#60a5fa,transparent);

}

section p{

    color:#475569;

    line-height:1.8;

    font-size:15px;

}

/* ---------- Skills ---------- */

.skills{

    display:flex;

    flex-wrap:wrap;

    gap:12px;

}

.skills span{

    background:#2563eb;

    color:white;

    padding:10px 18px;

    border-radius:30px;

    font-size:14px;

    font-weight:600;

    transition:.3s;

    cursor:default;

}

.skills span:hover{

    background:#1d4ed8;

    transform:translateY(-4px);

}

/* ---------- Hobbies ---------- */

.hobbies{

    list-style:none;

}

.hobbies li{

    display:flex;

    align-items:center;

    gap:12px;

    margin:14px 0;

    color:#334155;

    font-size:16px;

}

.hobbies li i{

    color:#2563eb;

    width:22px;

}

/* ---------- Stats ---------- */

.stats{

    display:grid;

    grid-template-columns:repeat(3,1fr);

    gap:18px;

}

.stat{

    background:#f8fafc;

    border:1px solid #dbeafe;

    border-radius:18px;

    padding:22px;

    text-align:center;

    transition:.35s;

}

.stat:hover{

    background:#2563eb;

    transform:translateY(-6px);

}

.stat h3{

    color:#2563eb;

    font-size:28px;

    margin-bottom:8px;

    transition:.35s;

}

.stat p{

    color:#64748b;

    transition:.35s;

}

.stat:hover h3,

.stat:hover p{

    color:white;

}

/* ---------- Buttons ---------- */

.buttons{

    display:flex;

    justify-content:center;

    flex-wrap:wrap;

    gap:16px;

    margin-top:10px;

}

.btn{

    text-decoration:none;

    display:flex;

    align-items:center;

    justify-content:center;

    gap:10px;

    padding:14px 26px;

    border-radius:50px;

    font-weight:600;

    color:#2563eb;

    background:white;

    border:2px solid #2563eb;

    transition:.35s;

    box-shadow:0 10px 25px rgba(37,99,235,.15);

}

.btn:hover{

    background:#2563eb;

    color:white;

    transform:translateY(-5px);

    box-shadow:0 18px 35px rgba(37,99,235,.35);

}

.primary{

    background:#2563eb;

    color:white;

}

.primary:hover{

    background:#1d4ed8;

}

.btn i{

    transition:.3s;

}

.btn:hover i{

    transform:scale(1.15) rotate(-10deg);

}

/* ---------- Responsive ---------- */

@media (max-width:768px){

    .card{
        padding:30px;
    }

    .profile h1{
        font-size:36px;
    }

    .profile img{
        width:150px;
        height:150px;
    }

    .stats{
        grid-template-columns:1fr;
    }

    .buttons{
        flex-direction:column;
    }

    .btn{
        width:100%;
    }

}

@media (max-width:480px){

    body{
        padding:20px 12px;
    }

    .card{
        padding:24px;
        border-radius:22px;
    }

    .profile h1{
        font-size:30px;
    }

    .designation{
        font-size:16px;
    }

    .profile img{
        width:130px;
        height:130px;
    }

    .badges{
        flex-direction:column;
        align-items:center;
    }

    .skills{
        justify-content:center;
    }

    section h2{
        font-size:20px;
    }

}

/* ---------- Animations ---------- */

.card{
    animation:fadeUp .8s ease;
}

@keyframes fadeUp{

    from{
        opacity:0;
        transform:translateY(35px);
    }

    to{
        opacity:1;
        transform:translateY(0);
    }

}

@keyframes borderGlow{

    0%{
        background-position:0% 50%;
    }

    50%{
        background-position:100% 50%;
    }

    100%{
        background-position:0% 50%;
    }

}

@keyframes floatOne{

    0%,100%{
        transform:translateY(0);
    }

    50%{
        transform:translateY(-35px);
    }

}

@keyframes floatTwo{

    0%,100%{
        transform:translateY(0);
    }

    50%{
        transform:translateY(35px);
    }

}

/* ---------- Smooth Hover Effects ---------- */

.card,
.profile img,
.badges span,
.skills span,
.stat,
.btn{
    transition:all .35s ease;
}

/* ---------- Scrollbar ---------- */

::-webkit-scrollbar{
    width:10px;
}

::-webkit-scrollbar-track{
    background:#dbeafe;
}

::-webkit-scrollbar-thumb{
    background:#2563eb;
    border-radius:20px;
}

::-webkit-scrollbar-thumb:hover{
    background:#1d4ed8;
}

```

## OUTPUT:

![alt text](<output screenshot_1.png>)

![alt text](<output screenshot_2.png>)

## RESULT:
A responsive and visually appealing personal profile card was successfully created using HTML and CSS. The webpage displays personal details, hobbies, contact options, and social media links with modern styling, hover effects, and a mobile-friendly layout.