# Madiop-diop-modelo-
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Madiop Diop | Modelo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,400&family=Montserrat:wght@200;300;400;500&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
    <style>
        :root {
            --color-bg: #0a0a0a;
            --color-text: #f5f5f5;
            --color-accent: #d4af37;
        }
        
        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--color-bg);
            color: var(--color-text);
            overflow-x: hidden;
        }
        
        .font-serif {
            font-family: 'Cormorant Garamond', serif;
        }
        
        /* Custom Cursor */
        .cursor-dot,
        .cursor-outline {
            position: fixed;
            top: 0;
            left: 0;
            transform: translate(-50%, -50%);
            border-radius: 50%;
            z-index: 9999;
            pointer-events: none;
        }
        
        .cursor-dot {
            width: 5px;
            height: 5px;
            background-color: white;
        }
        
        .cursor-outline {
            width: 30px;
            height: 30px;
            border: 1px solid rgba(255, 255, 255, 0.5);
            transition: width 0.2s, height 0.2s, background-color 0.2s;
        }
        
        .cursor-outline.hover {
            width: 60px;
            height: 60px;
            background-color: rgba(212, 175, 55, 0.1);
            border-color: var(--color-accent);
        }
        
        /* Grain Overlay */
        .grain {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9000;
            opacity: 0.03;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
        }
        
        /* Text Reveal Animation */
        .reveal-text {
            clip-path: polygon(0 0, 100% 0, 100% 100%, 0% 100%);
        }
        
        .char {
            display: inline-block;
            transform: translateY(100%);
            opacity: 0;
        }
        
        /* Gallery Hover Effect */
        .gallery-item {
            overflow: hidden;
            position: relative;
        }
        
        .gallery-item img {
            transition: transform 0.7s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }
        
        .gallery-item:hover img {
            transform: scale(1.05);
        }
        
        .gallery-overlay {
            background: linear-gradient(to top, rgba(0,0,0,0.8) 0%, transparent 100%);
            opacity: 0;
            transition: opacity 0.4s ease;
        }
        
        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        }
        
        /* Smooth Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        
        ::-webkit-scrollbar-track {
            background: #0a0a0a;
        }
        
        ::-webkit-scrollbar-thumb {
            background: #333;
            border-radius: 4px;
        }
        
        ::-webkit-scrollbar-thumb:hover {
            background: var(--color-accent);
        }
        
        /* Magnetic Button */
        .magnetic-btn {
            transition: transform 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }
        
        /* Stats Counter */
        .stat-value {
            font-variant-numeric: tabular-nums;
        }
        
        /* Input Autofill */
        input:-webkit-autofill,
        input:-webkit-autofill:hover,
        input:-webkit-autofill:focus,
        textarea:-webkit-autofill,
        textarea:-webkit-autofill:hover,
        textarea:-webkit-autofill:focus {
            -webkit-text-fill-color: white;
            -webkit-box-shadow: 0 0 0px 1000px #1a1a1a inset;
            transition: background-color 5000s ease-in-out 0s;
        }

        /* 360 Viewer Style */
        .rotate-360 {
            cursor: grab;
        }
        .rotate-360:active {
            cursor: grabbing;
        }
    </style>
