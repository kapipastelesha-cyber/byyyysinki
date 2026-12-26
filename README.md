# byyyysinki
Official website of byyyysinki digital studio

<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#101010">
  <title>byyyysinki — Digital Studio</title>
  <meta name="description" content="byyyysinki — создаём сайты, приложения и цифровые продукты.">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      background: #101010;
      color: #fafafa;
      font-family: Arial, sans-serif;
      overflow-x: hidden;
    }
    a { color: inherit; text-decoration: none; }
    .container { width: min(1160px, 90%); margin: auto; }
    header {
      height: 85px; display: flex; align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid #292929;
    }
    .logo { font-size: 25px; font-weight: 800; letter-spacing: -1.5px; }
    .logo span { color: #ff6b2c; }
    nav { display: flex; gap: 30px; color: #aaa; font-size: 13px; }
    nav a:hover { color: #ff6b2c; }
    .lang {
      border: 1px solid #444; background: transparent;
      color: white; padding: 10px 15px; cursor: pointer;
    }
    .hero { padding: 115px 0 100px; }
    .tag {
      color: #ff6b2c; font-size: 12px;
      letter-spacing: 3px; margin-bottom: 30px;
    }
    h1 {
      font-size: clamp(48px, 9vw, 105px);
      line-height: .98; letter-spacing: -6px;
      max-width: 950px;
    }
    h1 span { color: #ff6b2c; }
    .intro {
      color: #999; font-size: 18px;
      line-height: 1.7; max-width: 540px;
      margin-top: 35px;
    }
    .button {
      display: inline-block; margin-top: 35px;
      background: #ff6b2c; color: #101010;
      padding: 17px 23px; font-weight: bold;
      font-size: 12px; letter-spacing: 1px;
      transition: .25s;
    }
    .button:hover { transform: translateY(-4px); background: #fafafa; }
    .section { padding: 85px 0; border-top: 1px solid #292929; }
    .section-label {
      color: #ff6b2c; font-size: 11px;
      letter-spacing: 3px; margin-bottom: 25px;
    }
    h2 { font-size: clamp(35px, 6vw, 65px); letter-spacing: -3px; }
    .services {
      display: grid; grid-template-columns: repeat(2, 1fr);
      gap: 12px; margin-top: 45px;
    }
    .service {
      border: 1px solid #303030; padding: 30px;
      min-height: 155px; transition: .25s;
    }
    .service:hover { border-color: #ff6b2c; transform: translateY(-3px); }
    .service small { color: #ff6b2c; }
    .service h3 { font-size: 23px; margin: 20px 0 10px; }
    .service p { color: #888; font-size: 14px; line-height: 1.6; }
    .projects {
      display: grid; grid-template-columns: repeat(3, 1fr);
      gap: 15px; margin-top: 45px;
    }
    .project {
      min-height: 230px; padding: 25px;
      background: #191919; border: 1px solid #303030;
      display: flex; flex-direction: column;
      justify-content: space-between;
    }
    .project .number { color: #ff6b2c; font-size: 12px; }
    .project h3 { font-size: 30px; }
    .project p { color: #888; font-size: 13px; }
    .note { color: #777; font-size: 12px; margin-top: 18px; }
    .about {
      color: #aaa; font-size: 20px;
      line-height: 1.7; max-width: 750px; margin-top: 25px;
    }
    .contact {
      background: #ff6b2c; color: #101010;
      padding: 65px 40px; margin-top: 20px;
    }
    .contact h2 { max-width: 750px; }
    .contact .button { background: #101010; color: white; }
    footer {
      padding: 35px 0; display: flex;
      justify-content: space-between; color: #777;
      font-size: 12px; gap: 20px;
    }
    @media(max-width: 700px) {
      nav { display: none; }
      .hero { padding: 85px 0 75px; }
      h1 { letter-spacing: -3px; }
      .services, .projects { grid-template-columns: 1fr; }
      .section { padding: 65px 0; }
      .contact { padding: 40px 25px; }
      footer { flex-direction: column; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <a class="logo" href="#">byyyysinki<span>.</span></a>
      <nav>
        <a href="#services" data-ru="Услуги" data-en="Services">Услуги</a>
        <a href="#projects" data-ru="Проекты" data-en="Projects">Проекты</a>
        <a href="#about" data-ru="О студии" data-en="About">О студии</a>
        <a href="#contact" data-ru="Контакты" data-en="Contact">Контакты</a>
      </nav>
      <button class="lang" onclick="toggleLang()">EN</button>
    </header>

    <main>
      <section class="hero">
        <div class="tag" data-ru="НЕЗАВИСИМАЯ DIGITAL-СТУДИЯ" data-en="INDEPENDENT DIGITAL STUDIO">НЕЗАВИСИМАЯ DIGITAL-СТУДИЯ</div>
        <h1 data-ru="Превращаем идеи в <span>реальность.</span>" data-en="We make ideas <span>real.</span>">Превращаем идеи в <span>реальность.</span></h1>
        <p class="intro" data-ru="Проектируем и разрабатываем сайты, приложения, AI-решения и цифровые продукты." data-en="We design and develop websites, applications, AI solutions and digital products.">Проектируем и разрабатываем сайты, приложения, AI-решения и цифровые продукты.</p>
        <a class="button" href="#contact" data-ru="ОБСУДИТЬ ПРОЕКТ ↗" data-en="START A PROJECT ↗">ОБСУДИТЬ ПРОЕКТ ↗</a>
      </section>

      <section class="section" id="services">
        <div class="section-label">01 / WHAT WE DO</div>
        <h2 data-ru="Что мы создаём." data-en="What we create.">Что мы создаём.</h2>
        <div class="services">
          <article class="service"><small>01</small><h3>Websites</h3><p data-ru="Лендинги, корпоративные сайты и интернет-магазины." data-en="Landing pages, business websites and online stores.">Лендинги, корпоративные сайты и интернет-магазины.</p></article>
          <article class="service"><small>02</small><h3>Web Applications</h3><p data-ru="SaaS, CRM, личные кабинеты и цифровые платформы." data-en="SaaS, CRM, dashboards and digital platforms.">SaaS, CRM, личные кабинеты и цифровые платформы.</p></article>
          <article class="service"><small>03</small><h3>AI Solutions</h3><p data-ru="AI-агенты, чат-боты и автоматизация процессов." data-en="AI agents, chatbots and workflow automation.">AI-агенты, чат-боты и автоматизация процессов.</p></article>
          <article class="service"><small>04</small><h3>Digital Experiences</h3><p data-ru="UI/UX-дизайн и современные цифровые интерфейсы." data-en="UI/UX design and modern digital interfaces.">UI/UX-дизайн и современные цифровые интерфейсы.</p></article>
        </div>
      </section>

      <section class="section" id="projects">
        <div class="section-label">02 / SELECTED CONCEPTS</div>
        <h2 data-ru="Идеи в действии." data-en="Ideas in motion.">Идеи в действии.</h2>
        <div class="projects">
          <article class="project"><span class="number">CONCEPT / 001</span><h3>Dataform</h3><p>SaaS Dashboard</p></article>
          <article class="project"><span class="number">CONCEPT / 002</span><h3>Forma</h3><p>E-commerce Experience</p></article>
          <article class="project"><span class="number">CONCEPT / 003</span><h3>Mindflow</h3><p>AI Platform</p></article>
        </div>
        <p class="note" data-ru="Это концептуальные проекты, созданные для демонстрации направления студии." data-en="These are concept projects created to demonstrate the studio's direction.">Это концептуальные проекты, созданные для демонстрации направления студии.</p>
      </section>

      <section class="section" id="about">
        <div class="section-label">03 / ABOUT THE STUDIO</div>
        <h2 data-ru="Меньше шума. Больше смысла." data-en="Less noise. More meaning.">Меньше шума. Больше смысла.</h2>
        <p class="about" data-ru="byyyysinki — независимая digital-студия на стыке дизайна и технологий. Мы превращаем идеи в полезные, красивые и технологичные цифровые продукты." data-en="byyyysinki is an independent digital studio at the intersection of design and technology. We turn ideas into useful, beautiful and thoughtful digital products.">byyyysinki — независимая digital-студия на стыке дизайна и технологий. Мы превращаем идеи в полезные, красивые и технологичные цифровые продукты.</p>
      </section>

      <section class="section" id="contact">
        <div class="contact">
          <div class="section-label">04 / YOUR NEXT IDEA</div>
          <h2 data-ru="Есть идея? Давай превратим её в продукт." data-en="Have an idea? Let's make it real.">Есть идея? Давай превратим её в продукт.</h2>
          <a class="button" href="mailto:hello@byyyysinki.com" data-ru="НАПИСАТЬ НАМ ↗" data-en="GET IN TOUCH ↗">НАПИСАТЬ НАМ ↗</a>
        </div>
      </section>
    </main>

    <footer>
      <span>© 2026 byyyysinki studio</span>
      <span data-ru="Превращаем идеи в реальность." data-en="We make ideas real.">Превращаем идеи в реальность.</span>
      <span>INDEPENDENT BY DESIGN.</span>
    </footer>
  </div>
  <script>
    let lang = "ru";
    function toggleLang() {
      lang = lang === "ru" ? "en" : "ru";
      document.documentElement.lang = lang;
      document.querySelectorAll("[data-ru]").forEach(el => {
        el.innerHTML = el.dataset[lang];
      });
      document.querySelector(".lang").textContent = lang === "ru" ? "EN" : "RU";
    }
  </script>
</body>
</html>
