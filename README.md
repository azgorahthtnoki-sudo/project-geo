<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
    <title>ATLAS NUSANTARA — Ensiklopedia Geografi & Penginderaan Jauh Indonesia | by: Azril</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Leaflet CSS & JS (Peta Satelit Interaktif) -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" crossorigin="" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" crossorigin=""></script>
    <!-- Google Fonts: Plus Jakarta Sans & JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        mono: ['"JetBrains Mono"', 'monospace'],
                    },
                    colors: {
                        nusantara: {
                            teal: '#0F3D3E',
                            emerald: '#1E6F5C',
                            mint: '#289672',
                            gold: '#D97706',
                            mist: '#F4F7F6',
                            dark: '#0B131E',
                            cardDark: '#131F2E'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        html, body { max-width: 100vw; overflow-x: hidden; font-family: 'Plus Jakarta Sans', sans-serif; }
        .leaflet-container { font-family: 'Plus Jakarta Sans', sans-serif; z-index: 10; }
        /* Filter Spektral Penginderaan Jauh */
        .spectral-rgb { filter: none; }
        .spectral-ndvi { filter: hue-rotate(65deg) saturate(210%) contrast(115%); }
        .spectral-thermal { filter: invert(90%) hue-rotate(180deg) saturate(260%) contrast(125%); }
        .spectral-bathymetry { filter: hue-rotate(195deg) saturate(185%) brightness(92%) contrast(120%); }
        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: rgba(15, 61, 62, 0.35); border-radius: 9999px; }
        .dark ::-webkit-scrollbar-thumb { background: rgba(45, 212, 191, 0.35); }
        @media print {
            .no-print { display: none !important; }
            body { background: white !important; color: black !important; }
        }
    </style>
</head>
<body class="bg-nusantara-mist text-slate-800 dark:bg-nusantara-dark dark:text-slate-100 transition-colors duration-300 antialiased selection:bg-teal-600 selection:text-white overflow-x-hidden">

    <!-- =====================================================================
         NAVBAR UTAMA & PENCARIAN GLOBAL (RESPONSIF PENUH DI HP & DESKTOP)
         ===================================================================== -->
    <header class="sticky top-0 z-40 w-full bg-white/95 dark:bg-nusantara-cardDark/95 backdrop-blur-md border-b border-slate-200/80 dark:border-slate-800 shadow-sm no-print">
        <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8 py-2 sm:py-0">
            <div class="flex flex-wrap sm:flex-nowrap items-center justify-between sm:h-16 gap-2">
                <!-- Brand & Identitas Kreator -->
                <a href="#beranda" class="flex items-center gap-2 shrink-0 group">
                    <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-gradient-to-br from-teal-800 to-emerald-600 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition">
                        <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                    </div>
                    <div>
                        <div class="flex items-center gap-1.5">
                            <span class="font-extrabold text-sm sm:text-lg tracking-tight text-teal-950 dark:text-white">ATLAS NUSANTARA</span>
                            <span class="px-1.5 py-0.5 text-[9px] sm:text-[10px] font-bold uppercase tracking-wider rounded-full bg-amber-100 text-amber-800 dark:bg-amber-900/50 dark:text-amber-300 border border-amber-300/60">by: Azril</span>
                        </div>
                        <p class="text-[11px] text-slate-500 dark:text-slate-400 hidden md:block">Portal Geospasial & Ensiklopedia Bumi Indonesia</p>
                    </div>
                </a>

                <!-- Tombol Aksi Kanan (Rapi & Tidak Melebar di HP) -->
                <div class="flex items-center gap-1.5 sm:gap-2 sm:order-3">
                    <nav class="hidden xl:flex items-center gap-1 text-xs font-semibold mr-1">
                        <a href="#satelit" class="px-2.5 py-2 rounded-lg hover:bg-teal-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 transition">Peta Satelit</a>
                        <a href="#provinsi" class="px-2.5 py-2 rounded-lg hover:bg-teal-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 transition">38 Provinsi</a>
                        <a href="#biodiversitas" class="px-2.5 py-2 rounded-lg hover:bg-teal-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 transition">Flora & Fauna</a>
                        <a href="#sda-wilayah" class="px-2.5 py-2 rounded-lg hover:bg-teal-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 transition">Sumber Daya</a>
                        <a href="#adat-nusantara" class="px-2.5 py-2 rounded-lg hover:bg-teal-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 transition">Adat Istiadat</a>
                        <a href="#ensiklopedia" class="px-2.5 py-2 rounded-lg hover:bg-teal-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 transition">470 Topik</a>
                        <a href="#lab" class="px-2.5 py-2 rounded-lg hover:bg-teal-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 transition">Game & Kuis</a>
                    </nav>

                    <!-- Tombol Bandingkan Provinsi -->
                    <button onclick="openCompareModal()" class="p-2 rounded-xl bg-teal-50 dark:bg-slate-800 text-teal-800 dark:text-teal-300 hover:bg-teal-100 transition text-xs font-bold flex items-center gap-1" title="Bandingkan Wilayah">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"/></svg>
                        <span id="compareCountBadge" class="px-1.5 py-0.5 text-[10px] rounded-full bg-teal-700 text-white">0</span>
                    </button>

                    <!-- Tombol Masuk dengan NISN -->
                    <button onclick="openNisnModal()" id="nisnNavBtn" class="px-2.5 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-teal-950 font-extrabold text-[11px] sm:text-xs flex items-center gap-1 shadow-sm transition shrink-0" title="Masuk / Cek Profil NISN">
                        <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H5a2 2 0 00-2 2v9a2 2 0 002 2h14a2 2 0 002-2V8a2 2 0 00-2-2h-5m-4 0V5a2 2 0 114 0v1m-4 0a2 2 0 104 0m-5 8a2 2 0 100-4 2 2 0 000 4zm0 0c1.306 0 2.417.835 2.83 2M9 14a3.001 3.001 0 00-2.83 2M15 11h3m-3 4h2"/></svg>
                        <span id="nisnNavLabel" class="max-w-[85px] sm:max-w-none truncate">Masuk NISN</span>
                    </button>

                    <!-- Tombol Pemutar Musik Nusantara -->
                    <button onclick="toggleMusicDrawer()" id="musicNavBtn" class="p-2 sm:px-3 sm:py-2 rounded-xl bg-emerald-100 dark:bg-emerald-950 text-emerald-800 dark:text-emerald-300 hover:bg-emerald-200 transition text-xs font-extrabold flex items-center gap-1" title="Putar Musik Nusantara">
                        <span>🎵</span>
                        <span class="hidden md:inline" id="musicNavLabel">Musik</span>
                    </button>

                    <!-- Tombol Mode Presentasi Kelas -->
                    <button onclick="togglePresentationMode()" id="presentationBtn" class="hidden sm:inline-flex p-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-teal-300 hover:bg-slate-200 transition text-xs font-bold" title="Mode Presentasi Layar Penuh">
                        🖥️
                    </button>

                    <!-- Tombol Tema Terang / Gelap -->
                    <button onclick="toggleTheme()" id="themeToggleBtn" class="p-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-amber-300 hover:bg-slate-200 transition" title="Ganti Mode Tampilan">
                        <svg id="sunIcon" class="w-4 h-4 hidden dark:block" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/></svg>
                        <svg id="moonIcon" class="w-4 h-4 block dark:hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/></svg>
                    </button>
                </div>

                <!-- Global Search Bar (Baris Kedua Penuh di HP, Tengah di Desktop) -->
                <div class="relative w-full sm:flex-1 sm:max-w-md sm:order-2">
                    <div class="relative">
                        <input id="globalSearchInput" type="text" placeholder="Cari 38 provinsi, kota, gunung, atau 470 topik..." 
                            class="w-full pl-9 pr-4 py-1.5 sm:py-2 text-xs sm:text-sm rounded-xl bg-slate-100 dark:bg-slate-800/90 border border-slate-200 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-teal-600 transition"
                            oninput="handleGlobalSearch(this.value)" onfocus="handleGlobalSearch(this.value)">
                        <svg class="w-4 h-4 text-slate-400 absolute left-3 top-2 sm:top-2.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                        </svg>
                    </div>
                    <!-- Dropdown Hasil Pencarian Real-Time -->
                    <div id="globalSearchDropdown" class="hidden absolute left-0 right-0 mt-2 bg-white dark:bg-nusantara-cardDark rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-700 max-h-96 overflow-y-auto z-50 p-2"></div>
                </div>
            </div>
        </div>
    </header>

    <!-- =====================================================================
         BILAH IDENTITAS DATA DIRI SISWA AKTIF & TOMBOL KELUAR (NISN SESSION BAR)
         ===================================================================== -->
    <div id="studentSessionBar" class="hidden bg-teal-950 text-teal-100 border-b border-teal-800/80 no-print">
        <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8 py-2.5 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div class="flex items-center gap-2.5 text-xs">
                <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 shrink-0"></span>
                <div id="studentSessionInfo" class="leading-snug">
                    Selamat Datang!
                </div>
            </div>
            <div class="flex items-center gap-2 shrink-0">
                <button onclick="openWelcomeProfileInteraction()" class="px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white text-[11px] font-bold transition">
                    🪪 Lihat Kartu Data Diri
                </button>
                <button onclick="openChangePasswordModal()" class="px-2.5 py-1.5 rounded-lg bg-amber-400/20 hover:bg-amber-400/30 text-amber-300 text-[11px] font-bold transition">
                    🔑 Ubah Sandi
                </button>
                <button onclick="logoutNisn()" class="px-3 py-1.5 rounded-lg bg-rose-600 hover:bg-rose-500 text-white text-[11px] font-extrabold shadow-sm transition">
                    🚪 Keluar Akun
                </button>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         PEMUTAR MUSIK NUSANTARA FLOATING (FULL DURASI + SPOTIFY CONNECTED)
         ===================================================================== -->
    <div id="nusantaraMusicDrawer" class="hidden fixed bottom-5 left-5 z-40 w-[92vw] max-w-md bg-white/95 dark:bg-nusantara-cardDark/95 backdrop-blur-md rounded-3xl shadow-2xl border border-emerald-500/40 p-4 space-y-3 no-print">
        <div class="flex items-center justify-between gap-2 pb-2 border-b border-slate-200 dark:border-slate-800">
            <div class="flex items-center gap-2.5 min-w-0">
                <div id="musicDiscIcon" class="w-9 h-9 rounded-2xl bg-[#1DB954] text-white flex items-center justify-center shadow shrink-0">
                    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/></svg>
                </div>
                <div class="min-w-0">
                    <div class="flex items-center gap-1.5">
                        <span class="px-1.5 py-0.5 rounded bg-[#1DB954]/20 text-[#15803d] dark:text-[#1DB954] text-[9px] font-extrabold uppercase">Terhubung Spotify</span>
                    </div>
                    <div class="text-xs font-extrabold text-slate-900 dark:text-white truncate mt-0.5" id="nowPlayingTitle">Dan — Sheila on 7</div>
                    <div class="text-[11px] text-slate-500 dark:text-slate-400 font-semibold truncate" id="nowPlayingArtist">Klik tombol Play pada pemutar Spotify di bawah</div>
                </div>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
                <button onclick="prevTrack()" class="w-8 h-8 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-emerald-100 text-xs font-bold" title="Sebelumnya">⏮</button>
                <button onclick="nextTrack()" class="w-8 h-8 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-emerald-100 text-xs font-bold" title="Berikutnya">⏭</button>
                <button onclick="toggleMusicDrawer()" class="w-8 h-8 rounded-xl bg-rose-100 dark:bg-rose-950 text-rose-700 dark:text-rose-300 text-xs font-extrabold" title="Tutup Panel">✕</button>
            </div>
        </div>

        <!-- Pemutar Resmi Spotify Embed (Langsung Bersuara & Bebas Error) -->
        <div id="spotifyEmbedPlayerBox" class="w-full rounded-2xl overflow-hidden bg-slate-950 border border-slate-300 dark:border-slate-700 shadow-inner">
            <iframe id="officialSpotifyIframe"
                style="border-radius:12px"
                src="https://open.spotify.com/embed/track/1MdjZzEInYlBgPPAqHd0EC?utm_source=generator&theme=0"
                width="100%"
                height="152"
                frameBorder="0"
                allowfullscreen=""
                allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
                loading="lazy">
            </iframe>
        </div>

        <!-- Tempat Khusus Ganti Playlist & Input Link Spotify Sendiri -->
        <div class="p-2.5 rounded-2xl bg-slate-100/90 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700 space-y-2">
            <div class="flex items-center justify-between">
                <span class="text-[10px] font-extrabold uppercase tracking-wider text-teal-800 dark:text-teal-300">🎧 Ganti Playlist Band / Tempel Link Spotify</span>
                <a id="openInSpotifyDirectLink" href="https://open.spotify.com/track/1MdjZzEInYlBgPPAqHd0EC" target="_blank" rel="noopener noreferrer" class="text-[10px] font-bold text-[#15803d] dark:text-[#1DB954] hover:underline">Buka Spotify ↗</a>
            </div>
            <div class="flex gap-1.5">
                <input id="customSpotifyUrlInput" type="text" placeholder="Tempel link playlist / lagu Spotify (https://open.spotify.com/...)"
                    class="flex-1 px-2.5 py-1.5 text-[11px] rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-[#1DB954]">
                <button onclick="loadCustomSpotifyUrl()" class="px-3 py-1.5 rounded-xl bg-[#1DB954] hover:bg-emerald-500 text-slate-950 text-[11px] font-extrabold shrink-0 transition">
                    Muat
                </button>
            </div>
            <div id="musicBandFilterBar" class="flex flex-wrap gap-1"></div>
        </div>

        <!-- Pencarian & Daftar Lagu Playlist -->
        <div class="space-y-1.5">
            <input id="musicSearchInput" type="text" placeholder="Cari judul lagu dalam playlist..." oninput="renderMusicPlaylist()"
                class="w-full px-3 py-1.5 text-xs rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-teal-600">
            <div id="musicPlaylistContainer" class="max-h-36 overflow-y-auto space-y-1 pr-1"></div>
        </div>
    </div>

    <!-- =====================================================================
         GERBANG MASUK SISWA (HANYA NISN + SANDI AWAL 12345678 & LOGO SAMBUTAN)
         ===================================================================== -->
    <div id="nisnEntryGate" class="fixed inset-0 z-50 bg-gradient-to-br from-teal-950 via-slate-950 to-emerald-950/95 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
        <div class="bg-white dark:bg-nusantara-cardDark w-full max-w-md rounded-3xl shadow-2xl border border-teal-500/30 p-6 sm:p-8 space-y-5 my-auto relative overflow-hidden">
            <div class="absolute -top-12 -right-12 w-36 h-36 rounded-full bg-emerald-500/10 blur-2xl pointer-events-none"></div>

            <!-- Logo & Sambutan Utama -->
            <div class="flex flex-col items-center text-center space-y-2.5">
                <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-teal-800 via-emerald-600 to-amber-500 flex items-center justify-center text-white shadow-lg ring-4 ring-teal-500/20">
                    <svg class="w-9 h-9" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                    </svg>
                </div>
                <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-100 dark:bg-amber-950/80 text-amber-800 dark:text-amber-300 text-[10px] font-extrabold tracking-wider uppercase">
                    <span>GEO NUSANTARA • BY: AZRIL</span>
                </div>
                <h2 class="text-2xl font-extrabold text-slate-900 dark:text-white leading-tight">
                    Selamat Datang di <span class="text-teal-700 dark:text-emerald-400">Geo Nusantara</span>
                </h2>
                <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed max-w-sm">
                    Masukkan <strong>NISN (10 digit)</strong> dan kata sandi awal <code class="px-1.5 py-0.5 rounded bg-teal-100 dark:bg-teal-900 text-teal-900 dark:text-teal-200 font-mono font-extrabold">12345678</code>. Sistem akan memverifikasi validitas NISN & menampilkan data dirimu yang asli.
                </p>
            </div>

            <div id="gateErrorBox" class="hidden p-3 rounded-xl bg-rose-50 dark:bg-rose-950/60 border border-rose-300 text-rose-700 dark:text-rose-300 text-xs font-semibold text-center"></div>

            <!-- Langkah 1: Form Cek NISN & Sandi -->
            <form id="gateStep1Form" onsubmit="handleGateEntry(event)" class="space-y-4">
                <div>
                    <div class="flex items-center justify-between mb-1.5">
                        <label class="text-xs font-bold text-slate-700 dark:text-slate-200">Nomor Induk Siswa Nasional (NISN)</label>
                        <span id="nisnLiveStatusBadge" class="text-[10px] font-bold text-slate-400">0 / 10 digit</span>
                    </div>
                    <input id="gateNisnInput" type="text" inputmode="numeric" maxlength="10" placeholder="Contoh: 0098472615" required oninput="checkNisnLiveStatus(this.value)"
                        class="w-full px-4 py-3 text-sm font-mono tracking-wider rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-teal-600">
                    <p id="nisnLiveHintText" class="text-[11px] text-slate-500 dark:text-slate-400 mt-1">3 digit awal NISN menunjukkan tahun kelahiran siswa (misal 008 = 2008, 009 = 2009).</p>
                </div>

                <div>
                    <div class="flex items-center justify-between mb-1.5">
                        <label class="text-xs font-bold text-slate-700 dark:text-slate-200">Kata Sandi</label>
                        <span class="text-[11px] font-semibold text-teal-700 dark:text-teal-300">Sandi awal: <strong class="font-mono">12345678</strong></span>
                    </div>
                    <div class="relative">
                        <input id="gatePassInput" type="password" placeholder="Masukkan sandi (awal: 12345678)" required
                            class="w-full pl-4 pr-10 py-3 text-sm font-mono rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-teal-600">
                        <button type="button" onclick="togglePasswordVisibility('gatePassInput', this)" class="absolute right-3 top-3 text-sm">👁️</button>
                    </div>
                </div>

                <div class="flex flex-col sm:flex-row gap-2.5 pt-1">
                    <button type="submit" class="flex-1 py-3 rounded-xl bg-gradient-to-r from-teal-800 to-emerald-700 hover:from-teal-700 hover:to-emerald-600 text-white text-xs sm:text-sm font-extrabold shadow-lg transition">
                        Verifikasi & Masuk →
                    </button>
                    <button type="button" onclick="fillGateDemoAzril()" class="py-3 px-4 rounded-xl bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 text-xs font-bold hover:bg-amber-200 transition">
                        Demo NISN
                    </button>
                </div>
            </form>

            <!-- Langkah 2: Lengkapi Data Diri Asli (Hanya Muncul Jika NISN Baru Belum Pernah Terdaftar) -->
            <form id="gateStep2ProfileForm" onsubmit="completeFirstTimeProfile(event)" class="hidden space-y-3.5 pt-1">
                <div class="p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/60 border border-emerald-300 dark:border-emerald-700 text-xs text-emerald-900 dark:text-emerald-200">
                    ✅ <strong>NISN Terverifikasi Valid!</strong> Karena NISN <span id="verifiedNewNisnLabel" class="font-mono font-extrabold"></span> baru pertama kali masuk, silakan isi <strong>data diri aslimu</strong> di bawah ini (tidak dikarang sistem):
                </div>
                <div>
                    <label class="block text-xs font-bold mb-1 text-slate-700 dark:text-slate-200">Nama Lengkap Asli</label>
                    <input id="realNameInput" type="text" placeholder="Ketik nama lengkap aslimu..." required
                        class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700">
                </div>
                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-xs font-bold mb-1 text-slate-700 dark:text-slate-200">Kelas</label>
                        <input id="realClassInput" type="text" placeholder="Misal: XI IPS 1" required
                            class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700">
                    </div>
                    <div>
                        <label class="block text-xs font-bold mb-1 text-slate-700 dark:text-slate-200">Asal Sekolah / Kota</label>
                        <input id="realSchoolInput" type="text" placeholder="Misal: SMAN 1 Cirebon" required
                            class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700">
                    </div>
                </div>
                <div class="flex gap-2 pt-1">
                    <button type="button" onclick="backToGateStep1()" class="px-4 py-2.5 rounded-xl bg-slate-200 dark:bg-slate-800 text-xs font-bold">← Kembali</button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-teal-800 hover:bg-teal-700 text-white text-xs font-extrabold">Simpan Data Diri & Masuk →</button>
                </div>
            </form>
        </div>
    </div>

    <section id="beranda" class="relative overflow-hidden bg-gradient-to-br from-teal-950 via-teal-900 to-emerald-950 text-white py-12 sm:py-16">
        <div class="absolute inset-0 opacity-15 pointer-events-none" style="background-image: radial-gradient(#2dd4bf 1px, transparent 1px); background-size: 24px 24px;"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid lg:grid-cols-12 gap-8 items-center">
                <div class="lg:col-span-7 space-y-5">
                    <div class="inline-flex flex-wrap items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 border border-white/20 backdrop-blur-sm text-xs font-semibold text-teal-200">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
                        <span>Sistem Informasi Geografis & Penginderaan Jauh Nusantara • Karya: <strong class="text-amber-300">Azril</strong></span>
                    </div>
                    <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight leading-tight">
                        Jelajahi Bumi Indonesia dari <span class="text-transparent bg-clip-text bg-gradient-to-r from-teal-300 via-emerald-300 to-amber-300">Orbit Satelit & Data Spasial</span>
                    </h1>
                    <p class="text-sm sm:text-base text-teal-100/90 leading-relaxed max-w-2xl">
                        Ensiklopedia digital lengkap mengenai geografi fisik, geologi Cincin Api Pasifik, penginderaan jauh multispektral, profil ikonik <strong>38 Provinsi</strong>, serta <strong>470 materi kebumian Indonesia</strong> yang dapat dijelajahi dan dianalisis secara interaktif.
                    </p>
                    <div class="flex flex-wrap gap-3 pt-1">
                        <a href="#satelit" class="px-5 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-teal-950 font-extrabold text-xs sm:text-sm shadow-lg shadow-emerald-950/40 transition flex items-center gap-2">
                            <span>Buka Peta Satelit Live</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/></svg>
                        </a>
                        <a href="#provinsi" class="px-5 py-3 rounded-xl bg-white/10 hover:bg-white/20 border border-white/25 text-white font-bold text-xs sm:text-sm transition">
                            Jelajahi 38 Provinsi
                        </a>
                        <a href="#biodiversitas" class="px-5 py-3 rounded-xl bg-white/10 hover:bg-white/20 border border-white/25 text-white font-bold text-xs sm:text-sm transition">
                            Flora, Fauna & SDA
                        </a>
                        <a href="#adat-nusantara" class="px-5 py-3 rounded-xl bg-white/10 hover:bg-white/20 border border-white/25 text-white font-bold text-xs sm:text-sm transition">
                            Adat Nusantara
                        </a>
                        <a href="#ensiklopedia" class="px-5 py-3 rounded-xl bg-amber-500/20 hover:bg-amber-500/30 border border-amber-400/40 text-amber-200 font-bold text-xs sm:text-sm transition">
                            470 Daftar Isi Atlas
                        </a>
                    </div>
                </div>

                <!-- 4 Kartu Statistik Interaktif (Dapat Diklik) -->
                <div class="lg:col-span-5 grid grid-cols-2 gap-3.5 sm:gap-4">
                    <button onclick="openStatModal('pulau')" class="text-left p-4 sm:p-5 rounded-2xl bg-white/10 hover:bg-white/15 border border-white/15 backdrop-blur-md transition group">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-teal-300">Kepulauan</span>
                            <span class="text-xs px-2 py-0.5 rounded-md bg-teal-400/20 text-teal-200 group-hover:bg-teal-400 group-hover:text-teal-950 transition">Detail ↗</span>
                        </div>
                        <div class="text-2xl sm:text-3xl font-extrabold font-mono text-white">17.508</div>
                        <p class="text-xs text-teal-100/80 mt-1">Pulau terdaftar resmi & pulau terluar NKRI</p>
                    </button>

                    <button onclick="openStatModal('provinsi')" class="text-left p-4 sm:p-5 rounded-2xl bg-white/10 hover:bg-white/15 border border-white/15 backdrop-blur-md transition group">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-emerald-300">Administrasi</span>
                            <span class="text-xs px-2 py-0.5 rounded-md bg-emerald-400/20 text-emerald-200 group-hover:bg-emerald-400 group-hover:text-teal-950 transition">Detail ↗</span>
                        </div>
                        <div class="text-2xl sm:text-3xl font-extrabold font-mono text-white">38</div>
                        <p class="text-xs text-teal-100/80 mt-1">Provinsi termasuk 4 DOB Tanah Papua</p>
                    </button>

                    <button onclick="openStatModal('gunung')" class="text-left p-4 sm:p-5 rounded-2xl bg-white/10 hover:bg-white/15 border border-white/15 backdrop-blur-md transition group">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-amber-300">Vulkanologi</span>
                            <span class="text-xs px-2 py-0.5 rounded-md bg-amber-400/20 text-amber-200 group-hover:bg-amber-400 group-hover:text-teal-950 transition">Detail ↗</span>
                        </div>
                        <div class="text-2xl sm:text-3xl font-extrabold font-mono text-white">127</div>
                        <p class="text-xs text-teal-100/80 mt-1">Gunung api aktif (Tipe A, B, dan C)</p>
                    </button>

                    <button onclick="openStatModal('luas')" class="text-left p-4 sm:p-5 rounded-2xl bg-white/10 hover:bg-white/15 border border-white/15 backdrop-blur-md transition group">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-sky-300">Teritorial</span>
                            <span class="text-xs px-2 py-0.5 rounded-md bg-sky-400/20 text-sky-200 group-hover:bg-sky-400 group-hover:text-teal-950 transition">Detail ↗</span>
                        </div>
                        <div class="text-2xl sm:text-3xl font-extrabold font-mono text-white">5,18 Jt</div>
                        <p class="text-xs text-teal-100/80 mt-1">km² Total luas daratan & perairan ZEE</p>
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         BAGIAN 1: STASIUN PENGINDERAAN JAUH & PETA SATELIT INTERAKTIF (SIG)
         ===================================================================== -->
    <section id="satelit" class="py-12 sm:py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-6">
            <div>
                <span class="text-xs font-extrabold uppercase tracking-wider text-teal-700 dark:text-teal-400">Modul 01 • Sistem Informasi Geografis (SIG)</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Stasiun Penginderaan Jauh & Citra Satelit Real-Time</h2>
                <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1 max-w-2xl">
                    Klik titik mana saja di Indonesia untuk membaca koordinat lintang/bujur, suhu permukaan, tutupan lahan, dan indeks vegetasi NDVI, atau gunakan alat ukur jarak & luas wilayah.
                </p>
            </div>

            <!-- Tombol Kontrol Cepat Peta -->
            <div class="flex flex-wrap items-center gap-2">
                <button onclick="toggleAutoTour()" id="autoTourBtn" class="px-3.5 py-2 rounded-xl bg-teal-800 hover:bg-teal-700 text-white text-xs font-bold shadow-sm transition flex items-center gap-1.5">
                    <span>▶ Jelajah Udara Otomatis</span>
                </button>
                <button onclick="toggleMeasureMode()" id="measureBtn" class="px-3.5 py-2 rounded-xl bg-white dark:bg-nusantara-cardDark border border-slate-300 dark:border-slate-700 hover:border-teal-600 text-xs font-bold transition flex items-center gap-1.5">
                    <span>📏 Ukur Jarak & Luas</span>
                </button>
                <button onclick="clearMeasurements()" class="px-3 py-2 rounded-xl bg-slate-200/80 dark:bg-slate-800 hover:bg-rose-100 dark:hover:bg-rose-950 text-slate-700 dark:text-slate-300 text-xs font-bold transition">
                    Reset Ukur
                </button>
            </div>
        </div>

        <!-- Toolbar Sensor Spektral, Lapisan & Koordinat -->
        <div class="bg-white dark:bg-nusantara-cardDark rounded-2xl p-4 border border-slate-200 dark:border-slate-800 shadow-sm mb-4 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-3">
                <!-- Pilihan Mode Spektral -->
                <div class="flex flex-wrap items-center gap-1.5">
                    <span class="text-xs font-bold text-slate-500 dark:text-slate-400 mr-1">Sensor Spektral:</span>
                    <button onclick="setSpectralMode('rgb', this)" class="spectral-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-teal-700 text-white">RGB Alami</button>
                    <button onclick="setSpectralMode('ndvi', this)" class="spectral-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">NDVI Vegetasi</button>
                    <button onclick="setSpectralMode('thermal', this)" class="spectral-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">Sensor Termal</button>
                    <button onclick="setSpectralMode('bathymetry', this)" class="spectral-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">Batimetri Laut</button>
                </div>

                <!-- Pilihan Lapisan Tematik -->
                <div class="flex flex-wrap items-center gap-1.5">
                    <span class="text-xs font-bold text-slate-500 dark:text-slate-400 mr-1">Layer Tematik:</span>
                    <button onclick="toggleMapOverlay('tectonic', this)" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold border border-rose-300 dark:border-rose-800 bg-rose-50 dark:bg-rose-950/40 text-rose-700 dark:text-rose-300">Jalur Tektonik</button>
                    <button onclick="toggleMapOverlay('biogeography', this)" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold border border-amber-300 dark:border-amber-800 bg-amber-50 dark:bg-amber-950/40 text-amber-800 dark:text-amber-300">Garis Wallace & Weber</button>
                    <button onclick="toggleMapOverlay('alki', this)" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold border border-sky-300 dark:border-sky-800 bg-sky-50 dark:bg-sky-950/40 text-sky-700 dark:text-sky-300">Alur Laut (ALKI)</button>
                </div>
            </div>

            <!-- Baris Lompat Cepat ke Titik Pantau & Input Koordinat Manual -->
            <div class="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-slate-100 dark:border-slate-800">
                <div id="satellitePresetPills" class="flex flex-wrap items-center gap-1.5"></div>
                <div class="flex items-center gap-1.5">
                    <input id="manualLatInput" type="number" step="any" placeholder="Lintang (mis: -6.17)" class="w-28 px-2.5 py-1.5 text-xs font-mono rounded-lg bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700">
                    <input id="manualLngInput" type="number" step="any" placeholder="Bujur (mis: 106.82)" class="w-28 px-2.5 py-1.5 text-xs font-mono rounded-lg bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700">
                    <button onclick="goToManualCoord()" class="px-3 py-1.5 rounded-lg bg-teal-700 hover:bg-teal-600 text-white text-xs font-bold">Terbang</button>
                </div>
            </div>
        </div>

        <!-- Grid Peta Utama + Panel Telemetri -->
        <div class="grid lg:grid-cols-12 gap-5">
            <div class="lg:col-span-8 relative rounded-2xl overflow-hidden border border-slate-200 dark:border-slate-800 shadow-lg bg-slate-900 min-h-[430px] sm:min-h-[500px]">
                <div id="mainSatelliteMap" class="w-full h-full min-h-[430px] sm:min-h-[500px]"></div>
                <!-- Kotak Hasil Pengukuran Jarak & Luas -->
                <div id="measureResultBox" class="hidden absolute bottom-4 left-4 z-20 bg-slate-900/90 text-white backdrop-blur-md px-4 py-3 rounded-xl border border-teal-500/40 text-xs space-y-1 shadow-xl">
                    <div class="font-bold text-teal-300">Hasil Pengukuran Spasial</div>
                    <div id="measureDistanceText">Jarak Total: 0.00 km</div>
                    <div id="measureAreaText">Estimasi Luas Poligon: 0.00 km²</div>
                </div>
            </div>

            <!-- Panel Inspeksi Citra & Telemetri -->
            <div class="lg:col-span-4 bg-white dark:bg-nusantara-cardDark rounded-2xl p-5 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between space-y-4">
                <div>
                    <div class="flex items-center justify-between mb-3">
                        <span class="px-2.5 py-1 rounded-lg bg-emerald-100 dark:bg-emerald-950 text-emerald-800 dark:text-emerald-300 text-[11px] font-extrabold">TELEMETRI SATELIT AKTIF</span>
                        <span id="telemetryCoords" class="text-xs font-mono text-slate-500 dark:text-slate-400">-7.9425°, 112.9530°</span>
                    </div>
                    <h3 id="telemetryTitle" class="text-lg font-extrabold text-slate-900 dark:text-white">Kaldera Bromo Tengger Semeru</h3>
                    <p id="telemetryDesc" class="text-xs text-slate-600 dark:text-slate-300 mt-1.5 leading-relaxed">
                        Kompleks vulkanik aktif di Jawa Timur dengan kaldera lautan pasir seluas 10 km dan kerucut Gunung Semeru (3.676 mdpl) sebagai puncak tertinggi di Pulau Jawa.
                    </p>

                    <!-- Pratinjau Citra Satelit Lokasi Aktif -->
                    <div id="telemetrySatellitePreview" class="mt-3"></div>

                    <!-- Parameter Penginderaan Jauh -->
                    <div class="grid grid-cols-2 gap-2.5 mt-3">
                        <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700">
                            <div class="text-[11px] text-slate-500 dark:text-slate-400">Tutupan Lahan</div>
                            <div id="telemetryLandCover" class="text-xs font-extrabold text-slate-800 dark:text-white mt-0.5">Kawah Vulkanik & Pasir</div>
                        </div>
                        <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700">
                            <div class="text-[11px] text-slate-500 dark:text-slate-400">Indeks Vegetasi (NDVI)</div>
                            <div id="telemetryNdvi" class="text-xs font-extrabold font-mono text-emerald-600 dark:text-emerald-400 mt-0.5">0.24 (Jarang)</div>
                        </div>
                        <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700">
                            <div class="text-[11px] text-slate-500 dark:text-slate-400">Suhu Permukaan (LST)</div>
                            <div id="telemetryTemp" class="text-xs font-extrabold font-mono text-amber-600 dark:text-amber-400 mt-0.5">16.4 °C</div>
                        </div>
                        <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700">
                            <div class="text-[11px] text-slate-500 dark:text-slate-400">Elevasi / Zona</div>
                            <div id="telemetryElev" class="text-xs font-extrabold font-mono text-sky-600 dark:text-sky-400 mt-0.5">2.329 mdpl (WIB)</div>
                        </div>
                    </div>
                </div>

                <!-- Pemantau Multitemporal (1990 - 2026) -->
                <div class="pt-3 border-t border-slate-200 dark:border-slate-800">
                    <div class="flex items-center justify-between text-xs mb-1.5">
                        <span class="font-bold text-slate-700 dark:text-slate-200">Pemantauan Multitemporal:</span>
                        <span id="temporalYearLabel" class="font-mono font-extrabold text-teal-700 dark:text-teal-300">Tahun 2026 (Hari Ini)</span>
                    </div>
                    <input type="range" min="1990" max="2026" step="6" value="2026" oninput="updateTemporalYear(this.value)" class="w-full accent-teal-700 cursor-pointer">
                    <p id="temporalNote" class="text-[11px] text-slate-500 dark:text-slate-400 mt-1">
                        Citra resolusi tinggi Sentinel-2 & Landsat-9 menampilkan kondisi bentang alam terkini.
                    </p>
                </div>
            </div>
        </div>

        <!-- =================================================================
             FITUR KHUSUS: SLIDER PERBANDINGAN CITRA BEFORE–AFTER (SPLIT-SCREEN)
             ================================================================= -->
        <div class="mt-8 bg-white dark:bg-nusantara-cardDark rounded-2xl p-5 sm:p-6 border border-slate-200 dark:border-slate-800 shadow-sm">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 mb-4">
                <div>
                    <span class="text-[11px] font-extrabold uppercase tracking-wider text-amber-600 dark:text-amber-400">Analisis Perubahan Lahan (Change Detection)</span>
                    <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 dark:text-white">Slider Perbandingan Citra Satelit Dulu vs Sekarang</h3>
                </div>
                <div id="beforeAfterTabs" class="flex flex-wrap gap-2"></div>
            </div>

            <div class="grid lg:grid-cols-12 gap-5 items-center">
                <div class="lg:col-span-8">
                    <div id="splitCompareContainer" class="relative w-full h-64 sm:h-80 rounded-2xl overflow-hidden border border-slate-300 dark:border-slate-700 select-none bg-slate-900">
                        <!-- Layer Sesudah (Kanan / Dasar) -->
                        <div id="afterLayerContent" class="absolute inset-0"></div>
                        <!-- Layer Sebelum (Kiri / Terpotong Slider) -->
                        <div id="beforeLayerClip" class="absolute inset-0 overflow-hidden" style="width: 50%;">
                            <div id="beforeLayerContent" class="w-full h-full"></div>
                        </div>
                        <!-- Garis Pemisah Slider -->
                        <div id="splitDividerLine" class="absolute top-0 bottom-0 w-1 bg-amber-400 shadow-[0_0_12px_rgba(251,191,36,0.9)] pointer-events-none" style="left: 50%;">
                            <div class="absolute top-1/2 -translate-y-1/2 -translate-x-1/2 w-9 h-9 rounded-full bg-amber-400 text-slate-950 font-extrabold text-xs flex items-center justify-center shadow-lg border-2 border-white">
                                ⇄
                            </div>
                        </div>
                        <input type="range" min="5" max="95" value="50" oninput="updateSplitSlider(this.value)" aria-label="Geser perbandingan citra" class="absolute inset-0 w-full h-full opacity-0 cursor-ew-resize z-20">
                    </div>
                </div>
                <div class="lg:col-span-4 space-y-3">
                    <h4 id="baScenarioTitle" class="text-base font-extrabold text-slate-900 dark:text-white">Pembangunan Ibu Kota Nusantara (IKN)</h4>
                    <p id="baScenarioDesc" class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed"></p>
                    <div class="grid grid-cols-2 gap-2 text-xs">
                        <div class="p-3 rounded-xl bg-amber-50 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-800/60">
                            <div class="font-bold text-amber-800 dark:text-amber-300">Kondisi Lampau</div>
                            <div id="baBeforeStat" class="text-[11px] text-slate-600 dark:text-slate-300 mt-0.5"></div>
                        </div>
                        <div class="p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/30 border border-emerald-200 dark:border-emerald-800/60">
                            <div class="font-bold text-emerald-800 dark:text-emerald-300">Kondisi Terkini</div>
                            <div id="baAfterStat" class="text-[11px] text-slate-600 dark:text-slate-300 mt-0.5"></div>
                        </div>
                    </div>
                    <button id="baFlyBtn" class="w-full py-2.5 rounded-xl bg-teal-800 hover:bg-teal-700 text-white text-xs font-bold transition">
                        Terbang ke Lokasi di Peta Utama ↗
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         BAGIAN 2: DIREKTORI 38 PROVINSI INDONESIA (CITRA SATELIT TEMPAT IKONIK)
         ===================================================================== -->
    <section id="provinsi" class="py-12 sm:py-16 bg-white dark:bg-nusantara-cardDark/50 border-y border-slate-200/80 dark:border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-6">
                <div>
                    <span class="text-xs font-extrabold uppercase tracking-wider text-teal-700 dark:text-teal-400">Modul 02 • Geografi Regional & Administrasi</span>
                    <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Ensiklopedia 38 Provinsi & Tempat Ikonik Nusantara</h2>
                    <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1 max-w-2xl">
                        Setiap kartu provinsi menampilkan <strong>citra satelit resolusi tinggi tepat di atas ikon geografis utamanya</strong> (Monas, Candi Borobudur, Gunung Bromo, Kaldera Toba, Raja Ampat, hingga Puncak Jaya).
                    </p>
                </div>

                <!-- Pencarian Khusus Provinsi -->
                <div class="w-full lg:w-72">
                    <input id="provinceSearchInput" type="text" placeholder="Cari provinsi, ibu kota, atau ikon..." oninput="renderProvincesGrid()"
                        class="w-full px-3.5 py-2 text-xs sm:text-sm rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-teal-600">
                </div>
            </div>

            <!-- Filter Kepulauan -->
            <div class="flex flex-wrap gap-2 mb-6">
                <button onclick="filterIsland('Semua', this)" class="island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-teal-800 text-white">Semua (38)</button>
                <button onclick="filterIsland('Sumatra', this)" class="island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">Sumatra (10)</button>
                <button onclick="filterIsland('Jawa', this)" class="island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">Jawa (6)</button>
                <button onclick="filterIsland('Bali & Nusa Tenggara', this)" class="island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">Bali & Nusra (3)</button>
                <button onclick="filterIsland('Kalimantan', this)" class="island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">Kalimantan (5)</button>
                <button onclick="filterIsland('Sulawesi', this)" class="island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">Sulawesi (6)</button>
                <button onclick="filterIsland('Maluku', this)" class="island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">Maluku (2)</button>
                <button onclick="filterIsland('Papua', this)" class="island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200">Papua (6)</button>
            </div>

            <!-- Grid Kartu 38 Provinsi -->
            <div id="provincesGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5"></div>
        </div>
    </section>

    <!-- =====================================================================
         BAGIAN 2B: GOLONGAN FLORA & FAUNA INDONESIA (PER ZONA & WILAYAH)
         ===================================================================== -->
    <section id="biodiversitas" class="py-12 sm:py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-6">
            <div>
                <span class="text-xs font-extrabold uppercase tracking-wider text-emerald-700 dark:text-emerald-400">Biogeografi Nusantara • Garis Wallace & Weber</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Golongan Flora & Fauna Indonesia Berdasarkan Wilayah</h2>
                <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1 max-w-2xl">
                    Persebaran tumbuhan dan satwa Indonesia terbagi menjadi 3 zona utama beserta rincian spesies yang hidup di tiap pulau dan wilayahnya.
                </p>
            </div>
            <div id="bioZoneTabs" class="flex flex-wrap gap-2"></div>
        </div>

        <div id="biodiversityContent" class="space-y-6"></div>
    </section>

    <!-- =====================================================================
         BAGIAN 2C: PERSEBARAN SUMBER DAYA ALAM INDONESIA TIAP WILAYAH
         ===================================================================== -->
    <section id="sda-wilayah" class="py-12 sm:py-16 bg-white dark:bg-nusantara-cardDark/50 border-y border-slate-200/80 dark:border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-6">
                <div>
                    <span class="text-xs font-extrabold uppercase tracking-wider text-teal-700 dark:text-teal-400">Geografi Ekonomi & Sumber Daya</span>
                    <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Potensi Sumber Daya Alam Indonesia di Tiap Wilayah</h2>
                    <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1 max-w-2xl">
                        Pemetaan sumber daya pertambangan, energi, kehutanan, perkebunan, dan kelautan di setiap gugus kepulauan Indonesia.
                    </p>
                </div>
                <div id="sdaRegionTabs" class="flex flex-wrap gap-2"></div>
            </div>

            <div id="sdaRegionGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
        </div>
    </section>

    <!-- =====================================================================
         BAGIAN 2D: KATALOG ADAT ISTIADAT & BUDAYA DAERAH INDONESIA
         ===================================================================== -->
    <section id="adat-nusantara" class="py-12 sm:py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-6">
            <div>
                <span class="text-xs font-extrabold uppercase tracking-wider text-amber-600 dark:text-amber-400">Antropologi & Kebudayaan Daerah</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Adat Istiadat, Rumah Adat, Pakaian & Tradisi Nusantara</h2>
                <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1 max-w-2xl">
                    Mengenal kekayaan adat istiadat dari berbagai suku bangsa di Indonesia: arsitektur rumah adat, pakaian kebesaran, tarian, senjata tradisional, hingga upacara adat.
                </p>
            </div>
            <div class="w-full lg:w-72">
                <input id="adatSearchInput" type="text" placeholder="Cari adat, suku, rumah adat, atau daerah..." oninput="renderAdatGrid()"
                    class="w-full px-3.5 py-2 text-xs sm:text-sm rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-teal-600">
            </div>
        </div>

        <!-- Filter Kepulauan Adat Istiadat -->
        <div id="adatIslandFilterBar" class="flex flex-wrap gap-2 mb-5">
            <button onclick="filterAdatIsland('Semua', this)" class="adat-island-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-teal-800 text-white">Semua Wilayah</button>
            <button onclick="filterAdatIsland('Sumatra', this)" class="adat-island-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200">Sumatra</button>
            <button onclick="filterAdatIsland('Jawa', this)" class="adat-island-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200">Jawa</button>
            <button onclick="filterAdatIsland('Kalimantan', this)" class="adat-island-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200">Kalimantan</button>
            <button onclick="filterAdatIsland('Sulawesi', this)" class="adat-island-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200">Sulawesi</button>
            <button onclick="filterAdatIsland('Bali & Nusra', this)" class="adat-island-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200">Bali & Nusra</button>
            <button onclick="filterAdatIsland('Maluku & Papua', this)" class="adat-island-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200">Maluku & Papua</button>
        </div>

        <div id="adatGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
    </section>

    <!-- =====================================================================
         BAGIAN 2E: ALAT PRAKTIKUM GEOGRAFI (ZONA WAKTU, MUSON & SKALA PETA)
         ===================================================================== -->
    <section id="alat-geografi" class="py-10 sm:py-14 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-6">
            <span class="text-xs font-extrabold uppercase tracking-wider text-teal-700 dark:text-teal-400">Perangkat Praktikum Geografi & Informatika</span>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Jam Zona Waktu Nusantara, Simulasi Muson & Kalkulator Peta</h2>
        </div>

        <div class="grid lg:grid-cols-3 gap-5">
            <!-- Kartu 1: Jam Real-Time WIB, WITA, WIT -->
            <div class="bg-white dark:bg-nusantara-cardDark rounded-2xl p-5 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between space-y-4">
                <div>
                    <span class="px-2.5 py-1 rounded-lg bg-sky-100 dark:bg-sky-950 text-sky-800 dark:text-sky-300 text-[11px] font-extrabold">PEMBAGIAN WAKTU (BUJUR)</span>
                    <h3 class="text-base font-extrabold text-slate-900 dark:text-white mt-2">3 Zona Waktu Indonesia Live</h3>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Selisih 15° garis bujur menghasilkan perbedaan waktu 1 jam antar wilayah.</p>
                </div>
                <div class="space-y-2.5">
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/80 flex items-center justify-between">
                        <div>
                            <div class="text-xs font-extrabold text-teal-700 dark:text-teal-300">WIB (UTC+7 • 105° BT)</div>
                            <div class="text-[11px] text-slate-500">Sumatra, Jawa, Kalbar, Kalteng</div>
                        </div>
                        <div id="clockWIB" class="font-mono text-base font-extrabold text-slate-900 dark:text-white">--:--:--</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/80 flex items-center justify-between">
                        <div>
                            <div class="text-xs font-extrabold text-emerald-700 dark:text-emerald-300">WITA (UTC+8 • 120° BT)</div>
                            <div class="text-[11px] text-slate-500">Kalsel, Kaltim, Kaltara, Sulawesi, Bali, Nusra</div>
                        </div>
                        <div id="clockWITA" class="font-mono text-base font-extrabold text-slate-900 dark:text-white">--:--:--</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/80 flex items-center justify-between">
                        <div>
                            <div class="text-xs font-extrabold text-amber-700 dark:text-amber-300">WIT (UTC+9 • 135° BT)</div>
                            <div class="text-[11px] text-slate-500">Maluku, Maluku Utara & Seluruh Papua</div>
                        </div>
                        <div id="clockWIT" class="font-mono text-base font-extrabold text-slate-900 dark:text-white">--:--:--</div>
                    </div>
                </div>
            </div>

            <!-- Kartu 2: Simulasi Angin Muson Barat vs Timur -->
            <div class="bg-white dark:bg-nusantara-cardDark rounded-2xl p-5 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between space-y-4">
                <div>
                    <span class="px-2.5 py-1 rounded-lg bg-emerald-100 dark:bg-emerald-950 text-emerald-800 dark:text-emerald-300 text-[11px] font-extrabold">KLIMATOLOGI NUSANTARA</span>
                    <h3 class="text-base font-extrabold text-slate-900 dark:text-white mt-2">Simulasi Angin Muson Indonesia</h3>
                    <div class="grid grid-cols-2 gap-2 mt-3">
                        <button onclick="setMonsoonMode('barat')" id="btnMusonBarat" class="py-2 px-3 rounded-xl bg-teal-800 text-white text-xs font-bold transition">🌧️ Muson Barat</button>
                        <button onclick="setMonsoonMode('timur')" id="btnMusonTimur" class="py-2 px-3 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 text-xs font-bold transition">☀️ Muson Timur</button>
                    </div>
                </div>
                <div id="monsoonResultBox" class="p-3.5 rounded-xl bg-teal-50/70 dark:bg-slate-800/80 border border-teal-200/70 dark:border-slate-700 space-y-1.5 text-xs">
                    <div class="font-extrabold text-teal-900 dark:text-teal-300">Angin Muson Barat (Oktober – April)</div>
                    <p class="text-slate-600 dark:text-slate-300 leading-relaxed">Bertiup dari Benua Asia (tekanan tinggi) menuju Benua Australia (tekanan rendah) melewati Samudra Hindia & Laut Jawa yang luas sehingga membawa banyak uap air → <strong>Musim Hujan</strong> di sebagian besar Indonesia.</p>
                </div>
            </div>

            <!-- Kartu 3: Kalkulator Skala Peta & Konversi Koordinat -->
            <div class="bg-white dark:bg-nusantara-cardDark rounded-2xl p-5 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between space-y-3">
                <div>
                    <span class="px-2.5 py-1 rounded-lg bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 text-[11px] font-extrabold">KARTOGRAFI & PENGINDERAAN JAUH</span>
                    <h3 class="text-base font-extrabold text-slate-900 dark:text-white mt-2">Kalkulator Skala & Jarak Sebenarnya</h3>
                    <div class="grid grid-cols-2 gap-2 mt-3">
                        <div>
                            <label class="block text-[11px] font-bold text-slate-500 mb-1">Jarak di Peta (cm)</label>
                            <input id="calcMapCm" type="number" value="5" min="0.1" step="0.1" oninput="calculateMapScale()" class="w-full px-3 py-2 text-xs font-mono rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700">
                        </div>
                        <div>
                            <label class="block text-[11px] font-bold text-slate-500 mb-1">Penyebut Skala (1 : ...)</label>
                            <input id="calcMapScale" type="number" value="250000" min="100" step="1000" oninput="calculateMapScale()" class="w-full px-3 py-2 text-xs font-mono rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700">
                        </div>
                    </div>
                </div>
                <div class="p-3.5 rounded-xl bg-slate-50 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700 space-y-1">
                    <div class="text-[11px] text-slate-500">Hasil Perhitungan Lapangan:</div>
                    <div id="calcScaleOutput" class="text-sm font-extrabold font-mono text-teal-700 dark:text-teal-300">12,50 km (12.500 meter)</div>
                    <div id="calcScaleFormula" class="text-[11px] text-slate-500">Rumus: Js = Jp × Skala = 5 cm × 250.000</div>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         BAGIAN 3: MASTER ENSIKLOPEDIA 470 TOPIK GEOGRAFI NUSANTARA
         ===================================================================== -->
    <section id="ensiklopedia" class="py-12 sm:py-16 bg-white dark:bg-nusantara-cardDark/50 border-t border-slate-200/80 dark:border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4 mb-6">
            <div>
                <span class="text-xs font-extrabold uppercase tracking-wider text-teal-700 dark:text-teal-400">Modul 03 • Master Daftar Isi Atlas Nusantara</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Ensiklopedia Digital 470 Topik Kebumian Indonesia</h2>
                <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1 max-w-2xl">
                    Setiap topik dari #1 hingga #470 memiliki artikel ilmiah unik, data kuantitatif Indonesia, citra satelit lokasi terkait, catatan pribadi, serta pembaca suara otomatis.
                </p>
            </div>

            <!-- Pelacak Progres Belajar -->
            <div class="bg-white dark:bg-nusantara-cardDark p-3.5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm min-w-[260px]">
                <div class="flex items-center justify-between text-xs font-bold mb-1.5">
                    <span class="text-slate-700 dark:text-slate-200">Progres Belajar Kamu</span>
                    <span id="studyProgressText" class="font-mono text-teal-700 dark:text-teal-300">0 / 470 Topik</span>
                </div>
                <div class="w-full h-2.5 rounded-full bg-slate-200 dark:bg-slate-700 overflow-hidden">
                    <div id="studyProgressBar" class="h-full bg-gradient-to-r from-teal-600 to-emerald-500 rounded-full transition-all duration-500" style="width: 0%;"></div>
                </div>
            </div>
        </div>

        <!-- Filter Kategori & Pencarian 470 Topik -->
        <div class="bg-white dark:bg-nusantara-cardDark p-4 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm mb-6 space-y-3">
            <div class="flex flex-col sm:flex-row gap-3">
                <input id="topicSearchInput" type="text" placeholder="Cari dari 470 topik (misal: Garis Wallace, NDVI, Subduksi, El Niño, ALKI)..." oninput="renderTopicsList(true)"
                    class="flex-1 px-4 py-2 text-xs sm:text-sm rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 focus:outline-none focus:ring-2 focus:ring-teal-600">
                <button onclick="toggleBookmarkFilter(this)" id="bookmarkFilterBtn" class="px-4 py-2 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-300 dark:border-amber-800 text-amber-800 dark:text-amber-300 text-xs font-bold transition">
                    ★ Tersimpan (<span id="bookmarkCountText">0</span>)
                </button>
            </div>
            <div id="topicCategoryPills" class="flex flex-wrap gap-1.5"></div>
        </div>

        <!-- Daftar Kartu Topik -->
        <div id="topicsGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>

        <!-- Tombol Muat Lebih Banyak -->
        <div class="mt-6 text-center">
            <button id="loadMoreTopicsBtn" onclick="loadMoreTopics()" class="px-6 py-3 rounded-xl bg-teal-800 hover:bg-teal-700 text-white text-xs sm:text-sm font-bold shadow-md transition">
                Tampilkan Lebih Banyak Topik
            </button>
        </div>
        </div>
    </section>

    <!-- =====================================================================
         BAGIAN 4: BUDAYA NUSANTARA, LINIMASA GEOLOGIS & GLOSARIUM
         ===================================================================== -->
    <section id="budaya" class="py-12 sm:py-16 bg-white dark:bg-nusantara-cardDark/50 border-y border-slate-200/80 dark:border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
            <!-- Warisan Budaya & Geopark UNESCO -->
            <div>
                <span class="text-xs font-extrabold uppercase tracking-wider text-amber-600 dark:text-amber-400">Modul 04 • Geografi Budaya & Warisan Dunia</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Situs Budaya, Geopark & Warisan Dunia UNESCO di Indonesia</h2>
                <div id="cultureGrid" class="grid sm:grid-cols-2 lg:grid-cols-4 gap-5 mt-6"></div>
            </div>

            <!-- Linimasa Pembentukan Geologis & Sejarah Wilayah Indonesia -->
            <div class="grid lg:grid-cols-12 gap-6 items-start">
                <div class="lg:col-span-7 bg-slate-50 dark:bg-nusantara-cardDark p-5 sm:p-6 rounded-2xl border border-slate-200 dark:border-slate-800">
                    <h3 class="text-lg font-extrabold text-slate-900 dark:text-white mb-4">Linimasa Geologis & Evolusi Wilayah Nusantara</h3>
                    <div id="geologicalTimeline" class="space-y-4 border-l-2 border-teal-600 pl-4 ml-2"></div>
                </div>

                <!-- Glosarium Istilah Geografi & Penginderaan Jauh -->
                <div class="lg:col-span-5 bg-slate-50 dark:bg-nusantara-cardDark p-5 sm:p-6 rounded-2xl border border-slate-200 dark:border-slate-800">
                    <h3 class="text-lg font-extrabold text-slate-900 dark:text-white mb-2">Kamus Glosarium Geospasial</h3>
                    <input id="glossarySearchInput" type="text" placeholder="Cari istilah (NDVI, Subduksi, Batimetri...)" oninput="renderGlossary()"
                        class="w-full px-3.5 py-2 text-xs rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 mb-3">
                    <div id="glossaryList" class="space-y-2.5 max-h-80 overflow-y-auto pr-1"></div>
                </div>
            </div>

            <!-- Modul Pelengkap: Geografi Sosial (Kependudukan, Bonus Demografi & Poros Maritim) -->
            <div class="bg-gradient-to-br from-teal-50/80 via-white to-emerald-50/80 dark:from-nusantara-cardDark dark:via-slate-900 dark:to-teal-950/40 rounded-3xl p-6 sm:p-8 border border-teal-200/70 dark:border-slate-800 shadow-sm space-y-6">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-3">
                    <div>
                        <span class="px-3 py-1 rounded-full bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300 text-[11px] font-extrabold uppercase tracking-wider">Antroposfer & Geografi Ekonomi Maritim</span>
                        <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900 dark:text-white mt-2">Dinamika Kependudukan, Bonus Demografi & Poros Maritim Dunia</h3>
                    </div>
                    <span class="text-xs font-mono font-bold px-3 py-1.5 rounded-xl bg-amber-100 dark:bg-amber-950/60 text-amber-800 dark:text-amber-300">Total Penduduk: ±281 Juta Jiwa</span>
                </div>

                <div class="grid md:grid-cols-3 gap-5 text-xs leading-relaxed">
                    <div class="p-5 rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200/80 dark:border-slate-800 space-y-2.5 shadow-sm">
                        <div class="text-2xl">👥</div>
                        <h4 class="text-sm font-extrabold text-slate-900 dark:text-white">Persebaran Penduduk & Urbanisasi</h4>
                        <p class="text-slate-600 dark:text-slate-300">Lebih dari <strong>56% penduduk Indonesia</strong> terkonsentrasi di Pulau Jawa yang luasnya hanya sekitar 7% dari total daratan nasional, sedangkan Pulau Kalimantan dan Papua memiliki kepadatan rendah dengan potensi lahan luas.</p>
                        <div class="pt-1 font-bold text-teal-700 dark:text-teal-300">Solusi Spasial: Pemerataan pusat pertumbuhan & IKN Nusantara.</div>
                    </div>

                    <div class="p-5 rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200/80 dark:border-slate-800 space-y-2.5 shadow-sm">
                        <div class="text-2xl">📈</div>
                        <h4 class="text-sm font-extrabold text-slate-900 dark:text-white">Puncak Bonus Demografi (2020–2035)</h4>
                        <p class="text-slate-600 dark:text-slate-300">Proporsi penduduk usia produktif (<strong>15–64 tahun</strong>) mencapai sekitar <strong>70%</strong> dari total populasi. Rasio ketergantungan (dependency ratio) yang rendah menjadi peluang emas akselerasi ekonomi digital dan riset.</p>
                        <div class="pt-1 font-bold text-emerald-700 dark:text-emerald-300">Kunci Utama: Pendidikan sains, teknologi & penguasaan geospasial.</div>
                    </div>

                    <div class="p-5 rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200/80 dark:border-slate-800 space-y-2.5 shadow-sm">
                        <div class="text-2xl">🚢</div>
                        <h4 class="text-sm font-extrabold text-slate-900 dark:text-white">Tol Laut & Poros Maritim Dunia</h4>
                        <p class="text-slate-600 dark:text-slate-300">Mengandalkan 3 jalur utama <strong>ALKI I, II, dan III</strong> serta pelabuhan hub utama (Tanjung Priok, Tanjung Perak, Makassar New Port, dan Sorong) untuk memangkas disparitas harga logistik antara Indonesia Barat dan Timur.</p>
                        <div class="pt-1 font-bold text-amber-700 dark:text-amber-300">Garis Pantai Indonesia: ±99.093 km (Terpanjang ke-2 di Dunia).</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         BAGIAN 5: GAME GEOGRAFI SERU, LAB INTERPRETASI CITRA & KUIS INTERAKTIF
         ===================================================================== -->
    <section id="lab" class="py-12 sm:py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-8">
            <span class="text-xs font-extrabold uppercase tracking-wider text-teal-700 dark:text-teal-400">Modul 05 • Game Edukasi, Praktikum & Evaluasi Pembelajaran</span>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Game Geografi Nusantara, Lab Citra Satelit & Kuis Interaktif</h2>
            <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1">
                Mainkan tantangan radar geografi, kenali objek permukaan Bumi Indonesia dari citra satelit asli, serta kerjakan kuis interaktif Geografi & SIG.
            </p>
        </div>

        <!-- MINI-GAME GEOGRAFI: GEO-RADAR CHALLENGE -->
        <div class="mb-8 bg-gradient-to-br from-teal-950 via-slate-900 to-emerald-950 text-white rounded-3xl p-5 sm:p-7 border border-teal-500/30 shadow-xl">
            <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-white/15">
                <div class="flex items-center gap-3">
                    <div class="w-11 h-11 rounded-2xl bg-amber-400 text-teal-950 flex items-center justify-center text-xl font-extrabold shadow">🧭</div>
                    <div>
                        <span class="text-[10px] font-extrabold uppercase tracking-wider text-amber-300">MINI-GAME GEOGRAFI INTERAKTIF</span>
                        <h3 class="text-lg sm:text-xl font-extrabold text-white">Geo-Radar Challenge: Tebak Provinsi & Ikon Nusantara!</h3>
                    </div>
                </div>
                <div class="flex flex-wrap items-center gap-2.5 text-xs font-mono font-extrabold">
                    <span id="gameLivesBadge" class="px-3 py-1.5 rounded-xl bg-rose-500/20 border border-rose-400/40 text-rose-200">❤️❤️❤️</span>
                    <span id="gameStreakBadge" class="px-3 py-1.5 rounded-xl bg-amber-500/20 border border-amber-400/40 text-amber-300">🔥 Combo: 0</span>
                    <span id="gameScoreBadge" class="px-3 py-1.5 rounded-xl bg-emerald-500/20 border border-emerald-400/40 text-emerald-300">⭐ Skor: 0</span>
                </div>
            </div>

            <div id="geoGameArena" class="grid lg:grid-cols-12 gap-6 items-center pt-5">
                <div class="lg:col-span-5" id="geoGameSatVisual"></div>
                <div class="lg:col-span-7 space-y-4">
                    <div class="p-4 rounded-2xl bg-white/10 border border-white/15 space-y-1.5">
                        <div class="text-[11px] font-bold uppercase tracking-wider text-teal-300">Petunjuk Radar Satelit:</div>
                        <p id="geoGameClueText" class="text-sm sm:text-base font-bold text-white leading-relaxed"></p>
                    </div>
                    <div id="geoGameOptionsGrid" class="grid sm:grid-cols-2 gap-2.5"></div>
                    <div id="geoGameFeedback" class="hidden p-3.5 rounded-xl text-xs font-bold"></div>
                </div>
            </div>
        </div>

        <div class="grid lg:grid-cols-12 gap-6">
            <!-- Lab Interpretasi Citra Satelit -->
            <div class="lg:col-span-6 bg-white dark:bg-nusantara-cardDark rounded-2xl p-5 sm:p-6 border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
                <div class="flex items-center justify-between">
                    <span class="px-3 py-1 rounded-lg bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300 text-xs font-extrabold">PRAKTIKUM INTERPRETASI CITRA</span>
                    <span id="labCaseCounter" class="text-xs font-mono font-bold text-slate-500">Studi Kasus 1 / 4</span>
                </div>
                <div id="labSatelliteImageBox"></div>
                <p id="labQuestionText" class="text-sm font-bold text-slate-900 dark:text-white"></p>
                <div id="labOptionsBox" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
                <div id="labFeedbackBox" class="hidden p-3.5 rounded-xl text-xs leading-relaxed"></div>
                <div class="flex justify-end">
                    <button onclick="nextLabCase()" class="px-4 py-2 rounded-xl bg-teal-800 hover:bg-teal-700 text-white text-xs font-bold transition">Studi Kasus Berikutnya →</button>
                </div>
            </div>

            <!-- Kuis Interaktif Geografi & SIG -->
            <div class="lg:col-span-6 bg-white dark:bg-nusantara-cardDark rounded-2xl p-5 sm:p-6 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col justify-between space-y-4">
                <div class="space-y-4">
                    <div class="flex items-center justify-between">
                        <span class="px-3 py-1 rounded-lg bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 text-xs font-extrabold">KUIS GEOGRAFI & SIG</span>
                        <span id="quizScoreBadge" class="text-xs font-mono font-extrabold text-emerald-600 dark:text-emerald-400">Skor: 0</span>
                    </div>
                    <div class="text-xs text-slate-500 dark:text-slate-400" id="quizProgressLabel">Pertanyaan 1 dari 8</div>
                    <h3 id="quizQuestionText" class="text-base font-extrabold text-slate-900 dark:text-white leading-snug"></h3>
                    <div id="quizOptionsContainer" class="space-y-2.5"></div>
                    <div id="quizExplanationBox" class="hidden p-3.5 rounded-xl text-xs leading-relaxed"></div>
                </div>
                <div class="flex items-center justify-between pt-3 border-t border-slate-200 dark:border-slate-800">
                    <button onclick="resetQuiz()" class="px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold">Ulangi Kuis</button>
                    <button onclick="nextQuizQuestion()" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold">Soal Berikutnya →</button>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         FOOTER RESMI (IDENTITAS PEMBUAT: AZRIL)
         ===================================================================== -->
    <footer class="bg-teal-950 text-teal-100 py-10 border-t border-teal-900 no-print">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div>
                <div class="flex items-center gap-2">
                    <span class="font-extrabold text-lg text-white">ATLAS NUSANTARA</span>
                    <span class="px-2.5 py-0.5 text-xs font-bold rounded-full bg-amber-400 text-teal-950">by: Azril</span>
                </div>
                <p class="text-xs text-teal-300/80 mt-1">Ensiklopedia Digital Geografi Indonesia & Sistem Penginderaan Jauh (38 Provinsi • 470 Materi Kebumian).</p>
            </div>
            <div class="text-xs text-teal-300/80 text-center sm:text-right">
                <p>Sumber Data Kartografi & Citra: Esri World Imagery, OpenStreetMap, BIG, BMKG & PVMBG.</p>
                <p class="mt-0.5 font-semibold text-white">Dirancang & Dikembangkan oleh Azril • 2026</p>
            </div>
        </div>
    </footer>

    <!-- =====================================================================
         MODAL DETAIL (PROVINSI, 470 TOPIK, STATISTIK HERO, PERBANDINGAN)
         ===================================================================== -->
    <div id="universalModal" class="hidden fixed inset-0 z-50 bg-slate-950/75 backdrop-blur-sm flex items-center justify-center p-3 sm:p-6 overflow-y-auto">
        <div class="bg-white dark:bg-nusantara-cardDark w-full max-w-4xl rounded-3xl shadow-2xl border border-slate-200 dark:border-slate-700 overflow-hidden my-auto max-h-[92vh] flex flex-col">
            <div class="flex items-center justify-between px-5 py-4 border-b border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-900/60 shrink-0">
                <div id="modalHeaderBadge" class="text-xs font-extrabold uppercase tracking-wider text-teal-700 dark:text-teal-300">Detail Informasi</div>
                <div class="flex items-center gap-2">
                    <button id="modalSpeakBtn" onclick="speakModalContent()" class="px-3 py-1.5 rounded-xl bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300 text-xs font-bold hover:bg-teal-200 transition">🔊 Bacakan</button>
                    <button onclick="window.print()" class="px-3 py-1.5 rounded-xl bg-slate-200 dark:bg-slate-800 text-xs font-bold hover:bg-slate-300 transition">🖨️ Cetak</button>
                    <button onclick="closeUniversalModal()" class="w-8 h-8 rounded-xl bg-rose-100 dark:bg-rose-950 text-rose-700 dark:text-rose-300 font-extrabold hover:bg-rose-200 transition">✕</button>
                </div>
            </div>
            <div id="modalBodyContent" class="p-5 sm:p-6 overflow-y-auto space-y-4"></div>
        </div>
    </div>

    <!-- Toast Notifikasi Non-Blocking -->
    <div id="toastNotification" class="hidden fixed bottom-5 right-5 z-50 bg-teal-900 text-white px-4 py-3 rounded-2xl shadow-xl border border-teal-500/40 text-xs font-bold"></div>

    <!-- =====================================================================
         JAVASCRIPT ENGINE LENGKAP (CITRA SATELIT IKONIK, 38 PROVINSI, 470 TOPIK)
         ===================================================================== -->
    <script>
        // =========================================================================
        // 1. STATE APLIKASI & UTILITAS DASAR (SATELIT, TEMA, MODAL, PERBANDINGAN)
        // =========================================================================
        let comparedProvinces = JSON.parse(localStorage.getItem('azril_atlas_compare') || '[]');
        let completedTopics = JSON.parse(localStorage.getItem('azril_atlas_completed') || '[]');
        let bookmarkedTopics = JSON.parse(localStorage.getItem('azril_atlas_bookmarks') || '[]');
        let topicNotes = JSON.parse(localStorage.getItem('azril_atlas_notes') || '{}');

        let satelliteMap = null;
        let activeMarker = null;
        let overlayLayers = {};
        let measureMode = false;
        let measurePoints = [];
        let measurePolyline = null;
        let autoTourTimer = null;
        let selectedIslandFilter = 'Semua';

        function getEsriSatelliteTileUrl(lat, lng, zoom) {
            const z = Math.max(1, Math.min(18, Math.round(zoom)));
            const latRad = (lat * Math.PI) / 180;
            const n = Math.pow(2, z);
            const x = Math.floor(((lng + 180) / 360) * n);
            const y = Math.floor(((1 - Math.log(Math.tan(latRad) + 1 / Math.cos(latRad)) / Math.PI) / 2) * n);
            return `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/${z}/${y}/${x}`;
        }

        function buildSatelliteCardVisual(lat, lng, zoom, badgeText, titleText, heightClass = 'h-36') {
            const tileUrl = getEsriSatelliteTileUrl(lat, lng, zoom);
            const fallbackUrl = `https://placehold.co/600x320/0f3d3e/ffffff?text=${encodeURIComponent(titleText)}`;
            return `
                <div class="relative w-full ${heightClass} rounded-xl overflow-hidden bg-slate-900 border border-slate-300/60 dark:border-slate-700 group">
                    <img src="${tileUrl}" onerror="this.onerror=null;this.src='${fallbackUrl}';" alt="${titleText}" class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-slate-950/85 via-slate-950/20 to-transparent"></div>
                    <span class="absolute top-2.5 left-2.5 px-2 py-0.5 rounded-md bg-teal-900/90 text-teal-200 text-[10px] font-extrabold backdrop-blur-sm border border-teal-500/30">${badgeText}</span>
                    <span class="absolute top-2.5 right-2.5 px-2 py-0.5 rounded-md bg-slate-950/75 text-amber-300 font-mono text-[10px] font-bold">${lat.toFixed(2)}°, ${lng.toFixed(2)}°</span>
                    <div class="absolute bottom-2.5 left-2.5 right-2.5 text-white text-xs font-extrabold truncate">${titleText}</div>
                </div>
            `;
        }

        function showToast(msg) {
            const el = document.getElementById('toastNotification');
            if (!el) return;
            el.textContent = msg;
            el.classList.remove('hidden');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => el.classList.add('hidden'), 3200);
        }

        function toggleTheme() {
            const isDark = document.documentElement.classList.toggle('dark');
            localStorage.setItem('azril_atlas_theme', isDark ? 'dark' : 'light');
        }

        function openUniversalModal() {
            document.getElementById('universalModal')?.classList.remove('hidden');
        }

        function closeUniversalModal() {
            document.getElementById('universalModal')?.classList.add('hidden');
            if ('speechSynthesis' in window) window.speechSynthesis.cancel();
        }

        function speakModalContent() {
            if (!('speechSynthesis' in window)) {
                showToast('Browser tidak mendukung fitur suara teks.');
                return;
            }
            window.speechSynthesis.cancel();
            const text = document.getElementById('modalBodyContent')?.innerText || '';
            const utter = new SpeechSynthesisUtterance(text.slice(0, 1200));
            utter.lang = 'id-ID';
            window.speechSynthesis.speak(utter);
            showToast('🔊 Membacakan isi materi...');
        }

        // =========================================================================
        // 2. DATA 38 PROVINSI INDONESIA & PETA SATELIT INTERAKTIF
        // =========================================================================
        const PROVINCES_38 = [
            { id: 'aceh', name: 'Aceh', capital: 'Banda Aceh', island: 'Sumatra', zone: 'WIB', area: '57.956 km²', pop: '5,48 Juta', iconName: 'Masjid Raya Baiturrahman & Sabang', lat: 5.5536, lng: 95.3173, zoom: 15, desc: 'Provinsi paling barat Indonesia di ujung utara Pulau Sumatra yang menjadi pintu masuk Samudra Hindia dan Selat Malaka.' },
            { id: 'sumut', name: 'Sumatra Utara', capital: 'Medan', island: 'Sumatra', zone: 'WIB', area: '72.981 km²', pop: '15,38 Juta', iconName: 'Kaldera Supervulkan Danau Toba', lat: 2.6845, lng: 98.8588, zoom: 11, desc: 'Memiliki Danau Toba sebagai danau vulkanik terbesar di dunia dengan Pulau Samosir di bagian tengahnya.' },
            { id: 'sumbar', name: 'Sumatra Barat', capital: 'Padang', island: 'Sumatra', zone: 'WIB', area: '42.012 km²', pop: '5,75 Juta', iconName: 'Ngarai Sianok & Jam Gadang Bukittinggi', lat: -0.3051, lng: 100.3695, zoom: 14, desc: 'Wilayah berbukit barisan dengan lembah patahan curam Ngarai Sianok serta budaya Minangkabau yang kuat.' },
            { id: 'riau', name: 'Riau', capital: 'Pekanbaru', island: 'Sumatra', zone: 'WIB', area: '87.023 km²', pop: '6,64 Juta', iconName: 'Istana Siak & Sungai Siak', lat: 0.7953, lng: 102.0491, zoom: 14, desc: 'Sentra penghasil minyak bumi, gas alam, dan perkebunan kelapa sawit utama di pesisir timur Sumatra.' },
            { id: 'kepri', name: 'Kepulauan Riau', capital: 'Tanjungpinang', island: 'Sumatra', zone: 'WIB', area: '8.201 km²', pop: '2,18 Juta', iconName: 'Jembatan Barelang Batam', lat: 0.9816, lng: 104.0414, zoom: 13, desc: 'Provinsi maritim dengan ribuan pulau strategis di jalur pelayaran internasional Selat Singapura dan Laut Natuna.' },
            { id: 'jambi', name: 'Jambi', capital: 'Jambi', island: 'Sumatra', zone: 'WIB', area: '50.058 km²', pop: '3,68 Juta', iconName: 'Gunung Kerinci & Candi Muaro Jambi', lat: -1.6970, lng: 101.2644, zoom: 13, desc: 'Memiliki Gunung Kerinci (3.805 mdpl) sebagai puncak tertinggi di Sumatra serta kompleks percandian terluas di Asia Tenggara.' },
            { id: 'sumsel', name: 'Sumatra Selatan', capital: 'Palembang', island: 'Sumatra', zone: 'WIB', area: '91.592 km²', pop: '8,74 Juta', iconName: 'Jembatan Ampera & Sungai Musi', lat: -2.9917, lng: 104.7634, zoom: 14, desc: 'Dialiri Sungai Musi yang membelah Kota Palembang dan kaya akan cadangan batu bara serta energi.' },
            { id: 'babel', name: 'Kepulauan Bangka Belitung', capital: 'Pangkalpinang', island: 'Sumatra', zone: 'WIB', area: '16.424 km²', pop: '1,51 Juta', iconName: 'Pantai Tanjung Tinggi Granit Belitung', lat: -2.5514, lng: 107.7219, zoom: 14, desc: 'Terkenal dengan formasi batuan granit raksasa pesisir dan penghasil timah utama Indonesia.' },
            { id: 'bengkulu', name: 'Bengkulu', capital: 'Bengkulu', island: 'Sumatra', zone: 'WIB', area: '19.919 km²', pop: '2,08 Juta', iconName: 'Benteng Marlborough & Habitat Rafflesia', lat: -3.7873, lng: 102.2518, zoom: 15, desc: 'Menghadap langsung Samudra Hindia dan menjadi habitat alami bunga raksasa Rafflesia arnoldii.' },
            { id: 'lampung', name: 'Lampung', capital: 'Bandar Lampung', island: 'Sumatra', zone: 'WIB', area: '34.623 km²', pop: '9,31 Juta', iconName: 'Gunung Anak Krakatau Selat Sunda', lat: -6.1021, lng: 105.4230, zoom: 13, desc: 'Gerbang selatan Pulau Sumatra yang berbatasan langsung dengan kompleks vulkanik Krakatau di Selat Sunda.' },
            { id: 'banten', name: 'Banten', capital: 'Serang', island: 'Jawa', zone: 'WIB', area: '9.662 km²', pop: '12,30 Juta', iconName: 'Taman Nasional Ujung Kulon', lat: -6.7469, lng: 105.3333, zoom: 12, desc: 'Ujung barat Pulau Jawa yang menjadi habitat terakhir Badak Jawa (Rhinoceros sondaicus) di dunia.' },
            { id: 'jakarta', name: 'DKI Jakarta', capital: 'Jakarta Pusat', island: 'Jawa', zone: 'WIB', area: '664 km²', pop: '10,67 Juta', iconName: 'Monumen Nasional (Monas)', lat: -6.1754, lng: 106.8272, zoom: 16, desc: 'Pusat perekonomian, jasa keuangan, dan aglomerasi metropolitan Jabodetabek di pesisir Teluk Jakarta.' },
            { id: 'jabar', name: 'Jawa Barat', capital: 'Bandung', island: 'Jawa', zone: 'WIB', area: '35.377 km²', pop: '49,86 Juta', iconName: 'Kawah Putih Ciwidey & Cekungan Bandung', lat: -7.1662, lng: 107.4021, zoom: 14, desc: 'Provinsi dengan jumlah penduduk terbanyak di Indonesia, dikelilingi deretan gunung api aktif dan energi panas bumi.' },
            { id: 'jateng', name: 'Jawa Tengah', capital: 'Semarang', island: 'Jawa', zone: 'WIB', area: '32.800 km²', pop: '37,51 Juta', iconName: 'Kompleks Candi Borobudur Magelang', lat: -7.6079, lng: 110.2038, zoom: 16, desc: 'Jantung kebudayaan Jawa dengan dataran aluvial subur serta warisan dunia Candi Borobudur.' },
            { id: 'diy', name: 'DI Yogyakarta', capital: 'Yogyakarta', island: 'Jawa', zone: 'WIB', area: '3.133 km²', pop: '3,73 Juta', iconName: 'Gunung Merapi & Keraton Yogyakarta', lat: -7.5407, lng: 110.4457, zoom: 13, desc: 'Daerah Istimewa dengan sumbu imajiner filosofis dari Gunung Merapi, Tugu, Keraton, hingga Pantai Parangtritis.' },
            { id: 'jatim', name: 'Jawa Timur', capital: 'Surabaya', island: 'Jawa', zone: 'WIB', area: '47.799 km²', pop: '41,41 Juta', iconName: 'Kaldera Bromo Tengger Semeru', lat: -7.9425, lng: 112.9530, zoom: 13, desc: 'Provinsi terluas di Pulau Jawa dengan kompleks vulkanik Bromo-Semeru dan pelabuhan utama Indonesia Timur.' },
            { id: 'bali', name: 'Bali', capital: 'Denpasar', island: 'Bali & Nusa Tenggara', zone: 'WITA', area: '5.780 km²', pop: '4,40 Juta', iconName: 'Kaldera Gunung Batur & Subak', lat: -8.2417, lng: 115.3750, zoom: 13, desc: 'Pulau Dewata dengan lanskap kaldera Batur, sistem irigasi Subak UNESCO, dan pariwisata budaya kelas dunia.' },
            { id: 'ntb', name: 'Nusa Tenggara Barat', capital: 'Mataram', island: 'Bali & Nusa Tenggara', zone: 'WITA', area: '18.572 km²', pop: '5,56 Juta', iconName: 'Kaldera Gunung Rinjani & Segara Anak', lat: -8.4113, lng: 116.4573, zoom: 13, desc: 'Memiliki Danau Segara Anak di dalam kaldera Gunung Rinjani serta dilintasi Garis Wallace di Selat Lombok.' },
            { id: 'ntt', name: 'Nusa Tenggara Timur', capital: 'Kupang', island: 'Bali & Nusa Tenggara', zone: 'WITA', area: '48.718 km²', pop: '5,56 Juta', iconName: 'Pulau Komodo & Danau Tiga Warna Kelimutu', lat: -8.6500, lng: 119.5833, zoom: 12, desc: 'Provinsi kepulauan sabana tropis yang menjadi habitat asli komodo dan memiliki danau kawah Kelimutu.' },
            { id: 'kalbar', name: 'Kalimantan Barat', capital: 'Pontianak', island: 'Kalimantan', zone: 'WIB', area: '147.307 km²', pop: '5,62 Juta', iconName: 'Tugu Khatulistiwa 0° & Sungai Kapuas', lat: 0.0000, lng: 109.3222, zoom: 15, desc: 'Dilalui garis lintang 0° Khatulistiwa tepat di Kota Pontianak serta dialiri Sungai Kapuas terpanjang di Indonesia.' },
            { id: 'kalteng', name: 'Kalimantan Tengah', capital: 'Palangka Raya', island: 'Kalimantan', zone: 'WIB', area: '153.564 km²', pop: '2,77 Juta', iconName: 'Taman Nasional Tanjung Puting', lat: -2.7519, lng: 111.9189, zoom: 12, desc: 'Provinsi terluas di Pulau Kalimantan dengan ekosistem hutan rawa gambut dan pusat konservasi orangutan.' },
            { id: 'kalsel', name: 'Kalimantan Selatan', capital: 'Banjarbaru', island: 'Kalimantan', zone: 'WITA', area: '38.744 km²', pop: '4,22 Juta', iconName: 'Pasar Terapung Lok Baintan & Martapura', lat: -3.2897, lng: 114.6644, zoom: 15, desc: 'Dikenal sebagai Bumi Lambung Mangkurat dengan budaya sungai, pasar terapung, dan pertambangan intan-batu bara.' },
            { id: 'kaltim', name: 'Kalimantan Timur', capital: 'Samarinda', island: 'Kalimantan', zone: 'WITA', area: '129.066 km²', pop: '3,91 Juta', iconName: 'Ibu Kota Nusantara (IKN) & Kepulauan Derawan', lat: -0.9636, lng: 116.7019, zoom: 14, desc: 'Lokasi pembangunan Ibu Kota Nusantara (IKN) di Sepaku serta pusat cadangan energi dan karst Sangkulirang.' },
            { id: 'kaltara', name: 'Kalimantan Utara', capital: 'Tanjung Selor', island: 'Kalimantan', zone: 'WITA', area: '75.467 km²', pop: '0,73 Juta', iconName: 'Taman Nasional Kayan Mentarang', lat: 2.8375, lng: 117.3653, zoom: 12, desc: 'Provinsi termuda di Kalimantan yang berbatasan darat langsung dengan Sabah dan Sarawak, Malaysia.' },
            { id: 'sulut', name: 'Sulawesi Utara', capital: 'Manado', island: 'Sulawesi', zone: 'WITA', area: '13.851 km²', pop: '2,68 Juta', iconName: 'Taman Laut Bunaken', lat: 1.6214, lng: 124.7567, zoom: 13, desc: 'Ujung utara Semenanjung Minahasa yang terkenal dengan dinding terumbu karang bawah laut Bunaken.' },
            { id: 'gorontalo', name: 'Gorontalo', capital: 'Gorontalo', island: 'Sulawesi', zone: 'WITA', area: '11.257 km²', pop: '1,21 Juta', iconName: 'Danau Limboto & Benteng Otanaha', lat: 0.5833, lng: 122.9833, zoom: 13, desc: 'Terletak di lengan utara Sulawesi menghadap Teluk Tomini dengan ekosistem hiu paus Botubarani.' },
            { id: 'sulteng', name: 'Sulawesi Tengah', capital: 'Palu', island: 'Sulawesi', zone: 'WITA', area: '61.841 km²', pop: '3,08 Juta', iconName: 'Lembah Bada Lore Lindu & Teluk Palu', lat: -0.8917, lng: 119.8707, zoom: 13, desc: 'Wilayah dengan struktur sesar aktif Palu-Koro, patung megalitikum Lembah Bada, dan industri hilirisasi nikel.' },
            { id: 'sulbar', name: 'Sulawesi Barat', capital: 'Mamuju', island: 'Sulawesi', zone: 'WITA', area: '16.787 km²', pop: '1,48 Juta', iconName: 'Teluk Mamuju & Pulau Karampuang', lat: -2.6775, lng: 118.8861, zoom: 13, desc: 'Berhadapan langsung dengan Selat Makassar yang menjadi jalur utama Arus Lintas Indonesia (ARLINDO).' },
            { id: 'sulsel', name: 'Sulawesi Selatan', capital: 'Makassar', island: 'Sulawesi', zone: 'WITA', area: '46.717 km²', pop: '9,36 Juta', iconName: 'Karst Rammang-Rammang Maros & Pantai Losari', lat: -4.9258, lng: 119.6156, zoom: 14, desc: 'Hub maritim dan penerbangan utama Kawasan Timur Indonesia dengan gugusan karst menara terbesar kedua di dunia.' },
            { id: 'sultra', name: 'Sulawesi Tenggara', capital: 'Kendari', island: 'Sulawesi', zone: 'WITA', area: '38.067 km²', pop: '2,74 Juta', iconName: 'Kepulauan Karang Wakatobi', lat: -5.3167, lng: 123.5833, zoom: 12, desc: 'Memiliki Cagar Biosfer Laut Wakatobi dan cadangan aspal alam terbesar di Pulau Buton.' },
            { id: 'maluku', name: 'Maluku', capital: 'Ambon', island: 'Maluku', zone: 'WIT', area: '46.914 km²', pop: '1,90 Juta', iconName: 'Kepulauan Banda & Gunung Api Banda', lat: -4.5250, lng: 129.8981, zoom: 13, desc: 'Provinsi kepulauan di Laut Banda yang bersejarah sebagai pusat perdagangan pala dan cengkeh dunia.' },
            { id: 'malut', name: 'Maluku Utara', capital: 'Sofifi', island: 'Maluku', zone: 'WIT', area: '31.982 km²', pop: '1,34 Juta', iconName: 'Gunung Gamalama Ternate & Tidore', lat: 0.8083, lng: 127.3250, zoom: 13, desc: 'Deretan pulau gunung api aktif Ternate-Tidore dengan benteng maritim bersejarah dan cadangan nikel.' },
            { id: 'papua', name: 'Papua', capital: 'Jayapura', island: 'Papua', zone: 'WIT', area: '82.680 km²', pop: '1,08 Juta', iconName: 'Danau Sentani & Jembatan Youtefa', lat: -2.6000, lng: 140.5667, zoom: 13, desc: 'Berada di pesisir utara Tanah Papua berbatasan langsung dengan Papua Nugini dan Samudra Pasifik.' },
            { id: 'papbar', name: 'Papua Barat', capital: 'Manokwari', island: 'Papua', zone: 'WIT', area: '60.275 km²', pop: '0,56 Juta', iconName: 'Teluk Cenderawasih & Pegunungan Arfak', lat: -0.8615, lng: 134.0620, zoom: 13, desc: 'Memiliki taman nasional laut terluas di Indonesia di Teluk Cenderawasih sebagai habitat hiu paus.' },
            { id: 'papteng', name: 'Papua Tengah', capital: 'Nabire', island: 'Papua', zone: 'WIT', area: '61.072 km²', pop: '1,43 Juta', iconName: 'Puncak Jaya (4.884 mdpl) & Gletser Tropis', lat: -4.0833, lng: 137.1833, zoom: 13, desc: 'Lokasi Puncak Jaya (Carstensz Pyramid) sebagai titik tertinggi di Indonesia dengan fenomena salju abadi tropis.' },
            { id: 'pappeg', name: 'Papua Pegunungan', capital: 'Wamena', island: 'Papua', zone: 'WIT', area: '51.213 km²', pop: '1,46 Juta', iconName: 'Lembah Baliem Jayawijaya', lat: -4.0981, lng: 138.9481, zoom: 13, desc: 'Satu-satunya provinsi tanpa garis pantai (landlocked) di Indonesia yang berada di lembah pegunungan tengah.' },
            { id: 'papsel', name: 'Papua Selatan', capital: 'Merauke', island: 'Papua', zone: 'WIT', area: '117.849 km²', pop: '0,53 Juta', iconName: 'Taman Nasional Wasur & Titik 0 Merauke', lat: -8.4932, lng: 140.4018, zoom: 12, desc: 'Wilayah paling timur Indonesia dengan bentang alam sabana rawa luas Taman Nasional Wasur.' },
            { id: 'papbd', name: 'Papua Barat Daya', capital: 'Sorong', island: 'Papua', zone: 'WIT', area: '39.122 km²', pop: '0,61 Juta', iconName: 'Kepulauan Karst Piaynemo Raja Ampat', lat: -0.5256, lng: 130.5289, zoom: 13, desc: 'Rumah bagi Raja Ampat yang menyimpan lebih dari 75% spesies terumbu karang keras dunia.' }
        ];

        const SATELLITE_PRESETS = [
            { title: 'Kaldera Bromo Tengger Semeru', lat: -7.9425, lng: 112.9530, zoom: 13, desc: 'Kompleks vulkanik aktif di Jawa Timur dengan kaldera lautan pasir seluas 10 km dan Gunung Semeru (3.676 mdpl).', cover: 'Kawah Vulkanik & Pasir', ndvi: '0.24 (Jarang)', temp: '16.4 °C', elev: '2.329 mdpl (WIB)' },
            { title: 'Kepulauan Karst Raja Ampat', lat: -0.5256, lng: 130.5289, zoom: 13, desc: 'Gugusan menara karst dan laguna biru toska di Papua Barat Daya sebagai pusat segitiga terumbu karang dunia.', cover: 'Karst & Terumbu Karang', ndvi: '0.78 (Lebat)', temp: '28.9 °C', elev: '12 mdpl (WIT)' },
            { title: 'Kaldera Supervulkan Danau Toba', lat: 2.6845, lng: 98.8588, zoom: 11, desc: 'Danau kaldera tekto-vulkanik raksasa di Sumatra Utara hasil erupsi dahsyat 74.000 tahun lalu.', cover: 'Perairan Kaldera & Pinus', ndvi: '0.66 (Sedang)', temp: '21.5 °C', elev: '905 mdpl (WIB)' },
            { title: 'Ibu Kota Nusantara (IKN)', lat: -0.9636, lng: 116.7019, zoom: 14, desc: 'Kawasan inti pusat pemerintahan baru di Penajam Paser Utara, Kalimantan Timur dengan konsep kota hutan.', cover: 'Hutan Tropis & Urban', ndvi: '0.71 (Hijau)', temp: '27.8 °C', elev: '65 mdpl (WITA)' },
            { title: 'Puncak Jaya & Gletser Carstensz', lat: -4.0833, lng: 137.1833, zoom: 13, desc: 'Puncak tertinggi di Indonesia (4.884 mdpl) di Papua Tengah yang memiliki lapisan es abadi di garis khatulistiwa.', cover: 'Batuan Gamping & Es', ndvi: '0.08 (Nival)', temp: '-2.1 °C', elev: '4.884 mdpl (WIT)' }
        ];

        function initSatelliteMap() {
            const mapEl = document.getElementById('mainSatelliteMap');
            if (!mapEl || typeof L === 'undefined') return;

            satelliteMap = L.map('mainSatelliteMap', { zoomControl: true }).setView([-2.5, 118.0], 5);
            L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
                attribution: 'Tiles &copy; Esri &mdash; Atlas Nusantara by: Azril',
                maxZoom: 18
            }).addTo(satelliteMap);

            // Lapisan tematik
            overlayLayers.tectonic = L.polyline([
                [5.5, 94.0], [-2.0, 99.5], [-6.5, 104.5], [-8.8, 112.0], [-9.5, 120.0], [-7.0, 130.0], [-3.5, 135.0]
            ], { color: '#f43f5e', weight: 3, dashArray: '8, 6' });

            overlayLayers.biogeography = L.layerGroup([
                L.polyline([[1.5, 119.0], [-2.5, 118.2], [-8.5, 115.8]], { color: '#f59e0b', weight: 3, dashArray: '6, 6' }),
                L.polyline([[2.0, 127.5], [-3.0, 127.0], [-9.5, 129.5]], { color: '#10b981', weight: 3, dashArray: '6, 6' })
            ]);

            overlayLayers.alki = L.layerGroup([
                L.polyline([[4.0, 108.0], [-2.5, 107.5], [-6.2, 105.6]], { color: '#38bdf8', weight: 2.5 }),
                L.polyline([[2.0, 119.5], [-4.0, 118.5], [-8.7, 115.7]], { color: '#38bdf8', weight: 2.5 }),
                L.polyline([[3.0, 128.5], [-4.5, 128.0], [-9.5, 126.0]], { color: '#38bdf8', weight: 2.5 })
            ]);

            // Marker 38 Provinsi
            PROVINCES_38.forEach(p => {
                const m = L.circleMarker([p.lat, p.lng], {
                    radius: 5,
                    color: '#fbbf24',
                    fillColor: '#10b981',
                    fillOpacity: 0.9,
                    weight: 1.5
                }).addTo(satelliteMap);
                m.bindPopup(`<strong>${p.name}</strong><br><span style="font-size:11px">${p.iconName}</span>`);
                m.on('click', () => {
                    updateTelemetryPanel(p.lat, p.lng, `${p.name} — ${p.iconName}`, p.desc, 'Bentang Alam Ikonik', '0.68 (Sehat)', '26.8 °C', `${p.capital} (${p.zone})`);
                });
            });

            satelliteMap.on('click', (e) => {
                const { lat, lng } = e.latlng;
                if (measureMode) {
                    addMeasurePoint(lat, lng);
                    return;
                }
                const estTemp = (29.5 - Math.abs(lat) * 0.25).toFixed(1);
                const estNdvi = (0.45 + Math.abs(Math.sin(lat + lng)) * 0.42).toFixed(2);
                const zone = lng < 115 ? 'WIB' : (lng < 130 ? 'WITA' : 'WIT');
                updateTelemetryPanel(
                    lat, lng,
                    `Titik Pengamatan Satelit (${lat.toFixed(3)}°, ${lng.toFixed(3)}°)`,
                    'Pembacaan telemetri langsung dari citra satelit resolusi tinggi untuk analisis tutupan lahan dan kondisi termal permukaan.',
                    estNdvi > 0.65 ? 'Vegetasi Tropis / Hutan' : 'Permukiman / Perairan',
                    `${estNdvi} (Terukur)`,
                    `${estTemp} °C`,
                    `Zona ${zone}`
                );
            });

            const pillsEl = document.getElementById('satellitePresetPills');
            if (pillsEl) {
                pillsEl.innerHTML = SATELLITE_PRESETS.map((st, idx) => `
                    <button onclick="flyToPreset(${idx})" class="px-2.5 py-1 rounded-lg bg-teal-50 dark:bg-slate-800 hover:bg-teal-700 hover:text-white text-teal-900 dark:text-teal-200 text-[11px] font-bold transition">
                        🛰️ ${st.title.split(' ')[0]} ${st.title.split(' ')[1] || ''}
                    </button>
                `).join('');
            }

            flyToPreset(0);
        }

        function updateTelemetryPanel(lat, lng, title, desc, cover, ndvi, temp, elev) {
            document.getElementById('telemetryCoords').textContent = `${lat.toFixed(4)}°, ${lng.toFixed(4)}°`;
            document.getElementById('telemetryTitle').textContent = title;
            document.getElementById('telemetryDesc').textContent = desc;
            document.getElementById('telemetryLandCover').textContent = cover;
            document.getElementById('telemetryNdvi').textContent = ndvi;
            document.getElementById('telemetryTemp').textContent = temp;
            document.getElementById('telemetryElev').textContent = elev;
            document.getElementById('telemetrySatellitePreview').innerHTML = buildSatelliteCardVisual(lat, lng, 13, 'Citra Satelit Esri', title, 'h-32');
        }

        function flyToLocation(lat, lng, zoom, title, desc, cover, ndvi, temp, elev) {
            if (satelliteMap) {
                satelliteMap.flyTo([lat, lng], zoom, { duration: 1.5 });
                if (activeMarker) satelliteMap.removeLayer(activeMarker);
                activeMarker = L.marker([lat, lng]).addTo(satelliteMap).bindPopup(`<strong>${title}</strong>`).openPopup();
            }
            updateTelemetryPanel(lat, lng, title, desc, cover, ndvi, temp, elev);
        }

        function flyToPreset(idx) {
            const st = SATELLITE_PRESETS[idx];
            if (!st) return;
            flyToLocation(st.lat, st.lng, st.zoom, st.title, st.desc, st.cover, st.ndvi, st.temp, st.elev);
        }

        function filterIsland(island, btnEl) {
            selectedIslandFilter = island;
            document.querySelectorAll('.island-filter-btn').forEach(b => {
                b.className = 'island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200';
            });
            if (btnEl) btnEl.className = 'island-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold bg-teal-800 text-white';
            renderProvincesGrid();
        }

        function renderProvincesGrid() {
            const grid = document.getElementById('provincesGrid');
            if (!grid) return;
            const q = (document.getElementById('provinceSearchInput')?.value || '').toLowerCase();
            const list = PROVINCES_38.filter(p => {
                const matchIsland = selectedIslandFilter === 'Semua' || p.island === selectedIslandFilter;
                const matchQ = !q || p.name.toLowerCase().includes(q) || p.capital.toLowerCase().includes(q) || p.iconName.toLowerCase().includes(q);
                return matchIsland && matchQ;
            });

            grid.innerHTML = list.map(p => {
                const isCompared = comparedProvinces.includes(p.id);
                return `
                    <div class="bg-slate-50 dark:bg-nusantara-cardDark rounded-2xl p-4 border border-slate-200 dark:border-slate-800 shadow-sm hover:shadow-md transition flex flex-col justify-between space-y-3">
                        <div class="space-y-2.5">
                            ${buildSatelliteCardVisual(p.lat, p.lng, p.zoom, `${p.island} • ${p.zone}`, p.iconName, 'h-36')}
                            <div>
                                <div class="flex items-center justify-between">
                                    <h3 class="text-base font-extrabold text-slate-900 dark:text-white">${p.name}</h3>
                                    <span class="text-[11px] font-bold text-teal-700 dark:text-teal-300">${p.capital}</span>
                                </div>
                                <p class="text-xs text-slate-600 dark:text-slate-300 mt-1 line-clamp-2">${p.desc}</p>
                            </div>
                        </div>
                        <div class="pt-2 border-t border-slate-200/80 dark:border-slate-800 flex items-center justify-between gap-2">
                            <button onclick="openProvinceDetail('${p.id}')" class="flex-1 py-2 px-3 rounded-xl bg-teal-800 hover:bg-teal-700 text-white text-xs font-bold transition">
                                Detail & Peta
                            </button>
                            <button onclick="toggleCompareProvince('${p.id}')" class="py-2 px-2.5 rounded-xl text-xs font-bold border transition ${isCompared ? 'bg-amber-400 text-teal-950 border-amber-400' : 'bg-white dark:bg-slate-800 border-slate-300 dark:border-slate-700'}" title="Bandingkan">
                                ${isCompared ? '✓' : '+'}
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function openProvinceDetail(id) {
            const p = PROVINCES_38.find(item => item.id === id);
            if (!p) return;
            document.getElementById('modalHeaderBadge').textContent = `PROFIL PROVINSI • ${p.island.toUpperCase()}`;
            document.getElementById('modalBodyContent').innerHTML = `
                <div class="space-y-4">
                    ${buildSatelliteCardVisual(p.lat, p.lng, p.zoom, `Citra Satelit ${p.iconName}`, `${p.name} — Ibu Kota ${p.capital}`, 'h-56')}
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 text-xs">
                        <div class="p-3 rounded-xl bg-slate-100 dark:bg-slate-800"><div class="text-slate-500">Ibu Kota</div><div class="font-extrabold mt-0.5">${p.capital}</div></div>
                        <div class="p-3 rounded-xl bg-slate-100 dark:bg-slate-800"><div class="text-slate-500">Luas Wilayah</div><div class="font-extrabold font-mono mt-0.5">${p.area}</div></div>
                        <div class="p-3 rounded-xl bg-slate-100 dark:bg-slate-800"><div class="text-slate-500">Penduduk</div><div class="font-extrabold font-mono mt-0.5">${p.pop}</div></div>
                        <div class="p-3 rounded-xl bg-slate-100 dark:bg-slate-800"><div class="text-slate-500">Zona Waktu</div><div class="font-extrabold mt-0.5">${p.zone}</div></div>
                    </div>
                    <p class="text-sm text-slate-700 dark:text-slate-200 leading-relaxed">${p.desc}</p>
                    <button onclick="closeUniversalModal(); document.getElementById('satelit')?.scrollIntoView({behavior:'smooth'}); flyToLocation(${p.lat}, ${p.lng}, ${p.zoom}, '${p.name} — ${p.iconName}', '${p.desc.replace(/'/g, "\\'")}', 'Ikon Provinsi', '0.69', '27.2 °C', '${p.capital} (${p.zone})');"
                        class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-extrabold">
                        🛰️ Terbang ke Lokasi Ini di Peta Satelit Utama
                    </button>
                </div>
            `;
            openUniversalModal();
        }

        function toggleCompareProvince(id) {
            if (comparedProvinces.includes(id)) {
                comparedProvinces = comparedProvinces.filter(x => x !== id);
            } else {
                if (comparedProvinces.length >= 3) {
                    showToast('Maksimal 3 provinsi dapat dibandingkan sekaligus.');
                    return;
                }
                comparedProvinces.push(id);
            }
            localStorage.setItem('azril_atlas_compare', JSON.stringify(comparedProvinces));
            const badge = document.getElementById('compareCountBadge');
            if (badge) badge.textContent = comparedProvinces.length;
            renderProvincesGrid();
        }

        function openCompareModal() {
            const selected = PROVINCES_38.filter(p => comparedProvinces.includes(p.id));
            document.getElementById('modalHeaderBadge').textContent = 'PERBANDINGAN SPASIAL ANTAR PROVINSI';
            if (selected.length === 0) {
                document.getElementById('modalBodyContent').innerHTML = `<p class="text-sm text-slate-600 dark:text-slate-300">Belum ada provinsi yang dipilih. Klik tombol <strong>+</strong> pada kartu provinsi di Modul 02 untuk membandingkan hingga 3 provinsi sekaligus.</p>`;
            } else {
                document.getElementById('modalBodyContent').innerHTML = `
                    <div class="grid md:grid-cols-${selected.length} gap-4">
                        ${selected.map(p => `
                            <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700 space-y-2 text-xs">
                                ${buildSatelliteCardVisual(p.lat, p.lng, p.zoom, p.island, p.name, 'h-32')}
                                <div class="font-extrabold text-base">${p.name}</div>
                                <div><strong>Ibu Kota:</strong> ${p.capital}</div>
                                <div><strong>Luas:</strong> ${p.area}</div>
                                <div><strong>Penduduk:</strong> ${p.pop}</div>
                                <div><strong>Zona Waktu:</strong> ${p.zone}</div>
                                <div><strong>Ikon Utama:</strong> ${p.iconName}</div>
                            </div>
                        `).join('')}
                    </div>
                `;
            }
            openUniversalModal();
        }

        function saveTopicNote(topicId) {
            topicNotes[topicId] = document.getElementById('topicNoteTextarea')?.value || '';
            localStorage.setItem('azril_atlas_notes', JSON.stringify(topicNotes));
            showToast('Catatan materi berhasil disimpan!');
        }

        function toggleTopicComplete(topicId) {
            if (completedTopics.includes(topicId)) {
                completedTopics = completedTopics.filter(id => id !== topicId);
            } else {
                completedTopics.push(topicId);
            }
            localStorage.setItem('azril_atlas_completed', JSON.stringify(completedTopics));
            updateStudyProgressUI();
            renderTopicsList(false);
        }

        function toggleTopicBookmark(topicId) {
            if (bookmarkedTopics.includes(topicId)) {
                bookmarkedTopics = bookmarkedTopics.filter(id => id !== topicId);
            } else {
                bookmarkedTopics.push(topicId);
            }
            localStorage.setItem('azril_atlas_bookmarks', JSON.stringify(bookmarkedTopics));
            updateStudyProgressUI();
            renderTopicsList(false);
        }

        function updateStudyProgressUI() {
            const txt = document.getElementById('studyProgressText');
            const bar = document.getElementById('studyProgressBar');
            const bm = document.getElementById('bookmarkCountText');
            if (txt) txt.textContent = `${completedTopics.length} / 470 Topik`;
            if (bar) bar.style.width = `${Math.min(100, (completedTopics.length / 470) * 100).toFixed(1)}%`;
            if (bm) bm.textContent = bookmarkedTopics.length;
        }

        // =========================================================================
        // 3. KONTROL LANJUTAN PETA SATELIT, BEFORE-AFTER SLIDER & PENCARIAN GLOBAL
        // =========================================================================
        function setSpectralMode(mode, btnEl) {
            const mapEl = document.getElementById('mainSatelliteMap');
            if (mapEl) {
                mapEl.classList.remove('spectral-rgb', 'spectral-ndvi', 'spectral-thermal', 'spectral-bathymetry');
                mapEl.classList.add(`spectral-${mode}`);
            }
            document.querySelectorAll('.spectral-btn').forEach(b => {
                b.className = 'spectral-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200';
            });
            if (btnEl) btnEl.className = 'spectral-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-teal-700 text-white';
            showToast(`Sensor spektral diubah ke mode ${mode.toUpperCase()}`);
        }

        function toggleMapOverlay(key, btnEl) {
            if (!satelliteMap || !overlayLayers[key]) return;
            if (satelliteMap.hasLayer(overlayLayers[key])) {
                satelliteMap.removeLayer(overlayLayers[key]);
                btnEl?.classList.remove('ring-2', 'ring-teal-500');
            } else {
                overlayLayers[key].addTo(satelliteMap);
                btnEl?.classList.add('ring-2', 'ring-teal-500');
            }
        }

        function toggleMeasureMode() {
            measureMode = !measureMode;
            const btn = document.getElementById('measureBtn');
            const box = document.getElementById('measureResultBox');
            if (btn) btn.classList.toggle('bg-amber-400', measureMode);
            if (box) box.classList.toggle('hidden', !measureMode);
            showToast(measureMode ? 'Mode Ukur Aktif: Klik beberapa titik di peta!' : 'Mode Ukur Dinonaktifkan');
        }

        function addMeasurePoint(lat, lng) {
            measurePoints.push([lat, lng]);
            if (measurePolyline && satelliteMap) satelliteMap.removeLayer(measurePolyline);
            if (satelliteMap) {
                measurePolyline = L.polyline(measurePoints, { color: '#fbbf24', weight: 3 }).addTo(satelliteMap);
            }
            let totalMeters = 0;
            for (let i = 1; i < measurePoints.length; i++) {
                totalMeters += L.latLng(measurePoints[i - 1]).distanceTo(L.latLng(measurePoints[i]));
            }
            const km = totalMeters / 1000;
            const areaKm2 = measurePoints.length >= 3 ? Math.pow(km / 4, 2) : 0;
            const dEl = document.getElementById('measureDistanceText');
            const aEl = document.getElementById('measureAreaText');
            if (dEl) dEl.textContent = `Jarak Total: ${km.toFixed(2)} km (${measurePoints.length} titik)`;
            if (aEl) aEl.textContent = `Estimasi Luas Poligon: ${areaKm2.toFixed(2)} km²`;
        }

        function clearMeasurements() {
            measurePoints = [];
            if (measurePolyline && satelliteMap) satelliteMap.removeLayer(measurePolyline);
            measurePolyline = null;
            const dEl = document.getElementById('measureDistanceText');
            const aEl = document.getElementById('measureAreaText');
            if (dEl) dEl.textContent = 'Jarak Total: 0.00 km';
            if (aEl) aEl.textContent = 'Estimasi Luas Poligon: 0.00 km²';
        }

        function toggleAutoTour() {
            const btn = document.getElementById('autoTourBtn');
            if (autoTourTimer) {
                clearInterval(autoTourTimer);
                autoTourTimer = null;
                if (btn) btn.innerHTML = '<span>▶ Jelajah Udara Otomatis</span>';
                showToast('Jelajah udara otomatis dihentikan.');
                return;
            }
            let tourIdx = 0;
            if (btn) btn.innerHTML = '<span>⏸ Hentikan Jelajah</span>';
            flyToPreset(0);
            autoTourTimer = setInterval(() => {
                tourIdx = (tourIdx + 1) % SATELLITE_PRESETS.length;
                flyToPreset(tourIdx);
            }, 4500);
        }

        function goToManualCoord() {
            const lat = parseFloat(document.getElementById('manualLatInput')?.value || '');
            const lng = parseFloat(document.getElementById('manualLngInput')?.value || '');
            if (isNaN(lat) || isNaN(lng)) {
                showToast('Masukkan nilai Lintang dan Bujur yang valid!');
                return;
            }
            flyToLocation(lat, lng, 12, `Koordinat Manual (${lat.toFixed(3)}°, ${lng.toFixed(3)}°)`, 'Lokasi pengamatan koordinat manual pengguna pada sistem informasi geografis Nusantara.', 'Koordinat Kustom', '0.62', '27.0 °C', 'Terukur');
        }

        function updateTemporalYear(year) {
            const lbl = document.getElementById('temporalYearLabel');
            const note = document.getElementById('temporalNote');
            if (lbl) lbl.textContent = year == 2026 ? 'Tahun 2026 (Hari Ini)' : `Arsip Satelit Tahun ${year}`;
            if (note) {
                note.textContent = year < 2005
                    ? `Arsip Landsat-5 TM (${year}): Tutupan hutan primer lebih luas, kawasan urban masih terkonsentrasi di pusat kota lama.`
                    : year < 2020
                        ? `Arsip Landsat-8 OLI (${year}): Terlihat perluasan jaringan jalan trans-pulau dan pertumbuhan kawasan pesisir.`
                        : 'Citra resolusi tinggi Sentinel-2 & Landsat-9 menampilkan kondisi bentang alam terkini.';
            }
        }

        const BEFORE_AFTER_SCENARIOS = [
            {
                title: 'Pembangunan Ibu Kota Nusantara (IKN)',
                desc: 'Transformasi kawasan hutan produksi di Sepaku, Penajam Paser Utara, Kalimantan Timur menjadi kawasan inti pusat pemerintahan berkonsep Forest City.',
                beforeStat: '2018 • Kawasan Hutan Tanaman Industri & Lahan Terbuka',
                afterStat: '2026 • Sumbu Kebangsaan, Istana Garuda & Embung Konservasi',
                lat: -0.9636, lng: 116.7019, zoom: 14
            },
            {
                title: 'Erupsi & Pembentukan Pulau Anak Krakatau',
                desc: 'Perubahan morfologi kerucut vulkanik Anak Krakatau di Selat Sunda pasca runtuhan lereng barat daya tahun 2018 yang memicu gelombang tsunami.',
                beforeStat: '2017 • Kerucut Tinggi ±338 mdpl Sebelum Longsoran',
                afterStat: '2026 • Kaldera Laguna Baru & Pertumbuhan Kawah Aktif',
                lat: -6.1021, lng: 105.4230, zoom: 13
            },
            {
                title: 'Ekspansi Reklamasi & Pesisir Utara Jakarta',
                desc: 'Dinamika garis pantai Teluk Jakarta serta pembangunan tanggul pengaman pesisir untuk mitigasi penurunan muka tanah dan banjir rob.',
                beforeStat: '1995 • Garis Pantai Alami & Ekosistem Tambak Pesisir',
                afterStat: '2026 • Pulau Reklamasi, Pelabuhan Modern & Tanggul Laut',
                lat: -6.1050, lng: 106.7950, zoom: 13
            }
        ];

        function initBeforeAfterSlider() {
            const tabs = document.getElementById('beforeAfterTabs');
            if (!tabs) return;
            tabs.innerHTML = BEFORE_AFTER_SCENARIOS.map((s, idx) => `
                <button onclick="selectBeforeAfterScenario(${idx})" class="ba-tab-btn px-3 py-1.5 rounded-xl text-xs font-bold transition ${idx === 0 ? 'bg-teal-800 text-white' : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200'}">
                    ${s.title.split(' ').slice(0, 3).join(' ')}
                </button>
            `).join('');
            selectBeforeAfterScenario(0);
        }

        function selectBeforeAfterScenario(idx) {
            const sc = BEFORE_AFTER_SCENARIOS[idx];
            if (!sc) return;
            document.querySelectorAll('.ba-tab-btn').forEach((b, i) => {
                b.className = `ba-tab-btn px-3 py-1.5 rounded-xl text-xs font-bold transition ${i === idx ? 'bg-teal-800 text-white' : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200'}`;
            });
            document.getElementById('baScenarioTitle').textContent = sc.title;
            document.getElementById('baScenarioDesc').textContent = sc.desc;
            document.getElementById('baBeforeStat').textContent = sc.beforeStat;
            document.getElementById('baAfterStat').textContent = sc.afterStat;

            const tileUrl = getEsriSatelliteTileUrl(sc.lat, sc.lng, sc.zoom);
            const fallback = `https://placehold.co/800x400/0f3d3e/ffffff?text=${encodeURIComponent(sc.title)}`;
            document.getElementById('afterLayerContent').innerHTML = `
                <img src="${tileUrl}" onerror="this.onerror=null;this.src='${fallback}';" class="w-full h-full object-cover">
                <span class="absolute bottom-3 right-3 px-2.5 py-1 rounded-lg bg-emerald-900/90 text-emerald-200 text-[11px] font-extrabold">CITRA TERKINI (2026)</span>
            `;
            document.getElementById('beforeLayerContent').innerHTML = `
                <img src="${tileUrl}" onerror="this.onerror=null;this.src='${fallback}';" class="w-full h-full object-cover sepia contrast-110 brightness-90">
                <span class="absolute bottom-3 left-3 px-2.5 py-1 rounded-lg bg-amber-900/90 text-amber-200 text-[11px] font-extrabold">ARSIP LAMPAU</span>
            `;
            const flyBtn = document.getElementById('baFlyBtn');
            if (flyBtn) {
                flyBtn.onclick = () => {
                    document.getElementById('satelit')?.scrollIntoView({ behavior: 'smooth' });
                    flyToLocation(sc.lat, sc.lng, sc.zoom, sc.title, sc.desc, 'Analisis Perubahan Lahan', '0.58', '27.5 °C', 'Pantauan Multitemporal');
                };
            }
        }

        function updateSplitSlider(val) {
            const clip = document.getElementById('beforeLayerClip');
            const line = document.getElementById('splitDividerLine');
            if (clip) clip.style.width = `${val}%`;
            if (line) line.style.left = `${val}%`;
        }

        function openStatModal(key) {
            const stats = {
                pulau: { title: '17.508 Pulau Nusantara', desc: 'Indonesia merupakan negara kepulauan terbesar di dunia yang membentang sepanjang ±5.120 km dari Sabang hingga Merauke dan ±1.760 km dari Miangas hingga Pulau Rote, dengan lebih dari 17.000 pulau terdaftar resmi.' },
                provinsi: { title: '38 Provinsi Administratif NKRI', desc: 'Terdiri atas 34 provinsi awal ditambah 4 Daerah Otonomi Baru (DOB) di Tanah Papua: Papua Tengah, Papua Pegunungan, Papua Selatan, dan Papua Barat Daya.' },
                gunung: { title: '127 Gunung Api Aktif (Ring of Fire)', desc: 'Terletak di pertemuan 3 lempeng tektonik aktif (Indo-Australia, Eurasia, dan Pasifik), menjadikan Indonesia memiliki sekitar 13% gunung api aktif dunia dengan tanah vulkanik yang sangat subur.' },
                luas: { title: '5,18 Juta km² Total Wilayah NKRI', desc: 'Mencakup ±1,91 juta km² wilayah daratan dan ±3,27 juta km² wilayah perairan kepulauan serta Zona Ekonomi Eksklusif (ZEE) berdasarkan Konvensi Hukum Laut PBB (UNCLOS 1982).' }
            };
            const item = stats[key];
            if (!item) return;
            document.getElementById('modalHeaderBadge').textContent = 'DATA STATISTIK GEOSPASIAL NKRI';
            document.getElementById('modalBodyContent').innerHTML = `
                <h3 class="text-xl font-extrabold text-slate-900 dark:text-white">${item.title}</h3>
                <p class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed">${item.desc}</p>
            `;
            openUniversalModal();
        }

        // =========================================================================
        // 4. FLORA & FAUNA, SUMBER DAYA ALAM, ADAT ISTIADAT & 470 ENSIKLOPEDIA
        // =========================================================================
        const BIODIVERSITY_ZONES = [
            {
                id: 'asiatis',
                name: 'Zona Asiatis (Paparan Sunda)',
                region: 'Sumatra, Jawa, Bali & Kalimantan',
                desc: 'Dipisahkan oleh Garis Wallace di sebelah timur. Didominasi mamalia berbadan besar, primata, dan hutan hujan tropis lebat berjenis Dipterocarpaceae.',
                flora: ['Rafflesia arnoldii (Bengkulu)', 'Bunga Bangkai / Amorphophallus titanum (Sumatra)', 'Meranti & Ulin Kayu Besi (Kalimantan)', 'Edelweiss Jawa / Anaphalis javanica'],
                fauna: ['Harimau Sumatra (Panthera tigris sumatrae)', 'Orangutan Kalimantan & Sumatra (Pongo pygmaeus)', 'Badak Jawa Bercula Satu (Ujung Kulon)', 'Gajah Sumatra & Bekantan']
            },
            {
                id: 'peralihan',
                name: 'Zona Peralihan (Wallacea)',
                region: 'Sulawesi, Nusa Tenggara & Kepulauan Maluku',
                desc: 'Terletak di antara Garis Wallace dan Garis Weber. Memiliki tingkat endemisitas tertinggi karena evolusi terisolasi di pulau-pulau laut dalam.',
                flora: ['Kayu Eboni Hitam Sulawesi (Diospyros celebica)', 'Cendana Wangi (Nusa Tenggara)', 'Pala & Cengkeh Endemik Kepulauan Banda', 'Lontar (Borassus flabellifer)'],
                fauna: ['Komodo (Varanus komodoensis - NTT)', 'Anoa Dataran Rendah & Pegunungan (Sulawesi)', 'Babirusa & Tarsius Spektral', 'Burung Maleo Senkawor']
            },
            {
                id: 'australis',
                name: 'Zona Australis (Paparan Sahul)',
                region: 'Papua & Kepulauan Aru',
                desc: 'Berada di sebelah timur Garis Weber. Memiliki kekerabatan ekologis dengan Benua Australia, dicirikan oleh satwa berkantung (marsupial) dan burung berbulu indah.',
                flora: ['Pohon Matoa (Pometia pinnata)', 'Sagu (Metroxylon sagu)', 'Anggrek Hitam Papua & Bakau Pesisir', 'Buah Merah (Pandanus conoideus)'],
                fauna: ['Burung Cenderawasih Kuning Besar', 'Kasuari Gelambir Ganda', 'Kanguru Pohon Mantel Emas (Dendrolagus)', 'Kuskus Tutul & Walabi']
            }
        ];
        let activeBioZone = 'asiatis';

        function renderBiodiversitySection() {
            const tabs = document.getElementById('bioZoneTabs');
            const box = document.getElementById('biodiversityContent');
            if (!tabs || !box) return;
            tabs.innerHTML = BIODIVERSITY_ZONES.map(z => `
                <button onclick="activeBioZone='${z.id}'; renderBiodiversitySection();" class="px-3.5 py-1.5 rounded-xl text-xs font-bold transition ${activeBioZone === z.id ? 'bg-emerald-700 text-white' : 'bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200'}">
                    ${z.name.split(' ')[1]}
                </button>
            `).join('');

            const zone = BIODIVERSITY_ZONES.find(z => z.id === activeBioZone) || BIODIVERSITY_ZONES[0];
            box.innerHTML = `
                <div class="bg-white dark:bg-nusantara-cardDark rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <h3 class="text-lg font-extrabold text-slate-900 dark:text-white">${zone.name}</h3>
                        <span class="px-3 py-1 rounded-full bg-emerald-100 dark:bg-emerald-950 text-emerald-800 dark:text-emerald-300 text-xs font-bold">${zone.region}</span>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300">${zone.desc}</p>
                    <div class="grid md:grid-cols-2 gap-4 pt-2">
                        <div class="p-4 rounded-xl bg-emerald-50/70 dark:bg-slate-800/70 border border-emerald-200/70 dark:border-slate-700">
                            <div class="text-xs font-extrabold text-emerald-800 dark:text-emerald-300 mb-2">🌿 Flora Khas Wilayah</div>
                            <ul class="space-y-1.5 text-xs text-slate-700 dark:text-slate-200">
                                ${zone.flora.map(f => `<li>• ${f}</li>`).join('')}
                            </ul>
                        </div>
                        <div class="p-4 rounded-xl bg-amber-50/70 dark:bg-slate-800/70 border border-amber-200/70 dark:border-slate-700">
                            <div class="text-xs font-extrabold text-amber-800 dark:text-amber-300 mb-2">🦜 Fauna Endemik Wilayah</div>
                            <ul class="space-y-1.5 text-xs text-slate-700 dark:text-slate-200">
                                ${zone.fauna.map(f => `<li>• ${f}</li>`).join('')}
                            </ul>
                        </div>
                    </div>
                </div>
            `;
        }

        const SDA_REGIONS = [
            { region: 'Sumatra', title: 'Minyak Bumi, Gas Alam, Batu Bara & Timah', detail: 'Blok Rokan Riau, gas Arun Aceh, batu bara Tanjung Enim Sumsel, timah Bangka Belitung, serta sentra kelapa sawit dan karet nasional.' },
            { region: 'Jawa', title: 'Panas Bumi (Geothermal), Pertanian Vulkanik & Industri', detail: 'PLTP Kamojang & Dieng, tanah andosol subur penghasil padi dan hortikultura, serta pusat manufaktur maritim.' },
            { region: 'Kalimantan', title: 'Batu Bara Kalori Tinggi, Hutan Tropis & Intan', detail: 'Lumbung energi batu bara nasional (Kaltim & Kalsel), kayu hutan tropis, kelapa sawit, serta tambang intan Martapura.' },
            { region: 'Sulawesi', title: 'Nikel, Aspal Alam Buton & Perikanan Pelagis', detail: 'Cadangan bijih nikel terbesar di Morowali & Sorowako untuk baterai kendaraan listrik, aspal alam Pulau Buton, serta tuna WPP 715.' },
            { region: 'Bali & Nusra', title: 'Tembaga, Emas, Energi Surya & Peternakan Sabana', detail: 'Tambang tembaga-emas Batu Hijau Sumbawa, potensi radiasi surya tertinggi untuk PLTS, serta sentra peternakan sapi & rumput laut.' },
            { region: 'Maluku & Papua', title: 'Tembaga-Emas Grasberg, Gas Tangguh & Rempah', detail: 'Tambang Grasberg Mimika (tembaga & emas), kilang LNG Tangguh Teluk Bintuni, nikel Halmahera, serta pala-cengkeh Maluku.' }
        ];
        let activeSdaFilter = 'Semua';

        function renderSdaSection() {
            const tabs = document.getElementById('sdaRegionTabs');
            const grid = document.getElementById('sdaRegionGrid');
            if (!tabs || !grid) return;
            const regions = ['Semua', ...SDA_REGIONS.map(s => s.region)];
            tabs.innerHTML = regions.map(r => `
                <button onclick="activeSdaFilter='${r}'; renderSdaSection();" class="px-3 py-1.5 rounded-xl text-xs font-bold transition ${activeSdaFilter === r ? 'bg-teal-800 text-white' : 'bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200'}">
                    ${r}
                </button>
            `).join('');

            const filtered = activeSdaFilter === 'Semua' ? SDA_REGIONS : SDA_REGIONS.filter(s => s.region === activeSdaFilter);
            grid.innerHTML = filtered.map(s => `
                <div class="p-5 rounded-2xl bg-white dark:bg-nusantara-cardDark border border-slate-200 dark:border-slate-800 shadow-sm space-y-2">
                    <span class="px-2.5 py-0.5 rounded-md bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300 text-[11px] font-extrabold">${s.region}</span>
                    <h3 class="text-base font-extrabold text-slate-900 dark:text-white">${s.title}</h3>
                    <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">${s.detail}</p>
                </div>
            `).join('');
        }

        const ADAT_NUSANTARA = [
            { island: 'Sumatra', province: 'Sumatra Barat (Minangkabau)', house: 'Rumah Gadang (Atap Bagonjong)', attire: 'Bundo Kanduang & Penghulu', dance: 'Tari Piring & Tari Pasambahan', ritual: 'Tabuik Pariaman & Sistem Matrilineal' },
            { island: 'Sumatra', province: 'Aceh', house: 'Rumoh Aceh (Panggung Kayu)', attire: 'Ulee Balang', dance: 'Tari Saman Gayo (Warisan UNESCO)', ritual: 'Peusijuek (Tepung Tawar Adat)' },
            { island: 'Jawa', province: 'DI Yogyakarta & Jawa Tengah', house: 'Rumah Joglo (Soko Guru)', attire: 'Kebaya & Beskap Batik Keraton', dance: 'Tari Bedhaya & Gambyong', ritual: 'Sekaten & Grebeg Maulud' },
            { island: 'Jawa', province: 'Jawa Barat (Sunda)', house: 'Imah Julang Ngapak', attire: 'Kebaya Sunda & Pangsi', dance: 'Tari Jaipong & Merak', ritual: 'Seren Taun (Panen Raya Padi)' },
            { island: 'Kalimantan', province: 'Kalimantan (Suku Dayak)', house: 'Rumah Betang / Lamin Panjang', attire: 'King Baba & King Bibinge', dance: 'Tari Hudoq & Tari Gantar', ritual: 'Upacara Tiwah & Erau Kutai' },
            { island: 'Sulawesi', province: 'Sulawesi Selatan (Toraja & Bugis)', house: 'Tongkonan & Bola Soba', attire: 'Baju Bodo & Pokko', dance: 'Tari Pakarena & Ma’gellu', ritual: 'Rambu Solo’ & Budaya Siri’ na Pacce' },
            { island: 'Bali & Nusra', province: 'Bali', house: 'Gapura Candi Bentar & Bale Daja', attire: 'Payas Agung & Udeng', dance: 'Tari Kecak, Pendet & Legong', ritual: 'Ngaben, Nyepi & Sistem Irigasi Subak' },
            { island: 'Maluku & Papua', province: 'Papua Pegunungan & Maluku', house: 'Honai & Baileo', attire: 'Koteka / Rok Rumbai & Baju Cele', dance: 'Tari Yospan & Cakalele', ritual: 'Bakar Batu (Barapen) & Tradisi Sasi Laut' }
        ];

        function renderAdatGrid() {
            const grid = document.getElementById('adatGrid');
            if (!grid) return;
            const q = (document.getElementById('adatSearchInput')?.value || '').toLowerCase();
            const list = ADAT_NUSANTARA.filter(a => {
                const matchIsland = selectedAdatIsland === 'Semua' || a.island === selectedAdatIsland;
                const matchQ = !q || a.province.toLowerCase().includes(q) || a.house.toLowerCase().includes(q) || a.dance.toLowerCase().includes(q) || a.ritual.toLowerCase().includes(q);
                return matchIsland && matchQ;
            });
            grid.innerHTML = list.map(a => `
                <div class="p-5 rounded-2xl bg-white dark:bg-nusantara-cardDark border border-slate-200 dark:border-slate-800 shadow-sm space-y-2.5 text-xs">
                    <div class="flex items-center justify-between">
                        <span class="px-2.5 py-0.5 rounded-md bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 font-extrabold">${a.island}</span>
                        <span class="font-bold text-slate-500">${a.province}</span>
                    </div>
                    <h3 class="text-base font-extrabold text-slate-900 dark:text-white">${a.house}</h3>
                    <div class="space-y-1 text-slate-600 dark:text-slate-300">
                        <div><strong>Pakaian Adat:</strong> ${a.attire}</div>
                        <div><strong>Tarian Daerah:</strong> ${a.dance}</div>
                        <div><strong>Upacara & Tradisi:</strong> ${a.ritual}</div>
                    </div>
                </div>
            `).join('');
        }

        // Generator 470 Topik Ensiklopedia Kebumian Indonesia
        const TOPIC_CATEGORIES = ['Semua', 'Litosfer & Vulkanologi', 'Atmosfer & Iklim', 'Hidrosfer & Kelautan', 'Biosfer & Konservasi', 'Antroposfer & Demografi', 'Penginderaan Jauh & SIG'];
        const ALL_470_TOPICS = (() => {
            const seeds = [
                { cat: 'Litosfer & Vulkanologi', base: 'Subduksi Lempeng Indo-Australia & Eurasia', detail: 'Pertemuan lempeng samudra yang menyusup ke bawah lempeng benua membentuk palung laut dalam dan busur gunung api aktif.' },
                { cat: 'Atmosfer & Iklim', base: 'Dinamika Angin Muson & Fenomena ENSO', detail: 'Pola angin musiman Asia-Australia serta pengaruh El Niño dan La Niña terhadap curah hujan dan kekeringan di Indonesia.' },
                { cat: 'Hidrosfer & Kelautan', base: 'Arus Lintas Indonesia (ARLINDO) & ALKI', detail: 'Perpindahan massa air hangat dari Samudra Pasifik menuju Samudra Hindia melalui Selat Makassar dan Laut Banda.' },
                { cat: 'Biosfer & Konservasi', base: 'Garis Wallace, Weber & Keanekaragaman Hayati', detail: 'Pembagian zona biogeografi Nusantara yang memisahkan fauna Asiatis, Peralihan Wallacea, dan Australis.' },
                { cat: 'Antroposfer & Demografi', base: 'Bonus Demografi & Sebaran Penduduk Nusantara', detail: 'Analisis struktur umur produktif penduduk Indonesia serta pemerataan pembangunan pusat pertumbuhan wilayah.' },
                { cat: 'Penginderaan Jauh & SIG', base: 'Interpretasi Citra Multispektral & Indeks NDVI', detail: 'Pemanfaatan sensor satelit optik dan radar untuk pemetaan tutupan hutan, mitigasi bencana, dan tata ruang.' }
            ];
            const items = [];
            for (let i = 1; i <= 470; i++) {
                const s = seeds[(i - 1) % seeds.length];
                const prov = PROVINCES_38[(i - 1) % PROVINCES_38.length];
                items.push({
                    id: i,
                    category: s.cat,
                    title: `Topik #${i}: ${s.base} — Studi Wilayah ${prov.name}`,
                    summary: `${s.detail} Kajian spasial mendalam berfokus pada karakteristik geografis ${prov.iconName} di Provinsi ${prov.name} (${prov.island}).`,
                    prov
                });
            }
            return items;
        })();

        let selectedTopicCategory = 'Semua';
        let onlyBookmarkedTopics = false;
        let visibleTopicsLimit = 12;

        function renderTopicCategories() {
            const box = document.getElementById('topicCategoryPills');
            if (!box) return;
            box.innerHTML = TOPIC_CATEGORIES.map(cat => `
                <button onclick="selectedTopicCategory='${cat}'; renderTopicCategories(); renderTopicsList(true);" class="px-3 py-1.5 rounded-xl text-xs font-bold transition ${selectedTopicCategory === cat ? 'bg-teal-800 text-white' : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200'}">
                    ${cat}
                </button>
            `).join('');
        }

        function toggleBookmarkFilter(btnEl) {
            onlyBookmarkedTopics = !onlyBookmarkedTopics;
            btnEl?.classList.toggle('ring-2', onlyBookmarkedTopics);
            btnEl?.classList.toggle('ring-amber-500', onlyBookmarkedTopics);
            renderTopicsList(true);
        }

        function loadMoreTopics() {
            visibleTopicsLimit += 12;
            renderTopicsList(false);
        }

        function renderTopicsList(resetLimit) {
            if (resetLimit) visibleTopicsLimit = 12;
            const grid = document.getElementById('topicsGrid');
            if (!grid) return;
            const q = (document.getElementById('topicSearchInput')?.value || '').toLowerCase();
            const filtered = ALL_470_TOPICS.filter(t => {
                const matchCat = selectedTopicCategory === 'Semua' || t.category === selectedTopicCategory;
                const matchBm = !onlyBookmarkedTopics || bookmarkedTopics.includes(t.id);
                const matchQ = !q || t.title.toLowerCase().includes(q) || t.summary.toLowerCase().includes(q);
                return matchCat && matchBm && matchQ;
            });

            const slice = filtered.slice(0, visibleTopicsLimit);
            grid.innerHTML = slice.map(t => {
                const done = completedTopics.includes(t.id);
                const bm = bookmarkedTopics.includes(t.id);
                return `
                    <div class="p-4 rounded-2xl bg-white dark:bg-nusantara-cardDark border ${done ? 'border-emerald-500/60' : 'border-slate-200 dark:border-slate-800'} shadow-sm flex flex-col justify-between space-y-3">
                        <div class="space-y-1.5">
                            <div class="flex items-center justify-between gap-2">
                                <span class="text-[10px] font-extrabold uppercase tracking-wider text-teal-700 dark:text-teal-300">${t.category}</span>
                                <button onclick="toggleTopicBookmark(${t.id})" class="text-sm ${bm ? 'text-amber-400' : 'text-slate-400'}" title="Simpan Topik">★</button>
                            </div>
                            <h3 class="text-sm font-extrabold text-slate-900 dark:text-white leading-snug">${t.title}</h3>
                            <p class="text-xs text-slate-600 dark:text-slate-300 line-clamp-2">${t.summary}</p>
                        </div>
                        <div class="pt-2 border-t border-slate-100 dark:border-slate-800 flex items-center justify-between gap-2">
                            <button onclick="openTopicModal(${t.id})" class="px-3 py-1.5 rounded-lg bg-teal-800 hover:bg-teal-700 text-white text-xs font-bold">Baca Artikel</button>
                            <button onclick="toggleTopicComplete(${t.id})" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold ${done ? 'bg-emerald-100 text-emerald-800 dark:bg-emerald-950 dark:text-emerald-300' : 'bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300'}">
                                ${done ? '✓ Selesai' : 'Tandai Selesai'}
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            const loadBtn = document.getElementById('loadMoreTopicsBtn');
            if (loadBtn) {
                loadBtn.classList.toggle('hidden', slice.length >= filtered.length);
            }
            updateStudyProgressUI();
        }

        function openTopicModal(topicId) {
            const t = ALL_470_TOPICS.find(item => item.id === topicId);
            if (!t) return;
            document.getElementById('modalHeaderBadge').textContent = `ENSIKLOPEDIA #${t.id} • ${t.category.toUpperCase()}`;
            document.getElementById('modalBodyContent').innerHTML = `
                <div class="space-y-4">
                    <h3 class="text-xl font-extrabold text-slate-900 dark:text-white">${t.title}</h3>
                    ${buildSatelliteCardVisual(t.prov.lat, t.prov.lng, t.prov.zoom, `Lokasi Kajian: ${t.prov.name}`, t.prov.iconName, 'h-48')}
                    <p class="text-sm text-slate-700 dark:text-slate-200 leading-relaxed">${t.summary}</p>
                    <div class="p-4 rounded-2xl bg-slate-50 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700 space-y-2">
                        <label class="block text-xs font-extrabold text-teal-800 dark:text-teal-300">Catatan Belajar Pribadi:</label>
                        <textarea id="topicNoteTextarea" rows="3" placeholder="Tulis ringkasan atau poin penting untuk topik ini..." class="w-full p-3 text-xs rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700">${topicNotes[t.id] || ''}</textarea>
                        <button onclick="saveTopicNote(${t.id})" class="px-4 py-2 rounded-xl bg-teal-800 text-white text-xs font-bold">Simpan Catatan</button>
                    </div>
                </div>
            `;
            openUniversalModal();
        }

        function renderCultureAndTimeline() {
            const cultureEl = document.getElementById('cultureGrid');
            if (cultureEl) {
                const sites = [
                    { title: 'Kompleks Candi Borobudur', loc: 'Magelang, Jawa Tengah', tag: 'Warisan Budaya UNESCO', desc: 'Monumen Buddha terbesar di dunia yang dibangun pada abad ke-8 dengan relief kosmologi dan arsitektur batu andesit.' },
                    { title: 'Sistem Subak & Lanskap Bali', loc: 'Tabanan & Gianyar, Bali', tag: 'Warisan Budaya UNESCO', desc: 'Sistem pengairan sawah terasering tradisional berbasis filosofi Tri Hita Karana yang menjaga keseimbangan alam dan manusia.' },
                    { title: 'Taman Nasional Komodo', loc: 'Manggarai Barat, NTT', tag: 'Warisan Alam UNESCO', desc: 'Habitat alami kadal purba terbesar di dunia di kepulauan vulkanik sabana tropis Nusa Tenggara.' },
                    { title: 'Kaldera Toba Global Geopark', loc: 'Sumatra Utara', tag: 'UNESCO Global Geopark', desc: 'Situs warisan geologi supervulkanik dengan keragaman budaya Batak dan ekosistem danau tekto-vulkanik.' }
                ];
                cultureEl.innerHTML = sites.map(s => `
                    <div class="p-5 rounded-2xl bg-slate-50 dark:bg-nusantara-cardDark border border-slate-200 dark:border-slate-800 space-y-2">
                        <span class="px-2.5 py-0.5 rounded-md bg-amber-100 dark:bg-amber-950 text-amber-800 dark:text-amber-300 text-[10px] font-extrabold">${s.tag}</span>
                        <h3 class="text-base font-extrabold text-slate-900 dark:text-white">${s.title}</h3>
                        <div class="text-[11px] font-bold text-teal-700 dark:text-teal-300">${s.loc}</div>
                        <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">${s.desc}</p>
                    </div>
                `).join('');
            }

            const timelineEl = document.getElementById('geologicalTimeline');
            if (timelineEl) {
                const events = [
                    { era: '65 Juta Tahun Lalu (Kapur Akhir)', title: 'Pergerakan Lempeng Indo-Australia ke Utara', text: 'Tumbukan lempeng samudra dengan Paparan Sunda membentuk busur kepulauan vulkanik Sumatra, Jawa, dan Nusa Tenggara.' },
                    { era: '2,5 Juta – 11.700 Tahun Lalu (Pleistosen)', title: 'Penyatuan Paparan Sunda & Paparan Sahul', text: 'Menurunnya muka air laut saat Zaman Es menghubungkan Sumatra-Jawa-Kalimantan ke Asia serta Papua ke Australia.' },
                    { era: '74.000 Tahun Lalu', title: 'Super-Erupsi Kaldera Toba', text: 'Letusan vulkanik dahsyat di Sumatra Utara membentuk cekungan Danau Toba seluas ±1.130 km².' },
                    { era: '13 Desember 1957 (Deklarasi Djuanda)', title: 'Penyatuan Wilayah Laut Nusantara', text: 'Menegaskan laut di antara pulau-pulau sebagai pemersatu wilayah kedaulatan Negara Kesatuan Republik Indonesia.' }
                ];
                timelineEl.innerHTML = events.map(ev => `
                    <div class="relative">
                        <div class="text-[11px] font-mono font-extrabold text-teal-700 dark:text-teal-300">${ev.era}</div>
                        <div class="text-sm font-extrabold text-slate-900 dark:text-white">${ev.title}</div>
                        <p class="text-xs text-slate-600 dark:text-slate-300 mt-0.5">${ev.text}</p>
                    </div>
                `).join('');
            }
            renderGlossary();
        }

        const GLOSSARY_TERMS = [
            { term: 'NDVI (Normalized Difference Vegetation Index)', def: 'Indeks penginderaan jauh untuk mengukur tingkat kehijauan dan kerapatan vegetasi menggunakan pantulan sinar inframerah dekat dan merah.' },
            { term: 'Subduksi Tektonik', def: 'Proses menyusupnya lempeng samudra yang lebih berat ke bawah lempeng benua, memicu gempa bumi dan pembentukan gunung api.' },
            { term: 'ALKI (Alur Laut Kepulauan Indonesia)', def: 'Tiga jalur pelayaran internasional resmi yang melintasi perairan Indonesia dari utara ke selatan.' },
            { term: 'Batimetri', def: 'Ilmu pemetaan kedalaman dan topografi dasar laut atau danau menggunakan gelombang sonar dan citra satelit.' },
            { term: 'Garis Wallace & Weber', def: 'Garis imajiner biogeografi yang membatasi persebaran fauna Asiatis, Peralihan Wallacea, dan Australis.' }
        ];

        function renderGlossary() {
            const list = document.getElementById('glossaryList');
            if (!list) return;
            const q = (document.getElementById('glossarySearchInput')?.value || '').toLowerCase();
            const items = GLOSSARY_TERMS.filter(g => !q || g.term.toLowerCase().includes(q) || g.def.toLowerCase().includes(q));
            list.innerHTML = items.map(g => `
                <div class="p-3 rounded-xl bg-white dark:bg-slate-800/80 border border-slate-200/80 dark:border-slate-700">
                    <div class="text-xs font-extrabold text-teal-800 dark:text-teal-300">${g.term}</div>
                    <p class="text-[11px] text-slate-600 dark:text-slate-300 mt-0.5 leading-relaxed">${g.def}</p>
                </div>
            `).join('');
        }

        // =========================================================================
        // 5. PRAKTIKUM INTERPRETASI CITRA SATELIT & KUIS GEOGRAFI
        // =========================================================================
        const LAB_CASES = [
            {
                lat: -7.9425, lng: 112.9530, zoom: 13, label: 'Citra Satelit Objek A',
                question: 'Perhatikan pola melingkar raksasa dengan lautan pasir dan kawah aktif pada citra satelit di atas. Bentang alam apakah ini?',
                options: ['Kaldera Vulkanik Bromo Tengger Semeru', 'Atol Karang Kepulauan Seribu', 'Delta Sungai Mahakam', 'Estuari Sungai Kapuas'],
                answer: 0,
                explain: 'Pola melingkar lebar berdiameter ±10 km dengan kerucut anak gunung api di dalamnya merupakan ciri khas kaldera vulkanik Bromo Tengger Semeru.'
            },
            {
                lat: -0.5256, lng: 130.5289, zoom: 13, label: 'Citra Satelit Objek B',
                question: 'Gugusan pulau-pulau batu gamping (karst) kecil yang dikelilingi perairan biru toska dangkal pada citra ini menunjukkan wilayah...',
                options: ['Kepulauan Karst Raja Ampat (Papua Barat Daya)', 'Danau Tempe Sulawesi Selatan', 'Rawa Gambut Kalimantan Tengah', 'Dataran Tinggi Dieng'],
                answer: 0,
                explain: 'Rona biru muda terang menandakan perairan terumbu karang dangkal yang mengelilingi menara karst kepulauan di Raja Ampat.'
            },
            {
                lat: 2.6845, lng: 98.8588, zoom: 11, label: 'Citra Satelit Objek C',
                question: 'Tubuh perairan memanjang dengan sebuah pulau besar (Samosir) di bagian tengahnya merupakan kenampakan dari...',
                options: ['Danau Kaldera Toba (Sumatra Utara)', 'Selat Sunda', 'Teluk Jakarta', 'Waduk Jatiluhur'],
                answer: 0,
                explain: 'Danau Toba terbentuk dari letusan supervulkanik dan pengangkatan kembali (resurgent dome) yang membentuk Pulau Samosir.'
            },
            {
                lat: -7.6079, lng: 110.2038, zoom: 16, label: 'Citra Satelit Objek D',
                question: 'Struktur bujur sangkar berundak simetris yang dikelilingi vegetasi hijau di Kabupaten Magelang pada citra resolusi tinggi ini adalah...',
                options: ['Kompleks Candi Borobudur', 'Stadion Gelora Bung Karno', 'Pelabuhan Tanjung Priok', 'Bandara Soekarno-Hatta'],
                answer: 0,
                explain: 'Bentuk geometris mandala berundak simetris di tengah dataran Kedu adalah ciri khas Candi Borobudur dari citra satelit.'
            }
        ];
        let currentLabIdx = 0;

        function renderLabCase() {
            const item = LAB_CASES[currentLabIdx];
            if (!item) return;
            document.getElementById('labCaseCounter').textContent = `Studi Kasus ${currentLabIdx + 1} / ${LAB_CASES.length}`;
            document.getElementById('labSatelliteImageBox').innerHTML = buildSatelliteCardVisual(item.lat, item.lng, item.zoom, 'Citra Satelit Observasi', item.label, 'h-44');
            document.getElementById('labQuestionText').textContent = item.question;
            const fb = document.getElementById('labFeedbackBox');
            if (fb) fb.classList.add('hidden');
            document.getElementById('labOptionsBox').innerHTML = item.options.map((opt, idx) => `
                <button onclick="checkLabAnswer(${idx})" class="p-3 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-teal-50 dark:hover:bg-slate-700 text-left text-xs font-bold transition border border-slate-200 dark:border-slate-700">
                    ${opt}
                </button>
            `).join('');
        }

        function checkLabAnswer(idx) {
            const item = LAB_CASES[currentLabIdx];
            const fb = document.getElementById('labFeedbackBox');
            if (!fb || !item) return;
            fb.classList.remove('hidden', 'bg-emerald-50', 'text-emerald-800', 'bg-rose-50', 'text-rose-800');
            if (idx === item.answer) {
                playPlayfulSound('win');
                fb.classList.add('bg-emerald-50', 'dark:bg-emerald-950/60', 'text-emerald-800', 'dark:text-emerald-200');
                fb.innerHTML = `<strong>✅ Tepat!</strong> ${item.explain}`;
            } else {
                playPlayfulSound('wrong');
                fb.classList.add('bg-rose-50', 'dark:bg-rose-950/60', 'text-rose-800', 'dark:text-rose-200');
                fb.innerHTML = `<strong>❌ Belum tepat.</strong> ${item.explain}`;
            }
        }

        function nextLabCase() {
            currentLabIdx = (currentLabIdx + 1) % LAB_CASES.length;
            renderLabCase();
        }

        const QUIZ_QUESTIONS = [
            { q: 'Garis khayal yang memisahkan fauna tipe Asiatis (Paparan Sunda) dengan fauna tipe Peralihan (Wallacea) disebut...', opts: ['Garis Wallace', 'Garis Khatulistiwa', 'Garis Bujur 105° BT', 'Garis Wallacea Timur'], ans: 0, exp: 'Garis Wallace membentang melewati Selat Makassar dan Selat Lombok.' },
            { q: 'Apabila jarak antara dua kota pada peta berskala 1 : 500.000 adalah 4 cm, berapakah jarak sebenarnya di lapangan?', opts: ['2 km', '20 km', '200 km', '0,5 km'], ans: 1, exp: 'Js = 4 cm × 500.000 = 2.000.000 cm = 20 km.' },
            { q: 'Angin yang bertiup dari Benua Asia menuju Benua Australia pada bulan Oktober hingga April dan menyebabkan musim hujan di sebagian besar Indonesia adalah...', opts: ['Angin Muson Barat', 'Angin Muson Timur', 'Angin Fohn Bahorok', 'Angin Pasat Tenggara'], ans: 0, exp: 'Angin Muson Barat melewati lautan luas sehingga membawa banyak uap air.' },
            { q: 'Satu-satunya provinsi di Indonesia yang tidak memiliki garis pantai (landlocked) adalah...', opts: ['Papua Pegunungan', 'Kalimantan Tengah', 'Sumatra Barat', 'Jawa Barat'], ans: 0, exp: 'Provinsi Papua Pegunungan beribu kota di Wamena dan seluruh wilayahnya berada di pegunungan tengah.' },
            { q: 'Sensor penginderaan jauh yang digunakan untuk menganalisis tingkat kehijauan dan kerapatan tajuk hutan adalah indeks...', opts: ['NDVI', 'NDWI', 'DEM', 'GPS'], ans: 0, exp: 'NDVI (Normalized Difference Vegetation Index) mengukur kesehatan dan kerapatan vegetasi.' }
        ];
        let currentQuizIdx = 0;
        let quizScore = 0;
        let quizAnswered = false;

        function renderQuizQuestion() {
            const item = QUIZ_QUESTIONS[currentQuizIdx];
            if (!item) return;
            quizAnswered = false;
            document.getElementById('quizProgressLabel').textContent = `Pertanyaan ${currentQuizIdx + 1} dari ${QUIZ_QUESTIONS.length}`;
            document.getElementById('quizQuestionText').textContent = item.q;
            document.getElementById('quizScoreBadge').textContent = `Skor: ${quizScore}`;
            const exp = document.getElementById('quizExplanationBox');
            if (exp) exp.classList.add('hidden');
            document.getElementById('quizOptionsContainer').innerHTML = item.opts.map((o, idx) => `
                <button onclick="answerQuiz(${idx})" class="w-full p-3 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-teal-50 dark:hover:bg-slate-700 text-left text-xs font-bold transition border border-slate-200 dark:border-slate-700">
                    ${String.fromCharCode(65 + idx)}. ${o}
                </button>
            `).join('');
        }

        function answerQuiz(idx) {
            if (quizAnswered) return;
            quizAnswered = true;
            const item = QUIZ_QUESTIONS[currentQuizIdx];
            const exp = document.getElementById('quizExplanationBox');
            exp.classList.remove('hidden', 'bg-emerald-50', 'text-emerald-800', 'bg-rose-50', 'text-rose-800');
            if (idx === item.ans) {
                quizScore += 20;
                playPlayfulSound('win');
                exp.classList.add('bg-emerald-50', 'dark:bg-emerald-950/60', 'text-emerald-800', 'dark:text-emerald-200');
                exp.innerHTML = `<strong>🎉 Benar (+20 Poin)!</strong> ${item.exp}`;
            } else {
                playPlayfulSound('wrong');
                exp.classList.add('bg-rose-50', 'dark:bg-rose-950/60', 'text-rose-800', 'dark:text-rose-200');
                exp.innerHTML = `<strong>💡 Jawaban Kurang Tepat.</strong> ${item.exp}`;
            }
            document.getElementById('quizScoreBadge').textContent = `Skor: ${quizScore}`;
        }

        function nextQuizQuestion() {
            currentQuizIdx = (currentQuizIdx + 1) % QUIZ_QUESTIONS.length;
            renderQuizQuestion();
        }

        function resetQuiz() {
            currentQuizIdx = 0;
            quizScore = 0;
            renderQuizQuestion();
        }

        function handleGlobalSearch(val) {
            const dd = document.getElementById('globalSearchDropdown');
            if (!dd) return;
            const q = (val || '').trim().toLowerCase();
            if (!q) {
                dd.classList.add('hidden');
                return;
            }
            const provMatches = PROVINCES_38.filter(p => p.name.toLowerCase().includes(q) || p.capital.toLowerCase().includes(q) || p.iconName.toLowerCase().includes(q)).slice(0, 4);
            const topicMatches = ALL_470_TOPICS.filter(t => t.title.toLowerCase().includes(q)).slice(0, 4);
            if (provMatches.length === 0 && topicMatches.length === 0) {
                dd.innerHTML = `<div class="p-3 text-xs text-slate-500">Tidak ditemukan hasil untuk "${val}".</div>`;
            } else {
                dd.innerHTML = [
                    ...provMatches.map(p => `<button onclick="document.getElementById('globalSearchDropdown').classList.add('hidden'); openProvinceDetail('${p.id}')" class="w-full text-left p-2.5 rounded-xl hover:bg-teal-50 dark:hover:bg-slate-800 text-xs flex items-center justify-between"><span class="font-bold">📍 Provinsi ${p.name}</span><span class="text-[10px] text-teal-600">${p.iconName}</span></button>`),
                    ...topicMatches.map(t => `<button onclick="document.getElementById('globalSearchDropdown').classList.add('hidden'); openTopicModal(${t.id})" class="w-full text-left p-2.5 rounded-xl hover:bg-teal-50 dark:hover:bg-slate-800 text-xs truncate font-semibold">📘 ${t.title}</button>`)
                ].join('');
            }
            dd.classList.remove('hidden');
        }

        function switchAudioSourceMode(mode) {
            const fullBox = document.getElementById('fullDurationPlayerBox');
            const spotBox = document.getElementById('spotifyEmbedPlayerBox');
            const btnFull = document.getElementById('btnSourceFull');
            const btnSpot = document.getElementById('btnSourceSpotify');
            const badge = document.getElementById('playerModeBadge');
            if (!fullBox || !spotBox) return;

            if (mode === 'spotify') {
                fullBox.classList.add('hidden');
                spotBox.classList.remove('hidden');
                btnSpot.className = 'py-1.5 px-2.5 rounded-lg bg-[#1DB954] text-slate-950 shadow-sm transition';
                btnFull.className = 'py-1.5 px-2.5 rounded-lg text-slate-600 dark:text-slate-300 transition';
                if (badge) badge.textContent = 'Spotify Playlist';
            } else {
                spotBox.classList.add('hidden');
                fullBox.classList.remove('hidden');
                btnFull.className = 'py-1.5 px-2.5 rounded-lg bg-teal-800 text-white shadow-sm transition';
                btnSpot.className = 'py-1.5 px-2.5 rounded-lg text-slate-600 dark:text-slate-300 transition';
                if (badge) badge.textContent = 'Full Durasi Aktif';
            }
        }
        // =========================================================================
        // 7A. EFEK SUARA, SAPAAN INTERAKTIF ADMIN & PEMUTAR MUSIK FULL DURASI
        // =========================================================================
        const NUSANTARA_PLAYLIST = [
            { title: 'Dan', artist: 'Sheila on 7', query: 'Sheila on 7 Dan Official Audio', spotifyType: 'track', spotifyId: '1MdjZzEInYlBgPPAqHd0EC' },
            { title: 'Sephia', artist: 'Sheila on 7', query: 'Sheila on 7 Sephia Official Audio', spotifyType: 'track', spotifyId: '5gkTGkjFB5wAd3mSBEcQPY' },
            { title: 'Tunggu Aku Di Jakarta', artist: 'Sheila on 7', query: 'Sheila on 7 Tunggu Aku Di Jakarta Official Audio', spotifyType: 'track', spotifyId: '0Z0K5nZGqw8WuV4WOLxVnR' },
            { title: 'Kita', artist: 'Sheila on 7', query: 'Sheila on 7 Kita Official Audio', spotifyType: 'artist', spotifyId: '6q87vizIEdEN4NvlR6mjfT' },
            { title: 'Evaluasi', artist: 'Hindia', query: 'Hindia Evaluasi Official Audio', spotifyType: 'track', spotifyId: '2dIBMHByUGcNPzmYBJ6OAj' },
            { title: 'Secukupnya', artist: 'Hindia', query: 'Hindia Secukupnya Official Audio', spotifyType: 'track', spotifyId: '5drW6PGRxkE6MxttzVLNk5' },
            { title: 'Rumah Ke Rumah', artist: 'Hindia', query: 'Hindia Rumah Ke Rumah Official Audio', spotifyType: 'artist', spotifyId: '51kyrUsAVqUBcoDEMFkX12' },
            { title: 'Remaja', artist: 'HIVI!', query: 'HIVI Remaja Official Audio', spotifyType: 'artist', spotifyId: '4ubEZ6sMsrrbQChueyouCC' },
            { title: 'Pelangi', artist: 'HIVI!', query: 'HIVI Pelangi Official Audio', spotifyType: 'artist', spotifyId: '4ubEZ6sMsrrbQChueyouCC' },
            { title: 'Asal Kau Bahagia', artist: 'Armada', query: 'Armada Asal Kau Bahagia Official Audio', spotifyType: 'track', spotifyId: '79AlxPlv70kuRlsi2eZsnV' },
            { title: 'Pergi Pagi Pulang Pagi', artist: 'Armada', query: 'Armada Pergi Pagi Pulang Pagi Official Audio', spotifyType: 'artist', spotifyId: '6H857CtcaYMSxOB4jvSIZf' },
            { title: 'Akad', artist: 'Payung Teduh', query: 'Payung Teduh Akad Official Audio', spotifyType: 'track', spotifyId: '5CwcXgsF9jcyqwkl5uxKnD' },
            { title: 'Untuk Perempuan Yang Sedang Di Pelukan', artist: 'Payung Teduh', query: 'Payung Teduh Untuk Perempuan Yang Sedang Di Pelukan Official Audio', spotifyType: 'track', spotifyId: '0urpBLpcm6DOGzs86rcKd8' },
            { title: 'Kangen', artist: 'Dewa 19', query: 'Dewa 19 Kangen Official Audio', spotifyType: 'artist', spotifyId: '48bKH1ugFBhERC1rdojP9d' },
            { title: 'Separuh Nafas', artist: 'Dewa 19', query: 'Dewa 19 Separuh Nafas Official Audio', spotifyType: 'artist', spotifyId: '48bKH1ugFBhERC1rdojP9d' }
        ];

        const BAND_SPOTIFY_COLLECTIONS = {
            'Semua': { label: 'Semua', query: 'Sheila on 7 Dan Official Audio', type: 'track', id: '1MdjZzEInYlBgPPAqHd0EC', desc: 'Koleksi Lagu Full Durasi Nusantara' },
            'Sheila on 7': { label: 'Sheila on 7', query: 'Sheila on 7 Dan Official Audio', type: 'artist', id: '6q87vizIEdEN4NvlR6mjfT', desc: 'Playlist Full Durasi Sheila on 7' },
            'Hindia': { label: 'Hindia', query: 'Hindia Evaluasi Official Audio', type: 'artist', id: '51kyrUsAVqUBcoDEMFkX12', desc: 'Playlist Full Durasi Hindia' },
            'HIVI!': { label: 'HIVI!', query: 'HIVI Remaja Official Audio', type: 'artist', id: '4ubEZ6sMsrrbQChueyouCC', desc: 'Playlist Full Durasi HIVI!' },
            'Armada': { label: 'Armada', query: 'Armada Asal Kau Bahagia Official Audio', type: 'artist', id: '6H857CtcaYMSxOB4jvSIZf', desc: 'Playlist Full Durasi Armada' },
            'Payung Teduh': { label: 'Payung Teduh', query: 'Payung Teduh Akad Official Audio', type: 'artist', id: '2Ooa3TrmlskyBftzenv6xQ', desc: 'Playlist Full Durasi Payung Teduh' },
            'Dewa 19': { label: 'Dewa 19', query: 'Dewa 19 Kangen Official Audio', type: 'artist', id: '48bKH1ugFBhERC1rdojP9d', desc: 'Playlist Full Durasi Dewa 19' }
        };

        let currentTrackIdx = 0;
        let isMusicPlaying = false;
        let sharedAudioCtx = null;
        let selectedMusicBand = 'Semua';

        function getAudioContext() {
            if (!sharedAudioCtx) {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                if (AudioCtx) {
                    sharedAudioCtx = new AudioCtx();
                }
            }
            if (sharedAudioCtx && sharedAudioCtx.state !== 'running') {
                sharedAudioCtx.resume().catch(() => {});
            }
            return sharedAudioCtx;
        }

        function toggleMusicDrawer() {
            const drawer = document.getElementById('nusantaraMusicDrawer');
            if (!drawer) return;
            drawer.classList.toggle('hidden');
            renderMusicBandFilters();
            renderMusicPlaylist();
        }

        function renderMusicBandFilters() {
            const bar = document.getElementById('musicBandFilterBar');
            if (!bar) return;
            const bands = Object.keys(BAND_SPOTIFY_COLLECTIONS);
            bar.innerHTML = bands.map(b => `
                <button onclick="selectMusicBand('${b}')" class="px-2 py-1 rounded-lg text-[10px] font-bold transition ${selectedMusicBand === b ? 'bg-[#1DB954] text-slate-950 shadow-sm' : 'bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-700'}">
                    ${b}
                </button>
            `).join('');
        }

        function setSpotifyEmbedSource(type, id, displayTitle, displaySub, fullQuery = '') {
            const iframeEl = document.getElementById('officialSpotifyIframe');
            const titleEl = document.getElementById('nowPlayingTitle');
            const artistEl = document.getElementById('nowPlayingArtist');
            const directLink = document.getElementById('openInSpotifyDirectLink');
            const navLbl = document.getElementById('musicNavLabel');

            const safeType = ['track', 'playlist', 'album', 'artist'].includes(type) ? type : 'playlist';
            const cleanId = id.replace(/[^a-zA-Z0-9]/g, '');
            const embedUrl = `https://open.spotify.com/embed/${safeType}/${cleanId}?utm_source=generator&theme=0`;
            const webUrl = `https://open.spotify.com/${safeType}/${cleanId}`;

            if (iframeEl) iframeEl.src = embedUrl;
            if (titleEl) titleEl.textContent = displayTitle;
            if (artistEl) artistEl.textContent = displaySub;
            if (directLink) directLink.href = webUrl;
            if (navLbl) navLbl.textContent = 'Spotify';
        }

        function selectMusicBand(band) {
            selectedMusicBand = band;
            renderMusicBandFilters();
            renderMusicPlaylist();
            const col = BAND_SPOTIFY_COLLECTIONS[band];
            if (col) {
                setSpotifyEmbedSource(col.type, col.id, `Playlist: ${band}`, col.desc);
                showToast(`🎧 Memuat playlist Spotify: ${band}`);
            }
        }

        function loadCustomSpotifyUrl() {
            const raw = (document.getElementById('customSpotifyUrlInput')?.value || '').trim();
            if (!raw) {
                showToast('Tempel link playlist, album, atau lagu dari Spotify terlebih dahulu!');
                return;
            }
            const match = raw.match(/(track|playlist|album|artist)[\/:]([a-zA-Z0-9]+)/i);
            if (!match) {
                showToast('Format link Spotify tidak dikenali. Contoh: https://open.spotify.com/playlist/...');
                return;
            }
            const type = match[1].toLowerCase();
            const id = match[2];
            setSpotifyEmbedSource(type, id, `Spotify Custom (${type.toUpperCase()})`, 'Playlist / Lagu dari tautan pilihanmu');
            showToast('✅ Playlist Spotify pilihanmu berhasil dimuat!');
        }

        function renderMusicPlaylist() {
            const box = document.getElementById('musicPlaylistContainer');
            if (!box) return;
            const q = (document.getElementById('musicSearchInput')?.value || '').toLowerCase();
            box.innerHTML = NUSANTARA_PLAYLIST.map((track, idx) => ({ track, idx }))
                .filter(({ track }) => {
                    const matchBand = selectedMusicBand === 'Semua' || track.artist === selectedMusicBand;
                    const matchQ = !q || track.title.toLowerCase().includes(q) || track.artist.toLowerCase().includes(q);
                    return matchBand && matchQ;
                })
                .map(({ track, idx }) => {
                    const active = idx === currentTrackIdx;
                    return `
                        <button onclick="playTrackByIndex(${idx})" class="w-full text-left px-3 py-2 rounded-xl text-xs flex items-center justify-between transition ${active ? 'bg-[#1DB954]/20 text-teal-950 dark:text-emerald-200 font-extrabold border border-[#1DB954]/40' : 'hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200'}">
                            <span class="truncate">${active ? '▶️' : '🎵'} ${track.title}</span>
                            <span class="text-[10px] font-bold text-slate-500 dark:text-slate-400 shrink-0 ml-2">${track.artist}</span>
                        </button>
                    `;
                }).join('');
        }

        function updateMusicPlayerUI() {
            const track = NUSANTARA_PLAYLIST[currentTrackIdx];
            if (!track) return;
            setSpotifyEmbedSource(
                track.spotifyType || 'track',
                track.spotifyId,
                `${track.title} — ${track.artist}`,
                `${track.artist} • Pemutar Lagu Full Durasi`,
                track.query || `${track.artist} ${track.title} Official Audio`
            );
            renderMusicPlaylist();
        }

        function playTrackByIndex(idx) {
            currentTrackIdx = idx;
            isMusicPlaying = true;
            updateMusicPlayerUI();
            const t = NUSANTARA_PLAYLIST[idx];
            showToast(`🎧 Memuat di Spotify: ${t.title} — ${t.artist}`);
        }

        function nextTrack() {
            playTrackByIndex((currentTrackIdx + 1) % NUSANTARA_PLAYLIST.length);
        }

        function prevTrack() {
            playTrackByIndex((currentTrackIdx - 1 + NUSANTARA_PLAYLIST.length) % NUSANTARA_PLAYLIST.length);
        }

        function playPlayfulSound(type) {
            try {
                const ctx = getAudioContext();
                if (!ctx) return;
                const now = ctx.currentTime;
                const notes = type === 'welcome'
                    ? [523.25, 659.25, 783.99, 1046.50]
                    : type === 'win'
                        ? [587.33, 739.99, 880.00]
                        : type === 'wrong'
                            ? [311.13, 233.08]
                            : [392.00, 493.88, 587.33, 783.99];

                notes.forEach((freq, idx) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = type === 'wrong' ? 'sawtooth' : 'triangle';
                    osc.frequency.setValueAtTime(freq, now + idx * 0.09);
                    gain.gain.setValueAtTime(0.12, now + idx * 0.09);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.09 + 0.28);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(now + idx * 0.09);
                    osc.stop(now + idx * 0.09 + 0.3);
                });
            } catch (e) {}
        }

        const ADMIN_GREETING_QUOTES = [
            'Selamat datang di Geo Nusantara! Jelajahi 38 provinsi dari Sabang sampai Merauke lewat citra satelit resolusi tinggi. 🛰️🌏',
            'Tahukah kamu? Indonesia memiliki 127 gunung api aktif dan berada di pertemuan 3 lempeng tektonik besar dunia! 🌋✨',
            'Sapaan diterima! Coba geser slider Dulu vs Sekarang atau mainkan Geo-Radar Challenge di bagian bawah ya! 🧭🎉',
            'Sambil membaca 470 topik ensiklopedia dan menjelajahi peta, kamu bisa memutar playlist Sheila on 7, Hindia, hingga Dewa 19! 🎶😄'
        ];
        let adminQuoteIdx = 0;

        function interactWithAzrilGreeting(actionType) {
            const bubble = document.getElementById('azrilSpeechBubble');
            const avatar = document.getElementById('azrilMascotAvatar');
            const msg = ADMIN_GREETING_QUOTES[adminQuoteIdx % ADMIN_GREETING_QUOTES.length];
            adminQuoteIdx++;

            if (avatar) {
                avatar.classList.add('scale-125', 'rotate-12');
                setTimeout(() => avatar.classList.remove('scale-125', 'rotate-12'), 450);
            }

            if (bubble) {
                bubble.innerHTML = `<span class="font-extrabold text-amber-300">Admin Geo Nusantara:</span> "${msg}"`;
            }

            if (actionType === 'music') {
                const drawer = document.getElementById('nusantaraMusicDrawer');
                if (drawer) drawer.classList.remove('hidden');
                renderMusicBandFilters();
                renderMusicPlaylist();
                playTrackByIndex(0);
            } else {
                playPlayfulSound('fun');
                showToast('👋 Sapaan diterima! Selamat menjelajahi Geo Nusantara!');
            }
        }

        // =========================================================================
        // 7A-2. MINI-GAME GEOGRAFI: GEO-RADAR CHALLENGE
        // =========================================================================
        let gameLives = 3;
        let gameScore = 0;
        let gameStreak = 0;
        let currentGameTarget = null;
        let gameLocked = false;

        function startNewGameRound() {
            const visualBox = document.getElementById('geoGameSatVisual');
            const clueEl = document.getElementById('geoGameClueText');
            const optGrid = document.getElementById('geoGameOptionsGrid');
            const fb = document.getElementById('geoGameFeedback');
            if (!visualBox || !clueEl || !optGrid) return;

            gameLocked = false;
            if (fb) fb.classList.add('hidden');

            if (gameLives <= 0) {
                clueEl.innerHTML = `Permainan Selesai! Skor akhirmu: <span class="text-amber-300">${gameScore} Poin</span>. Klik tombol di bawah untuk main lagi!`;
                optGrid.innerHTML = `
                    <button onclick="resetGeoGame()" class="sm:col-span-2 py-3 rounded-xl bg-amber-400 hover:bg-amber-300 text-teal-950 font-extrabold text-xs transition">
                        🔄 Main Lagi Dari Awal
                    </button>
                `;
                return;
            }

            const shuffled = [...PROVINCES_38].sort(() => Math.random() - 0.5);
            const choices = shuffled.slice(0, 4);
            currentGameTarget = choices[Math.floor(Math.random() * choices.length)];

            visualBox.innerHTML = buildSatelliteCardVisual(
                currentGameTarget.lat,
                currentGameTarget.lng,
                currentGameTarget.zoom,
                'Objek Satelit Misterius',
                `Zona Waktu ${currentGameTarget.zone} • ${currentGameTarget.island}`
            );

            clueEl.innerHTML = `Citra satelit di samping memperlihatkan ikon <span class="text-amber-300 underline decoration-amber-400/60">${currentGameTarget.iconName}</span> dengan ibu kota <strong>${currentGameTarget.capital}</strong>. Provinsi manakah ini?`;

            optGrid.innerHTML = choices.map(c => `
                <button onclick="submitGeoGameGuess('${c.id}')" class="p-3.5 rounded-xl bg-white/10 hover:bg-emerald-500/30 border border-white/15 text-left text-xs font-extrabold text-white transition flex items-center justify-between">
                    <span>📍 ${c.name}</span>
                    <span class="text-[10px] text-teal-300 font-mono">${c.zone}</span>
                </button>
            `).join('');

            updateGeoGameHud();
        }

        function updateGeoGameHud() {
            const livesEl = document.getElementById('gameLivesBadge');
            const streakEl = document.getElementById('gameStreakBadge');
            const scoreEl = document.getElementById('gameScoreBadge');
            if (livesEl) livesEl.textContent = gameLives > 0 ? '❤️'.repeat(gameLives) : '💔 Habis';
            if (streakEl) streakEl.textContent = `🔥 Combo: ${gameStreak}`;
            if (scoreEl) scoreEl.textContent = `⭐ Skor: ${gameScore}`;
        }

        function submitGeoGameGuess(selectedId) {
            if (gameLocked || !currentGameTarget) return;
            gameLocked = true;
            const fb = document.getElementById('geoGameFeedback');
            fb.classList.remove('hidden', 'bg-emerald-500/20', 'text-emerald-200', 'bg-rose-500/20', 'text-rose-200');

            if (selectedId === currentGameTarget.id) {
                gameStreak++;
                const bonus = 100 + (gameStreak * 20);
                gameScore += bonus;
                playPlayfulSound('win');
                fb.classList.add('bg-emerald-500/20', 'border', 'border-emerald-400/40', 'text-emerald-200');
                fb.textContent = `🎉 Tepat Sekali! Itu adalah ${currentGameTarget.name} (${currentGameTarget.iconName}). +${bonus} Poin!`;
            } else {
                gameLives--;
                gameStreak = 0;
                playPlayfulSound('wrong');
                fb.classList.add('bg-rose-500/20', 'border', 'border-rose-400/40', 'text-rose-200');
                fb.textContent = `😅 Kurang tepat! Jawaban yang benar adalah ${currentGameTarget.name} (Ibu kota: ${currentGameTarget.capital}).`;
            }

            updateGeoGameHud();
            setTimeout(() => startNewGameRound(), 1800);
        }

        function resetGeoGame() {
            gameLives = 3;
            gameScore = 0;
            gameStreak = 0;
            startNewGameRound();
        }

        // =========================================================================
        // 7B. VALIDASI NISN, SANDI AWAL (12345678) & DATA DIRI ASLI SISWA
        // =========================================================================
        const NISN_DIRECTORY_PRESETS = {
            '0098472615': { name: 'Azril', kelas: 'XI IPS / Geografi', school: 'Cirebon, Jawa Barat' }
        };

        let nisnAccountsDB = JSON.parse(localStorage.getItem('azril_atlas_nisn_accounts') || '{}');
        let currentStudent = JSON.parse(localStorage.getItem('azril_atlas_nisn_user') || 'null');
        let pendingVerifiedNisn = null;

        function validateNisnStructure(nisn) {
            if (!/^\d{10}$/.test(nisn)) {
                return { valid: false, reason: 'NISN harus terdiri dari tepat 10 digit angka.' };
            }
            if (/^(\d)\1{9}$/.test(nisn) || nisn === '1234567890' || nisn === '0123456789') {
                return { valid: false, reason: 'NISN terdeteksi tidak valid (pola angka berurutan/kembar tidak terdaftar).' };
            }
            const prefix3 = parseInt(nisn.slice(0, 3), 10);
            const birthYear = 2000 + prefix3;
            if (prefix3 < 3 || prefix3 > 16) {
                return { valid: false, reason: `NISN salah! Kode 3 digit awal (${nisn.slice(0, 3)}) tidak sesuai dengan tahun kelahiran pelajar aktif (2003–2016).` };
            }
            return { valid: true, birthYear: String(birthYear) };
        }

        function checkNisnLiveStatus(val) {
            const clean = val.replace(/\D/g, '');
            const inp = document.getElementById('gateNisnInput');
            if (inp && inp.value !== clean) inp.value = clean;

            const badge = document.getElementById('nisnLiveStatusBadge');
            const hint = document.getElementById('nisnLiveHintText');
            if (!badge || !hint) return;

            badge.textContent = `${clean.length} / 10 digit`;
            if (clean.length < 10) {
                badge.className = 'text-[10px] font-bold text-slate-400';
                hint.textContent = '3 digit awal NISN menunjukkan tahun kelahiran siswa (misal 008 = 2008, 009 = 2009).';
                hint.className = 'text-[11px] text-slate-500 dark:text-slate-400 mt-1';
                return;
            }

            const check = validateNisnStructure(clean);
            if (!check.valid) {
                badge.textContent = '❌ NISN Tidak Valid';
                badge.className = 'text-[10px] font-extrabold text-rose-600';
                hint.textContent = check.reason;
                hint.className = 'text-[11px] text-rose-600 font-semibold mt-1';
            } else {
                const known = nisnAccountsDB[clean] || NISN_DIRECTORY_PRESETS[clean];
                badge.textContent = '✅ Format NISN Benar';
                badge.className = 'text-[10px] font-extrabold text-emerald-600';
                hint.textContent = known
                    ? `NISN terdeteksi terdaftar atas nama ${known.name} (Tahun Lahir ${check.birthYear}).`
                    : `Format NISN benar (Tahun Lahir ${check.birthYear}). Masukkan sandi awal 12345678 untuk melengkapi data diri aslimu.`;
                hint.className = 'text-[11px] text-emerald-700 dark:text-emerald-400 font-semibold mt-1';
            }
        }

        function syncEntryGateVisibility() {
            const gateEl = document.getElementById('nisnEntryGate');
            if (!gateEl) return;
            if (currentStudent && currentStudent.nisn) {
                gateEl.classList.add('hidden');
            } else {
                gateEl.classList.remove('hidden');
            }
        }

        function updateNisnUI() {
            const navLabel = document.getElementById('nisnNavLabel');
            const sessionBar = document.getElementById('studentSessionBar');
            const sessionInfo = document.getElementById('studentSessionInfo');
            syncEntryGateVisibility();
            if (!navLabel || !sessionBar) return;

            if (currentStudent && currentStudent.nisn) {
                const shortName = currentStudent.name.split(' ')[0];
                navLabel.textContent = `${shortName} • ${currentStudent.nisn}`;
                sessionBar.classList.remove('hidden');
                const passBadge = currentStudent.isDefaultPass
                    ? `<span class="px-2 py-0.5 rounded bg-amber-400/20 text-amber-300 text-[10px] font-bold">Sandi Awal (12345678)</span>`
                    : `<span class="px-2 py-0.5 rounded bg-emerald-400/20 text-emerald-300 text-[10px] font-bold">Sandi Pribadi Aktif</span>`;
                sessionInfo.innerHTML = `Selamat Datang, <strong class="text-white">${currentStudent.name}</strong> • NISN: <span class="font-mono text-amber-300">${currentStudent.nisn}</span> • ${currentStudent.kelas} (${currentStudent.school || 'Indonesia'}) ${passBadge}`;
            } else {
                navLabel.textContent = 'Masuk NISN';
                sessionBar.classList.add('hidden');
            }
        }

        function togglePasswordVisibility(inputId, btnEl) {
            const inp = document.getElementById(inputId);
            if (!inp) return;
            if (inp.type === 'password') {
                inp.type = 'text';
                btnEl.textContent = '🙈';
            } else {
                inp.type = 'password';
                btnEl.textContent = '👁️';
            }
        }

        function fillGateDemoAzril() {
            const inp = document.getElementById('gateNisnInput');
            inp.value = '0098472615';
            checkNisnLiveStatus('0098472615');
            document.getElementById('gatePassInput').value = nisnAccountsDB['0098472615']
                ? atob(nisnAccountsDB['0098472615'].password)
                : '12345678';
        }

        function backToGateStep1() {
            pendingVerifiedNisn = null;
            document.getElementById('gateStep2ProfileForm')?.classList.add('hidden');
            document.getElementById('gateStep1Form')?.classList.remove('hidden');
            document.getElementById('gateErrorBox')?.classList.add('hidden');
        }

        function handleGateEntry(e) {
            e.preventDefault();
            const errBox = document.getElementById('gateErrorBox');
            const nisn = (document.getElementById('gateNisnInput')?.value || '').trim();
            const pass = document.getElementById('gatePassInput')?.value || '';

            const showErr = (msg) => {
                if (!errBox) return;
                errBox.textContent = msg;
                errBox.classList.remove('hidden');
            };

            const nisnCheck = validateNisnStructure(nisn);
            if (!nisnCheck.valid) {
                showErr(nisnCheck.reason);
                return;
            }

            let existing = nisnAccountsDB[nisn];
            const preset = NISN_DIRECTORY_PRESETS[nisn];

            // Jika sudah ada di database lokal
            if (existing) {
                if (existing.password !== btoa(pass)) {
                    showErr('Kata sandi salah! Pastikan kamu memasukkan sandi yang benar (atau 12345678 jika belum diubah).');
                    return;
                }
                finalizeStudentLogin(existing);
                return;
            }

            // Jika masuk dalam daftar preset resmi (misal NISN Azril)
            if (preset) {
                if (pass !== '12345678') {
                    showErr('Kata sandi salah! Untuk masuk pertama kali gunakan sandi awal: 12345678');
                    return;
                }
                const newRec = {
                    nisn,
                    name: preset.name,
                    kelas: preset.kelas,
                    school: preset.school,
                    birthYear: nisnCheck.birthYear,
                    password: btoa('12345678'),
                    isDefaultPass: true
                };
                nisnAccountsDB[nisn] = newRec;
                localStorage.setItem('azril_atlas_nisn_accounts', JSON.stringify(nisnAccountsDB));
                finalizeStudentLogin(newRec);
                return;
            }

            // Jika NISN valid milik siswa lain yang baru pertama kali masuk -> cek sandi awal 12345678 lalu minta data diri asli
            if (pass !== '12345678') {
                showErr('Kata sandi salah! Untuk NISN baru pertama kali masuk, gunakan sandi awal: 12345678');
                return;
            }

            if (errBox) errBox.classList.add('hidden');
            pendingVerifiedNisn = { nisn, birthYear: nisnCheck.birthYear };
            document.getElementById('verifiedNewNisnLabel').textContent = nisn;
            document.getElementById('gateStep1Form')?.classList.add('hidden');
            document.getElementById('gateStep2ProfileForm')?.classList.remove('hidden');
        }

        function completeFirstTimeProfile(e) {
            e.preventDefault();
            if (!pendingVerifiedNisn) return;
            const realName = (document.getElementById('realNameInput')?.value || '').trim();
            const realClass = (document.getElementById('realClassInput')?.value || '').trim();
            const realSchool = (document.getElementById('realSchoolInput')?.value || '').trim();
            if (!realName || !realClass || !realSchool) return;

            const newRec = {
                nisn: pendingVerifiedNisn.nisn,
                name: realName,
                kelas: realClass,
                school: realSchool,
                birthYear: pendingVerifiedNisn.birthYear,
                password: btoa('12345678'),
                isDefaultPass: true
            };
            nisnAccountsDB[newRec.nisn] = newRec;
            localStorage.setItem('azril_atlas_nisn_accounts', JSON.stringify(nisnAccountsDB));
            pendingVerifiedNisn = null;
            backToGateStep1();
            finalizeStudentLogin(newRec);
        }

        function finalizeStudentLogin(record) {
            const errBox = document.getElementById('gateErrorBox');
            if (errBox) errBox.classList.add('hidden');
            currentStudent = {
                nisn: record.nisn,
                name: record.name,
                kelas: record.kelas,
                school: record.school || 'Indonesia',
                birthYear: record.birthYear,
                isDefaultPass: record.isDefaultPass,
                loginTime: new Date().toLocaleString('id-ID')
            };
            localStorage.setItem('azril_atlas_nisn_user', JSON.stringify(currentStudent));
            updateNisnUI();
            playPlayfulSound('welcome');
            openWelcomeProfileInteraction();
        }

        function openWelcomeProfileInteraction() {
            if (!currentStudent) return;
            document.getElementById('modalHeaderBadge').textContent = 'GEO NUSANTARA • SAPAAN LANGSUNG DARI AZRIL';
            document.getElementById('modalBodyContent').innerHTML = `
                <div class="space-y-4">
                    <!-- Banner Interaktif dengan Logo Geo Nusantara -->
                    <div class="relative overflow-hidden p-5 sm:p-6 rounded-2xl bg-gradient-to-br from-teal-950 via-teal-900 to-emerald-800 text-white space-y-4 shadow-lg border border-teal-500/30">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div class="flex items-center gap-3.5">
                                <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-emerald-400 to-amber-400 text-teal-950 flex items-center justify-center shadow-lg shrink-0">
                                    <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                    </svg>
                                </div>
                                <div>
                                    <span class="px-2.5 py-0.5 rounded-full bg-amber-400 text-teal-950 text-[10px] font-extrabold uppercase tracking-wider">PORTAL GEOSPASIAL INTERAKTIF</span>
                                    <h3 class="text-xl sm:text-2xl font-extrabold text-white mt-1">Halo ${currentStudent.name}! Selamat Datang di Geo Nusantara 👋</h3>
                                    <p class="text-xs text-teal-200">Klik tombol interaksi di bawah untuk melihat pesan admin atau putar lagu Sheila on 7 & playlist Nusantara!</p>
                                </div>
                            </div>
                        </div>

                        <!-- Kartu Sapaan Interaktif Admin -->
                        <div class="p-4 rounded-2xl bg-white/10 border border-white/20 flex flex-col sm:flex-row items-center gap-3.5">
                            <button type="button" onclick="interactWithAzrilGreeting('fun')" id="azrilMascotAvatar"
                                class="w-14 h-14 rounded-2xl bg-amber-400 text-teal-950 text-3xl flex items-center justify-center shadow-md transition-transform duration-300 cursor-pointer shrink-0"
                                title="Klik untuk ganti pesan!">
                                🧭
                            </button>
                            <div class="flex-1 text-center sm:text-left space-y-2">
                                <p id="azrilSpeechBubble" class="text-xs sm:text-sm text-white leading-relaxed">
                                    <span class="font-extrabold text-amber-300">Admin Geo Nusantara:</span> "Hai <strong>${currentStudent.name}</strong>! Selamat menjelajahi peta satelit, flora-fauna, adat istiadat, dan 470 topik kebumian Indonesia!"
                                </p>
                                <div class="flex flex-wrap justify-center sm:justify-start gap-2">
                                    <button type="button" onclick="interactWithAzrilGreeting('fun')" class="px-3 py-1.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-teal-950 text-xs font-extrabold transition">
                                        👋 Sapa Balik Admin
                                    </button>
                                    <button type="button" onclick="interactWithAzrilGreeting('music')" class="px-3 py-1.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-teal-950 text-xs font-extrabold transition">
                                        🎵 Putar Lagu Sheila on 7 & Playlist
                                    </button>
                                </div>
                            </div>
                        </div>

                        <!-- Data Diri Asli Terverifikasi -->
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-3 border-t border-white/15 text-xs">
                            <div class="p-2.5 rounded-xl bg-white/10">
                                <div class="text-teal-200 text-[10px]">Nama Lengkap Asli</div>
                                <div class="font-extrabold text-white mt-0.5">${currentStudent.name}</div>
                            </div>
                            <div class="p-2.5 rounded-xl bg-white/10">
                                <div class="text-teal-200 text-[10px]">NISN (Tahun Lahir ${currentStudent.birthYear})</div>
                                <div class="font-mono font-extrabold text-amber-300 text-sm mt-0.5">${currentStudent.nisn}</div>
                            </div>
                            <div class="p-2.5 rounded-xl bg-white/10">
                                <div class="text-teal-200 text-[10px]">Kelas</div>
                                <div class="font-bold text-white mt-0.5">${currentStudent.kelas}</div>
                            </div>
                            <div class="p-2.5 rounded-xl bg-white/10">
                                <div class="text-teal-200 text-[10px]">Asal Sekolah / Daerah</div>
                                <div class="font-bold text-emerald-300 mt-0.5">${currentStudent.school}</div>
                            </div>
                        </div>
                    </div>

                    ${currentStudent.isDefaultPass ? `
                    <div class="p-4 rounded-2xl bg-amber-50 dark:bg-amber-950/40 border border-amber-300 dark:border-amber-700 space-y-3">
                        <div class="flex items-start gap-2.5">
                            <span class="text-lg">🔐</span>
                            <div>
                                <h4 class="text-xs font-extrabold text-amber-900 dark:text-amber-300">Ubah Sandi Bawaan (12345678) Menjadi Sandi Pribadi</h4>
                                <p class="text-[11px] text-amber-800 dark:text-amber-200/80 mt-0.5">Buat kata sandimu sendiri sekarang agar akun NISN-mu aman, atau klik mulai jelajah jika ingin mengubahnya nanti.</p>
                            </div>
                        </div>
                        <form onsubmit="submitChangePassword(event)" class="grid sm:grid-cols-3 gap-2">
                            <input id="newCustomPassInput" type="password" minlength="4" placeholder="Sandi baru (min. 4 karakter)" required
                                class="px-3 py-2 text-xs rounded-xl bg-white dark:bg-slate-800 border border-amber-300 dark:border-slate-700">
                            <input id="confirmCustomPassInput" type="password" minlength="4" placeholder="Ulangi sandi baru" required
                                class="px-3 py-2 text-xs rounded-xl bg-white dark:bg-slate-800 border border-amber-300 dark:border-slate-700">
                            <button type="submit" class="py-2 px-3 rounded-xl bg-teal-800 hover:bg-teal-700 text-white text-xs font-extrabold transition">
                                Simpan Sandi Baru
                            </button>
                        </form>
                    </div>` : `
                    <div class="p-3.5 rounded-2xl bg-emerald-50 dark:bg-emerald-950/40 border border-emerald-200 dark:border-emerald-800 flex items-center justify-between text-xs">
                        <span class="text-emerald-800 dark:text-emerald-300 font-semibold">✅ Kata sandi pribadimu sudah aktif untuk NISN ${currentStudent.nisn}.</span>
                        <button onclick="openChangePasswordModal()" class="px-3 py-1.5 rounded-lg bg-emerald-700 text-white font-bold">Ubah Sandi</button>
                    </div>`}

                    <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
                        <button onclick="closeUniversalModal(); flyToPreset(0)" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-extrabold">
                            🛰️ Terbang ke Peta Satelit
                        </button>
                        <div class="flex items-center gap-2">
                            <button onclick="closeUniversalModal(); logoutNisn();" class="px-4 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-xs font-extrabold">
                                🚪 Keluar / Ganti NISN
                            </button>
                            <button onclick="closeUniversalModal()" class="px-5 py-2.5 rounded-xl bg-teal-800 hover:bg-teal-700 text-white text-xs font-extrabold">
                                Mulai Jelajahi Materi →
                            </button>
                        </div>
                    </div>
                </div>
            `;
            openUniversalModal();
        }

        function openChangePasswordModal() {
            if (!currentStudent) return;
            document.getElementById('modalHeaderBadge').textContent = 'KEAMANAN AKUN • UBAH KATA SANDI NISN';
            document.getElementById('modalBodyContent').innerHTML = `
                <div class="max-w-md mx-auto space-y-4 py-1">
                    <div>
                        <h3 class="text-lg font-extrabold text-slate-900 dark:text-white">Ubah Kata Sandi Pribadi</h3>
                        <p class="text-xs text-slate-500 dark:text-slate-400">NISN: <strong class="font-mono">${currentStudent.nisn}</strong> (${currentStudent.name})</p>
                    </div>
                    <form onsubmit="submitChangePassword(event)" class="space-y-3">
                        <div>
                            <label class="block text-xs font-bold mb-1">Kata Sandi Baru (Min. 4 Karakter)</label>
                            <div class="relative">
                                <input id="newCustomPassInput" type="password" minlength="4" placeholder="Ketik sandi barumu sendiri..." required
                                    class="w-full pl-3.5 pr-10 py-2.5 text-sm rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700">
                                <button type="button" onclick="togglePasswordVisibility('newCustomPassInput', this)" class="absolute right-3 top-2.5 text-sm">👁️</button>
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-bold mb-1">Ulangi Kata Sandi Baru</label>
                            <input id="confirmCustomPassInput" type="password" minlength="4" placeholder="Ketik ulang sandi baru..." required
                                class="w-full px-3.5 py-2.5 text-sm rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700">
                        </div>
                        <button type="submit" class="w-full py-2.5 rounded-xl bg-teal-800 hover:bg-teal-700 text-white text-xs font-extrabold">
                            Simpan Perubahan Sandi ✓
                        </button>
                    </form>
                </div>
            `;
            openUniversalModal();
        }

        function submitChangePassword(e) {
            e.preventDefault();
            if (!currentStudent) return;
            const p1 = document.getElementById('newCustomPassInput')?.value || '';
            const p2 = document.getElementById('confirmCustomPassInput')?.value || '';
            if (p1.length < 4) {
                showToast('Kata sandi baru minimal 4 karakter!');
                return;
            }
            if (p1 !== p2) {
                showToast('Konfirmasi sandi tidak cocok!');
                return;
            }
            if (nisnAccountsDB[currentStudent.nisn]) {
                nisnAccountsDB[currentStudent.nisn].password = btoa(p1);
                nisnAccountsDB[currentStudent.nisn].isDefaultPass = (p1 === '12345678');
                localStorage.setItem('azril_atlas_nisn_accounts', JSON.stringify(nisnAccountsDB));
            }
            currentStudent.isDefaultPass = (p1 === '12345678');
            localStorage.setItem('azril_atlas_nisn_user', JSON.stringify(currentStudent));
            updateNisnUI();
            closeUniversalModal();
            showToast('Kata sandi pribadimu berhasil diperbarui!');
        }

        function openNisnModal() {
            if (currentStudent && currentStudent.nisn) {
                openWelcomeProfileInteraction();
                return;
            }
            syncEntryGateVisibility();
        }

        function logoutNisn() {
            currentStudent = null;
            localStorage.removeItem('azril_atlas_nisn_user');
            updateNisnUI();
            showToast('Berhasil keluar dari akun NISN');
        }

        // =========================================================================
        // 7C. FILTER ADAT KEPULAUAN, MODE PRESENTASI, JAM ZONA WAKTU, MUSON & SKALA
        // =========================================================================
        let selectedAdatIsland = 'Semua';
        function filterAdatIsland(island, btnEl) {
            selectedAdatIsland = island;
            document.querySelectorAll('.adat-island-btn').forEach(b => {
                b.className = 'adat-island-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200';
            });
            if (btnEl) btnEl.className = 'adat-island-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-teal-800 text-white';
            renderAdatGrid();
        }

        let isPresentationMode = false;
        function togglePresentationMode() {
            isPresentationMode = !isPresentationMode;
            document.documentElement.style.fontSize = isPresentationMode ? '18px' : '16px';
            const btn = document.getElementById('presentationBtn');
            if (btn) btn.classList.toggle('bg-amber-400', isPresentationMode);
            showToast(isPresentationMode ? 'Mode Presentasi Kelas Aktif (Teks Diperbesar)' : 'Mode Tampilan Normal');
        }

        function startIndonesiaClocks() {
            const updateClocks = () => {
                const now = new Date();
                const fmt = (tz) => new Intl.DateTimeFormat('id-ID', {
                    timeZone: tz, hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: false
                }).format(now);
                const elWib = document.getElementById('clockWIB');
                const elWita = document.getElementById('clockWITA');
                const elWit = document.getElementById('clockWIT');
                if (elWib) elWib.textContent = fmt('Asia/Jakarta');
                if (elWita) elWita.textContent = fmt('Asia/Makassar');
                if (elWit) elWit.textContent = fmt('Asia/Jayapura');
            };
            updateClocks();
            setInterval(updateClocks, 1000);
        }

        function setMonsoonMode(type) {
            const box = document.getElementById('monsoonResultBox');
            const btnB = document.getElementById('btnMusonBarat');
            const btnT = document.getElementById('btnMusonTimur');
            if (!box) return;

            if (type === 'barat') {
                btnB.className = 'py-2 px-3 rounded-xl bg-teal-800 text-white text-xs font-bold transition';
                btnT.className = 'py-2 px-3 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 text-xs font-bold transition';
                box.innerHTML = `
                    <div class="font-extrabold text-teal-900 dark:text-teal-300">Angin Muson Barat (Oktober – April)</div>
                    <p class="text-slate-600 dark:text-slate-300 leading-relaxed">Bertiup dari Benua Asia (tekanan tinggi) menuju Benua Australia (tekanan rendah) melewati Samudra Hindia & Laut Jawa yang luas sehingga membawa banyak uap air → <strong>Musim Hujan</strong> di sebagian besar Indonesia.</p>
                `;
            } else {
                btnT.className = 'py-2 px-3 rounded-xl bg-amber-600 text-white text-xs font-bold transition';
                btnB.className = 'py-2 px-3 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 text-xs font-bold transition';
                box.innerHTML = `
                    <div class="font-extrabold text-amber-800 dark:text-amber-300">Angin Muson Timur (April – Oktober)</div>
                    <p class="text-slate-600 dark:text-slate-300 leading-relaxed">Bertiup dari Benua Australia yang kering (tekanan tinggi) menuju Benua Asia (tekanan rendah) melewati gurun luas sehingga minim uap air → <strong>Musim Kemarau</strong> di sebagian besar wilayah Indonesia.</p>
                `;
            }
        }

        function calculateMapScale() {
            const cm = parseFloat(document.getElementById('calcMapCm')?.value || '0');
            const scale = parseFloat(document.getElementById('calcMapScale')?.value || '0');
            const out = document.getElementById('calcScaleOutput');
            const form = document.getElementById('calcScaleFormula');
            if (!out || !form) return;
            const totalCm = cm * scale;
            const meters = totalCm / 100;
            const km = totalCm / 100000;
            out.textContent = `${km.toLocaleString('id-ID', { maximumFractionDigits: 2 })} km (${meters.toLocaleString('id-ID')} meter)`;
            form.textContent = `Rumus: Js = Jp × Skala = ${cm} cm × ${scale.toLocaleString('id-ID')}`;
        }

        // =========================================================================
        // 8. INISIALISASI SAAT HALAMAN SELESAI DIMUAT
        // =========================================================================
        window.addEventListener('DOMContentLoaded', () => {
            if (localStorage.getItem('azril_atlas_theme') === 'dark') {
                document.documentElement.classList.add('dark');
            }
            const compareBadge = document.getElementById('compareCountBadge');
            if (compareBadge) compareBadge.textContent = comparedProvinces.length;

            updateNisnUI();
            startIndonesiaClocks();
            calculateMapScale();
            initSatelliteMap();
            initBeforeAfterSlider();
            renderProvincesGrid();
            renderBiodiversitySection();
            renderSdaSection();
            renderAdatGrid();
            renderTopicCategories();
            renderTopicsList(true);
            renderCultureAndTimeline();
            startNewGameRound();
            renderLabCase();
            renderQuizQuestion();
        });
    </script>
</body>
</html>