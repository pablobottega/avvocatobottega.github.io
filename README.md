# avvocatobottega.github.io
Sito Studio Legale
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Avvocato del Lavoro a Conegliano - L'avv. Pablo Bottega offre assistenza legale in licenziamenti, mobbing, contratti, buste paga non pagate, vertenze lavorative.">
    <meta name="keywords" content="avvocato del lavoro, Conegliano, Monfalcone, diritto del lavoro, licenziamenti, mobbing">
    <title>Avv. Pablo Bottega | Specialisti in Diritto del Lavoro | Conegliano • Monfalcone</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f9f9f9;
        }

        /* Header & Navigation */
        header {
            background: #1a3a52;
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: white;
            text-decoration: none;
        }

        .logo span {
            color: #ffc107;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #ffc107;
        }

        @media (max-width: 768px) {
            nav ul {
                flex-direction: column;
                gap: 1rem;
            }

            nav {
                flex-direction: column;
                gap: 1rem;
            }
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #1a3a52 0%, #2d5a7a 100%);
            color: white;
            padding: 5rem 2rem;
            text-align: center;
        }

        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .hero h2 {
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            color: #ffc107;
            font-weight: 300;
        }

        .hero p {
            font-size: 1.1rem;
            margin-bottom: 2rem;
            line-height: 1.8;
        }

        .cta-button {
            display: inline-block;
            background: #ffc107;
            color: #1a3a52;
            padding: 0.8rem 2rem;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            transition: background 0.3s;
        }

        .cta-button:hover {
            background: #ffb300;
        }

        /* Services Section */
        .services {
            padding: 4rem 2rem;
            background: white;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            margin-bottom: 3rem;
            color: #1a3a52;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: #f9f9f9;
            padding: 2rem;
            border-radius: 8px;
            border-left: 5px solid #ffc107;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 16px rgba(0,0,0,0.1);
        }

        .service-card h3 {
            color: #1a3a52;
            margin-bottom: 1rem;
        }

        .service-card p {
            color: #666;
            font-size: 0.95rem;
        }

        /* Team Section */
        .team {
            padding: 4rem 2rem;
            background: #f9f9f9;
        }

        .team-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .team-member {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .team-member:hover {
            transform: translateY(-5px);
        }

        .team-member img {
            width: 100%;
            height: 350px;
            object-fit: cover;
            background: #e0e0e0;
        }

        .team-info {
            padding: 1.5rem;
            text-align: center;
        }

        .team-info h3 {
            color: #1a3a52;
            margin-bottom: 0.5rem;
        }

        .team-info p {
            color: #666;
            font-size: 0.9rem;
        }

        /* Contact Section */
        .contact {
            padding: 4rem 2rem;
            background: white;
        }

        .contact-wrapper {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: start;
        }

        .contact-info {
            background: #f9f9f9;
            padding: 2rem;
            border-radius: 8px;
        }

        .contact-info h3 {
            color: #1a3a52;
            margin-bottom: 1.5rem;
        }

        .contact-item {
            margin-bottom: 1.5rem;
        }

        .contact-item strong {
            color: #1a3a52;
            display: block;
            margin-bottom: 0.5rem;
        }

        .contact-item a {
            color: #ffc107;
            text-decoration: none;
        }

        .contact-item a:hover {
            text-decoration: underline;
        }

        .map-container {
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            height: 400px;
        }

        .map-container iframe {
            width: 100%;
            height: 100%;
            border: none;
        }

        @media (max-width: 768px) {
            .contact-wrapper {
                grid-template-columns: 1fr;
            }

            .map-container {
                height: 300px;
            }
        }

        /* Footer */
        footer {
            background: #1a3a52;
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 3rem;
        }

        .social-links {
            margin-bottom: 1rem;
        }

        .social-links a {
            color: white;
            margin: 0 1rem;
            text-decoration: none;
            font-size: 1.2rem;
            transition: color 0.3s;
        }

        .social-links a:hover {
            color: #ffc107;
        }

        footer p {
            font-size: 0.9rem;
            color: #ccc;
        }

        /* Utilities */
        .highlight {
            color: #ffc107;
            font-weight: bold;
        }

        .text-muted {
            color: #999;
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <div class="container">
            <nav>
                <a href="#" class="logo">Studio Legale <span>Bottega</span></a>
                <ul>
                    <li><a href="#chi-siamo">Chi siamo</a></li>
                    <li><a href="#servizi">Servizi</a></li>
                    <li><a href="#team">Team</a></li>
                    <li><a href="#contatti">Contatti</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>LA BOTTEGA DEL LAVORO</h1>
            <h2>Difendiamo i Tuoi Diritti</h2>
            <p>Assistenza legale specializzata in diritto del lavoro a Conegliano e Monfalcone.<br>
            Licenziamenti, mobbing, contratti, buste paga non pagate, vertenze lavorative.</p>
            <a href="#contatti" class="cta-button">Contattaci Subito</a>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="servizi">
        <div class="container">
            <h2 class="section-title">I Nostri Servizi</h2>
            <div class="services-grid">
                <div class="service-card">
                    <h3>✓ Assistenza Legale Specializzata</h3>
                    <p>Consulenza e ricorsi in materia di diritto del lavoro. Specialisti in licenziamenti, mobbing e controversie contrattuali.</p>
                </div>
                <div class="service-card">
                    <h3>✓ Rielaborazione Buste Paga</h3>
                    <p>Analisi dettagliata e relazione peritale per verificare la corretta applicazione dei CCNL e rivendicare le differenze retributive.</p>
                </div>
                <div class="service-card">
                    <h3>✓ Ricorsi e Vertenze</h3>
                    <p>Assistenza completa in tutte le fasi processuali davanti ai giudici del lavoro, dalla fase conciliativa ai ricorsi in Cassazione.</p>
                </div>
                <div class="service-card">
                    <h3>✓ Consulenza Rapida</h3>
                    <p>Risposte veloci e professionali alle tue domande legali. Pronti a difendere i tuoi interessi con dedizione e competenza.</p>
                </div>
                <div class="service-card">
                    <h3>✓ Settore Trasporti e Logistica</h3>
                    <p>Specializzati nel diritto del lavoro del settore trasporti, appalti e metalmeccanico con esperienza maturata nel tempo.</p>
                </div>
                <div class="service-card">
                    <h3>✓ Procedure Amministrative</h3>
                    <p>Ricorsi e procedimenti amministrativi davanti ad enti pubblici, INPS, INAIL e organi di controllo del lavoro.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Team Section -->
    <section class="team" id="team">
        <div class="container">
            <h2 class="section-title">I Professionisti dello Studio</h2>
            <div class="team-grid">
                <div class="team-member">
                    <div style="background: #e0e0e0; height: 350px; display: flex; align-items: center; justify-content: center; font-size: 3rem; color: #bbb;">
                        👩‍⚖️
                    </div>
                    <div class="team-info">
                        <h3>Avv. Silvia Mattana</h3>
                        <p>Specialista in Diritto del Lavoro</p>
                    </div>
                </div>
                <div class="team-member">
                    <div style="background: #e0e0e0; height: 350px; display: flex; align-items: center; justify-content: center; font-size: 3rem; color: #bbb;">
                        👨‍⚖️
                    </div>
                    <div class="team-info">
                        <h3>Avv. Pablo Bottega</h3>
                        <p>Specialista in Diritto del Lavoro</p>
                    </div>
                </div>
                <div class="team-member">
                    <div style="background: #e0e0e0; height: 350px; display: flex; align-items: center; justify-content: center; font-size: 3rem; color: #bbb;">
                        👩‍⚖️
                    </div>
                    <div class="team-info">
                        <h3>Avv. Martina Pieropan</h3>
                        <p>Specialista in Diritto del Lavoro</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contatti">
        <div class="container">
            <h2 class="section-title">Contattaci</h2>
            <div class="contact-wrapper">
                <div class="contact-info">
                    <h3>Informazioni di Contatto</h3>
                    
                    <div class="contact-item">
                        <strong>Sede Principale</strong>
                        Via F. Cristofoli n. 1<br>
                        31015 Conegliano (TV)
                    </div>

                    <div class="contact-item">
                        <strong>Sede Secondaria</strong>
                        Via 25 Aprile n. 46<br>
                        34074 Monfalcone (GO)
                    </div>

                    <div class="contact-item">
                        <strong>Telefono</strong>
                        <a href="tel:+390438196170">0438 1961704</a><br>
                        <a href="tel:+393928306254">392 8306254</a>
                    </div>

                    <div class="contact-item">
                        <strong>Email</strong>
                        <a href="mailto:pablobottega@gmail.com">pablobottega@gmail.com</a>
                    </div>

                    <div class="contact-item" style="margin-top: 2rem;">
                        <strong>Seguici sui Social</strong>
                        <div class="social-links" style="margin-top: 1rem;">
                            <a href="https://www.instagram.com/studiolegalebottega/" target="_blank">Instagram</a>
                            <a href="https://www.facebook.com/profile.php?id=100071308277516" target="_blank">Facebook</a>
                        </div>
                    </div>
                </div>

                <div class="map-container">
                    <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2758.7982634847397!2d12.304599!3d45.896471!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x477915261b858975%3A0x4d258e0ba328bcfe!2sVia%20F.%20Cristofoli%2C%201%2C%2031015%20Conegliano%20TV!5e0!3m2!1sit!2sit!4v1234567890" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="social-links">
                <a href="https://www.instagram.com/studiolegalebottega/" target="_blank">📱 Instagram</a>
                <a href="https://www.facebook.com/profile.php?id=100071308277516" target="_blank">f Facebook</a>
            </div>
            <p>&copy; 2024 Studio Legale Pablo Bottega. Tutti i diritti riservati.</p>
            <p class="text-muted">Specialisti in Diritto del Lavoro • Conegliano • Monfalcone</p>
        </div>
    </footer>
</body>
</html>
