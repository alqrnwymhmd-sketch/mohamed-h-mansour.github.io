<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>محمد حسن منصور | مطور واجهات أمامية</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap');
        body { font-family: 'Cairo', sans-serif; background-color: #020617; color: #e2e8f0; }
        .gradient-text { background: linear-gradient(90deg, #38bdf8, #818cf8); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .card-hover:hover { transform: translateY(-5px); box-shadow: 0 10px 20px rgba(56, 189, 248, 0.1); }
    </style>
</head>
<body>
    <header class="container mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-2xl font-bold">MHM<span class="text-sky-400">.dev</span></h1>
        <nav class="hidden md:flex items-center space-x-8 space-x-reverse">
            <a href="#projects" class="hover:text-sky-400 transition">المشاريع</a>
            <a href="#skills" class="hover:text-sky-400 transition">المهارات</a>
            <a href="#contact" class="bg-sky-500 hover:bg-sky-600 text-white font-bold py-2 px-4 rounded-lg">تواصل معي</a>
        </nav>
    </header>

    <section class="container mx-auto px-6 py-20 text-center">
        <h2 class="text-4xl md:text-6xl font-black mb-4">محمد حسن <span class="gradient-text">منصور</span></h2>
        <p class="text-lg md:text-xl text-slate-400 max-w-2xl mx-auto mb-8">مطور واجهات أمامية شغوف ببناء تجارب ويب سريعة وسلسة. أحوّل الأفكار إلى واجهات تفاعلية.</p>
        <a href="#projects" class="bg-sky-500 hover:bg-sky-600 text-white font-bold py-3 px-8 rounded-lg text-lg">شاهد أعمالي</a>
    </section>

    <section id="projects" class="container mx-auto px-6 py-20">
        <h3 class="text-3xl font-bold text-center mb-12">أبرز المشاريع</h3>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-slate-900 border border-slate-800 rounded-xl p-6 card-hover transition duration-300">
                <div class="text-sky-400 text-3xl mb-4"><i class="fa-solid fa-list-check"></i></div>
                <h4 class="text-xl font-bold mb-2">Tasdly App</h4>
                <p class="text-slate-400 mb-4 text-sm">تطبيق مهام بسيط وسريع باستخدام JavaScript. يدعم الـ To-Do list وتخزين المهام LocalStorage مع واجهة نظيفة.</p>
                <div class="flex flex-wrap gap-2 mb-4"><span class="bg-slate-800 text-xs px-2 py-1 rounded">HTML</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">CSS Grid</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">JavaScript</span></div>
                <a href="./projects/tasdly.html" class="text-sky-400 hover:text-sky-300 text-sm font-semibold">Live Demo <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i></a>
            </div>
            <div class="bg-slate-900 border border-slate-800 rounded-xl p-6 card-hover transition duration-300">
                <div class="text-violet-400 text-3xl mb-4"><i class="fa-solid fa-chart-line"></i></div>
                <h4 class="text-xl font-bold mb-2">DashPro</h4>
                <p class="text-slate-400 mb-4 text-sm">لوحة تحكم Dashboard لعرض إحصائيات المبيعات مع رسوم بيانية تفاعلية و Dark Mode.</p>
                <div class="flex flex-wrap gap-2 mb-4"><span class="bg-slate-800 text-xs px-2 py-1 rounded">SCSS</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">Chart.js</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">Vue.js</span></div>
                <a href="./projects/dashpro.html" class="text-sky-400 hover:text-sky-300 text-sm font-semibold">Live Demo <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i></a>
            </div>
            <div class="bg-slate-900 border border-slate-800 rounded-xl p-6 card-hover transition duration-300">
                <div class="text-fuchsia-400 text-3xl mb-4"><i class="fa-solid fa-cart-shopping"></i></div>
                <h4 class="text-xl font-bold mb-2">Noura Store</h4>
                <p class="text-slate-400 mb-4 text-sm">متجر إلكتروني متكامل بصفحة منتجات وسلة دفع وهمي. ركزت على سرعة التحميل وفلترة المنتجات.</p>
                <div class="flex flex-wrap gap-2 mb-4"><span class="bg-slate-800 text-xs px-2 py-1 rounded">Next.js</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">Tailwind</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">Stripe</span></div>
                <a href="./projects/noura-store.html" class="text-sky-400 hover:text-sky-300 text-sm font-semibold">Live Demo <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i></a>
            </div>
            <div class="bg-slate-900 border border-slate-800 rounded-xl p-6 card-hover transition duration-300">
                <div class="text-emerald-400 text-3xl mb-4"><i class="fa-solid fa-cube"></i></div>
                <h4 class="text-xl font-bold mb-2">3D بورتفوليو</h4>
                <p class="text-slate-400 mb-4 text-sm">موقع شخصي تجريبي باستخدام Three.js مع تأثيرات 3D للتايتل والكروت.</p>
                <div class="flex flex-wrap gap-2 mb-4"><span class="bg-slate-800 text-xs px-2 py-1 rounded">Framer</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">React Three</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">Three.js</span></div>
                <a href="./projects/3d-portfolio.html" class="text-sky-400 hover:text-sky-300 text-sm font-semibold">Live Demo <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i></a>
            </div>
            <div class="bg-slate-900 border border-slate-800 rounded-xl p-6 card-hover transition duration-300">
                <div class="text-amber-400 text-3xl mb-4"><i class="fa-solid fa-utensils"></i></div>
                <h4 class="text-xl font-bold mb-2">Baladina</h4>
                <p class="text-slate-400 mb-4 text-sm">لاندنج بيج لمطعم مصري بإنيميشن وقت السكرول وقائمة طعام تفاعلية وحجز ترابيزات.</p>
                <div class="flex flex-wrap gap-2 mb-4"><span class="bg-slate-800 text-xs px-2 py-1 rounded">HTML</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">GSAP</span><span class="bg-slate-800 text-xs px-2 py-1 rounded">JavaScript</span></div>
                <a href="./projects/baladina.html" class="text-sky-400 hover:text-sky-300 text-sm font-semibold">Live Demo <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i></a>
            </div>
        </div>
    </section>

    <section id="skills" class="container mx-auto px-6 py-20 bg-slate-900/50 rounded-2xl">
        <h3 class="text-3xl font-bold text-center mb-12">المهارات التقنية</h3>
        <div class="max-w-4xl mx-auto grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div><i class="fa-brands fa-html5 text-5xl text-orange-500"></i><p class="mt-2">HTML5</p></div>
            <div><i class="fa-brands fa-css3-alt text-5xl text-blue-500"></i><p class="mt-2">CSS3</p></div>
            <div><i class="fa-brands fa-js text-5xl text-yellow-400"></i><p class="mt-2">JavaScript</p></div>
            <div><i class="fa-brands fa-vuejs text-5xl text-emerald-400"></i><p class="mt-2">Vue.js</p></div>
        </div>
    </section>

    <footer id="contact" class="text-center py-10 mt-10 border-t border-slate-800">
        <h3 class="text-2xl font-bold mb-4">متحمس لبدء مشروعك؟</h3>
        <a href="mailto:alqrnwymhmd-sketch@gmail.com" class="text-sky-400 text-lg">alqrnwymhmd-sketch@gmail.com</a>
        <p class="text-slate-500 text-sm mt-8">© 2026 محمد حسن منصور. كل الحقوق محفوظة.</p>
    </footer>
</body>
</html>
