<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>АкваДом | Профессиональные системы водоочистки</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Общие стили */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f8fbfe;
            color: #333;
            line-height: 1.6;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Шапка */
        header {
            background: linear-gradient(135deg, #0a4a7a 0%, #0c7b93 100%);
            color: white;
            padding: 18px 0;
            box-shadow: 0 4px 20px rgba(10, 74, 122, 0.15);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo-icon {
            font-size: 2.8rem;
            color: #2bd2ff;
            filter: drop-shadow(0 0 8px rgba(43, 210, 255, 0.5));
        }

        .logo-text h1 {
            font-size: 2.4rem;
            font-weight: 800;
            letter-spacing: 0.5px;
            background: linear-gradient(to right, #8ae6ff, #2bd2ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }

        .logo-text p {
            font-size: 0.95rem;
            opacity: 0.9;
            margin-top: 3px;
            font-weight: 500;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            padding: 10px 18px;
            border-radius: 6px;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        nav a:hover {
            background-color: rgba(255, 255, 255, 0.2);
            transform: translateY(-3px);
        }

        /* Герой */
        .hero {
            padding: 120px 0;
            background: linear-gradient(rgba(10, 74, 122, 0.85), rgba(12, 123, 147, 0.85)), 
                        url('https://images.unsplash.com/photo-1541140532154-b024d705b90a?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80') center/cover no-repeat;
            color: white;
            text-align: center;
            border-radius: 0 0 40px 40px;
            margin-bottom: 60px;
        }

        .hero-content {
            max-width: 900px;
            margin: 0 auto;
        }

        .hero h2 {
            font-size: 3.2rem;
            margin-bottom: 25px;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.4rem;
            margin-bottom: 35px;
            opacity: 0.95;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }

        .cta-button {
            display: inline-flex;
            align-items: center;
            gap: 12px;
            background: linear-gradient(to right, #00c6ff, #0072ff);
            color: white;
            padding: 18px 45px;
            font-size: 1.3rem;
            font-weight: 700;
            text-decoration: none;
            border-radius: 50px;
            box-shadow: 0 8px 25px rgba(0, 114, 255, 0.4);
            transition: all 0.4s ease;
            border: none;
23:07
cursor: pointer;
        }

        .cta-button:hover {
            transform: translateY(-7px);
            box-shadow: 0 12px 30px rgba(0, 114, 255, 0.6);
            background: linear-gradient(to right, #0072ff, #00c6ff);
        }

        /* Преимущества */
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 35px;
            margin: 60px 0;
        }

        .feature-card {
            background: white;
            border-radius: 16px;
            padding: 35px 30px;
            box-shadow: 0 10px 30px rgba(10, 74, 122, 0.08);
            transition: all 0.3s ease;
            border-left: 6px solid #00c6ff;
            text-align: center;
        }

        .feature-card:hover {
            transform: translateY(-12px);
            box-shadow: 0 18px 40px rgba(10, 74, 122, 0.15);
        }

        .feature-icon {
            font-size: 3.5rem;
            color: #0a4a7a;
            margin-bottom: 25px;
            background: linear-gradient(135deg, #e6f7ff, #c2ebff);
            width: 90px;
            height: 90px;
            line-height: 90px;
            border-radius: 50%;
            margin-left: auto;
            margin-right: auto;
        }

        .feature-card h3 {
            font-size: 1.6rem;
            margin-bottom: 15px;
            color: #0a4a7a;
        }

        /* Услуги */
        .services-section {
            background: linear-gradient(135deg, #f0f9ff 0%, #e6f7ff 100%);
            padding: 80px 0;
            border-radius: 40px;
            margin: 80px 0;
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
            color: #0a4a7a;
            font-size: 2.7rem;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 100px;
            height: 6px;
            background: linear-gradient(to right, #00c6ff, #0072ff);
            margin: 20px auto;
            border-radius: 3px;
        }

        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 35px;
        }

        .service-card {
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 12px 30px rgba(10, 74, 122, 0.1);
            transition: all 0.3s ease;
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(10, 74, 122, 0.2);
        }

        .service-img {
            height: 200px;
            background: linear-gradient(135deg, #0c7b93, #0a4a7a);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 4rem;
        }

        .service-content {
            padding: 30px;
        }

        .service-content h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: #0a4a7a;
        }

        /* Этапы работы */
        .steps {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            margin: 60px 0;
        }

        .step {
            flex: 1;
            min-width: 250px;
            text-align: center;
            padding: 25px;
            position: relative;
        }

        .step-number {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #00c6ff, #0072ff);
            color: white;
            border-radius: 50%;
            font-size: 1.8rem;
            font-weight: bold;
            line-height: 60px;
            margin: 0 auto 20px;
        }

        /* Контакты */
        .contact-section {
            background: #0a4a7a;
            color: white;
            padding: 80px 0;
            border-radius: 40px 40px 0 0;
23:07
margin-top: 80px;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 50px;
            margin-top: 50px;
        }

        .contact-info h3 {
            color: #2bd2ff;
            margin-bottom: 25px;
            font-size: 1.8rem;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 20px;
            font-size: 1.1rem;
        }

        .contact-icon {
            font-size: 1.5rem;
            color: #2bd2ff;
            width: 40px;
        }

        /* Футер */
        footer {
            background: #083356;
            color: #c2ebff;
            padding: 40px 0 20px;
            text-align: center;
        }

        .copyright {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.95rem;
            opacity: 0.8;
        }

        /* Адаптивность */
        @media (max-width: 992px) {
            .hero h2 {
                font-size: 2.6rem;
            }
            
            .section-title {
                font-size: 2.3rem;
            }
        }

        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 20px;
            }

            nav ul {
                flex-wrap: wrap;
                justify-content: center;
                gap: 15px;
            }

            .hero {
                padding: 80px 0;
            }

            .hero h2 {
                font-size: 2.2rem;
            }

            .hero p {
                font-size: 1.2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Шапка -->
    <header>
        <div class="container header-content">
            <div class="logo">
                <div class="logo-icon">
                    <i class="fas fa-tint"></i>
                </div>
                <div class="logo-text">
                    <h1>АкваДом</h1>
                    <p>Профессиональные системы водоочистки</p>
                </div>
            </div>
            <nav>
                <ul>
                    <li><a href="#main"><i class="fas fa-home"></i> Главная</a></li>
                    <li><a href="#services"><i class="fas fa-filter"></i> Услуги</a></li>
                    <li><a href="#features"><i class="fas fa-star"></i> Преимущества</a></li>
                    <li><a href="#contact"><i class="fas fa-phone"></i> Контакты</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Основной блок -->
    <section id="main" class="hero">
        <div class="container hero-content">
            <h2>Чистая вода в каждом доме</h2>
            <p>Профессиональный монтаж и обслуживание систем водоочистки. Фильтры для воды под ключ с гарантией 5 лет.</p>
            <a href="#contact" class="cta-button">
                <i class="fas fa-calendar-check"></i> Бесплатный анализ воды
            </a>
        </div>
    </section>

    <!-- Преимущества -->
    <section id="features" class="container">
        <h2 class="section-title">Почему выбирают нас</h2>
        <div class="features">
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-award"></i>
                </div>
                <h3>Опыт 15 лет</h3>
                <p>Более 1000 установленных систем по всему региону. Работаем с 2008 года.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-shield-alt"></i>
                </div>
                <h3>Гарантия 5 лет</h3>
                <p>Самая длительная гарантия на оборудование и монтаж на рынке.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
23:07
<i class="fas fa-flask"></i>
                </div>
                <h3>Анализ воды</h3>
                <p>Бесплатный химический анализ воды из вашего источника перед подбором системы.</p>
            </div>
        </div>
    </section>

    <!-- Услуги -->
    <section id="services" class="services-section">
        <div class="container">
            <h2 class="section-title">Наши услуги</h2>
            <div class="services">
                <div class="service-card">
                    <div class="service-img">
                        <i class="fas fa-house-user"></i>
                    </div>
                    <div class="service-content">
                        <h3>Для квартир и домов</h3>
                        <p>Компактные системы очистки под мойку, магистральные фильтры, умягчители, обезжелезиватели.</p>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-img">
                        <i class="fas fa-industry"></i>
                    </div>
                    <div class="service-content">
                        <h3>Для предприятий</h3>
                        <p>Промышленные системы водоочистки, установки обратного осмоса, системы подготовки воды для производства.</p>
                    </div>
                </div>
                <div class="service-card">
                    <div class="service-img">
                        <i class="fas fa-wrench"></i>
                    </div>
                    <div class="service-content">
                        <h3>Обслуживание</h3>
                        <p>Регламентное обслуживание, замена картриджей, ремонт оборудования, консультации по эксплуатации.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Этапы работы -->
    <section class="container">
        <h2 class="section-title">Как мы работаем</h2>
        <div class="steps">
            <div class="step">
                <div class="step-number">1</div>
                <h3>Анализ воды</h3>
                <p>Бесплатный выезд и забор проб для лабораторного анализа</p>
            </div>
            <div class="step">
                <div class="step-number">2</div>
                <h3>Подбор системы</h3>
                <p>Рекомендация оптимального оборудования по результатам анализа</p>
            </div>
            <div class="step">
                <div class="step-number">3</div>
                <h3>Монтаж</h3>
                <p>Установка системы нашими сертифицированными специалистами</p>
            </div>
            <div class="step">
                <div class="step-number">4</div>
                <h3>Гарантия</h3>
                <p>Контроль качества и сервисное обслуживание в течение 5 лет</p>
            </div>
        </div>
    </section>

    <!-- Контакты -->
    <section id="contact" class="contact-section">
        <div class="container">
            <h2 class="section-title" style="color: white;">Контакты</h2>
            <div class="contact-grid">
                <div class="contact-info">
                    <h3>Свяжитесь с нами</h3>
                    <div class="contact-item">
                        <div class="contact-icon"><i class="fas fa-map-marker-alt"></i></div>
                        <div>г. Москва, ул. Водная, д. 28, офис 415</div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon"><i class="fas fa-phone"></i></div>
                        <div>+7 (495) 123-45-67<br>+7 (999) 765-43-21</div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon"><i class="fas fa-envelope"></i></div>
                        <div>info@akvadom-voda.ru<br>zakaz@akvadom-voda.ru</div>
                    </div>
                    <div class="contact-item">
23:07
<div class="contact-icon"><i class="fas fa-clock"></i></div>
                        <div>Пн-Пт: 8:00-20:00<br>Сб-Вс: 9:00-18:00</div>
                    </div>
                </div>
                <div class="contact-info">
                    <h3>Бесплатная консультация</h3>
                    <p style="margin-bottom: 25px;">Оставьте заявку, и наш инженер свяжется с вами в течение 30 минут для бесплатной консультации.</p>
                    <a href="tel:+74951234567" class="cta-button" style="display: inline-flex;">
                        <i class="fas fa-phone-alt"></i> Позвонить сейчас
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Футер -->
    <footer>
        <div class="container">
            <div class="footer-logo">
                <h3 style="color: #2bd2ff; font-size: 2rem; margin-bottom: 10px;">АкваДом</h3>
                <p>Чистая вода — наша профессия</p>
            </div>
            <div class="copyright">
                <p>&copy; 2023 ООО "АкваДом". Все права защищены. Лицензия № ЛО-77-123456 от 12.03.2018</p>
            </div>
        </div>
    </footer>

    <script>
        // Плавная прокрутка
        document.querySelectorAll('nav a, .cta-button').forEach(anchor => {
            if(anchor.getAttribute('href') && anchor.getAttribute('href').startsWith('#')) {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    const targetId = this.getAttribute('href');
                    if(targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    if(targetElement) {
                        window.scrollTo({
                            top: targetElement.offsetTop - 80,
                            behavior: 'smooth'
                        });
                    }
                });
            }
        });

        // Обработка кнопок
        document.querySelectorAll('.cta-button').forEach(button => {
            button.addEventListener('click', function(e) {
                if(this.getAttribute('href') === '#contact') {
                    setTimeout(() => {
                        alert('Спасибо за заявку! Наш специалист свяжется с вами в течение 30 минут для записи на бесплатный анализ воды.');
                    }, 500);
                }
            });
        });

        // Динамическое изменение шапки при скролле
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.boxShadow = '0 6px 25px rgba(10, 74, 122, 0.2)';
                header.style.padding = '12px 0';
            } else {
                header.style.boxShadow = '0 4px 20px rgba(10, 74, 122, 0.15)';
                header.style.padding = '18px 0';
            }
        });
    </script>
</body>
</html>
