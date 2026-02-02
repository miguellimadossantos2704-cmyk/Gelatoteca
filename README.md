<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistema de Escala Oficial | Premium Education</title>

    <!-- Fonts: Outfit (Modern/Premium) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;700&display=swap" rel="stylesheet">

    <!-- Icons: FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- Styles -->
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Navigation -->
    <nav class="navbar">
        <div class="logo">
            <span class="logo-icon"><i class="fa-solid fa-graduation-cap"></i></span>
            <span class="logo-text">Miguel Faculdades</span>
        </div>
        <div class="nav-links">
            <a href="#" class="active" onclick="window.scrollTo(0,0)">Início</a>
            <a href="#" onclick="app.scrollToCourses()">Cursos</a>
            <a href="#benefits">Vantagens</a>
        </div>
        <!-- Urgency Badge in Nav -->
        <div class="nav-urgency">
            <span class="pulse-dot"></span> Vagas Abertas: 2026/1
        </div>
    </nav>

    <!-- Main Content Area -->
    <main id="main-content">
        <!-- Seletivo Hero Section -->
        <section class="hero seletivo-hero">
            <div class="hero-left">
                <div class="badge-pill">🎓 Inscrições Abertas</div>
                <h1>Seu Futuro de <span class="highlight">Elite</span> Começa Aqui.</h1>
                <p class="hero-subtitle">
                    Acesse a formação oficial mais completa em TI, Matemática, Inglês e Programação.
                    <br><strong>Garanta sua vaga com condições exclusivas.</strong>
                </p>
                <div class="entrance-badge">
                    <i class="fa-solid fa-id-card"></i> Entrada via <strong>ENEM</strong> ou <strong>Vestibular Digital
                        IA</strong>
                </div>
                <div class="hero-checked-list">
                    <span><i class="fa-solid fa-check-circle"></i> Certificado Reconhecido</span>
                    <span><i class="fa-solid fa-check-circle"></i> +50 Cursos Inclusos</span>
                    <span><i class="fa-solid fa-check-circle"></i> Mentoria de Carreira</span>
                </div>
            </div>

            <div class="hero-right">
                <!-- Embedded Lead Capture Form -->
                <div class="lead-form-card">
                    <div class="form-header">
                        <h3>Inscreva-se Agora</h3>
                        <p>Preencha para garantir sua vaga</p>
                    </div>
                    <form id="lead-form">
                        <div class="input-group">
                            <div class="input-wrapper">
                                <i class="fa-solid fa-user"></i>
                                <input type="text" placeholder="Nome Completo" required>
                            </div>
                        </div>
                        <div class="input-group">
                            <div class="input-wrapper">
                                <i class="fa-solid fa-envelope"></i>
                                <input type="email" placeholder="Seu melhor e-mail" required>
                            </div>
                        </div>
                        <div class="input-group">
                            <div class="input-wrapper">
                                <i class="fa-solid fa-phone"></i>
                                <input type="tel" placeholder="(11) 99999-9999" required>
                            </div>
                        </div>
                        <div class="input-group">
                            <div class="input-wrapper">
                                <i class="fa-solid fa-book-open"></i>
                                <select required>
                                    <option value="" disabled selected>Interesse Principal</option>
                                    <option value="ti">Tecnologia (TI)</option>
                                    <option value="math">Matemática</option>
                                    <option value="prog">Programação Fullstack</option>
                                    <option value="ing">Inglês Técnico</option>
                                </select>
                            </div>
                        </div>
                        <button type="submit" class="btn btn-primary btn-block btn-pulse">
                            QUERO MINHA VAGA
                            <i class="fa-solid fa-arrow-right"></i>
                        </button>
                        <p class="secure-text"><i class="fa-solid fa-lock"></i> Seus dados estão seguros</p>
                    </form>
                </div>
            </div>
        </section>

        <!-- Partners Section (New) -->
        <div class="partners-marquee">
            <div class="marquee-content">
                <span>HARVARD</span>
                <span>•</span>
                <span>MIT</span>
                <span>•</span>
                <span>STANFORD</span>
                <span>•</span>
                <span>CAMBRIDGE</span>
                <span>•</span>
                <span>OXFORD</span>
                <span>•</span>
                <span>YALE</span>
                <span>•</span>
                <span>PRINCETON</span>
                <span>•</span>
                <span>COLUMBIA</span>
                <span>•</span>
                <span>LSE</span>
                <span>•</span>
                <span>USP</span>
                <span>•</span>
                <span>UNICAMP</span>
                <span>HARVARD</span>
                <span>•</span>
                <span>MIT</span>
                <span>•</span>
                <span>STANFORD</span>
            </div>
        </div>

        <!-- Gran-Style Tech Benefits -->
        <section class="benefits-stripe" id="benefits">
            <div class="benefit-item">
                <i class="fa-solid fa-mobile-screen-button"></i>
                <div>
                    <h4>App Offline</h4>
                    <p>Estude sem internet</p>
                </div>
            </div>
            <div class="benefit-item">
                <i class="fa-solid fa-bolt"></i>
                <div>
                    <h4>Aceleração</h4>
                    <p>Uma disciplina por vez</p>
                </div>
            </div>
            <div class="benefit-item">
                <i class="fa-solid fa-graduation-cap"></i>
                <div>
                    <h4>Graduação + Pós</h4>
                    <p>Saia com 2 títulos</p>
                </div>
            </div>
            <div class="benefit-item">
                <i class="fa-solid fa-robot"></i>
                <div>
                    <h4>Correção IA</h4>
                    <p>Feedback imediato</p>
                </div>
            </div>
        </section>

        <!-- Pricing Section (Gran Style) -->
        <section class="pricing-section">
            <div class="section-header">
                <h2>Planos de Acesso</h2>
                <p>Escolha a modalidade ideal para o seu momento.</p>
            </div>
            <div class="pricing-grid">
                <!-- Social Plan -->
                <div class="pricing-card social">
                    <div class="badge-pill">Acessibilidade</div>
                    <h3>Graduação Social</h3>
                    <div class="price">
                        <span class="currency">R$</span>
                        <span class="amount">89,90</span>
                        <span class="period">/mês</span>
                    </div>
                    <ul class="features-list">
                        <li><i class="fa-solid fa-check"></i> Para renda até 1.5 salários</li>
                        <li><i class="fa-solid fa-check"></i> Desempregados ou Auxílio</li>
                        <li><i class="fa-solid fa-check"></i> Acesso Completo</li>
                    </ul>
                    <button class="btn btn-outline btn-block">Comprovar Requisitos</button>
                </div>

                <!-- Unlimited Plan (Hero) -->
                <div class="pricing-card unlimited">
                    <div class="badge-pill premium">Mais Escolhido</div>
                    <h3>Assinatura Ilimitada</h3>
                    <div class="price">
                        <span class="currency">R$</span>
                        <span class="amount">149,90</span>
                        <span class="period">/mês</span>
                    </div>
                    <p class="promo-text">Graduação + Pós-Graduação Inclusa</p>
                    <ul class="features-list">
                        <li><i class="fa-solid fa-check"></i> <strong>Dupla Titulação</strong></li>
                        <li><i class="fa-solid fa-check"></i> Cursos Livres Ilimitados</li>
                        <li><i class="fa-solid fa-check"></i> Mentor IA 24h</li>
                        <li><i class="fa-solid fa-check"></i> Acesso Vitalício ao Material</li>
                    </ul>
                    <button class="btn btn-primary btn-block btn-pulse">Quero Ser Ilimitado</button>
                </div>

                <!-- Flex Plan -->
                <div class="pricing-card flex">
                    <div class="badge-pill">Flexibilidade</div>
                    <h3>Graduação Flex</h3>
                    <div class="price">
                        <span class="currency">R$</span>
                        <span class="amount">119,90</span>
                        <span class="period">/mês</span>
                    </div>
                    <ul class="features-list">
                        <li><i class="fa-solid fa-check"></i> Escolha seu ritmo</li>
                        <li><i class="fa-solid fa-check"></i> Sem fidelidade</li>
                        <li><i class="fa-solid fa-check"></i> Trancamento fácil</li>
                    </ul>
                    <button class="btn btn-outline btn-block">Assinar Flex</button>
                </div>
            </div>
        </section>

        <!-- Stats Section -->
        <section class="stats">
            <div class="stat-item">
                <h3>+200</h3>
                <p>Cursos de Graduação</p>
            </div>
            <div class="stat-item">
                <h3>50k+</h3>
                <p>Alunos Formados</p>
            </div>
            <div class="stat-item">
                <h3>5.0</h3>
                <p>Conceito Institucional</p>
            </div>
        </section>

        <!-- Courses Section -->
        <section class="courses-section" id="courses">
            <div class="section-header">
                <h2>Encontre seu Curso Superior</h2>
                <div class="tabs">
                    <button class="tab active" data-category="all">Todos</button>
                    <button class="tab" data-category="ti">Tecnologia</button>
                    <button class="tab" data-category="health">Saúde</button>
                    <button class="tab" data-category="law">Direito</button>
                    <button class="tab" data-category="eng">Engenharia</button>
                    <button class="tab" data-category="business">Negócios</button>
                    <button class="tab" data-category="design">Design</button>
                </div>
            </div>

            <div class="course-grid" id="course-grid">
                <!-- Courses will be injected here by JS -->
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-logo">
                <i class="fa-solid fa-graduation-cap"></i> Sistema de Escala
            </div>
            <div class="footer-links">
                <a href="#">Termos</a>
                <a href="#">Privacidade</a>
                <a href="#">Suporte</a>
            </div>
            <p>&copy; 2026 Sistema de Escala Oficial. Todos os direitos reservados.</p>
        </div>
    </footer>

    <!-- Login Modal -->
    <div class="modal-overlay hidden" id="login-modal">
        <div class="modal">
            <button class="close-modal" id="close-modal"><i class="fa-solid fa-xmark"></i></button>
            <div class="modal-header">
                <h2>Bem-vindo de volta</h2>
                <p>Acesse sua conta premium</p>
            </div>
            <form class="auth-form" id="login-form">
                <div class="input-group">
                    <label>Email</label>
                    <div class="input-wrapper">
                        <i class="fa-solid fa-envelope"></i>
                        <input type="email" placeholder="seu@email.com" required>
                    </div>
                </div>
                <div class="input-group">
                    <label>Senha</label>
                    <div class="input-wrapper">
                        <i class="fa-solid fa-lock"></i>
                        <input type="password" placeholder="••••••••" required>
                    </div>
                </div>
                <button type="submit" class="btn btn-primary btn-block">Acessar Plataforma</button>
            </form>
            <div class="modal-footer">
                <p>Não tem conta? <a href="#">Registre-se</a></p>
            </div>
        </div>
    </div>

    <!-- Register Modal -->
    <div class="modal-overlay hidden" id="register-modal">
        <div class="modal">
            <button class="close-modal" id="close-register-modal"><i class="fa-solid fa-xmark"></i></button>
            <div class="modal-header">
                <h2>Crie sua Conta</h2>
                <p>Junte-se à elite da tecnologia</p>
            </div>
            <form class="auth-form" id="register-form">
                <div class="input-group">
                    <label>Nome Completo</label>
                    <div class="input-wrapper">
                        <i class="fa-solid fa-user"></i>
                        <input type="text" placeholder="Seu nome" required>
                    </div>
                </div>
                <div class="input-group">
                    <label>Email</label>
                    <div class="input-wrapper">
                        <i class="fa-solid fa-envelope"></i>
                        <input type="email" placeholder="seu@email.com" required>
                    </div>
                </div>
                <div class="input-group">
                    <label>Senha</label>
                    <div class="input-wrapper">
                        <i class="fa-solid fa-lock"></i>
                        <input type="password" placeholder="••••••••" required>
                    </div>
                </div>
                <button type="submit" class="btn btn-primary btn-block">Criar Conta Grátis</button>
            </form>
            <div class="modal-footer">
                <p>Já tem conta? <a href="#" id="switch-to-login">Entrar</a></p>
            </div>
        </div>
    </div>

    <!-- Course Detail Modal -->
    <div class="modal-overlay hidden" id="course-modal">
        <div class="modal box-lg">
            <button class="close-modal" id="close-course-modal"><i class="fa-solid fa-xmark"></i></button>
            <div id="course-modal-content">
                <!-- Content injected by JS -->
            </div>
        </div>
    </div>

    <script src="js/courses.js"></script>
    <script src="js/app.js"></script>
</body>

</html>
