<!DOCTYPE html>
<html lang="so">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shimpirka Academy - Koorsooyinka Kala Duwan</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #2c3e50;
            --secondary-color: #3498db;
            --accent-color: #e74c3c;
            --tech-color: #9b59b6;
            --business-color: #2ecc71;
            --creative-color: #f39c12;
            --language-color: #1abc9c;
            --health-color: #e74c3c;
            --education-color: #34495e;
            --trade-color: #16a085;
            --agriculture-color: #27ae60;
            --light-color: #ecf0f1;
            --dark-color: #2c3e50;
            --shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            line-height: 1.6;
            color: #333;
            background-color: #f9f9f9;
        }

        .container {
            width: 90%;
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header Styles */
        header {
            background: linear-gradient(to right, var(--primary-color), #1a2530);
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: var(--shadow);
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .logo i {
            font-size: 2.2rem;
            color: var(--secondary-color);
        }

        .logo h1 {
            font-size: 1.8rem;
            font-weight: 700;
        }

        .logo span {
            color: var(--secondary-color);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            padding: 0.5rem 0;
            position: relative;
        }

        nav a:hover {
            color: var(--secondary-color);
        }

        nav a:after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            background: var(--secondary-color);
            left: 0;
            bottom: 0;
            transition: var(--transition);
        }

        nav a:hover:after {
            width: 100%;
        }

        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(44, 62, 80, 0.9), rgba(44, 62, 80, 0.85)), url('https://images.unsplash.com/photo-1522202176988-66273c2fd55f?ixlib=rb-4.0.3&auto=format&fit=crop&w=1471&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 5rem 0;
        }

        .hero h2 {
            font-size: 3rem;
            margin-bottom: 1rem;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.3rem;
            max-width: 900px;
            margin: 0 auto 2rem;
            opacity: 0.9;
        }

        .btn {
            display: inline-block;
            background-color: var(--secondary-color);
            color: white;
            padding: 0.9rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            border: none;
            cursor: pointer;
            font-size: 1.1rem;
        }

        .btn:hover {
            background-color: #2980b9;
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        /* Category Tabs */
        .category-tabs {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1rem;
            margin: 3rem 0 2rem;
        }

        .category-btn {
            padding: 0.7rem 1.5rem;
            background-color: #eee;
            border: none;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .category-btn:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow);
        }

        .category-btn.active {
            color: white;
        }

        /* Course Categories */
        .category-section {
            margin: 4rem 0;
            padding: 2rem 0;
        }

        .category-header {
            display: flex;
            align-items: center;
            margin-bottom: 2rem;
            padding-bottom: 1rem;
            border-bottom: 3px solid;
        }

        .category-header i {
            font-size: 2.5rem;
            margin-right: 1rem;
            padding: 1rem;
            border-radius: 12px;
            color: white;
        }

        .category-header h2 {
            font-size: 2.2rem;
            color: var(--dark-color);
        }

        .category-header p {
            color: #666;
            font-size: 1.1rem;
        }

        .course-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 2rem;
            margin-bottom: 3rem;
        }

        .course-card {
            background-color: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            border-top: 5px solid;
        }

        .course-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }

        .course-card-header {
            padding: 1.5rem;
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .course-card-header i {
            font-size: 2rem;
            padding: 0.8rem;
            border-radius: 10px;
            color: white;
        }

        .course-card-body {
            padding: 1.5rem;
        }

        .course-card-body h3 {
            font-size: 1.4rem;
            margin-bottom: 1rem;
            color: var(--dark-color);
        }

        .course-card-body ul {
            list-style-position: inside;
            margin-bottom: 1.5rem;
        }

        .course-card-body li {
            margin-bottom: 0.5rem;
            padding-left: 5px;
            color: #555;
        }

        .course-card-body li i {
            color: var(--secondary-color);
            margin-right: 8px;
        }

        .course-card-footer {
            padding: 1.5rem;
            border-top: 1px solid #eee;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .duration {
            color: #777;
            font-weight: 600;
        }

        .btn-enroll {
            background-color: var(--secondary-color);
            color: white;
            padding: 0.6rem 1.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            border: none;
            cursor: pointer;
            font-size: 0.9rem;
        }

        .btn-enroll:hover {
            background-color: #2980b9;
            transform: translateY(-2px);
        }

        /* Footer */
        footer {
            background-color: var(--dark-color);
            color: white;
            padding: 4rem 0 2rem;
            margin-top: 4rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
            margin-bottom: 3rem;
        }

        .footer-column h3 {
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            color: var(--secondary-color);
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column li {
            margin-bottom: 0.8rem;
        }

        .footer-column a {
            color: #ddd;
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-column a:hover {
            color: var(--secondary-color);
            padding-left: 5px;
        }

        .social-icons {
            display: flex;
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .social-icons a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            transition: var(--transition);
        }

        .social-icons a:hover {
            background-color: var(--secondary-color);
            transform: translateY(-3px);
        }

        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.9rem;
            color: #aaa;
        }

        /* Back to Top Button */
        .back-to-top {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 50px;
            height: 50px;
            background-color: var(--secondary-color);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            font-size: 1.5rem;
            box-shadow: var(--shadow);
            transition: var(--transition);
            z-index: 999;
            opacity: 0;
            visibility: hidden;
        }

        .back-to-top.show {
            opacity: 1;
            visibility: visible;
        }

        .back-to-top:hover {
            background-color: #2980b9;
            transform: translateY(-5px);
        }

        /* Responsive Design */
        @media (max-width: 992px) {
            .hero h2 {
                font-size: 2.5rem;
            }
            
            .course-grid {
                grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            }
        }

        @media (max-width: 768px) {
            .mobile-menu {
                display: block;
            }
            
            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background-color: var(--primary-color);
                flex-direction: column;
                padding: 1.5rem 0;
                text-align: center;
                box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
                z-index: 1000;
            }
            
            nav ul.active {
                display: flex;
            }
            
            nav li {
                margin: 0.5rem 0;
            }
            
            .hero h2 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .category-header h2 {
                font-size: 1.8rem;
            }
        }

        @media (max-width: 576px) {
            .hero {
                padding: 3.5rem 0;
            }
            
            .hero h2 {
                font-size: 1.8rem;
            }
            
            .course-grid {
                grid-template-columns: 1fr;
            }
            
            .category-tabs {
                justify-content: flex-start;
                overflow-x: auto;
                padding-bottom: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header Section -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <i class="fas fa-graduation-cap"></i>
                <h1>Shimpirka <span>Academy</span></h1>
            </div>
            
            <div class="mobile-menu" id="mobileMenu">
                <i class="fas fa-bars"></i>
            </div>
            
            <nav>
                <ul id="navMenu">
                    <li><a href="#home">Guriga</a></li>
                    <li><a href="#categories">Koorsooyinka</a></li>
                    <li><a href="#register">Isku qor</a></li>
                    <li><a href="#contact">Nala soo xiriir</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <h2>Ku Baro Xirfado Cusub Oo Kuu Sahli Doona Shaqada</h2>
            <p>Shimpirka Academy waxay kuu diyaarisay koorsooyin kala duwan oo ku saabsan aagagga kala duwan. Dooro koorsada aad rabto oo ku bilow barashada maanta!</p>
            <a href="#categories" class="btn">Eeg Koorsooyinka</a>
        </div>
    </section>

    <!-- Category Tabs -->
    <div class="container">
        <div class="category-tabs" id="categoryTabs">
            <button class="category-btn active" data-category="tech">
                <i class="fas fa-laptop-code"></i> Teknoolojiyadda
            </button>
            <button class="category-btn" data-category="business">
                <i class="fas fa-chart-line"></i> Ganacsi
            </button>
            <button class="category-btn" data-category="creative">
                <i class="fas fa-palette"></i> Hal-abuur
            </button>
            <button class="category-btn" data-category="language">
                <i class="fas fa-globe"></i> Luuqado
            </button>
            <button class="category-btn" data-category="health">
                <i class="fas fa-heartbeat"></i> Caafimaad
            </button>
            <button class="category-btn" data-category="education">
                <i class="fas fa-graduation-cap"></i> Waxbarasho
            </button>
            <button class="category-btn" data-category="trade">
                <i class="fas fa-tools"></i> Xirfado Gacan
            </button>
            <button class="category-btn" data-category="agriculture">
                <i class="fas fa-seedling"></i> Beeraha
            </button>
        </div>
    </div>

    <!-- Teknoolojiyadda & IT -->
    <section class="category-section" id="categories" data-category="tech">
        <div class="container">
            <div class="category-header" style="border-bottom-color: var(--tech-color);">
                <i class="fas fa-laptop-code" style="background-color: var(--tech-color);"></i>
                <div>
                    <h2>💻 Teknoolojiyadda & IT</h2>
                    <p>Baro farsamoyinka mustaqbalka ee aduunka teknolojiyadda</p>
                </div>
            </div>
            
            <div class="course-grid">
                <!-- Course 1 -->
                <div class="course-card" style="border-top-color: var(--tech-color);">
                    <div class="course-card-header">
                        <i class="fab fa-python" style="background-color: var(--tech-color);"></i>
                        <div>
                            <h3>Barnaamij-sameynta</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro barnaamij-sameynta luuqadaha Python, JavaScript, iyo Java.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Python Programming</li>
                            <li><i class="fas fa-check"></i> JavaScript & Web Apps</li>
                            <li><i class="fas fa-check"></i> Java Object-Oriented</li>
                            <li><i class="fas fa-check"></i> Database Integration</li>
                            <li><i class="fas fa-check"></i> Real-world Projects</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $199</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Course 2 -->
                <div class="course-card" style="border-top-color: var(--tech-color);">
                    <div class="course-card-header">
                        <i class="fas fa-code" style="background-color: var(--tech-color);"></i>
                        <div>
                            <h3>Web Development</h3>
                            <span class="duration">🔹 6 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro dhisidda website-yada Frontend iyo Backend.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> HTML, CSS, JavaScript</li>
                            <li><i class="fas fa-check"></i> React & Angular</li>
                            <li><i class="fas fa-check"></i> Node.js & Express</li>
                            <li><i class="fas fa-check"></i> Database (MySQL, MongoDB)</li>
                            <li><i class="fas fa-check"></i> Deployment & Hosting</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $249</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Course 3 -->
                <div class="course-card" style="border-top-color: var(--tech-color);">
                    <div class="course-card-header">
                        <i class="fas fa-mobile-alt" style="background-color: var(--tech-color);"></i>
                        <div>
                            <h3>Mobile App Development</h3>
                            <span class="duration">🔹 5 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro samaynta app-yada Android iyo iOS.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Android (Java, Kotlin)</li>
                            <li><i class="fas fa-check"></i> iOS (Swift)</li>
                            <li><i class="fas fa-check"></i> React Native</li>
                            <li><i class="fas fa-check"></i> App Design Principles</li>
                            <li><i class="fas fa-check"></i> App Store Deployment</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $229</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Course 4 -->
                <div class="course-card" style="border-top-color: var(--tech-color);">
                    <div class="course-card-header">
                        <i class="fas fa-chart-bar" style="background-color: var(--tech-color);"></i>
                        <div>
                            <h3>Data Analysis & Data Science</h3>
                            <span class="duration">🔹 6 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro fahamka iyo kala-soocidda xogta.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Python for Data Science</li>
                            <li><i class="fas fa-check"></i> R Programming</li>
                            <li><i class="fas fa-check"></i> SQL & Databases</li>
                            <li><i class="fas fa-check"></i> Data Visualization</li>
                            <li><i class="fas fa-check"></i> Machine Learning Basics</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $279</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Course 5 -->
                <div class="course-card" style="border-top-color: var(--tech-color);">
                    <div class="course-card-header">
                        <i class="fas fa-robot" style="background-color: var(--tech-color);"></i>
                        <div>
                            <h3>Artificial Intelligence & Machine Learning</h3>
                            <span class="duration">🔹 8 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro teknoolojiyada AI iyo Machine Learning.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> AI Fundamentals</li>
                            <li><i class="fas fa-check"></i> Neural Networks</li>
                            <li><i class="fas fa-check"></i> Deep Learning</li>
                            <li><i class="fas fa-check"></i> Natural Language Processing</li>
                            <li><i class="fas fa-check"></i> AI Ethics & Applications</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $329</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Course 6 -->
                <div class="course-card" style="border-top-color: var(--tech-color);">
                    <div class="course-card-header">
                        <i class="fas fa-shield-alt" style="background-color: var(--tech-color);"></i>
                        <div>
                            <h3>Cybersecurity</h3>
                            <span class="duration">🔹 6 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro ilaalinista systems-ka iyo xogta.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Network Security</li>
                            <li><i class="fas fa-check"></i> Ethical Hacking</li>
                            <li><i class="fas fa-check"></i> Cryptography</li>
                            <li><i class="fas fa-check"></i> Security Auditing</li>
                            <li><i class="fas fa-check"></i> Risk Management</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $299</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Course 7 -->
                <div class="course-card" style="border-top-color: var(--tech-color);">
                    <div class="course-card-header">
                        <i class="fas fa-cloud" style="background-color: var(--tech-color);"></i>
                        <div>
                            <h3>Cloud Computing</h3>
                            <span class="duration">🔹 5 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro adeegsiga AWS, Azure, iyo cloud platforms kale.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> AWS Services</li>
                            <li><i class="fas fa-check"></i> Microsoft Azure</li>
                            <li><i class="fas fa-check"></i> Cloud Architecture</li>
                            <li><i class="fas fa-check"></i> Containerization (Docker)</li>
                            <li><i class="fas fa-check"></i> Serverless Computing</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $269</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Course 8 -->
                <div class="course-card" style="border-top-color: var(--tech-color);">
                    <div class="course-card-header">
                        <i class="fas fa-pencil-ruler" style="background-color: var(--tech-color);"></i>
                        <div>
                            <h3>UI/UX Design</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro naqshadeynta user-friendly interfaces.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> User Research</li>
                            <li><i class="fas fa-check"></i> Wireframing & Prototyping</li>
                            <li><i class="fas fa-check"></i> Adobe XD & Figma</li>
                            <li><i class="fas fa-check"></i> Design Systems</li>
                            <li><i class="fas fa-check"></i> Usability Testing</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $199</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Ganacsi & Maamul -->
    <section class="category-section" data-category="business">
        <div class="container">
            <div class="category-header" style="border-bottom-color: var(--business-color);">
                <i class="fas fa-chart-line" style="background-color: var(--business-color);"></i>
                <div>
                    <h2>📈 Ganacsi & Maamul</h2>
                    <p>Baro hababka ganacsiga iyo maamulka mustaqbalka</p>
                </div>
            </div>
            
            <div class="course-grid">
                <!-- Business Course 1 -->
                <div class="course-card" style="border-top-color: var(--business-color);">
                    <div class="course-card-header">
                        <i class="fas fa-briefcase" style="background-color: var(--business-color);"></i>
                        <div>
                            <h3>Business Management</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro hababka maamulka ganacsiga iyo hoggaanka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Strategic Planning</li>
                            <li><i class="fas fa-check"></i> Financial Management</li>
                            <li><i class="fas fa-check"></i> Marketing Strategies</li>
                            <li><i class="fas fa-check"></i> Leadership Skills</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $179</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Business Course 2 -->
                <div class="course-card" style="border-top-color: var(--business-color);">
                    <div class="course-card-header">
                        <i class="fas fa-lightbulb" style="background-color: var(--business-color);"></i>
                        <div>
                            <h3>Entrepreneurship</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro sida loo bilaabo ganacsi cusub oo loo horumariyo.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Business Plan Development</li>
                            <li><i class="fas fa-check"></i> Startup Funding</li>
                            <li><i class="fas fa-check"></i> Market Analysis</li>
                            <li><i class="fas fa-check"></i> Growth Strategies</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $199</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Business Course 3 -->
                <div class="course-card" style="border-top-color: var(--business-color);">
                    <div class="course-card-header">
                        <i class="fas fa-tasks" style="background-color: var(--business-color);"></i>
                        <div>
                            <h3>Project Management</h3>
                            <span class="duration">🔹 5 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro maamulka mashruucayada (PMP, Agile).</p>
                        <ul>
                            <li><i class="fas fa-check"></i> PMP Certification Prep</li>
                            <li><i class="fas fa-check"></i> Agile & Scrum Methodologies</li>
                            <li><i class="fas fa-check"></i> Risk Management</li>
                            <li><i class="fas fa-check"></i> Project Documentation</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $249</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Business Course 4 -->
                <div class="course-card" style="border-top-color: var(--business-color);">
                    <div class="course-card-header">
                        <i class="fas fa-users" style="background-color: var(--business-color);"></i>
                        <div>
                            <h3>Human Resource Management</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro maamulka shaqaalaha iyo hababka macaamilka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Recruitment & Selection</li>
                            <li><i class="fas fa-check"></i> Performance Management</li>
                            <li><i class="fas fa-check"></i> HR Policies & Compliance</li>
                            <li><i class="fas fa-check"></i> Employee Relations</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $179</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Business Course 5 -->
                <div class="course-card" style="border-top-color: var(--business-color);">
                    <div class="course-card-header">
                        <i class="fas fa-truck" style="background-color: var(--business-color);"></i>
                        <div>
                            <h3>Supply Chain & Logistics</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro hababka maamulka alaabta iyo gaadiidka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Inventory Management</li>
                            <li><i class="fas fa-check"></i> Logistics Operations</li>
                            <li><i class="fas fa-check"></i> Supply Chain Analytics</li>
                            <li><i class="fas fa-check"></i> Procurement Strategies</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $199</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Business Course 6 -->
                <div class="course-card" style="border-top-color: var(--business-color);">
                    <div class="course-card-header">
                        <i class="fas fa-calculator" style="background-color: var(--business-color);"></i>
                        <div>
                            <h3>Accounting & Finance</h3>
                            <span class="duration">🔹 6 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro xisaabinta iyo maamulka maaliyadda.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Financial Accounting</li>
                            <li><i class="fas fa-check"></i> Managerial Accounting</li>
                            <li><i class="fas fa-check"></i> Taxation Principles</li>
                            <li><i class="fas fa-check"></i> Financial Analysis</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $229</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Business Course 7 -->
                <div class="course-card" style="border-top-color: var(--business-color);">
                    <div class="course-card-header">
                        <i class="fas fa-bullhorn" style="background-color: var(--business-color);"></i>
                        <div>
                            <h3>Digital Marketing</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro wacyi gelinta internetka iyo social media.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> SEO & Content Marketing</li>
                            <li><i class="fas fa-check"></i> Social Media Marketing</li>
                            <li><i class="fas fa-check"></i> Email Marketing</li>
                            <li><i class="fas fa-check"></i> Analytics & Reporting</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $199</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Business Course 8 -->
                <div class="course-card" style="border-top-color: var(--business-color);">
                    <div class="course-card-header">
                        <i class="fas fa-shopping-cart" style="background-color: var(--business-color);"></i>
                        <div>
                            <h3>E-commerce</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro dhisidda iyo maamulka dukaamada online (Amazon, Shopify).</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Shopify Store Setup</li>
                            <li><i class="fas fa-check"></i> Amazon FBA</li>
                            <li><i class="fas fa-check"></i> Payment Gateway Integration</li>
                            <li><i class="fas fa-check"></i> E-commerce SEO</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $179</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Hal-abuur & Media -->
    <section class="category-section" data-category="creative">
        <div class="container">
            <div class="category-header" style="border-bottom-color: var(--creative-color);">
                <i class="fas fa-palette" style="background-color: var(--creative-color);"></i>
                <div>
                    <h2>🎨 Hal-abuur & Media</h2>
                    <p>Baro fanka iyo media production si aad u soo saarto wax cusub</p>
                </div>
            </div>
            
            <div class="course-grid">
                <!-- Creative Course 1 -->
                <div class="course-card" style="border-top-color: var(--creative-color);">
                    <div class="course-card-header">
                        <i class="fas fa-paint-brush" style="background-color: var(--creative-color);"></i>
                        <div>
                            <h3>Graphic Design</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro naqshadeynta sawirada iyo design concepts.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Adobe Photoshop</li>
                            <li><i class="fas fa-check"></i> Adobe Illustrator</li>
                            <li><i class="fas fa-check"></i> Color Theory</li>
                            <li><i class="fas fa-check"></i> Typography</li>
                            <li><i class="fas fa-check"></i> Brand Identity Design</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $189</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Creative Course 2 -->
                <div class="course-card" style="border-top-color: var(--creative-color);">
                    <div class="course-card-header">
                        <i class="fas fa-video" style="background-color: var(--creative-color);"></i>
                        <div>
                            <h3>Video Editing</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro edita video-yada iyo production skills.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Adobe Premiere Pro</li>
                            <li><i class="fas fa-check"></i> Final Cut Pro</li>
                            <li><i class="fas fa-check"></i> Color Grading</li>
                            <li><i class="fas fa-check"></i> Audio Editing</li>
                            <li><i class="fas fa-check"></i> Motion Graphics Basics</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $179</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Creative Course 3 -->
                <div class="course-card" style="border-top-color: var(--creative-color);">
                    <div class="course-card-header">
                        <i class="fas fa-camera" style="background-color: var(--creative-color);"></i>
                        <div>
                            <h3>Photography</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro fanka sawir-qorista iyo camera techniques.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Camera Settings & Exposure</li>
                            <li><i class="fas fa-check"></i> Composition Techniques</li>
                            <li><i class="fas fa-check"></i> Lighting for Photography</li>
                            <li><i class="fas fa-check"></i> Photo Editing (Lightroom)</li>
                            <li><i class="fas fa-check"></i> Portrait & Landscape Photography</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $169</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Creative Course 4 -->
                <div class="course-card" style="border-top-color: var(--creative-color);">
                    <div class="course-card-header">
                        <i class="fas fa-film" style="background-color: var(--creative-color);"></i>
                        <div>
                            <h3>Animation & Motion Graphics</h3>
                            <span class="duration">🔹 5 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro samaynta animations iyo motion graphics.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Adobe After Effects</li>
                            <li><i class="fas fa-check"></i> 2D Animation Principles</li>
                            <li><i class="fas fa-check"></i> Character Animation</li>
                            <li><i class="fas fa-check"></i> Kinetic Typography</li>
                            <li><i class="fas fa-check"></i> Visual Effects Basics</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $219</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Creative Course 5 -->
                <div class="course-card" style="border-top-color: var(--creative-color);">
                    <div class="course-card-header">
                        <i class="fas fa-play-circle" style="background-color: var(--creative-color);"></i>
                        <div>
                            <h3>Content Creation</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro samaynta content-ka YouTube, TikTok, iyo platforms kale.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> YouTube Channel Growth</li>
                            <li><i class="fas fa-check"></i> TikTok Content Strategy</li>
                            <li><i class="fas fa-check"></i> Storytelling Techniques</li>
                            <li><i class="fas fa-check"></i> Audience Engagement</li>
                            <li><i class="fas fa-check"></i> Monetization Strategies</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $189</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Creative Course 6 -->
                <div class="course-card" style="border-top-color: var(--creative-color);">
                    <div class="course-card-header">
                        <i class="fas fa-hashtag" style="background-color: var(--creative-color);"></i>
                        <div>
                            <h3>Branding & Social Media Management</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro dhisidda brand-ka iyo maamulka social media.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Brand Strategy Development</li>
                            <li><i class="fas fa-check"></i> Social Media Content Planning</li>
                            <li><i class="fas fa-check"></i> Community Management</li>
                            <li><i class="fas fa-check"></i> Social Media Analytics</li>
                            <li><i class="fas fa-check"></i> Influencer Collaboration</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $179</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Luuqado -->
    <section class="category-section" data-category="language">
        <div class="container">
            <div class="category-header" style="border-bottom-color: var(--language-color);">
                <i class="fas fa-globe" style="background-color: var(--language-color);"></i>
                <div>
                    <h2>🌍 Luuqado</h2>
                    <p>Baro luuqado cusub si aad u fududato iskaashi caalami ah</p>
                </div>
            </div>
            
            <div class="course-grid">
                <!-- Language Course 1 -->
                <div class="course-card" style="border-top-color: var(--language-color);">
                    <div class="course-card-header">
                        <i class="fas fa-language" style="background-color: var(--language-color);"></i>
                        <div>
                            <h3>English (Beginner - Advanced)</h3>
                            <span class="duration">🔹 6 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro Ingiriisiga heerarka kala duwan.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> English Grammar & Vocabulary</li>
                            <li><i class="fas fa-check"></i> Speaking & Pronunciation</li>
                            <li><i class="fas fa-check"></i> Reading Comprehension</li>
                            <li><i class="fas fa-check"></i> Writing Skills</li>
                            <li><i class="fas fa-check"></i> Business English</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $159</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Language Course 2 -->
                <div class="course-card" style="border-top-color: var(--language-color);">
                    <div class="course-card-header">
                        <i class="fas fa-mosque" style="background-color: var(--language-color);"></i>
                        <div>
                            <h3>Arabic</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro luuqada Carabiga Modern iyo Classic.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Modern Standard Arabic</li>
                            <li><i class="fas fa-check"></i> Arabic Grammar</li>
                            <li><i class="fas fa-check"></i> Conversational Arabic</li>
                            <li><i class="fas fa-check"></i> Reading Arabic Script</li>
                            <li><i class="fas fa-check"></i> Cultural Context</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $149</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Language Course 3 -->
                <div class="course-card" style="border-top-color: var(--language-color);">
                    <div class="course-card-header">
                        <i class="fas fa-yin-yang" style="background-color: var(--language-color);"></i>
                        <div>
                            <h3>Chinese (Mandarin)</h3>
                            <span class="duration">🔹 8 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro luuqada Shiinaha (Mandarin).</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Mandarin Pronunciation (Pinyin)</li>
                            <li><i class="fas fa-check"></i> Basic Chinese Characters</li>
                            <li><i class="fas fa-check"></i> Conversational Mandarin</li>
                            <li><i class="fas fa-check"></i> Chinese Grammar</li>
                            <li><i class="fas fa-check"></i> Cultural Insights</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $199</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Language Course 4 -->
                <div class="course-card" style="border-top-color: var(--language-color);">
                    <div class="course-card-header">
                        <i class="fas fa-flag" style="background-color: var(--language-color);"></i>
                        <div>
                            <h3>French</h3>
                            <span class="duration">🔹 6 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro luuqada Faransiiska.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> French Pronunciation</li>
                            <li><i class="fas fa-check"></i> Grammar & Vocabulary</li>
                            <li><i class="fas fa-check"></i> Conversational French</li>
                            <li><i class="fas fa-check"></i> Reading & Writing</li>
                            <li><i class="fas fa-check"></i> French Culture</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $169</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Language Course 5 -->
                <div class="course-card" style="border-top-color: var(--language-color);">
                    <div class="course-card-header">
                        <i class="fas fa-landmark" style="background-color: var(--language-color);"></i>
                        <div>
                            <h3>German</h3>
                            <span class="duration">🔹 6 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro luuqada Jarmalka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> German Grammar & Cases</li>
                            <li><i class="fas fa-check"></i> Vocabulary Building</li>
                            <li><i class="fas fa-check"></i> Conversational German</li>
                            <li><i class="fas fa-check"></i> Business German</li>
                            <li><i class="fas fa-check"></i> German Culture</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $169</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Language Course 6 -->
                <div class="course-card" style="border-top-color: var(--language-color);">
                    <div class="course-card-header">
                        <i class="fas fa-globe-americas" style="background-color: var(--language-color);"></i>
                        <div>
                            <h3>Spanish</h3>
                            <span class="duration">🔹 5 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro luuqada Isbaanishka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Spanish Pronunciation</li>
                            <li><i class="fas fa-check"></i> Grammar & Verb Conjugation</li>
                            <li><i class="fas fa-check"></i> Conversational Spanish</li>
                            <li><i class="fas fa-check"></i> Reading & Writing</li>
                            <li><i class="fas fa-check"></i> Latin American Culture</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $159</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Language Course 7 -->
                <div class="course-card" style="border-top-color: var(--language-color);">
                    <div class="course-card-header">
                        <i class="fas fa-exchange-alt" style="background-color: var(--language-color);"></i>
                        <div>
                            <h3>Translation & Interpretation</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro tarjumaadda iyo fasiraadda luuqadaha.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Translation Techniques</li>
                            <li><i class="fas fa-check"></i> Interpretation Skills</li>
                            <li><i class="fas fa-check"></i> Specialized Terminology</li>
                            <li><i class="fas fa-check"></i> Cultural Adaptation</li>
                            <li><i class="fas fa-check"></i> Ethics in Translation</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $179</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Caafimaad -->
    <section class="category-section" data-category="health">
        <div class="container">
            <div class="category-header" style="border-bottom-color: var(--health-color);">
                <i class="fas fa-heartbeat" style="background-color: var(--health-color);"></i>
                <div>
                    <h2>🩺 Caafimaad</h2>
                    <p>Baro xirfadaha caafimaadka si aad ugu caawiso dadka</p>
                </div>
            </div>
            
            <div class="course-grid">
                <!-- Health Course 1 -->
                <div class="course-card" style="border-top-color: var(--health-color);">
                    <div class="course-card-header">
                        <i class="fas fa-user-nurse" style="background-color: var(--health-color);"></i>
                        <div>
                            <h3>Nursing (Koorsooyin Gaaban)</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro aasaasiga cudur-da-qaadka iyo daryeelka bukaanka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Basic Patient Care</li>
                            <li><i class="fas fa-check"></i> Vital Signs Monitoring</li>
                            <li><i class="fas fa-check"></i> Medication Administration</li>
                            <li><i class="fas fa-check"></i> Infection Control</li>
                            <li><i class="fas fa-check"></i> Emergency Response</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $149</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Health Course 2 -->
                <div class="course-card" style="border-top-color: var(--health-color);">
                    <div class="course-card-header">
                        <i class="fas fa-clinic-medical" style="background-color: var(--health-color);"></i>
                        <div>
                            <h3>Public Health</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro horumarinta caafimaadka guud ee bulshada.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Epidemiology Basics</li>
                            <li><i class="fas fa-check"></i> Health Promotion</li>
                            <li><i class="fas fa-check"></i> Disease Prevention</li>
                            <li><i class="fas fa-check"></i> Community Health Assessment</li>
                            <li><i class="fas fa-check"></i> Health Policy Basics</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $169</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Health Course 3 -->
                <div class="course-card" style="border-top-color: var(--health-color);">
                    <div class="course-card-header">
                        <i class="fas fa-apple-alt" style="background-color: var(--health-color);"></i>
                        <div>
                            <h3>Nutrition & Dietetics</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro cuntada saxda ah iyo hababka nafaqada.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Basic Nutrition Principles</li>
                            <li><i class="fas fa-check"></i> Diet Planning</li>
                            <li><i class="fas fa-check"></i> Weight Management</li>
                            <li><i class="fas fa-check"></i> Sports Nutrition</li>
                            <li><i class="fas fa-check"></i> Food Safety</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $159</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Health Course 4 -->
                <div class="course-card" style="border-top-color: var(--health-color);">
                    <div class="course-card-header">
                        <i class="fas fa-brain" style="background-color: var(--health-color);"></i>
                        <div>
                            <h3>Mental Health & Counseling (Asaasi)</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro aasaasiga caafimaadka maskaxda iyo talo-bixinta.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Basic Counseling Techniques</li>
                            <li><i class="fas fa-check"></i> Common Mental Health Disorders</li>
                            <li><i class="fas fa-check"></i> Active Listening Skills</li>
                            <li><i class="fas fa-check"></i> Stress Management</li>
                            <li><i class="fas fa-check"></i> Crisis Intervention Basics</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $179</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Health Course 5 -->
                <div class="course-card" style="border-top-color: var(--health-color);">
                    <div class="course-card-header">
                        <i class="fas fa-first-aid" style="background-color: var(--health-color);"></i>
                        <div>
                            <h3>First Aid & Emergency Care</h3>
                            <span class="duration">🔹 2 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro hababka gargaarka degdega ah iyo first aid.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> CPR & AED Training</li>
                            <li><i class="fas fa-check"></i> Bleeding Control</li>
                            <li><i class="fas fa-check"></i> Fracture Management</li>
                            <li><i class="fas fa-check"></i> Choking Response</li>
                            <li><i class="fas fa-check"></i> Emergency Scene Management</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $129</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Waxbarasho & Xirfado Nololeed -->
    <section class="category-section" data-category="education">
        <div class="container">
            <div class="category-header" style="border-bottom-color: var(--education-color);">
                <i class="fas fa-graduation-cap" style="background-color: var(--education-color);"></i>
                <div>
                    <h2>🧑‍🏫 Waxbarasho & Xirfado Nololeed</h2>
                    <p>Baro xirfadaha nololeed ee lagama maarmaanka ah</p>
                </div>
            </div>
            
            <div class="course-grid">
                <!-- Education Course 1 -->
                <div class="course-card" style="border-top-color: var(--education-color);">
                    <div class="course-card-header">
                        <i class="fas fa-chalkboard-teacher" style="background-color: var(--education-color);"></i>
                        <div>
                            <h3>Teaching Skills</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro hababka waxbarista iyo macalinku ugu wanaagsan yahay.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Lesson Planning</li>
                            <li><i class="fas fa-check"></i> Classroom Management</li>
                            <li><i class="fas fa-check"></i> Student Assessment Methods</li>
                            <li><i class="fas fa-check"></i> Differentiated Instruction</li>
                            <li><i class="fas fa-check"></i> Educational Technology</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $149</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Education Course 2 -->
                <div class="course-card" style="border-top-color: var(--education-color);">
                    <div class="course-card-header">
                        <i class="fas fa-search" style="background-color: var(--education-color);"></i>
                        <div>
                            <h3>Research Methods</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro hababka cilmi-baarista iyo分析方法.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Research Design</li>
                            <li><i class="fas fa-check"></i> Data Collection Methods</li>
                            <li><i class="fas fa-check"></i> Qualitative & Quantitative Analysis</li>
                            <li><i class="fas fa-check"></i> Academic Writing</li>
                            <li><i class="fas fa-check"></i> Ethical Considerations</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $169</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Education Course 3 -->
                <div class="course-card" style="border-top-color: var(--education-color);">
                    <div class="course-card-header">
                        <i class="fas fa-microphone" style="background-color: var(--education-color);"></i>
                        <div>
                            <h3>Public Speaking</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro fanka hadalka dadweynaha iyo presentasho skills.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Speech Preparation</li>
                            <li><i class="fas fa-check"></i> Delivery Techniques</li>
                            <li><i class="fas fa-check"></i> Overcoming Stage Fright</li>
                            <li><i class="fas fa-check"></i> Body Language</li>
                            <li><i class="fas fa-check"></i> Audience Engagement</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $139</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Education Course 4 -->
                <div class="course-card" style="border-top-color: var(--education-color);">
                    <div class="course-card-header">
                        <i class="fas fa-flag" style="background-color: var(--education-color);"></i>
                        <div>
                            <h3>Leadership & Communication</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro xirfadaha hoggaanka iyo isgaarsiinta.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Leadership Styles</li>
                            <li><i class="fas fa-check"></i> Team Building</li>
                            <li><i class="fas fa-check"></i> Conflict Resolution</li>
                            <li><i class="fas fa-check"></i> Effective Communication</li>
                            <li><i class="fas fa-check"></i> Decision Making</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $159</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Education Course 5 -->
                <div class="course-card" style="border-top-color: var(--education-color);">
                    <div class="course-card-header">
                        <i class="fas fa-lightbulb" style="background-color: var(--education-color);"></i>
                        <div>
                            <h3>Critical Thinking</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro fikirka falanqaynta iyo xallinta dhibaatooyinka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Logical Reasoning</li>
                            <li><i class="fas fa-check"></i> Problem-Solving Techniques</li>
                            <li><i class="fas fa-check"></i> Argument Analysis</li>
                            <li><i class="fas fa-check"></i> Decision Making Processes</li>
                            <li><i class="fas fa-check"></i> Creative Thinking</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $139</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Education Course 6 -->
                <div class="course-card" style="border-top-color: var(--education-color);">
                    <div class="course-card-header">
                        <i class="fas fa-briefcase" style="background-color: var(--education-color);"></i>
                        <div>
                            <h3>Career Development</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro hababka horumarinta shaqada iyo hannaanista.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Resume Writing</li>
                            <li><i class="fas fa-check"></i> Interview Skills</li>
                            <li><i class="fas fa-check"></i> Networking Strategies</li>
                            <li><i class="fas fa-check"></i> Career Planning</li>
                            <li><i class="fas fa-check"></i> Personal Branding</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $149</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Xirfado Gacan-ku-samays ah -->
    <section class="category-section" data-category="trade">
        <div class="container">
            <div class="category-header" style="border-bottom-color: var(--trade-color);">
                <i class="fas fa-tools" style="background-color: var(--trade-color);"></i>
                <div>
                    <h2>🛠️ Xirfado Gacan-ku-samays ah</h2>
                    <p>Baro xirfadaha gacanta ee lagama maarmaanka ah nolosha maalinlaha ah</p>
                </div>
            </div>
            
            <div class="course-grid">
                <!-- Trade Course 1 -->
                <div class="course-card" style="border-top-color: var(--trade-color);">
                    <div class="course-card-header">
                        <i class="fas fa-bolt" style="background-color: var(--trade-color);"></i>
                        <div>
                            <h3>Electrical Installation</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro hababka gunnida korontada iyo qalabka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Basic Electrical Theory</li>
                            <li><i class="fas fa-check"></i> Wiring Installation</li>
                            <li><i class="fas fa-check"></i> Circuit Breakers & Switches</li>
                            <li><i class="fas fa-check"></i> Safety Procedures</li>
                            <li><i class="fas fa-check"></i> Electrical Codes</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $179</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Trade Course 2 -->
                <div class="course-card" style="border-top-color: var(--trade-color);">
                    <div class="course-card-header">
                        <i class="fas fa-faucet" style="background-color: var(--trade-color);"></i>
                        <div>
                            <h3>Plumbing</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro farsamada biyaha iyo hababka qalabka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Pipe Installation & Repair</li>
                            <li><i class="fas fa-check"></i> Fixture Installation</li>
                            <li><i class="fas fa-check"></i> Drainage Systems</li>
                            <li><i class="fas fa-check"></i> Water Supply Systems</li>
                            <li><i class="fas fa-check"></i> Plumbing Tools & Safety</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $159</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Trade Course 3 -->
                <div class="course-card" style="border-top-color: var(--trade-color);">
                    <div class="course-card-header">
                        <i class="fas fa-fire" style="background-color: var(--trade-color);"></i>
                        <div>
                            <h3>Welding</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro farsamada weldiga iyo qalabka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Arc Welding Techniques</li>
                            <li><i class="fas fa-check"></i> MIG & TIG Welding</li>
                            <li><i class="fas fa-check"></i> Metal Preparation</li>
                            <li><i class="fas fa-check"></i> Welding Safety</li>
                            <li><i class="fas fa-check"></i> Reading Welding Symbols</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $189</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Trade Course 4 -->
                <div class="course-card" style="border-top-color: var(--trade-color);">
                    <div class="course-card-header">
                        <i class="fas fa-car" style="background-color: var(--trade-color);"></i>
                        <div>
                            <h3>Automotive Mechanics</h3>
                            <span class="duration">🔹 5 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro dayactirka baabuurrada iyo qalabka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Engine Repair</li>
                            <li><i class="fas fa-check"></i> Brake Systems</li>
                            <li><i class="fas fa-check"></i> Electrical Systems</li>
                            <li><i class="fas fa-check"></i> Suspension & Steering</li>
                            <li><i class="fas fa-check"></i> Diagnostic Techniques</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $199</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Trade Course 5 -->
                <div class="course-card" style="border-top-color: var(--trade-color);">
                    <div class="course-card-header">
                        <i class="fas fa-sun" style="background-color: var(--trade-color);"></i>
                        <div>
                            <h3>Solar Energy Installation</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro gunnida systems-ka solar energy.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Solar Panel Installation</li>
                            <li><i class="fas fa-check"></i> Inverter Systems</li>
                            <li><i class="fas fa-check"></i> Battery Storage Solutions</li>
                            <li><i class="fas fa-check"></i> System Design</li>
                            <li><i class="fas fa-check"></i> Maintenance & Troubleshooting</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $219</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Trade Course 6 -->
                <div class="course-card" style="border-top-color: var(--trade-color);">
                    <div class="course-card-header">
                        <i class="fas fa-desktop" style="background-color: var(--trade-color);"></i>
                        <div>
                            <h3>Computer Maintenance</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro dayactirka kombuyuutarada iyo software troubleshooting.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Hardware Components</li>
                            <li><i class="fas fa-check"></i> Operating System Installation</li>
                            <li><i class="fas fa-check"></i> Virus Removal</li>
                            <li><i class="fas fa-check"></i> Network Troubleshooting</li>
                            <li><i class="fas fa-check"></i> Data Backup & Recovery</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $149</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Beeraha & Deegaanka -->
    <section class="category-section" data-category="agriculture">
        <div class="container">
            <div class="category-header" style="border-bottom-color: var(--agriculture-color);">
                <i class="fas fa-seedling" style="background-color: var(--agriculture-color);"></i>
                <div>
                    <h2>🌱 Beeraha & Deegaanka</h2>
                    <p>Baro hababka beeraha casriga ah iyo maamulka deegaanka</p>
                </div>
            </div>
            
            <div class="course-grid">
                <!-- Agriculture Course 1 -->
                <div class="course-card" style="border-top-color: var(--agriculture-color);">
                    <div class="course-card-header">
                        <i class="fas fa-tractor" style="background-color: var(--agriculture-color);"></i>
                        <div>
                            <h3>Modern Farming</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro hababka beeraha casriga ah iyo teknoolojiyada.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Sustainable Agriculture</li>
                            <li><i class="fas fa-check"></i> Precision Farming</li>
                            <li><i class="fas fa-check"></i> Irrigation Techniques</li>
                            <li><i class="fas fa-check"></i> Crop Rotation</li>
                            <li><i class="fas fa-check"></i> Organic Farming</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $169</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Agriculture Course 2 -->
                <div class="course-card" style="border-top-color: var(--agriculture-color);">
                    <div class="course-card-header">
                        <i class="fas fa-chart-line" style="background-color: var(--agriculture-color);"></i>
                        <div>
                            <h3>Agribusiness</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro ganacsiga beeraha iyo suuq-geynta.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Farm Business Planning</li>
                            <li><i class="fas fa-check"></i> Market Analysis</li>
                            <li><i class="fas fa-check"></i> Supply Chain Management</li>
                            <li><i class="fas fa-check"></i> Agricultural Finance</li>
                            <li><i class="fas fa-check"></i> Export Strategies</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $159</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Agriculture Course 3 -->
                <div class="course-card" style="border-top-color: var(--agriculture-color);">
                    <div class="course-card-header">
                        <i class="fas fa-paw" style="background-color: var(--agriculture-color);"></i>
                        <div>
                            <h3>Livestock Management</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro maamulka xoolaha iyo daryeelka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Animal Nutrition</li>
                            <li><i class="fas fa-check"></i> Breeding Techniques</li>
                            <li><i class="fas fa-check"></i> Disease Prevention</li>
                            <li><i class="fas fa-check"></i> Pasture Management</li>
                            <li><i class="fas fa-check"></i> Animal Welfare</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $169</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Agriculture Course 4 -->
                <div class="course-card" style="border-top-color: var(--agriculture-color);">
                    <div class="course-card-header">
                        <i class="fas fa-tint" style="background-color: var(--agriculture-color);"></i>
                        <div>
                            <h3>Irrigation Systems</h3>
                            <span class="duration">🔹 3 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro hababka biyo-mareenka iyo systems-ka.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Drip Irrigation</li>
                            <li><i class="fas fa-check"></i> Sprinkler Systems</li>
                            <li><i class="fas fa-check"></i> Water Conservation</li>
                            <li><i class="fas fa-check"></i> System Design</li>
                            <li><i class="fas fa-check"></i> Maintenance & Repair</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $149</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
                
                <!-- Agriculture Course 5 -->
                <div class="course-card" style="border-top-color: var(--agriculture-color);">
                    <div class="course-card-header">
                        <i class="fas fa-leaf" style="background-color: var(--agriculture-color);"></i>
                        <div>
                            <h3>Environmental Management</h3>
                            <span class="duration">🔹 4 Bilood</span>
                        </div>
                    </div>
                    <div class="course-card-body">
                        <p>Baro ilaalinta deegaanka iyo habaynta.</p>
                        <ul>
                            <li><i class="fas fa-check"></i> Environmental Impact Assessment</li>
                            <li><i class="fas fa-check"></i> Waste Management</li>
                            <li><i class="fas fa-check"></i> Conservation Strategies</li>
                            <li><i class="fas fa-check"></i> Climate Change Adaptation</li>
                            <li><i class="fas fa-check"></i> Sustainable Resource Use</li>
                        </ul>
                    </div>
                    <div class="course-card-footer">
                        <span class="duration">💵 Qiimo: $179</span>
                        <a href="#register" class="btn-enroll">Isku Qor</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Registration Section -->
    <section class="registration" id="register">
        <div class="container">
            <h2 class="section-title">Isku Qor Koorsada Aad Dooratay</h2>
            <p style="text-align: center; margin-bottom: 2rem; max-width: 800px; margin-left: auto; margin-right: auto;">Diiwaan geli koorsada aad dooratay adigoo buuxinaya foomkan hoose. Waxaan kuu soo diri doonaa xogta dhammaadka barashada iyo qaabka lacag bixinta.</p>
            
            <div class="registration-form" style="max-width: 800px; margin: 0 auto;">
                <form id="registrationForm">
                    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin-bottom: 1.5rem;">
                        <div class="form-group">
                            <label for="name">Magacaaga</label>
                            <input type="text" id="name" class="form-control" placeholder="Geli magacaaga" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="email">Emailkaaga</label>
                            <input type="email" id="email" class="form-control" placeholder="Geli emailkaaga" required>
                        </div>
                    </div>
                    
                    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin-bottom: 1.5rem;">
                        <div class="form-group">
                            <label for="phone">Lambarka Taleefanka</label>
                            <input type="tel" id="phone" class="form-control" placeholder="Geli lambarkaaga" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="course">Dooro Koorsada</label>
                            <select id="course" class="form-control" required>
                                <option value="">Dooro koorsada</option>
                                <optgroup label="💻 Teknoolojiyadda & IT">
                                    <option value="programming">Barnaamij-sameynta</option>
                                    <option value="web-dev">Web Development</option>
                                    <option value="mobile-dev">Mobile App Development</option>
                                    <option value="data-science">Data Analysis & Data Science</option>
                                    <option value="ai-ml">AI & Machine Learning</option>
                                    <option value="cybersecurity">Cybersecurity</option>
                                    <option value="cloud-computing">Cloud Computing</option>
                                    <option value="ui-ux">UI/UX Design</option>
                                </optgroup>
                                <optgroup label="📈 Ganacsi & Maamul">
                                    <option value="business-mgmt">Business Management</option>
                                    <option value="entrepreneurship">Entrepreneurship</option>
                                    <option value="project-mgmt">Project Management</option>
                                    <option value="hr-mgmt">Human Resource Management</option>
                                    <option value="supply-chain">Supply Chain & Logistics</option>
                                    <option value="accounting">Accounting & Finance</option>
                                    <option value="digital-marketing">Digital Marketing</option>
                                    <option value="ecommerce">E-commerce</option>
                                </optgroup>
                                <optgroup label="🎨 Hal-abuur & Media">
                                    <option value="graphic-design">Graphic Design</option>
                                    <option value="video-editing">Video Editing</option>
                                    <option value="photography">Photography</option>
                                    <option value="animation">Animation & Motion Graphics</option>
                                    <option value="content-creation">Content Creation</option>
                                    <option value="branding">Branding & Social Media Management</option>
                                </optgroup>
                                <optgroup label="🌍 Luuqado">
                                    <option value="english">English</option>
                                    <option value="arabic">Arabic</option>
                                    <option value="chinese">Chinese (Mandarin)</option>
                                    <option value="french">French</option>
                                    <option value="german">German</option>
                                    <option value="spanish">Spanish</option>
                                    <option value="translation">Translation & Interpretation</option>
                                </optgroup>
                                <optgroup label="🩺 Caafimaad">
                                    <option value="nursing">Nursing</option>
                                    <option value="public-health">Public Health</option>
                                    <option value="nutrition">Nutrition & Dietetics</option>
                                    <option value="mental-health">Mental Health & Counseling</option>
                                    <option value="first-aid">First Aid & Emergency Care</option>
                                </optgroup>
                                <optgroup label="🧑‍🏫 Waxbarasho & Xirfado Nololeed">
                                    <option value="teaching">Teaching Skills</option>
                                    <option value="research">Research Methods</option>
                                    <option value="public-speaking">Public Speaking</option>
                                    <option value="leadership">Leadership & Communication</option>
                                    <option value="critical-thinking">Critical Thinking</option>
                                    <option value="career-dev">Career Development</option>
                                </optgroup>
                                <optgroup label="🛠️ Xirfado Gacan-ku-samays ah">
                                    <option value="electrical">Electrical Installation</option>
                                    <option value="plumbing">Plumbing</option>
                                    <option value="welding">Welding</option>
                                    <option value="automotive">Automotive Mechanics</option>
                                    <option value="solar">Solar Energy Installation</option>
                                    <option value="computer-maint">Computer Maintenance</option>
                                </optgroup>
                                <optgroup label="🌱 Beeraha & Deegaanka">
                                    <option value="farming">Modern Farming</option>
                                    <option value="agribusiness">Agribusiness</option>
                                    <option value="livestock">Livestock Management</option>
                                    <option value="irrigation">Irrigation Systems</option>
                                    <option value="environment">Environmental Management</option>
                                </optgroup>
                            </select>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="message">Fariin (Ikhtiyaari)</label>
                        <textarea id="message" class="form-control" rows="4" placeholder="Halkaan ku qor wax fariin ah oo aad rabto in aad nala wadaagto..."></textarea>
                    </div>
                    
                    <button type="submit" class="btn" style="width: 100%; padding: 1rem; font-size: 1.1rem;">Diiwaan Geli Koorsada</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>Shimpirka Academy</h3>
                    <p>Halkaan waxaan ugu talagalnay in aan horumarino aqoonta iyo xirfadaha dadweynaha Soomaalida adigoo baranaya Afkaaga hooyo. Koorsooyinkeena waxay ka mid yihiin: Teknoolojiyadda, Ganacsiga, Luuqadaha, Caafimaadka, iyo in ka badan.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3>Xiriirka</h3>
                    <ul>
                        <li><i class="fas fa-map-marker-alt"></i> Muqdisho, Soomaaliya</li>
                        <li><i class="fas fa-phone"></i> +252 61 123 4567</li>
                        <li><i class="fas fa-phone"></i> +252 61 987 6543</li>
                        <li><i class="fas fa-envelope"></i> info@shimpirkaacademy.so</li>
                        <li><i class="fas fa-globe"></i> www.shimpirkaacademy.so</li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Koorsooyinka Ugu Caansan</h3>
                    <ul>
                        <li><a href="#tech">Web Development</a></li>
                        <li><a href="#business">Digital Marketing</a></li>
                        <li><a href="#creative">Graphic Design</a></li>
                        <li><a href="#language">English Language</a></li>
                        <li><a href="#health">Nursing (Koorsooyin Gaaban)</a></li>
                        <li><a href="#trade">Electrical Installation</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 Shimpirka Academy. Dhammaan Xuquuqaha Way Dhawrsan Yihiin. | Koorsooyin Kala Duwan Oo Ku Sahli Doona Shaqadaada.</p>
            </div>
        </div>
    </footer>

    <!-- Back to Top Button -->
    <a href="#home" class="back-to-top" id="backToTop">
        <i class="fas fa-chevron-up"></i>
    </a>

    <script>
        // Mobile Menu Toggle
        const mobileMenu = document.getElementById('mobileMenu');
        const navMenu = document.getElementById('navMenu');
        
        mobileMenu.addEventListener('click', () => {
            navMenu.classList.toggle('active');
            
            // Change menu icon
            const icon = mobileMenu.querySelector('i');
            if (icon.classList.contains('fa-bars')) {
                icon.classList.remove('fa-bars');
                icon.classList.add('fa-times');
            } else {
                icon.classList.remove('fa-times');
                icon.classList.add('fa-bars');
            }
        });
        
        // Close mobile menu when clicking on a link
        const navLinks = document.querySelectorAll('nav a');
        navLinks.forEach(link => {
            link.addEventListener('click', () => {
                navMenu.classList.remove('active');
                const icon = mobileMenu.querySelector('i');
                icon.classList.remove('fa-times');
                icon.classList.add('fa-bars');
            });
        });
        
        // Category Tabs Functionality
        const categoryButtons = document.querySelectorAll('.category-btn');
        const categorySections = document.querySelectorAll('.category-section');
        
        categoryButtons.forEach(button => {
            button.addEventListener('click', () => {
                // Remove active class from all buttons
                categoryButtons.forEach(btn => {
                    btn.classList.remove('active');
                    // Reset button background color
                    btn.style.backgroundColor = '#eee';
                    btn.style.color = '#333';
                });
                
                // Add active class to clicked button
                button.classList.add('active');
                
                // Set active button color based on category
                const category = button.getAttribute('data-category');
                let color;
                switch(category) {
                    case 'tech': color = 'var(--tech-color)'; break;
                    case 'business': color = 'var(--business-color)'; break;
                    case 'creative': color = 'var(--creative-color)'; break;
                    case 'language': color = 'var(--language-color)'; break;
                    case 'health': color = 'var(--health-color)'; break;
                    case 'education': color = 'var(--education-color)'; break;
                    case 'trade': color = 'var(--trade-color)'; break;
                    case 'agriculture': color = 'var(--agriculture-color)'; break;
                    default: color = 'var(--secondary-color)';
                }
                
                button.style.backgroundColor = color;
                button.style.color = 'white';
                
                // Show the selected category section
                categorySections.forEach(section => {
                    section.style.display = 'none';
                });
                
                const selectedSection = document.querySelector(`[data-category="${category}"]`);
                if (selectedSection) {
                    selectedSection.style.display = 'block';
                    
                    // Scroll to the selected section
                    window.scrollTo({
                        top: selectedSection.offsetTop - 100,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Set initial active category (Teknoolojiyadda)
        document.querySelector('[data-category="tech"]').style.backgroundColor = 'var(--tech-color)';
        document.querySelector('[data-category="tech"]').style.color = 'white';
        
        // Hide all category sections except the first one initially
        categorySections.forEach((section, index) => {
            if (index !== 0) {
                section.style.display = 'none';
            }
        });
        
        // Form Submission
        const registrationForm = document.getElementById('registrationForm');
        registrationForm.addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form values
            const name = document.getElementById('name').value;
            const course = document.getElementById('course').value;
            
            // Show success message
            alert(`Mahadsanid ${name}! Waxaad diiwaan gashay koorsada. Waxaan kuu soo diri doonaa email ku saabsan tallaabada dambe ee lacag bixinta iyo barashada.`);
            
            // Reset form
            registrationForm.reset();
            
            // Scroll to top
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });
        
        // Back to Top Button
        const backToTopButton = document.getElementById('backToTop');
        
        window.addEventListener('scroll', () => {
            if (window.pageYOffset > 300) {
                backToTopButton.classList.add('show');
            } else {
                backToTopButton.classList.remove('show');
            }
        });
        
        backToTopButton.addEventListener('click', (e) => {
            e.preventDefault();
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>
</body>
</html>
