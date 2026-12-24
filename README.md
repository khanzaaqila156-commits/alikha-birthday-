```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday, Alikha! 🎀</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Playfair Display, Dancing Script, Quicksand -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,400&family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        /* Kustomisasi Warna & Font Tema Coquette Butter Yellow, Baby Blue, Ivory */
        :root {
            --butter-light: #FFF8D6;
            --butter: #FFF3B0;
            --butter-deep: #FBE7A1;
            --butter-accent: #E8C96A;
            --blue-light: #EBF5FC;
            --blue: #CFE8F7;
            --blue-deep: #A9D6F5;
            --blue-accent: #6EB0DE;
            --ivory: #FFFDF7;
            --text-soft: #5B6B7A;
            --text-dark: #3B4C5E;
        }

        body {
            font-family: 'Quicksand', sans-serif;
            background-color: var(--ivory);
            color: var(--text-dark);
            overflow-x: hidden;
            /* Motif polkadot & kotak gingham sangat lembut tanpa pink */
            background-image: 
                radial-gradient(var(--blue) 1.5px, transparent 1.5px),
                radial-gradient(var(--butter-deep) 1.5px, var(--ivory) 1.5px);
            background-size: 36px 36px;
            background-position: 0 0, 18px 18px;
        }

        .font-serif-title {
            font-family: 'Playfair Display', serif;
        }

        .font-script {
            font-family: 'Dancing Script', cursive;
        }

        /* Renda / Scalloped Border */
        .lace-border {
            position: relative;
            background: #FFFFFF;
            border: 2px dashed var(--blue-deep);
            box-shadow: 0 12px 30px -10px rgba(110, 176, 222, 0.25), 0 4px 12px -4px rgba(232, 201, 106, 0.2);
        }

        .lace-frame {
            background-image: radial-gradient(circle at 10px 0, transparent 6px, #FFFFFF 6.5px);
            background-size: 20px 10px;
            background-repeat: repeat-x;
        }

        /* Animasi Mengambang Halus */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-8px) rotate(2deg); }
        }
        .animate-float {
            animation: floatSlow 4s ease-in-out infinite;
        }

        @keyframes floatReverse {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-6px) rotate(-2deg); }
        }
        .animate-float-reverse {
            animation: floatReverse 4.5s ease-in-out infinite;
        }

        /* Animasi Api Lilin */
        @keyframes flicker {
            0%, 100% { transform: scale(1) rotate(-1deg); opacity: 1; }
            25% { transform: scale(1.08, 0.94) rotate(2deg); opacity: 0.95; }
            50% { transform: scale(0.95, 1.06) rotate(-2deg); opacity: 1; }
            75% { transform: scale(1.04, 0.97) rotate(1deg); opacity: 0.9; }
        }
        .candle-flame {
            transform-origin: center bottom;
            animation: flicker 0.9s infinite ease-in-out;
            transition: opacity 0.3s ease, transform 0.3s ease;
        }
        .candle-flame.out {
            opacity: 0;
            transform: scale(0) translateY(-10px);
            animation: none;
        }

        /* Animasi Asap saat lilin ditiup */
        @keyframes smokeRise {
            0% { transform: translateY(0) scale(0.6); opacity: 0.8; }
            100% { transform: translateY(-28px) scale(1.8); opacity: 0; }
        }
        .smoke {
            opacity: 0;
        }
        .smoke.active {
            animation: smokeRise 1.2s ease-out forwards;
        }

        /* Amplop Pembuka */
        .envelope-flap {
            transition: transform 0.7s cubic-bezier(0.4, 0, 0.2, 1);
            transform-origin: top center;
        }
        .envelope-open .envelope-flap {
            transform: rotateX(180deg);
        }

        /* Transisi Fade */
        .fade-in-up {
            animation: fadeInUp 0.9s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(24px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Canvas Konfeti */
        #confetti-canvas {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 40;
        }

        /* Custom Scrollbar Lembut */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--ivory);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--blue-deep);
            border-radius: 99px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: var(--blue-accent);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center relative">

    <!-- Canvas untuk animasi konfeti, pita, dan bintang -->
    <canvas id="confetti-canvas"></canvas>

    <!-- Dekorasi Pita & Bintang Latar Belakang (Hanya Butter Yellow, Baby Blue, White) -->
    <div class="fixed top-6 left-4 sm:left-10 pointer-events-none opacity-80 animate-float z-0">
        <svg width="56" height="40" viewBox="0 0 80 56" fill="none">
            <path d="M40 28C28 10 8 8 6 22C4 36 22 40 40 28Z" fill="#CFE8F7" stroke="#6EB0DE" stroke-width="2"/>
            <path d="M40 28C52 10 72 8 74 22C76 36 58 40 40 28Z" fill="#CFE8F7" stroke="#6EB0DE" stroke-width="2"/>
            <path d="M36 30L22 52L32 48L40 32" fill="#A9D6F5" stroke="#6EB0DE" stroke-width="2" stroke-linejoin="round"/>
            <path d="M44 30L58 52L48 48L40 32" fill="#A9D6F5" stroke="#6EB0DE" stroke-width="2" stroke-linejoin="round"/>
            <circle cx="40" cy="28" r="7" fill="#FFF3B0" stroke="#E8C96A" stroke-width="2"/>
        </svg>
    </div>

    <div class="fixed bottom-10 right-4 sm:right-12 pointer-events-none opacity-85 animate-float-reverse z-0">
        <svg width="64" height="44" viewBox="0 0 80 56" fill="none">
            <path d="M40 28C28 10 8 8 6 22C4 36 22 40 40 28Z" fill="#FFF3B0" stroke="#E8C96A" stroke-width="2"/>
            <path d="M40 28C52 10 72 8 74 22C76 36 58 40 40 28Z" fill="#FFF3B0" stroke="#E8C96A" stroke-width="2"/>
            <path d="M36 30L22 52L32 48L40 32" fill="#FBE7A1" stroke="#E8C96A" stroke-width="2" stroke-linejoin="round"/>
            <path d="M44 30L58 52L48 48L40 32" fill="#FBE7A1" stroke="#E8C96A" stroke-width="2" stroke-linejoin="round"/>
            <circle cx="40" cy="28" r="7" fill="#CFE8F7" stroke="#6EB0DE" stroke-width="2"/>
        </svg>
    </div>

    <!-- ==========================================
         1. HALAMAN PEMBUKA: AMPLOP COQUETTE
    =========================================== -->
    <div id="intro-screen" class="w-full min-h-screen flex flex-col items-center justify-center p-4 sm:p-6 z-20 transition-opacity duration-700">
        <div class="text-center mb-6">
            <span class="inline-block px-4 py-1.5 rounded-full bg-[#FFF3B0] border border-[#E8C96A] text-[#5B6B7A] text-xs font-bold tracking-widest uppercase shadow-sm mb-3">
                ✨ Ada Surat Spesial ✨
            </span>
            <h1 class="font-script text-4xl sm:text-5xl text-[#3B4C5E] drop-shadow-sm">
                For Alikha
            </h1>
        </div>

        <!-- Amplop Interaktif -->
        <div id="envelope-wrapper" class="relative w-full max-w-[340px] sm:max-w-[380px] aspect-[4/3] cursor-pointer group" onclick="openEnvelope()">
            <!-- Bayangan bawah -->
            <div class="absolute -bottom-4 left-1/2 -translate-x-1/2 w-4/5 h-5 bg-[#A9D6F5]/40 rounded-full blur-md transition-all group-hover:w-3/4"></div>
            
            <!-- Badan Amplop -->
            <div id="envelope-body" class="relative w-full h-full bg-[#FFFFFF] rounded-2xl border-2 border-[#A9D6F5] shadow-xl overflow-hidden flex flex-col items-center justify-end p-6 transition-transform duration-300 group-hover:-translate-y-1">
                
                <!-- Aksen Renda di dalam -->
                <div class="absolute inset-2 rounded-xl border border-dashed border-[#E8C96A] pointer-events-none"></div>

                <!-- Segitiga Bawah Amplop -->
                <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 380 285" preserveAspectRatio="none">
                    <path d="M0 0 L190 155 L380 0 L380 285 L0 285 Z" fill="#FFFDF7" stroke="#CFE8F7" stroke-width="2"/>
                    <path d="M0 285 L190 140 L380 285 Z" fill="#EBF5FC" stroke="#A9D6F5" stroke-width="2"/>
                </svg>

                <!-- Tutup Amplop Atas -->
                <div class="envelope-flap absolute top-0 left-0 w-full h-[58%] z-10 pointer-events-none">
                    <svg class="w-full h-full drop-shadow-sm" viewBox="0 0 380 165" preserveAspectRatio="none">
                        <path d="M0 0 L190 155 L380 0 Z" fill="#FFF8D6" stroke="#E8C96A" stroke-width="2"/>
                    </svg>
                </div>

                <!-- Pita Coquette Baby Blue & Butter Yellow di Tengah -->
                <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 z-20 flex flex-col items-center transition-transform duration-300 group-hover:scale-110">
                    <svg width="110" height="76" viewBox="0 0 110 76" fill="none" class="drop-shadow-md">
                        <!-- Tali pita kiri & kanan -->
                        <path d="M52 38C46 52 36 66 26 70L36 62L46 66L54 42" fill="#A9D6F5" stroke="#6EB0DE" stroke-width="2" stroke-linejoin="round"/>
                        <path d="M58 38C64 52 74 66 84 70L74 62L64 66L56 42" fill="#A9D6F5" stroke="#6EB0DE" stroke-width="2" stroke-linejoin="round"/>
                        <!-- Kuping pita kiri -->
                        <path d="M55 34C38 10 8 8 6 28C4 46 30 48 55 34Z" fill="#CFE8F7" stroke="#6EB0DE" stroke-width="2.5"/>
                        <path d="M44 31C32 19 16 20 15 29C14 37 28 38 44 31Z" fill="#EBF5FC"/>
                        <!-- Kuping pita kanan -->
                        <path d="M55 34C72 10 102 8 104 28C106 46 80 48 55 34Z" fill="#CFE8F7" stroke="#6EB0DE" stroke-width="2.5"/>
                        <path d="M66 31C78 19 94 20 95 29C96 37 82 38 66 31Z" fill="#EBF5FC"/>
                        <!-- Simpul tengah -->
                        <ellipse cx="55" cy="34" rx="11" ry="9" fill="#FFF3B0" stroke="#E8C96A" stroke-width="2.5"/>
                        <circle cx="52" cy="31" r="2.5" fill="#FFFFFF" opacity="0.8"/>
                    </svg>
                </div>

                <!-- Label Bawah -->
                <div class="relative z-10 bg-white/90 px-4 py-1.5 rounded-full border border-[#CFE8F7] shadow-sm mt-auto">
                    <p class="text-xs font-semibold text-[#5B6B7A] flex items-center gap-1.5">
                        <span>🎀</span> Klik pita untuk membuka
                    </p>
                </div>
            </div>
        </div>
    </div>

    <!-- ==========================================
         2. HALAMAN UTAMA: KARTU UCAPAN ALIKHA
    =========================================== -->
    <main id="main-content" class="hidden w-full max-w-2xl mx-auto px-4 py-8 sm:py-12 z-10">
        
        <!-- Bar Tombol Aksi Atas (Edit & Salin Link) -->
        <div class="flex flex-wrap items-center justify-between gap-3 mb-6 fade-in-up">
            <button onclick="replayIntro()" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-full bg-white/90 border border-[#CFE8F7] text-[#5B6B7A] text-xs font-semibold shadow-sm hover:bg-[#EBF5FC] transition cursor-pointer">
                <span>✉️</span> Tutup Amplop
            </button>

            <div class="flex items-center gap-2">
                <button onclick="openEditModal()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-full bg-[#FFF3B0] border border-[#E8C96A] text-[#3B4C5E] text-xs font-bold shadow-sm hover:bg-[#FBE7A1] transition cursor-pointer">
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M16.862 4.487l1.687-1.688a1.875 1.875 0 112.652 2.652L6.832 19.82a4.5 4.5 0 01-1.897 1.13l-2.685.8.8-2.685a4.5 4.5 0 011.13-1.897L16.863 4.487z"/>
                    </svg>
                    Edit Ucapan
                </button>
                <button onclick="copyShareLink()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-full bg-[#CFE8F7] border border-[#6EB0DE] text-[#3B4C5E] text-xs font-bold shadow-sm hover:bg-[#A9D6F5] transition cursor-pointer">
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M13.19 8.688a4.5 4.5 0 011.242 7.244l-4.5 4.5a4.5 4.5 0 01-6.364-6.364l1.757-1.757m13.35-.622l1.757-1.757a4.5 4.5 0 00-6.364-6.364l-4.5 4.5a4.5 4.5 0 001.242 7.244"/>
                    </svg>
                    Salin Link Ucapan
                </button>
            </div>
        </div>

        <!-- KARTU UTAMA BER-RENDA -->
        <div class="lace-border rounded-[2rem] p-6 sm:p-10 relative fade-in-up">
            
            <!-- Pita Hiasan di Atas Kartu -->
            <div class="flex justify-center -mt-12 sm:-mt-14 mb-4">
                <svg width="96" height="62" viewBox="0 0 110 76" fill="none" class="drop-shadow-md">
                    <path d="M52 38C46 52 36 66 26 70L36 62L46 66L54 42" fill="#FBE7A1" stroke="#E8C96A" stroke-width="2" stroke-linejoin="round"/>
                    <path d="M58 38C64 52 74 66 84 70L74 62L64 66L56 42" fill="#FBE7A1" stroke="#E8C96A" stroke-width="2" stroke-linejoin="round"/>
                    <path d="M55 34C38 10 8 8 6 28C4 46 30 48 55 34Z" fill="#FFF3B0" stroke="#E8C96A" stroke-width="2.5"/>
                    <path d="M55 34C72 10 102 8 104 28C106 46 80 48 55 34Z" fill="#FFF3B0" stroke="#E8C96A" stroke-width="2.5"/>
                    <ellipse cx="55" cy="34" rx="11" ry="9" fill="#CFE8F7" stroke="#6EB0DE" stroke-width="2.5"/>
                </svg>
            </div>

            <!-- Header Ucapan -->
            <div class="text-center mb-8">
                <p id="display-subtitle" class="text-xs font-bold tracking-[0.2em] uppercase text-[#6EB0DE] mb-2">
                    Special Birthday Letter
                </p>
                <h1 id="display-title" class="font-serif-title text-3xl sm:text-4xl font-bold text-[#3B4C5E] leading-tight">
                    Happy Birthday, Alikha!
                </h1>
                <div class="flex items-center justify-center gap-3 mt-3">
                    <span class="h-[1px] w-12 bg-[#A9D6F5]"></span>
                    <span class="text-[#E8C96A] text-sm">✦</span>
                    <span class="h-[1px] w-12 bg-[#A9D6F5]"></span>
                </div>
            </div>

            <!-- Grid Polaroid & Kue Mini -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 mb-8 items-center">
                
                <!-- Bingkai Foto Polaroid Opsional -->
                <div class="flex justify-center">
                    <div class="bg-white p-3 pb-7 rounded-xl shadow-md border border-[#EBF5FC] -rotate-2 hover:rotate-0 transition-transform duration-300 w-full max-w-[240px]">
                        <div class="relative aspect-square rounded-lg overflow-hidden bg-[#EBF5FC] border border-dashed border-[#A9D6F5] flex items-center justify-center group">
                            <img id="polaroid-img" src="" alt="Foto Alikha" class="hidden w-full h-full object-cover">
                            <div id="polaroid-placeholder" class="text-center p-4">
                                <svg class="w-12 h-12 mx-auto text-[#A9D6F5] mb-2" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 15.75l5.159-5.159a2.25 2.25 0 013.182 0l5.159 5.159m-1.5-1.5l1.409-1.409a2.25 2.25 0 013.182 0l2.909 2.909m-18 3.75h16.5a1.5 1.5 0 001.5-1.5V6a1.5 1.5 0 00-1.5-1.5H3.75A1.5 1.5 0 002.25 6v12a1.5 1.5 0 001.5 1.5zm10.5-11.25h.008v.008h-.008V8.25zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z"/>
                                </svg>
                                <p class="text-[11px] font-semibold text-[#5B6B7A]">Klik untuk ganti foto</p>
                            </div>
                            <label for="photo-upload" class="absolute inset-0 bg-[#3B4C5E]/0 group-hover:bg-[#3B4C5E]/20 transition flex items-center justify-center cursor-pointer">
                                <span class="opacity-0 group-hover:opacity-100 bg-white/95 text-[#3B4C5E] text-[11px] font-bold px-3 py-1 rounded-full shadow transition">
                                    📷 Ganti Foto
                                </span>
                            </label>
                            <input id="photo-upload" type="file" accept="image/*" class="hidden" onchange="handlePhotoUpload(event)">
                        </div>
                        <p id="polaroid-caption" class="font-script text-xl text-center text-[#5B6B7A] mt-3">
                            Sweetest Alikha ♡
                        </p>
                    </div>
                </div>

                <!-- Kue Ulang Tahun Mini Interaktif (Klik Lilin untuk Tiup) -->
                <div class="flex flex-col items-center justify-center bg-[#FFFDF7] rounded-2xl p-5 border border-[#FFF3B0] shadow-inner">
                    <div id="cake-container" class="cursor-pointer select-none relative" onclick="blowCandle()" title="Klik untuk meniup lilin!">
                        <svg width="160" height="150" viewBox="0 0 160 150" fill="none">
                            <!-- Piring -->
                            <ellipse cx="80" cy="132" rx="68" ry="12" fill="#EBF5FC" stroke="#A9D6F5" stroke-width="2"/>
                            <!-- Lapisan Bawah Kue (Butter Yellow) -->
                            <rect x="26" y="88" width="108" height="40" rx="12" fill="#FFF3B0" stroke="#E8C96A" stroke-width="2"/>
                            <!-- Lapisan Atas Kue (Baby Blue) -->
                            <rect x="40" y="58" width="80" height="34" rx="10" fill="#CFE8F7" stroke="#6EB0DE" stroke-width="2"/>
                            <!-- Krim Putih Meleleh -->
                            <path d="M40 68 Q50 82 60 68 Q70 82 80 68 Q90 82 100 68 Q110 82 120 68 L120 60 Q120 56 114 56 L46 56 Q40 56 40 60 Z" fill="#FFFFFF" stroke="#A9D6F5" stroke-width="1.5"/>
                            <!-- Pita Mini di Kue -->
                            <path d="M80 108C74 102 64 102 64 108C64 114 74 114 80 108Z" fill="#CFE8F7" stroke="#6EB0DE" stroke-width="1.5"/>
                            <path d="M80 108C86 102 96 102 96 108C96 114 86 114 80 108Z" fill="#CFE8F7" stroke="#6EB0DE" stroke-width="1.5"/>
                            <circle cx="80" cy="108" r="3" fill="#FFFFFF" stroke="#6EB0DE" stroke-width="1.5"/>
                            <!-- Lilin -->
                            <rect x="75" y="30" width="10" height="28" rx="4" fill="#FFFFFF" stroke="#E8C96A" stroke-width="1.8"/>
                            <line x1="75" y1="38" x2="85" y2="43" stroke="#A9D6F5" stroke-width="2"/>
                            <line x1="75" y1="47" x2="85" y2="52" stroke="#FFF3B0" stroke-width="2"/>
                   