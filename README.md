<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gestión de Residuos - Conciencia Ambiental</title>
    
    <!-- =========================================== -->
    <!-- FAVICON: REEMPLAZAR CON URL PERSONALIZADA -->
    <!-- =========================================== -->
    <!-- Cambia "custom_favicon.ico" por la URL de tu icono personalizado -->
    <link rel="icon" href="custom_favicon.ico" type="image/x-icon">
    
    <style>
        /* Variables de color para diseño monocromático mejorado */
        :root {
            --primary-50: #f0f9f0;
            --primary-100: #d4f1d7;
            --primary-200: #a8e3af;
            --primary-300: #7dd587;
            --primary-400: #52c75f;
            --primary-500: #27b937;
            --primary-600: #1f9d2d;
            --primary-700: #178123;
            --primary-800: #0f6519;
            --primary-900: #07490f;
            
            --accent: #ffcc00;
            --accent-light: #ffe680;
            
            --text-dark: #2d3748;
            --text-medium: #4a5568;
            --text-light: #fff;
            
            --bg-light: #f8f9fa;
            --bg-card: #ffffff;
            --shadow-light: rgba(0, 0, 0, 0.08);
            --shadow-medium: rgba(0, 0, 0, 0.12);
            --shadow-dark: rgba(0, 0, 0, 0.18);
            
            --transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            --transition-fast: all 0.2s ease;
        }
        
        /* Modo oscuro opcional */
        .dark-mode {
            --primary-50: #07490f;
            --primary-100: #0f6519;
            --primary-200: #178123;
            --primary-300: #1f9d2d;
            --primary-400: #27b937;
            --primary-500: #52c75f;
            --primary-600: #7dd587;
            --primary-700: #a8e3af;
            --primary-800: #d4f1d7;
            --primary-900: #f0f9f0;
            
            --text-dark: #f8f9fa;
            --text-medium: #e2e8f0;
            --text-light: #2d3748;
            
            --bg-light: #121826;
            --bg-card: #1e293b;
            --shadow-light: rgba(0, 0, 0, 0.25);
            --shadow-medium: rgba(0, 0, 0, 0.35);
            --shadow-dark: rgba(0, 0, 0, 0.45);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.7;
            color: var(--text-dark);
            background-color: var(--bg-light);
            transition: var(--transition);
            overflow-x: hidden;
        }
        
        /* Encabezado con diseño mejorado */
        header {
            background: linear-gradient(135deg, var(--primary-700), var(--primary-900));
            color: var(--text-light);
            padding: 0.8rem 0 0; /* Más padding arriba, menos abajo */
            box-shadow: 0 6px 20px var(--shadow-dark);
            position: sticky;
            top: 0;
            z-index: 1000;
            backdrop-filter: blur(10px);
            background-color: rgba(31, 157, 45, 0.95);
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            position: relative;
            min-height: 80px;
        }
        
        /* =========================================== */
        /* LOGOS: REEMPLAZAR CON URLS DE IMÁGENES */
        /* =========================================== */
        /* Cambia los src de las imágenes por tus URLs personalizadas */
        .logo {
            height: 60px;
            width: 60px;
            object-fit: contain;
            transition: all 0.5s ease;
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            z-index: 2;
            filter: drop-shadow(0 3px 5px rgba(0, 0, 0, 0.2));
            border-radius: 10px;
            background-color: rgba(255, 255, 255, 0.1);
            padding: 5px;
        }
        
        .logo:hover {
            transform: translateY(-50%) scale(1.1);
            filter: drop-shadow(0 5px 8px rgba(0, 0, 0, 0.3));
        }
        
        .logo-left {
            left: 20px;
        }
        
        .logo-right {
            right: 20px;
        }
        
        /* Animación simplificada y más estética para el intercambio de logos */
        .logo.swapping {
            animation: simpleSwap 0.8s ease-out forwards;
            z-index: 3;
        }
        
        @keyframes simpleSwap {
            0% {
                opacity: 1;
                transform: translateY(-50%) scale(1);
            }
            25% {
                opacity: 0.7;
                transform: translateY(-50%) translateX(10px) scale(0.95);
            }
            50% {
                opacity: 0.4;
                transform: translateY(-50%) scale(0.9);
            }
            75% {
                opacity: 0.7;
                transform: translateY(-50%) translateX(-10px) scale(0.95);
            }
            100% {
                opacity: 1;
                transform: translateY(-50%) scale(1);
            }
        }
        
        .header-title {
            text-align: center;
            flex-grow: 1;
            padding: 0 80px;
            z-index: 1;
        }
        
        .header-title h1 {
            font-size: 1.8rem;
            margin-bottom: 0.3rem;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
            background: linear-gradient(to right, #ffffff, var(--accent-light));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            font-weight: 700;
            letter-spacing: 0.3px;
        }
        
        /* CONTENEDOR DEL BOTÓN DE TEMA - AHORA DEBAJO DEL HEADER */
        .theme-container {
            background: linear-gradient(135deg, var(--primary-600), var(--primary-800));
            padding: 10px 0;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
            position: relative;
            z-index: 999;
        }
        
        /* Botón modo oscuro CORREGIDO - AHORA EN SU PROPIA BARRA DEBAJO */
        .theme-toggle {
            background: linear-gradient(135deg, var(--primary-500), var(--primary-700));
            color: var(--text-light);
            border: none;
            border-radius: 50px;
            padding: 10px 20px;
            cursor: pointer;
            font-weight: 600;
            transition: var(--transition);
            box-shadow: 0 3px 8px var(--shadow-medium);
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-size: 0.95rem;
        }
        
        .theme-toggle:hover {
            background: linear-gradient(135deg, var(--primary-600), var(--primary-800));
            transform: translateY(-2px);
            box-shadow: 0 5px 12px var(--shadow-dark);
        }
        
        .theme-toggle:active {
            transform: translateY(0);
        }
        
        /* Contenido principal */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        /* Hero Section */
        .hero {
            text-align: center;
            padding: 3rem 2rem;
            background: linear-gradient(135deg, var(--primary-100), var(--primary-300));
            border-radius: 18px;
            margin-bottom: 3rem;
            box-shadow: 0 12px 28px var(--shadow-medium);
            animation: fadeIn 1s ease-out;
            position: relative;
            overflow: hidden;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at 20% 80%, rgba(255, 255, 255, 0.1) 0%, transparent 50%);
        }
        
        .hero h2 {
            font-size: 2.5rem;
            color: var(--primary-900);
            margin-bottom: 1.2rem;
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
            position: relative;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 800px;
            margin: 0 auto 2.5rem;
            color: var(--text-medium);
            position: relative;
            line-height: 1.8;
        }
        
        .cta-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            position: relative;
        }
        
        .cta-button {
            background: linear-gradient(135deg, var(--primary-500), var(--primary-700));
            color: white;
            border: none;
            padding: 14px 28px;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            box-shadow: 0 6px 15px var(--shadow-medium);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .cta-button:hover {
            background: linear-gradient(135deg, var(--primary-600), var(--primary-800));
            transform: translateY(-4px);
            box-shadow: 0 10px 20px var(--shadow-dark);
        }
        
        /* Secciones */
        .section {
            margin-bottom: 3.5rem;
            padding: 2.5rem;
            background-color: var(--bg-card);
            border-radius: 18px;
            box-shadow: 0 8px 25px var(--shadow-light);
            animation: slideUp 0.8s ease-out;
            border-left: 5px solid var(--primary-500);
            position: relative;
            overflow: hidden;
        }
        
        .section::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--primary-100), transparent);
            border-radius: 0 0 0 80px;
            opacity: 0.3;
        }
        
        .section-title {
            color: var(--primary-700);
            border-bottom: 3px solid var(--primary-300);
            padding-bottom: 12px;
            margin-bottom: 1.8rem;
            display: inline-block;
            font-size: 1.8rem;
            font-weight: 700;
            position: relative;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            bottom: -3px;
            left: 0;
            width: 50px;
            height: 3px;
            background-color: var(--accent);
        }
        
        /* Tarjetas informativas */
        .cards-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 22px;
            margin-top: 1.8rem;
        }
        
        .card {
            background: linear-gradient(145deg, var(--bg-card), var(--primary-50));
            border-radius: 14px;
            padding: 1.8rem;
            box-shadow: 0 6px 16px var(--shadow-light);
            transition: var(--transition);
            cursor: pointer;
            position: relative;
            overflow: hidden;
            border: 1px solid rgba(0, 0, 0, 0.05);
        }
        
        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 30px var(--shadow-medium);
            border-color: var(--primary-300);
        }
        
        .card h3 {
            color: var(--primary-800);
            margin-bottom: 12px;
            font-size: 1.4rem;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .card h3::before {
            content: '✓';
            background-color: var(--primary-500);
            color: white;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
        }
        
        .card p {
            color: var(--text-medium);
            margin-bottom: 18px;
            line-height: 1.6;
        }
        
        .card-details {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            color: var(--primary-700);
            font-size: 0.9rem;
            border-top: 1px dashed var(--primary-200);
            padding-top: 12px;
            margin-top: 12px;
        }
        
        .card:hover .card-details {
            max-height: 180px;
        }
        
        /* Sección especial para las 3R */
        .three-r-section {
            background: linear-gradient(135deg, var(--primary-50), var(--primary-100));
            border-left: 5px solid var(--accent);
        }
        
        .three-r-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin-top: 2.2rem;
        }
        
        .r-card {
            background: var(--bg-card);
            border-radius: 14px;
            padding: 2.2rem 1.8rem;
            text-align: center;
            box-shadow: 0 8px 20px var(--shadow-light);
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }
        
        .r-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 30px var(--shadow-medium);
        }
        
        .r-icon {
            width: 70px;
            height: 70px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary-400), var(--primary-600));
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 2rem;
            color: white;
            box-shadow: 0 6px 15px rgba(39, 185, 55, 0.3);
        }
        
        .r-card h3 {
            color: var(--primary-800);
            margin-bottom: 12px;
            font-size: 1.6rem;
        }
        
        .r-card p {
            color: var(--text-medium);
            line-height: 1.7;
        }
        
        /* Animación de progreso */
        .progress-container {
            margin: 2.2rem 0;
            background: linear-gradient(135deg, var(--primary-100), var(--primary-200));
            border-radius: 14px;
            padding: 2.2rem;
            text-align: center;
            box-shadow: 0 6px 16px var(--shadow-light);
            border: 1px solid rgba(0, 0, 0, 0.05);
        }
        
        .progress-title {
            color: var(--primary-900);
            margin-bottom: 1.3rem;
            font-size: 1.4rem;
        }
        
        .progress-bar {
            height: 30px;
            background-color: rgba(255, 255, 255, 0.7);
            border-radius: 18px;
            overflow: hidden;
            margin-bottom: 1.3rem;
            position: relative;
            box-shadow: inset 0 1px 6px rgba(0, 0, 0, 0.1);
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--primary-400), var(--primary-600), var(--accent));
            width: 0%;
            border-radius: 18px;
            transition: width 2.2s cubic-bezier(0.34, 1.56, 0.64, 1);
            position: relative;
            overflow: hidden;
        }
        
        .progress-text {
            font-weight: 700;
            color: var(--primary-900);
            font-size: 1.2rem;
        }
        
        /* Quiz */
        .quiz-container {
            background: linear-gradient(135deg, var(--primary-50), var(--primary-100));
            border-radius: 14px;
            padding: 2.2rem;
            margin-top: 1.8rem;
            box-shadow: 0 6px 16px var(--shadow-light);
            border: 1px solid rgba(0, 0, 0, 0.05);
        }
        
        .quiz-container h3 {
            color: var(--primary-800);
            margin-bottom: 1.3rem;
            font-size: 1.6rem;
            text-align: center;
        }
        
        .quiz-question {
            font-size: 1.3rem;
            color: var(--primary-900);
            margin-bottom: 1.8rem;
            font-weight: 600;
            text-align: center;
        }
        
        .quiz-options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 12px;
            margin-bottom: 1.8rem;
        }
        
        .quiz-option {
            background-color: var(--bg-card);
            padding: 15px 18px;
            border-radius: 10px;
            cursor: pointer;
            transition: var(--transition-fast);
            border: 2px solid transparent;
            font-weight: 500;
        }
        
        .quiz-option:hover {
            background-color: var(--primary-100);
            transform: translateY(-2px);
            border-color: var(--primary-300);
        }
        
        .quiz-option.correct {
            background-color: var(--primary-300);
            color: white;
            border-color: var(--primary-500);
        }
        
        .quiz-option.incorrect {
            background-color: #ffebee;
            color: #c62828;
            border-color: #ffcdd2;
        }
        
        .quiz-result {
            font-weight: 700;
            font-size: 1.3rem;
            text-align: center;
            margin-top: 1.3rem;
            color: var(--primary-800);
            min-height: 45px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        /* Calculadora */
        .calculator {
            background: linear-gradient(135deg, var(--primary-100), var(--primary-200));
            border-radius: 14px;
            padding: 2.2rem;
            margin-top: 1.8rem;
            box-shadow: 0 6px 16px var(--shadow-light);
        }
        
        .calculator h3 {
            color: var(--primary-800);
            margin-bottom: 1.3rem;
            font-size: 1.6rem;
        }
        
        .calculator-input {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 1.8rem;
            align-items: center;
        }
        
        .calculator-input label {
            font-weight: 600;
            color: var(--primary-900);
            font-size: 1.05rem;
        }
        
        .calculator-input input {
            padding: 12px 18px;
            border: 2px solid var(--primary-300);
            border-radius: 10px;
            background-color: var(--bg-card);
            color: var(--text-dark);
            flex-grow: 1;
            max-width: 220px;
            font-size: 1.05rem;
            transition: var(--transition-fast);
        }
        
        .calculator-input input:focus {
            outline: none;
            border-color: var(--primary-500);
            box-shadow: 0 0 0 3px rgba(39, 185, 55, 0.2);
        }
        
        .calculator-button {
            background: linear-gradient(135deg, var(--primary-500), var(--primary-700));
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 10px;
            cursor: pointer;
            transition: var(--transition);
            font-weight: 600;
            font-size: 1.05rem;
            box-shadow: 0 5px 12px rgba(39, 185, 55, 0.3);
        }
        
        .calculator-button:hover {
            background: linear-gradient(135deg, var(--primary-600), var(--primary-800));
            transform: translateY(-2px);
            box-shadow: 0 8px 16px rgba(39, 185, 55, 0.4);
        }
        
        .calculator-result {
            font-size: 1.2rem;
            color: var(--primary-900);
            text-align: center;
            margin-top: 1.3rem;
            padding: 18px;
            background-color: var(--bg-card);
            border-radius: 10px;
            border-left: 4px solid var(--primary-500);
            font-weight: 500;
            line-height: 1.7;
        }
        
        /* Slider */
        .slider-container {
            margin: 2.5rem 0;
            position: relative;
            overflow: hidden;
            border-radius: 18px;
            box-shadow: 0 12px 28px var(--shadow-medium);
        }
        
        .slider {
            display: flex;
            transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .slide {
            min-width: 100%;
            padding: 2.5rem 2rem;
            text-align: center;
            background: linear-gradient(135deg, var(--primary-100), var(--primary-200));
        }
        
        .slide-img {
            width: 100%;
            max-width: 650px;
            height: 320px;
            object-fit: cover;
            border-radius: 14px;
            margin: 0 auto 1.8rem;
            display: block;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.18);
            transition: transform 0.4s ease;
        }
        
        .slide-img:hover {
            transform: scale(1.01);
        }
        
        .slide h3 {
            color: var(--primary-900);
            margin-bottom: 1.3rem;
            font-size: 1.8rem;
        }
        
        .slide p {
            color: var(--text-medium);
            max-width: 650px;
            margin: 0 auto;
            line-height: 1.7;
        }
        
        .slider-nav {
            display: flex;
            justify-content: center;
            gap: 12px;
            margin-top: 1.8rem;
        }
        
        .slider-dot {
            width: 14px;
            height: 14px;
            border-radius: 50%;
            background-color: var(--primary-300);
            cursor: pointer;
            transition: var(--transition);
        }
        
        .slider-dot.active {
            background-color: var(--primary-700);
            transform: scale(1.2);
        }
        
        /* Testimonios */
        .testimonials {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
            margin-top: 1.8rem;
        }
        
        .testimonial {
            background-color: var(--bg-card);
            padding: 2.2rem;
            border-radius: 14px;
            border-left: 5px solid var(--primary-500);
            font-style: italic;
            box-shadow: 0 8px 20px var(--shadow-light);
            transition: var(--transition);
            position: relative;
        }
        
        .testimonial:hover {
            transform: translateY(-6px);
            box-shadow: 0 15px 30px var(--shadow-medium);
        }
        
        .testimonial::before {
            content: '"';
            position: absolute;
            top: 12px;
            left: 18px;
            font-size: 4rem;
            color: var(--primary-200);
            font-family: serif;
            line-height: 1;
        }
        
        .testimonial-author {
            text-align: right;
            margin-top: 1.8rem;
            color: var(--primary-800);
            font-weight: 700;
            font-style: normal;
        }
        
        /* Pie de página */
        footer {
            background: linear-gradient(135deg, var(--primary-800), var(--primary-900));
            color: var(--text-light);
            text-align: center;
            padding: 2.5rem 2rem;
            margin-top: 3.5rem;
            position: relative;
            overflow: hidden;
        }
        
        footer::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--primary-500), var(--accent), var(--primary-500));
        }
        
        footer p {
            margin-bottom: 0.7rem;
            position: relative;
            z-index: 1;
        }
        
        .copyright {
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 0.8rem;
            color: var(--accent-light);
        }
        
        .authors {
            font-size: 0.95rem;
            opacity: 0.9;
            color: var(--primary-200);
        }
        
        /* Animaciones */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(25px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        @keyframes slideUp {
            from { transform: translateY(35px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        
        /* =========================================== */
        /* RESPONSIVE - AJUSTES PARA EL BOTÓN DEBajo */
        /* =========================================== */
        
        /* Pantallas grandes (por defecto) */
        
        /* Pantallas medianas (769px a 1100px) */
        @media (min-width: 769px) and (max-width: 1100px) {
            .header-container {
                padding: 0 15px;
            }
            
            .header-title h1 {
                font-size: 1.6rem;
            }
            
            .header-title {
                padding: 0 70px;
            }
            
            .logo {
                height: 55px;
                width: 55px;
            }
            
            .hero h2 {
                font-size: 2.2rem;
            }
            
            .theme-toggle {
                padding: 8px 16px;
                font-size: 0.9rem;
            }
        }
        
        /* Pantallas pequeñas (tablets y móviles grandes) */
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
                text-align: center;
                min-height: 100px;
                padding: 12px;
            }
            
            .logo {
                position: static;
                transform: none;
                margin: 8px auto;
                height: 55px;
                width: 55px;
                animation: none !important;
            }
            
            .logo-left, .logo-right {
                position: static;
                left: auto;
                right: auto;
            }
            
            .header-title {
                padding: 0;
                order: -1;
                margin-bottom: 10px;
                width: 100%;
            }
            
            .header-title h1 {
                font-size: 1.5rem;
                padding: 0 10px;
            }
            
            .theme-container {
                padding: 8px 0;
            }
            
            .theme-toggle {
                padding: 8px 16px;
                font-size: 0.9rem;
            }
            
            .hero h2 {
                font-size: 2rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .cta-buttons {
                flex-direction: column;
                align-items: center;
                gap: 15px;
            }
            
            .cta-button {
                width: 100%;
                max-width: 280px;
                justify-content: center;
                padding: 12px 24px;
            }
            
            .cards-container {
                grid-template-columns: 1fr;
            }
            
            .section {
                padding: 1.8rem 1.5rem;
            }
            
            .section-title {
                font-size: 1.6rem;
            }
            
            .testimonials {
                grid-template-columns: 1fr;
            }
            
            .slide-img {
                height: 200px;
            }
            
            .calculator-input {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .calculator-input input {
                max-width: 100%;
            }
            
            .three-r-container {
                grid-template-columns: 1fr;
            }
            
            .quiz-options {
                grid-template-columns: 1fr;
            }
        }
        
        /* Pantallas muy pequeñas (móviles) */
        @media (max-width: 480px) {
            .header-title h1 {
                font-size: 1.3rem;
            }
            
            .hero h2 {
                font-size: 1.7rem;
            }
            
            .cta-button {
                padding: 11px 20px;
                font-size: 1rem;
            }
            
            .section {
                padding: 1.6rem 1.3rem;
            }
            
            .section-title {
                font-size: 1.4rem;
            }
            
            .slide-img {
                height: 180px;
            }
            
            .theme-toggle {
                font-size: 0.85rem;
                padding: 7px 14px;
            }
        }
        
        /* Pantallas extra grandes (más de 1200px) */
        @media (min-width: 1201px) {
            .header-container {
                max-width: 1300px;
            }
            
            .container {
                max-width: 1300px;
            }
        }
    </style>
    
    <!-- Cargar fuente Poppins de Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Cargar iconos de FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <!-- Encabezado -->
    <header>
        <div class="header-container">
            <!-- =========================================== -->
            <!-- LOGO IZQUIERDO: REEMPLAZAR CON URL -->
            <!-- =========================================== -->
            <!-- Cambia "placeholder_logo_left.svg" por la URL de tu logo izquierdo -->
            <img src="placeholder_logo_left.svg" alt="Logo izquierdo" class="logo logo-left" id="logoLeft">
            
            <div class="header-title">
                <h1>Gestión de Residuos y Conciencia Ambiental</h1>
            </div>
            
            <!-- =========================================== -->
            <!-- LOGO DERECHO: REEMPLAZAR CON URL -->
            <!-- =========================================== -->
            <!-- Cambia "placeholder_logo_right.svg" por la URL de tu logo derecho -->
            <img src="placeholder_logo_right.svg" alt="Logo derecho" class="logo logo-right" id="logoRight">
        </div>
    </header>

    <!-- CONTENEDOR DEL BOTÓN DE TEMA OSCURO - AHORA DEBAJO DEL HEADER -->
    <div class="theme-container">
        <button class="theme-toggle" id="themeToggle">
            <i class="fas fa-moon"></i> Cambiar a Modo Oscuro
        </button>
    </div>

    <!-- Contenido principal -->
    <div class="container">
        <!-- Hero Section -->
        <section class="hero">
            <h2>¡Transforma tu escuela, protege el planeta!</h2>
            <p>Iniciativa para generar un cambio y concientización sobre la contaminación, invitando a los alumnos a ser parte del cambio como las nuevas generaciones que nos ayudarán a tener un planeta más limpio.</p>
            <div class="cta-buttons">
                <button class="cta-button" id="joinBtn">
                    <i class="fas fa-users"></i> Sé parte del cambio
                </button>
                <button class="cta-button" id="learnBtn">
                    <i class="fas fa-leaf"></i> Únete al proyecto
                </button>
                <button class="cta-button" id="quizBtn">
                    <i class="fas fa-brain"></i> Pon a prueba tu conocimiento
                </button>
            </div>
        </section>

        <!-- Propósito -->
        <section class="section" id="proposito">
            <h2 class="section-title">Propósito</h2>
            <p>Esta iniciativa busca generar un cambio y concientización sobre la contaminación, motivando a los alumnos a ser parte activa del cambio. Como nuevas generaciones, su participación es crucial para lograr un planeta más limpio y sostenible.</p>
            
            <div class="progress-container">
                <h3 class="progress-title">Impacto potencial del reciclaje en nuestra escuela</h3>
                <div class="progress-bar">
                    <div class="progress-fill" id="progressFill"></div>
                </div>
                <p class="progress-text" id="progressText">0% de residuos reciclados</p>
            </div>
        </section>

        <!-- Análisis de la Situación Actual -->
        <section class="section" id="analisis">
            <h2 class="section-title">Análisis de la Situación Actual</h2>
            <p>Hemos realizado una evaluación exhaustiva de nuestras prácticas actuales en materia de gestión de residuos, identificando fortalezas y áreas de mejora:</p>
            
            <div class="cards-container">
                <div class="card">
                    <h3>Generación de Residuos</h3>
                    <p>La cantidad de residuos producidos diariamente es considerable, con alta proporción de materiales reciclables y orgánicos.</p>
                    <div class="card-details">
                        <p><strong>Dato:</strong> Cada estudiante genera aproximadamente 0.5 kg de residuos al día.</p>
                    </div>
                </div>
                
                <div class="card">
                    <h3>Falta de Separación</h3>
                    <p>La separación de residuos en la fuente es inconsistente, lo que dificulta el reciclaje eficiente y aumenta costos.</p>
                    <div class="card-details">
                        <p><strong>Impacto:</strong> Solo el 30% de los residuos reciclables se separan correctamente.</p>
                    </div>
                </div>
                
                <div class="card">
                    <h3>Infraestructura Limitada</h3>
                    <p>Los recursos disponibles para recolección, almacenamiento y procesamiento son insuficientes y requieren modernización.</p>
                    <div class="card-details">
                        <p><strong>Solución:</strong> Implementar contenedores específicos y programas de recolección diferenciada.</p>
                    </div>
                </div>
                
                <div class="card">
                    <h3>Conciencia Ambiental</h3>
                    <p>Existe necesidad urgente de fortalecer la conciencia ambiental entre estudiantes, personal docente y administrativo.</p>
                    <div class="card-details">
                        <p><strong>Objetivo:</strong> Capacitar al 100% de la comunidad escolar en gestión de residuos para 2026.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Estrategia Integral - CON LAS 3R DESTACADAS -->
        <section class="section three-r-section" id="estrategia">
            <h2 class="section-title">Estrategia Integral de Gestión de Residuos</h2>
            <p>Nuestra propuesta se basa en un enfoque integral que permite implementar la cultura de las <strong>3R (Reciclar, Reutilizar, Reducir)</strong>:</p>
            
            <!-- Sección especial para las 3R -->
            <div class="three-r-container">
                <div class="r-card">
                    <div class="r-icon">
                        <i class="fas fa-recycle"></i>
                    </div>
                    <h3>Reducir</h3>
                    <p>Disminuir la cantidad de residuos que generamos diariamente, evitando el consumo innecesario y eligiendo productos con menos embalaje.</p>
                </div>
                
                <div class="r-card">
                    <div class="r-icon">
                        <i class="fas fa-reuse"></i>
                    </div>
                    <h3>Reutilizar</h3>
                    <p>Dar una segunda vida a los materiales y objetos antes de desecharlos, promoviendo la creatividad y el aprovechamiento máximo de los recursos.</p>
                </div>
                
                <div class="r-card">
                    <div class="r-icon">
                        <i class="fas fa-trash-restore"></i>
                    </div>
                    <h3>Reciclar</h3>
                    <p>Transformar los residuos en nuevos materiales, cerrando el ciclo de vida de los productos y disminuyendo la extracción de recursos naturales.</p>
                </div>
            </div>
            
            <div class="calculator">
                <h3>Calculadora de Impacto Ambiental</h3>
                <p>Descubre cuánto residuo puedes reducir diariamente aplicando las 3R:</p>
                <div class="calculator-input">
                    <label for="wasteAmount">Residuos que generas al día (en kg):</label>
                    <input type="number" id="wasteAmount" min="0" max="10" step="0.1" value="0.5">
                    <button class="calculator-button" id="calculateBtn">Calcular impacto</button>
                </div>
                <div class="calculator-result" id="calculatorResult">
                    Ingresa tus datos y haz clic en calcular
                </div>
            </div>
            
            <div class="quiz-container">
                <h3>Quiz: ¿Cuánto sabes sobre las 3R?</h3>
                <div class="quiz-question" id="quizQuestion">¿Qué significa "Reducir" en la gestión de residuos?</div>
                <div class="quiz-options" id="quizOptions">
                    <!-- Las opciones se generarán con JavaScript -->
                </div>
                <button class="calculator-button" id="nextQuestionBtn">Siguiente pregunta</button>
                <div class="quiz-result" id="quizResult"></div>
            </div>
        </section>

        <!-- Slider de impacto -->
        <section class="section" id="sliderSection">
            <h2 class="section-title">Transformación Visual: Antes y Después</h2>
            <p>Imagina cómo podría cambiar nuestra escuela con una gestión adecuada de residuos:</p>
            
            <div class="slider-container">
                <div class="slider" id="imageSlider">
                    <!-- Las diapositivas se generarán con JavaScript -->
                </div>
                <div class="slider-nav" id="sliderNav">
                    <!-- Los puntos de navegación se generarán con JavaScript -->
                </div>
            </div>
        </section>

        <!-- Testimonios -->
        <section class="section" id="testimonios">
            <h2 class="section-title">Voces del Cambio</h2>
            <p>Lo que dicen otros estudiantes sobre la importancia de la gestión de residuos:</p>
            
            <div class="testimonials">
                <div class="testimonial">
                    "Antes no me importaba dónde tiraba la basura, pero ahora sé que cada acción cuenta. Separar los residuos es fácil cuando entiendes el impacto que tiene."
                    <div class="testimonial-author">- María G., 14 años</div>
                </div>
                
                <div class="testimonial">
                    "En nuestro proyecto de reciclaje hemos logrado reducir un 40% los residuos que van al basurero general. ¡Imaginen lo que podríamos lograr toda la escuela junta!"
                    <div class="testimonial-author">- Carlos R., 13 años</div>
                </div>
                
                <div class="testimonial">
                    "Me encanta la idea de que nuestra escuela sea un modelo de sostenibilidad. Podemos inspirar a otras comunidades a hacer lo mismo."
                    <div class="testimonial-author">- Ana S., 15 años</div>
                </div>
            </div>
        </section>

        <!-- Conclusión -->
        <section class="section" id="conclusion">
            <h2 class="section-title">Conclusión</h2>
            <p>Estamos convencidos de que esta propuesta integral representa una oportunidad única para transformar nuestra institución en un modelo de gestión de residuos y sostenibilidad ambiental.</p>
            <p>Con tu participación, podemos:</p>
            <ul style="padding-left: 22px; margin-top: 14px; margin-bottom: 22px;">
                <li style="margin-bottom: 9px; padding-left: 9px; position: relative;">
                    <i class="fas fa-check-circle" style="color: var(--primary-500); position: absolute; left: -18px; top: 4px;"></i>
                    Reducir significativamente los residuos generados
                </li>
                <li style="margin-bottom: 9px; padding-left: 9px; position: relative;">
                    <i class="fas fa-check-circle" style="color: var(--primary-500); position: absolute; left: -18px; top: 4px;"></i>
                    Implementar un sistema eficiente de separación y reciclaje
                </li>
                <li style="margin-bottom: 9px; padding-left: 9px; position: relative;">
                    <i class="fas fa-check-circle" style="color: var(--primary-500); position: absolute; left: -18px; top: 4px;"></i>
                    Crear conciencia ambiental en toda la comunidad escolar
                </li>
                <li style="margin-bottom: 9px; padding-left: 9px; position: relative;">
                    <i class="fas fa-check-circle" style="color: var(--primary-500); position: absolute; left: -18px; top: 4px;"></i>
                    Convertirnos en un ejemplo para otras escuelas
                </li>
            </ul>
            
            <div class="cta-buttons" style="margin-top: 1.8rem;">
                <button class="cta-button" id="finalActionBtn">
                    <i class="fas fa-handshake"></i> ¡Quiero ser parte del cambio!
                </button>
            </div>
        </section>
    </div>

    <!-- Pie de página -->
    <footer>
        <p class="copyright">EMSaD X-Pichil©</p>
        <p class="authors">Creado por: Alumnos Quinto A</p>
    </footer>

    <script>
        // Variables globales
        let currentTheme = 'light';
        let currentQuestion = 0;
        let quizScore = 0;
        let currentSlide = 0;
        let logoSwapInterval;
        let isSwapping = false;
        
        // Preguntas del quiz
        const quizQuestions = [
            {
                question: "¿Qué significa 'Reducir' en la gestión de residuos?",
                options: [
                    "Disminuir la cantidad de residuos que generamos",
                    "Reutilizar los materiales varias veces",
                    "Separar los residuos para reciclaje",
                    "Convertir residuos en compost"
                ],
                correct: 0
            },
            {
                question: "¿Cuál de estos materiales es más difícil de reciclar?",
                options: [
                    "Papel y cartón",
                    "Vidrio transparente",
                    "Plásticos mezclados",
                    "Latas de aluminio"
                ],
                correct: 2
            },
            {
                question: "¿Qué es la reutilización?",
                options: [
                    "Procesar materiales para hacer nuevos productos",
                    "Dar un nuevo uso a un objeto sin procesarlo",
                    "Reducir el consumo de recursos",
                    "Separar los residuos correctamente"
                ],
                correct: 1
            },
            {
                question: "¿Cuál es el beneficio principal del reciclaje?",
                options: [
                    "Ahorrar energía y recursos naturales",
                    "Crear más espacios para basura",
                    "Hacer que los productos sean más baratos",
                    "Reducir el consumo de agua"
                ],
                correct: 0
            }
        ];
        
        // Datos para el slider
        const sliderData = [
            {
                title: "Patio escolar antes",
                description: "Residuos mezclados, contenedores insuficientes y falta de conciencia sobre separación."
            },
            {
                title: "Patio escolar después",
                description: "Contenedores específicos para cada tipo de residuo, áreas limpias y estudiantes comprometidos."
            },
            {
                title: "Aulas antes",
                description: "Papeleras sin separación, materiales reciclables mezclados con basura general."
            },
            {
                title: "Aulas después",
                description: "Sistema de separación en origen, reducción del 60% en residuos generales."
            },
            {
                title: "Impacto comunitario",
                description: "La escuela como modelo para la comunidad, promoviendo prácticas sostenibles en los hogares."
            }
        ];
        
        // Inicialización cuando el DOM esté cargado
        document.addEventListener('DOMContentLoaded', function() {
            // Configurar el botón de tema oscuro/claro
            const themeToggle = document.getElementById('themeToggle');
            themeToggle.addEventListener('click', toggleTheme);
            
            // Iniciar la animación de intercambio de logos
            startLogoSwap();
            
            // Configurar botones de llamada a la acción
            document.getElementById('joinBtn').addEventListener('click', function() {
                alert('¡Gracias por unirte al cambio! Juntos podemos hacer una diferencia real en nuestro planeta.');
                scrollToSection('proposito');
            });
            
            document.getElementById('learnBtn').addEventListener('click', function() {
                alert('Te hemos agregado a la lista de participantes del proyecto. Pronto recibirás más información.');
                scrollToSection('estrategia');
            });
            
            document.getElementById('quizBtn').addEventListener('click', function() {
                scrollToSection('estrategia');
                // Iniciar el quiz automáticamente
                setTimeout(() => {
                    document.getElementById('nextQuestionBtn').click();
                }, 500);
            });
            
            document.getElementById('finalActionBtn').addEventListener('click', function() {
                alert('¡Excelente decisión! Has tomado el primer paso para ser un agente de cambio ambiental. Nos pondremos en contacto contigo pronto.');
            });
            
            // Configurar la calculadora
            document.getElementById('calculateBtn').addEventListener('click', calculateImpact);
            
            // Configurar el quiz
            document.getElementById('nextQuestionBtn').addEventListener('click', nextQuestion);
            
            // Inicializar el slider
            initSlider();
            
            // Iniciar la animación de progreso
            animateProgress();
            
            // Mostrar la primera pregunta del quiz
            displayQuestion();
        });
        
        // Función para alternar entre modo claro y oscuro
        function toggleTheme() {
            const body = document.body;
            const themeToggle = document.getElementById('themeToggle');
            const icon = themeToggle.querySelector('i');
            
            if (currentTheme === 'light') {
                body.classList.add('dark-mode');
                icon.className = 'fas fa-sun';
                themeToggle.innerHTML = '<i class="fas fa-sun"></i> Cambiar a Modo Claro';
                currentTheme = 'dark';
            } else {
                body.classList.remove('dark-mode');
                icon.className = 'fas fa-moon';
                themeToggle.innerHTML = '<i class="fas fa-moon"></i> Cambiar a Modo Oscuro';
                currentTheme = 'light';
            }
        }
        
        // Función para iniciar el intercambio de logos (cada 35 segundos)
        function startLogoSwap() {
            // Intercambiar logos cada 35 segundos en un bucle infinito
            logoSwapInterval = setInterval(() => {
                swapLogos();
            }, 35000); // 35 segundos
            
            // Intercambiar inmediatamente al cargar la página
            setTimeout(() => {
                swapLogos();
            }, 1500);
        }
        
        // Función para intercambiar los logos de posición (animación simplificada)
        function swapLogos() {
            if (isSwapping) return; // Evitar múltiples intercambios simultáneos
            
            isSwapping = true;
            const logoLeft = document.getElementById('logoLeft');
            const logoRight = document.getElementById('logoRight');
            
            // Agregar clase de animación a ambos logos
            logoLeft.classList.add('swapping');
            logoRight.classList.add('swapping');
            
            // Después de la animación (0.8 segundos), intercambiar las posiciones
            setTimeout(() => {
                // Intercambiar las clases de posición
                if (logoLeft.classList.contains('logo-left')) {
                    logoLeft.classList.remove('logo-left');
                    logoLeft.classList.add('logo-right');
                    logoLeft.style.left = '';
                    logoLeft.style.right = '20px';
                    
                    logoRight.classList.remove('logo-right');
                    logoRight.classList.add('logo-left');
                    logoRight.style.right = '';
                    logoRight.style.left = '20px';
                } else {
                    logoLeft.classList.remove('logo-right');
                    logoLeft.classList.add('logo-left');
                    logoLeft.style.right = '';
                    logoLeft.style.left = '20px';
                    
                    logoRight.classList.remove('logo-left');
                    logoRight.classList.add('logo-right');
                    logoRight.style.left = '';
                    logoRight.style.right = '20px';
                }
                
                // Remover la clase de animación
                setTimeout(() => {
                    logoLeft.classList.remove('swapping');
                    logoRight.classList.remove('swapping');
                    isSwapping = false;
                }, 200);
            }, 800); // Duración de la animación
        }
        
        // Función para desplazarse a una sección específica
        function scrollToSection(sectionId) {
            const section = document.getElementById(sectionId);
            if (section) {
                section.scrollIntoView({ behavior: 'smooth' });
            }
        }
        
        // Función para animar la barra de progreso
        function animateProgress() {
            const progressFill = document.getElementById('progressFill');
            const progressText = document.getElementById('progressText');
            
            let progress = 0;
            const targetProgress = 78; // 78% de residuos reciclables potenciales
            
            const interval = setInterval(() => {
                progress++;
                progressFill.style.width = progress + '%';
                progressText.textContent = progress + '% de residuos podrían ser reciclados';
                
                if (progress >= targetProgress) {
                    clearInterval(interval);
                    progressText.textContent = '¡Podríamos reciclar el 78% de nuestros residuos!';
                }
            }, 25);
        }
        
        // Función para calcular el impacto ambiental
        function calculateImpact() {
            const wasteAmount = parseFloat(document.getElementById('wasteAmount').value);
            
            if (isNaN(wasteAmount) || wasteAmount <= 0) {
                document.getElementById('calculatorResult').textContent = 'Por favor, ingresa una cantidad válida.';
                return;
            }
            
            // Cálculos aproximados
            const weeklyReduction = wasteAmount * 0.6 * 5; // 60% reducción, 5 días a la semana
            const monthlyReduction = weeklyReduction * 4;
            const yearlyReduction = monthlyReduction * 10; // 10 meses escolares
            
            const treesSaved = yearlyReduction * 0.02; // Aproximadamente 0.02 árboles por kg de papel reciclado
            const co2Reduced = yearlyReduction * 1.5; // kg de CO2 evitados
            
            const result = `Si reduces un 60% tus residuos diarios aplicando las 3R:
            <br><br>
            <strong>📊 Ahorro semanal:</strong> ${weeklyReduction.toFixed(1)} kg<br>
            <strong>📅 Ahorro mensual:</strong> ${monthlyReduction.toFixed(1)} kg<br>
            <strong>🎓 Ahorro anual escolar:</strong> ${yearlyReduction.toFixed(1)} kg<br>
            <strong>🌳 Árboles salvados:</strong> ${treesSaved.toFixed(1)} árboles<br>
            <strong>🌍 CO₂ reducido:</strong> ${co2Reduced.toFixed(1)} kg`;
            
            document.getElementById('calculatorResult').innerHTML = result;
        }
        
        // Función para mostrar la pregunta actual del quiz
        function displayQuestion() {
            const questionData = quizQuestions[currentQuestion];
            const quizQuestion = document.getElementById('quizQuestion');
            const quizOptions = document.getElementById('quizOptions');
            
            quizQuestion.textContent = `Pregunta ${currentQuestion + 1}: ${questionData.question}`;
            quizOptions.innerHTML = '';
            
            questionData.options.forEach((option, index) => {
                const optionElement = document.createElement('div');
                optionElement.className = 'quiz-option';
                optionElement.textContent = option;
                optionElement.dataset.index = index;
                
                optionElement.addEventListener('click', function() {
                    checkAnswer(index);
                });
                
                quizOptions.appendChild(optionElement);
            });
            
            document.getElementById('quizResult').textContent = '';
            document.getElementById('nextQuestionBtn').textContent = 'Siguiente pregunta';
        }
        
        // Función para verificar la respuesta del quiz
        function checkAnswer(selectedIndex) {
            const questionData = quizQuestions[currentQuestion];
            const options = document.querySelectorAll('.quiz-option');
            
            // Remover clases previas
            options.forEach(option => {
                option.classList.remove('correct', 'incorrect');
            });
            
            // Marcar la respuesta correcta
            options[questionData.correct].classList.add('correct');
            
            // Marcar la respuesta seleccionada si es incorrecta
            if (selectedIndex !== questionData.correct) {
                options[selectedIndex].classList.add('incorrect');
            } else {
                quizScore++;
            }
            
            // Mostrar el resultado
            const isCorrect = selectedIndex === questionData.correct;
            document.getElementById('quizResult').textContent = isCorrect 
                ? '¡Correcto! Bien hecho.' 
                : `Incorrecto. La respuesta correcta es: ${questionData.options[questionData.correct]}`;
            
            // Deshabilitar opciones después de seleccionar
            options.forEach(option => {
                option.style.pointerEvents = 'none';
            });
        }
        
        // Función para pasar a la siguiente pregunta del quiz
        function nextQuestion() {
            currentQuestion++;
            
            if (currentQuestion < quizQuestions.length) {
                displayQuestion();
            } else {
                // Fin del quiz
                const quizResult = document.getElementById('quizResult');
                const percentage = Math.round((quizScore / quizQuestions.length) * 100);
                
                let message = `¡Quiz completado! Obtuviste ${quizScore} de ${quizQuestions.length} correctas (${percentage}%). `;
                
                if (percentage >= 90) {
                    message += '¡Excelente! Eres un experto en las 3R. 🌟';
                } else if (percentage >= 70) {
                    message += '¡Muy bien! Tienes buen conocimiento sobre las 3R. 👍';
                } else if (percentage >= 50) {
                    message += 'Buen intento. Sigue aprendiendo sobre las 3R. 📚';
                } else {
                    message += 'Es un buen momento para aprender más sobre las 3R. 💡';
                }
                
                quizResult.innerHTML = message;
                
                document.getElementById('quizQuestion').textContent = 'Quiz completado';
                document.getElementById('quizOptions').innerHTML = '';
                document.getElementById('nextQuestionBtn').textContent = 'Reiniciar quiz';
                
                // Reiniciar el quiz al hacer clic de nuevo
                document.getElementById('nextQuestionBtn').addEventListener('click', function resetQuiz() {
                    currentQuestion = 0;
                    quizScore = 0;
                    displayQuestion();
                    document.getElementById('nextQuestionBtn').removeEventListener('click', resetQuiz);
                }, { once: true });
            }
        }
        
        // Función para inicializar el slider
        function initSlider() {
            const slider = document.getElementById('imageSlider');
            const sliderNav = document.getElementById('sliderNav');
            
            // Crear slides
            sliderData.forEach((slideData, index) => {
                const slide = document.createElement('div');
                slide.className = 'slide';
                
                // ===========================================
                // IMÁGENES DEL SLIDER: REEMPLAZAR CON URLS
                // ===========================================
                // Para cada slide, cambia el div por una etiqueta img con tu URL
                // Ejemplo: <img src="URL_DE_TU_IMAGEN.jpg" alt="${slideData.title}" class="slide-img">
                
                slide.innerHTML = `
                    <h3>${slideData.title}</h3>
                    <div class="slide-img" style="display: flex; align-items: center; justify-content: center; color: white; font-weight: bold; font-size: 1.4rem; background: linear-gradient(135deg, var(--primary-400), var(--primary-600));">
                        <div style="text-align: center; padding: 15px;">
                            <i class="fas fa-image" style="font-size: 3.5rem; margin-bottom: 15px; opacity: 0.7;"></i>
                            <div>${slideData.title}</div>
                            <div style="font-size: 0.95rem; margin-top: 8px; opacity: 0.8;">(Reemplazar con imagen real)</div>
                        </div>
                    </div>
                    <p>${slideData.description}</p>
                `;
                slider.appendChild(slide);
                
                // Crear punto de navegación
                const dot = document.createElement('div');
                dot.className = 'slider-dot';
                if (index === 0) dot.classList.add('active');
                dot.dataset.index = index;
                
                dot.addEventListener('click', function() {
                    goToSlide(index);
                });
                
                sliderNav.appendChild(dot);
            });
            
            // Autoavance del slider
            setInterval(() => {
                currentSlide = (currentSlide + 1) % sliderData.length;
                goToSlide(currentSlide);
            }, 5000);
        }
        
        // Función para mover el slider a una diapositiva específica
        function goToSlide(slideIndex) {
            const slider = document.getElementById('imageSlider');
            const dots = document.querySelectorAll('.slider-dot');
            
            currentSlide = slideIndex;
            slider.style.transform = `translateX(-${slideIndex * 100}%)`;
            
            // Actualizar puntos de navegación
            dots.forEach((dot, index) => {
                if (index === slideIndex) {
                    dot.classList.add('active');
                } else {
                    dot.classList.remove('active');
                }
            });
        }
    </script>
</body>
</html>
