<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Profil & Portofolio | Ginsa Tomesi</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-900 dark:text-slate-100 transition-colors duration-300 font-sans">

    <!-- Navbar -->
    <nav class="sticky top-0 z-50 backdrop-blur-md bg-white/80 dark:bg-slate-900/80 border-b border-slate-200 dark:border-slate-800">
        <div class="max-w-4xl mx-auto px-6 py-4 flex justify-between items-center">
            <a href="#" class="font-bold text-xl tracking-tight text-indigo-600 dark:text-indigo-400">
                &lt;Ginsa Tomesi&gt;
            </a>
            <div class="flex items-center space-x-6 text-sm font-medium">
                <a href="#tentang" class="hover:text-indigo-600 dark:hover:text-indigo-400 transition">Tentang</a>
                <a href="#keahlian" class="hover:text-indigo-600 dark:hover:text-indigo-400 transition">Keahlian</a>
                <a href="#proyek" class="hover:text-indigo-600 dark:hover:text-indigo-400 transition">Proyek</a>
                <!-- Tombol Dark Mode -->
                <button id="theme-toggle" aria-label="Toggle Dark Mode" class="p-2 rounded-lg bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:ring-2 ring-indigo-500 transition">
                    <i id="theme-icon" class="fas fa-moon"></i>
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="max-w-4xl mx-auto px-6 py-20 text-center md:text-left flex flex-col md:flex-row items-center gap-10">
        <div class="relative">
            <!-- Ganti src dengan URL foto profil Anda atau path file lokal (misal: img/foto.jpg) -->
            <img src="https://ui-avatars.com/api/?name=Nama+Anda&size=200&background=4f46e5&color=fff" 
                 alt="Foto Profil" 
                 class="w-40 h-40 rounded-full object-cover shadow-xl ring-4 ring-indigo-500/30">
            <span class="absolute bottom-2 right-2 w-4 h-4 bg-emerald-500 border-2 border-white dark:border-slate-900 rounded-full" title="Available"></span>
        </div>
        <div class="flex-1">
            <p class="text-indigo-600 dark:text-indigo-400 font-semibold text-sm uppercase tracking-wider mb-2">Halo, saya</p>
            <h1 class="text-4xl md:text-5xl font-bold tracking-tight mb-3">Ginsa Tomesi</h1>
            <h2 class="text-lg md:text-xl text-slate-600 dark:text-slate-400 font-medium mb-6">
                Software Developer • Network & Security Enthusiast
            </h2>
            <p class="text-slate-600 dark:text-slate-300 leading-relaxed mb-8 max-w-2xl">
                Membangun solusi digital yang efisien, aman, dan mudah digunakan. Tertarik pada pengembangan web, arsitektur jaringan, serta analisis sistem.
            </p>
            <!-- Social Links -->
            <div class="flex flex-wrap justify-center md:justify-start gap-4">
                <a href="https://github.com/username-anda" target="_blank" class="px-5 py-2.5 rounded-lg bg-slate-900 dark:bg-white text-white dark:text-slate-900 font-medium text-sm hover:opacity-90 transition flex items-center gap-2">
                    <i class="fab fa-github text-lg"></i> GitHub
                </a>
                <a href="https://linkedin.com/in/username-anda" target="_blank" class="px-5 py-2.5 rounded-lg bg-indigo-600 text-white font-medium text-sm hover:bg-indigo-700 transition flex items-center gap-2">
                    <i class="fab fa-linkedin text-lg"></i> LinkedIn
                </a>
                <a href="mailto:email@anda.com" class="px-5 py-2.5 rounded-lg border border-slate-300 dark:border-slate-700 font-medium text-sm hover:bg-slate-100 dark:hover:bg-slate-800 transition flex items-center gap-2">
                    <i class="fas fa-envelope"></i> Email
                </a>
            </div>
        </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 space-y-24 pb-24">

        <!-- Tentang Saya -->
        <section id="tentang" class="scroll-mt-24">
            <h3 class="text-2xl font-bold mb-6 flex items-center gap-3">
                <span class="w-8 h-1 bg-indigo-600 rounded-full"></span> Tentang Saya
            </h3>
            <div class="bg-white dark:bg-slate-800/50 p-6 md:p-8 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-4 text-slate-600 dark:text-slate-300 leading-relaxed">
                <p>
                    Tuliskan ringkasan singkat mengenai latar belakang pendidikan, pengalaman profesional, atau fokus utama Anda saat ini. Bagian ini membantu pengunjung memahami nilai dan keahlian yang Anda bawa.
                </p>
                <p>
                    Di luar pekerjaan utama, saya senang mengeksplorasi teknologi baru, berkontribusi pada proyek *open-source*, serta mempelajari desain visual dan tata kelola sistem informasi.
                </p>
            </div>
        </section>

        <!-- Keahlian / Tech Stack -->
        <section id="keahlian" class="scroll-mt-24">
            <h3 class="text-2xl font-bold mb-6 flex items-center gap-3">
                <span class="w-8 h-1 bg-indigo-600 rounded-full"></span> Keahlian & Teknologi
            </h3>
            <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4">
                <div class="p-4 rounded-xl bg-white dark:bg-slate-800/50 border border-slate-200 dark:border-slate-800 flex items-center gap-3">
                    <i class="fab fa-html5 text-orange-500 text-2xl"></i>
                    <span class="font-medium text-sm">HTML & CSS</span>
                </div>
                <div class="p-4 rounded-xl bg-white dark:bg-slate-800/50 border border-slate-200 dark:border-slate-800 flex items-center gap-3">
                    <i class="fab fa-js text-yellow-400 text-2xl"></i>
                    <span class="font-medium text-sm">JavaScript</span>
                </div>
                <div class="p-4 rounded-xl bg-white dark:bg-slate-800/50 border border-slate-200 dark:border-slate-800 flex items-center gap-3">
                    <i class="fab fa-python text-blue-500 text-2xl"></i>
                    <span class="font-medium text-sm">Python</span>
                </div>
                <div class="p-4 rounded-xl bg-white dark:bg-slate-800/50 border border-slate-200 dark:border-slate-800 flex items-center gap-3">
                    <i class="fas fa-network-wired text-emerald-500 text-2xl"></i>
                    <span class="font-medium text-sm">Networking</span>
                </div>
                <div class="p-4 rounded-xl bg-white dark:bg-slate-800/50 border border-slate-200 dark:border-slate-800 flex items-center gap-3">
                    <i class="fas fa-shield-halved text-indigo-500 text-2xl"></i>
                    <span class="font-medium text-sm">Cyber Forensics</span>
                </div>
                <div class="p-4 rounded-xl bg-white dark:bg-slate-800/50 border border-slate-200 dark:border-slate-800 flex items-center gap-3">
                    <i class="fab fa-git-alt text-red-500 text-2xl"></i>
                    <span class="font-medium text-sm">Git & GitHub</span>
                </div>
            </div>
        </section>

        <!-- Proyek Pilihan -->
        <section id="proyek" class="scroll-mt-24">
            <h3 class="text-2xl font-bold mb-6 flex items-center gap-3">
                <span class="w-8 h-1 bg-indigo-600 rounded-full"></span> Proyek Pilihan
            </h3>
            <div class="grid md:grid-cols-2 gap-6">
                
                <!-- Card Proyek 1 -->
                <article class="group p-6 rounded-2xl bg-white dark:bg-slate-800/50 border border-slate-200 dark:border-slate-800 hover:border-indigo-500 dark:hover:border-indigo-500 transition flex flex-col justify-between">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="p-3 rounded-lg bg-indigo-50 dark:bg-indigo-900/30 text-indigo-600 dark:text-indigo-400">
                                <i class="fas fa-folder-open text-xl"></i>
                            </div>
                            <a href="https://github.com/username-anda/nama-repo-1" target="_blank" class="text-slate-400 hover:text-indigo-600 dark:hover:text-indigo-400 transition">
                                <i class="fas fa-external-link-alt"></i>
                            </a>
                        </div>
                        <h4 class="text-lg font-bold mb-2 group-hover:text-indigo-600 dark:group-hover:text-indigo-400 transition">Nama Proyek Pertama</h4>
                        <p class="text-sm text-slate-600 dark:text-slate-400 mb-4 leading-relaxed">
                            Deskripsi singkat tentang apa yang dilakukan proyek ini, masalah apa yang diselesaikan, dan fitur utamanya.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 text-xs font-medium text-slate-500 dark:text-slate-400">
                        <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-800">Python</span>
                        <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-800">Automation</span>
                    </div>
                </article>

                <!-- Card Proyek 2 -->
                <article class="group p-6 rounded-2xl bg-white dark:bg-slate-800/50 border border-slate-200 dark:border-slate-800 hover:border-indigo-500 dark:hover:border-indigo-500 transition flex flex-col justify-between">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="p-3 rounded-lg bg-indigo-50 dark:bg-indigo-900/30 text-indigo-600 dark:text-indigo-400">
                                <i class="fas fa-code text-xl"></i>
                            </div>
                            <a href="https://github.com/username-anda/nama-repo-2" target="_blank" class="text-slate-400 hover:text-indigo-600 dark:hover:text-indigo-400 transition">
                                <i class="fas fa-external-link-alt"></i>
                            </a>
                        </div>
                        <h4 class="text-lg font-bold mb-2 group-hover:text-indigo-600 dark:group-hover:text-indigo-400 transition">Nama Proyek Kedua</h4>
                        <p class="text-sm text-slate-600 dark:text-slate-400 mb-4 leading-relaxed">
                            Aplikasi web statis atau alat bantu analisis jaringan yang di-host langsung melalui repositori GitHub.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 text-xs font-medium text-slate-500 dark:text-slate-400">
                        <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-800">HTML/JS</span>
                        <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-800">Tailwind</span>
                    </div>
                </article>

            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 dark:border-slate-800 py-8 text-center text-sm text-slate-500 dark:text-slate-400">
        <p>&copy; <span id="year"></span> Nama Anda. Dibuat dengan HTML & Tailwind CSS di GitHub Pages.</p>
    </footer>

    <!-- Script Interaktivitas -->
    <script>
        // Set tahun otomatis
        document.getElementById('year').textContent = new Date().getFullYear();

        // Dark Mode Toggle
        const themeToggle = document.getElementById('theme-toggle');
        const themeIcon = document.getElementById('theme-icon');
        const html = document.documentElement;

        // Cek preferensi sistem atau localStorage
        if (localStorage.theme === 'dark' || (!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
            html.classList.add('dark');
            themeIcon.classList.replace('fa-moon', 'fa-sun');
        }

        themeToggle.addEventListener('click', () => {
            html.classList.toggle('dark');
            if (html.classList.contains('dark')) {
                localStorage.theme = 'dark';
                themeIcon.classList.replace('fa-moon', 'fa-sun');
            } else {
                localStorage.theme = 'light';
                themeIcon.classList.replace('fa-sun', 'fa-moon');
            }
        });
    </script>
</body>
</html>
