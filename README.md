
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#07111f">

<title>Alislamiah Events</title>
<link rel="icon" href="Alislamiah-Events.png">

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Segoe UI,Arial,sans-serif;
}

body{
  min-height:100vh;
  color:#fff;
  background:
    radial-gradient(ellipse at 15% 5%,#123c70 0%,transparent 40%),
    radial-gradient(ellipse at 90% 55%,#102b50 0%,transparent 42%),
    #050b16;
}

.container{
  width:min(1050px,92%);
  margin:auto;
  padding:35px 0 60px;
}

/* HEADER */

.header{
  display:flex;
  align-items:center;
  justify-content:space-between;
  flex-wrap:wrap;
  gap:20px;
  padding:20px 0 28px;
  border-bottom:1px solid #ffffff16;
  margin-bottom:35px;
}

.brand{
  display:flex;
  align-items:center;
  gap:15px;
}

.brand img{
  width:62px;
  height:62px;
  object-fit:contain;
  border-radius:17px;
}

.brand h1{
  font-size:23px;
  font-weight:750;
  letter-spacing:-.5px;
}

.brand p{
  color:#83baff;
  font-size:12px;
  margin-top:5px;
  letter-spacing:1px;
}

.language{
  background:#101e32;
  color:white;
  border:1px solid #29466b;
  padding:12px 17px;
  border-radius:12px;
  outline:none;
  font-size:14px;
  cursor:pointer;
}

.language option{
  background:#101e32;
  color:white;
}

/* HERO */

.hero{
  margin-bottom:30px;
}

.hero .tag{
  color:#55b6ff;
  font-size:12px;
  letter-spacing:2px;
  font-weight:bold;
  margin-bottom:12px;
}

.hero h2{
  font-size:30px;
  margin-bottom:10px;
}

.hero p{
  color:#8fa9c7;
  font-size:14px;
  line-height:1.9;
}

/* EVENTS */

.events{
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:23px;
}

.event{
  background:linear-gradient(145deg,#11233a,#0a1525);
  border:1px solid #ffffff12;
  border-radius:20px;
  overflow:hidden;
  height:100%;
  transition:.25s;
}

.event:hover{
  transform:translateY(-4px);
  border-color:#328cff70;
  box-shadow:0 15px 40px #0005;
}

.event-image{
  width:100%;
  height:220px;
  object-fit:cover;
  display:block;
  background:#142944;
}

.event-content{
  padding:22px;
}

.event-number{
  display:inline-block;
  color:#65baff;
  background:#1685ff19;
  border:1px solid #258cff35;
  padding:6px 11px;
  border-radius:7px;
  font-size:11px;
  font-weight:bold;
  margin-bottom:14px;
}

.event h3{
  font-size:19px;
  line-height:1.65;
  margin-bottom:11px;
}

.event p{
  font-size:14px;
  line-height:1.9;
  color:#a4b8d0;
}

/* CLICKABLE EVENT */

.event-link{
  display:block;
  text-decoration:none;
  color:inherit;
  cursor:pointer;
  border-radius:20px;
  height:100%;
}

.event-link:focus-visible{
  outline:2px solid #55b6ff;
  outline-offset:5px;
}

/* FOOTER */

.footer{
  text-align:center;
  margin-top:45px;
  padding-top:25px;
  border-top:1px solid #ffffff12;
  color:#657e9b;
  font-size:12px;
}

/* MOBILE */

@media(max-width:650px){
  .container{
    width:92%;
    padding-top:20px;
  }

  .header{
    gap:17px;
  }

  .brand h1{
    font-size:19px;
  }

  .brand img{
    width:52px;
    height:52px;
  }

  .hero h2{
    font-size:25px;
  }

  .events{
    grid-template-columns:1fr;
  }

  .event-image{
    height:205px;
  }
}
</style>
</head>

<body>

<div class="container">

  <!-- HEADER -->

  <header class="header">

    <div class="brand">

      <img
        src="Alislamiah-Events.png"
        alt="Alislamiah Events"
      >

      <div>
        <h1>Explore Alislamiah Events</h1>
        <p>DISCOVER WHAT'S NEW</p>
      </div>

    </div>

    <select class="language" id="language">
      <option value="en">🇬🇧 English</option>
      <option value="ar">🇩🇿 العربية</option>
      <option value="fr">🇫🇷 Français</option>
    </select>

  </header>

  <!-- HERO -->

  <section class="hero">

    <div class="tag" id="tag"></div>

    <h2 id="heading"></h2>

    <p id="subtitle"></p>

  </section>

  <!-- EVENTS -->

  <main class="events" id="events"></main>

  <!-- FOOTER -->

  <footer class="footer" id="footer"></footer>

</div>

<script>

const translations = {

  /* ENGLISH */

  en:{

    tag:"ALISLAMIAH NETWORK",

    heading:"Latest Events & Announcements",

    subtitle:"Discover the latest conferences, events, launches and innovations across Alislamiah.",

    footer:"© Alislamiah Network — All Rights Reserved",

    events:[

      {
        image:"5.png",
        link:"https://Alislamiah.github.io/Alislamiah-Events/Details.html",
        title:"Alislamiah Geloty Conference",
        description:"Stay tuned for the Alislamiah Geloty Conference, coming soon at 6:30 PM.",
        category:"UPCOMING CONFERENCE"
      },

      {
        image:"1.png",
        title:"New On Alislamiah AI Browser",
        description:"Try Ask Gemalot in Alislamiah AI Browser and summarize webpages. Discover a smarter browsing experience with AI-powered assistance.",
        category:"NEW FEATURE"
      },

      {
        image:"2.png",
        title:"Alislamiah launches GemalotGo AI model",
        description:"The Alislamiah network introduces GemalotGo, its powerful AI model designed for developers and programmers, available through Alislamiah API Studio.",
        category:"AI & DEVELOPMENT"
      },

      {
        image:"3.png",
        title:"Coming Soon: Eisen Calculator",
        description:"An upcoming update will introduce Eisen Calculator, bringing new calculation tools and features to the Alislamiah ecosystem.",
        category:"UPCOMING UPDATE"
      },

      {
        image:"4.png",
        title:"Midad Beta Is Coming Soon",
        description:"Get ready for Midad Beta! Amazing tools, powerful features and advanced programming services are getting closer to launch.",
        category:"COMING SOON"
      }

    ]
  },


  /* ARABIC */

  ar:{

    tag:"شبكة ALISLAMIAH",

    heading:"آخر الأحداث والإعلانات",

    subtitle:"اكتشف أحدث المؤتمرات والفعاليات والإطلاقات والابتكارات في شبكة Alislamiah.",

    footer:"© شبكة Alislamiah — جميع الحقوق محفوظة",

    events:[

      {
        image:"5.png",
        link:"https://Alislamiah.github.io/Alislamiah-Events/Details.html",
        title:"مؤتمر Alislamiah Geloty",
        description:"ترقبوا مؤتمر Alislamiah Geloty، الذي سيُقام قريباً على الساعة 18:30.",
        category:"مؤتمر قريباً"
      },

      {
        image:"1.png",
        title:"جديد على متصفح Alislamiah AI",
        description:"جرّب Ask Gemalot داخل متصفح Alislamiah AI واستمتع بإمكانية تلخيص صفحات الويب واكتشاف تجربة تصفح أكثر ذكاءً بمساعدة الذكاء الاصطناعي.",
        category:"ميزة جديدة"
      },

      {
        image:"2.png",
        title:"شبكة Alislamiah تطلق نموذج الذكاء الاصطناعي GemalotGo",
        description:"تقدم شبكة Alislamiah نموذج GemalotGo القوي للذكاء الاصطناعي، والمصمم خصيصاً للمطورين والمبرمجين عبر منصة Alislamiah API Studio.",
        category:"الذكاء الاصطناعي والتطوير"
      },

      {
        image:"3.png",
        title:"قريباً: Eisen Calculator",
        description:"تحديث قادم سيشمل Eisen Calculator، مع أدوات وخصائص جديدة للحساب ضمن منظومة Alislamiah.",
        category:"تحديث قادم"
      },

      {
        image:"4.png",
        title:"اقترب موعد إطلاق Midad Beta",
        description:"استعدوا لإطلاق Midad Beta! أدوات رائعة ومفاتيح قوية وخدمات برمجية متقدمة ومعقدة، قريباً.",
        category:"قريباً"
      }

    ]
  },


  /* FRENCH */

  fr:{

    tag:"RÉSEAU ALISLAMIAH",

    heading:"Derniers événements et annonces",

    subtitle:"Découvrez les dernières conférences, événements, lancements et innovations d'Alislamiah.",

    footer:"© Réseau Alislamiah — Tous droits réservés",

    events:[

      {
        image:"5.png",
        link:"https://Alislamiah.github.io/Alislamiah-Events/Details.html",
        title:"Conférence Alislamiah Geloty",
        description:"Restez à l'écoute pour la conférence Alislamiah Geloty, qui aura bientôt lieu à 18h30.",
        category:"CONFÉRENCE À VENIR"
      },

      {
        image:"1.png",
        title:"Nouveauté sur Alislamiah AI Browser",
        description:"Essayez Ask Gemalot dans Alislamiah AI Browser et résumez les pages Web. Découvrez une expérience de navigation plus intelligente grâce à l'assistance de l'IA.",
        category:"NOUVELLE FONCTIONNALITÉ"
      },

      {
        image:"2.png",
        title:"Alislamiah lance le modèle d'IA GemalotGo",
        description:"Le réseau Alislamiah présente GemalotGo, son puissant modèle d'intelligence artificielle conçu pour les développeurs et les programmeurs dans Alislamiah API Studio.",
        category:"IA ET DÉVELOPPEMENT"
      },

      {
        image:"3.png",
        title:"Bientôt : Eisen Calculator",
        description:"Une prochaine mise à jour intégrera Eisen Calculator, avec de nouveaux outils et fonctionnalités de calcul dans l'écosystème Alislamiah.",
        category:"MISE À JOUR À VENIR"
      },

      {
        image:"4.png",
        title:"Le lancement de Midad Beta approche",
        description:"Préparez-vous pour Midad Beta ! Des outils impressionnants, des fonctionnalités puissantes et des services de programmation avancés arrivent bientôt.",
        category:"BIENTÔT DISPONIBLE"
      }

    ]
  }

};


/* RENDER APPLICATION */

function render(lang){

  const data=translations[lang];

  document.documentElement.lang=lang;

  document.documentElement.dir=
    lang==="ar"?"rtl":"ltr";

  document.getElementById("tag").textContent=data.tag;

  document.getElementById("heading").textContent=data.heading;

  document.getElementById("subtitle").textContent=data.subtitle;

  document.getElementById("footer").textContent=data.footer;


  document.getElementById("events").innerHTML=

    data.events.map(event=>{

      const card=`

        <article class="event">

          <img
            class="event-image"
            src="${event.image}"
            alt="${event.title}"
            loading="lazy"
          >

          <div class="event-content">

            <span class="event-number">
              ${event.category}
            </span>

            <h3>${event.title}</h3>

            <p>${event.description}</p>

          </div>

        </article>

      `;

      return event.link

        ? `<a class="event-link" href="${event.link}">${card}</a>`

        : card;

    }).join("");

}


/* LANGUAGE SYSTEM */

const language=document.getElementById("language");

language.value=
  localStorage.getItem("alislamiah_events_language") || "en";

render(language.value);


language.addEventListener("change",()=>{

  const selectedLanguage=language.value;

  localStorage.setItem(
    "alislamiah_events_language",
    selectedLanguage
  );

  render(selectedLanguage);

});

</script>

</body>
</html>