</head>
<body class="antialiased selection:bg-yellow-600 selection:text-black">

    <!-- Grain Overlay -->
    <div class="grain"></div>
    
    <!-- Custom Cursor -->
    <div class="cursor-dot hidden md:block"></div>
    <div class="cursor-outline hidden md:block"></div>

    <!-- Navigation -->
    <nav class="fixed top-0 w-full z-50 px-6 py-6 mix-blend-difference">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <a href="#" class="text-2xl font-serif italic tracking-wider hover:text-yellow-600 transition-colors cursor-pointer" data-cursor="hover">
                Madiop.
            </a>
            <div class="hidden md:flex space-x-8 text-sm tracking-widest uppercase">
                <a href="#portfolio" class="hover:text-yellow-600 transition-colors cursor-pointer" data-cursor="hover">Portfolio</a>
                <a href="#about" class="hover:text-yellow-600 transition-colors cursor-pointer" data-cursor="hover">Sobre Mí</a>
                <a href="#contact" class="hover:text-yellow-600 transition-colors cursor-pointer" data-cursor="hover">Contacto</a>
            </div>
            <button class="md:hidden text-white" onclick="toggleMenu()">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M4 6h16M4 12h16M4 18h16"/>
                </svg>
            </button>
        </div>
    </nav>

    <!-- Mobile Menu -->
    <div id="mobile-menu" class="fixed inset-0 bg-black z-40 transform translate-x-full transition-transform duration-500 flex flex-col justify-center items-center space-y-8 text-2xl font-serif">
        <a href="#portfolio" onclick="toggleMenu()" class="hover:text-yellow-600 transition-colors">Portfolio</a>
        <a href="#about" onclick="toggleMenu()" class="hover:text-yellow-600 transition-colors">Sobre Mí</a>
        <a href="#contact" onclick="toggleMenu()" class="hover:text-yellow-600 transition-colors">Contacto</a>
    </div>

    <!-- Hero Section -->
    <section class="relative h-screen flex items-center justify-center overflow-hidden">
        <div class="absolute inset-0 z-0">
            <img src="/mnt/kimi/upload/845EAD02-64D4-4D82-B7AC-B28F7AC8E24C.jpg" 
                 alt="Madiop Diop - Portrait" 
                 class="w-full h-full object-cover opacity-40 scale-110"
                 id="hero-image">
            <div class="absolute inset-0 bg-gradient-to-b from-black/50 via-transparent to-black"></div>
        </div>
        
        <div class="relative z-10 text-center px-4 max-w-5xl mx-auto">
            <p class="text-sm md:text-base tracking-[0.3em] uppercase mb-4 opacity-0 translate-y-10" id="hero-subtitle">
                Modelo Masculino
            </p>
            <h1 class="text-6xl md:text-8xl lg:text-9xl font-serif italic mb-6 overflow-hidden">
                <span class="block reveal-text">
                    <span class="char inline-block">M</span><span class="char inline-block">a</span><span class="char inline-block">d</span><span class="char inline-block">i</span><span class="char inline-block">o</span><span class="char inline-block">p</span><span class="char inline-block">&nbsp;</span><span class="char inline-block">D</span><span class="char inline-block">i</span><span class="char inline-block">o</span><span class="char inline-block">p</span>
                </span>
            </h1>
            <p class="text-lg md:text-xl font-light max-w-2xl mx-auto opacity-0 translate-y-10 delay-300" id="hero-text">
                Especializado en moda editorial, comercial y pasarela. Basado en Bilbao, disponible worldwide.
            </p>
            <div class="mt-12 opacity-0 translate-y-10" id="hero-cta">
                <a href="#contact" class="magnetic-btn inline-block border border-white/30 px-8 py-4 text-sm tracking-widest uppercase hover:bg-white hover:text-black transition-all duration-300 cursor-pointer" data-cursor="hover">
                    Book Now
                </a>
            </div>
        </div>

        <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce">
            <svg class="w-6 h-6 text-white/50" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M19 14l-7 7m0 0l-7-7m7 7V3"/>
            </svg>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="py-20 px-6 border-b border-white/10">
        <div class="max-w-7xl mx-auto grid grid-cols-2 md:grid-cols-5 gap-8 text-center">
            <div class="stat-item opacity-0 translate-y-8">
                <p class="text-3xl md:text-4xl font-serif italic text-yellow-600 stat-value" data-target="182">0</p>
                <p class="text-xs uppercase tracking-widest mt-2 text-white/60">Altura (cm)</p>
            </div>
            <div class="stat-item opacity-0 translate-y-8">
                <p class="text-3xl md:text-4xl font-serif italic text-yellow-600 stat-value" data-target="102">0</p>
                <p class="text-xs uppercase tracking-widest mt-2 text-white/60">Pecho (cm)</p>
            </div>
            <div class="stat-item opacity-0 translate-y-8">
                <p class="text-3xl md:text-4xl font-serif italic text-yellow-600 stat-value" data-target="77">0</p>
                <p class="text-xs uppercase tracking-widest mt-2 text-white/60">Cintura (cm)</p>
            </div>
            <div class="stat-item opacity-0 translate-y-8">
                <p class="text-3xl md:text-4xl font-serif italic text-yellow-600 stat-value" data-target="104">0</p>
                <p class="text-xs uppercase tracking-widest mt-2 text-white/60">Cadera (cm)</p>
            </div>
            <div class="stat-item opacity-0 translate-y-8 col-span-2 md:col-span-1">
                <p class="text-3xl md:text-4xl font-serif italic text-yellow-600">10.5</p>
                <p class="text-xs uppercase tracking-widest mt-2 text-white/60">Zapato (US)</p>
            </div>
        </div>
    </section>

    <!-- Portfolio Grid -->
    <section id="portfolio" class="py-32 px-6">
        <div class="max-w-7xl mx-auto">
            <div class="flex flex-col md:flex-row justify-between items-end mb-16">
                <div>
                    <h2 class="text-4xl md:text-6xl font-serif italic mb-4">Portfolio</h2>
                    <p class="text-white/60 max-w-md">Selección de trabajos recientes en moda editorial, campañas comerciales y proyectos creativos.</p>
                </div>
                <div class="flex space-x-4 mt-6 md:mt-0">
                    <button class="filter-btn active text-xs uppercase tracking-widest border-b border-yellow-600 pb-1" data-filter="all">Todo</button>
                    <button class="filter-btn text-xs uppercase tracking-widest border-b border-transparent hover:border-white/30 pb-1 transition-colors" data-filter="shirt">Con Camiseta</button>
                    <button class="filter-btn text-xs uppercase tracking-widest border-b border-transparent hover:border-white/30 pb-1 transition-colors" data-filter="noshirt">Sin Camiseta</button>
                    <button class="filter-btn text-xs uppercase tracking-widest border-b border-transparent hover:border-white/30 pb-1 transition-colors" data-filter="portrait">Retratos</button>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4" id="gallery-grid">
                <!-- SIN CAMISETA - Frente -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="noshirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/99D86A9E-E27C-4812-A4F4-BA5EF031DD12.jpg" alt="Madiop - Frente sin camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Frente</h3>
                        </div>
                    </div>
                </div>

                <!-- CON CAMISETA - Frente -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="shirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/C06EE76A-D6BD-49D9-957D-73B89C1D90D5.jpg" alt="Madiop - Frente con camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Frente Outfit</h3>
                        </div>
                    </div>
                </div>

                <!-- RETRATO - Frente -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="portrait" data-cursor="hover">
                    <img src="/mnt/kimi/upload/845EAD02-64D4-4D82-B7AC-B28F7AC8E24C.jpg" alt="Madiop - Retrato frente" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Beauty</p>
                            <h3 class="text-xl font-serif italic">Portrait</h3>
                        </div>
                    </div>
                </div>

                <!-- SIN CAMISETA - Perfil Izq -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="noshirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/21F78092-D057-4AC7-B741-CE8B1802985D.jpg" alt="Madiop - Perfil izquierdo sin camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Perfil Izquierdo</h3>
                        </div>
                    </div>
                </div>

                <!-- CON CAMISETA - Perfil Izq -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="shirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/48872FB5-400A-48EC-95EE-587FF028CF9F.jpg" alt="Madiop - Perfil izquierdo con camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Perfil Izquierdo Outfit</h3>
                        </div>
                    </div>
                </div>

                <!-- RETRATO - Perfil Izq -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="portrait" data-cursor="hover">
                    <img src="/mnt/kimi/upload/1DC7D131-014D-4492-8EB3-33EC735A3BEA.jpg" alt="Madiop - Perfil izquierdo retrato" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Beauty</p>
                            <h3 class="text-xl font-serif italic">Side Profile</h3>
                        </div>
                    </div>
                </div>

                <!-- SIN CAMISETA - Espalda -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="noshirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/EDF87273-7028-4BF7-8F9A-327E95001281.jpg" alt="Madiop - Espalda sin camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Espalda</h3>
                        </div>
                    </div>
                </div>

                <!-- CON CAMISETA - Espalda -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="shirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/8D3BD1CC-AAF6-476B-9559-E8839BB44AF8.jpg" alt="Madiop - Espalda con camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Espalda Outfit</h3>
                        </div>
                    </div>
                </div>

                <!-- RETRATO - Espalda/Cabeza -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="portrait" data-cursor="hover">
                    <img src="/mnt/kimi/upload/F7722C1D-356A-46F0-B2E0-0E16A7A214D6.jpg" alt="Madiop - Espalda cabeza" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Beauty</p>
                            <h3 class="text-xl font-serif italic">Back Head</h3>
                        </div>
                    </div>
                </div>

                <!-- SIN CAMISETA - Perfil Der -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="noshirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/B362080F-5C0D-4030-9BF8-2F8248CF63A4.jpg" alt="Madiop - Perfil derecho sin camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Perfil Derecho</h3>
                        </div>
                    </div>
                </div>

                <!-- CON CAMISETA - Perfil Der -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="shirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/947C5B11-BE63-4E21-9464-DFA0440EA6E2.jpg" alt="Madiop - Perfil derecho con camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Perfil Derecho Outfit</h3>
                        </div>
                    </div>
                </div>

                <!-- RETRATO - Perfil Der -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="portrait" data-cursor="hover">
                    <img src="/mnt/kimi/upload/59953E90-4970-4509-B2B8-635498D29BF3.jpg" alt="Madiop - Perfil derecho retrato" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Beauty</p>
                            <h3 class="text-xl font-serif italic">Right Profile</h3>
                        </div>
                    </div>
                </div>

                <!-- SIN CAMISETA - 3/4 -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="noshirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/82693C39-4F86-492E-A05F-86CE92A7FE33.jpg" alt="Madiop - 3/4 sin camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Tres Cuartos</h3>
                        </div>
                    </div>
                </div>

                <!-- CON CAMISETA - 3/4 -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="shirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/A8603715-DB6B-4C84-9F76-4D5B23218E91.jpg" alt="Madiop - 3/4 con camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Tres Cuartos Outfit</h3>
                        </div>
                    </div>
                </div>

                <!-- RETRATO - 3/4 -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="portrait" data-cursor="hover">
                    <img src="/mnt/kimi/upload/3FA45890-01AD-43E4-B5C6-487088889521.jpg" alt="Madiop - 3/4 retrato" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Beauty</p>
                            <h3 class="text-xl font-serif italic">Three Quarter</h3>
                        </div>
                    </div>
                </div>

                <!-- SIN CAMISETA - 3/4 Der -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="noshirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/169B0909-5A8A-45AD-9053-571ABEB7F7EF.jpg" alt="Madiop - 3/4 derecho sin camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Tres Cuartos Der</h3>
                        </div>
                    </div>
                </div>

                <!-- CON CAMISETA - 3/4 Der -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="shirt" data-cursor="hover">
                    <img src="/mnt/kimi/upload/BCA779EA-E7E3-473E-AADA-0DEA2E319B7C.jpg" alt="Madiop - 3/4 derecho con camiseta" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Digital</p>
                            <h3 class="text-xl font-serif italic">Tres Cuartos Der Outfit</h3>
                        </div>
                    </div>
                </div>

                <!-- RETRATO - Perfil Espalda -->
                <div class="gallery-item aspect-[3/4] cursor-pointer group" data-category="portrait" data-cursor="hover">
                    <img src="/mnt/kimi/upload/8A1AEE2E-1D24-4019-8A2C-927E516ECD93.jpg" alt="Madiop - Perfil espalda" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700">
                    <div class="gallery-overlay absolute inset-0 flex items-end p-6">
                        <div class="transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300">
                            <p class="text-xs uppercase tracking-widest text-yellow-600 mb-1">Beauty</p>
                            <h3 class="text-xl font-serif italic">Back Profile</h3>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-32 px-6 bg-neutral-900/30">
        <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
                <div class="aspect-[4/5] overflow-hidden">
                    <img src="/mnt/kimi/upload/1DC7D131-014D-4492-8EB3-33EC735A3BEA.jpg" alt="Madiop Diop - About" class="w-full h-full object-cover parallax-img">
                </div>
                <div class="absolute -bottom-6 -right-6 w-48 h-48 border border-yellow-600/30 hidden lg:block"></div>
            </div>
            <div class="lg:pl-12">
                <h2 class="text-4xl md:text-5xl font-serif italic mb-8">Sobre Mí</h2>
                <div class="space-y-6 text-white/80 font-light leading-relaxed">
                    <p>
                        Soy Madiop Diop, modelo masculino con enfoque en moda editorial, comercial y pasarela. Mi versatilidad y presencia frente a cámara me permiten adaptarme a diferentes estilos y conceptos creativos.
                    </p>
                    <p>
                        Actualmente estoy en búsqueda de agencia de representación en España y Europa. Basado en <span class="text-yellow-600 font-medium">Bilbao</span>, disponible para trabajos nacionales e internacionales. Hablo español e inglés.
                    </p>
                    <div class="pt-6 grid grid-cols-2 gap-6">
                        <div>
                            <p class="text-xs uppercase tracking-widest text-white/40 mb-1">Agencia</p>
                            <p class="font-serif italic text-lg text-white/60">En búsqueda</p>
                        </div>
                        <div>
                            <p class="text-xs uppercase tracking-widest text-white/40 mb-1">Base</p>
                            <p class="font-serif italic text-lg">Bilbao, ES</p>
                        </div>
                        <div>
                            <p class="text-xs uppercase tracking-widest text-white/40 mb-1">Idiomas</p>
                            <p class="font-serif italic text-lg">ES, EN</p>
                        </div>
                        <div>
                            <p class="text-xs uppercase tracking-widest text-white/40 mb-1">Experiencia</p>
                            <p class="font-serif italic text-lg">Emerging</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-32 px-6 relative overflow-hidden">
        <div class="absolute top-0 right-0 w-1/2 h-full bg-gradient-to-l from-yellow-900/10 to-transparent pointer-events-none"></div>
        
        <div class="max-w-4xl mx-auto text-center relative z-10">
            <h2 class="text-4xl md:text-6xl font-serif italic mb-6">Trabajemos Juntos</h2>
            <p class="text-white/60 mb-12 max-w-xl mx-auto">
                ¿Interesado en colaborar? Rellena el formulario o contacta directamente para bookings y castings.
            </p>

            <form class="space-y-6 text-left" id="contact-form">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="group">
                        <label class="block text-xs uppercase tracking-widest text-white/40 mb-2 group-focus-within:text-yellow-600 transition-colors">Nombre</label>
                        <input type="text" required class="w-full bg-transparent border-b border-white/20 py-3 focus:outline-none focus:border-yellow-600 transition-colors text-white placeholder-white/20" placeholder="Tu nombre">
                    </div>
                    <div class="group">
                        <label class="block text-xs uppercase tracking-widest text-white/40 mb-2 group-focus-within:text-yellow-600 transition-colors">Email</label>
                        <input type="email" required class="w-full bg-transparent border-b border-white/20 py-3 focus:outline-none focus:border-yellow-600 transition-colors text-white placeholder-white/20" placeholder="tu@email.com">
                    </div>
                </div>
                <div class="group">
                    <label class="block text-xs uppercase tracking-widest text-white/40 mb-2 group-focus-within:text-yellow-600 transition-colors">Tipo de Proyecto</label>
                    <select class="w-full bg-transparent border-b border-white/20 py-3 focus:outline-none focus:border-yellow-600 transition-colors text-white/60">
                        <option value="" class="bg-black">Selecciona una opción</option>
                        <option value="editorial" class="bg-black">Editorial</option>
                        <option value="commercial" class="bg-black">Comercial</option>
                        <option value="runway" class="bg-black">Pasarela / Fashion Week</option>
                        <option value="digital" class="bg-black">Digital / E-commerce</option>
                        <option value="other" class="bg-black">Otro</option>
                    </select>
                </div>
                <div class="group">
                    <label class="block text-xs uppercase tracking-widest text-white/40 mb-2 group-focus-within:text-yellow-600 transition-colors">Mensaje</label>
                    <textarea rows="4" required class="w-full bg-transparent border-b border-white/20 py-3 focus:outline-none focus:border-yellow-600 transition-colors text-white placeholder-white/20 resize-none" placeholder="Cuéntame sobre tu proyecto..."></textarea>
                </div>
                <div class="text-center pt-6">
                    <button type="submit" class="magnetic-btn inline-block bg-white text-black px-12 py-4 text-sm tracking-widest uppercase hover:bg-yellow-600 transition-colors duration-300 cursor-pointer" data-cursor="hover">
                        Enviar Mensaje
                    </button>
                </div>
            </form>

            <div class="mt-20 pt-10 border-t border-white/10 flex flex-col md:flex-row justify-between items-center space-y-4 md:space-y-0">
                <div class="text-left">
                    <p class="text-xs uppercase tracking-widest text-white/40 mb-1">Email Directo</p>
                    <a href="mailto:madiop22diop@gmail.com" class="text-xl font-serif italic hover:text-yellow-600 transition-colors">madiop22diop@gmail.com</a>
                </div>
                <div class="flex space-x-6">
                    <a href="#" class="text-xs uppercase tracking-widest hover:text-yellow-600 transition-colors" data-cursor="hover">Instagram</a>
                    <a href="#" class="text-xs uppercase tracking-widest hover:text-yellow-600 transition-colors" data-cursor="hover">TikTok</a>
                    <a href="#" class="text-xs uppercase tracking-widest hover:text-yellow-600 transition-colors" data-cursor="hover">LinkedIn</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-8 px-6 border-t border-white/10 text-center">
        <p class="text-xs text-white/30 tracking-widest uppercase">
            © 2024 Madiop Diop. Todos los derechos reservados.
        </p>
    </footer>

    <script>
        // Register GSAP
        gsap.registerPlugin(ScrollTrigger);

        // Custom Cursor
        const cursorDot = document.querySelector('.cursor-dot');
        const cursorOutline = document.querySelector('.cursor-outline');
        const hoverElements = document.querySelectorAll('[data-cursor="hover"]');

        window.addEventListener('mousemove', (e) => {
            const posX = e.clientX;
            const posY = e.clientY;

            cursorDot.style.left = `${posX}px`;
            cursorDot.style.top = `${posY}px`;
            
            cursorOutline.animate({
                left: `${posX}px`,
                top: `${posY}px`
            }, { duration: 500, fill: "forwards" });
        });

        hoverElements.forEach(el => {
            el.addEventListener('mouseenter', () => cursorOutline.classList.add('hover'));
            el.addEventListener('mouseleave', () => cursorOutline.classList.remove('hover'));
        });

        // Hero Animations
        const heroTimeline = gsap.timeline();
        
        heroTimeline
            .to('.char', {
                y: 0,
                opacity: 1,
                stagger: 0.05,
                duration: 1.2,
                ease: "power4.out"
            })
            .to('#hero-subtitle', {
                opacity: 1,
                y: 0,
                duration: 0.8,
                ease: "power2.out"
            }, "-=0.6")
            .to('#hero-text', {
                opacity: 1,
                y: 0,
                duration: 0.8,
                ease: "power2.out"
            }, "-=0.4")
            .to('#hero-cta', {
                opacity: 1,
                y: 0,
                duration: 0.8,
                ease: "power2.out"
            }, "-=0.4");

        // Hero Parallax
        gsap.to('#hero-image', {
            scrollTrigger: {
                trigger: 'body',
                start: 'top top',
                end: 'bottom top',
                scrub: true
            },
            y: 200,
            scale: 1
        });

        // Stats Counter Animation
        const stats = document.querySelectorAll('.stat-value');
        
        stats.forEach(stat => {
            const target = parseInt(stat.getAttribute('data-target'));
            
            ScrollTrigger.create({
                trigger: stat,
                start: 'top 80%',
                once: true,
                onEnter: () => {
                    gsap.to(stat, {
                        innerHTML: target,
                        duration: 2,
                        snap: { innerHTML: 1 },
                        ease: "power2.out"
                    });
                    gsap.to(stat.parentElement, {
                        opacity: 1,
                        y: 0,
                        duration: 0.8,
                        ease: "power2.out"
                    });
                }
            });
        });

        // Gallery Filter
        const filterBtns = document.querySelectorAll('.filter-btn');
        const galleryItems = document.querySelectorAll('.gallery-item');

        filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                // Update active button
                filterBtns.forEach(b => {
                    b.classList.remove('border-yellow-600');
                    b.classList.add('border-transparent');
                });
                btn.classList.remove('border-transparent');
                btn.classList.add('border-yellow-600');

                const filter = btn.getAttribute('data-filter');

                galleryItems.forEach(item => {
                    if (filter === 'all' || item.getAttribute('data-category') === filter) {
                        gsap.to(item, {
                            opacity: 1,
                            scale: 1,
                            duration: 0.4,
                            display: 'block'
                        });
                    } else {
                        gsap.to(item, {
                            opacity: 0,
                            scale: 0.8,
                            duration: 0.4,
                            display: 'none'
                        });
                    }
                });
            });
        });

        // Gallery Scroll Animation
        galleryItems.forEach((item, index) => {
            gsap.from(item, {
                scrollTrigger: {
                    trigger: item,
                    start: 'top 85%',
                    once: true
                },
                opacity: 0,
                y: 50,
                duration: 0.8,
                delay: index % 3 * 0.1,
                ease: "power2.out"
            });
        });

        // Parallax Images in About
        gsap.utils.toArray('.parallax-img').forEach(img => {
            gsap.to(img, {
                scrollTrigger: {
                    trigger: img.parentElement,
                    start: 'top bottom',
                    end: 'bottom top',
                    scrub: true
                },
                y: -50,
                ease: "none"
            });
        });

        // Magnetic Buttons
        const magneticBtns = document.querySelectorAll('.magnetic-btn');
        
        magneticBtns.forEach(btn => {
            btn.addEventListener('mousemove', (e) => {
                const rect = btn.getBoundingClientRect();
                const x = e.clientX - rect.left - rect.width / 2;
                const y = e.clientY - rect.top - rect.height / 2;
                
                gsap.to(btn, {
                    x: x * 0.3,
                    y: y * 0.3,
                    duration: 0.3,
                    ease: "power2.out"
                });
            });
            
            btn.addEventListener('mouseleave', () => {
                gsap.to(btn, {
                    x: 0,
                    y: 0,
                    duration: 0.3,
                    ease: "power2.out"
                });
            });
        });

        // Mobile Menu Toggle
        function toggleMenu() {
            const menu = document.getElementById('mobile-menu');
            if (menu.classList.contains('translate-x-full')) {
                menu.classList.remove('translate-x-full');
            } else {
                menu.classList.add('translate-x-full');
            }
        }

        // Form Submission
        document.getElementById('contact-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const btn = e.target.querySelector('button');
            const originalText = btn.innerText;
            
            btn.innerText = 'Enviando...';
            btn.disabled = true;
            
            setTimeout(() => {
                btn.innerText = '¡Mensaje Enviado!';
                btn.classList.add('bg-green-600', 'text-white');
                btn.classList.remove('bg-white', 'text-black');
                
                setTimeout(() => {
                    btn.innerText = originalText;
                    btn.disabled = false;
                    btn.classList.remove('bg-green-600', 'text-white');
                    btn.classList.add('bg-white', 'text-black');
                    e.target.reset();
                }, 3000);
            }, 1500);
        });

        // Smooth Scroll for Anchor Links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });
    </script>
</body>
</html>
