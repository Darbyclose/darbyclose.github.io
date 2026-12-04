---
permalink: /
title: ""
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<style>
.personal-home {
  max-width: 1000px;
  margin: 0 auto;
  color: #344A32;
}

.home-intro {
  display: grid;
  grid-template-columns: 1.7fr 1fr;
  gap: 45px;
  align-items: center;
  padding: 35px 0 45px;
}

.home-eyebrow {
  font-size: 11px;
  letter-spacing: 2px;
  font-weight: 600;
  color: #922F65;
  text-transform: uppercase;
  margin-bottom: 18px;
}

.home-intro h1 {
  font-family: Georgia, serif;
  font-size: clamp(38px, 5vw, 65px);
  font-weight: normal;
  line-height: 1.1;
  letter-spacing: -2px;
  margin: 0 0 25px;
  color: #344A32;
}

.home-intro h1 span {
  color: #922F65;
}

.home-intro p {
  font-size: 17px;
  line-height: 1.8;
}

.home-portrait {
  background: #D6E4B5;
  padding: 12px;
}

.home-portrait img {
  width: 100%;
  display: block;
}

.home-contact {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin-top: 25px;
  font-size: 14px;
}

.home-contact a {
  color: #922F65;
  text-decoration: none;
  border-bottom: 1px solid #E6A3C3;
}

.home-section {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 40px;
  padding: 40px 0;
  border-top: 1px solid #B8C69B;
}

.home-section-number {
  color: #922F65;
  font-family: Georgia, serif;
  font-size: 20px;
  margin-bottom: 12px;
}

.home-section h2 {
  font-family: Georgia, serif;
  font-size: 29px;
  font-weight: normal;
  line-height: 1.2;
  margin: 0;
  border: none;
  color: #344A32;
}

.home-section p {
  font-size: 16px;
  line-height: 1.8;
  margin-top: 0;
}

.home-button {
  display: inline-block;
  background: #344A32;
  color: #F9F6E9 !important;
  padding: 12px 23px;
  border-radius: 25px;
  text-decoration: none !important;
  font-size: 14px;
  margin-top: 10px;
}

.home-button:hover {
  background: #922F65;
}

@media (max-width: 700px) {
  .home-intro {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .home-portrait {
    max-width: 280px;
  }

  .home-section {
    grid-template-columns: 1fr;
    gap: 20px;
    padding: 30px 0;
  }

  .home-section h2 {
    font-size: 26px;
  }
}
.home-contact {
  align-items: flex-start;
}

.email-dropdown {
  font-size: 14px;
}

.email-dropdown summary {
  cursor: pointer;
  list-style: none;
  color: var(--maroon);
  border-bottom: 1px solid var(--orange);
  display: inline-block;
}

.email-dropdown summary::-webkit-details-marker {
  display: none;
}

.email-dropdown summary::after {
  content: " ▾";
}

.email-dropdown[open] summary::after {
  content: " ▴";
}

.email-dropdown .email-options {
  display: none;
}

.email-dropdown[open] .email-options {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  padding-top: 12px;
}

.email-options a {
  font-size: 13px;
}

.email-address {
  font-size: 12px;
  color: var(--brown);
}
  
</style>

<div class="personal-home">

  <div class="home-intro">
    <div>
      <div class="home-eyebrow">
        Virginia Tech · Class of 2027
      </div>

      <h1>Hi, I'm<br><span>Darby Close.</span></h1>

      <p>I'm originally from Atlanta, Georgia, and am a senior at Virginia Tech studying Communication with a minor in Sociology. I'm a naturally curious and creative person who loves meeting new people, taking on new challenges, and getting involved in just about anything I can. Throughout college, I've had the opportunity to explore many of my interests, from marketing and public relations to music and comedy.</p>

      <div class="home-contact">

  <details class="email-dropdown">
    <summary>Email Me</summary>

    <div class="email-options">
      <a href="https://mail.google.com/mail/?view=cm&fs=1&to=close.darby@gmail.com" target="_blank" rel="noopener">Gmail ↗</a>

      <a href="https://outlook.office.com/mail/deeplink/compose?to=close.darby@gmail.com" target="_blank" rel="noopener">Outlook ↗</a>

      <a href="mailto:close.darby@gmail.com">Mail App ↗</a>

      <span class="email-address">close.darby@gmail.com</span>
    </div>
  </details>

  <a href="https://www.linkedin.com/in/darby-close" target="_blank" rel="noopener">LinkedIn</a>

  <a href="{{ '/cv/' | relative_url }}">Résumé</a>

</div>

    </div>

    <div class="home-portrait">
      <img src="{{ '/images/bio-photo.jpg' | relative_url }}" alt="Darby Close">
    </div>
  </div>

  <section class="home-section">
    <div>
      <div class="home-section-number">01</div>
      <h2>Outside the Classroom</h2>
    </div>

    <div>
      <p>I'm the president of Virginia Tech's Improv Club, which has been one of my favorite parts of my college experience. Improv has taught me a lot about leadership, collaboration, listening, and being comfortable with the unexpected. I love that you can walk onto a stage with absolutely no idea what is going to happen and create something with the people around you.</p>

      <p>Music is also a huge part of my life. I'm a DJ at WUVT, Virginia Tech's student-run radio station, where I also serve as the Director of PR and Social Media. Being involved with WUVT has allowed me to combine my love of music with my interest in communication. I love discovering new music, sharing it with other people, and being part of a community that appreciates music as much as I do.</p>

      <p>I've also been a member of Alpha Delta Pi throughout my time at Virginia Tech. Outside of my campus involvement, I enjoy baking, arts and crafts, and spending time with my friends.</p>
    </div>
  </section>

  <section class="home-section">
    <div>
      <div class="home-section-number">02</div>
      <h2>Professional Experience</h2>
    </div>

    <div>
      <p>I currently work as a brand ambassador for Anheuser-Busch at Virginia Tech. Through this position, I've developed an interest in sales, marketing, and brand activation. One of my favorite parts of the job is getting to meet new people and build relationships throughout the Blacksburg community.</p>

      <p>I previously worked as a football recruiting intern with Virginia Tech Athletics, where I gained experience in event coordination, logistics, and working with recruits and their families.</p>

      <p>As I approach graduation, I'm excited to continue exploring opportunities in marketing, public relations, and brand activation.</p>

      <a class="home-button" href="{{ '/cv/' | relative_url }}">View my résumé &#8599;</a>
    </div>
  </section>

  <section class="home-section">
    <div>
      <div class="home-section-number">03</div>
      <h2>About This Portfolio</h2>
    </div>

    <div>
      <p>This portfolio is a collection of my academic, professional, and creative work throughout my four years at Virginia Tech. It includes projects ranging from academic research and interactive website design to video production and social media.</p>

      <p>Each project represents a different interest of mine and reflects how my skills and understanding of communication have developed throughout college.</p>

      <p>I hope that through exploring this portfolio, you get to know a little more about me, both as a communicator and as a person!</p>

      <a class="home-button" href="{{ '/portfolio/' | relative_url }}">Explore my portfolio &#8599;</a>
    </div>
  </section>

</div>
