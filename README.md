# Architext
Copywriting 
index.html.
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ArchiText – Wo Worte Marken bauen</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Header / Hero -->
  <header class="hero">
    <img src="Logo archtext .png" alt="ArchiText Logo" class="logo">
    <h1>Wir bauen Marken mit Worten, die wirken.</h1>
    <p class="subline">
      Als Copywriting-Experten helfen wir Unternehmen, ihre Botschaft klar, überzeugend und einprägsam zu kommunizieren.
    </p>
    <form class="email-form">
      <input type="email" placeholder="Deine E-Mail-Adresse" required>
      <button type="submit">Gratis Call sichern</button>
    </form>
  </header>

  <!-- Über uns -->
  <section class="about">
    <h2>Über uns</h2>
    <p>
      ArchiText ist mehr als ein Name – es ist unser Versprechen.  
      Wir sind Copywriter, die Sprache nicht nur als Werkzeug, sondern als Architektur für starke Marken begreifen.  
      Mit präzisen Worten schaffen wir Vertrauen, Differenzierung und Wirkung.
    </p>
  </section>

  <!-- Leistungen -->
  <section class="services">
    <h2>Unsere Leistungen</h2>
    <ul>
      <li><strong>LinkedIn-Beiträge:</strong> Sichtbarkeit aufbauen, Reichweite steigern, Markenbotschaften auf den Punkt bringen.</li>
      <li><strong>Stellenanzeigen:</strong> Texte, die Talente anziehen – klar, modern und authentisch.</li>
      <li><strong>Website-Texte & Relaunch:</strong> Inhalte, die überzeugen, Vertrauen schaffen und verkaufen.</li>
    </ul>
  </section>

  <!-- Testimonials -->
  <section class="testimonials">
    <h2>Stimmen unserer Kunden</h2>
    <div class="testimonial">
      <p>„Dank ArchiText haben unsere LinkedIn-Posts erstmals echte Resonanz erzeugt. Wir gewinnen regelmäßig neue Kundenanfragen.“</p>
      <span>– Max M., Marketing-Leiter</span>
    </div>
    <div class="testimonial">
      <p>„Unsere Stellenanzeigen wirken jetzt authentisch und professionell. Die Bewerbungen sind nicht nur mehr, sondern auch qualitativ besser.“</p>
      <span>– Sarah L., HR-Managerin</span>
    </div>
    <div class="testimonial">
      <p>„Die Neufassung unserer Website hat unser Branding auf ein neues Level gehoben. Texte, die unsere Vision endlich klar transportieren.“</p>
      <span>– Daniel K., Geschäftsführer</span>
    </div>
  </section>

  <!-- Kontakt -->
  <section class="contact">
    <h2>Kontaktiere uns</h2>
    <p>
      Trag dich ein und sichere dir einen kostenlosen 10-Minuten-Zoom-Call.  
      Wir analysieren deine Texte und geben dir sofort umsetzbare Tipps.
    </p>
    <form class="contact-form">
      <input type="text" placeholder="Dein Name" required>
      <input type="email" placeholder="Deine E-Mail-Adresse" required>
      <textarea placeholder="Deine Nachricht"></textarea>
      <button type="submit">Gratis Call sichern</button>
    </form>
  </section>

  <!-- Footer -->
  <footer>
    <img src="Logo archtext .png" alt="ArchiText Logo" class="footer-logo">
    <p>© 2025 ArchiText – Wo Worte Marken bauen</p>
    <p>Kontakt: <a href="mailto:ozrojcan@gmail.com">ozrojcan@gmail.com</a></p>
  </footer>
</body>
</html>
style.css.
/* Grundlayout */
body {
  font-family: "Helvetica Neue", Arial, sans-serif;
  margin: 0;
  padding: 0;
  line-height: 1.6;
  color: #333;
  background: #f9f9f9;
}

h1, h2 {
  margin-bottom: 1rem;
  color: #1a3a5f; /* dunkles Blau passend zum Logo */
}

p {
  margin-bottom: 1rem;
}

section {
  padding: 3rem 1.5rem;
  max-width: 900px;
  margin: auto;
}

/* Header / Hero */
.hero {
  background: linear-gradient(135deg, #1a3a5f, #345d9d);
  color: white;
  text-align: center;
  padding: 4rem 2rem;
}

.hero .logo {
  max-width: 160px;
  margin-bottom: 1.5rem;
}

.hero h1 {<img width="1024" height="1024" alt="Logo archtext " src="https://github.com/user-attachments/assets/bb6e96c6-608a-44de-a1e0-090efe9348d3" />

  font-size: 2rem;
  margin-bottom: 1rem;
}

.hero .subline {
  font-size: 1.2rem;
  margin-bottom: 2rem;
}

/* E-Mail Feld im Hero */
.email-form {
  display: flex;
  justify-content: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.email-form input {
  padding: 0.75rem;
  border: none;
  border-radius: 4px;
  min-width: 250px;
}

.email-form button {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 4px;
  background: #ffb400; /* Akzentfarbe */
  color: #1a3a5f;
  font-weight: bold;
  cursor: pointer;
}

.email-form button:hover {
  background: #ffc94d;
}

/* Testimonials */
.testimonials {
  background: #fff;
  border-top: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
}

.testimonial {
  margin-bottom: 2rem;
  padding: 1rem;
  background: #f1f5fb;
  border-radius: 8px;
}

.testimonial span {
  display: block;
  margin-top: 0.5rem;
  font-size: 0.9rem;
  color: #555;
}

/* Kontaktformular */
.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 500px;
  margin: auto;
}

.contact-form input,
.contact-form textarea {
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.contact-form button {
  padding: 0.75rem;
  border: none;
  border-radius: 4px;
  background: #1a3a5f;
  color: white;
  font-weight: bold;
  cursor: pointer;
}

.contact-form button:hover {
  background: #345d9d;
}

/* Footer */
footer {
  text-align: center;
  padding: 2rem;
  background: #1a3a5f;
  color: white;
}

.footer-logo {
  max-width: 100px;
  margin-bottom: 1rem;
}
