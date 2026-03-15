<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>sweepo | عرض تقديمي</title>
    <!-- FontAwesome -->
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800&display=swap" rel="stylesheet">
    <style>
        /* المتغيرات والتصميم العصري (Dark Tech Theme) */
        :root {
            --bg-main: #050511;
            --bg-card: rgba(17, 18, 35, 0.6);
            --primary: #c4a3ff; /* بنفسجي فاتح */
            --secondary: #0a1f4d; /* أزرق داكن */
            --accent: #e9d7ff; /* بنفسجي فاتح للاضاءة */
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --glass-border: rgba(255, 255, 255, 0.08);
            --glass-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Cairo', sans-serif;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-main);
            line-height: 1.8;
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        /* خلفية متحركة تفاعلية */
        .background-blobs {
            position: fixed;
            top: 0; left: 0; width: 100vw; height: 100vh;
            z-index: -1;
            overflow: hidden;
            background: #050511;
        }

        .blob {
            position: absolute;
            border-radius: 50%;
            filter: blur(80px);
            opacity: 0.4;
            animation: float 15s infinite alternate ease-in-out;
        }

        .blob-1 {
            top: -10%; left: -10%;
            width: 500px; height: 500px;
            background: var(--secondary);
            animation-delay: 0s;
        }

        .blob-2 {
            bottom: -20%; right: -10%;
            width: 600px; height: 600px;
            background: var(--primary);
            animation-delay: -5s;
        }

        .blob-3 {
            top: 40%; left: 60%;
            width: 400px; height: 400px;
            background: var(--accent);
            animation-delay: -10s;
            opacity: 0.2;
        }

        @keyframes float {
            0% { transform: translate(0, 0) scale(1); }
            100% { transform: translate(50px, 50px) scale(1.1); }
        }

        .container {
            max-width: 1300px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        section {
            padding: 7rem 0;
            position: relative;
        }

        /* العناوين المضيئة */
        .section-title {
            text-align: center;
            font-size: 2.8rem;
            font-weight: 800;
            margin-bottom: 4rem;
            position: relative;
            background: linear-gradient(to left, var(--text-main), var(--primary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            display: inline-block;
            left: 50%;
            transform: translateX(-50%);
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 4px;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            border-radius: 4px;
            box-shadow: 0 0 15px var(--primary);
        }

        /* 1. قسم الواجهة */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
        }

        .hero-content {
            z-index: 2;
            animation: fadeInDown 1.2s ease-out;
            background: rgba(10, 10, 25, 0.4);
            padding: 4rem;
            border-radius: 30px;
            border: 1px solid var(--glass-border);
            backdrop-filter: blur(12px);
            box-shadow: var(--glass-shadow);
            max-width: 900px;
            width: 100%;
        }

        .logo-box {
            width: 120px;
            height: 120px;
            background: linear-gradient(135deg, rgba(0, 229, 255, 0.2), rgba(176, 0, 255, 0.2));
            border: 2px solid var(--primary);
            border-radius: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 2rem;
            box-shadow: 0 0 30px rgba(0, 229, 255, 0.4);
            transform: rotate(45deg);
            transition: all 0.5s ease;
        }

        .logo-box i {
            font-size: 4rem;
            color: var(--text-main);
            transform: rotate(-45deg);
            background: linear-gradient(45deg, var(--primary), var(--text-main));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-content:hover .logo-box {
            box-shadow: 0 0 50px rgba(176, 0, 255, 0.6);
            border-color: var(--secondary);
        }

        .hero h1 {
            font-size: 4.5rem;
            font-weight: 800;
            margin-bottom: 1rem;
            letter-spacing: -1px;
        }

        .hero p {
            font-size: 1.4rem;
            color: var(--text-muted);
            max-width: 700px;
            margin: 0 auto;
        }

        /* 2. قسم التعريف الشامل (تصميم زجاجي مقسم) */
        .about-wrapper {
            background: var(--bg-card);
            backdrop-filter: blur(16px);
            border: 1px solid var(--glass-border);
            border-radius: 30px;
            padding: 4rem;
            box-shadow: var(--glass-shadow);
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .about-text h3 {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 1.5rem;
        }

        .about-text p {
            font-size: 1.25rem;
            color: var(--text-muted);
            margin-bottom: 2rem;
            text-align: justify;
        }

        .about-features {
            list-style: none;
        }

        .about-features li {
            font-size: 1.15rem;
            margin-bottom: 1.5rem;
            display: flex;
            align-items: flex-start;
            gap: 1rem;
        }

        .about-features i {
            color: var(--secondary);
            font-size: 1.5rem;
            margin-top: 5px;
            background: rgba(176, 0, 255, 0.1);
            padding: 10px;
            border-radius: 12px;
        }

        .about-features strong {
            color: var(--text-main);
            display: block;
            margin-bottom: 0.3rem;
        }

        .about-visual {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .circle-visual {
            width: 350px;
            height: 350px;
            border-radius: 50%;
            border: 2px dashed var(--glass-border);
            position: relative;
            animation: spin 30s linear infinite;
        }

        .circle-visual::before {
            content: '\f0eb';
            font-family: "Font Awesome 6 Free";
            font-weight: 900;
            position: absolute;
            top: 50%; left: 50%;
            transform: translate(-50%, -50%);
            font-size: 6rem;
            color: var(--text-main);
            text-shadow: 0 0 30px var(--primary);
            animation: pulseIcon 2s infinite alternate;
        }

        .orbit-icon {
            position: absolute;
            width: 60px; height: 60px;
            background: var(--bg-card);
            border: 1px solid var(--glass-border);
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 1.5rem; color: var(--primary);
            box-shadow: 0 0 20px rgba(0, 229, 255, 0.2);
        }

        .orbit-icon:nth-child(1) { top: -30px; left: 50%; transform: translateX(-50%); }
        .orbit-icon:nth-child(2) { bottom: 20%; right: -20px; color: var(--secondary); }
        .orbit-icon:nth-child(3) { bottom: 20%; left: -20px; color: var(--accent); }

        @keyframes spin { 100% { transform: rotate(360deg); } }
        /* To keep icons upright while orbit spins */
        .orbit-icon i { animation: counter-spin 30s linear infinite; }
        @keyframes counter-spin { 100% { transform: rotate(-360deg); } }
        @keyframes pulseIcon { 0% { text-shadow: 0 0 20px var(--primary); } 100% { text-shadow: 0 0 50px var(--primary), 0 0 80px var(--primary); } }

        /* 3 & 4. البطاقات الزجاجية (الأهداف والأنشطة) */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .glass-card {
            background: var(--bg-card);
            backdrop-filter: blur(12px);
            border: 1px solid var(--glass-border);
            border-radius: 24px;
            padding: 3rem 2rem;
            text-align: center;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
            overflow: hidden;
        }

        .glass-card::before {
            content: '';
            position: absolute;
            top: -50%; left: -50%;
            width: 200%; height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.05) 0%, transparent 60%);
            opacity: 0;
            transition: opacity 0.4s;
            pointer-events: none;
        }

        .glass-card:hover {
            transform: translateY(-15px);
            border-color: rgba(0, 229, 255, 0.3);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.5), 0 0 20px rgba(0, 229, 255, 0.1);
        }

        .glass-card:hover::before { opacity: 1; }

        .icon-hex {
            width: 80px; height: 90px;
            background: linear-gradient(180deg, rgba(255,255,255,0.05), rgba(255,255,255,0));
            border: 1px solid var(--glass-border);
            margin: 0 auto 1.5rem;
            clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
            display: flex; align-items: center; justify-content: center;
            transition: all 0.4s ease;
        }

        .glass-card:hover .icon-hex {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-color: transparent;
            transform: scale(1.1);
        }

        .icon-hex i {
            font-size: 2.2rem;
            color: var(--primary);
            transition: color 0.4s ease;
        }
        
        .glass-card:hover .icon-hex i { color: var(--bg-main); }

        .glass-card h3 {
            font-size: 1.6rem;
            margin-bottom: 1rem;
            color: var(--text-main);
        }

        .glass-card p {
            color: var(--text-muted);
            font-size: 1.05rem;
        }

        /* 5. خطة العمل المضيئة المقسمة */
        .timeline-modern {
            display: flex;
            flex-direction: column;
            gap: 2rem;
            position: relative;
            max-width: 1000px;
            margin: 0 auto;
        }

        .timeline-modern::before {
            content: '';
            position: absolute;
            right: 50%;
            transform: translateX(50%);
            width: 2px;
            top: 0; bottom: 0;
            background: linear-gradient(to bottom, var(--primary), var(--secondary), transparent);
        }

        .timeline-box {
            display: flex;
            width: 100%;
            justify-content: space-between;
            align-items: center;
            position: relative;
        }

        .timeline-box:nth-child(even) {
            flex-direction: row-reverse;
        }

        .timeline-empty {
            width: 45%;
        }

        .timeline-content {
            width: 45%;
            background: var(--bg-card);
            backdrop-filter: blur(10px);
            border: 1px solid var(--glass-border);
            padding: 2rem;
            border-radius: 20px;
            position: relative;
            transition: transform 0.3s;
        }

        .timeline-content:hover {
            transform: scale(1.03);
            border-color: var(--secondary);
            box-shadow: 0 0 25px rgba(176, 0, 255, 0.2);
        }

        .timeline-dot {
            position: absolute;
            right: 50%;
            transform: translate(50%, 0);
            width: 25px; height: 25px;
            background: var(--bg-main);
            border: 4px solid var(--primary);
            border-radius: 50%;
            z-index: 2;
            box-shadow: 0 0 15px var(--primary);
        }

        .timeline-content h4 {
            color: var(--primary);
            font-size: 1.4rem;
            margin-bottom: 0.5rem;
        }
        .timeline-content span.date {
            color: var(--accent);
            font-size: 0.9rem;
            font-weight: bold;
            display: block;
            margin-bottom: 1rem;
            letter-spacing: 1px;
        }

        /* انيميشن العناصر المخفية */
        .reveal {
            opacity: 0;
            transform: translateY(60px);
            transition: all 0.8s cubic-bezier(0.5, 0, 0, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        footer {
            text-align: center;
            padding: 3rem 0;
            border-top: 1px solid var(--glass-border);
            margin-top: 4rem;
            background: rgba(0,0,0,0.3);
            backdrop-filter: blur(10px);
        }

        footer p { color: var(--text-muted); }
        footer b { color: var(--primary); }

        /* استجابة الشاشات */
        @media (max-width: 900px) {
            .about-wrapper { grid-template-columns: 1fr; gap: 3rem; padding: 2.5rem; }
            .about-visual { display: none; }
            
            .timeline-modern::before { right: 20px; transform: none; }
            .timeline-box, .timeline-box:nth-child(even) { flex-direction: column; align-items: flex-start; padding-right: 50px; }
            .timeline-empty { display: none; }
            .timeline-content { width: 100%; margin-bottom: 2rem; }
            .timeline-dot { right: 8px; transform: none; top: 10px; }
        }
        
        @media (max-width: 600px) {
            .hero h1 { font-size: 3rem; }
            .hero-content { padding: 2rem; }
            .section-title { font-size: 2.2rem; }
        }
    </style>
</head>
<body>

    <!-- الخلفية التفاعلية -->
    <div class="background-blobs">
        <div class="blob blob-1"></div>
        <div class="blob blob-2"></div>
        <div class="blob blob-3"></div>
    </div>

    <!-- 1. الواجهة / البانر -->
    <section class="hero">
        <div class="hero-content container reveal active" style="transform: none;">
            <div class="logo-box">
                <i class="fas fa-atom"></i>
            </div>
            <h1>sweepo</h1>
            <p>وجهتك الأولى للابتكار التكنولوجي والإبداع العلمي.. نصنع المستقبل، ونترجم الأفكار إلى واقع ملموس داخل الكلية.</p>
        </div>
    </section>

    <!-- 2. قسم التعريف الشامل بالنادي -->
    <section id="about">
        <div class="container">
            <h2 class="section-title reveal">من نحن؟</h2>
            <div class="about-wrapper reveal">
                <div class="about-text">
                    <h3>نبذة تعريفية شاملة</h3>
                    <p>
                        نادي sweepo ليس مجرد نشاط طلابي، بل هو <strong>حاضنة ابتكار متكاملة</strong> ومنصة لالتقاء العقول الشغوفة بالمعرفة. نهدف إلى كسر الحاجز بين التعليم الأكاديمي الصارِم وبين التطبيق العملي الحر. هنا، نمنح الطالب المساحة والثقة لتجربة أفكاره وتحويلها من مجرد حبر على ورق إلى مشاريع تطبيقية وحلول تقنية فعلية تخدم المجتمع التعليمي.
                    </p>
                    <ul class="about-features">
                        <li>
                            <i class="fas fa-eye"></i>
                            <div>
                                <strong>رؤيتنا</strong>
                                الريادة في صنع بيئة جامعية محفزة للإبداع العلمي، وتخريج جيل من التقنيين القادرين على قيادة التغيير وصناعة حلول تكنولوجية مستدامة.
                            </div>
                        </li>
                        <li>
                            <i class="fas fa-bullseye"></i>
                            <div>
                                <strong>رسالتنا</strong>
                                تمكين الطلاب من خلال توفير المختبرات، الموارد التقنية، والتوجيه الأكاديمي المتخصص لاحتضان مشاريعهم منذ الفكرة وحتى التنفيذ.
                            </div>
                        </li>
                        <li>
                            <i class="fas fa-star"></i>
                            <div>
                                <strong>قيمنا الجوهرية</strong>
                                الشغف بالتعلم، العمل بروح الفريق، التفكير خارج الصندوق، والالتزام بأعلى معايير الجودة في الإنتاج المبتكر.
                            </div>
                        </li>
                    </ul>
                </div>
                
                <div class="about-visual">
                    <div class="circle-visual">
                        <div class="orbit-icon"><i class="fas fa-code"></i></div>
                        <div class="orbit-icon"><i class="fas fa-microchip"></i></div>
                        <div class="orbit-icon"><i class="fas fa-satellite-dish"></i></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. الأهداف -->
    <section id="goals">
        <div class="container">
            <h2 class="section-title reveal">أهدافنا الاستراتيجية</h2>
            <div class="grid">
                <div class="glass-card reveal">
                    <div class="icon-hex"><i class="fas fa-rocket"></i></div>
                    <h3>تعزيز ثقافة الابتكار</h3>
                    <p>تحفيز الطلاب على التفكير المستقل والنقدي، وتشجيعهم على اقتراح حلول غير تقليدية للتحديات الهندسية والبرمجية المعاصرة.</p>
                </div>
                <div class="glass-card reveal" style="transition-delay: 0.1s;">
                    <div class="icon-hex"><i class="fas fa-cogs"></i></div>
                    <h3>جسر التطبيق العملي</h3>
                    <p>توفير ورش تدريبية مكثفة تخول الطلاب ممارسة المفاهيم النظرية واقعياً، سواء عبر البرمجة أو بناء النماذج والأجهزة (Hardware).</p>
                </div>
                <div class="glass-card reveal" style="transition-delay: 0.2s;">
                    <div class="icon-hex"><i class="fas fa-network-wired"></i></div>
                    <h3>بناء شبكة علاقات</h3>
                    <p>ربط الطلاب ذوي الاهتمامات المشتركة، وتوفير فرص للاحتكاك بخبراء أكاديميين ومتخصصين في سوق العمل لبناء مجتمع تقني متماسك.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 4. الأنشطة -->
    <section id="activities">
        <div class="container">
            <h2 class="section-title reveal">أبرز الأنشطة والمجالات</h2>
            <div class="grid">
                <div class="glass-card reveal">
                    <div class="icon-hex"><i class="fas fa-laptop-code"></i></div>
                    <h3>تطوير البرمجيات</h3>
                    <p>دورات متدرجة في لغات البرمجة، برمجة وتصميم مواقع الويب، تطبيقات الذوات الذكية، والبنية التحتية لتكنولوجيا المعلومات المنظمة.</p>
                </div>
                <div class="glass-card reveal" style="transition-delay: 0.1s;">
                    <div class="icon-hex"><i class="fas fa-brain"></i></div>
                    <h3>الذكاء الاصطناعي</h3>
                    <p>مقدمة في تعلم الآلة (Machine Learning)، معالجة البيانات، واستخدام نماذج الذكاء الاصطناعي لتحسين وتطوير أفكار المشاريع الجامعية.</p>
                </div>
                <div class="glass-card reveal" style="transition-delay: 0.2s;">
                    <div class="icon-hex"><i class="fas fa-robot"></i></div>
                    <h3>الروبوتيك والإلكترونيات</h3>
                    <p>تصميم دوائر إلكترونية متكاملة، برمجة المتحكمات الدقيقة (مثل الأردوينو وراسبيري باي)، وتطوير نماذج روبوتات أساسية.</p>
                </div>
                <div class="glass-card reveal" style="transition-delay: 0.3s;">
                    <div class="icon-hex"><i class="fas fa-comments"></i></div>
                    <h3>الندوات التقنية</h3>
                    <p>استضافة جلسات نقاش وحوارات علمية مفتوحة حول أحدث التقنيات القادمة لسوق العمل، ومستقبل التكنولوجيا بشكل عام.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. خطة العمل المضيئة -->
    <section id="plan">
        <div class="container">
            <h2 class="section-title reveal">مراحل التنفيذ السنوية</h2>
            <div class="timeline-modern">
                
                <div class="timeline-box reveal">
                    <div class="timeline-empty"></div>
                    <div class="timeline-dot"></div>
                    <div class="timeline-content">
                        <span class="date">المرحلة الأولى - الانطلاقة</span>
                        <h4>التأسيس والاستقطاب</h4>
                        <p>إقامة حفل افتتاحي تعريفي بالنادي برعاية العمادة، فتح باب التسجيل لاكتشاف المواهب، وإجراء مقابلات أولية لتوزيع الطلاب على الفِرق حسب شغفهم ومسارهم.</p>
                    </div>
                </div>

                <div class="timeline-box reveal">
                    <div class="timeline-empty"></div>
                    <div class="timeline-dot"></div>
                    <div class="timeline-content">
                        <span class="date">المرحلة الثانية - المعسكر التدريبي</span>
                        <h4>بناء القدرات المعرفية</h4>
                        <p>تنظيم دورات تدريبية مكثفة (Bootcamps) في البرمجة والأساسيات العلمية، لتسليح كافة الأعضاء بالأدوات التقنية اللازمة للبدء في تنفيذ أي مشروع.</p>
                    </div>
                </div>

                <div class="timeline-box reveal">
                    <div class="timeline-empty"></div>
                    <div class="timeline-dot"></div>
                    <div class="timeline-content">
                        <span class="date">المرحلة الثالثة - العمل الميداني</span>
                        <h4>هاكاثون وإطلاق المشاريع</h4>
                        <p>توزيع الأعضاء لفرق عمل صغيرة وبدء العمل الفعلي على المشاريع، مع إقامة مسابقة هاكاثون مصغرة تنافسية داخلية لتسريع عجلة الإنتاج وتوليد الأفكار.</p>
                    </div>
                </div>

                <div class="timeline-box reveal">
                    <div class="timeline-empty"></div>
                    <div class="timeline-dot"></div>
                    <div class="timeline-content">
                        <span class="date">المرحلة الرابعة - الحصاد</span>
                        <h4>المعرض الختامي للابتكارات</h4>
                        <p>تنظيم معرض شامل في أروقة الكلية لعرض مخرجات مشاريع الطلاب، تقييمها بواسطة أكاديميين، وتكريم الفرق المتميزة لعرض مشاريعهم كإنجاز باسم لعمادة الكلية.</p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- تذييل -->
    <footer>
        <div class="container">
            <p>الموقع من إعداد <b>hadil mehenni</b> — عرض مقترح ومطور لـ <b>sweepo</b> - إعداد نادي سويبو &copy; 2026</p>
        </div>
    </footer>

    <!-- سكربت الانيميشن -->
    <script>
        function reveal() {
            var reveals = document.querySelectorAll(".reveal");
            for (var i = 0; i < reveals.length; i++) {
                var windowHeight = window.innerHeight;
                var elementTop = reveals[i].getBoundingClientRect().top;
                var elementVisible = 100;
                if (elementTop < windowHeight - elementVisible) {
                    reveals[i].classList.add("active");
                }
            }
        }
        window.addEventListener("scroll", reveal);
        reveal(); // التشغيل الأولي
    </script>
</body>
</html>
