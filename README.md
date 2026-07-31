# specs-advisory
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SPECS Advisory Group | Strategic Planning & Evaluation Continuum Solutions</title>
    <!-- Google Fonts & Font Awesome Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&family=Merriweather:wght@400;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        /* CSS RESET & VARIABLES */
        :root {
            --primary: #0F2C59;
            --secondary: #005B94;
            --accent: #D4AF37;
            --text-dark: #1A1A1A;
            --text-light: #666666;
            --bg-light: #F8F9FA;
            --white: #FFFFFF;
            --font-heading: 'Merriweather', serif;
            --font-body: 'Inter', sans-serif;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-body);
            color: var(--text-dark);
            line-height: 1.6;
            background-color: var(--white);
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        /* NAVIGATION */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            z-index: 1000;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 2rem;
        }

        .logo {
            font-family: var(--font-heading);
            font-size: 1.4rem;
            font-weight: 700;
            color: var(--primary);
        }

        .logo span {
            color: var(--secondary);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            font-weight: 600;
            font-size: 0.95rem;
            color: var(--text-dark);
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--secondary);
        }

        .btn-nav {
            background: var(--primary);
            color: var(--white) !important;
            padding: 0.6rem 1.2rem;
            border-radius: 4px;
            transition: background 0.3s !important;
        }

        .btn-nav:hover {
            background: var(--secondary) !important;
        }

        /* HERO SECTION */
        .hero {
            padding: 160px 2rem 100px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: var(--white);
            text-align: center;
        }

        .hero-content {
            max-width: 900px;
            margin: 0 auto;
        }

        .hero h1 {
            font-family: var(--font-heading);
            font-size: 2.8rem;
            margin-bottom: 1.5rem;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            opacity: 0.9;
            font-weight: 300;
        }

        .btn-primary {
            background: var(--accent);
            color: var(--primary);
            padding: 0.8rem 2rem;
            font-weight: 700;
            border-radius: 4px;
            display: inline-block;
            transition: opacity 0.3s;
        }

        .btn-primary:hover {
            opacity: 0.9;
        }

        /* SECTIONS GENERAL */
        section {
            padding: 5rem 2rem;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-title h2 {
            font-family: var(--font-heading);
            font-size: 2.2rem;
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .section-title p {
            color: var(--text-light);
            font-size: 1.05rem;
        }

        /* ABOUT SECTION */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }

        .about-box {
            background: var(--bg-light);
            padding: 2.5rem;
            border-radius: 8px;
            border-left: 4px solid var(--secondary);
        }

        .about-box h3 {
            font-family: var(--font-heading);
            color: var(--primary);
            margin-bottom: 1rem;
            font-size: 1.4rem;
        }

        /* SERVICES SECTION */
        .services {
            background: var(--bg-light);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: var(--white);
            padding: 2.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
        }

        .service-icon {
            font-size: 2.5rem;
            color: var(--secondary);
            margin-bottom: 1.2rem;
        }

        .service-card h3 {
            font-family: var(--font-heading);
            color: var(--primary);
            margin-bottom: 0.8rem;
            font-size: 1.25rem;
        }

        .service-card p {
            color: var(--text-light);
            font-size: 0.95rem;
        }

        /* ADVANTAGES & CLIENTS */
        .advantages-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .adv-card {
            text-align: center;
            padding: 2rem;
        }

        .adv-card i {
            font-size: 2rem;
            color: var(--accent);
            margin-bottom: 1rem;
            background: var(--primary);
            width: 60px;
            height: 60px;
            line-height: 60px;
            border-radius: 50%;
        }

        /* FOUNDER SECTION */
        .leadership {
            background: var(--white);
        }

        .founder-card {
            max-width: 800px;
            margin: 0 auto;
            background: var(--bg-light);
            padding: 3rem;
            border-radius: 8px;
            display: flex;
            gap: 2rem;
            align-items: center;
        }

        .founder-info h3 {
            font-family: var(--font-heading);
            color: var(--primary);
            font-size: 1.5rem;
        }

        .founder-info .title {
            color: var(--secondary);
            font-weight: 600;
            margin-bottom: 1rem;
        }

        /* FOOTER & CONTACT */
        footer {
            background: var(--primary);
            color: var(--white);
            padding: 4rem 2rem 2rem;
        }

        .footer-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr;
            gap: 3rem;
            margin-bottom: 3rem;
        }

        .footer-about h3 {
            font-family: var(--font-heading);
            margin-bottom: 1rem;
        }

        .footer-about p {
            opacity: 0.8;
            font-size: 0.95rem;
        }

        .footer-links h4 {
            margin-bottom: 1rem;
            color: var(--accent);
        }

        .footer-links ul {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.5rem;
            opacity: 0.8;
        }

        .footer-bottom {
            max-width: 1200px;
            margin: 0 auto;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            text-align: center;
            font-size: 0.85rem;
            opacity: 0.7;
        }

        /* RESPONSIVE DESIGN */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            
            .hero h1 {
                font-size: 2rem;
            }

            .about-grid {
                grid-template-columns: 1fr;
            }

            .founder-card {
                flex-direction: column;
                text-align: center;
            }

            .footer-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <!-- NAVIGATION HEADER -->
    <header>
        <div class="nav-container">
            <a href="#" class="logo">SPECS <span>Advisory Group</span></a>
            <ul class="nav-links">
                <li><a href="#about">About Us</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#advantages">Why Us</a></li>
                <li><a href="#leadership">Leadership</a></li>
                <li><a href="#contact" class="btn-nav">Contact Us</a></li>
            </ul>
        </div>
    </header>

    <!-- HERO SECTION -->
    <section class="hero">
        <div class="hero-content">
            <h1>Driving Strategy, Performance & Impact</h1>
            <p>Strategic Planning & Evaluation Continuum Solutions (SPECS) provides high-level advisory, procurement, and analytical services to governments, donors, and development organizations worldwide.</p>
            <a href="#contact" class="btn-primary">Partner With Us</a>
        </div>
    </section>

    <!-- ABOUT SECTION -->
    <section id="about">
        <div class="container">
            <div class="section-title">
                <h2>Company Overview</h2>
                <p>Delivering evidence-based solutions for complex global challenges.</p>
            </div>
            <div class="about-grid">
                <div class="about-box">
                    <h3><i class="fa-solid fa-bullseye" style="color: var(--secondary); margin-right: 8px;"></i> Our Mission</h3>
                    <p>To drive strategy, performance, and impact through rigorous, evidence-based solutions tailored to the needs of public, private, and non-profit sector stakeholders.</p>
                </div>
                <div class="about-box">
                    <h3><i class="fa-solid fa-eye" style="color: var(--secondary); margin-right: 8px;"></i> Our Vision</h3>
                    <p>To become a trusted global advisory partner known for excellence in institutional strengthening, policy development, and adaptive program management.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- SERVICES SECTION -->
    <section id="services" class="services">
        <div class="container">
            <div class="section-title">
                <h2>Core Advisory Services</h2>
                <p>Comprehensive consulting capabilities across the program management lifecycle.</p>
            </div>
            <div class="services-grid">
                
                <div class="service-card">
                    <div class="service-icon"><i class="fa-solid fa-compass"></i></div>
                    <h3>Strategic Planning</h3>
                    <p>Facilitating long-term strategic roadmaps, organizational alignment, and adaptive management framework design.</p>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i class="fa-solid fa-chart-line"></i></div>
                    <h3>Monitoring, Evaluation & Learning (MEL)</h3>
                    <p>Designing robust performance monitoring systems, conducting rigorous impact evaluations, and embedding continuous learning protocols.</p>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i class="fa-solid fa-scale-balanced"></i></div>
                    <h3>Public Policy & Economic Analysis</h3>
                    <p>Conducting macroeconomic evaluations, econometric forecasting, and policy analysis to guide evidence-based governance.</p>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i class="fa-solid fa-file-contract"></i></div>
                    <h3>Procurement & Compliance</h3>
                    <p>Fiduciary oversight, compliance management, and procurement advisory services aligned with international and federal standards.</p>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i class="fa-solid fa-list-check"></i></div>
                    <h3>Program & Project Management</h3>
                    <p>End-to-end program delivery oversight, risk management, and quality assurance for multi-stakeholder initiatives.</p>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i class="fa-solid fa-building-columns"></i></div>
                    <h3>Capacity Building</h3>
                    <p>Institutional strengthening, technical assistance, and custom training programs designed to enhance operational sustainability.</p>
                </div>

            </div>
        </div>
    </section>

    <!-- COMPETITIVE ADVANTAGE & TARGET CLIENTS -->
    <section id="advantages">
        <div class="container">
            <div class="section-title">
                <h2>Why Choose SPECS Advisory Group</h2>
                <p>Combining deep sector expertise with an agile, client-centered operating model.</p>
            </div>
            <div class="advantages-grid">
                <div class="adv-card">
                    <i class="fa-solid fa-award"></i>
                    <h3>Deep Expertise</h3>
                    <p>Proven track record in policy analysis, economics, international development, and fiduciary management.</p>
                </div>
                <div class="adv-card">
                    <i class="fa-solid fa-network-wired"></i>
                    <h3>Lean Consulting Model</h3>
                    <p>Agile structure leveraging a vast network of subject matter experts and senior associates to ensure efficiency.</p>
                </div>
                <div class="adv-card">
                    <i class="fa-solid fa-handshake"></i>
                    <h3>Trusted Client Partners</h3>
                    <p>Tailored solutions targeting Department of State-funded programs, federal agencies, international NGOs, and private foundations.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- LEADERSHIP SECTION -->
    <section id="leadership" class="leadership">
        <div class="container">
            <div class="section-title">
                <h2>Executive Leadership</h2>
            </div>
            <div class="founder-card">
                <div class="founder-info">
                    <h3>Fritz Pierre</h3>
                    <div class="title">Founder & Chief Executive Officer</div>
                    <p>Fritz Pierre leads SPECS Advisory Group with extensive executive experience in international development, strategic policy implementation, program evaluation, and fiduciary oversight. Under his leadership, SPECS provides governments, international organizations, and corporate partners with high-impact, data-driven solutions.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- FOOTER / CONTACT SECTION -->
    <footer id="contact">
        <div class="footer-grid">
            <div class="footer-about">
                <h3>SPECS Advisory Group</h3>
                <p>Strategic Planning and Evaluation Continuum Solutions (SPECS) is a trusted partner for governments, international donors, NGOs, and private sector leaders seeking institutional growth and measurable performance.</p>
            </div>
            <div class="footer-links">
                <h4>Core Practice Areas</h4>
                <ul>
                    <li>Strategic Planning</li>
                    <li>MEL Systems</li>
                    <li>Public Policy & Economics</li>
                    <li>Procurement & Compliance</li>
                </ul>
            </div>
            <div class="footer-links">
                <h4>Contact</h4>
                <ul>
                    <li><i class="fa-solid fa-envelope"></i> info@specs-advisory.com</li>
                    <li><i class="fa-solid fa-globe"></i> www.specs-advisory.com</li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2026 SPECS Advisory Group. All rights reserved.</p>
        </div>
    </footer>

</body>
</html>

