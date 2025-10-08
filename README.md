[T3.html](https://github.com/user-attachments/files/22758027/T3.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>T3 Robotic Chef - Vivid Scene Demonstration</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Three.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <!-- GSAP 动画库 -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.11.4/gsap.min.js"></script>
    <!-- ScrollReveal -->
    <script src="https://unpkg.com/scrollreveal@4.0.9/dist/scrollreveal.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&display=swap');
        
        :root {
            --primary-color: #1E88E5;
            --secondary-color: #FF9800;
            --accent-color: #4CAF50;
            --dark-color: #1A237E;
            --light-color: #E3F2FD;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
            overflow-x: hidden;
        }
        
        .hero-section {
            height: 100vh;
            background: linear-gradient(135deg, #1A237E 0%, #0D47A1 100%);
            position: relative;
            overflow: hidden;
        }
        
        .hero-content {
            position: relative;
            z-index: 10;
        }
        
        #hero-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }
        
        .floating {
            animation: float 6s ease-in-out infinite;
        }
        
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
            100% { transform: translateY(0px); }
        }
        
        .section-title {
            position: relative;
            display: inline-block;
            margin-bottom: 2rem;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 60px;
            height: 4px;
            background: var(--secondary-color);
            border-radius: 2px;
        }
        
        .feature-card {
            transition: all 0.3s ease;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }
        
        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.15);
        }
        
        .robot-animation {
            position: relative;
            height: 400px;
            overflow: hidden;
            border-radius: 12px;
        }
        
        .robot-animation img {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            opacity: 0;
            transition: opacity 1s ease;
        }
        
        .robot-animation img.active {
            opacity: 1;
        }
        
        .application-card {
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: all 0.3s ease;
        }
        
        .application-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
        
        .progress-bar {
            height: 8px;
            border-radius: 4px;
            background: #e0e0e0;
            overflow: hidden;
        }
        
        .progress-bar-fill {
            height: 100%;
            border-radius: 4px;
            background: linear-gradient(90deg, var(--primary-color), var(--accent-color));
            transition: width 1.5s ease;
        }
        
        .timeline {
            position: relative;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .timeline::after {
            content: '';
            position: absolute;
            width: 6px;
            background-color: var(--primary-color);
            top: 0;
            bottom: 0;
            left: 50%;
            margin-left: -3px;
            border-radius: 3px;
        }
        
        .timeline-item {
            padding: 10px 40px;
            position: relative;
            width: 50%;
            box-sizing: border-box;
        }
        
        .timeline-item::after {
            content: '';
            position: absolute;
            width: 20px;
            height: 20px;
            background-color: white;
            border: 4px solid var(--secondary-color);
            top: 15px;
            border-radius: 50%;
            z-index: 1;
        }
        
        .timeline-left {
            left: 0;
        }
        
        .timeline-right {
            left: 50%;
        }
        
        .timeline-left::after {
            right: -13px;
        }
        
        .timeline-right::after {
            left: -13px;
        }
        
        .timeline-content {
            padding: 20px 30px;
            background-color: white;
            position: relative;
            border-radius: 6px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }
        
        @media screen and (max-width: 768px) {
            .timeline::after {
                left: 31px;
            }
            
            .timeline-item {
                width: 100%;
                padding-left: 70px;
                padding-right: 25px;
            }
            
            .timeline-item::after {
                left: 18px;
            }
            
            .timeline-right {
                left: 0;
            }
        }
        
        .ai-chat-container {
            max-width: 600px;
            margin: 0 auto;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }
        
        .chat-messages {
            height: 300px;
            overflow-y: auto;
            padding: 20px;
            background-color: #f9f9f9;
        }
        
        .message {
            margin-bottom: 15px;
            padding: 10px 15px;
            border-radius: 18px;
            max-width: 80%;
            line-height: 1.4;
        }
        
        .user-message {
            background-color: var(--primary-color);
            color: white;
            margin-left: auto;
            border-bottom-right-radius: 4px;
        }
        
        .bot-message {
            background-color: #e9e9e9;
            color: #333;
            margin-right: auto;
            border-bottom-left-radius: 4px;
        }
        
        .chat-input {
            display: flex;
            padding: 10px;
            background-color: white;
            border-top: 1px solid #eee;
        }
        
        .chat-input input {
            flex: 1;
            padding: 10px 15px;
            border: 1px solid #ddd;
            border-radius: 20px;
            outline: none;
        }
        
        .chat-input button {
            margin-left: 10px;
            padding: 10px 15px;
            background-color: var(--primary-color);
            color: white;
            border: none;
            border-radius: 20px;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }
        
        .chat-input button:hover {
            background-color: var(--dark-color);
        }
        
        .recipe-selector {
            display: flex;
            overflow-x: auto;
            padding: 20px 0;
            margin-bottom: 30px;
        }
        
        .recipe-item {
            min-width: 200px;
            margin-right: 15px;
            padding: 15px;
            border-radius: 8px;
            background-color: white;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .recipe-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
        
        .recipe-item.active {
            border: 2px solid var(--primary-color);
        }
        
        .scene-container {
            position: relative;
            height: 500px;
            overflow: hidden;
            border-radius: 12px;
            background-color: #f0f0f0;
        }
        
        #scene-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
        
        .control-panel {
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 10px;
            z-index: 10;
        }
        
        .control-btn {
            padding: 10px 20px;
            background-color: rgba(255, 255, 255, 0.9);
            border: none;
            border-radius: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }
        
        .control-btn:hover {
            background-color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
        }
        
        .control-btn.active {
            background-color: var(--primary-color);
            color: white;
        }
        
        .stats-container {
            display: flex;
            justify-content: space-around;
            margin-top: 30px;
            flex-wrap: wrap;
        }
        
        .stat-item {
            text-align: center;
            padding: 20px;
            flex: 1;
            min-width: 200px;
        }
        
        .stat-number {
            font-size: 2.5rem;
            font-weight: bold;
            color: var(--primary-color);
            margin-bottom: 10px;
        }
        
        .stat-label {
            font-size: 1rem;
            color: #666;
        }
        
        .testimonial-card {
            padding: 30px;
            border-radius: 12px;
            background-color: white;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
            margin-bottom: 30px;
            position: relative;
        }
        
        .testimonial-card::before {
            content: '\f10d';
            font-family: 'Font Awesome 6 Free';
            font-weight: 900;
            position: absolute;
            top: 20px;
            left: 20px;
            font-size: 2rem;
            color: var(--light-color);
            z-index: 1;
        }
        
        .testimonial-content {
            position: relative;
            z-index: 2;
            padding-left: 20px;
        }
        
        .testimonial-author {
            display: flex;
            align-items: center;
            margin-top: 20px;
        }
        
        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            overflow: hidden;
            margin-right: 15px;
        }
        
        .author-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .author-info h4 {
            font-weight: 600;
            margin-bottom: 5px;
        }
        
        .author-info p {
            font-size: 0.875rem;
            color: #666;
        }
        
        .cta-section {
            background: linear-gradient(135deg, #1A237E 0%, #0D47A1 100%);
            padding: 100px 0;
            color: white;
            text-align: center;
        }
        
        .cta-button {
            display: inline-block;
            padding: 15px 30px;
            background-color: var(--secondary-color);
            color: white;
            border-radius: 30px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s ease;
            margin-top: 30px;
            box-shadow: 0 10px 20px rgba(255, 152, 0, 0.3);
        }
        
        .cta-button:hover {
            background-color: #F57C00;
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(255, 152, 0, 0.4);
        }
        
        .footer {
            background-color: #1A237E;
            color: white;
            padding: 50px 0 20px;
        }
        
        .footer-title {
            font-size: 1.25rem;
            font-weight: 600;
            margin-bottom: 20px;
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 40px;
            height: 3px;
            background-color: var(--secondary-color);
            border-radius: 1.5px;
        }
        
        .footer-links {
            list-style: none;
            padding: 0;
        }
        
        .footer-links li {
            margin-bottom: 10px;
        }
        
        .footer-links a {
            color: #BDBDBD;
            text-decoration: none;
            transition: color 0.3s ease;
        }
        
        .footer-links a:hover {
            color: white;
        }
        
        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }
        
        .social-icon {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: rgba(255, 255, 255, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            transition: all 0.3s ease;
        }
        
        .social-icon:hover {
            background-color: var(--secondary-color);
            transform: translateY(-3px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 30px;
            margin-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.875rem;
            color: #BDBDBD;
        }
        
        /* 响应式调整 */
        @media (max-width: 768px) {
            .hero-content h1 {
                font-size: 2.5rem;
            }
            
            .section-title {
                font-size: 1.75rem;
            }
            
            .stats-container {
                flex-direction: column;
            }
            
            .stat-item {
                margin-bottom: 20px;
            }
        }
        
        @media (max-width: 640px) {
            .hero-content h1 {
                font-size: 2rem;
            }
            
            .section-title {
                font-size: 1.5rem;
            }
            
            .control-panel {
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .control-btn {
                margin-bottom: 10px;
            }
        }
    </style>
</head>
<body>
    <!-- 导航栏 -->
    <nav class="bg-white shadow-md fixed w-full z-50">
        <div class="container mx-auto px-4 py-3">
            <div class="flex justify-between items-center">
                <div class="flex items-center">
                    <i class="fas fa-robot text-3xl text-blue-600 mr-2"></i>
                    <span class="text-xl font-bold text-gray-800">T3 Robotic Chef</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#about" class="text-gray-600 hover:text-blue-600 transition-colors">About</a>
                    <a href="#features" class="text-gray-600 hover:text-blue-600 transition-colors">Features</a>
                    <a href="#applications" class="text-gray-600 hover:text-blue-600 transition-colors">Applications</a>
                    <a href="#progress" class="text-gray-600 hover:text-blue-600 transition-colors">Progress</a>
                    <a href="#experience" class="text-gray-600 hover:text-blue-600 transition-colors">Experience</a>
                </div>
                <div class="md:hidden">
                    <button id="mobile-menu-button" class="text-gray-600 hover:text-blue-600 focus:outline-none">
                        <i class="fas fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
            <!-- 移动端菜单 -->
            <div id="mobile-menu" class="md:hidden hidden mt-4 pb-4">
                <a href="#about" class="block py-2 text-gray-600 hover:text-blue-600 transition-colors">About</a>
                <a href="#features" class="block py-2 text-gray-600 hover:text-blue-600 transition-colors">Features</a>
                <a href="#applications" class="block py-2 text-gray-600 hover:text-blue-600 transition-colors">Applications</a>
                <a href="#progress" class="block py-2 text-gray-600 hover:text-blue-600 transition-colors">Progress</a>
                <a href="#experience" class="block py-2 text-gray-600 hover:text-blue-600 transition-colors">Experience</a>
            </div>
        </div>
    </nav>

    <!-- 英雄区 -->
    <section class="hero-section flex items-center justify-center">
        <canvas id="hero-canvas"></canvas>
        <div class="hero-content container mx-auto px-4 text-center text-white">
            <h1 class="text-5xl md:text-6xl font-bold mb-6">Arm Cooking Robot</h1>
            <p class="text-xl md:text-2xl mb-10 max-w-3xl mx-auto">Bringing you a "cloud experience" of black technology, making robotic arms no longer cold</p>
            <div class="flex flex-col md:flex-row justify-center gap-4">
                <a href="#about" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-full transition-all transform hover:scale-105">Learn About</a>
                <a href="#experience" class="bg-white hover:bg-gray-100 text-blue-600 font-bold py-3 px-8 rounded-full transition-all transform hover:scale-105">Interactive Experience</a>
            </div>
        </div>
    </section>

    <!-- 关于项目 -->
    <section id="about" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="section-title text-3xl font-bold text-gray-800">About the Arm Cooking Robot Project</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
                <div>
                    <p class="text-gray-600 mb-6">Have you ever seen a kitchen helper "with flexible arms"? Today, we'd like to introduce you to something more than just an ordinary cooking machine - it's the <strong>Arm Cooking Robot Project</strong> that can "toss, stir, and precisely add ingredients" just like a master chef!</p>
                    <p class="text-gray-600 mb-6">It's like equipping your kitchen with "a star chef's arm with 20 years of experience". Whether it's tossing ingredients for wok hei (breath of the wok) or gently stirring, its movements are more stable than a human's, and the taste is more consistent than a human's, completely shattering your perception of "machine cooking"!</p>
                    <div class="bg-blue-50 p-6 rounded-lg border-l-4 border-blue-500">
                        <h3 class="text-xl font-semibold text-gray-800 mb-2">Why add "arms" to a cooking machine?</h3>
                        <p class="text-gray-600">Ordinary cooking machines either use "drum stirring" or "fixed spatula stirring". The resulting dishes are either "burnt on the outside and raw on the inside" or "lack sauce coating and taste bland". Our Arm Cooking Robot solves this "pain point" - its core is not to "replace humans", but to "replicate the arm techniques of master chefs".</p>
                    </div>
                </div>
                <div class="robot-animation">
                    <img src="https://p9-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/299dd82704894dd290ef44d12b44a242~tplv-a9rns2rl98-image.image?rcl=20251004014225855C9AF39C67FF7895C3&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1762105379&x-signature=GlgG0uOgi8mEN8RRca9OzU%2FssyI%3D" alt="Cooking robot tossing ingredients" class="active">
                    <img src="https://p3-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/3b62d369d91d456aa01984775d7e09d3~tplv-a9rns2rl98-image.image?rcl=20251004014225855C9AF39C67FF7895C3&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1762105371&x-signature=qgJZ%2FUaNSeKmWtHCNFk%2BAiD5suI%3D" alt="Cooking robot close-up">
                    <img src="https://p3-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/9ebc52784d4a44f5803db83d788a5f44~tplv-a9rns2rl98-image.image?rcl=20251004014225855C9AF39C67FF7895C3&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1762105371&x-signature=mHR9RZEPl%2BcbdeGVV1wQN2r3UN8%3D" alt="Cooking robot adding ingredients">
                </div>
            </div>
        </div>
    </section>

    <!-- 核心功能 -->
    <section id="features" class="py-20 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="section-title text-3xl font-bold text-gray-800">Core Features</h2>
            <p class="text-gray-600 mb-12 max-w-3xl">How flexible is this "kitchen arm"? Let's "cloud watch" it cook a dish of <strong>Stir-Fried Beef with Scallions</strong> to understand:</p>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="feature-card bg-white">
                    <img src="https://p3-doubao-search-sign.byteimg.com/labis/fa6d2aa7c3e7e67759e878abbf6752e4~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1764697358&x-signature=3nj8vmEFsfsF0Y8aeUnnKCUPuZQ%3D" alt="Precise food preparation" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-gray-800 mb-3">Precise Food Preparation</h3>
                        <p class="text-gray-600">The arm can change "tool heads" at the front - one moment it's a "knife" that slices beef into uniformly thick pieces (with an error of no more than 1mm); the next moment it's a "clamp" that places cut ingredients into "ingredient boxes" without any confusion.</p>
                    </div>
                </div>
                
                <div class="feature-card bg-white">
                    <img src="https://p9-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/299dd82704894dd290ef44d12b44a242~tplv-a9rns2rl98-image.image?rcl=20251004014225855C9AF39C67FF7895C3&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1762105379&x-signature=GlgG0uOgi8mEN8RRca9OzU%2FssyI%3D" alt="Wok tossing and stirring" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-gray-800 mb-3">Wok Tossing & Stirring</h3>
                        <p class="text-gray-600">The arm lifts the wok at a 45-degree angle, making ingredients jump three times in the pan. Every piece of beef touches the high-temperature wok bottom, instantly sealing in the juices without sticking. The strength and frequency of tossing are indistinguishable from a Sichuan chef.</p>
                    </div>
                </div>
                
                <div class="feature-card bg-white">
                    <img src="https://p3-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/9ebc52784d4a44f5803db83d788a5f44~tplv-a9rns2rl98-image.image?rcl=20251004014225855C9AF39C67FF7895C3&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1762105371&x-signature=mHR9RZEPl%2BcbdeGVV1wQN2r3UN8%3D" alt="Precise ingredient addition" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-gray-800 mb-3">Precise Ingredient Addition</h3>
                        <p class="text-gray-600">The arm first "clamps" Sichuan peppercorns and garlic into the wok, stir-fries for 5 seconds to release aroma, then "pours" in celery segments, and finally "squeezes" in pre-mixed soy sauce and cooking wine. The arm's movements are more precise than a human's, with no mistakes.</p>
                    </div>
                </div>
            </div>
            
            <div class="mt-16 bg-white p-8 rounded-lg shadow-lg">
                <h3 class="text-2xl font-semibold text-gray-800 mb-6">Intelligent Cooking System</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <div>
                        <p class="text-gray-600 mb-4">Our arm cooking robot is also very "smart": it uses completely different movements for different dishes—</p>
                        <ul class="space-y-3">
                            <li class="flex items-start">
                                <i class="fas fa-check-circle text-green-500 mt-1 mr-3"></i>
                                <span class="text-gray-600"><strong>When frying eggs</strong>, the arm uses "gentle stirring" to avoid breaking the eggs</span>
                            </li>
                            <li class="flex items-start">
                                <i class="fas fa-check-circle text-green-500 mt-1 mr-3"></i>
                                <span class="text-gray-600"><strong>When stewing ribs</strong>, the arm uses "slow stirring" to prevent sticking to the bottom</span>
                            </li>
                            <li class="flex items-start">
                                <i class="fas fa-check-circle text-green-500 mt-1 mr-3"></i>
                                <span class="text-gray-600"><strong>When making fish-flavored shredded pork</strong>, it remembers to "fry the meat first, then the vegetables, and finally add the sauce"—never missing a step</span>
                            </li>
                        </ul>
                    </div>
                    <div>
                        <img src="https://p3-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/ed188b1217d540aab61c645e3fbef69e~tplv-a9rns2rl98-image.image?rcl=20251004014225855C9AF39C67FF7895C3&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1762105377&x-signature=sczUaKS9JAv%2FfWpE8S5I3KIsDcY%3D" alt="Robot vs Chef Comparison" class="w-full h-auto rounded-lg shadow-md">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 应用场景 -->
    <section id="applications" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="section-title text-3xl font-bold text-gray-800">Applications</h2>
            <p class="text-gray-600 mb-12 max-w-3xl">Who can benefit from this "Arm Cooking Robot"?</p>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="application-card">
                    <div class="p-6">
                        <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mb-4">
                            <i class="fas fa-home text-blue-600 text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-semibold text-gray-800 mb-3">Home Use</h3>
                        <p class="text-gray-600 mb-4">"Become a 'chef' even if you can't cook"—just put ingredients into the machine, select a recipe, and it will create delicious dishes. For example, "Mom's-style braised pork" that's tender, juicy, and so flavorful that kids will eat two bowls of rice!</p>
                        <img src="https://p3-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/944c472f0da34010a6e297d258b748bc~tplv-a9rns2rl98-image.image?rcl=20251004014225855C9AF39C67FF7895C3&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1762105370&x-signature=fcpzsM6nHBZFcRYODn4Tm1BEFSo%3D" alt="Home use scenario" class="w-full h-48 object-cover rounded-lg">
                    </div>
                </div>
                
                <div class="application-card">
                    <div class="p-6">
                        <div class="w-16 h-16 bg-orange-100 rounded-full flex items-center justify-center mb-4">
                            <i class="fas fa-utensils text-orange-600 text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-semibold text-gray-800 mb-3">Restaurant Use</h3>
                        <p class="text-gray-600 mb-4">"No need to compete for 'senior chefs'"—a Hunan restaurant reported that previously 1 chef could cook 20 stir-fry dishes per hour, but now 1 arm robot can cook 35 dishes per hour, and each dish tastes exactly like it was made by a chef.</p>
                        <img src="https://p11-doubao-search-sign.byteimg.com/tos-cn-i-6w9my0ksvp/7746d10b227240b28b23e8b42b47cfe7~tplv-be4g95zd3a-image.jpeg?rk3s=542c0f93&x-expires=1764697358&x-signature=rZghWU0VyOfRA%2F7I07Eymut3CFM%3D" alt="Restaurant use scenario" class="w-full h-48 object-cover rounded-lg">
                    </div>
                </div>
                
                <div class="application-card">
                    <div class="p-6">
                        <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mb-4">
                            <i class="fas fa-building text-green-600 text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-semibold text-gray-800 mb-3">Chain Brands</h3>
                        <p class="text-gray-600 mb-4">"Zero taste difference across all stores"—all machines in all stores operate with the same "arm movement parameters" (tossing strength, stirring frequency, ingredient addition timing). No matter which city you're in, you'll enjoy the "same signature taste", stabilizing brand reputation!</p>
                        <img src="https://p3-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/8744570a03b8461d94888366395823d2~tplv-a9rns2rl98-image.image?rcl=20251004014225855C9AF39C67FF7895C3&rk3s=8e244e95&rrcfp=f06b921b&x-expires=1762105372&x-signature=DTiUccBuv%2BDv15oxVQ8U7YmjGJk%3D" alt="Chain brand use scenario" class="w-full h-48 object-cover rounded-lg">
                    </div>
                </div>
            </div>
            
            <div class="mt-16">
                <h3 class="text-2xl font-semibold text-gray-800 mb-6">Project Results</h3>
                <div class="stats-container">
                    <div class="stat-item">
                        <div class="stat-number">95%</div>
                        <div class="stat-label">Customer Satisfaction Rate</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">35 dishes/hour</div>
                        <div class="stat-label">Cooking Efficiency</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">30%</div>
                        <div class="stat-label">Business Growth</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">8</div>
                        <div class="stat-label">Invention Patents</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 项目进展 -->
    <section id="progress" class="py-20 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="section-title text-3xl font-bold text-gray-800">Project Progress</h2>
            <p class="text-gray-600 mb-12 max-w-3xl">Our "arm" is already "on the job"!</p>
            
            <div class="timeline">
                <div class="timeline-item timeline-left">
                    <div class="timeline-content">
                        <h3 class="text-xl font-semibold text-gray-800 mb-2">1st Generation Product Launch</h3>
                        <p class="text-gray-500 mb-3">Sept 2025</p>
                        <p class="text-gray-600">Officially launched the first-generation single-arm cooking robot, achieving basic cooking functions and capable of preparing simple dishes with restaurant-quality results.</p>
                    </div>
                </div>
                
                <div class="timeline-item timeline-right">
                    <div class="timeline-content">
                        <h3 class="text-xl font-semibold text-gray-800 mb-2">2nd Generation Product Upgrade</h3>
                        <p class="text-gray-500 mb-3">Nov 2025 - Dec 2025</p>
                        <p class="text-gray-600">Successfully upgraded to dual-arm collaborative cooking robot, with one arm responsible for food preparation and ingredient addition, and the other for stirring and tossing, increasing efficiency by 50% compared to the first generation.</p>
                    </div>
                </div>
                
                <div class="timeline-item timeline-left">
                    <div class="timeline-content">
                        <h3 class="text-xl font-semibold text-gray-800 mb-2">Catering Brand Pilot Program</h3>
                        <p class="text-gray-500 mb-3">Jan 2026 - Mar 2026</p>
                        <p class="text-gray-600">Expanded pilot program to 10 chain catering brands across different cuisines, achieving a 95% customer satisfaction rate and 30% business growth for participating restaurants.</p>
                    </div>
                </div>
                
                <div class="timeline-item timeline-right">
                    <div class="timeline-content">
                        <h3 class="text-xl font-semibold text-gray-800 mb-2">Technical Innovations & Patents</h3>
                        <p class="text-gray-500 mb-3">Apr 2026 - Jun 2026</p>
                        <p class="text-gray-600">Secured 8 invention patents for core technologies including "AI-powered arm movement algorithms" and "adaptive precision temperature control systems", with enhanced safety features.</p>
                    </div>
                </div>
            </div>
            
            <div class="mt-16 bg-white p-8 rounded-lg shadow-lg">
                <h3 class="text-2xl font-semibold text-gray-800 mb-6">Future Plans</h3>
                
                <div class="space-y-6">
                    <div>
                        <div class="flex justify-between mb-2">
                            <span class="font-medium text-gray-800">Commercial Compact Model Launch</span>
                            <span class="text-gray-600">Jul 2026 - Sep 2026</span>
                        </div>
                        <div class="progress-bar">
                            <div class="progress-bar-fill" style="width: 60%;"></div>
                        </div>
                        <p class="text-gray-600 mt-2 text-sm">Launching space-efficient commercial model for small to medium restaurants, with enhanced AI recipe customization</p>
                    </div>
                    
                    <div>
                        <div class="flex justify-between mb-2">
                            <span class="font-medium text-gray-800">Home Consumer Model Development</span>
                            <span class="text-gray-600">Oct 2026 - Dec 2026</span>
                        </div>
                        <div class="progress-bar">
                            <div class="progress-bar-fill" style="width: 30%;"></div>
                        </div>
                        <p class="text-gray-600 mt-2 text-sm">Developing affordable home version with foldable arm design and smart home integration capabilities</p>
                    </div>
                    
                    <div>
                        <div class="flex justify-between mb-2">
                            <span class="font-medium text-gray-800">Global Market Expansion</span>
                            <span class="text-gray-600">2027 - 2029</span>
                        </div>
                        <div class="progress-bar">
                            <div class="progress-bar-fill" style="width: 10%;"></div>
                        </div>
                        <p class="text-gray-600 mt-2 text-sm">Expanding to international markets with region-specific recipe databases and multi-language support</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 互动体验 -->
    <section id="experience" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="section-title text-3xl font-bold text-gray-800">Interactive Experience</h2>
            <p class="text-gray-600 mb-12 max-w-3xl">Want to see this "flexible kitchen arm" in action? Come and experience it!</p>
            
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
                <div>
                    <h3 class="text-2xl font-semibold text-gray-800 mb-6">3D Interactive Demo</h3>
                    <div class="scene-container">
                        <canvas id="scene-canvas"></canvas>
                        <div class="control-panel">
                            <button class="control-btn active" data-action="stir">Wok Tossing</button>
                            <button class="control-btn" data-action="add">Ingredient Addition</button>
                            <button class="control-btn" data-action="cut">Food Preparation</button>
                        </div>
                    </div>
                    
                    <div class="mt-8">
                        <h4 class="text-xl font-semibold text-gray-800 mb-4">Select a Dish</h4>
                        <div class="recipe-selector">
                            <div class="recipe-item active" data-recipe="beef">
                                <h5 class="font-medium text-gray-800 mb-2">Stir-Fried Beef</h5>
                                <p class="text-gray-600 text-sm">Spicy and delicious, tender beef</p>
                            </div>
                            <div class="recipe-item" data-recipe="fish">
                                <h5 class="font-medium text-gray-800 mb-2">Fish-Flavored Shredded Pork</h5>
                                <p class="text-gray-600 text-sm">Sweet and sour, rich texture</p>
                            </div>
                            <div class="recipe-item" data-recipe="egg">
                                <h5 class="font-medium text-gray-800 mb-2">Scrambled Eggs with Tomatoes</h5>
                                <p class="text-gray-600 text-sm">Homestyle delicious, nutritious</p>
                            </div>
                            <div class="recipe-item" data-recipe="pork">
                                <h5 class="font-medium text-gray-800 mb-2">Braised Pork</h5>
                                <p class="text-gray-600 text-sm">Fat but not greasy, melts in your mouth</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-2xl font-semibold text-gray-800 mb-6">AI Intelligent Q&A</h3>
                    <div class="ai-chat-container">
                        <div class="chat-messages" id="chat-messages">
                            <div class="message bot-message">
                                Hello! I'm the AI assistant for the Arm Cooking Robot. How can I help you today?
                            </div>
                        </div>
                        <div class="chat-input">
                            <input type="text" id="chat-input" placeholder="Type your question..." autocomplete="off">
                            <button id="send-btn"><i class="fas fa-paper-plane mr-2"></i>Send</button>
                        </div>
                    </div>
                    
                    <div class="mt-8">
                        <h4 class="text-xl font-semibold text-gray-800 mb-4">Frequently Asked Questions</h4>
                        <div class="space-y-4">
                            <div class="faq-item cursor-pointer p-4 bg-gray-50 rounded-lg hover:bg-gray-100 transition-colors">
                                <p class="font-medium text-gray-800">Is there a difference in taste between robot-cooked and human-cooked food?</p>
                            </div>
                            <div class="faq-item cursor-pointer p-4 bg-gray-50 rounded-lg hover:bg-gray-100 transition-colors">
                                <p class="font-medium text-gray-800">Is this robot suitable for home use? What's the approximate price?</p>
                            </div>
                            <div class="faq-item cursor-pointer p-4 bg-gray-50 rounded-lg hover:bg-gray-100 transition-colors">
                                Does the robot require regular maintenance? Is maintenance costly?
                            </div>
                            <div class="faq-item cursor-pointer p-4 bg-gray-50 rounded-lg hover:bg-gray-100 transition-colors">
                                <p class="font-medium text-gray-800">Which restaurants are currently using this robot?</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="mt-16">
                <h3 class="text-2xl font-semibold text-gray-800 mb-6">User Testimonials</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <div class="testimonial-card">
                        <div class="testimonial-content">
                            <p class="text-gray-600">"The food cooked by this robot is truly identical to what our chef makes, even more consistent! Now our restaurant no longer worries about the chef taking leave, and efficiency has improved significantly."</p>
                            <div class="testimonial-author">
                                <div class="author-avatar">
                                    <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="User avatar">
                                </div>
                                <div class="author-info">
                                    <h4>Mr. Zhang</h4>
                                    <p>Hunan Restaurant Owner</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="testimonial-card">
                        <div class="testimonial-content">
                            <p class="text-gray-600">"As someone who can't cook, this robot is a lifesaver! Now I can also make a table of delicious home-cooked meals for my family, and it's very easy to operate—just press a few buttons."</p>
                            <div class="testimonial-author">
                                <div class="author-avatar">
                                    <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="User avatar">
                                </div>
                                <div class="author-info">
                                    <h4>Ms. Li</h4>
                                    <p>Working Mother</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="testimonial-card">
                        <div class="testimonial-content">
                            <p class="text-gray-600">"After our chain brand adopted this robot, the taste across all stores is finally consistent! Customer feedback is excellent, and we no longer worry about taste differences between different locations."</p>
                            <div class="testimonial-author">
                                <div class="author-avatar">
                                    <img src="https://randomuser.me/api/portraits/men/67.jpg" alt="User avatar">
                                </div>
                                <div class="author-info">
                                    <h4>Mr. Wang</h4>
                                    <p>Chain Restaurant Operations Director</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 行动召唤 -->
    <section class="cta-section">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-4xl font-bold mb-6">Want to experience "having a robotic arm cook for you"?</h2>
            <p class="text-xl mb-8 max-w-3xl mx-auto">In the next 2 months, we will hold "offline experience days" in 10 cities. You'll be able to see this "flexible kitchen arm" in person and taste the dishes it cooks!</p>
            <a href="#" class="cta-button">Schedule a Demo</a>
        </div>
    </section>

    <!-- 页脚 -->
    <footer class="footer">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <div>
                    <h3 class="footer-title">T3 Robotic Chef</h3>
                    <p class="text-gray-400 mb-4">Revolutionizing kitchen automation with advanced robotic technology, bringing restaurant-quality cooking to every home and business.</p>
                    <div class="social-icons">
                        <a href="#" class="social-icon"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-linkedin-in"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-instagram"></i></a>
                    </div>
                </div>
                
                <div>
                    <h3 class="footer-title">Quick Links</h3>
                    <ul class="footer-links">
                        <li><a href="#about">About</a></li>
                        <li><a href="#features">Features</a></li>
                        <li><a href="#applications">Applications</a></li>
                        <li><a href="#progress">Progress</a></li>
                        <li><a href="#experience">Experience</a></li>
                    </ul>
                    
                    <h3 class="footer-title mt-8">Our Team</h3>
                    <ul class="footer-links">
                        <li><i class="fas fa-user-tie mr-2"></i><span class="text-gray-400">Byron - Technical Director</span></li>
                        <li><i class="fas fa-user-tie mr-2"></i><span class="text-gray-400">Daniel - Project Manager</span></li>
                        <li><i class="fas fa-user-tie mr-2"></i><span class="text-gray-400">Zheng Bing - Finance Director</span></li>
                        <li><i class="fas fa-user-tie mr-2"></i><span class="text-gray-400">Tina/Bin Zheng - Marketing Director</span></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="footer-title">Contact Us</h3>
                    <ul class="footer-links">
                        <li><i class="fas fa-envelope mr-2"></i><a href="mailto:bin.zheng@cstu.edu">bin.zheng@cstu.edu</a></li>
                        <li><i class="fas fa-phone mr-2"></i><a href="tel:+1-408-390-9978">408-390-9978</a></li>
                        <li><i class="fas fa-map-marker-alt mr-2"></i><span class="text-gray-400">1591 McCarthy Blvd, Milpitas, CA 95035</span></li>
                    </ul>
                    
                    <h3 class="footer-title mt-8">Subscribe</h3>
                    <p class="text-gray-400 mb-4">Subscribe to our newsletter for the latest product information and event announcements.</p>
                    <form class="flex">
                        <input type="email" placeholder="Your email address" class="px-4 py-2 w-full rounded-l-lg focus:outline-none text-gray-800">
                        <button type="submit" class="bg-blue-600 hover:bg-blue-700 px-4 py-2 rounded-r-lg transition-colors">
                            <i class="fas fa-paper-plane"></i>
                        </button>
                    </form>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2025 T3 Robotic Chef. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // 移动端菜单切换
        document.getElementById('mobile-menu-button').addEventListener('click', function() {
            const mobileMenu = document.getElementById('mobile-menu');
            mobileMenu.classList.toggle('hidden');
        });
        
        // 平滑滚动
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // 如果是移动端，点击后关闭菜单
                    const mobileMenu = document.getElementById('mobile-menu');
                    if (!mobileMenu.classList.contains('hidden')) {
                        mobileMenu.classList.add('hidden');
                    }
                }
            });
        });
        
        // 机器人动画轮播
        const robotImages = document.querySelectorAll('.robot-animation img');
        let currentImageIndex = 0;
        
        function showNextImage() {
            robotImages[currentImageIndex].classList.remove('active');
            currentImageIndex = (currentImageIndex + 1) % robotImages.length;
            robotImages[currentImageIndex].classList.add('active');
        }
        
        setInterval(showNextImage, 3000);
        
        // 滚动显示动画
        ScrollReveal().reveal('.section-title', {
            distance: '50px',
            origin: 'left',
            duration: 1000,
            delay: 200
        });
        
        ScrollReveal().reveal('.feature-card', {
            distance: '30px',
            origin: 'bottom',
            duration: 800,
            interval: 200
        });
        
        ScrollReveal().reveal('.application-card', {
            distance: '30px',
            origin: 'bottom',
            duration: 800,
            interval: 200
        });
        
        ScrollReveal().reveal('.timeline-item', {
            distance: '50px',
            origin: 'bottom',
            duration: 800,
            interval: 300
        });
        
        ScrollReveal().reveal('.testimonial-card', {
            distance: '30px',
            origin: 'bottom',
            duration: 800,
            interval: 200
        });
        
        // AI聊天功能
        const chatMessages = document.getElementById('chat-messages');
        const chatInput = document.getElementById('chat-input');
        const sendBtn = document.getElementById('send-btn');
        
        function addMessage(message, isUser = false) {
            const messageDiv = document.createElement('div');
            messageDiv.classList.add('message');
            messageDiv.classList.add(isUser ? 'user-message' : 'bot-message');
            messageDiv.textContent = message;
            chatMessages.appendChild(messageDiv);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }
        
        function getBotResponse(message) {
            // 简单的关键词匹配回复
            message = message.toLowerCase();
            
            if (message.includes('taste') || message.includes('flavor')) {
                return "There is almost no difference in taste between robot-cooked and human-cooked food; in fact, the robot's cooking is more consistent. It can precisely control heat, ingredient quantities, and stirring frequency to ensure every dish tastes the same. Many customers can't tell the difference between robot-cooked and chef-cooked food!";
            } else if (message.includes('home') || message.includes('price')) {
                return "We are developing a compact model suitable for home use, expected to be launched within 6 months. The home model features a foldable arm design that can be stored when not in use, saving kitchen space. Regarding price, we will try to keep it within an acceptable range for ordinary families,预计 between $700-$1,100.";
            } else if (message.includes('maintenance') || message.includes('cost')) {
                return "The robot requires regular simple cleaning and maintenance, mainly for cleaning the wok and robotic arm. We provide a one-year free warranty service, and subsequent maintenance costs are relatively low, averaging around $30-$45 per year. Our customer service team also provides 24/7 technical support.";
            } else if (message.includes('restaurant') || message.includes('using')) {
                return "Currently, 5 chain catering brands are using our robots, including Hunan cuisine, Sichuan cuisine, and home-style restaurants. For example, 'Hunan Restaurant' in Beijing and 'Sichuan Flavor Home' in Shanghai. Feedback from these restaurants has been excellent, with a 95% customer satisfaction rate and 30% business growth.";
            } else if (message.includes('experience') || message.includes('taste')) {
                return "We plan to hold 'offline experience day' events in 10 cities within the next 2 months, including Beijing, Shanghai, Guangzhou, Shenzhen, Chengdu, Hangzhou, Nanjing, Wuhan, Xi'an, and Chongqing. You can follow our official WeChat public account 'Arm Cooking Robot' to get the latest information about experience events and reservation methods.";
            } else {
                return "Thank you for your interest! Our Arm Cooking Robot is indeed a very innovative product. It can toss, stir, and precisely add ingredients just like a master chef, producing delicious dishes. If you have any specific questions about product features, price, usage scenarios, etc., feel free to ask me anytime!";
            }
        }
        
        function handleSendMessage() {
            const message = chatInput.value.trim();
            if (message) {
                addMessage(message, true);
                chatInput.value = '';
                
                // 模拟机器人思考
                setTimeout(() => {
                    const botResponse = getBotResponse(message);
                    addMessage(botResponse);
                }, 1000);
            }
        }
        
        sendBtn.addEventListener('click', handleSendMessage);
        
        chatInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                handleSendMessage();
            }
        });
        
        // FAQ点击事件
        const faqItems = document.querySelectorAll('.faq-item');
        faqItems.forEach(item => {
            item.addEventListener('click', function() {
                const question = this.querySelector('p').textContent;
                chatInput.value = question;
                handleSendMessage();
            });
        });
        
        // 菜品选择事件
        const recipeItems = document.querySelectorAll('.recipe-item');
        recipeItems.forEach(item => {
            item.addEventListener('click', function() {
                recipeItems.forEach(i => i.classList.remove('active'));
                this.classList.add('active');
                
                const recipe = this.getAttribute('data-recipe');
                updateScene(recipe);
            });
        });
        
        // 控制按钮事件
        const controlBtns = document.querySelectorAll('.control-btn');
        controlBtns.forEach(btn => {
            btn.addEventListener('click', function() {
                controlBtns.forEach(b => b.classList.remove('active'));
                this.classList.add('active');
                
                const action = this.getAttribute('data-action');
                performAction(action);
            });
        });
        
        // Three.js 3D场景
        let scene, camera, renderer, robotArm;
        let currentRecipe = 'beef';
        let currentAction = 'stir';
        
        function initScene() {
            // 创建场景
            scene = new THREE.Scene();
            scene.background = new THREE.Color(0xf0f0f0);
            
            // 创建相机
            camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.z = 5;
            
            // 创建渲染器
            const container = document.querySelector('.scene-container');
            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setSize(container.clientWidth, container.clientHeight);
            document.getElementById('scene-canvas').appendChild(renderer.domElement);
            
            // 添加灯光
            const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
            scene.add(ambientLight);
            
            const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
            directionalLight.position.set(1, 1, 1);
            scene.add(directionalLight);
            
            // 创建机器人手臂
            createRobotArm();
            
            // 创建锅具
            createWok();
            
            // 创建食材
            createIngredients();
            
            // 动画循环
            animate();
            
            // 窗口大小调整
            window.addEventListener('resize', onWindowResize);
        }
        
        function createRobotArm() {
            // 简化的机械臂模型
            const armGroup = new THREE.Group();
            
            // 底座
            const baseGeometry = new THREE.CylinderGeometry(0.5, 0.7, 0.5, 32);
            const baseMaterial = new THREE.MeshPhongMaterial({ color: 0x1E88E5 });
            const base = new THREE.Mesh(baseGeometry, baseMaterial);
            base.position.y = -2;
            armGroup.add(base);
            
            // 第一节手臂
            const arm1Geometry = new THREE.BoxGeometry(0.2, 1.5, 0.2);
            const armMaterial = new THREE.MeshPhongMaterial({ color: 0x90A4AE });
            const arm1 = new THREE.Mesh(arm1Geometry, armMaterial);
            arm1.position.y = -1.25;
            armGroup.add(arm1);
            
            // 关节1
            const joint1Geometry = new THREE.SphereGeometry(0.2, 32, 32);
            const jointMaterial = new THREE.MeshPhongMaterial({ color: 0x455A64 });
            const joint1 = new THREE.Mesh(joint1Geometry, jointMaterial);
            joint1.position.y = -0.5;
            armGroup.add(joint1);
            
            // 第二节手臂
            const arm2Geometry = new THREE.BoxGeometry(0.2, 0.2, 1.5);
            const arm2 = new THREE.Mesh(arm2Geometry, armMaterial);
            arm2.position.z = 0.75;
            armGroup.add(arm2);
            
            // 关节2
            const joint2 = new THREE.Mesh(joint1Geometry, jointMaterial);
            joint2.position.z = 1.5;
            armGroup.add(joint2);
            
            // 第三节手臂
            const arm3Geometry = new THREE.BoxGeometry(0.15, 1, 0.15);
            const arm3 = new THREE.Mesh(arm3Geometry, armMaterial);
            arm3.position.z = 1.5;
            arm3.position.y = 0.5;
            armGroup.add(arm3);
            
            // 关节3
            const joint3 = new THREE.Mesh(joint1Geometry, jointMaterial);
            joint3.position.z = 1.5;
            joint3.position.y = 1;
            armGroup.add(joint3);
            
            // 机械手爪
            const clawGeometry = new THREE.ConeGeometry(0.2, 0.4, 32);
            const clawMaterial = new THREE.MeshPhongMaterial({ color: 0xFF9800 });
            const claw = new THREE.Mesh(clawGeometry, clawMaterial);
            claw.position.z = 1.5;
            claw.position.y = 1.2;
            claw.rotation.x = Math.PI;
            armGroup.add(claw);
            
            scene.add(armGroup);
            robotArm = armGroup;
        }
        
        function createWok() {
            // 锅的模型
            const wokGroup = new THREE.Group();
            
            // 锅底
            const baseGeometry = new THREE.CylinderGeometry(0.8, 1, 0.1, 32);
            const baseMaterial = new THREE.MeshPhongMaterial({ color: 0x757575 });
            const base = new THREE.Mesh(baseGeometry, baseMaterial);
            base.position.y = -0.05;
            wokGroup.add(base);
            
            // 锅身
            const bodyGeometry = new THREE.CylinderGeometry(1, 1.2, 0.5, 32, 1, true);
            const bodyMaterial = new THREE.MeshPhongMaterial({ color: 0x9E9E9E });
            const body = new THREE.Mesh(bodyGeometry, bodyMaterial);
            body.position.y = 0.25;
            body.rotation.x = Math.PI;
            wokGroup.add(body);
            
            // 锅柄
            const handleGeometry = new THREE.BoxGeometry(0.1, 0.1, 1);
            const handleMaterial = new THREE.MeshPhongMaterial({ color: 0x5D4037 });
            const handle = new THREE.Mesh(handleGeometry, handleMaterial);
            handle.position.z = 1.5;
            handle.position.y = 0.2;
            wokGroup.add(handle);
            
            wokGroup.position.set(1, 0, 2);
            scene.add(wokGroup);
        }
        
        function createIngredients() {
            // 根据当前选择的菜品创建不同的食材
            if (currentRecipe === 'beef') {
                // 牛肉片
                createIngredient(0.1, 0.3, 0.2, 0xFF5722, 1.2, 0.2, 2.2);
                createIngredient(0.1, 0.25, 0.15, 0xFF5722, 1.4, 0.2, 2.1);
                createIngredient(0.1, 0.2, 0.1, 0xFF5722, 1.1, 0.2, 2.3);
                
                // 青椒
                createIngredient(0.08, 0.2, 0.1, 0x4CAF50, 1.3, 0.2, 2.3);
                createIngredient(0.08, 0.15, 0.08, 0x4CAF50, 1.0, 0.2, 2.1);
                
                // 红椒
                createIngredient(0.08, 0.2, 0.1, 0xF44336, 1.1, 0.2, 2.0);
                createIngredient(0.08, 0.15, 0.08, 0xF44336, 1.4, 0.2, 2.2);
            } else if (currentRecipe === 'fish') {
                // 肉丝
                createIngredient(0.1, 0.3, 0.1, 0x795548, 1.2, 0.2, 2.2);
                createIngredient(0.1, 0.25, 0.1, 0x795548, 1.4, 0.2, 2.1);
                createIngredient(0.1, 0.2, 0.1, 0x795548, 1.1, 0.2, 2.3);
                
                // 胡萝卜
                createIngredient(0.08, 0.2, 0.1, 0xFF9800, 1.3, 0.2, 2.3);
                createIngredient(0.08, 0.15, 0.08, 0xFF9800, 1.0, 0.2, 2.1);
                
                // 青椒
                createIngredient(0.08, 0.2, 0.1, 0x4CAF50, 1.1, 0.2, 2.0);
                createIngredient(0.08, 0.15, 0.08, 0x4CAF50, 1.4, 0.2, 2.2);
            } else if (currentRecipe === 'egg') {
                // 鸡蛋块
                createIngredient(0.15, 0.15, 0.15, 0xFFEB3B, 1.2, 0.2, 2.2);
                createIngredient(0.15, 0.15, 0.15, 0xFFEB3B, 1.4, 0.2, 2.1);
                createIngredient(0.15, 0.15, 0.15, 0xFFEB3B, 1.1, 0.2, 2.3);
                
                // 番茄块
                createIngredient(0.15, 0.15, 0.15, 0xF44336, 1.3, 0.2, 2.3);
                createIngredient(0.15, 0.15, 0.15, 0xF44336, 1.0, 0.2, 2.1);
            } else if (currentRecipe === 'pork') {
                // 肉块
                createIngredient(0.2, 0.2, 0.2, 0x795548, 1.2, 0.2, 2.2);
                createIngredient(0.2, 0.2, 0.2, 0x795548, 1.4, 0.2, 2.1);
                createIngredient(0.2, 0.2, 0.2, 0x795548, 1.1, 0.2, 2.3);
                
                // 姜片
                createIngredient(0.08, 0.2, 0.1, 0xFFFFFF, 1.3, 0.2, 2.3);
                createIngredient(0.08, 0.15, 0.08, 0xFFFFFF, 1.0, 0.2, 2.1);
            }
        }
        
        function createIngredient(width, height, depth, color, x, y, z) {
            const geometry = new THREE.BoxGeometry(width, height, depth);
            const material = new THREE.MeshPhongMaterial({ color: color });
            const ingredient = new THREE.Mesh(geometry, material);
            ingredient.position.set(x, y, z);
            scene.add(ingredient);
            return ingredient;
        }
        
        function animate() {
            requestAnimationFrame(animate);
            
            // 根据当前动作动画机械臂
            if (robotArm) {
                if (currentAction === 'stir') {
                    // 颠勺动作
                    robotArm.rotation.z = Math.sin(Date.now() * 0.003) * 0.3;
                    robotArm.rotation.y = Math.sin(Date.now() * 0.002) * 0.2;
                } else if (currentAction === 'add') {
                    // 投料动作
                    robotArm.position.y = Math.sin(Date.now() * 0.005) * 0.2;
                    robotArm.rotation.x = Math.sin(Date.now() * 0.003) * 0.3;
                } else if (currentAction === 'cut') {
                    // 切菜动作
                    robotArm.rotation.z = Math.sin(Date.now() * 0.005) * 0.5;
                }
            }
            
            renderer.render(scene, camera);
        }
        
        function onWindowResize() {
            const container = document.querySelector('.scene-container');
            camera.aspect = container.clientWidth / container.clientHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(container.clientWidth, container.clientHeight);
        }
        
        function updateScene(recipe) {
            currentRecipe = recipe;
            
            // 清除现有食材
            scene.children.forEach(child => {
                if (child.geometry && (child.geometry.type === 'BoxGeometry' || child.geometry.type === 'SphereGeometry') && 
                    child.material && child.material.color && 
                    (child.material.color.getHex() === 0xFF5722 || child.material.color.getHex() === 0x4CAF50 || 
                     child.material.color.getHex() === 0xF44336 || child.material.color.getHex() === 0x795548 || 
                     child.material.color.getHex() === 0xFF9800 || child.material.color.getHex() === 0xFFEB3B || 
                     child.material.color.getHex() === 0xFFFFFF)) {
                    scene.remove(child);
                }
            });
            
            // 创建新食材
            createIngredients();
        }
        
        function performAction(action) {
            currentAction = action;
            
            // 更新控制按钮状态
            controlBtns.forEach(btn => {
                btn.classList.remove('active');
                if (btn.getAttribute('data-action') === action) {
                    btn.classList.add('active');
                }
            });
        }
        
        // 初始化3D场景
        window.addEventListener('load', initScene);
        
        // 英雄区背景动画
        const heroCanvas = document.getElementById('hero-canvas');
        const heroCtx = heroCanvas.getContext('2d');
        
        function resizeHeroCanvas() {
            heroCanvas.width = window.innerWidth;
            heroCanvas.height = window.innerHeight;
        }
        
        window.addEventListener('resize', resizeHeroCanvas);
        resizeHeroCanvas();
        
        // 粒子系统
        const particles = [];
        const particleCount = 100;
        
        for (let i = 0; i < particleCount; i++) {
            particles.push({
                x: Math.random() * heroCanvas.width,
                y: Math.random() * heroCanvas.height,
                radius: Math.random() * 2 + 1,
                color: `rgba(${Math.floor(Math.random()*80+180)}, ${Math.floor(Math.random()*80+180)}, ${Math.floor(Math.random()*80+180)}, 0.5)`,
                speedX: Math.random() * 0.5 - 0.25,
                speedY: Math.random() * 0.5 - 0.25
            });
        }
        
        function drawParticles() {
            heroCtx.clearRect(0, 0, heroCanvas.width, heroCanvas.height);
            
            particles.forEach(p => {
                heroCtx.beginPath();
                heroCtx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
                heroCtx.fillStyle = p.color;
                heroCtx.fill();
                
                // 移动粒子
                p.x += p.speedX;
                p.y += p.speedY;
                
                // 边界检查
                if (p.x > heroCanvas.width) p.x = 0;
                if (p.x < 0) p.x = heroCanvas.width;
                if (p.y > heroCanvas.height) p.y = 0;
                if (p.y < 0) p.y = heroCanvas.height;
            });
            
            // 连接临近粒子
            connectParticles();
            
            requestAnimationFrame(drawParticles);
        }
        
        function connectParticles() {
            for (let i = 0; i < particles.length; i++) {
                for (let j = i + 1; j < particles.length; j++) {
                    const dx = particles[i].x - particles[j].x;
                    const dy = particles[i].y - particles[j].y;
                    const dist = Math.sqrt(dx * dx + dy * dy);
                    
                    if (dist < 100) {
                        heroCtx.beginPath();
                        heroCtx.strokeStyle = `rgba(200, 200, 255, ${0.2 * (1 - dist/100)})`;
                        heroCtx.lineWidth = 0.5;
                        heroCtx.moveTo(particles[i].x, particles[i].y);
                        heroCtx.lineTo(particles[j].x, particles[j].y);
                        heroCtx.stroke();
                    }
                }
            }
        }
        
        drawParticles();
    </script>
</body>
</html>
