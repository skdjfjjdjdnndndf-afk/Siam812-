<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Siam Khan | Khan Digital Agency - Professional Freelancer</title>
    <meta name="description" content="Official portfolio of Siam Khan from Khan Digital Agency. Providing top-notch digital services.">
    
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* --- CSS Variables & Reset --- */
        :root {
            --primary-color: #2563eb; /* Professional Blue */
            --primary-dark: #1e40af;
            --secondary-color: #0f172a; /* Dark Navy */
            --accent-color: #3b82f6;
            --text-color: #334155;
            --text-light: #64748b;
            --bg-light: #f8fafc;
            --white: #ffffff;
            --gradient: linear-gradient(135deg, #eff6ff 0%, #ffffff 100%);
            --shadow-sm: 0 1px 3px rgba(0,0,0,0.1);
            --shadow-md: 0 4px 6px -1px rgba(0,0,0,0.1);
            --shadow-lg: 0 10px 15px -3px rgba(0,0,0,0.1);
            --radius: 12px;
            --transition: all 0.3s ease;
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
            font-family: 'Inter', sans-serif;
            color: var(--text-color);
            line-height: 1.6;
            background-color: var(--white);
            overflow-x: hidden;
        }

        a { text-decoration: none; color: inherit; }
        ul { list-style: none; }
        img { max-width: 100%; display: block; }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* --- Buttons --- */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px 32px;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            border: 2px solid transparent;
            font-size: 1rem;
        }

        .btn-primary {
            background-color: var(--primary-color);
            color: var(--white);
            box-shadow: 0 4px 14px rgba(37, 99, 235, 0.3);
        }

        .btn-primary:hover {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(37, 99, 235, 0.4);
        }

        .btn-outline {
            background-color: transparent;
            border-color: var(--secondary-color);
            color: var(--secondary-color);
        }

        .btn-outline:hover {
            background-color: var(--secondary-color);
            color: var(--white);
            transform: translateY(-2px);
        }

        /* --- Section Headings --- */
        .section-header {
            text-align: center;
            margin-bottom: 60px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }

        .section-subtitle {
            color: var(--primary-color);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.85rem;
            margin-bottom: 10px;
            display: block;
        }

        .section-title {
            font-size: 2.5rem;
            color: var(--secondary-color);
            font-weight: 800;
            margin-bottom: 16px;
        }

        .section-desc {
            color: var(--text-light);
            font-size: 1.1rem;
        }

        /* --- Navigation --- */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background-color: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            box-shadow: var(--shadow-sm);
            padding: 15px 0;
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--secondary-color);
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .logo span { color: var(--primary-color); }

        .nav-links {
            display: flex;
            gap: 30px;
        }

        .nav-links a {
            font-weight: 500;
            color: var(--secondary-color);
            transition: var(--transition);
            font-size: 0.95rem;
        }

        .nav-links a:hover { color: var(--primary-color); }

        .mobile-toggle { display: none; font-size: 1.5rem; cursor: pointer; color: var(--secondary-color); }

        /* --- Hero Section --- */
        .hero {
            padding: 160px 0 100px;
            background: var(--gradient);
            min-height: 90vh;
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .hero-text h1 {
            font-size: 3.5rem;
            font-weight: 800;
            color: var(--secondary-color);
            line-height: 1.1;
            margin-bottom: 24px;
        }

        .hero-text .highlight { color: var(--primary-color); }

        .hero-text p {
            font-size: 1.2rem;
            color: var(--text-light);
            margin-bottom: 32px;
            max-width: 500px;
        }

        .hero-buttons { display: flex; gap: 16px; flex-wrap: wrap; }

        .hero-image {
            position: relative;
            display: flex;
            justify-content: center;
        }
        
        /* Updated Avatar Style */
        .avatar-placeholder {
            width: 400px; /* Increased size slightly for the image */
            height: 400px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: var(--shadow-lg);
            border: 8px solid var(--white);
            animation: float 6s ease-in-out infinite;
            overflow: hidden; /* Ensures image stays inside circle */
        }

        .avatar-placeholder img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
            100% { transform: translateY(0px); }
        }

        /* --- About Section --- */
        .section { padding: 100px 0; }
        .bg-light { background-color: var(--bg-light); }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .about-img {
            position: relative;
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow-lg);
        }

        .about-img img {
            width: 100%;
            height: auto;
            transform: scale(1.01); /* Prevents sub-pixel rendering lines */
            transition: transform 0.5s ease;
        }

        .about-img:hover img {
            transform: scale(1.05);
        }

        .about-features {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 30px;
        }

        .feature-box {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 600;
            color: var(--secondary-color);
        }

        .feature-box i { color: var(--primary-color); }

        /* --- Services --- */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: var(--white);
            padding: 40px 30px;
            border-radius: var(--radius);
            box-shadow: var(--shadow-sm);
            transition: var(--transition);
            border: 1px solid #f1f5f9;
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-lg);
            border-color: var(--primary-color);
        }

        .service-icon {
            width: 60px;
            height: 60px;
            background: #eff6ff;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: var(--primary-color);
            margin-bottom: 20px;
        }

        .service-card h3 { font-size: 1.25rem; margin-bottom: 10px; color: var(--secondary-color); }
        .service-card p { color: var(--text-light); font-size: 0.95rem; }

        /* --- Portfolio --- */
        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 30px;
        }

        .portfolio-card {
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow-md);
            position: relative;
            group: cursor-pointer;
        }

        .portfolio-img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            transition: var(--transition);
        }

        .portfolio-card:hover .portfolio-img {
            transform: scale(1.05);
        }

        .portfolio-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            padding: 20px;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            color: var(--white);
        }

        .portfolio-overlay h4 { font-size: 1.2rem; margin-bottom: 5px; }
        .portfolio-overlay span { font-size: 0.9rem; opacity: 0.9; }

        /* --- Why Choose Me / Process --- */
        .process-steps {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 30px;
            text-align: center;
        }

        .step-item {
            flex: 1;
            min-width: 200px;
            position: relative;
        }

        .step-number {
            font-size: 4rem;
            font-weight: 800;
            color: rgba(37, 99, 235, 0.1);
            line-height: 1;
            margin-bottom: -20px;
            position: relative;
            z-index: 0;
        }

        .step-content {
            position: relative;
            z-index: 1;
            padding-top: 20px;
        }

        /* --- Testimonials --- */
        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .testimonial-card {
            background: var(--white);
            padding: 30px;
            border-radius: var(--radius);
            box-shadow: var(--shadow-sm);
            border: 1px solid #f1f5f9;
        }

        .stars { color: #f59e0b; margin-bottom: 15px; font-size: 0.9rem; }
        .quote { font-style: italic; color: var(--text-light); margin-bottom: 20px; }
        .client-info h4 { font-size: 1rem; color: var(--secondary-color); }
        .client-info span { font-size: 0.85rem; color: var(--text-light); }

        /* --- Contact Section --- */
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            background: var(--white);
            padding: 50px;
            border-radius: 20px;
            box-shadow: var(--shadow-lg);
        }

        .contact-info-item {
            display: flex;
            align-items: center;
            gap: 20px;
            margin-bottom: 25px;
        }

        .icon-box {
            width: 50px;
            height: 50px;
            background: #eff6ff;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary-color);
            font-size: 1.2rem;
            flex-shrink: 0;
        }

        .contact-text h4 { color: var(--secondary-color); margin-bottom: 4px; }
        .contact-text a, .contact-text p { color: var(--text-light); font-size: 0.95rem; transition: 0.3s; }
        .contact-text a:hover { color: var(--primary-color); }

        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 15px;
            margin-bottom: 20px;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            font-family: inherit;
            outline: none;
            transition: var(--transition);
        }

        .contact-form input:focus, .contact-form textarea:focus {
            border-color: var(--primary-color);
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
        }

        /* --- Footer --- */
        footer {
            background: var(--secondary-color);
            color: var(--white);
            padding: 60px 0 20px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-logo { font-size: 1.5rem; font-weight: 800; margin-bottom: 15px; display: block; }
        .footer-text { color: #94a3b8; font-size: 0.9rem; margin-bottom: 20px; }
        
        .social-links { display: flex; gap: 15px; }
        .social-link {
            width: 40px;
            height: 40px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
        }
        .social-link:hover { background: var(--primary-color); transform: translateY(-3px); }

        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: #64748b;
            font-size: 0.9rem;
        }

        /* --- Responsive Design --- */
        @media (max-width: 991px) {
            .hero-text h1 { font-size: 2.8rem; }
            .hero-content, .about-grid, .contact-container { grid-template-columns: 1fr; }
            .hero { text-align: center; padding-top: 120px; }
            .hero-buttons { justify-content: center; }
            .hero-text p { margin: 0 auto 32px; }
            .about-img { order: -1; }
            .avatar-placeholder { width: 250px; height: 250px; margin: 0 auto; }
        }

        @media (max-width: 768px) {
            .nav-links { display: none; } /* Simplified for mobile */
            .mobile-toggle { display: block; }
            .section-title { font-size: 2rem; }
            .contact-container { padding: 30px; }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="container nav-container">
            <a href="#" class="logo">
                <i class="fa-solid fa-layer-group"></i> Khan<span>Digital</span>
            </a>
            <nav>
                <ul class="nav-links">
                    <li><a href="#hero">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#services">Services</a></li>
                    <li><a href="#portfolio">Portfolio</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
            <div class="mobile-toggle">
                <i class="fa-solid fa-bars"></i>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="hero">
        <div class="container hero-content">
            <div class="hero-text">
                <h1>I'm Siam Khan <br><span class="highlight">Digital Expert</span></h1>
                <p>Helping businesses grow with premium digital solutions. From strategy to execution, I deliver results that matter.</p>
                <div class="hero-buttons">
                    <a href="#contact" class="btn btn-primary"><i class="fa-brands fa-whatsapp"></i> Hire Me</a>
                    <a href="#portfolio" class="btn btn-outline">View Portfolio</a>
                </div>
            </div>
            <div class="hero-image">
                <!-- Image 1 (Black Suit) used here as Main Avatar -->
                <div class="avatar-placeholder">
                    <img src="https://z-cdn-media.chatglm.cn/files/980094e3-9e18-4e12-89c4-364490396f3b.png?auth_key=1868505014-bda7952f5a71406ca0a7d592efe71848-0-0eb279c1a289fb716dc5fb2d455c657b" alt="Siam Khan - Digital Expert">
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Bar -->
    <div class="stats-bar">
        <div class="container stats-grid">
            <div class="stat-item">
                <h3>3+</h3>
                <p>Years Experience</p>
            </div>
            <div class="stat-item">
                <h3>150+</h3>
                <p>Projects Done</p>
            </div>
            <div class="stat-item">
                <h3>100%</h3>
                <p>Client Satisfaction</p>
            </div>
        </div>
    </div>

    <!-- About Section -->
    <section class="section" id="about">
        <div class="container about-grid">
            <div class="about-img">
                 <!-- Image 2 (Grey Suit) used here as About Image -->
                 <img src="https://z-cdn-media.chatglm.cn/files/f17a43af-b72d-43b2-ab33-ce6ef1e8e469.png?auth_key=1868505014-f425631d86d248f4a97775be62d8279c-0-19be30e9d30895e8f5cf7072ed42f714" alt="Siam Khan - About Me">
            </div>
            <div class="about-text">
                <span class="section-subtitle">About Me</span>
                <h2 class="section-title">Passionate about creating digital success</h2>
                <p class="section-desc" style="margin-bottom: 20px;">
                    Hi, I am Siam Khan, the founder of Khan Digital Agency. I specialize in providing high-quality digital services tailored to your business needs. My goal is to help you stand out in the digital world with professional design and strategic marketing.
                </p>
                <div class="about-features">
                    <div class="feature-box"><i class="fa-solid fa-circle-check"></i> Professional Work</div>
                    <div class="feature-box"><i class="fa-solid fa-circle-check"></i> 24/7 Support</div>
                    <div class="feature-box"><i class="fa-solid fa-circle-check"></i> Fast Delivery</div>
                    <div class="feature-box"><i class="fa-solid fa-circle-check"></i> Best Price</div>
                </div>
                <br>
                <a href="#contact" class="btn btn-primary">Let's Talk</a>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="section bg-light" id="services">
        <div class="container">
            <div class="section-header">
                <span class="section-subtitle">My Services</span>
                <h2 class="section-title">What I Do For You</h2>
                <p class="section-desc">Comprehensive digital solutions to elevate your brand.</p>
            </div>
            <div class="services-grid">
                <!-- Service 1 -->
                <div class="service-card">
                    <div class="service-icon"><i class="fa-solid fa-code"></i></div>
                    <h3>Web Development</h3>
                    <p>Custom, responsive websites built with modern technologies to ensure performance and scalability.</p>
                </div>
                <!-- Service 2 -->
                <div class="service-card">
                    <div class="service-icon"><i class="fa-solid fa-paintbrush"></i></div>
                    <h3>Graphic Design</h3>
                    <p>Eye-catching visuals for social media, branding, and print that communicate your message effectively.</p>
                </div>
                <!-- Service 3 -->
                <div class="service-card">
                    <div class="service-icon"><i class="fa-solid fa-bullhorn"></i></div>
                    <h3>Digital Marketing</h3>
                    <p>Strategic campaigns to increase your reach, engagement, and conversion rates across platforms.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Portfolio Section -->
    <section class="section" id="portfolio">
        <div class="container">
            <div class="section-header">
                <span class="section-subtitle">Portfolio</span>
                <h2 class="section-title">Recent Works</h2>
                <p class="section-desc">A selection of my latest projects.</p>
            </div>
            <div class="portfolio-grid">
                <div class="portfolio-card">
                    <img src="https://picsum.photos/seed/web1/400/300" alt="Project 1" class="portfolio-img">
                    <div class="portfolio-overlay">
                        <h4>E-Commerce Website</h4>
                        <span>Web Development</span>
                    </div>
                </div>
                <div class="portfolio-card">
                    <img src="https://picsum.photos/seed/brand1/400/300" alt="Project 2" class="portfolio-img">
                    <div class="portfolio-overlay">
                        <h4>Brand Identity</h4>
                        <span>Graphic Design</span>
                    </div>
                </div>
                <div class="portfolio-card">
                    <img src="https://picsum.photos/seed/social1/400/300" alt="Project 3" class="portfolio-img">
                    <div class="portfolio-overlay">
                        <h4>Social Media Campaign</h4>
                        <span>Marketing</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Process Section -->
    <section class="section bg-light">
        <div class="container">
            <div class="section-header">
                <span class="section-subtitle">Process</span>
                <h2 class="section-title">How I Work</h2>
            </div>
            <div class="process-steps">
                <div class="step-item">
                    <div class="step-number">01</div>
                    <div class="step-content">
                        <h4>Discussion</h4>
                        <p>Understanding your needs.</p>
                    </div>
                </div>
                <div class="step-item">
                    <div class="step-number">02</div>
                    <div class="step-content">
                        <h4>Planning</h4>
                        <p>Creating a roadmap.</p>
                    </div>
                </div>
                <div class="step-item">
                    <div class="step-number">03</div>
                    <div class="step-content">
                        <h4>Execution</h4>
                        <p>Building the solution.</p>
                    </div>
                </div>
                <div class="step-item">
                    <div class="step-number">04</div>
                    <div class="step-content">
                        <h4>Delivery</h4>
                        <p>Final review & launch.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="section">
        <div class="container">
            <div class="section-header">
                <span class="section-subtitle">Testimonials</span>
                <h2 class="section-title">Client Feedback</h2>
            </div>
            <div class="testimonial-grid">
                <div class="testimonial-card">
                    <div class="stars"><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i></div>
                    <p class="quote">"Siam is a true professional. He delivered the project on time and the quality was top-notch. Highly recommended!"</p>
                    <div class="client-info">
                        <h4>John Doe</h4>
                        <span>CEO, TechCorp</span>
                    </div>
                </div>
                <div class="testimonial-card">
                    <div class="stars"><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i></div>
                    <p class="quote">"Great communication and skills. Khan Digital Agency transformed our online presence completely."</p>
                    <div class="client-info">
                        <h4>Sarah Smith</h4>
                        <span>Marketing Manager</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="section bg-light" id="contact">
        <div class="container">
            <div class="section-header">
                <span class="section-subtitle">Get In Touch</span>
                <h2 class="section-title">Let's Work Together</h2>
                <p class="section-desc">Have a project in mind? Contact me directly.</p>
            </div>
            
            <div class="contact-container">
                <!-- Contact Info -->
                <div class="contact-details">
                    <div class="contact-info-item">
                        <div class="icon-box"><i class="fa-brands fa-whatsapp"></i></div>
                        <div class="contact-text">
                            <h4>WhatsApp</h4>
                            <!-- Correctly formatted link for international dialing if needed, assuming BD local -->
                            <a href="https://wa.me/8801962473606" target="_blank">01962473606</a>
                        </div>
                    </div>
                    <div class="contact-info-item">
                        <div class="icon-box"><i class="fa-regular fa-envelope"></i></div>
                        <div class="contact-text">
                            <h4>Email</h4>
                            <a href="mailto:khandigitalagency@gmail.com">khandigitalagency@gmail.com</a>
                        </div>
                    </div>
                    <div class="contact-info-item">
                        <div class="icon-box"><i class="fa-brands fa-facebook-f"></i></div>
                        <div class="contact-text">
                            <h4>Facebook</h4>
                            <a href="https://facebook.com/siam.khan" target="_blank">Siam Khan</a>
                        </div>
                    </div>
                </div>

                <!-- Contact Form -->
                <form class="contact-form" onsubmit="event.preventDefault(); alert('Message sent successfully! (Demo)');">
                    <input type="text" placeholder="Your Name" required>
                    <input type="email" placeholder="Your Email" required>
                    <textarea rows="5" placeholder="Your Message" required></textarea>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">Send Message</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div>
                    <a href="#" class="footer-logo">Khan<span>Digital</span></a>
                    <p class="footer-text">Your trusted partner for digital growth. We build brands that last.</p>
                    <div class="social-links">
                        <a href="https://facebook.com/siam.khan" class="social-link"><i class="fa-brands fa-facebook-f"></i></a>
                        <a href="#" class="social-link"><i class="fa-brands fa-linkedin-in"></i></a>
                        <a href="#" class="social-link"><i class="fa-brands fa-instagram"></i></a>
                    </div>
                </div>
                <div>
                    <h4 style="margin-bottom: 20px; color:white;">Quick Links</h4>
                    <ul style="line-height: 2;">
                        <li><a href="#about" style="color:#94a3b8">About</a></li>
                        <li><a href="#services" style="color:#94a3b8">Services</a></li>
                        <li><a href="#portfolio" style="color:#94a3b8">Portfolio</a></li>
                        <li><a href="#contact" style="color:#94a3b8">Contact</a></li>
                    </ul>
                </div>
                <div>
                    <h4 style="margin-bottom: 20px; color:white;">Services</h4>
                    <ul style="line-height: 2;">
                        <li><span style="color:#94a3b8">Web Development</span></li>
                        <li><span style="color:#94a3b8">Graphic Design</span></li>
                        <li><span style="color:#94a3b8">SEO Optimization</span></li>
                        <li><span style="color:#94a3b8">Digital Marketing</span></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 Khan Digital Agency. All rights reserved by Siam Khan.</p>
            </div>
        </div>
    </footer>

    <!-- Simple Mobile Menu Script -->
    <script>
        const mobileToggle = document.querySelector('.mobile-toggle');
        const navLinks = document.querySelector('.nav-links');

        mobileToggle.addEventListener('click', () => {
            if (navLinks.style.display === 'flex') {
                navLinks.style.display = 'none';
            } else {
                navLinks.style.display = 'flex';
                navLinks.style.flexDirection = 'column';
                navLinks.style.position = 'absolute';
                navLinks.style.top = '70px';
                navLinks.style.left = '0';
                navLinks.style.width = '100%';
                navLinks.style.background = 'white';
                navLinks.style.padding = '20px';
                navLinks.style.boxShadow = '0 10px 10px rgba(0,0,0,0.1)';
            }
        });
    </script>
</body>
</html>
