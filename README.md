<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SAKA WATU GUNUNG – Studio Seni Pahat Batu</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        stoneDark: '#1c1917',
                        stoneCard: '#292524',
                        stoneBorder: '#44403c',
                        terracotta: '#9a3412',
                        terracottaHover: '#7c2d12',
                        goldAccent: '#d97706',
                        goldLight: '#fbbf24',
                        earthGray: '#44403c',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Cinzel', 'Playfair Display', 'serif'],
                    }
                }
            }
        };
    </script>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;600;700;800&family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0c0a09;
            color: #f5f5f4;
            top: 0 !important;
        }
        .font-serif { font-family: 'Playfair Display', serif; }
        section[id], div[id] { scroll-margin-top: 8.5rem; }
        #statue-subcategory-bar { scroll-margin-top: 9rem; }
        .bg-stone-texture {
            background-image: radial-gradient(#292524 1px, transparent 1px), radial-gradient(#292524 1px, #0c0a09 1px);
            background-size: 40px 40px;
            background-position: 0 0, 20px 20px;
        }
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #1c1917; }
        ::-webkit-scrollbar-thumb { background: #44403c; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #d97706; }

        body.public-protected img,
        body.public-protected video {
            -webkit-user-select: none;
            user-select: none;
            -webkit-touch-callout: none;
        }
        .swg-media-shield { position: relative; overflow: hidden; }
        body.public-protected .swg-media-shield::after {
            content: "";
            position: absolute;
            inset: 0;
            pointer-events: none;
            background: transparent;
        }
        .swg-media-shield video,
        .swg-media-shield iframe {
            width: 100%;
            height: 100%;
            display: block;
            border: 0;
            object-fit: contain;
            background-color: #0c0a09;
        }

        /* Efek zoom halus saat kursor berada di atas gambar kartu Kategori Produk */
        .group:hover .swg-cat-card-bg,
        .group:focus-within .swg-cat-card-bg {
            transform: scale(1.12);
            filter: brightness(1.08);
        }

        /* Zoom interaktif pada modal detail produk */
        .swg-zoom-container {
            cursor: zoom-in;
            position: relative;
            overflow: hidden;
            touch-action: manipulation;
        }
        .swg-zoom-container.is-max-zoom {
            cursor: zoom-out;
        }
        .swg-zoom-img {
            transition: transform 0.16s ease-out, transform-origin 0.12s ease-out;
            transform-origin: center center;
            will-change: transform;
        }
        .swg-zoom-badge {
            position: absolute;
            bottom: 0.75rem;
            right: 0.75rem;
            z-index: 20;
            padding: 0.2rem 0.6rem;
            border-radius: 9999px;
            background: rgba(12, 10, 9, 0.9);
            border: 1px solid rgba(217, 119, 6, 0.6);
            color: #fbbf24;
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 0.03em;
            pointer-events: none;
            opacity: 0;
            transform: translateY(4px);
            transition: opacity 0.18s ease, transform 0.18s ease;
        }
        .swg-zoom-badge.is-visible { opacity: 1; transform: translateY(0); }

        .goog-te-banner-frame.skiptranslate,
        .goog-te-gadget-icon,
        #goog-gt-tt,
        .goog-te-balloon-frame,
        .VIpgJd-ZVi9od-ORHb-OEVmcd,
        .VIpgJd-ZVi9od-l4eHX-hSRGPd { display: none !important; }
        .goog-te-gadget-simple {
            background-color: #1c1917 !important;
            border: 1px solid #44403c !important;
            padding: 6px 10px !important;
            border-radius: 0.75rem !important;
            font-family: 'Inter', sans-serif !important;
            font-size: 12px !important;
            color: #f5f5f4 !important;
            width: 100%;
            display: flex !important;
            align-items: center;
            justify-content: space-between;
        }

        /* Portfolio & Contact styles */
        .swg-contact-wrap {
            --swg-bg: #141210;
            --swg-card: #1e1a17;
            --swg-text: #f5efe6;
            --swg-muted: #c7bdb0;
            --swg-accent: #d9822b;
            --swg-border: rgba(245, 239, 230, 0.14);
            background: var(--swg-bg);
            color: var(--swg-text);
            padding: 44px 20px;
            font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
        }
        .swg-contact-grid {
            max-width: 1120px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 24px;
        }
        .swg-contact-info, .swg-contact-form {
            background: var(--swg-card);
            border: 1px solid var(--swg-border);
            border-radius: 16px;
            padding: 26px;
        }
        .swg-kicker {
            margin: 0 0 6px;
            font-size: 12px;
            letter-spacing: 0.08em;
            text-transform: uppercase;
            color: var(--swg-accent);
            font-weight: 700;
        }
        .swg-title { margin: 0 0 10px; font-size: 28px; }
        .swg-lead { margin: 0 0 20px; color: var(--swg-muted); line-height: 1.55; }
        .swg-info-list { list-style: none; padding: 0; margin: 0; display: grid; gap: 14px; }
        .swg-info-list li { display: flex; flex-direction: column; gap: 3px; }
        .swg-info-list a { color: var(--swg-accent); text-decoration: none; }
        .swg-info-list a:hover { text-decoration: underline; }
        .swg-contact-form h3 { margin: 0 0 14px; font-size: 20px; }
        .swg-contact-form label { display: block; font-size: 13px; margin: 12px 0 5px; color: var(--swg-muted); }
        .swg-contact-form input,
        .swg-contact-form select,
        .swg-contact-form textarea {
            width: 100%;
            box-sizing: border-box;
            border-radius: 10px;
            border: 1px solid var(--swg-border);
            background: #120f0d;
            color: var(--swg-text);
            padding: 10px 12px;
            font-size: 14px;
            font-family: inherit;
        }
        .swg-actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 16px; }
        .swg-btn { border: 0; border-radius: 10px; padding: 10px 14px; font-size: 14px; font-weight: 600; cursor: pointer; }
        .swg-btn-primary { background: var(--swg-accent); color: #141210; }
        .swg-btn-secondary { background: #2f2924; color: var(--swg-text); border: 1px solid var(--swg-border); }
        .swg-btn-ghost { background: transparent; color: var(--swg-muted); border: 1px solid var(--swg-border); }
        .swg-status { min-height: 20px; margin: 12px 0 0; font-size: 13px; color: var(--swg-accent); }

        .swg-pf-wrap {
            --pf-bg: #141210;
            --pf-card: #1e1a17;
            --pf-text: #f5efe6;
            --pf-muted: #c7bdb0;
            --pf-accent: #d9822b;
            --pf-border: rgba(245, 239, 230, 0.14);
            background: var(--pf-bg);
            color: var(--pf-text);
            padding: 56px 20px;
            font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
        }
        .swg-pf-container { max-width: 1120px; margin: 0 auto; }
        .swg-pf-head {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: flex-end;
            gap: 18px;
            margin-bottom: 24px;
        }
        .swg-pf-kicker {
            margin: 0 0 6px;
            font-size: 12px;
            letter-spacing: 0.08em;
            text-transform: uppercase;
            color: var(--pf-accent);
            font-weight: 700;
        }
        .swg-pf-title { margin: 0 0 8px; font-size: clamp(24px, 3vw, 34px); }
        .swg-pf-lead { margin: 0; max-width: 640px; color: var(--pf-muted); line-height: 1.55; }
        .swg-pf-filters { display: flex; flex-wrap: wrap; gap: 8px; }
        .swg-pf-chip {
            background: var(--pf-card);
            color: var(--pf-muted);
            border: 1px solid var(--pf-border);
            border-radius: 999px;
            padding: 8px 14px;
            font-size: 13px;
            cursor: pointer;
        }
        .swg-pf-chip.is-active {
            background: var(--pf-accent);
            color: #141210;
            border-color: var(--pf-accent);
            font-weight: 700;
        }
        .swg-pf-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; }
        .swg-pf-card {
            background: var(--pf-card);
            border: 1px solid var(--pf-border);
            border-radius: 16px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }
        .swg-pf-thumb {
            min-height: 190px;
            padding: 18px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            background: linear-gradient(155deg, rgba(217, 130, 43, 0.22), rgba(20, 18, 16, 0.92));
            border-bottom: 1px solid var(--pf-border);
            position: relative;
        }
        .swg-pf-badge {
            align-self: flex-start;
            font-size: 11px;
            font-weight: 600;
            padding: 4px 10px;
            border-radius: 999px;
            background: rgba(20, 18, 16, 0.82);
            color: var(--pf-accent);
            border: 1px solid var(--pf-border);
        }
        .swg-pf-thumb-label { font-size: 18px; font-weight: 700; letter-spacing: 0.02em; text-shadow: 0 2px 6px rgba(0,0,0,0.7); }
        .swg-pf-body { padding: 18px; display: flex; flex-direction: column; gap: 10px; flex: 1; }
        .swg-pf-loc { margin: 0; font-size: 12px; color: var(--pf-accent); }
        .swg-pf-card h3 { margin: 0; font-size: 19px; }
        .swg-pf-desc { font-size: 13px; color: var(--pf-muted); line-height: 1.55; flex: 1; }
        .swg-pf-desc p + p { margin-top: 0.5rem; }
        .swg-pf-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 8px;
            padding-top: 12px;
            border-top: 1px solid var(--pf-border);
            font-size: 12px;
            color: var(--pf-muted);
        }
        .swg-pf-btn-sm {
            background: transparent;
            color: var(--pf-text);
            border: 1px solid var(--pf-border);
            border-radius: 8px;
            padding: 6px 12px;
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
        }
        .swg-pf-btn-sm:hover { border-color: var(--pf-accent); color: var(--pf-accent); }
        .swg-pf-modal {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.8);
            display: grid;
            place-items: center;
            padding: 16px;
            z-index: 9998;
        }
        .swg-pf-modal[hidden] { display: none; }
        .swg-pf-modal-box {
            position: relative;
            width: 100%;
            max-width: 680px;
            max-height: 90vh;
            overflow-y: auto;
            background: var(--pf-card);
            border: 1px solid var(--pf-border);
            border-radius: 16px;
            padding: 24px;
        }
        .swg-pf-close {
            position: absolute;
            top: 12px;
            right: 14px;
            background: transparent;
            color: var(--pf-text);
            border: 0;
            font-size: 28px;
            line-height: 1;
            cursor: pointer;
        }
        .swg-pf-specs { margin: 14px 0 20px; padding-left: 18px; color: var(--pf-muted); display: grid; gap: 6px; font-size: 13px; }
        .swg-pf-modal-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            align-items: center;
            padding-top: 14px;
            border-top: 1px solid var(--pf-border);
        }
        .swg-pf-btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: var(--pf-accent);
            color: #141210;
            text-decoration: none;
            font-weight: 700;
            padding: 10px 16px;
            border-radius: 10px;
            font-size: 13px;
            transition: opacity 0.2s;
        }
        .swg-pf-btn:hover { opacity: 0.9; }
        .swg-pf-btn-email {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: #2f2924;
            color: var(--pf-text);
            border: 1px solid var(--pf-border);
            text-decoration: none;
            font-weight: 700;
            padding: 10px 16px;
            border-radius: 10px;
            font-size: 13px;
            transition: border-color 0.2s, color 0.2s;
        }
        .swg-pf-btn-email:hover { border-color: var(--pf-accent); color: var(--pf-accent); }
    </style>
</head>
<body class="min-h-screen flex flex-col bg-stoneDark text-stone-100 antialiased selection:bg-goldAccent selection:text-stone-900 public-protected" id="beranda">

    <!-- Toast Notification -->
    <div id="toast" role="status" aria-live="polite" class="fixed bottom-5 right-5 z-[10000] transform translate-y-20 opacity-0 transition-all duration-300 bg-stone-800 border border-goldAccent text-stone-100 px-6 py-3 rounded-xl shadow-2xl flex items-center space-x-3 max-w-sm">
        <i id="toast-icon" class="fa-solid fa-circle-check text-goldAccent text-xl flex-shrink-0"></i>
        <div>
            <h4 class="font-bold text-sm">Informasi Saka Watu Gunung</h4>
            <p id="toast-msg" class="text-xs text-stone-300">Berhasil diproses!</p>
        </div>
    </div>

    <!-- Header / Navbar -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-stoneDark/95 backdrop-blur-md border-b border-stone-800 transition-all duration-300" id="navbar">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 hidden md:block">
            <div class="flex items-center justify-between pb-3 border-b border-stone-800/80 gap-4">
                <a href="#beranda" class="flex items-center space-x-3 group flex-shrink-0">
                    <div id="brand-logo-container-desktop" class="hidden w-10 h-10 rounded-xl bg-gradient-to-br from-stone-100 via-stone-200 to-stone-300 items-center justify-center shadow-lg border border-goldAccent/50 group-hover:scale-105 transition overflow-hidden p-1">
                        <img id="brand-logo-img-desktop" src="" alt="Logo Custom" class="hidden w-full h-full object-cover rounded-lg">
                    </div>
                    <div class="inline-flex flex-col leading-tight select-none">
                        <span class="font-serif font-bold text-lg sm:text-xl tracking-[0.22em] text-stone-100 block group-hover:text-goldAccent transition">SAKA WATU GUNUNG</span>
                        <span class="text-[10px] uppercase tracking-[0.14em] text-goldAccent font-semibold block w-full mt-0.5">Studio Seni Pahat Batu</span>
                    </div>
                </a>

                <div class="flex items-center gap-3">
                    <button type="button" onclick="bukaModalPencarian()" title="Cari Karya, Batu, atau Artikel (Ctrl+K)" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-stoneCard/90 hover:bg-stone-800 border border-stone-700/90 hover:border-goldAccent/60 text-stone-200 hover:text-goldLight text-xs transition shadow-sm">
                        <i class="fa-solid fa-magnifying-glass text-goldAccent"></i>
                        <span class="text-stone-300" data-i18n="btn_search">Cari Karya...</span>
                        <kbd class="px-1.5 py-0.5 text-[10px] font-mono bg-stoneDark border border-stone-700 rounded text-stone-400">Ctrl+K</kbd>
                    </button>

                    <div class="relative" id="lang-dropdown-wrapper">
                        <button type="button" onclick="toggleLangDropdown()" aria-label="Pilih Bahasa" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-stoneCard/90 hover:bg-stone-800 border border-stone-700/90 hover:border-goldAccent/60 text-stone-200 hover:text-goldLight text-xs font-semibold transition shadow-sm">
                            <i class="fa-solid fa-globe text-goldAccent"></i>
                            <span id="current-lang-badge">ID</span>
                            <i class="fa-solid fa-chevron-down text-[9px] text-stone-400"></i>
                        </button>

                        <div id="lang-dropdown-menu" class="hidden absolute right-0 top-full mt-2 w-64 bg-stoneCard border border-stone-700 rounded-2xl shadow-2xl p-3 z-50 space-y-2">
                            <div class="px-2 pb-1.5 border-b border-stone-800 flex items-center justify-between">
                                <span class="text-[11px] font-bold uppercase tracking-wider text-goldLight" data-i18n="lang_select_title">Pilih Bahasa Web</span>
                                <span class="text-[10px] text-stone-400">Auto-Translate</span>
                            </div>
                            <div class="grid grid-cols-1 gap-1 max-h-60 overflow-y-auto pr-0.5">
                                <button type="button" onclick="ubahBahasa('id', 'ID')" class="lang-option-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium bg-goldAccent/15 text-goldLight border border-goldAccent/30 transition"><span>🇮🇩 Bahasa Indonesia</span><span class="text-[10px] font-bold">ID</span></button>
                                <button type="button" onclick="ubahBahasa('en', 'EN')" class="lang-option-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium text-stone-200 hover:bg-stone-800 transition"><span>🇬🇧 English</span><span class="text-[10px] text-stone-400">EN</span></button>
                            </div>
                            <div class="pt-2 border-t border-stone-800">
                                <div id="google_translate_element" class="w-full overflow-hidden"></div>
                            </div>
                        </div>
                    </div>

                    <button type="button" id="header-admin-login-btn" data-admin-action="login" class="hidden inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 border border-amber-400/60 text-xs font-bold transition shadow-md hover:brightness-110 whitespace-nowrap">
                        <i id="header-admin-login-icon" class="fa-solid fa-lock"></i>
                        <span id="header-admin-login-label">Login Admin</span>
                    </button>
                </div>
            </div>

            <nav aria-label="Navigasi Utama" class="pt-3.5 pb-1 flex items-center justify-center gap-5 lg:gap-8 text-sm lg:text-base font-semibold">
                <div class="relative group">
                    <a href="#beranda" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-stone-200 hover:text-goldLight hover:bg-stone-800/80 transition">
                        <span data-i18n="nav_home">Beranda</span>
                        <i class="fa-solid fa-chevron-down text-xs text-goldAccent transition-transform duration-200 group-hover:rotate-180"></i>
                    </a>
                    <div class="absolute left-0 top-full pt-2 w-64 opacity-0 invisible translate-y-1 group-hover:opacity-100 group-hover:visible group-hover:translate-y-0 transition-all duration-200 z-50">
                        <div class="bg-stoneCard border border-stone-700/90 rounded-2xl shadow-2xl p-2.5 space-y-1">
                            <a href="#beranda-hero" class="flex items-center space-x-3 px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-landmark text-goldAccent w-4 text-center"></i><span>Tentang Saka Watu Gunung</span></a>
                            <a href="#warisan" class="flex items-center space-x-3 px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-monument text-goldAccent w-4 text-center"></i><span>Tentang Trowulan</span></a>
                            <a href="#feed-container" class="flex items-center space-x-3 px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-newspaper text-goldAccent w-4 text-center"></i><span>Informasi Trowulan</span></a>
                        </div>
                    </div>
                </div>

                <div class="relative group">
                    <a href="#tentang" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-stone-200 hover:text-goldLight hover:bg-stone-800/80 transition">
                        <span data-i18n="nav_about">Tim &amp; Proses</span>
                        <i class="fa-solid fa-chevron-down text-xs text-goldAccent transition-transform duration-200 group-hover:rotate-180"></i>
                    </a>
                    <div class="absolute left-0 top-full pt-2 w-60 opacity-0 invisible translate-y-1 group-hover:opacity-100 group-hover:visible group-hover:translate-y-0 transition-all duration-200 z-50">
                        <div class="bg-stoneCard border border-stone-700/90 rounded-2xl shadow-2xl p-2.5 space-y-1">
                            <a href="#tim-master-pahat" class="flex items-center space-x-3 px-4 py-3 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-users-gear text-goldAccent w-4 text-center"></i><span data-i18n="nav_sculptor">Tim Master Pahat</span></a>
                            <a href="#proses" class="flex items-center space-x-3 px-4 py-3 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-hammer text-goldAccent w-4 text-center"></i><span data-i18n="nav_process">Proses Pahat</span></a>
                            <a href="#material" class="flex items-center space-x-3 px-4 py-3 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-layer-group text-goldAccent w-4 text-center"></i><span data-i18n="nav_material">Tekstur Batu</span></a>
                        </div>
                    </div>
                </div>

                <div class="relative group">
                    <a href="#kategori-produk-page" data-category-nav="Semua" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-stone-200 hover:text-goldLight hover:bg-stone-800/80 transition">
                        <span data-i18n="nav_gallery">Koleksi Produk</span>
                        <i class="fa-solid fa-chevron-down text-xs text-goldAccent transition-transform duration-200 group-hover:rotate-180"></i>
                    </a>
                    <div class="absolute left-0 top-full pt-2 w-72 opacity-0 invisible translate-y-1 group-hover:opacity-100 group-hover:visible group-hover:translate-y-0 transition-all duration-200 z-50">
                        <div class="bg-stoneCard border border-stone-700/90 rounded-2xl shadow-2xl p-2.5 space-y-1">
                            <a href="#kategori-produk-page" data-category-nav="Semua" class="flex items-center space-x-3 px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-border-all text-goldAccent w-4 text-center"></i><span>Halaman Kategori Produk</span></a>
                            <div id="desktop-category-nav-list" class="space-y-1"></div>
                        </div>
                    </div>
                </div>

                <div class="relative group">
                    <a href="#portofolio-produk" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-stone-200 hover:text-goldLight hover:bg-stone-800/80 transition">
                        <span data-i18n="nav_portfolio">Portofolio Produk</span>
                        <i class="fa-solid fa-chevron-down text-xs text-goldAccent transition-transform duration-200 group-hover:rotate-180"></i>
                    </a>
                    <div class="absolute right-0 top-full pt-2 w-72 opacity-0 invisible translate-y-1 group-hover:opacity-100 group-hover:visible group-hover:translate-y-0 transition-all duration-200 z-50">
                        <div class="bg-stoneCard border border-stone-700/90 rounded-2xl shadow-2xl p-2.5 space-y-1">
                            <a href="#portofolio-produk" class="flex items-center space-x-3 px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-briefcase text-goldAccent w-4 text-center"></i><span>Portofolio Produk &amp; Proyek Klien</span></a>
                            <div id="desktop-portfolio-dynamic-list" class="space-y-1 max-h-56 overflow-y-auto pr-0.5"></div>
                        </div>
                    </div>
                </div>

                <div class="relative group">
                    <a href="#pengiriman" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-stone-200 hover:text-goldLight hover:bg-stone-800/80 transition">
                        <span data-i18n="nav_shipping">Pengiriman</span>
                        <i class="fa-solid fa-chevron-down text-xs text-goldAccent transition-transform duration-200 group-hover:rotate-180"></i>
                    </a>
                    <div class="absolute right-0 top-full pt-2 w-64 opacity-0 invisible translate-y-1 group-hover:opacity-100 group-hover:visible group-hover:translate-y-0 transition-all duration-200 z-50">
                        <div class="bg-stoneCard border border-stone-700/90 rounded-2xl shadow-2xl p-2.5 space-y-1">
                            <a href="#pengiriman" class="flex items-center space-x-3 px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-truck-fast text-goldAccent w-4 text-center"></i><span>Standar Logistik &amp; Peti Kayu</span></a>
                            <a href="#dokumentasi-pengiriman" class="flex items-center space-x-3 px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-images text-goldAccent w-4 text-center"></i><span>Galeri Proses Pengiriman</span></a>
                        </div>
                    </div>
                </div>

                <a href="#hubungi-kami" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-stone-200 hover:text-goldLight hover:bg-stone-800/80 transition">
                    <span data-i18n="nav_contact">Kontak &amp; Alamat</span>
                </a>

                <a href="#kalkulator" class="inline-flex items-center justify-center gap-2 px-4 py-2 rounded-xl bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 text-xs lg:text-sm font-bold shadow-lg hover:brightness-110 transition whitespace-nowrap">
                    <i class="fa-solid fa-compass-drafting text-xs"></i>
                    <span data-i18n="nav_custom">Pesan Custom</span>
                </a>
            </nav>
        </div>

        <!-- Mobile Header -->
        <div class="max-w-7xl mx-auto px-4 h-20 flex md:hidden items-center justify-between gap-3">
            <a href="#beranda" class="flex items-center space-x-2.5 group flex-shrink-0">
                <div id="brand-logo-container-mobile" class="hidden w-9 h-9 rounded-xl bg-gradient-to-br from-stone-100 via-stone-200 to-stone-300 items-center justify-center shadow border border-goldAccent/50 overflow-hidden p-1">
                    <img id="brand-logo-img-mobile" src="" alt="Logo Custom" class="hidden w-full h-full object-cover rounded-lg">
                </div>
                <div class="inline-flex flex-col leading-tight select-none">
                    <span class="font-serif font-bold text-sm tracking-[0.18em] text-stone-100 block">SAKA WATU GUNUNG</span>
                    <span class="text-[8px] uppercase tracking-[0.06em] text-goldAccent font-semibold block w-full mt-0.5">Studio Seni Pahat Batu</span>
                </div>
            </a>

            <div class="flex items-center gap-2">
                <button type="button" onclick="bukaModalPencarian()" aria-label="Buka Pencarian" class="p-2.5 rounded-xl border border-stone-700/80 bg-stoneCard/90 text-goldAccent transition flex items-center justify-center"><i class="fa-solid fa-magnifying-glass text-sm"></i></button>
                <button type="button" onclick="bukaMobileTranslator()" aria-label="Pilih Bahasa" class="px-2.5 py-2.5 rounded-xl border border-stone-700/80 bg-stoneCard/90 text-stone-200 text-xs font-bold transition flex items-center gap-1"><i class="fa-solid fa-globe text-goldAccent"></i><span id="mobile-lang-badge">ID</span></button>
                <button type="button" id="mobile-header-admin-login-btn" data-admin-action="login" class="hidden px-2.5 py-2.5 rounded-xl border border-amber-400/60 bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 text-xs font-bold transition shadow-md flex items-center gap-1"><i id="mobile-header-admin-login-icon" class="fa-solid fa-lock"></i><span id="mobile-header-admin-login-label">Admin</span></button>
                <button id="menu-btn" type="button" aria-label="Buka Menu Navigasi" aria-expanded="false" class="p-2.5 rounded-xl border border-stone-700/80 bg-stoneCard/90 text-stone-200 hover:text-goldAccent transition flex items-center justify-center"><i id="menu-icon" class="fa-solid fa-bars text-lg"></i></button>
            </div>
        </div>

        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-stoneCard border-b border-stone-800 px-5 py-5 space-y-3 max-h-[calc(100vh-5rem)] overflow-y-auto shadow-2xl">
            <div onclick="bukaModalPencarian()" class="flex items-center gap-2.5 bg-stoneDark border border-stone-700 rounded-xl px-3.5 py-2.5 text-stone-400 text-xs cursor-pointer">
                <i class="fa-solid fa-magnifying-glass text-goldAccent"></i>
                <span>Cari patung, batu, proyek, atau artikel...</span>
            </div>

            <div class="rounded-xl bg-stoneDark/50 border border-stone-800/80 p-2 space-y-1">
                <button type="button" onclick="toggleMobileSubmenu()" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-sm font-semibold text-goldLight hover:bg-stone-800 transition">
                    <span data-i18n="nav_about">Tim &amp; Proses</span>
                    <i id="mobile-about-chevron" class="fa-solid fa-chevron-down text-xs text-goldAccent transition-transform duration-200 rotate-180"></i>
                </button>
                <div id="mobile-about-submenu" class="pl-4 border-l-2 border-goldAccent/40 ml-3 space-y-1">
                    <a href="#tim-master-pahat" class="mobile-nav-link flex items-center space-x-2 px-3 py-2.5 rounded-lg text-xs font-medium text-stone-300 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-users-gear text-goldAccent w-4"></i><span>Tim Master Pahat</span></a>
                    <a href="#proses" class="mobile-nav-link flex items-center space-x-2 px-3 py-2.5 rounded-lg text-xs font-medium text-stone-300 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-hammer text-goldAccent w-4"></i><span>Proses Pahat</span></a>
                    <a href="#material" class="mobile-nav-link flex items-center space-x-2 px-3 py-2.5 rounded-lg text-xs font-medium text-stone-300 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-layer-group text-goldAccent w-4"></i><span>Tekstur Batu</span></a>
                </div>
            </div>

            <div class="rounded-xl bg-stoneDark/50 border border-stone-800/80 p-2 space-y-1">
                <button type="button" onclick="toggleMobileGallerySubmenu()" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-sm font-semibold text-goldLight hover:bg-stone-800 transition">
                    <span data-i18n="nav_gallery">Koleksi Produk</span>
                    <i id="mobile-gallery-chevron" class="fa-solid fa-chevron-down text-xs text-goldAccent transition-transform duration-200"></i>
                </button>
                <div id="mobile-gallery-submenu" class="hidden pl-4 border-l-2 border-goldAccent/40 ml-3 space-y-1">
                    <a href="#kategori-produk-page" data-category-nav="Semua" class="mobile-nav-link flex items-center space-x-2 px-3 py-2 rounded-lg text-xs font-medium text-stone-300 hover:bg-stone-800 hover:text-goldLight transition"><i class="fa-solid fa-border-all text-goldAccent w-4"></i><span>Halaman Kategori Produk</span></a>
                    <div id="mobile-category-nav-list" class="space-y-1"></div>
                </div>
            </div>

            <a href="#portofolio-produk" class="mobile-nav-link flex items-center justify-between px-4 py-3 rounded-xl bg-stoneDark/70 border border-stone-800/80 text-sm font-semibold text-stone-200"><span>Portofolio Produk</span><i class="fa-solid fa-arrow-right text-xs text-goldAccent"></i></a>
            <a href="#pengiriman" class="mobile-nav-link flex items-center justify-between px-4 py-3 rounded-xl bg-stoneDark/70 border border-stone-800/80 text-sm font-semibold text-stone-200"><span>Pengiriman</span><i class="fa-solid fa-arrow-right text-xs text-goldAccent"></i></a>
            <a href="#hubungi-kami" class="mobile-nav-link flex items-center justify-between px-4 py-3 rounded-xl bg-stoneDark/70 border border-stone-800/80 text-sm font-semibold text-stone-200"><span>Kontak &amp; Alamat</span><i class="fa-solid fa-arrow-right text-xs text-goldAccent"></i></a>

            <div class="pt-3 border-t border-stone-800 space-y-2">
                <a href="#kalkulator" class="mobile-nav-link w-full flex items-center justify-center gap-2 bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold py-3.5 px-4 rounded-xl shadow-lg text-sm"><i class="fa-solid fa-compass-drafting"></i><span>Pesan Custom</span></a>
                <button type="button" id="mobile-menu-admin-login-btn" data-admin-action="login" class="hidden w-full flex items-center justify-center gap-2 bg-stoneDark text-goldLight border border-goldAccent/60 font-bold py-3 px-4 rounded-xl text-xs"><i id="mobile-menu-admin-login-icon" class="fa-solid fa-lock text-goldAccent"></i><span id="mobile-menu-admin-login-label">Login Admin</span></button>
            </div>
        </div>
    </header>

    <!-- Search Modal -->
    <div id="search-modal" class="hidden fixed inset-0 z-50 bg-stone-950/85 backdrop-blur-md p-4 sm:p-6 md:pt-20 overflow-y-auto" onclick="tutupModalPencarianLuar(event)">
        <div class="max-w-3xl mx-auto bg-stoneCard border border-stone-700 rounded-3xl shadow-2xl overflow-hidden" onclick="event.stopPropagation()">
            <div class="p-4 sm:p-5 border-b border-stone-800 flex items-center gap-3 bg-stoneDark/90">
                <i class="fa-solid fa-magnifying-glass text-goldAccent text-lg pl-1"></i>
                <input type="text" id="global-search-input" oninput="jalankanPencarianGlobal()" placeholder="Cari karya: Dewi Sri, Buddha, Ganesha, Andesit, Terrazzo, Majapahit..." class="w-full bg-transparent text-stone-100 placeholder-stone-400 text-sm sm:text-base focus:outline-none">
                <button type="button" id="clear-search-btn" onclick="bersihkanInputPencarian()" class="hidden text-stone-400 hover:text-stone-200 px-2 py-1 text-xs"><i class="fa-solid fa-circle-xmark text-base"></i></button>
                <button type="button" onclick="tutupModalPencarian()" class="px-3 py-1.5 rounded-xl bg-stone-800 hover:bg-stone-700 text-stone-300 text-xs font-semibold border border-stone-700 transition">ESC</button>
            </div>
            <div id="search-results-container" class="p-4 sm:p-6 max-h-[65vh] overflow-y-auto space-y-3"></div>
            <div class="px-5 py-3 bg-stoneDark/80 border-t border-stone-800 flex items-center justify-between text-[11px] text-stone-400">
                <span id="search-status-text">Indeks karya &amp; informasi studio</span>
                <span>ESC untuk menutup</span>
            </div>
        </div>
    </div>

    <!-- Product Detail Modal (tanpa Jenis Patung) -->
    <div id="product-detail-modal" class="hidden fixed inset-0 z-50 bg-stone-950/90 backdrop-blur-md p-4 sm:p-6 overflow-y-auto flex items-center justify-center" onclick="if(event.target.id==='product-detail-modal') tutupModalDetailProduk()">
        <div class="max-w-5xl w-full bg-stoneCard border border-stone-700 rounded-3xl shadow-2xl overflow-hidden my-auto" onclick="event.stopPropagation()">
            <div class="px-5 sm:px-7 py-4 bg-stoneDark/95 border-b border-stone-800 flex items-center justify-between gap-3">
                <div class="min-w-0">
                    <span id="pdm-category" class="text-[10px] font-bold uppercase tracking-wider text-goldAccent block">Kategori Produk</span>
                    <h3 class="font-serif font-bold text-base sm:text-lg text-stone-100 truncate">Detail Produk</h3>
                </div>
                <div class="flex items-center gap-2">
                    <button type="button" id="pdm-admin-edit-btn" class="hidden px-3 py-2 rounded-xl bg-goldAccent/20 hover:bg-goldAccent text-goldLight hover:text-stone-950 border border-goldAccent/50 text-xs font-bold transition items-center gap-1.5"><i class="fa-solid fa-pen-to-square"></i><span>Edit Produk</span></button>
                    <button type="button" onclick="tutupModalDetailProduk()" class="w-9 h-9 rounded-xl bg-stone-800 hover:bg-stone-700 text-stone-300 border border-stone-700 flex items-center justify-center transition"><i class="fa-solid fa-xmark"></i></button>
                </div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 items-stretch">
                <div class="swg-media-shield swg-zoom-container relative bg-stoneDark border-b md:border-b-0 md:border-r border-stone-800 min-h-[320px] md:min-h-[480px] flex items-center justify-center overflow-hidden p-2">
                    <img id="pdm-image" src="" alt="Foto Detail Produk" class="swg-zoom-img w-full h-full max-h-[75vh] object-contain">
                    <span class="swg-zoom-badge" aria-hidden="true">1.8x</span>
                </div>
                <div class="p-5 sm:p-8 space-y-4 flex flex-col justify-center">
                    <div class="bg-goldAccent/10 border border-goldAccent/35 rounded-xl p-3 text-xs flex items-center gap-2.5 text-goldLight">
                        <i class="fa-solid fa-wand-magic-sparkles text-goldAccent flex-shrink-0"></i>
                        <span class="font-medium leading-relaxed">Melayani pesanan ukuran dan jenis bahan batu khusus sesuai dengan permintaan (Custom)</span>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 pt-1">
                        <button type="button" id="pdm-order-btn" class="w-full bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold py-3 px-3 rounded-xl text-xs flex items-center justify-center gap-1.5"><i class="fa-solid fa-calculator"></i><span>Pesan Karya</span></button>
                        <button type="button" id="pdm-wa-btn" class="w-full bg-stoneDark hover:bg-stone-800 text-goldLight border border-goldAccent/50 font-bold py-3 px-3 rounded-xl text-xs flex items-center justify-center gap-1.5"><i class="fa-brands fa-whatsapp"></i><span>Konsultasi WA</span></button>
                        <button type="button" id="pdm-email-btn" class="w-full bg-stoneDark hover:bg-stone-800 text-stone-200 border border-stone-700 font-bold py-3 px-3 rounded-xl text-xs flex items-center justify-center gap-1.5"><i class="fa-solid fa-envelope text-goldAccent"></i><span>Email</span></button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Admin Edit Catalog Product Modal -->
    <div id="admin-edit-product-modal" class="hidden fixed inset-0 z-[9999] bg-stone-950/90 backdrop-blur-md items-center justify-center p-4" onclick="if(event.target.id==='admin-edit-product-modal') tutupModalEditProduk()">
        <div class="bg-stoneCard border border-goldAccent/50 rounded-3xl p-6 sm:p-8 max-w-2xl w-full shadow-2xl space-y-5 my-auto max-h-[92vh] overflow-y-auto" onclick="event.stopPropagation()">
            <div class="flex items-start justify-between gap-3 border-b border-stone-800 pb-4">
                <div>
                    <span class="text-[10px] font-bold uppercase tracking-wider text-goldAccent block">Panel Edit Kartu Katalog (Admin)</span>
                    <h3 class="font-serif font-bold text-xl text-stone-100">Edit Produk Katalog</h3>
                </div>
                <button type="button" onclick="tutupModalEditProduk()" class="w-9 h-9 rounded-xl bg-stone-800 hover:bg-stone-700 text-stone-300 border border-stone-700 flex items-center justify-center transition"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <form id="admin-edit-product-form" onsubmit="simpanEditProduk(event)" class="space-y-4 text-xs sm:text-sm">
                <input type="hidden" id="edit-prod-id">
                <div class="space-y-1.5">
                    <label for="edit-prod-title" class="block text-xs font-semibold text-goldLight">Nama Produk *</label>
                    <input type="text" id="edit-prod-title" required placeholder="Masukkan nama produk..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-2.5 text-stone-100 focus:outline-none focus:border-goldAccent">
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1.5">
                        <label for="edit-prod-material-select" class="block text-xs font-semibold text-goldLight">Material Batu</label>
                        <select id="edit-prod-material-select" onchange="onChangeEditProdMaterialSelect()" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-2.5 text-stone-100 focus:outline-none focus:border-goldAccent"></select>
                    </div>
                    <div class="space-y-1.5">
                        <label for="edit-prod-material-manual" class="block text-xs font-semibold text-stone-300">Atau Isi Manual Jenis Bahan Lain</label>
                        <input type="text" id="edit-prod-material-manual" oninput="onInputEditProdMaterialManual()" placeholder="Kosongkan jika pilih dari daftar..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-2.5 text-stone-100 focus:outline-none focus:border-goldAccent">
                    </div>
                </div>
                <div class="space-y-1.5">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <label for="edit-prod-desc" class="block text-xs font-semibold text-goldLight">Keterangan Produk *</label>
                        <div class="flex items-center gap-2">
                            <span id="edit-prod-desc-count" class="text-[11px] text-stone-400">0 paragraf</span>
                            <button type="button" onclick="sisipkanParagraf('edit-prod-desc', 'edit-prod-desc-count')" class="px-2 py-1 rounded-lg bg-stone-800 hover:bg-stone-700 text-stone-200 border border-stone-700 text-[10px]">+ Paragraf</button>
                            <button type="button" onclick="rapikanParagraf('edit-prod-desc', 'edit-prod-desc-count')" class="px-2 py-1 rounded-lg bg-stone-800 hover:bg-stone-700 text-goldLight border border-stone-700 text-[10px]">Rapikan</button>
                        </div>
                    </div>
                    <textarea id="edit-prod-desc" rows="5" required oninput="updateParagraphCount('edit-prod-desc', 'edit-prod-desc-count')" placeholder="Tulis keterangan lengkap produk..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-2.5 text-stone-100 focus:outline-none focus:border-goldAccent resize-y leading-relaxed"></textarea>
                </div>
                <div class="flex gap-3 pt-2 border-t border-stone-800">
                    <button type="button" onclick="tutupModalEditProduk()" class="w-1/2 bg-stone-800 hover:bg-stone-700 text-stone-300 font-semibold py-3 rounded-xl text-xs transition">Batal</button>
                    <button type="submit" class="w-1/2 bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold py-3 rounded-xl text-xs shadow-lg hover:brightness-110 transition">Simpan Perubahan</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Admin Login Modal -->
    <div id="admin-login-modal" class="hidden fixed inset-0 z-[9999] bg-stone-950/85 backdrop-blur-md items-center justify-center p-4" onclick="if(event.target.id==='admin-login-modal') tutupModalLoginAdmin()">
        <div class="bg-stoneCard border border-stone-700 rounded-3xl p-6 sm:p-8 max-w-md w-full shadow-2xl" onclick="event.stopPropagation()">
            <div class="text-center mb-6">
                <div class="w-14 h-14 mx-auto rounded-2xl bg-goldAccent/15 text-goldAccent flex items-center justify-center text-2xl mb-3"><i class="fa-solid fa-lock"></i></div>
                <h3 class="font-serif font-bold text-xl text-stone-100">Autentikasi Admin Saka Watu Gunung</h3>
                <p class="text-xs text-stone-400 mt-1">Masukkan password admin untuk membuka panel kontrol dan seluruh fitur editor.</p>
            </div>
            <form onsubmit="prosesLoginAdmin(event)" class="space-y-4">
                <input type="password" id="admin-password-input" required placeholder="Password admin" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-3 text-stone-100 focus:outline-none focus:border-goldAccent text-sm tracking-widest text-center">
                <p id="admin-login-error" class="hidden text-xs text-red-400 text-center font-medium"></p>
                <div class="flex gap-3 pt-2">
                    <button type="button" onclick="tutupModalLoginAdmin()" class="w-1/2 bg-stone-800 hover:bg-stone-700 text-stone-300 font-semibold py-3 rounded-xl text-xs transition">Batal</button>
                    <button type="submit" class="w-1/2 bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold py-3 rounded-xl text-xs shadow-lg transition">Masuk</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Bulk Delete Confirmation Modal -->
    <div id="bulk-delete-modal" class="hidden fixed inset-0 z-[9999] bg-stone-950/85 backdrop-blur-md items-center justify-center p-4" onclick="if(event.target.id==='bulk-delete-modal') tutupModalHapusMassal()">
        <div class="bg-stoneCard border border-red-800/70 rounded-3xl p-6 sm:p-7 max-w-md w-full shadow-2xl space-y-4" onclick="event.stopPropagation()">
            <div class="flex items-start gap-3">
                <div class="w-11 h-11 rounded-2xl bg-red-950/90 border border-red-700/60 text-red-400 flex items-center justify-center text-lg flex-shrink-0">
                    <i class="fa-solid fa-triangle-exclamation"></i>
                </div>
                <div>
                    <span class="text-[10px] font-bold uppercase tracking-wider text-red-400 block">Konfirmasi Hapus Massal (Admin)</span>
                    <h3 id="bulk-delete-title" class="font-serif font-bold text-lg text-stone-100">Hapus Semua Isi</h3>
                </div>
            </div>
            <p id="bulk-delete-desc" class="text-xs sm:text-sm text-stone-300 leading-relaxed"></p>
            <div id="bulk-delete-meta" class="bg-stoneDark/90 border border-stone-800 rounded-2xl px-4 py-3 text-xs text-stone-300 flex items-center justify-between">
                <span>Jumlah produk terdampak:</span>
                <span id="bulk-delete-count" class="font-bold text-goldLight">0 item</span>
            </div>
            <div class="flex gap-3 pt-1">
                <button type="button" onclick="tutupModalHapusMassal()" class="w-1/2 bg-stone-800 hover:bg-stone-700 text-stone-200 font-semibold py-3 rounded-xl text-xs transition">Batal</button>
                <button type="button" id="bulk-delete-confirm-btn" onclick="eksekusiHapusMassal()" class="w-1/2 bg-red-700 hover:bg-red-600 text-white font-bold py-3 rounded-xl text-xs shadow-lg transition">Ya, Hapus Semua</button>
            </div>
        </div>
    </div>

    <main id="main-content" class="flex-1 pt-24 md:pt-44 lg:pt-40">
        <!-- Admin Control Bar -->
        <div id="admin-shortcut-bar" class="hidden relative z-30 bg-stoneCard/95 border-b border-stone-800 py-3 px-4 shadow-lg">
            <div class="max-w-7xl mx-auto space-y-3">
                <div class="flex flex-wrap items-center justify-between gap-3 text-xs">
                    <div class="flex flex-wrap items-center gap-2.5 text-goldLight font-medium">
                        <span class="font-bold uppercase tracking-wider text-[10px]"><i class="fa-solid fa-shield-halved text-goldAccent mr-1"></i>Panel Admin:</span>
                        <div id="autosave-status-badge" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-stoneDark/90 border border-emerald-700/50 text-emerald-300 text-[11px]">
                            <i class="fa-solid fa-cloud-check text-emerald-400"></i>
                            <span id="autosave-status-text">Tersimpan Otomatis</span>
                        </div>
                        <button type="button" onclick="paksaSimpanSekarang()" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-emerald-950/80 hover:bg-emerald-900 text-emerald-200 border border-emerald-700/60 text-[10px] font-bold transition"><i class="fa-solid fa-floppy-disk"></i><span>Simpan Sekarang</span></button>
                        <button type="button" onclick="optimasiSemuaFotoTersimpan()" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-amber-950/80 hover:bg-amber-900 text-amber-200 border border-amber-600/60 text-[10px] font-bold transition"><i class="fa-solid fa-compress"></i><span>Kompres Semua Foto</span></button>
                        <button type="button" onclick="bersihkanDuplikatLocalStorage()" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-stoneDark/90 hover:bg-stone-800 text-amber-300 border border-amber-700/50 text-[10px] font-semibold transition"><i class="fa-solid fa-broom"></i><span>Bersihkan Cache</span></button>
                        <button type="button" onclick="pulihkanDariBrowserStorage()" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-amber-950/80 hover:bg-amber-900 text-amber-200 border border-amber-600/60 text-[10px] font-bold transition"><i class="fa-solid fa-database"></i><span>Pulihkan Storage</span></button>
                        <button type="button" onclick="eksporBackupJSON()" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-stoneDark/90 hover:bg-stone-800 text-goldLight border border-goldAccent/40 text-[10px] font-semibold transition"><i class="fa-solid fa-file-export"></i><span>Backup JSON</span></button>
                        <label class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-stoneDark/90 hover:bg-stone-800 text-stone-200 border border-stone-700 text-[10px] font-semibold cursor-pointer transition"><i class="fa-solid fa-file-import text-goldAccent"></i><span>Restore JSON</span><input type="file" accept="application/json,.json" onchange="imporBackupJSON(event)" class="hidden"></label>
                        <button type="button" data-admin-action="reset-all" class="inline-flex items-center gap-1 px-2 py-1 rounded-lg bg-stoneDark/80 hover:bg-red-950/80 text-stone-400 hover:text-red-300 border border-stone-800 text-[10px] font-semibold transition"><i class="fa-solid fa-rotate-left"></i><span>Reset Data</span></button>
                    </div>
                    <div id="admin-logged-in-view" class="hidden flex-wrap items-center gap-2">
                        <input type="file" id="admin-logo-upload" accept="image/*" class="hidden" onchange="gantiLogoBrand(event)">
                        <input type="file" id="admin-hero-cover-upload" accept="image/*" class="hidden" onchange="gantiFotoSampulHero(event)">
                        <button type="button" data-admin-action="toggle-all" class="bg-goldAccent/20 hover:bg-goldAccent/30 text-goldLight border border-goldAccent/50 px-3 py-1.5 rounded-lg font-bold"><i class="fa-solid fa-sliders mr-1"></i>Panel Lengkap</button>
                        <button type="button" data-admin-action="logout" class="bg-red-950/80 hover:bg-red-900 text-red-200 border border-red-800 px-3 py-1.5 rounded-lg font-bold"><i class="fa-solid fa-arrow-right-from-bracket mr-1"></i>Logout</button>
                    </div>
                </div>

                <!-- Panel Media Cepat -->
                <div id="admin-media-quick-panel" class="hidden bg-stoneDark/90 border border-stone-800 rounded-2xl p-3.5 flex flex-wrap items-center justify-between gap-2 text-xs">
                    <span class="font-bold text-goldLight"><i class="fa-solid fa-photo-film text-goldAccent mr-1.5"></i>Media Utama:</span>
                    <div class="flex flex-wrap items-center gap-2">
                        <button type="button" onclick="document.getElementById('admin-logo-upload')?.click()" class="px-3 py-1.5 rounded-lg bg-stoneCard hover:bg-stone-800 text-stone-200 border border-stone-700 font-semibold">Ganti Logo Brand</button>
                        <button type="button" onclick="resetLogoBrand()" class="px-3 py-1.5 rounded-lg bg-stoneCard hover:bg-stone-800 text-stone-400 border border-stone-700 font-semibold">Reset Logo</button>
                        <button type="button" onclick="document.getElementById('admin-hero-cover-upload')?.click()" class="px-3 py-1.5 rounded-lg bg-stoneCard hover:bg-stone-800 text-stone-200 border border-stone-700 font-semibold">Ganti Sampul Hero</button>
                        <button type="button" onclick="resetFotoSampulHero()" class="px-3 py-1.5 rounded-lg bg-stoneCard hover:bg-stone-800 text-stone-400 border border-stone-700 font-semibold">Reset Sampul</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Hero -->
        <section id="beranda-hero" class="relative min-h-screen flex flex-col justify-center bg-stone-texture pt-12 pb-16 overflow-hidden">
            <div class="absolute inset-0 bg-gradient-to-t from-stoneDark via-stoneDark/70 to-transparent z-10 pointer-events-none"></div>
            <div class="relative z-20 max-w-5xl mx-auto px-4 text-center py-8">
                <div class="swg-media-shield mb-10 relative group max-w-4xl mx-auto rounded-3xl overflow-hidden border border-goldAccent/40 shadow-2xl bg-stoneCard">
                    <div class="relative aspect-[21/9] sm:aspect-[2.5/1] overflow-hidden bg-stone-900">
                        <img id="hero-cover-img" src="https://placehold.co/1200x500/1c1917/d97706?text=SAKA+WATU+GUNUNG+-+Trowulan" alt="Cover Banner Saka Watu Gunung" class="w-full h-full object-cover group-hover:scale-105 transition duration-700">
                    </div>
                </div>
                <div class="inline-flex items-center space-x-2 bg-stone-800/80 border border-goldAccent/30 px-4 py-1.5 rounded-full text-goldLight text-xs sm:text-sm font-semibold mb-6">
                    <i class="fa-solid fa-location-dot text-goldAccent"></i>
                    <span data-i18n="hero_badge">Pusat Seni Pahat Batu Dsn. Jatisumber Kec. Trowulan - Mojokerto - Jawa Timur</span>
                </div>
                <h1 class="font-serif text-3xl sm:text-5xl lg:text-6xl font-bold text-stone-100 mb-4 leading-tight">
                    <span class="block">SAKA WATU GUNUNG</span>
                    <span data-i18n="hero_subtitle" class="block text-transparent bg-clip-text bg-gradient-to-r from-goldAccent via-amber-400 to-terracotta">Studio Seni Pahat Batu</span>
                </h1>
                <p data-i18n="hero_slogan" class="font-serif italic text-goldLight text-lg sm:text-2xl tracking-widest uppercase mb-6 font-semibold">"DARI RASA, LAHIR KARYA DAN CERITA"</p>
                <p class="max-w-3xl mx-auto text-sm sm:text-base text-stone-300 mb-10 leading-relaxed font-light">
                    Berakar dari warisan maestro pahat Trowulan, Mojokerto, SAKA WATU GUNUNG menghadirkan mahakarya seni pahat batu alam berkelas untuk menyempurnakan estetika arsitektur modern Anda.
                </p>
                <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                    <a href="#kategori-produk-page" data-category-nav="Semua" class="w-full sm:w-auto bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold px-8 py-4 rounded-xl shadow-xl hover:scale-105 transition flex items-center justify-center space-x-3">
                        <span data-i18n="hero_cta_gallery">Jelajahi Koleksi</span>
                        <i class="fa-solid fa-arrow-right"></i>
                    </a>
                    <a href="#kalkulator" class="w-full sm:w-auto bg-stone-800/90 hover:bg-stone-700 text-stone-200 border border-stone-700 font-semibold px-8 py-4 rounded-xl transition flex items-center justify-center space-x-3">
                        <i class="fa-solid fa-calculator text-goldAccent"></i>
                        <span data-i18n="hero_cta_custom">Kalkulator &amp; Pesan Custom</span>
                    </a>
                </div>
            </div>

            <!-- Warisan Trowulan -->
            <div id="warisan" class="relative z-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-16 pt-16 border-t border-stone-800/80">
                <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
                    <div>
                        <span class="text-[10px] font-bold uppercase tracking-widest text-goldAccent block">Warisan Budaya &amp; Arsip</span>
                        <h3 class="font-serif font-bold text-xl sm:text-2xl text-stone-100">Tentang Trowulan &amp; Informasi Trowulan</h3>
                    </div>
                    <span id="post-count-text" class="text-xs text-stone-400">2 Postingan Aktif</span>
                </div>

                <!-- Panel Admin Trowulan -->
                <div id="admin-trowulan-panel" class="hidden bg-stoneCard/95 border border-goldAccent/40 rounded-3xl p-5 sm:p-6 shadow-2xl mb-6 space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-800 pb-3">
                        <span class="text-xs font-bold uppercase tracking-wider text-goldLight">
                            <i class="fa-solid fa-newspaper text-goldAccent mr-1.5"></i>Panel Kelola Tentang Trowulan &amp; Informasi Trowulan
                        </span>
                        <span id="admin-trowulan-mode-badge" class="text-[11px] font-semibold text-goldAccent">Mode: Tambah Postingan Baru</span>
                    </div>
                    <form id="admin-trowulan-form" onsubmit="simpanPostinganTrowulan(event)" class="space-y-3 text-xs">
                        <input type="hidden" id="trowulan-edit-id">
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
                            <input type="text" id="trowulan-category-input" required placeholder="Kategori (cth: Situs Arkeologi)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="trowulan-title-input" required placeholder="Judul tulisan / informasi Trowulan" class="sm:col-span-2 bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="trowulan-author-input" required placeholder="Penulis / kurator" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <label class="bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-3 py-2.5 text-stone-200 cursor-pointer flex items-center justify-center gap-1.5 font-semibold">
                                <i class="fa-solid fa-image text-goldAccent"></i><span>Unggah Foto</span>
                                <input type="file" id="trowulan-photo-file" accept="image/*" onchange="handleTrowulanPhotoUpload(event)" class="hidden">
                            </label>
                        </div>
                        <input type="text" id="trowulan-photo-input" placeholder="URL Foto (opsional)" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                        <div class="space-y-1.5">
                            <div class="flex flex-wrap items-center justify-between gap-2">
                                <label for="trowulan-content-input" class="text-[11px] font-semibold text-goldLight">Isi Tulisan (Dukungan Paragraf Penuh)</label>
                                <div class="flex items-center gap-2">
                                    <span id="trowulan-paragraph-count" class="text-[11px] text-stone-400">0 paragraf</span>
                                    <button type="button" onclick="sisipkanParagraf('trowulan-content-input', 'trowulan-paragraph-count')" class="px-2 py-1 rounded-lg bg-stone-800 hover:bg-stone-700 text-stone-200 border border-stone-700 text-[10px]">+ Paragraf</button>
                                    <button type="button" onclick="rapikanParagraf('trowulan-content-input', 'trowulan-paragraph-count')" class="px-2 py-1 rounded-lg bg-stone-800 hover:bg-stone-700 text-goldLight border border-stone-700 text-[10px]">Rapikan</button>
                                </div>
                            </div>
                            <textarea id="trowulan-content-input" rows="5" required oninput="updateParagraphCount('trowulan-content-input', 'trowulan-paragraph-count')" placeholder="Tulis informasi Trowulan..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent min-h-[120px] leading-relaxed resize-y"></textarea>
                        </div>
                        <div class="flex flex-wrap items-center justify-between gap-3">
                            <div class="flex items-center gap-3 text-[11px] text-stone-400">
                                <span id="trowulan-media-preview-hint">Belum ada foto baru dipilih.</span>
                                <button type="button" id="trowulan-remove-photo-btn" onclick="hapusFotoFormTrowulan()" class="hidden text-red-300 hover:text-red-200 font-semibold"><i class="fa-solid fa-trash mr-1"></i>Hapus Foto</button>
                            </div>
                            <div class="flex gap-2">
                                <button type="button" onclick="resetFormTrowulan()" class="bg-stone-800 hover:bg-stone-700 text-stone-300 border border-stone-700 rounded-xl px-4 py-2 font-semibold">Reset</button>
                                <button type="submit" class="bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold rounded-xl px-5 py-2 hover:brightness-110 transition">Simpan Postingan</button>
                            </div>
                        </div>
                    </form>
                </div>

                <div id="feed-container" class="grid grid-cols-1 md:grid-cols-2 gap-6"></div>
            </div>
        </section>

        <!-- Tim & Proses -->
        <section id="tentang" class="py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-20">
            <!-- Tim Master Pahat -->
            <div id="tim-master-pahat" class="space-y-6">
                <div class="text-center max-w-3xl mx-auto">
                    <span class="text-goldAccent text-xs uppercase tracking-widest font-semibold block mb-2">Tim &amp; Proses</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-100">Tim Master Pahat &amp; Perajin Spesialis</h2>
                </div>

                <div id="admin-team-panel" class="hidden bg-stoneCard/95 border border-goldAccent/40 rounded-3xl p-5 sm:p-6 shadow-2xl space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-800 pb-3">
                        <span class="text-xs font-bold uppercase tracking-wider text-goldLight">
                            <i class="fa-solid fa-film text-goldAccent mr-1.5"></i>Panel Media &amp; Kelola Menu Tim Master Pahat
                        </span>
                        <span id="admin-team-mode-badge" class="text-[11px] font-semibold text-goldAccent">Mode: Tambah Menu Baru</span>
                    </div>
                    <form id="admin-team-form" onsubmit="simpanMenuTimProses(event, 'team')" class="space-y-3 text-xs">
                        <input type="hidden" id="team-edit-id">
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
                            <input type="text" id="team-name-input" required placeholder="Nama menu / master pahat" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="team-role-input" required placeholder="Peran / keahlian" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="team-photo-input" placeholder="URL Foto (opsional)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <label class="bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-3 py-2.5 text-stone-200 cursor-pointer flex items-center justify-center gap-1.5 font-semibold">
                                <i class="fa-solid fa-image text-goldAccent"></i><span>Foto</span>
                                <input type="file" id="team-photo-file" accept="image/*" onchange="handleMediaFileUpload(event, 'team', 'photo')" class="hidden">
                            </label>
                            <label class="bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-3 py-2.5 text-stone-200 cursor-pointer flex items-center justify-center gap-1.5 font-semibold">
                                <i class="fa-solid fa-video text-goldAccent"></i><span>Video</span>
                                <input type="file" id="team-video-file" accept="video/mp4,video/webm,video/ogg" onchange="handleMediaFileUpload(event, 'team', 'video')" class="hidden">
                            </label>
                        </div>
                        <input type="text" id="team-video-input" placeholder="URL Video (MP4 / YouTube / Vimeo, opsional)" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                        <div class="space-y-1.5">
                            <div class="flex items-center justify-between">
                                <label for="team-bio-input" class="text-[11px] font-semibold text-goldLight">Profil / Bio</label>
                                <span id="team-bio-count" class="text-[11px] text-stone-400">0 paragraf</span>
                            </div>
                            <textarea id="team-bio-input" rows="3" required oninput="updateParagraphCount('team-bio-input', 'team-bio-count')" placeholder="Ringkasan profil / deskripsi menu..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent resize-y"></textarea>
                        </div>
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <div id="team-media-preview-hint" class="text-[11px] text-stone-400">Belum ada media baru dipilih.</div>
                            <div class="flex gap-2">
                                <button type="button" onclick="resetFormTimProses('team')" class="bg-stone-800 hover:bg-stone-700 text-stone-300 border border-stone-700 rounded-xl px-4 py-2">Reset</button>
                                <button type="submit" class="bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold rounded-xl px-5 py-2 hover:brightness-110 transition">Simpan</button>
                            </div>
                        </div>
                    </form>
                </div>

                <div id="team-master-grid" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
            </div>

            <!-- Proses Pahat -->
            <div id="proses" class="pt-12 border-t border-stone-800 space-y-6">
                <div class="text-center max-w-3xl mx-auto">
                    <span class="text-goldAccent text-xs uppercase tracking-widest font-semibold block mb-2">Tahapan Produksi</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-100">Proses Pahat Batu</h2>
                </div>

                <div id="admin-process-panel" class="hidden bg-stoneCard/95 border border-goldAccent/40 rounded-3xl p-5 sm:p-6 shadow-2xl space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-800 pb-3">
                        <span class="text-xs font-bold uppercase tracking-wider text-goldLight">
                            <i class="fa-solid fa-film text-goldAccent mr-1.5"></i>Panel Media &amp; Kelola Menu Proses Pahat
                        </span>
                        <span id="admin-process-mode-badge" class="text-[11px] font-semibold text-goldAccent">Mode: Tambah Menu Baru</span>
                    </div>
                    <form id="admin-process-form" onsubmit="simpanMenuTimProses(event, 'process')" class="space-y-3 text-xs">
                        <input type="hidden" id="process-edit-id">
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
                            <input type="text" id="process-step-input" required placeholder="Kode / Tahap (cth: TAHAP 01)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="process-title-input" required placeholder="Judul menu proses pahat" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="process-photo-input" placeholder="URL Foto (opsional)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <label class="bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-3 py-2.5 text-stone-200 cursor-pointer flex items-center justify-center gap-1.5 font-semibold">
                                <i class="fa-solid fa-image text-goldAccent"></i><span>Foto</span>
                                <input type="file" id="process-photo-file" accept="image/*" onchange="handleMediaFileUpload(event, 'process', 'photo')" class="hidden">
                            </label>
                            <label class="bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-3 py-2.5 text-stone-200 cursor-pointer flex items-center justify-center gap-1.5 font-semibold">
                                <i class="fa-solid fa-video text-goldAccent"></i><span>Video</span>
                                <input type="file" id="process-video-file" accept="video/mp4,video/webm,video/ogg" onchange="handleMediaFileUpload(event, 'process', 'video')" class="hidden">
                            </label>
                        </div>
                        <input type="text" id="process-video-input" placeholder="URL Video (MP4 / YouTube / Vimeo, opsional)" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                        <div class="space-y-1.5">
                            <div class="flex items-center justify-between">
                                <label for="process-desc-input" class="text-[11px] font-semibold text-goldLight">Deskripsi Tahapan</label>
                                <span id="process-desc-count" class="text-[11px] text-stone-400">0 paragraf</span>
                            </div>
                            <textarea id="process-desc-input" rows="3" required oninput="updateParagraphCount('process-desc-input', 'process-desc-count')" placeholder="Deskripsi tahapan proses pahat..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent resize-y"></textarea>
                        </div>
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <div id="process-media-preview-hint" class="text-[11px] text-stone-400">Belum ada media baru dipilih.</div>
                            <div class="flex gap-2">
                                <button type="button" onclick="resetFormTimProses('process')" class="bg-stone-800 hover:bg-stone-700 text-stone-300 border border-stone-700 rounded-xl px-4 py-2">Reset</button>
                                <button type="submit" class="bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold rounded-xl px-5 py-2 hover:brightness-110 transition">Simpan</button>
                            </div>
                        </div>
                    </form>
                </div>

                <div id="process-tabs-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 mb-6"></div>
                <div id="process-slides-container" class="bg-stoneCard border border-stone-800 rounded-3xl p-6 sm:p-8 shadow-2xl"></div>
            </div>

            <!-- Tekstur Batu -->
            <div id="material" class="pt-12 border-t border-stone-800 space-y-8">
                <div class="text-center max-w-3xl mx-auto">
                    <span class="text-goldAccent text-xs uppercase tracking-widest font-semibold block mb-2">Karakter Material</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-100">Tekstur Batu Alam</h2>
                </div>

                <div id="admin-material-panel" class="hidden bg-stoneCard/95 border border-goldAccent/40 rounded-3xl p-5 sm:p-6 shadow-2xl space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-800 pb-3">
                        <span class="text-xs font-bold uppercase tracking-wider text-goldLight">
                            <i class="fa-solid fa-film text-goldAccent mr-1.5"></i>Panel Media &amp; Kelola Menu Tekstur Batu
                        </span>
                        <span id="admin-material-mode-badge" class="text-[11px] font-semibold text-goldAccent">Mode: Tambah Menu Baru</span>
                    </div>
                    <form id="admin-material-form" onsubmit="simpanMenuTimProses(event, 'material')" class="space-y-3 text-xs">
                        <input type="hidden" id="material-edit-id">
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
                            <input type="text" id="material-name-input" required placeholder="Nama batu / menu tekstur" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="material-origin-input" required placeholder="Asal / kategori tekstur" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="material-photo-input" placeholder="URL Foto (opsional)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <label class="bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-3 py-2.5 text-stone-200 cursor-pointer flex items-center justify-center gap-1.5 font-semibold">
                                <i class="fa-solid fa-image text-goldAccent"></i><span>Foto</span>
                                <input type="file" id="material-photo-file" accept="image/*" onchange="handleMediaFileUpload(event, 'material', 'photo')" class="hidden">
                            </label>
                            <label class="bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-3 py-2.5 text-stone-200 cursor-pointer flex items-center justify-center gap-1.5 font-semibold">
                                <i class="fa-solid fa-video text-goldAccent"></i><span>Video</span>
                                <input type="file" id="material-video-file" accept="video/mp4,video/webm,video/ogg" onchange="handleMediaFileUpload(event, 'material', 'video')" class="hidden">
                            </label>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-4 gap-3">
                            <input type="text" id="material-hardness-input" placeholder="Kekerasan (cth: Mohs 6-7)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="material-usage-input" placeholder="Penggunaan utama" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="number" id="material-multiplier-input" step="0.05" min="0.5" max="3" value="1.2" placeholder="Pengali harga" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="material-video-input" placeholder="URL Video (MP4 / YouTube)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                        </div>
                        <div class="space-y-1.5">
                            <div class="flex items-center justify-between">
                                <label for="material-desc-input" class="text-[11px] font-semibold text-goldLight">Deskripsi Tekstur &amp; Karakter Batu</label>
                                <span id="material-desc-count" class="text-[11px] text-stone-400">0 paragraf</span>
                            </div>
                            <textarea id="material-desc-input" rows="3" required oninput="updateParagraphCount('material-desc-input', 'material-desc-count')" placeholder="Deskripsi tekstur & karakter batu..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent resize-y"></textarea>
                        </div>
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <div id="material-media-preview-hint" class="text-[11px] text-stone-400">Belum ada media baru dipilih.</div>
                            <div class="flex gap-2">
                                <button type="button" onclick="resetFormTimProses('material')" class="bg-stone-800 hover:bg-stone-700 text-stone-300 border border-stone-700 rounded-xl px-4 py-2">Reset</button>
                                <button type="submit" class="bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold rounded-xl px-5 py-2 hover:brightness-110 transition">Simpan</button>
                            </div>
                        </div>
                    </form>
                </div>

                <div id="material-inspector" class="bg-stoneCard border border-stone-800 rounded-3xl p-6 sm:p-8 shadow-2xl grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div id="inspector-media-box" class="swg-media-shield lg:col-span-5 aspect-[4/3] rounded-2xl overflow-hidden bg-stoneDark border border-stone-800">
                        <img id="inspector-img" src="https://placehold.co/800x600/1c1917/d97706?text=Batu+Andesit+Hitam" alt="Inspektor Batu" class="w-full h-full object-cover">
                    </div>
                    <div class="lg:col-span-7 space-y-3">
                        <span id="inspector-origin-badge" class="text-[11px] uppercase tracking-wider font-bold text-goldAccent bg-goldAccent/10 border border-goldAccent/30 px-3 py-1 rounded-full">Vulkanik Jawa Timur</span>
                        <h3 id="inspector-title" class="font-serif text-2xl sm:text-3xl font-bold text-stone-100">Batu Andesit Hitam</h3>
                        <div id="inspector-desc" class="text-sm text-stone-300 leading-relaxed space-y-2">-</div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                            <div class="bg-stoneDark/80 border border-stone-800 rounded-xl p-3"><span class="text-stone-400 block">Kekerasan:</span><span id="inspector-hardness-text" class="text-stone-100 font-semibold">-</span></div>
                            <div class="bg-stoneDark/80 border border-stone-800 rounded-xl p-3"><span class="text-stone-400 block">Penggunaan:</span><span id="inspector-usage-text" class="text-goldLight font-semibold">-</span></div>
                        </div>
                    </div>
                </div>
                <div id="material-cards-grid" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
            </div>
        </section>

        <!-- Koleksi Produk & Halaman Kategori -->
        <section id="galeri" class="py-24 bg-stone-950/50 border-t border-stone-800">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-14">
                <div id="kategori-produk-page" class="bg-stoneCard/95 border border-goldAccent/45 rounded-3xl p-6 sm:p-8 shadow-2xl space-y-6">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-4 border-b border-stone-800">
                        <div>
                            <span class="text-goldAccent text-xs uppercase tracking-widest font-semibold block mb-1">Halaman Kategori Produk</span>
                            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-stone-100">HASIL PRODUKSI SAKA WATU GUNUNG</h2>
                            <p class="text-xs sm:text-sm text-stone-400 mt-1">Klik kategori untuk menyaring katalog. Admin dapat menambah, menyembunyikan, atau memulihkan halaman kategori.</p>
                        </div>
                        <button type="button" onclick="tutupHalamanKategoriProduk()" class="self-start sm:self-auto px-4 py-2 rounded-xl bg-stoneDark hover:bg-stone-800 text-stone-300 border border-stone-700 text-xs font-semibold transition">Tutup</button>
                    </div>

                    <div id="category-page-cards-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>

                    <div id="admin-add-category-panel" class="hidden bg-stoneDark/95 border border-goldAccent/40 rounded-2xl p-4 sm:p-5 space-y-3">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-goldLight"><i class="fa-solid fa-folder-plus text-goldAccent mr-1.5"></i>Tambah Halaman Kategori Produk Baru</span>
                            <span class="text-[11px] text-stone-400">Sinkron ke navigasi, filter, kalkulator &amp; batch upload</span>
                        </div>
                        <form id="admin-add-category-form" onsubmit="tambahHalamanKategoriProduk(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-2.5 text-xs">
                            <input type="text" id="new-cat-key" required placeholder="Nama / Key (cth: Lampion Batu)" class="bg-stoneCard border border-stone-700 rounded-xl px-3 py-2 text-stone-100 focus:border-goldAccent outline-none">
                            <input type="text" id="new-cat-label" placeholder="Label Tampilan (opsional)" class="bg-stoneCard border border-stone-700 rounded-xl px-3 py-2 text-stone-100 focus:border-goldAccent outline-none">
                            <input type="text" id="new-cat-icon" placeholder="Ikon FA (default: fa-layer-group)" class="bg-stoneCard border border-stone-700 rounded-xl px-3 py-2 text-stone-100 focus:border-goldAccent outline-none">
                            <input type="text" id="new-cat-desc" placeholder="Deskripsi singkat kategori..." class="bg-stoneCard border border-stone-700 rounded-xl px-3 py-2 text-stone-100 focus:border-goldAccent outline-none">
                            <input type="number" id="new-cat-rate" min="1000000" step="500000" value="17000000" placeholder="Tarif / m³ (Rp)" class="bg-stoneCard border border-stone-700 rounded-xl px-3 py-2 text-stone-100 focus:border-goldAccent outline-none">
                            <button type="submit" class="bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold px-4 py-2 rounded-xl hover:brightness-110 transition flex items-center justify-center gap-1.5">
                                <i class="fa-solid fa-plus"></i><span>Simpan Kategori</span>
                            </button>
                        </form>
                    </div>

                    <div id="admin-add-subcategory-panel" class="hidden bg-stoneDark/95 border border-goldAccent/35 rounded-2xl p-4 sm:p-5 space-y-3">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-goldLight"><i class="fa-solid fa-sitemap text-goldAccent mr-1.5"></i>Tambah Sub-Kategori Katalog</span>
                            <span class="text-[11px] text-stone-400">Berlaku untuk kategori mana pun (Patung, Relief, Pancoran, Terrazzo, dll.)</span>
                        </div>
                        <form id="admin-add-subcategory-form" onsubmit="tambahSubKategoriKatalog(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-2.5 text-xs">
                            <select id="new-subcat-parent" required class="sm:col-span-4 bg-stoneCard border border-stone-700 rounded-xl px-3 py-2 text-stone-100 focus:border-goldAccent outline-none"></select>
                            <input type="text" id="new-subcat-name" required placeholder="Nama sub-kategori (cth: Lampion Gantung, Cobek Set)..." class="sm:col-span-5 bg-stoneCard border border-stone-700 rounded-xl px-3 py-2 text-stone-100 focus:border-goldAccent outline-none">
                            <button type="submit" class="sm:col-span-3 bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold px-4 py-2 rounded-xl hover:brightness-110 transition flex items-center justify-center gap-1.5">
                                <i class="fa-solid fa-plus"></i><span>Tambah Sub-Kategori</span>
                            </button>
                        </form>
                        <div id="admin-subcategory-chips" class="flex flex-wrap gap-2 pt-1"></div>
                    </div>
                    <!-- Batch Upload Terpadu Kategori & Sub-Kategori -->
                    <div id="category-batch-upload-box" class="hidden bg-stoneDark/95 border border-goldAccent/35 rounded-2xl p-4 sm:p-5 space-y-4 shadow-inner">
                        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3 pb-3 border-b border-stone-800/90">
                            <div class="flex items-center gap-2.5">
                                <span class="w-8 h-8 rounded-xl bg-goldAccent/15 text-goldAccent flex items-center justify-center text-sm flex-shrink-0">
                                    <i class="fa-solid fa-cloud-arrow-up"></i>
                                </span>
                                <div>
                                    <span class="text-xs font-bold text-goldLight block">Upload Banyak Foto (Kategori &amp; Sub-Kategori)</span>
                                    <span id="category-batch-status-text" class="text-[11px] text-stone-400">Pilih target kategori &amp; sub-kategori lalu drop/pilih banyak foto sekaligus</span>
                                </div>
                            </div>
                            <div class="flex flex-wrap items-center gap-2 text-xs">
                                <select id="unified-batch-category-select" onchange="onUnifiedBatchCategoryChange()" class="bg-stoneCard border border-stone-700 rounded-xl px-3 py-1.5 text-stone-100 focus:border-goldAccent outline-none"></select>
                                <select id="unified-batch-subcategory-select" class="bg-stoneCard border border-stone-700 rounded-xl px-3 py-1.5 text-stone-100 focus:border-goldAccent outline-none"></select>
                                <span id="category-batch-progress" class="hidden px-2.5 py-1 rounded-full bg-emerald-950/80 border border-emerald-700/60 text-emerald-300 font-semibold text-[11px]">0/0 diproses</span>
                            </div>
                        </div>
                        <div id="category-batch-upload-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-3 text-xs"></div>
                    </div>

                    <div id="admin-category-bulk-actions" class="hidden bg-stoneDark/90 border border-red-900/50 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3 text-xs">
                        <div class="space-y-0.5">
                            <span class="font-bold text-red-300 flex items-center gap-1.5"><i class="fa-solid fa-trash-can"></i>Kelola Isi Katalog per Kategori</span>
                            <p id="admin-category-bulk-hint" class="text-[11px] text-stone-400">Hapus seluruh produk pada kategori aktif tanpa menghapus halaman kategorinya.</p>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <button type="button" id="btn-undo-gallery-batch" onclick="pulihkanSnapshotTerhapus()" class="hidden px-3.5 py-2 rounded-xl bg-stoneCard hover:bg-stone-800 text-goldLight border border-goldAccent/40 font-bold transition">
                                <i class="fa-solid fa-clock-rotate-left mr-1.5"></i><span id="btn-undo-gallery-label">Undo Hapus</span>
                            </button>
                            <button type="button" id="btn-delete-active-category-items" onclick="mintaKonfirmasiHapusSemuaKategori()" class="px-3.5 py-2 rounded-xl bg-red-950/90 hover:bg-red-800 text-red-200 border border-red-700/60 font-bold transition">
                                <i class="fa-solid fa-trash mr-1.5"></i><span id="btn-delete-active-category-label">Hapus Semua Isi Kategori</span>
                            </button>
                        </div>
                    </div>

                    <div id="admin-hidden-categories-panel" class="hidden bg-stoneDark/90 border border-amber-500/40 rounded-2xl p-4 space-y-3">
                        <div class="flex items-center justify-between gap-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-goldLight"><i class="fa-solid fa-eye-slash text-goldAccent mr-1.5"></i>Halaman Katalog Kategori Tersembunyi (Pulihkan)</span>
                            <span id="hidden-categories-count" class="text-[11px] text-stone-400">0</span>
                        </div>
                        <div id="hidden-categories-list" class="flex flex-wrap gap-2"></div>
                    </div>
                </div>

                <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4">
                    <div>
                        <span class="text-goldAccent text-xs uppercase tracking-widest font-semibold block mb-1">Katalog Karya Pahat Batu</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-100">Koleksi Produk</h2>
                    </div>
                    <div class="flex flex-wrap items-center gap-2">
                        <div id="gallery-filter-bar" class="flex flex-wrap gap-2"></div>
                        <button type="button" id="toolbar-delete-category-items-btn" onclick="mintaKonfirmasiHapusSemuaKategori()" class="hidden px-3.5 py-2 rounded-xl bg-red-950/90 hover:bg-red-800 text-red-200 border border-red-700/60 text-xs font-bold transition">
                            <i class="fa-solid fa-trash-can mr-1.5"></i><span id="toolbar-delete-category-label">Hapus Semua Isi Kategori</span>
                        </button>
                    </div>
                </div>

                <div id="statue-subcategory-bar" class="hidden bg-stoneCard/95 border border-goldAccent/35 rounded-2xl p-4 sm:p-5 shadow-xl space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-2.5 border-b border-stone-800">
                        <div class="flex items-center gap-2.5">
                            <span class="w-8 h-8 rounded-xl bg-goldAccent/15 text-goldAccent flex items-center justify-center text-sm"><i class="fa-solid fa-monument"></i></span>
                            <div>
                                <span id="subcat-bar-kicker" class="text-[10px] font-bold uppercase tracking-wider text-goldAccent block">Kategori Patung &amp; Arca</span>
                                <h3 id="subcat-bar-title" class="font-serif font-bold text-sm sm:text-base text-stone-100">Aneka Jenis Patung</h3>
                            </div>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <span id="statue-subcat-active-info" class="text-[11px] text-stone-400">Menampilkan semua jenis patung &amp; arca</span>
                            <button type="button" id="btn-delete-active-subcat-items" onclick="mintaKonfirmasiHapusSemuaSubKategori()" class="hidden px-3 py-1.5 rounded-xl bg-red-950/90 hover:bg-red-800 text-red-200 border border-red-700/60 text-[11px] font-bold transition">
                                <i class="fa-solid fa-trash-can mr-1"></i><span id="btn-delete-active-subcat-label">Hapus Semua Isi Sub-Kategori</span>
                            </button>
                        </div>
                    </div>

                    <div id="statue-subcategory-pills" class="flex flex-wrap gap-2"></div>

                    <div id="statue-subcat-admin-box" class="hidden pt-2 border-t border-stone-800/80 flex flex-col sm:flex-row items-stretch sm:items-center gap-2 text-xs">
                        <input type="text" id="new-statue-subcat-input" placeholder="Tambah sub-kategori untuk kategori aktif..." class="flex-1 bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-xs text-stone-100 focus:border-goldAccent outline-none">
                        <button type="button" onclick="tambahJenisPatungKustom()" class="px-4 py-2 rounded-xl bg-goldAccent hover:bg-amber-500 text-stone-950 font-bold text-xs transition"><i class="fa-solid fa-plus mr-1"></i>Tambah Sub-Kategori</button>
                    </div>
                </div>

                <!-- Grid Katalog Koleksi Produk (Hanya Foto Bersih + Aksi Admin) -->
                <div id="gallery-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6"></div>
            </div>
        </section>

        <!-- Portofolio Produk & Proyek Klien -->
        <section id="portofolio-produk" class="swg-pf-wrap border-t border-stone-800">
            <div class="swg-pf-container space-y-6">
                <div class="swg-pf-head">
                    <div>
                        <p class="swg-pf-kicker">Proyek Klien &amp; Instalasi</p>
                        <h2 class="swg-pf-title font-serif font-bold text-stone-100">Portofolio Produk</h2>
                        <p class="swg-pf-lead">Dokumentasi karya pahat batu alam yang telah selesai diproduksi dan terpasang di berbagai lokasi klien.</p>
                    </div>
                    <div id="swgPfFilters" class="swg-pf-filters" role="tablist" aria-label="Filter Portofolio"></div>
                </div>

                <div id="admin-portfolio-filter-panel" class="hidden bg-stoneCard/95 border border-goldAccent/40 rounded-2xl p-4 sm:p-5 shadow-xl space-y-3 text-xs">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-800 pb-2.5">
                        <span class="font-bold uppercase tracking-wider text-goldLight">
                            <i class="fa-solid fa-filter text-goldAccent mr-1.5"></i>Kelola Tombol Filter &amp; Kategori Portofolio
                        </span>
                    </div>
                    <form id="admin-portfolio-filter-form" onsubmit="tambahFilterPortofolio(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-2.5">
                        <input type="text" id="pf-new-filter-label" required placeholder="Nama tombol filter / kategori baru (cth: 2027, Patung Taman)..." class="sm:col-span-6 bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                        <select id="pf-new-filter-type" class="sm:col-span-3 bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                            <option value="category">Kategori Proyek</option>
                            <option value="year">Tahun Proyek</option>
                        </select>
                        <button type="submit" class="sm:col-span-3 bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold rounded-xl px-4 py-2 hover:brightness-110 transition flex items-center justify-center gap-1.5">
                            <i class="fa-solid fa-plus"></i><span>Tambah Filter</span>
                        </button>
                    </form>
                    <div id="admin-portfolio-filter-list" class="flex flex-wrap gap-2 pt-1"></div>
                </div>

                <div id="admin-portfolio-panel" class="hidden bg-stoneCard/95 border border-goldAccent/45 rounded-3xl p-5 sm:p-6 shadow-2xl space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-800 pb-3">
                        <span class="text-xs font-bold uppercase tracking-wider text-goldLight">
                            <i class="fa-solid fa-film text-goldAccent mr-1.5"></i>Panel Kelola Portofolio Produk &amp; Proyek Klien
                        </span>
                        <span id="admin-portfolio-mode-badge" class="text-[11px] font-semibold text-goldAccent">Mode: Tambah Proyek Baru</span>
                    </div>
                    <form id="admin-portfolio-form" onsubmit="simpanItemPortofolio(event)" class="space-y-4 text-xs">
                        <input type="hidden" id="pf-edit-id">
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                            <input type="text" id="pf-title-input" required placeholder="Judul proyek *" class="lg:col-span-2 bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="pf-location-input" required placeholder="Lokasi (cth: Ubud, Bali) *" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                            <select id="pf-category-input" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent"></select>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                            <input type="text" id="pf-year-input" placeholder="Tahun (cth: 2026)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="pf-badge-input" placeholder="Badge (cth: 2026 • Selesai)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="pf-thumb-input" placeholder="Label thumbnail" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                            <div class="flex gap-2">
                                <label class="flex-1 bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-2 py-2 text-stone-200 cursor-pointer flex items-center justify-center gap-1 font-semibold">
                                    <i class="fa-solid fa-image text-goldAccent"></i><span>Foto</span>
                                    <input type="file" id="pf-photo-file" accept="image/*" onchange="handlePortfolioMediaUpload(event, 'photo')" class="hidden">
                                </label>
                                <label class="flex-1 bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-2 py-2 text-stone-200 cursor-pointer flex items-center justify-center gap-1 font-semibold">
                                    <i class="fa-solid fa-video text-goldAccent"></i><span>Video</span>
                                    <input type="file" id="pf-video-file" accept="video/mp4,video/webm,video/ogg" onchange="handlePortfolioMediaUpload(event, 'video')" class="hidden">
                                </label>
                            </div>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <input type="text" id="pf-photo-url-input" placeholder="URL Foto (opsional)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                            <input type="text" id="pf-video-url-input" placeholder="URL Video (MP4 / WebM / YouTube / Vimeo)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                        </div>
                        <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
                            <div class="lg:col-span-7 space-y-1.5">
                                <div class="flex flex-wrap items-center justify-between gap-2">
                                    <label for="pf-summary-input" class="text-[11px] font-semibold text-goldLight">Ringkasan Proyek</label>
                                    <div class="flex items-center gap-2">
                                        <span id="portfolio-summary-paragraph-count" class="text-[11px] text-stone-400">0 paragraf</span>
                                        <button type="button" onclick="sisipkanParagraf('pf-summary-input', 'portfolio-summary-paragraph-count')" class="px-2 py-1 rounded-lg bg-stone-800 hover:bg-stone-700 text-stone-200 border border-stone-700 text-[10px]">+ Paragraf</button>
                                        <button type="button" onclick="rapikanParagraf('pf-summary-input', 'portfolio-summary-paragraph-count')" class="px-2 py-1 rounded-lg bg-stone-800 hover:bg-stone-700 text-goldLight border border-stone-700 text-[10px]">Rapikan</button>
                                    </div>
                                </div>
                                <textarea id="pf-summary-input" rows="5" required oninput="updateParagraphCount('pf-summary-input', 'portfolio-summary-paragraph-count')" placeholder="Ceritakan kebutuhan klien, material batu, proses pengerjaan..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent min-h-[130px] leading-relaxed resize-y"></textarea>
                            </div>
                            <div class="lg:col-span-5 space-y-1.5">
                                <label for="pf-specs-input" class="text-[11px] font-semibold text-goldLight block">Spesifikasi Proyek (1 baris = 1 poin)</label>
                                <textarea id="pf-specs-input" rows="5" placeholder="Material: Batu Andesit Hitam&#10;Cakupan: Air mancur &amp; relief&#10;Logistik: Peti kayu solid" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent min-h-[130px] leading-relaxed resize-y"></textarea>
                            </div>
                        </div>
                        <div class="flex flex-wrap items-center justify-between gap-3">
                            <span id="pf-media-hint" class="text-[11px] text-stone-400">Belum ada media baru dipilih.</span>
                            <div class="flex gap-2">
                                <button type="button" onclick="resetFormPortofolio()" class="bg-stone-800 hover:bg-stone-700 text-stone-300 border border-stone-700 rounded-xl px-4 py-2 font-semibold">Reset</button>
                                <button type="submit" class="bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold rounded-xl px-5 py-2 hover:brightness-110 transition">Simpan Proyek</button>
                            </div>
                        </div>
                    </form>
                </div>

                <div id="swgPfGrid" class="swg-pf-grid"></div>
            </div>

            <!-- Modal Detail Portofolio -->
            <div id="swgPfModal" class="swg-pf-modal" hidden role="dialog" aria-modal="true" aria-labelledby="swgPfModalTitle">
                <div class="swg-pf-modal-box space-y-4">
                    <button type="button" id="swgPfClose" class="swg-pf-close" aria-label="Tutup detail proyek">&times;</button>
                    <div>
                        <p id="swgPfModalMeta" class="swg-pf-loc text-xs font-bold uppercase tracking-wider"></p>
                        <h3 id="swgPfModalTitle" class="font-serif text-2xl font-bold text-stone-100 mt-1"></h3>
                        <p id="swgPfModalLoc" class="text-xs text-stone-400 mt-0.5"></p>
                    </div>
                    <div id="swgPfModalMedia" class="hidden swg-media-shield w-full aspect-video rounded-xl overflow-hidden bg-stoneDark border border-stone-800"></div>
                    <div id="swgPfModalDesc" class="text-sm text-stone-300 leading-relaxed space-y-2"></div>
                    <ul id="swgPfModalSpecs" class="swg-pf-specs"></ul>
                    <div class="swg-pf-modal-actions">
                        <a id="swgPfWaLink" class="swg-pf-btn" target="_blank" rel="noopener noreferrer">
                            <i class="fa-brands fa-whatsapp"></i>
                            <span>Konsultasi Proyek Serupa (WhatsApp)</span>
                        </a>
                        <a id="swgPfEmailLink" class="swg-pf-btn-email">
                            <i class="fa-solid fa-envelope text-amber-500"></i>
                            <span>Konsultasi via Email</span>
                        </a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Kalkulator Custom -->
        <section id="kalkulator" class="py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 border-t border-stone-800 space-y-10">
            <div class="text-center max-w-3xl mx-auto">
                <span class="text-goldAccent text-xs uppercase tracking-widest font-semibold block mb-2">Estimasi Dimensi &amp; Bobot</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-100">Kalkulator &amp; Pesan Custom</h2>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                <div class="lg:col-span-7 bg-stoneCard border border-stone-800 rounded-3xl p-6 sm:p-8 shadow-2xl space-y-5">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label for="cust-type" class="block text-xs font-semibold text-stone-300 mb-1.5">Jenis Karya</label>
                            <select id="cust-type" onchange="updateCalculator()" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-3 text-sm text-stone-100"></select>
                        </div>
                        <div>
                            <label for="cust-material" class="block text-xs font-semibold text-stone-300 mb-1.5">Material Batu</label>
                            <select id="cust-material" onchange="updateCalculator()" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-3 text-sm text-stone-100"></select>
                        </div>
                    </div>
                    <div class="grid grid-cols-3 gap-4">
                        <div><label for="cust-length" class="block text-xs font-semibold text-stone-300 mb-1.5">Panjang (cm)</label><input type="number" id="cust-length" min="10" value="80" oninput="updateCalculator()" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-3 text-sm text-stone-100"></div>
                        <div><label for="cust-width" class="block text-xs font-semibold text-stone-300 mb-1.5">Lebar (cm)</label><input type="number" id="cust-width" min="10" value="60" oninput="updateCalculator()" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-3 text-sm text-stone-100"></div>
                        <div><label for="cust-height" class="block text-xs font-semibold text-stone-300 mb-1.5">Tinggi (cm)</label><input type="number" id="cust-height" min="10" value="120" oninput="updateCalculator()" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-3 text-sm text-stone-100"></div>
                    </div>
                    <textarea id="cust-notes" rows="3" placeholder="Catatan desain, penempatan, atau kota tujuan..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-4 py-3 text-sm text-stone-100 resize-y"></textarea>
                </div>
                <div class="lg:col-span-5 bg-stoneCard border border-goldAccent/40 rounded-3xl p-6 sm:p-8 shadow-2xl space-y-4">
                    <div class="flex items-center justify-between border-b border-stone-800 pb-3">
                        <h3 class="font-serif font-bold text-xl text-stone-100">Ringkasan Estimasi</h3>
                        <span id="calc-volume-badge" class="px-3 py-1 rounded-full bg-goldAccent/15 text-goldLight text-xs font-bold">0.58 m³</span>
                    </div>
                    <div class="space-y-2 text-xs">
                        <div class="flex justify-between py-1.5 border-b border-stone-800/70"><span class="text-stone-400">Jenis Karya</span><span id="calc-type-summary" class="font-semibold text-stone-100">-</span></div>
                        <div class="flex justify-between py-1.5 border-b border-stone-800/70"><span class="text-stone-400">Dimensi</span><span id="calc-dim-summary" class="font-semibold text-stone-100">-</span></div>
                        <div class="flex justify-between py-1.5 border-b border-stone-800/70"><span class="text-stone-400">Bobot</span><span id="calc-weight-summary" class="font-semibold text-stone-100">-</span></div>
                        <div class="flex justify-between py-1.5 border-b border-stone-800/70"><span class="text-stone-400">Material</span><span id="calc-mat-summary" class="font-semibold text-goldLight">-</span></div>
                        <div class="pt-2"><div id="calc-price-output" class="font-serif text-2xl sm:text-3xl font-bold text-goldLight">Rp 0</div></div>
                    </div>
                    <button type="button" onclick="kirimRingkasanCustomWA()" class="w-full bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold py-3.5 rounded-xl text-xs sm:text-sm"><i class="fa-brands fa-whatsapp mr-2"></i>Kirim Estimasi ke WhatsApp</button>
                </div>
            </div>
        </section>

        <!-- Pengiriman -->
        <section id="pengiriman" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 border-t border-stone-800 space-y-8">
            <div class="text-center max-w-3xl mx-auto">
                <span class="text-goldAccent text-xs uppercase tracking-widest font-semibold block mb-2">Logistik Aman</span>
                <h2 class="font-serif text-3xl font-bold text-stone-100">Standar Logistik &amp; Peti Kayu</h2>
            </div>

            <div id="admin-shipping-panel" class="hidden bg-stoneCard/95 border border-goldAccent/40 rounded-3xl p-5 sm:p-6 shadow-2xl space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2 border-b border-stone-800 pb-3">
                    <span class="text-xs font-bold uppercase tracking-wider text-goldLight">
                        <i class="fa-solid fa-truck-fast text-goldAccent mr-1.5"></i>Panel Kelola Standar Logistik &amp; Peti Kayu
                    </span>
                    <span id="admin-shipping-mode-badge" class="text-[11px] font-semibold text-goldAccent">Mode: Tambah Tahap Baru</span>
                </div>
                <form id="admin-shipping-form" onsubmit="simpanItemPengiriman(event)" class="space-y-3 text-xs">
                    <input type="hidden" id="shipping-edit-id">
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                        <input type="text" id="shipping-stage-input" required placeholder="Tahap (cth: 1. Packing Peti Kayu)" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                        <input type="text" id="shipping-title-input" required placeholder="Judul kartu pengiriman" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                        <input type="text" id="shipping-dest-input" required placeholder="Rute / Tujuan" class="bg-stoneDark border border-stone-700 rounded-xl px-3 py-2.5 text-stone-100 outline-none focus:border-goldAccent">
                        <label class="bg-stoneDark hover:bg-stone-800 border border-stone-700 rounded-xl px-3 py-2.5 text-stone-200 cursor-pointer flex items-center justify-center gap-1.5 font-semibold">
                            <i class="fa-solid fa-image text-goldAccent"></i><span>Unggah Foto</span>
                            <input type="file" id="shipping-photo-file" accept="image/*" onchange="handleShippingPhotoUpload(event)" class="hidden">
                        </label>
                    </div>
                    <input type="text" id="shipping-photo-input" placeholder="URL Foto (opsional)" class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent">
                    <div class="space-y-1.5">
                        <div class="flex items-center justify-between">
                            <label for="shipping-notes-input" class="text-[11px] font-semibold text-goldLight">Catatan Pengiriman</label>
                            <span id="shipping-notes-count" class="text-[11px] text-stone-400">0 paragraf</span>
                        </div>
                        <textarea id="shipping-notes-input" rows="3" required oninput="updateParagraphCount('shipping-notes-input', 'shipping-notes-count')" placeholder="Jelaskan standar pengemasan, peti kayu, atau instalasi..." class="w-full bg-stoneDark border border-stone-700 rounded-xl px-3 py-2 text-stone-100 outline-none focus:border-goldAccent resize-y"></textarea>
                    </div>
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <span id="shipping-media-hint" class="text-[11px] text-stone-400">Belum ada foto baru dipilih.</span>
                        <div class="flex gap-2">
                            <button type="button" onclick="resetFormPengiriman()" class="bg-stone-800 hover:bg-stone-700 text-stone-300 border border-stone-700 rounded-xl px-4 py-2 font-semibold">Reset</button>
                            <button type="submit" class="bg-gradient-to-r from-goldAccent to-amber-600 text-stone-950 font-bold rounded-xl px-5 py-2 hover:brightness-110 transition">Simpan</button>
                        </div>
                    </div>
                </form>
            </div>

            <div id="dokumentasi-pengiriman" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
        </section>

        <!-- Kontak & Alamat -->
        <section id="hubungi-kami" class="swg-contact-wrap" aria-label="Hubungi Kami Saka Watu Gunung">
            <div class="swg-contact-grid">
                <div class="swg-contact-info">
                    <p class="swg-kicker">Kontak &amp; Kunjungan Studio</p>
                    <h2 class="swg-title">Hubungi Kami</h2>
                    <p class="swg-lead">Konsultasikan kebutuhan arca, relief, air mancur, terrazzo, atau kunjungan langsung ke workshop Saka Watu Gunung.</p>
                    <ul class="swg-info-list">
                        <li>
                            <strong>Alamat Workshop</strong>
                            <span>Dsn. Jatisumber, Kec. Trowulan, Kab. Mojokerto, Jawa Timur</span>
                        </li>
                        <li>
                            <strong>Telepon &amp; WhatsApp</strong>
                            <a href="https://wa.me/6281333112226" target="_blank" rel="noopener noreferrer">+62 813-3311-2226</a>
                        </li>
                        <li>
                            <strong>Email Resmi</strong>
                            <a href="mailto:sakawatu@gmail.com">sakawatu@gmail.com</a>
                        </li>
                        <li>
                            <strong>Jam Operasional</strong>
                            <span>Senin – Sabtu: 08.00 – 16.30 WIB (Minggu dengan janji temu)</span>
                        </li>
                    </ul>
                </div>

                <form id="swgContactForm" class="swg-contact-form" novalidate>
                    <h3>Kirim Pesan Langsung</h3>
                    <label for="swgName">Nama Anda *</label>
                    <input id="swgName" name="name" type="text" placeholder="Nama lengkap" required>
                    <label for="swgEmail">Email Balasan (Opsional)</label>
                    <input id="swgEmail" name="email" type="email" placeholder="cth: nama@email.com">
                    <label for="swgTopic">Topik Konsultasi</label>
                    <select id="swgTopic" name="topic">
                        <option value="Pemesanan Karya / Custom">Pemesanan Karya / Custom</option>
                        <option value="Estimasi Ongkir & Peti Kayu">Estimasi Ongkir &amp; Peti Kayu</option>
                        <option value="Kunjungan Workshop">Kunjungan Workshop</option>
                        <option value="Pertanyaan Lainnya">Pertanyaan Lainnya</option>
                    </select>
                    <label for="swgMessage">Pesan / Kebutuhan Karya *</label>
                    <textarea id="swgMessage" name="message" rows="4" placeholder="Tanyakan jadwal pengerjaan, ukuran karya, peti kayu, instalasi, atau kota tujuan..." required></textarea>
                    <div class="swg-actions">
                        <button type="button" id="swgSendWa" class="swg-btn swg-btn-primary">Kirim via WhatsApp</button>
                        <button type="button" id="swgSendMail" class="swg-btn swg-btn-secondary">Kirim via Email</button>
                        <button type="button" id="swgCopyText" class="swg-btn swg-btn-ghost">Salin Pesan</button>
                    </div>
                    <p id="swgStatus" class="swg-status" role="status" aria-live="polite"></p>
                </form>
            </div>
        </section>
    </main>

    <footer class="bg-stone-950 border-t border-stone-800 py-10 px-4 text-center text-xs text-stone-500">
        © <span id="footer-year">2026</span> SAKA WATU GUNUNG – Studio Seni Pahat Batu • Trowulan, Mojokerto, Jawa Timur
    </footer>

    <script>
        function googleTranslateElementInit() {
            if (window.google && google.translate && google.translate.TranslateElement) {
                new google.translate.TranslateElement({
                    pageLanguage: 'id',
                    includedLanguages: 'id,en',
                    layout: google.translate.TranslateElement.InlineLayout.SIMPLE,
                    autoDisplay: false
                }, 'google_translate_element');
            }
        }
    </script>
    <script src="https://translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>

    <script>
        const APP_STORAGE = {
            DB_NAME: 'saka_watu_studio_db',
            DB_VERSION: 3,
            STORE_NAME: 'studio_state',
            LS_KEY: 'saka_watu_complete_state_v3',
            ADMIN_PASS: 's4k4w4tustudio'
        };

        const WA_NUMBER = '6281333112226';
        const EMAIL_TO = 'sakawatu@gmail.com';

        const DEFAULT_STATUE_SUBCATEGORIES = ['Dewa - Dewi', 'Buddha', 'Ganesha', 'Tentara Terakota & Torso', 'Easther Island & Patung Kepala'];
        const PRODUCT_CATEGORIES = [
            { key: 'Arca & Patung', label: 'Patung & Arca', icon: 'fa-monument', desc: 'Arca klasik, Buddha, Ganesha, figur dekoratif & taman.' },
            { key: 'Relief & Ornamen', label: 'Relief & Ornamen', icon: 'fa-scroll', desc: 'Panel relief Surya Majapahit, sulur & ukiran dinding.' },
            { key: 'Pancoran & Elemen Taman', label: 'Pancoran & Elemen Taman', icon: 'fa-water', desc: 'Air mancur bertingkat, pancuran kolam & lampion batu.' },
            { key: 'Dekoratif & Arsitektur', label: 'Dekoratif & Arsitektur', icon: 'fa-archway', desc: 'Elemen fasad, pilar, pot & aksen ruang.' },
            { key: 'Bathtub & Wastafel', label: 'Bathtub & Wastafel', icon: 'fa-bath', desc: 'Bathtub batu alam solid & wastafel pahat presisi.' },
            { key: 'Terrazzo', label: 'Terrazzo', icon: 'fa-cubes', desc: 'Bathtub, wastafel & elemen terrazzo marmer poles halus.' },
            { key: 'Tempat Saji & Alat Makan', label: 'Tempat Saji & Alat Makan', icon: 'fa-utensils', desc: 'Lumping, cobek, piring saji, mangkuk, dan peralatan makan batu alam.' },
            { key: 'Produk Lain', label: 'Produk Lain', icon: 'fa-box', desc: 'Meja taman, umpak kolom & karya batu khusus.' }
        ];
        const TYPE_BASE_RATE_PER_M3 = {
            'Arca & Patung': 26000000, 'Relief & Ornamen': 21000000, 'Pancoran & Elemen Taman': 19500000,
            'Dekoratif & Arsitektur': 18500000, 'Bathtub & Wastafel': 17500000, 'Terrazzo': 14500000, 'Tempat Saji & Alat Makan': 15000000, 'Produk Lain': 17000000
        };
        const DEFAULT_TROWULAN_POSTS = [
            {
                id: 'trowulan-1',
                category: 'Situs Arkeologi',
                title: 'Keagungan Arca & Makara Candi Tikus',
                content: 'Inspirasi pancuran batu dan arca klasik Trowulan yang diterjemahkan ke dalam karya taman serta arsitektur modern.\n\nProporsi dan detail ukiran tetap mempertahankan ruh tradisi pahat Jawa Timur.',
                author: 'Tim Kurator Saka Watu Gunung',
                image: ''
            },
            {
                id: 'trowulan-2',
                category: 'Filosofi Arca',
                title: 'Simbol Surya Majapahit dalam Ukiran Relief',
                content: 'Motif kosmologi delapan penjuru mata angin yang kerap diabadikan pada panel relief dinding dan gerbang pendopo.\n\nSetiap garis pahatan dikerjakan dengan ketelitian tangan untuk menghadirkan kesan wibawa dan abadi.',
                author: 'Ki Sugianto, S.Sn.',
                image: ''
            }
        ];
        const DEFAULT_TEAM = [
            { id: 'team-1', name: 'Ki Jatmiko, S.Sn.', role: 'Pematung Utama Arca', bio: '25 tahun pengalaman anatomi arca klasik Hindu-Buddha.', image: 'https://placehold.co/600x450/1c1917/d97706?text=Ki+Jatmiko', video: '' },
            { id: 'team-2', name: 'Mbah Karto', role: 'Ahli Relief & Surya Majapahit', bio: '35 tahun pengalaman ukiran panel relief candi.', image: 'https://placehold.co/600x450/1c1917/d97706?text=Mbah+Karto', video: '' },
            { id: 'team-3', name: 'Siti Aminah, S.T.', role: 'Quality Control & Logistik', bio: 'Pengujian densitas batu dan standar peti kayu ekspor.', image: 'https://placehold.co/600x450/1c1917/d97706?text=Siti+Aminah', video: '' }
        ];
        const DEFAULT_PROCESS = [
            { id: 'proc-1', step: 'TAHAP 01', title: 'Pemilihan Batu', desc: 'Seleksi kepadatan serat batu andesit dan batu candi sebelum dipotong.', image: 'https://placehold.co/800x450/1c1917/d97706?text=Tahap+1:+Pemilihan+Batu', video: '' },
            { id: 'proc-2', step: 'TAHAP 02', title: 'Pembentukan Dasar', desc: 'Pembukaan volume utama, proporsi figur, serta bidang relief.', image: 'https://placehold.co/800x450/1c1917/fbbf24?text=Tahap+2:+Pembentukan+Dasar', video: '' },
            { id: 'proc-3', step: 'TAHAP 03', title: 'Ukiran Detail', desc: 'Pengerjaan lipatan busana, sulur, motif Surya Majapahit, dan wajah.', image: 'https://placehold.co/800x450/1c1917/d97706?text=Tahap+3:+Ukiran+Detail', video: '' },
            { id: 'proc-4', step: 'TAHAP 04', title: 'Finishing', desc: 'Pembersihan dan pelapisan pelindung sesuai penempatan indoor/outdoor.', image: 'https://placehold.co/800x450/1c1917/fbbf24?text=Tahap+4:+Finishing', video: '' }
        ];
        const DEFAULT_MATERIALS = [
            { id: 'mat-andesit', name: 'Batu Andesit Hitam', origin: 'Vulkanik Jawa Timur', hardness: 'Mohs 6-7', usage: 'Arca Eksterior, Air Mancur', multiplier: 1.25, desc: 'Batu vulkanik padat tahan cuaca ekstrem.', image: 'https://placehold.co/800x600/1c1917/d97706?text=Batu+Andesit+Hitam', video: '' },
            { id: 'mat-candi', name: 'Batu Candi Abu Trowulan', origin: 'Majapahit, Jatim', hardness: 'Mohs 5-6', usage: 'Relief, Lampion, Pendopo', multiplier: 1.15, desc: 'Warna abu klasik berkarakter heritage.', image: 'https://placehold.co/800x600/292524/fbbf24?text=Batu+Candi+Abu', video: '' },
            { id: 'mat-terrazzo', name: 'Terrazzo Marmer Poles', origin: 'Saka Watu Gunung', hardness: 'Komposit Poles', usage: 'Bathtub, Wastafel, Interior', multiplier: 1.20, desc: 'Serpihan marmer halus untuk ruang modern.', image: 'https://placehold.co/800x600/1c1917/e5e7eb?text=Terrazzo+Poles', video: '' }
        ];
        const DEFAULT_GALLERY = [
            { id: 'sample-1', title: 'Arca Buddha Meditasi', category: 'Arca & Patung', statueSubCategory: 'Buddha', price: 'Hubungi Admin', material: 'Batu Andesit Hitam', description: 'Arca Buddha meditasi pahat halus.', image: 'https://placehold.co/800x600/1c1917/d97706?text=Arca+Buddha' },
            { id: 'sample-2', title: 'Patung Ganesha Klasik', category: 'Arca & Patung', statueSubCategory: 'Ganesha', price: 'Hubungi Admin', material: 'Batu Candi Abu Trowulan', description: 'Patung Ganesha klasik detail tinggi.', image: 'https://placehold.co/800x600/292524/fbbf24?text=Patung+Ganesha' },
            { id: 'sample-3', title: 'Relief Surya Majapahit', category: 'Relief & Ornamen', price: 'Hubungi Admin', material: 'Batu Candi Abu Trowulan', description: 'Panel relief dinding Surya Majapahit.', image: 'https://placehold.co/800x600/1c1917/fbbf24?text=Relief+Surya+Majapahit' },
            { id: 'sample-4', title: 'Pancuran Teratai Taman', category: 'Pancoran & Elemen Taman', price: 'Hubungi Admin', material: 'Batu Andesit Hitam', description: 'Air mancur kolam batu alam bertingkat.', image: 'https://placehold.co/800x600/292524/d97706?text=Pancuran+Teratai' },
            { id: 'sample-5', title: 'Pilar Fasad Ukiran', category: 'Dekoratif & Arsitektur', price: 'Hubungi Admin', material: 'Batu Candi Abu Trowulan', description: 'Ornamen pilar fasad rumah klasik.', image: 'https://placehold.co/800x600/1c1917/d97706?text=Pilar+Arsitektur' },
            { id: 'sample-6', title: 'Bathtub Terrazzo Minimalis', category: 'Terrazzo', price: 'Hubungi Admin', material: 'Terrazzo Marmer Poles', description: 'Bathtub terrazzo poles halus modern.', image: 'https://placehold.co/800x600/292524/e5e7eb?text=Bathtub+Terrazzo' },
            { id: 'sample-7', title: 'Wastafel Batu Solid', category: 'Bathtub & Wastafel', price: 'Hubungi Admin', material: 'Batu Andesit Hitam', description: 'Wastafel batu alam utuh poles dalam.', image: 'https://placehold.co/800x600/1c1917/d97706?text=Wastafel+Batu' },
            { id: 'sample-8', title: 'Cobek & Piring Saji Batu', category: 'Tempat Saji & Alat Makan', price: 'Hubungi Admin', material: 'Batu Andesit Hitam', description: 'Alat makan dan tempat saji batu vulkanik.', image: 'https://placehold.co/800x600/292524/fbbf24?text=Alat+Makan+Batu' }
        ];
        const DEFAULT_PORTFOLIO_FILTERS = [
            { value: '2026', label: '2026', type: 'year' },
            { value: '2025', label: '2025', type: 'year' },
            { value: 'lanskap', label: 'Air Mancur & Lanskap', type: 'category' },
            { value: 'arca', label: 'Arca & Relief', type: 'category' }
        ];
        const DEFAULT_PORTFOLIO = [
            {
                id: 'ubud-2026', title: 'Air Mancur Teratai Resort Ubud', year: '2026', category: 'lanskap',
                badge: '2026 • Selesai Terpasang', location: 'Ubud, Bali', thumbText: '',
                photo: '', videoUrl: '',
                summary: 'Pembuatan dan pengiriman set air mancur batu andesit serta panel dinding relief untuk area lobi dan taman resor.\n\nSeluruh elemen dikerjakan langsung oleh perajin Trowulan dan dikirim menggunakan peti kayu solid.',
                specs: ['Material: Batu Andesit Hitam & Candi', 'Cakupan: Air mancur bertingkat + panel relief', 'Logistik: Peti kayu solid & pengiriman antarpulau']
            },
            {
                id: 'trowulan-2025', title: 'Gerbang & Relief Vila Trowulan', year: '2025', category: 'arca',
                badge: '2025 • Selesai Terpasang', location: 'Mojokerto, Jawa Timur', thumbText: '',
                photo: '', videoUrl: '',
                summary: 'Pengerjaan arca penjaga, lampion batu, dan relief dinding bertema klasik Nusantara.',
                specs: ['Material: Batu Candi Abu Trowulan', 'Cakupan: Arca penjaga, lampion, relief dinding', 'Pendekatan: Ukiran motif klasik Majapahit']
            },
            {
                id: 'surabaya-2025', title: 'Patung & Taman Zen Hunian Privat', year: '2025', category: 'lanskap',
                badge: '2025 • Selesai Terpasang', location: 'Surabaya, Jawa Timur', thumbText: '',
                photo: '', videoUrl: '',
                summary: 'Kolaborasi arsitek lanskap dan perajin Saka Watu Gunung untuk elemen pahatan batu tahan cuaca.',
                specs: ['Material: Batu Andesit & Lava Stone', 'Cakupan: Patung taman & elemen kolam zen', 'Finishing: Tahan cuaca luar ruangan']
            }
        ];
        const DEFAULT_SHIPPING = [
            { id: 'ship-1', title: 'Peti Kayu Rangka Solid', stage: '1. Packing Peti Kayu', destination: 'Trowulan → Bali', notes: 'Pelindung sudut & foam anti benturan untuk pengiriman antarpulau.', mediaSrc: 'https://placehold.co/800x500/1c1917/d97706?text=Packing+Peti+Kayu' },
            { id: 'ship-2', title: 'Pemuatan Armada', stage: '2. Muat Armada', destination: 'Jatisumber → Jawa Barat', notes: 'Penataan bobot seimbang dengan pengikat khusus.', mediaSrc: 'https://placehold.co/800x500/292524/fbbf24?text=Muat+Armada' },
            { id: 'ship-3', title: 'Serah Terima Lokasi', stage: '4. Instalasi', destination: 'Lokasi Klien', notes: 'Pemeriksaan kondisi fisik & penempatan akhir bersama tim.', mediaSrc: 'https://placehold.co/800x500/1c1917/d97706?text=Instalasi+Klien' }
        ];

        const TRANSLATIONS = {
            id: { btn_search: 'Cari Karya...', lang_select_title: 'Pilih Bahasa Web', nav_home: 'Beranda', nav_about: 'Tim & Proses', nav_sculptor: 'Tim Master Pahat', nav_process: 'Proses Pahat', nav_material: 'Tekstur Batu', nav_gallery: 'Koleksi Produk', nav_portfolio: 'Portofolio Produk', nav_shipping: 'Pengiriman', nav_contact: 'Kontak & Alamat', nav_custom: 'Pesan Custom', hero_badge: 'Pusat Seni Pahat Batu Dsn. Jatisumber Kec. Trowulan - Mojokerto - Jawa Timur', hero_subtitle: 'Studio Seni Pahat Batu', hero_slogan: '"DARI RASA, LAHIR KARYA DAN CERITA"', hero_cta_gallery: 'Jelajahi Koleksi', hero_cta_custom: 'Kalkulator & Pesan Custom' },
            en: { btn_search: 'Search Works...', lang_select_title: 'Select Language', nav_home: 'Home', nav_about: 'Team & Process', nav_sculptor: 'Master Sculptors', nav_process: 'Carving Process', nav_material: 'Stone Texture', nav_gallery: 'Product Collection', nav_portfolio: 'Portfolio', nav_shipping: 'Shipping', nav_contact: 'Contact Us', nav_custom: 'Custom Order', hero_badge: 'Stone Carving Center • Jatisumber, Trowulan, Mojokerto, East Java', hero_subtitle: 'Stone Carving Art Studio', hero_slogan: '"FROM FEELING, ART AND STORIES ARE BORN"', hero_cta_gallery: 'Explore Collection', hero_cta_custom: 'Calculator & Custom Order' }
        };

        let isAdminLoggedIn = false;
        let allAdminSectionsOpen = false;
        let currentGalleryFilter = 'Semua';
        let currentStatueSubCategoryFilter = 'Semua';
        let activeProcessIndex = 0;
        let activePortfolioFilter = 'all';
        let portfolioFilters = [];
        let selectedInspectorMaterialId = DEFAULT_MATERIALS[0].id;
        let customStatueSubCategories = [];
        let customCategorySubCategories = {};
        let customProductCategories = [];
        let customCategoryRates = {};
        let hiddenProductCategories = [];
        let categoryBackgrounds = {};
        let brandLogoDataUrl = '';
        let heroCoverDataUrl = 'https://placehold.co/1200x500/1c1917/d97706?text=SAKA+WATU+GUNUNG+-+Trowulan';
        let trowulanPosts = [];
        let teamData = [];
        let processData = [];
        let materialsData = [];
        let galleryData = [];
        let portfolioData = [];
        let shippingData = [];
        let pendingTrowulanPhoto = '';
        let pendingShippingPhoto = '';
        let pendingPortfolioMedia = { photo: '', video: '' };
        let pendingMediaBuffers = {
            team: { photo: '', video: '' },
            process: { photo: '', video: '' },
            material: { photo: '', video: '' }
        };
        let lastDeletedGalleryBatch = null;
        let pendingBulkDeleteAction = null;
        let idbInstance = null;
        let autoSaveTimer = null;

        function escapeHtml(str) {
            return String(str ?? '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#39;');
        }

        function formatParagraphsHtml(text) {
            const cleaned = String(text ?? '').replace(/\r\n/g, '\n').trim();
            if (!cleaned) return '';
            return cleaned.split(/\n{2,}/).map((p) => `<p>${escapeHtml(p).replace(/\n/g, '<br>')}</p>`).join('');
        }

        function updateParagraphCount(textareaId, counterId) {
            const ta = document.getElementById(textareaId);
            const counter = document.getElementById(counterId);
            if (!ta || !counter) return;
            const raw = String(ta.value ?? '').replace(/\r\n/g, '\n').trim();
            const count = raw ? raw.split(/\n{2,}/).filter((x) => x.trim()).length : 0;
            counter.textContent = `${count} paragraf`;
        }

        function sisipkanParagraf(textareaId, counterId) {
            const ta = document.getElementById(textareaId);
            if (!ta) return;
            const start = ta.selectionStart ?? ta.value.length;
            const end = ta.selectionEnd ?? ta.value.length;
            const before = ta.value.slice(0, start);
            const after = ta.value.slice(end);
            const sep = before.endsWith('\n\n') ? '' : (before.endsWith('\n') ? '\n' : '\n\n');
            ta.value = before + sep + after;
            ta.focus();
            ta.selectionStart = ta.selectionEnd = before.length + sep.length;
            updateParagraphCount(textareaId, counterId);
        }

        function rapikanParagraf(textareaId, counterId) {
            const ta = document.getElementById(textareaId);
            if (!ta) return;
            ta.value = ta.value.replace(/\r\n/g, '\n').split(/\n{2,}/).map((p) => p.replace(/[ \t]+/g, ' ').trim()).filter(Boolean).join('\n\n');
            updateParagraphCount(textareaId, counterId);
        }

        function showToast(msg, isError = false) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toast-msg');
            const toastIcon = document.getElementById('toast-icon');
            if (!toast || !toastMsg) return;
            toastMsg.textContent = msg;
            if (toastIcon) toastIcon.className = isError ? 'fa-solid fa-circle-exclamation text-red-400 text-xl flex-shrink-0' : 'fa-solid fa-circle-check text-goldAccent text-xl flex-shrink-0';
            toast.classList.remove('translate-y-20', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');
            clearTimeout(toast._t);
            toast._t = setTimeout(() => {
                toast.classList.remove('translate-y-0', 'opacity-100');
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 3000);
        }

        function requireAdmin(actionLabel = 'tindakan admin') {
            if (isAdminLoggedIn) return true;
            showToast(`Akses ditolak: login admin diperlukan untuk ${actionLabel}.`, true);
            bukaModalLoginAdmin();
            return false;
        }

        function toggleMobileSubmenu() {
            const sub = document.getElementById('mobile-about-submenu');
            const chev = document.getElementById('mobile-about-chevron');
            if (!sub) return;
            const hidden = sub.classList.toggle('hidden');
            chev?.classList.toggle('rotate-180', !hidden);
        }

        function toggleMobileGallerySubmenu() {
            const sub = document.getElementById('mobile-gallery-submenu');
            const chev = document.getElementById('mobile-gallery-chevron');
            if (!sub) return;
            const hidden = sub.classList.toggle('hidden');
            chev?.classList.toggle('rotate-180', !hidden);
        }

        function toggleLangDropdown() {
            document.getElementById('lang-dropdown-menu')?.classList.toggle('hidden');
        }

        function bukaMobileTranslator() {
            const current = document.getElementById('mobile-lang-badge')?.textContent || 'ID';
            ubahBahasa(current === 'ID' ? 'en' : 'id', current === 'ID' ? 'EN' : 'ID');
        }

        function ubahBahasa(lang, badge) {
            const dict = TRANSLATIONS[lang] || TRANSLATIONS.id;
            document.querySelectorAll('[data-i18n]').forEach((el) => {
                const key = el.getAttribute('data-i18n');
                if (dict[key]) el.textContent = dict[key];
            });
            const b1 = document.getElementById('current-lang-badge');
            const b2 = document.getElementById('mobile-lang-badge');
            if (b1) b1.textContent = badge;
            if (b2) b2.textContent = badge;
            document.getElementById('lang-dropdown-menu')?.classList.add('hidden');
            showToast(`Bahasa diubah ke ${lang === 'en' ? 'English' : 'Bahasa Indonesia'}.`);
        }

        // Storage (IndexedDB utama + pembersihan duplikasi localStorage)
        function initIndexedDB() {
            return new Promise((resolve) => {
                if (!window.indexedDB) return resolve(null);
                const req = indexedDB.open(APP_STORAGE.DB_NAME, APP_STORAGE.DB_VERSION);
                req.onupgradeneeded = (e) => {
                    const db = e.target.result;
                    if (!db.objectStoreNames.contains(APP_STORAGE.STORE_NAME)) {
                        db.createObjectStore(APP_STORAGE.STORE_NAME);
                    }
                };
                req.onsuccess = (e) => { idbInstance = e.target.result; resolve(idbInstance); };
                req.onerror = () => resolve(null);
            });
        }

        function getSerializedState() {
            return {
                version: 3,
                brandLogoDataUrl,
                heroCoverDataUrl,
                customStatueSubCategories,
                customCategorySubCategories,
                customProductCategories,
                customCategoryRates,
                hiddenProductCategories,
                categoryBackgrounds,
                trowulanPosts,
                teamData,
                processData,
                materialsData,
                galleryData,
                portfolioFilters,
                portfolioData,
                shippingData,
                savedAt: Date.now()
            };
        }

        function applyStateToMemory(state) {
            if (!state || typeof state !== 'object') return;
            brandLogoDataUrl = typeof state.brandLogoDataUrl === 'string' ? state.brandLogoDataUrl : '';
            heroCoverDataUrl = state.heroCoverDataUrl || 'https://placehold.co/1200x500/1c1917/d97706?text=SAKA+WATU+GUNUNG+-+Trowulan';
            customStatueSubCategories = Array.isArray(state.customStatueSubCategories) ? state.customStatueSubCategories : [];
            customCategorySubCategories = state.customCategorySubCategories && typeof state.customCategorySubCategories === 'object' ? state.customCategorySubCategories : {};
            customProductCategories = Array.isArray(state.customProductCategories) ? state.customProductCategories : [];
            customCategoryRates = state.customCategoryRates && typeof state.customCategoryRates === 'object' ? state.customCategoryRates : {};
            hiddenProductCategories = Array.isArray(state.hiddenProductCategories) ? state.hiddenProductCategories : [];
            categoryBackgrounds = state.categoryBackgrounds && typeof state.categoryBackgrounds === 'object' ? state.categoryBackgrounds : {};
            trowulanPosts = Array.isArray(state.trowulanPosts) && state.trowulanPosts.length ? state.trowulanPosts : structuredClone(DEFAULT_TROWULAN_POSTS);
            teamData = Array.isArray(state.teamData) && state.teamData.length ? state.teamData : structuredClone(DEFAULT_TEAM);
            processData = Array.isArray(state.processData) && state.processData.length ? state.processData : structuredClone(DEFAULT_PROCESS);
            materialsData = Array.isArray(state.materialsData) && state.materialsData.length ? state.materialsData : structuredClone(DEFAULT_MATERIALS);
            galleryData = Array.isArray(state.galleryData) ? state.galleryData : structuredClone(DEFAULT_GALLERY);
            portfolioFilters = Array.isArray(state.portfolioFilters) && state.portfolioFilters.length ? state.portfolioFilters : structuredClone(DEFAULT_PORTFOLIO_FILTERS);
            portfolioData = Array.isArray(state.portfolioData) && state.portfolioData.length ? state.portfolioData : structuredClone(DEFAULT_PORTFOLIO);
            shippingData = Array.isArray(state.shippingData) && state.shippingData.length ? state.shippingData : structuredClone(DEFAULT_SHIPPING);
            if (!materialsData.some((m) => m.id === selectedInspectorMaterialId) && materialsData.length) {
                selectedInspectorMaterialId = materialsData[0].id;
            }
        }

        function setAutosaveStatus(text) {
            const el = document.getElementById('autosave-status-text');
            if (el) el.textContent = text;
        }

        async function updateStorageQuotaBadge() {
            const el = document.getElementById('autosave-status-text');
            if (!el || !navigator.storage || !navigator.storage.estimate) return;
            try {
                const { usage = 0, quota = 0 } = await navigator.storage.estimate();
                const usedMB = (usage / (1024 * 1024)).toFixed(1);
                const totalMB = (quota / (1024 * 1024)).toFixed(0);
                const pct = quota ? Math.round((usage / quota) * 100) : 0;
                el.title = `Terpakai ${usedMB} MB dari ${totalMB} MB (${pct}%)`;
                if (pct >= 85) {
                    el.textContent = `Hampir Penuh (${usedMB} MB)`;
                    showToast(`Penyimpanan browser ${pct}% penuh. Disarankan Backup JSON.`, true);
                }
            } catch (e) {}
        }

        function bersihkanDuplikatLocalStorage() {
            if (!requireAdmin('membersihkan cache penyimpanan')) return;
            try {
                localStorage.removeItem(APP_STORAGE.LS_KEY);
                showToast('Cache duplikat di localStorage dibersihkan. Data utama aman di IndexedDB.');
                updateStorageQuotaBadge();
            } catch (e) {
                showToast('Gagal membersihkan cache.', true);
            }
        }

        async function persistState(reason = 'Tersimpan Otomatis') {
            const state = getSerializedState();
            let savedToIdb = false;

            if (idbInstance) {
                savedToIdb = await new Promise((resolve) => {
                    try {
                        const tx = idbInstance.transaction(APP_STORAGE.STORE_NAME, 'readwrite');
                        const req = tx.objectStore(APP_STORAGE.STORE_NAME).put(state, 'main');
                        req.onsuccess = () => resolve(true);
                        req.onerror = () => resolve(false);
                    } catch (e) { resolve(false); }
                });
            }

            if (!savedToIdb) {
                try {
                    localStorage.setItem(APP_STORAGE.LS_KEY, JSON.stringify(state));
                } catch (e) {
                    if (e && (e.name === 'QuotaExceededError' || e.code === 22)) {
                        setAutosaveStatus('Penyimpanan Penuh!');
                        showToast('Penyimpanan browser penuh! Gunakan Backup JSON atau hapus media berlebih.', true);
                        return;
                    }
                }
            } else {
                try { localStorage.removeItem(APP_STORAGE.LS_KEY); } catch (e) {}
            }

            setAutosaveStatus(reason);
            updateStorageQuotaBadge();
        }

        function scheduleAutoSave(reason = 'Tersimpan Otomatis') {
            setAutosaveStatus('Menyimpan...');
            clearTimeout(autoSaveTimer);
            autoSaveTimer = setTimeout(() => persistState(reason), 350);
        }

        async function loadInitialState() {
            await initIndexedDB();
            let loaded = null;
            if (idbInstance) {
                loaded = await new Promise((resolve) => {
                    try {
                        const tx = idbInstance.transaction(APP_STORAGE.STORE_NAME, 'readonly');
                        const req = tx.objectStore(APP_STORAGE.STORE_NAME).get('main');
                        req.onsuccess = () => resolve(req.result || null);
                        req.onerror = () => resolve(null);
                    } catch (e) { resolve(null); }
                });
            }
            if (!loaded) {
                try {
                    const raw = localStorage.getItem(APP_STORAGE.LS_KEY);
                    if (raw) loaded = JSON.parse(raw);
                } catch (e) {}
            }
            if (loaded) applyStateToMemory(loaded);
            else {
                trowulanPosts = structuredClone(DEFAULT_TROWULAN_POSTS);
                teamData = structuredClone(DEFAULT_TEAM);
                processData = structuredClone(DEFAULT_PROCESS);
                materialsData = structuredClone(DEFAULT_MATERIALS);
                galleryData = structuredClone(DEFAULT_GALLERY);
                portfolioFilters = structuredClone(DEFAULT_PORTFOLIO_FILTERS);
                portfolioData = structuredClone(DEFAULT_PORTFOLIO);
                shippingData = structuredClone(DEFAULT_SHIPPING);
            }
            updateStorageQuotaBadge();
        }

        function paksaSimpanSekarang() {
            if (!requireAdmin('menyimpan data')) return;
            persistState('Tersimpan Manual');
            showToast('Seluruh perubahan berhasil disimpan.');
        }

        async function pulihkanDariBrowserStorage(options = {}) {
            const silent = Boolean(options.silent);
            if (!silent && !requireAdmin('memulihkan data dari browser storage')) return null;

            const dbName = APP_STORAGE.DB_NAME;
            const storeName = APP_STORAGE.STORE_NAME;
            const lsKey = APP_STORAGE.LS_KEY;

            const readIdb = () => new Promise((resolve) => {
                if (!window.indexedDB) return resolve(null);
                const req = indexedDB.open(dbName, APP_STORAGE.DB_VERSION);
                req.onupgradeneeded = (e) => {
                    const db = e.target.result;
                    if (!db.objectStoreNames.contains(storeName)) {
                        db.createObjectStore(storeName);
                    }
                };
                req.onsuccess = (e) => {
                    try {
                        const db = e.target.result;
                        idbInstance = db;
                        if (!db.objectStoreNames.contains(storeName)) return resolve(null);
                        const tx = db.transaction(storeName, 'readonly');
                        const getReq = tx.objectStore(storeName).get('main');
                        getReq.onsuccess = () => resolve(getReq.result || null);
                        getReq.onerror = () => resolve(null);
                    } catch (_) {
                        resolve(null);
                    }
                };
                req.onerror = () => resolve(null);
            });

            let data = await readIdb();
            let source = 'IndexedDB';

            if (!data) {
                try {
                    const raw = localStorage.getItem(lsKey);
                    if (raw) {
                        data = JSON.parse(raw);
                        source = 'localStorage';
                    }
                } catch (_) {}
            }

            if (!data) {
                if (!silent) showToast('Tidak ditemukan record di IndexedDB maupun localStorage.', true);
                return null;
            }

            if (options.downloadBackup !== false) {
                try {
                    const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
                    const url = URL.createObjectURL(blob);
                    const a = document.createElement('a');
                    a.href = url;
                    a.download = `recovered-${source.toLowerCase()}-${Date.now()}.json`;
                    a.click();
                    URL.revokeObjectURL(url);
                } catch (_) {}
            }

            applyStateToMemory(data);
            syncAllRenders();
            await persistState(`Dipulihkan dari ${source}`);
            if (!silent) showToast(`Data berhasil dipulihkan dari ${source} & salinan JSON diunduh.`);
            return data;
        }

        function eksporBackupJSON() {
            if (!requireAdmin('ekspor backup JSON')) return;
            const blob = new Blob([JSON.stringify(getSerializedState(), null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `saka-watu-gunung-backup-${new Date().toISOString().slice(0, 10)}.json`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('File backup JSON berhasil diunduh.');
        }

        function imporBackupJSON(event) {
            if (!requireAdmin('restore JSON')) return;
            const file = event.target?.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                try {
                    const parsed = JSON.parse(String(reader.result || '{}'));
                    applyStateToMemory(parsed);
                    syncAllRenders();
                    persistState('Restore JSON Berhasil');
                    showToast('Data berhasil dipulihkan dari file JSON.');
                } catch (e) {
                    showToast('File JSON tidak valid.', true);
                } finally {
                    event.target.value = '';
                }
            };
            reader.readAsText(file);
        }

        function resetSemuaData() {
            if (!requireAdmin('reset data')) return;
            try { localStorage.removeItem(APP_STORAGE.LS_KEY); } catch (e) {}
            applyStateToMemory({
                trowulanPosts: structuredClone(DEFAULT_TROWULAN_POSTS),
                teamData: structuredClone(DEFAULT_TEAM),
                processData: structuredClone(DEFAULT_PROCESS),
                materialsData: structuredClone(DEFAULT_MATERIALS),
                galleryData: structuredClone(DEFAULT_GALLERY),
                portfolioFilters: structuredClone(DEFAULT_PORTFOLIO_FILTERS),
                portfolioData: structuredClone(DEFAULT_PORTFOLIO),
                shippingData: structuredClone(DEFAULT_SHIPPING)
            });
            syncAllRenders();
            persistState('Data Direset ke Bawaan');
            showToast('Seluruh data dikembalikan ke pengaturan awal.');
        }

        // Brand Logo & Hero Cover
        function renderBrandMedia() {
            ['desktop', 'mobile'].forEach((vp) => {
                const container = document.getElementById(`brand-logo-container-${vp}`);
                const img = document.getElementById(`brand-logo-img-${vp}`);
                if (!container || !img) return;
                if (brandLogoDataUrl) {
                    img.src = brandLogoDataUrl;
                    img.classList.remove('hidden');
                    container.classList.remove('hidden');
                    container.classList.add('flex');
                } else {
                    img.src = '';
                    img.classList.add('hidden');
                    container.classList.add('hidden');
                    container.classList.remove('flex');
                }
            });
            const heroImg = document.getElementById('hero-cover-img');
            if (heroImg && heroCoverDataUrl) heroImg.src = heroCoverDataUrl;
        }

        async function gantiLogoBrand(event) {
            if (!requireAdmin('mengganti logo brand')) return;
            const file = event.target?.files?.[0];
            if (!file) return;
            brandLogoDataUrl = await compressImageDataUrl(await readFileAsDataUrl(file), 512, 0.8);
            renderBrandMedia();
            scheduleAutoSave('Logo brand diperbarui');
            showToast('Logo brand berhasil diperbarui.');
            event.target.value = '';
        }

        function resetLogoBrand() {
            if (!requireAdmin('mereset logo brand')) return;
            brandLogoDataUrl = '';
            renderBrandMedia();
            scheduleAutoSave('Logo brand direset');
            showToast('Logo brand direset.');
        }

        async function gantiFotoSampulHero(event) {
            if (!requireAdmin('mengganti sampul hero')) return;
            const file = event.target?.files?.[0];
            if (!file) return;
            heroCoverDataUrl = await compressImageDataUrl(await readFileAsDataUrl(file), 1280, 0.76);
            renderBrandMedia();
            scheduleAutoSave('Sampul hero diperbarui');
            showToast('Foto sampul hero berhasil diperbarui.');
            event.target.value = '';
        }

        function resetFotoSampulHero() {
            if (!requireAdmin('mereset sampul hero')) return;
            heroCoverDataUrl = 'https://placehold.co/1200x500/1c1917/d97706?text=SAKA+WATU+GUNUNG+-+Trowulan';
            renderBrandMedia();
            scheduleAutoSave('Sampul hero direset');
            showToast('Foto sampul hero dikembalikan ke bawaan.');
        }

        // Media Helpers (tanpa watermark)
        function parseVideoEmbed(urlOrData) {
            const raw = String(urlOrData || '').trim();
            if (!raw) return null;
            if (raw.startsWith('data:video/') || /\.(mp4|webm|ogg)(\?.*)?$/i.test(raw)) return { kind: 'file', src: raw };
            const yt = raw.match(/(?:youtube\.com\/(?:watch\?v=|embed\/|shorts\/)|youtu\.be\/)([A-Za-z0-9_-]{6,})/);
            if (yt && yt[1]) return { kind: 'iframe', src: 'https://www.youtube-nocookie.com/embed/' + yt[1] };
            const vimeo = raw.match(/vimeo\.com\/(?:video\/)?(\d+)/);
            if (vimeo && vimeo[1]) return { kind: 'iframe', src: 'https://player.vimeo.com/video/' + vimeo[1] };
            return null;
        }
        function renderVideoEmbedHtml(urlOrData, extraVideoClass = 'object-contain') {
            const parsed = parseVideoEmbed(urlOrData);
            if (!parsed) return '';
            if (parsed.kind === 'iframe') {
                return `<iframe src="${escapeHtml(parsed.src)}" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>`;
            }
            const fitClass = /\bobject-(cover|contain|fill|none|scale-down)\b/.test(extraVideoClass)
                ? extraVideoClass
                : `object-contain ${extraVideoClass}`.trim();
            return `<video src="${escapeHtml(parsed.src)}" controls playsinline controlsList="nodownload" class="w-full h-full bg-stone-950 ${fitClass}"></video>`;
        }

        function readFileAsDataUrl(file) {
            return new Promise((res, rej) => { const r = new FileReader(); r.onload = () => res(r.result); r.onerror = rej; r.readAsDataURL(file); });
        }

        async function compressImageDataUrl(dataUrl, maxSide = 1024, quality = 0.72) {
            try {
                if (!dataUrl || !dataUrl.startsWith('data:image/')) return dataUrl;
                const img = await new Promise((resolve, reject) => {
                    const el = new Image(); el.onload = () => resolve(el); el.onerror = reject; el.src = dataUrl;
                });
                const w = img.naturalWidth || img.width;
                const h = img.naturalHeight || img.height;
                if (!w || !h) return dataUrl;
                const scale = Math.min(1, maxSide / Math.max(w, h));
                const canvas = document.createElement('canvas');
                canvas.width = Math.max(1, Math.round(w * scale));
                canvas.height = Math.max(1, Math.round(h * scale));
                const ctx = canvas.getContext('2d');
                if (!ctx) return dataUrl;
                ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                return canvas.toDataURL('image/jpeg', quality);
            } catch (e) { return dataUrl; }
        }

        async function readCleanPhoto(file) {
            const raw = await readFileAsDataUrl(file);
            return compressImageDataUrl(raw, 800, 0.62);
        }

        async function optimasiSemuaFotoTersimpan() {
            if (!requireAdmin('mengompres semua foto tersimpan')) return;
            setAutosaveStatus('Mengompres foto...');
            let count = 0;

            const shrink = async (val, maxSide = 800, quality = 0.6) => {
                if (!val || typeof val !== 'string' || !val.startsWith('data:image/')) return val;
                if (val.length < 45000) return val;
                const next = await compressImageDataUrl(val, maxSide, quality);
                if (next && next.length < val.length) {
                    count++;
                    return next;
                }
                return val;
            };

            brandLogoDataUrl = await shrink(brandLogoDataUrl, 400, 0.72);
            heroCoverDataUrl = await shrink(heroCoverDataUrl, 1024, 0.65);

            for (const key of Object.keys(categoryBackgrounds)) {
                categoryBackgrounds[key] = await shrink(categoryBackgrounds[key], 800, 0.58);
            }
            for (const item of galleryData) {
                item.image = await shrink(item.image, 800, 0.6);
            }
            for (const p of trowulanPosts) {
                p.image = await shrink(p.image, 800, 0.6);
            }
            for (const t of teamData) {
                t.image = await shrink(t.image, 700, 0.6);
            }
            for (const pr of processData) {
                pr.image = await shrink(pr.image, 800, 0.6);
            }
            for (const m of materialsData) {
                m.image = await shrink(m.image, 800, 0.6);
            }
            for (const pf of portfolioData) {
                pf.photo = await shrink(pf.photo, 800, 0.6);
            }
            for (const s of shippingData) {
                s.mediaSrc = await shrink(s.mediaSrc, 800, 0.6);
            }

            try { localStorage.removeItem(APP_STORAGE.LS_KEY); } catch (e) {}
            await persistState('Optimasi Foto Selesai');
            syncAllRenders();
            showToast(count > 0 ? `${count} foto berhasil dikompresi ulang & ruang penyimpanan dibebaskan.` : 'Semua foto sudah optimal.');
        }

        // Admin Login & UI Sync
        function bukaModalLoginAdmin() {
            const modal = document.getElementById('admin-login-modal');
            const err = document.getElementById('admin-login-error');
            const inp = document.getElementById('admin-password-input');
            if (err) err.classList.add('hidden');
            if (inp) inp.value = '';
            modal?.classList.remove('hidden');
            modal?.classList.add('flex');
            setTimeout(() => inp?.focus(), 60);
        }

        function tutupModalLoginAdmin() {
            const modal = document.getElementById('admin-login-modal');
            modal?.classList.add('hidden');
            modal?.classList.remove('flex');
        }

        function prosesLoginAdmin(event) {
            event.preventDefault();
            const inp = document.getElementById('admin-password-input');
            const err = document.getElementById('admin-login-error');
            if ((inp?.value || '') === APP_STORAGE.ADMIN_PASS) {
                isAdminLoggedIn = true;
                allAdminSectionsOpen = true;
                document.body.classList.remove('public-protected');
                tutupModalLoginAdmin();
                syncAdminModeUI();
                showToast('Berhasil masuk sebagai Admin Saka Watu Gunung.');
            } else {
                if (err) {
                    err.textContent = 'Password admin salah. Silakan coba lagi.';
                    err.classList.remove('hidden');
                }
            }
        }

        function logoutAdmin() {
            isAdminLoggedIn = false;
            allAdminSectionsOpen = false;
            document.body.classList.add('public-protected');
            syncAdminModeUI();
            showToast('Anda telah keluar dari mode Admin.');
        }

        function syncAdminModeUI() {
            const bar = document.getElementById('admin-shortcut-bar');
            const loggedView = document.getElementById('admin-logged-in-view');
            const showPanels = isAdminLoggedIn && allAdminSectionsOpen;

            bar?.classList.toggle('hidden', !isAdminLoggedIn);
            loggedView?.classList.toggle('hidden', !isAdminLoggedIn);
            loggedView?.classList.toggle('flex', isAdminLoggedIn);

            [
                'admin-media-quick-panel', 'admin-trowulan-panel',
                'admin-team-panel', 'admin-process-panel', 'admin-material-panel',
                'admin-add-category-panel', 'admin-add-subcategory-panel', 'admin-portfolio-filter-panel', 'admin-portfolio-panel',
                'admin-shipping-panel'
            ].forEach((id) => {
                document.getElementById(id)?.classList.toggle('hidden', !showPanels);
            });

            ['header-admin-login', 'mobile-header-admin-login', 'mobile-menu-admin-login'].forEach((prefix) => {
                const btn = document.getElementById(`${prefix}-btn`);
                const label = document.getElementById(`${prefix}-label`);
                const icon = document.getElementById(`${prefix}-icon`);
                if (btn) btn.classList.toggle('hidden', !isAdminLoggedIn);
                if (label) label.textContent = isAdminLoggedIn ? 'Admin Aktif' : (prefix === 'mobile-header-admin-login' ? 'Admin' : 'Login Admin');
                if (icon) icon.className = isAdminLoggedIn ? 'fa-solid fa-unlock-keyhole' : 'fa-solid fa-lock';
            });

            syncAllRenders();
        }

        // Trowulan Feed
        function hapusFotoFormTrowulan() {
            if (!requireAdmin('menghapus foto')) return;
            pendingTrowulanPhoto = '';
            document.getElementById('trowulan-photo-input').value = '';
            document.getElementById('trowulan-media-preview-hint').textContent = 'Foto dihapus dari form.';
            document.getElementById('trowulan-remove-photo-btn')?.classList.add('hidden');
        }

        function resetFormTrowulan() {
            pendingTrowulanPhoto = '';
            document.getElementById('admin-trowulan-form')?.reset();
            const idEl = document.getElementById('trowulan-edit-id');
            if (idEl) idEl.value = '';
            const badge = document.getElementById('admin-trowulan-mode-badge');
            if (badge) badge.textContent = 'Mode: Tambah Postingan Baru';
            const hint = document.getElementById('trowulan-media-preview-hint');
            if (hint) hint.textContent = 'Belum ada foto baru dipilih.';
            document.getElementById('trowulan-remove-photo-btn')?.classList.add('hidden');
            updateParagraphCount('trowulan-content-input', 'trowulan-paragraph-count');
        }

        function renderTrowulanFeed() {
            const container = document.getElementById('feed-container');
            const countText = document.getElementById('post-count-text');
            if (countText) countText.textContent = `${trowulanPosts.length} Postingan Aktif`;
            if (!container) return;
            container.innerHTML = trowulanPosts.map((post) => {
                const imgHtml = post.image
                    ? `<div class="swg-media-shield aspect-[16/9] rounded-2xl overflow-hidden bg-stoneDark border border-stone-800 mb-4"><img src="${escapeHtml(post.image)}" alt="${escapeHtml(post.title)}" class="w-full h-full object-cover"></div>`
                    : '';
                const adminActions = isAdminLoggedIn
                    ? `<div class="flex gap-2 mt-4 pt-3 border-t border-stone-800">
                            <button type="button" onclick="mulaiEditPostinganTrowulan('${escapeHtml(post.id)}')" class="px-3 py-1.5 rounded-lg bg-stone-800 text-goldLight border border-goldAccent/40 text-xs font-semibold">Edit</button>
                            <button type="button" onclick="hapusPostinganTrowulan('${escapeHtml(post.id)}')" class="px-3 py-1.5 rounded-lg bg-red-950/90 text-red-200 border border-red-700/60 text-xs font-semibold">Hapus</button>
                       </div>`
                    : '';
                return `
                    <article class="bg-stoneCard border border-stone-800 rounded-3xl p-6 shadow-xl flex flex-col justify-between">
                        <div>
                            <span class="text-[10px] font-bold uppercase tracking-wider text-goldAccent">${escapeHtml(post.category)}</span>
                            <h4 class="font-serif font-bold text-xl text-stone-100 mt-1 mb-3">${escapeHtml(post.title)}</h4>
                            ${imgHtml}
                            <div class="text-sm text-stone-300 leading-relaxed space-y-2">${formatParagraphsHtml(post.content)}</div>
                        </div>
                        <div>
                            <p class="text-[11px] text-stone-400 mt-4">— ${escapeHtml(post.author)}</p>
                            ${adminActions}
                        </div>
                    </article>
                `;
            }).join('');
        }

        async function handleTrowulanPhotoUpload(event) {
            if (!requireAdmin('unggah foto Trowulan')) return;
            const file = event.target?.files?.[0];
            if (!file) return;
            try {
                pendingTrowulanPhoto = await readCleanPhoto(file);
                document.getElementById('trowulan-photo-input').value = '';
                document.getElementById('trowulan-media-preview-hint').textContent = `Foto siap disimpan: ${file.name}`;
                document.getElementById('trowulan-remove-photo-btn')?.classList.remove('hidden');
            } catch (e) { showToast('Gagal memuat foto Trowulan.', true); }
            finally { event.target.value = ''; }
        }

        function mulaiEditPostinganTrowulan(id) {
            if (!requireAdmin('mengedit postingan')) return;
            const post = trowulanPosts.find((p) => p.id === id);
            if (!post) return;
            document.getElementById('trowulan-edit-id').value = post.id;
            document.getElementById('trowulan-category-input').value = post.category || '';
            document.getElementById('trowulan-title-input').value = post.title || '';
            document.getElementById('trowulan-author-input').value = post.author || '';
            document.getElementById('trowulan-content-input').value = post.content || '';
            pendingTrowulanPhoto = post.image || '';
            document.getElementById('trowulan-photo-input').value = /^https?:\/\//i.test(post.image || '') ? post.image : '';
            document.getElementById('admin-trowulan-mode-badge').textContent = `Mode: Edit "${post.title}"`;
            updateParagraphCount('trowulan-content-input', 'trowulan-paragraph-count');
            document.getElementById('admin-trowulan-panel')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function hapusPostinganTrowulan(id) {
            if (!requireAdmin('menghapus postingan')) return;
            const target = trowulanPosts.find((p) => p.id === id);
            if (!target) return;
            trowulanPosts = trowulanPosts.filter((p) => p.id !== id);
            if (document.getElementById('trowulan-edit-id')?.value === id) resetFormTrowulan();
            renderTrowulanFeed();
            scheduleAutoSave('Postingan Trowulan dihapus');
            showToast(`Postingan "${target.title}" dihapus.`);
        }

        function simpanPostinganTrowulan(event) {
            event.preventDefault();
            if (!requireAdmin('menyimpan postingan')) return;
            const editId = (document.getElementById('trowulan-edit-id')?.value || '').trim();
            const category = document.getElementById('trowulan-category-input').value.trim();
            const title = document.getElementById('trowulan-title-input').value.trim();
            const author = document.getElementById('trowulan-author-input').value.trim();
            const content = document.getElementById('trowulan-content-input').value.trim();
            const urlVal = document.getElementById('trowulan-photo-input').value.trim();
            const image = urlVal || pendingTrowulanPhoto || '';
            if (!category || !title || !author || !content) return;
            if (editId) trowulanPosts = trowulanPosts.map((p) => (p.id === editId ? { ...p, category, title, author, content, image } : p));
            else trowulanPosts.unshift({ id: `trowulan-${Date.now()}`, category, title, author, content, image });
            resetFormTrowulan();
            renderTrowulanFeed();
            scheduleAutoSave('Informasi Trowulan diperbarui');
            showToast('Postingan Tentang Trowulan tersimpan.');
        }

        // Team, Process, Material
        function renderTeamSection() {
            const grid = document.getElementById('team-master-grid');
            if (!grid) return;
            grid.innerHTML = teamData.map((m) => {
                const media = m.video
                    ? renderVideoEmbedHtml(m.video, 'object-contain')
                    : `<img src="${escapeHtml(m.image || 'https://placehold.co/600x450/1c1917/d97706?text=Tim+Pahat')}" alt="${escapeHtml(m.name)}" class="w-full h-full object-cover">`;
                const actions = isAdminLoggedIn
                    ? `<div class="flex gap-2 mt-3 pt-3 border-t border-stone-800">
                            <button type="button" onclick="mulaiEditTimProses('team','${escapeHtml(m.id)}')" class="px-2.5 py-1 rounded-lg bg-stone-800 text-goldLight border border-goldAccent/40 text-[11px] font-semibold">Edit</button>
                            <button type="button" onclick="hapusMenuTimProses('team','${escapeHtml(m.id)}')" class="px-2.5 py-1 rounded-lg bg-red-950/90 text-red-200 border border-red-700/60 text-[11px] font-semibold">Hapus</button>
                       </div>`
                    : '';
                return `
                    <article class="bg-stoneCard border border-stone-800 rounded-3xl p-5 shadow-xl flex flex-col justify-between">
                        <div>
                            <div class="swg-media-shield aspect-[4/3] rounded-2xl overflow-hidden bg-stone-900 mb-4 border border-stone-800">${media}</div>
                            <h4 class="font-serif font-bold text-lg text-stone-100">${escapeHtml(m.name)}</h4>
                            <p class="text-[11px] text-goldLight font-semibold uppercase tracking-wider mb-2">${escapeHtml(m.role)}</p>
                            <div class="text-xs text-stone-300 space-y-1.5 leading-relaxed">${formatParagraphsHtml(m.bio)}</div>
                        </div>
                        ${actions}
                    </article>
                `;
            }).join('');
        }

        function gantiSlideProses(index) {
            activeProcessIndex = Math.max(0, Math.min(index, processData.length - 1));
            renderProcessSection();
        }

        function renderProcessSection() {
            const tabsGrid = document.getElementById('process-tabs-grid');
            const slidesBox = document.getElementById('process-slides-container');
            if (!tabsGrid || !slidesBox || !processData.length) return;
            if (activeProcessIndex >= processData.length) activeProcessIndex = 0;

            tabsGrid.innerHTML = processData.map((p, idx) => {
                const active = idx === activeProcessIndex;
                return `
                    <button type="button" onclick="gantiSlideProses(${idx})" class="text-left p-4 rounded-2xl border ${active ? 'border-2 border-goldAccent bg-stoneCard' : 'border-stone-800 bg-stoneCard/60'} transition">
                        <span class="text-[11px] font-bold ${active ? 'text-goldAccent' : 'text-stone-400'} block">${escapeHtml(p.step || `TAHAP 0${idx + 1}`)}</span>
                        <span class="font-serif font-bold text-sm ${active ? 'text-stone-100' : 'text-stone-300'}">${escapeHtml(p.title)}</span>
                    </button>
                `;
            }).join('');

            const current = processData[activeProcessIndex];
            const media = current.video
                ? renderVideoEmbedHtml(current.video, 'object-contain')
                : `<img src="${escapeHtml(current.image || 'https://placehold.co/800x450/1c1917/d97706?text=Proses+Pahat')}" alt="${escapeHtml(current.title)}" class="w-full h-full object-cover">`;
            const adminBtns = isAdminLoggedIn
                ? `<div class="flex gap-2 pt-3">
                        <button type="button" onclick="mulaiEditTimProses('process','${escapeHtml(current.id)}')" class="px-3 py-1.5 rounded-lg bg-stone-800 text-goldLight border border-goldAccent/40 text-xs font-semibold">Edit Tahap</button>
                        <button type="button" onclick="hapusMenuTimProses('process','${escapeHtml(current.id)}')" class="px-3 py-1.5 rounded-lg bg-red-950/90 text-red-200 border border-red-700/60 text-xs font-semibold">Hapus Tahap</button>
                   </div>`
                : '';

            slidesBox.innerHTML = `
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="swg-media-shield lg:col-span-7 aspect-video rounded-2xl overflow-hidden bg-stoneDark border border-stone-800">${media}</div>
                    <div class="lg:col-span-5 space-y-2">
                        <span class="text-xs font-bold text-goldAccent">${escapeHtml(current.step)}</span>
                        <h3 class="font-serif text-2xl font-bold text-stone-100">${escapeHtml(current.title)}</h3>
                        <div class="text-sm text-stone-300 space-y-2 leading-relaxed">${formatParagraphsHtml(current.desc)}</div>
                        ${adminBtns}
                    </div>
                </div>
            `;
        }

        function pilihMaterialInspector(id) {
            selectedInspectorMaterialId = id;
            renderMaterialSection();
        }

        function renderMaterialSection() {
            const cardsGrid = document.getElementById('material-cards-grid');
            const custMat = document.getElementById('cust-material');
            if (custMat) {
                const prev = custMat.value;
                custMat.innerHTML = materialsData.map((m) => `<option value="${escapeHtml(m.id)}">${escapeHtml(m.name)}</option>`).join('');
                if (prev && [...custMat.options].some((o) => o.value === prev)) custMat.value = prev;
            }
            const active = materialsData.find((m) => m.id === selectedInspectorMaterialId) || materialsData[0];
            if (active) {
                const mediaBox = document.getElementById('inspector-media-box');
                if (mediaBox) {
                    mediaBox.innerHTML = active.video
                        ? renderVideoEmbedHtml(active.video, 'object-contain')
                        : `<img id="inspector-img" src="${escapeHtml(active.image || 'https://placehold.co/800x600/1c1917/d97706?text=Batu+Alam')}" alt="${escapeHtml(active.name)}" class="w-full h-full object-cover">`;
                }
                const orig = document.getElementById('inspector-origin-badge');
                const title = document.getElementById('inspector-title');
                const desc = document.getElementById('inspector-desc');
                const hard = document.getElementById('inspector-hardness-text');
                const usage = document.getElementById('inspector-usage-text');
                if (orig) orig.textContent = active.origin || 'Batu Alam';
                if (title) title.textContent = active.name;
                if (desc) desc.innerHTML = formatParagraphsHtml(active.desc);
                if (hard) hard.textContent = active.hardness || '-';
                if (usage) usage.textContent = active.usage || '-';
            }
            if (cardsGrid) {
                cardsGrid.innerHTML = materialsData.map((m) => {
                    const isSel = active && m.id === active.id;
                    const actions = isAdminLoggedIn
                        ? `<div class="flex gap-2 mt-3 pt-3 border-t border-stone-800" onclick="event.stopPropagation()">
                                <button type="button" onclick="mulaiEditTimProses('material','${escapeHtml(m.id)}')" class="px-2.5 py-1 rounded-lg bg-stone-800 text-goldLight border border-goldAccent/40 text-[11px] font-semibold">Edit</button>
                                <button type="button" onclick="hapusMenuTimProses('material','${escapeHtml(m.id)}')" class="px-2.5 py-1 rounded-lg bg-red-950/90 text-red-200 border border-red-700/60 text-[11px] font-semibold">Hapus</button>
                           </div>`
                        : '';
                    return `
                        <article onclick="pilihMaterialInspector('${escapeHtml(m.id)}')" class="cursor-pointer bg-stoneCard border ${isSel ? 'border-2 border-goldAccent' : 'border-stone-800 hover:border-goldAccent/50'} rounded-3xl p-4 shadow-xl transition">
                            <div class="swg-media-shield aspect-[16/10] rounded-2xl overflow-hidden bg-stoneDark mb-3 border border-stone-800">
                                <img src="${escapeHtml(m.image || 'https://placehold.co/800x600/1c1917/d97706?text=Batu+Alam')}" alt="${escapeHtml(m.name)}" class="w-full h-full object-cover">
                            </div>
                            <span class="text-[10px] font-bold uppercase tracking-wider text-goldAccent">${escapeHtml(m.origin)}</span>
                            <h4 class="font-serif font-bold text-lg text-stone-100 mt-0.5">${escapeHtml(m.name)}</h4>
                            <p class="text-xs text-stone-400 mt-1 line-clamp-2">${escapeHtml(m.desc)}</p>
                            ${actions}
                        </article>
                    `;
                }).join('');
            }
            updateCalculator();
        }

        function resetFormTimProses(kind) {
            pendingMediaBuffers[kind] = { photo: '', video: '' };
            document.getElementById(`admin-${kind}-form`)?.reset();
            const idEl = document.getElementById(`${kind}-edit-id`);
            if (idEl) idEl.value = '';
            const badge = document.getElementById(`admin-${kind}-mode-badge`);
            if (badge) badge.textContent = 'Mode: Tambah Menu Baru';
            const hint = document.getElementById(`${kind}-media-preview-hint`);
            if (hint) hint.textContent = 'Belum ada media baru dipilih.';
            if (kind === 'team') updateParagraphCount('team-bio-input', 'team-bio-count');
            if (kind === 'process') updateParagraphCount('process-desc-input', 'process-desc-count');
            if (kind === 'material') updateParagraphCount('material-desc-input', 'material-desc-count');
        }

        async function handleMediaFileUpload(event, kind, mediaType) {
            if (!requireAdmin('unggah media')) return;
            const file = event.target?.files?.[0];
            if (!file) return;
            try {
                const dataUrl = mediaType === 'photo' ? await readCleanPhoto(file) : await readFileAsDataUrl(file);
                pendingMediaBuffers[kind][mediaType] = dataUrl;
                const urlInput = document.getElementById(`${kind}-${mediaType}-input`);
                if (urlInput) urlInput.value = '';
                document.getElementById(`${kind}-media-preview-hint`).textContent = `${mediaType === 'photo' ? 'Foto' : 'Video'} siap disimpan: ${file.name}`;
            } catch (e) { showToast('Gagal memuat file media.', true); }
            finally { event.target.value = ''; }
        }

        function mulaiEditTimProses(kind, id) {
            if (!requireAdmin('mengedit menu')) return;
            const list = kind === 'team' ? teamData : kind === 'process' ? processData : materialsData;
            const item = list.find((x) => x.id === id);
            if (!item) return;
            document.getElementById(`${kind}-edit-id`).value = item.id;
            document.getElementById(`admin-${kind}-mode-badge`).textContent = `Mode: Edit "${item.name || item.title}"`;
            pendingMediaBuffers[kind] = { photo: item.image || '', video: item.video || '' };
            if (kind === 'team') {
                document.getElementById('team-name-input').value = item.name || '';
                document.getElementById('team-role-input').value = item.role || '';
                document.getElementById('team-bio-input').value = item.bio || '';
                document.getElementById('team-photo-input').value = /^https?:\/\//i.test(item.image || '') ? item.image : '';
                document.getElementById('team-video-input').value = /^https?:\/\//i.test(item.video || '') ? item.video : '';
                updateParagraphCount('team-bio-input', 'team-bio-count');
            } else if (kind === 'process') {
                document.getElementById('process-step-input').value = item.step || '';
                document.getElementById('process-title-input').value = item.title || '';
                document.getElementById('process-desc-input').value = item.desc || '';
                document.getElementById('process-photo-input').value = /^https?:\/\//i.test(item.image || '') ? item.image : '';
                document.getElementById('process-video-input').value = /^https?:\/\//i.test(item.video || '') ? item.video : '';
                updateParagraphCount('process-desc-input', 'process-desc-count');
            } else {
                document.getElementById('material-name-input').value = item.name || '';
                document.getElementById('material-origin-input').value = item.origin || '';
                document.getElementById('material-hardness-input').value = item.hardness || '';
                document.getElementById('material-usage-input').value = item.usage || '';
                document.getElementById('material-multiplier-input').value = item.multiplier || 1.2;
                document.getElementById('material-desc-input').value = item.desc || '';
                document.getElementById('material-photo-input').value = /^https?:\/\//i.test(item.image || '') ? item.image : '';
                document.getElementById('material-video-input').value = /^https?:\/\//i.test(item.video || '') ? item.video : '';
                updateParagraphCount('material-desc-input', 'material-desc-count');
            }
            document.getElementById(`admin-${kind}-panel`)?.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function hapusMenuTimProses(kind, id) {
            if (!requireAdmin('menghapus menu')) return;
            if (kind === 'team') teamData = teamData.filter((x) => x.id !== id);
            else if (kind === 'process') processData = processData.filter((x) => x.id !== id);
            else materialsData = materialsData.filter((x) => x.id !== id);
            resetFormTimProses(kind);
            renderTeamSection(); renderProcessSection(); renderMaterialSection();
            scheduleAutoSave('Menu Tim & Proses dihapus');
            showToast('Menu berhasil dihapus.');
        }

        function simpanMenuTimProses(event, kind) {
            event.preventDefault();
            if (!requireAdmin('menyimpan menu')) return;
            const editId = (document.getElementById(`${kind}-edit-id`)?.value || '').trim();
            const photoUrl = (document.getElementById(`${kind}-photo-input`)?.value || '').trim();
            const videoUrl = (document.getElementById(`${kind}-video-input`)?.value || '').trim();
            const image = photoUrl || pendingMediaBuffers[kind].photo || '';
            const video = videoUrl || pendingMediaBuffers[kind].video || '';

            if (kind === 'team') {
                const payload = { id: editId || `team-${Date.now()}`, name: document.getElementById('team-name-input').value.trim(), role: document.getElementById('team-role-input').value.trim(), bio: document.getElementById('team-bio-input').value.trim(), image: image || 'https://placehold.co/600x450/1c1917/d97706?text=Tim+Pahat', video };
                if (editId) teamData = teamData.map((x) => (x.id === editId ? payload : x)); else teamData.push(payload);
                renderTeamSection();
            } else if (kind === 'process') {
                const payload = { id: editId || `proc-${Date.now()}`, step: document.getElementById('process-step-input').value.trim(), title: document.getElementById('process-title-input').value.trim(), desc: document.getElementById('process-desc-input').value.trim(), image: image || 'https://placehold.co/800x450/1c1917/d97706?text=Proses+Pahat', video };
                if (editId) processData = processData.map((x) => (x.id === editId ? payload : x)); else processData.push(payload);
                renderProcessSection();
            } else {
                const payload = { id: editId || `mat-${Date.now()}`, name: document.getElementById('material-name-input').value.trim(), origin: document.getElementById('material-origin-input').value.trim(), hardness: document.getElementById('material-hardness-input').value.trim() || 'Mohs 6', usage: document.getElementById('material-usage-input').value.trim() || 'Indoor & Outdoor', multiplier: Math.max(0.5, parseFloat(document.getElementById('material-multiplier-input').value) || 1.2), desc: document.getElementById('material-desc-input').value.trim(), image: image || 'https://placehold.co/800x600/1c1917/d97706?text=Batu+Alam', video };
                if (editId) materialsData = materialsData.map((x) => (x.id === editId ? payload : x)); else materialsData.push(payload);
                selectedInspectorMaterialId = payload.id;
                renderMaterialSection();
            }
            resetFormTimProses(kind);
            scheduleAutoSave('Menu Tim & Proses tersimpan');
            showToast('Menu Tim & Proses berhasil disimpan.');
        }

        // Categories & Gallery
        function normalizeSubCategoryLabel(val) {
            if (!val) return 'Semua';
            let decoded = String(val);
            try { if (/%[0-9A-Fa-f]{2}/.test(decoded)) decoded = decodeURIComponent(decoded); } catch (e) {}
            return decoded.replace(/\s+/g, ' ').trim() || 'Semua';
        }

        function inferStatueSubCategoryFromItem(item) {
            const explicit = normalizeSubCategoryLabel(item && item.statueSubCategory ? item.statueSubCategory : '');
            if (explicit && explicit !== 'Semua') return explicit;
            const hay = `${item?.title || ''} ${item?.description || ''}`.toLowerCase();
            if (hay.includes('buddha')) return 'Buddha';
            if (hay.includes('ganesha')) return 'Ganesha';
            if (hay.includes('terakota') || hay.includes('torso')) return 'Tentara Terakota & Torso';
            if (hay.includes('dewi') || hay.includes('dewa') || hay.includes('sri')) return 'Dewa - Dewi';
            return 'Easther Island & Patung Kepala';
        }

        function getVisibleCategories() {
            const seen = new Set();
            const merged = [...PRODUCT_CATEGORIES, ...customProductCategories].filter((c) => {
                if (!c || !c.key || seen.has(c.key)) return false;
                seen.add(c.key);
                return true;
            });
            return merged.filter((c) => !hiddenProductCategories.includes(c.key));
        }

        function getCategoryRatePerM3(categoryKey) {
            if (customCategoryRates && typeof customCategoryRates[categoryKey] === 'number' && customCategoryRates[categoryKey] > 0) {
                return customCategoryRates[categoryKey];
            }
            return TYPE_BASE_RATE_PER_M3[categoryKey] || 17000000;
        }

        function getAllStatueSubCategories() {
            const merged = [...DEFAULT_STATUE_SUBCATEGORIES];
            customStatueSubCategories.forEach((sc) => {
                const norm = normalizeSubCategoryLabel(sc);
                if (norm !== 'Semua' && !merged.includes(norm)) merged.push(norm);
            });
            galleryData.forEach((item) => {
                if (item.category === 'Arca & Patung') {
                    const norm = inferStatueSubCategoryFromItem(item);
                    if (!merged.includes(norm)) merged.push(norm);
                }
            });
            return merged;
        }

        function getSubCategoriesForCategory(categoryKey) {
            if (!categoryKey || categoryKey === 'Semua') return [];
            if (categoryKey === 'Arca & Patung') {
                const base = getAllStatueSubCategories();
                const extra = Array.isArray(customCategorySubCategories['Arca & Patung']) ? customCategorySubCategories['Arca & Patung'] : [];
                extra.forEach((sc) => {
                    const norm = normalizeSubCategoryLabel(sc);
                    if (norm !== 'Semua' && !base.includes(norm)) base.push(norm);
                });
                return base;
            }
            const list = [];
            const customList = Array.isArray(customCategorySubCategories[categoryKey]) ? customCategorySubCategories[categoryKey] : [];
            customList.forEach((sc) => {
                const norm = normalizeSubCategoryLabel(sc);
                if (norm !== 'Semua' && !list.includes(norm)) list.push(norm);
            });
            galleryData.forEach((item) => {
                if (item.category === categoryKey && item.subCategory) {
                    const norm = normalizeSubCategoryLabel(item.subCategory);
                    if (norm !== 'Semua' && !list.includes(norm)) list.push(norm);
                }
            });
            return list;
        }

        function getItemSubCategory(item) {
            if (!item) return '';
            if (item.category === 'Arca & Patung') return inferStatueSubCategoryFromItem(item);
            return normalizeSubCategoryLabel(item.subCategory || '');
        }

        function ensureGalleryVisible() {
            const gallerySection = document.getElementById('galeri');
            if (gallerySection) {
                gallerySection.classList.remove('hidden');
                gallerySection.style.display = '';
            }
            const galleryGrid = document.getElementById('gallery-grid');
            if (galleryGrid) {
                galleryGrid.classList.remove('hidden');
                galleryGrid.style.display = '';
            }
        }

        function syncSubCategoryAdminControls() {
            const parentSel = document.getElementById('new-subcat-parent');
            const chipsBox = document.getElementById('admin-subcategory-chips');
            const visibleCats = getVisibleCategories();

            if (parentSel) {
                const prev = parentSel.value;
                parentSel.innerHTML = visibleCats.map((c) => `<option value="${escapeHtml(c.key)}">${escapeHtml(c.label)}</option>`).join('');
                if (currentGalleryFilter !== 'Semua' && [...parentSel.options].some((o) => o.value === currentGalleryFilter)) {
                    parentSel.value = currentGalleryFilter;
                } else if (prev && [...parentSel.options].some((o) => o.value === prev)) {
                    parentSel.value = prev;
                }
            }

            if (chipsBox) {
                const activeParent = parentSel?.value || (currentGalleryFilter !== 'Semua' ? currentGalleryFilter : 'Arca & Patung');
                const subs = getSubCategoriesForCategory(activeParent);
                if (!subs.length) {
                    chipsBox.innerHTML = `<span class="text-[11px] text-stone-500">Belum ada sub-kategori pada "${escapeHtml(activeParent)}".</span>`;
                } else {
                    chipsBox.innerHTML = subs.map((sc) => {
                        const isDefaultStatue = activeParent === 'Arca & Patung' && DEFAULT_STATUE_SUBCATEGORIES.includes(sc);
                        const delBtn = !isDefaultStatue
                            ? `<button type="button" onclick="hapusSubKategoriKatalog('${escapeHtml(activeParent)}','${escapeHtml(sc)}')" class="ml-1.5 text-red-400 hover:text-red-200"><i class="fa-solid fa-xmark"></i></button>`
                            : '';
                        return `<span class="inline-flex items-center px-2.5 py-1 rounded-full bg-stoneCard border border-stone-700 text-[11px] text-stone-200">${escapeHtml(sc)}${delBtn}</span>`;
                    }).join('');
                }
            }
        }

        function tambahSubKategoriKatalog(event) {
            event.preventDefault();
            if (!requireAdmin('menambah sub-kategori')) return;
            const parentKey = document.getElementById('new-subcat-parent')?.value || 'Arca & Patung';
            const name = normalizeSubCategoryLabel(document.getElementById('new-subcat-name')?.value || '');
            if (!name || name === 'Semua') return;

            if (parentKey === 'Arca & Patung') {
                if (!DEFAULT_STATUE_SUBCATEGORIES.includes(name) && !customStatueSubCategories.includes(name)) {
                    customStatueSubCategories.push(name);
                }
            } else {
                if (!Array.isArray(customCategorySubCategories[parentKey])) customCategorySubCategories[parentKey] = [];
                if (!customCategorySubCategories[parentKey].includes(name)) {
                    customCategorySubCategories[parentKey].push(name);
                }
            }

            const nameInp = document.getElementById('new-subcat-name');
            if (nameInp) nameInp.value = '';
            currentGalleryFilter = parentKey;
            currentStatueSubCategoryFilter = name;
            renderCategoryNavigationAndFilters();
            renderCategoryPageCards();
            renderStatueSubCategoryNavAndBar();
            renderGallery();
            scheduleAutoSave(`Sub-kategori "${name}" ditambahkan`);
            showToast(`Sub-kategori "${name}" ditambahkan ke ${parentKey}.`);
        }

        function hapusSubKategoriKatalog(parentKey, subName) {
            if (!requireAdmin('menghapus sub-kategori')) return;
            const norm = normalizeSubCategoryLabel(subName);
            customStatueSubCategories = customStatueSubCategories.filter((x) => normalizeSubCategoryLabel(x) !== norm);
            if (Array.isArray(customCategorySubCategories[parentKey])) {
                customCategorySubCategories[parentKey] = customCategorySubCategories[parentKey].filter((x) => normalizeSubCategoryLabel(x) !== norm);
            }
            if (currentStatueSubCategoryFilter.toLowerCase() === norm.toLowerCase()) {
                currentStatueSubCategoryFilter = 'Semua';
            }
            renderStatueSubCategoryNavAndBar();
            renderGallery();
            scheduleAutoSave(`Sub-kategori "${norm}" dihapus`);
            showToast(`Sub-kategori "${norm}" dihapus.`);
        }

        function renderCategoryNavigationAndFilters() {
            const visibleCats = getVisibleCategories();
            const deskNav = document.getElementById('desktop-category-nav-list');
            const mobNav = document.getElementById('mobile-category-nav-list');
            const filterBar = document.getElementById('gallery-filter-bar');
            const custType = document.getElementById('cust-type');

            if (deskNav) {
                deskNav.innerHTML =
                    `<a href="#galeri" data-category-filter="Semua" class="flex items-center space-x-3 px-4 py-2 rounded-xl text-xs font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight"><i class="fa-solid fa-layer-group text-goldAccent w-4"></i><span>Semua Produk</span></a>` +
                    visibleCats.map((c) => `<a href="#galeri" data-category-filter="${escapeHtml(c.key)}" class="flex items-center space-x-3 px-4 py-2 rounded-xl text-xs font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight"><i class="fa-solid ${escapeHtml(c.icon)} text-goldAccent w-4"></i><span>${escapeHtml(c.label)}</span></a>`).join('');
            }
            if (mobNav) {
                mobNav.innerHTML = visibleCats.map((c) => `<a href="#galeri" data-category-filter="${escapeHtml(c.key)}" class="mobile-nav-link flex items-center space-x-2 px-3 py-2 rounded-lg text-xs text-stone-300 hover:bg-stone-800 hover:text-goldLight"><i class="fa-solid ${escapeHtml(c.icon)} text-goldAccent w-4"></i><span>${escapeHtml(c.label)}</span></a>`).join('');
            }
            if (filterBar) {
                const btns = [{ key: 'Semua', label: 'Semua' }, ...visibleCats];
                filterBar.innerHTML = btns.map((b) => {
                    const active = currentGalleryFilter === b.key;
                    return `<button type="button" data-category-filter="${escapeHtml(b.key)}" class="gallery-filter-btn px-4 py-2 rounded-xl text-xs ${active ? 'font-bold bg-goldAccent text-stone-950' : 'font-semibold bg-stoneCard text-stone-300 hover:text-goldLight border border-stone-800'} transition">${escapeHtml(b.label)}</button>`;
                }).join('');
            }
            if (custType) {
                const prev = custType.value;
                custType.innerHTML = visibleCats.map((c) => `<option value="${escapeHtml(c.key)}">${escapeHtml(c.label)}</option>`).join('');
                if (prev && [...custType.options].some((o) => o.value === prev)) custType.value = prev;
            }
            syncSubCategoryAdminControls();
            renderCategoryBatchUploadBox();
        }

        function syncUnifiedBatchSelectors() {
            const catSel = document.getElementById('unified-batch-category-select');
            const subSel = document.getElementById('unified-batch-subcategory-select');
            const visibleCats = getVisibleCategories();
            if (!catSel || !subSel) return;

            const preferredCat = currentGalleryFilter !== 'Semua' ? currentGalleryFilter : (catSel.value || visibleCats[0]?.key || 'Arca & Patung');
            catSel.innerHTML = visibleCats.map((c) => `<option value="${escapeHtml(c.key)}">${escapeHtml(c.label)}</option>`).join('');
            if ([...catSel.options].some((o) => o.value === preferredCat)) catSel.value = preferredCat;

            const activeCat = catSel.value;
            const subs = getSubCategoriesForCategory(activeCat);
            const preferredSub = currentStatueSubCategoryFilter !== 'Semua' ? currentStatueSubCategoryFilter : '__NONE__';
            subSel.innerHTML = `<option value="__NONE__">Tanpa Sub-Kategori (Kategori Saja)</option>` + subs.map((s) => `<option value="${escapeHtml(s)}">${escapeHtml(s)}</option>`).join('');
            if ([...subSel.options].some((o) => o.value === preferredSub)) subSel.value = preferredSub;
            else subSel.value = '__NONE__';
        }

        function onUnifiedBatchCategoryChange() {
            const catSel = document.getElementById('unified-batch-category-select');
            const subSel = document.getElementById('unified-batch-subcategory-select');
            if (!catSel || !subSel) return;
            const activeCat = catSel.value;
            const subs = getSubCategoriesForCategory(activeCat);
            subSel.innerHTML = `<option value="__NONE__">Tanpa Sub-Kategori (Kategori Saja)</option>` + subs.map((s) => `<option value="${escapeHtml(s)}">${escapeHtml(s)}</option>`).join('');
        }

        // Helper Render Kartu Batch Upload (Seragam + Drag & Drop + Progres)
        function setBatchUploadProgress(progressId, done, total) {
            const el = document.getElementById(progressId);
            if (!el) return;
            if (!total || done >= total) {
                el.classList.add('hidden');
                return;
            }
            el.classList.remove('hidden');
            el.textContent = `${done}/${total} diproses`;
        }

        function renderBatchUploadCards({ containerId, items, scope, onFilesSelected }) {
            const grid = document.getElementById(containerId);
            if (!grid) return;
            grid.innerHTML = '';

            items.forEach((item) => {
                const card = document.createElement('div');
                card.className = 'group relative flex flex-col justify-between gap-3 rounded-2xl bg-stoneCard/90 border border-stone-800 hover:border-goldAccent/60 p-3.5 transition';

                const header = document.createElement('div');
                header.className = 'flex items-start justify-between gap-2';

                const titleWrap = document.createElement('div');
                titleWrap.className = 'min-w-0';
                const title = document.createElement('div');
                title.className = 'font-bold text-stone-100 truncate';
                title.textContent = item.label;
                const meta = document.createElement('div');
                meta.className = 'text-[11px] text-stone-400';
                meta.textContent = `${item.count} foto tersimpan`;
                titleWrap.append(title, meta);

                const badge = document.createElement('span');
                badge.className = 'px-2 py-0.5 rounded-full bg-stoneDark border border-stone-700 text-[10px] font-semibold text-goldLight flex-shrink-0';
                badge.textContent = scope === 'subcategory' ? 'Sub-Kat' : 'Kategori';

                header.append(titleWrap, badge);

                const label = document.createElement('label');
                label.className = 'flex flex-col items-center justify-center gap-1.5 rounded-xl border border-dashed border-stone-700 group-hover:border-goldAccent/70 bg-stoneDark/80 hover:bg-stoneDark px-3 py-3.5 text-center cursor-pointer transition';

                const input = document.createElement('input');
                input.type = 'file';
                input.accept = 'image/*';
                input.multiple = true;
                input.className = 'hidden';

                const statusEl = document.createElement('span');
                statusEl.className = 'text-[11px] text-stone-300 font-medium';
                statusEl.innerHTML = '<i class="fa-solid fa-folder-plus text-goldAccent mr-1.5"></i>Pilih / Drop Foto';

                const subHint = document.createElement('span');
                subHint.className = 'text-[10px] text-stone-500';
                subHint.textContent = 'Bisa pilih banyak sekaligus';

                label.append(input, statusEl, subHint);

                ['dragenter', 'dragover'].forEach((ev) => {
                    label.addEventListener(ev, (e) => {
                        e.preventDefault();
                        label.classList.add('border-goldAccent', 'bg-goldAccent/10');
                    });
                });
                ['dragleave', 'drop'].forEach((ev) => {
                    label.addEventListener(ev, (e) => {
                        e.preventDefault();
                        label.classList.remove('border-goldAccent', 'bg-goldAccent/10');
                    });
                });
                label.addEventListener('drop', (e) => {
                    const files = e.dataTransfer?.files;
                    if (!files || !files.length) return;
                    statusEl.textContent = `Memproses ${files.length} foto...`;
                    Promise.resolve(onFilesSelected(item.key, files, statusEl)).finally(() => {
                        meta.textContent = `${(item.count || 0) + files.length} foto tersimpan`;
                    });
                });

                input.addEventListener('change', (e) => {
                    const files = e.target.files;
                    if (!files || !files.length) return;
                    statusEl.textContent = `Memproses ${files.length} foto...`;
                    Promise.resolve(onFilesSelected(item.key, files, statusEl)).finally(() => {
                        input.value = '';
                    });
                });

                card.append(header, label);
                grid.appendChild(card);
            });
        }

        function renderCategoryBatchUploadBox() {
            const box = document.getElementById('category-batch-upload-box');
            const grid = document.getElementById('category-batch-upload-grid');
            if (!box || !grid) return;
            const showBox = isAdminLoggedIn && allAdminSectionsOpen;
            box.classList.toggle('hidden', !showBox);
            if (!showBox) return;

            syncUnifiedBatchSelectors();
            const catSel = document.getElementById('unified-batch-category-select');
            const subSel = document.getElementById('unified-batch-subcategory-select');
            const activeCat = catSel?.value || (currentGalleryFilter !== 'Semua' ? currentGalleryFilter : 'Arca & Patung');
            const subs = getSubCategoriesForCategory(activeCat);

            const items = [
                {
                    key: '__CATEGORY_ONLY__',
                    label: `${activeCat} (Umum)`,
                    count: galleryData.filter((i) => i.category === activeCat && !getItemSubCategory(i)).length
                },
                ...subs.map((sub) => ({
                    key: sub,
                    label: sub,
                    count: galleryData.filter((i) => i.category === activeCat && getItemSubCategory(i).toLowerCase() === sub.toLowerCase()).length
                }))
            ];

            renderBatchUploadCards({
                containerId: 'category-batch-upload-grid',
                items,
                scope: 'subcategory',
                onFilesSelected: async (targetKey, fileList) => {
                    if (!requireAdmin('upload batch')) return;
                    const chosenCat = catSel?.value || activeCat;
                    const chosenSub = targetKey === '__CATEGORY_ONLY__'
                        ? (subSel?.value && subSel.value !== '__NONE__' ? normalizeSubCategoryLabel(subSel.value) : '')
                        : normalizeSubCategoryLabel(targetKey);

                    const files = Array.from(fileList || []).filter((f) => String(f.type || '').startsWith('image/'));
                    if (!files.length) return;
                    for (let i = 0; i < files.length; i++) {
                        setBatchUploadProgress('category-batch-progress', i, files.length);
                        const file = files[i];
                        const title = file.name.replace(/\.[^/.]+$/, '').replace(/[-_]+/g, ' ').trim() || `${chosenCat} ${i + 1}`;
                        const image = await readCleanPhoto(file);
                        const newItem = {
                            id: `prod-batch-${Date.now()}-${i}`,
                            title,
                            category: chosenCat,
                            price: 'Hubungi admin',
                            material: materialsData[0]?.name || 'Batu Andesit Hitam',
                            description: chosenSub
                                ? `Karya ${chosenCat} sub-kategori ${chosenSub} hasil pahatan SAKA WATU GUNUNG.`
                                : `Karya kategori ${chosenCat} hasil pahatan SAKA WATU GUNUNG.`,
                            image
                        };
                        if (chosenSub) {
                            if (chosenCat === 'Arca & Patung') newItem.statueSubCategory = chosenSub;
                            else newItem.subCategory = chosenSub;
                        }
                        galleryData.unshift(newItem);
                    }
                    setBatchUploadProgress('category-batch-progress', files.length, files.length);
                    currentGalleryFilter = chosenCat;
                    currentStatueSubCategoryFilter = chosenSub || 'Semua';
                    renderCategoryNavigationAndFilters();
                    renderCategoryPageCards();
                    renderStatueSubCategoryNavAndBar();
                    renderGallery();
                    scheduleAutoSave(`Batch ${chosenCat}${chosenSub ? ' / ' + chosenSub : ''} tersimpan`);
                    showToast(`${files.length} foto ditambahkan ke ${chosenCat}${chosenSub ? ' • ' + chosenSub : ''}.`);
                }
            });
        }

        function tambahHalamanKategoriProduk(event) {
            event.preventDefault();
            if (!requireAdmin('menambah kategori')) return;
            const key = (document.getElementById('new-cat-key')?.value || '').replace(/\s+/g, ' ').trim();
            if (!key) return;
            const label = (document.getElementById('new-cat-label')?.value || '').trim() || key;
            const rawIcon = (document.getElementById('new-cat-icon')?.value || '').trim();
            const icon = /^fa-[a-z0-9-]+$/i.test(rawIcon) ? rawIcon : 'fa-layer-group';
            const desc = (document.getElementById('new-cat-desc')?.value || '').trim() || 'Halaman katalog produk batu kustom SAKA WATU GUNUNG.';
            const rate = Math.max(1000000, Number(document.getElementById('new-cat-rate')?.value) || 17000000);
            const existingIdx = customProductCategories.findIndex((c) => c.key.toLowerCase() === key.toLowerCase());
            if (existingIdx >= 0) customProductCategories[existingIdx] = { key, label, icon, desc };
            else customProductCategories.push({ key, label, icon, desc });
            customCategoryRates[key] = rate;
            hiddenProductCategories = hiddenProductCategories.filter((k) => k !== key);
            document.getElementById('admin-add-category-form')?.reset();
            renderCategoryNavigationAndFilters(); renderCategoryPageCards(); renderGallery();
            scheduleAutoSave(`Kategori "${label}" ditambahkan`);
            showToast(`Halaman kategori "${label}" berhasil ditambahkan.`);
        }

        function renderCategoryPageCards() {
            const grid = document.getElementById('category-page-cards-grid');
            const hiddenPanel = document.getElementById('admin-hidden-categories-panel');
            const hiddenList = document.getElementById('hidden-categories-list');
            const hiddenCount = document.getElementById('hidden-categories-count');
            const visibleCats = getVisibleCategories();

            if (grid) {
                grid.innerHTML = visibleCats.map((cat) => {
                    const count = galleryData.filter((i) => i.category === cat.key).length;
                    const isSelected = currentGalleryFilter === cat.key;
                    const bgUrl = categoryBackgrounds[cat.key] || '';
                    const bgLayerHtml = bgUrl
                        ? `<div class="swg-cat-card-bg" aria-hidden="true" style="background-image: linear-gradient(to top, rgba(12,10,9,0.72) 0%, rgba(12,10,9,0.22) 55%, rgba(12,10,9,0.12) 100%), url('${String(bgUrl).replace(/'/g, "%27")}');"></div>`
                        : `<div class="swg-cat-card-bg bg-gradient-to-br from-stone-800/40 via-stone-900/30 to-stone-950/60" aria-hidden="true"></div>`;
                    const delBtn = isAdminLoggedIn ? `<button type="button" data-hide-category="${escapeHtml(cat.key)}" class="px-2 py-1 rounded-lg bg-red-950/80 hover:bg-red-900 text-red-300 text-[10px] font-bold"><i class="fa-solid fa-trash"></i></button>` : '';
                    const adminBgControls = isAdminLoggedIn ? `
                        <div class="flex flex-wrap items-center justify-center gap-1.5 mt-2 pt-2 border-t border-stone-700/70 w-full relative z-10" onclick="event.stopPropagation()">
                            <label class="cursor-pointer px-2.5 py-1 rounded-lg bg-stoneCard/95 hover:bg-stone-800 text-goldLight border border-goldAccent/40 text-[10px] font-semibold transition flex items-center gap-1">
                                <i class="fa-solid fa-image"></i><span>Ganti BG</span>
                                <input type="file" accept="image/*" class="hidden" onchange="gantiBgKategori(event, '${escapeHtml(cat.key)}')">
                            </label>
                            ${bgUrl ? `<button type="button" onclick="resetBgKategori('${escapeHtml(cat.key)}')" class="px-2.5 py-1 rounded-lg bg-stoneCard/95 hover:bg-red-950/90 text-red-300 border border-red-700/50 text-[10px] font-semibold transition"><i class="fa-solid fa-rotate-left mr-1"></i>Reset BG</button>` : ''}
                        </div>
                    ` : '';
                    return `
                        <div data-category-filter="${escapeHtml(cat.key)}" class="group relative cursor-pointer min-h-[190px] sm:min-h-[210px] ${isSelected ? 'bg-stoneDark border-2 border-goldAccent' : 'bg-stoneDark/80 hover:bg-stoneDark border border-stone-800 hover:border-goldAccent/60'} rounded-2xl p-5 sm:p-6 pt-12 transition flex flex-col justify-center items-center text-center gap-3 overflow-hidden">
                            ${bgLayerHtml}
                            <div class="absolute top-3 right-3 flex items-center gap-1.5 z-10">
                                <span class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-stoneCard/95 text-goldLight border border-stone-700">${count} Karya</span>
                                ${delBtn}
                            </div>
                            <div class="flex flex-col items-center text-center space-y-2.5 relative z-10 w-full">
                                <h3 class="font-serif font-bold text-lg sm:text-xl leading-snug tracking-wide text-stone-100 break-words px-1 drop-shadow-[0_2px_6px_rgba(0,0,0,0.95)]">${escapeHtml(cat.label)}</h3>
                                <p class="text-xs text-stone-200 leading-relaxed drop-shadow-[0_1px_4px_rgba(0,0,0,0.95)]">${escapeHtml(cat.desc)}</p>
                            </div>
                            <span class="text-xs font-bold text-goldLight mt-1 relative z-10">Lihat Koleksi <i class="fa-solid fa-arrow-right text-[11px] ml-1"></i></span>
                            ${adminBgControls}
                        </div>
                    `;
                }).join('');
            }
            if (hiddenPanel && hiddenList) {
                const showRecovery = isAdminLoggedIn && hiddenProductCategories.length > 0;
                hiddenPanel.classList.toggle('hidden', !showRecovery);
                if (hiddenCount) hiddenCount.textContent = `${hiddenProductCategories.length} Kategori`;
                hiddenList.innerHTML = hiddenProductCategories.map((key) => {
                    const meta = [...PRODUCT_CATEGORIES, ...customProductCategories].find((c) => c.key === key);
                    return `<button type="button" onclick="pulihkanHalamanKategoriProduk('${escapeHtml(key)}')" class="px-3 py-1.5 rounded-xl bg-stoneCard hover:bg-goldAccent hover:text-stone-950 text-goldLight border border-goldAccent/40 text-xs font-bold transition"><i class="fa-solid fa-rotate-left mr-1.5"></i>Pulihkan ${escapeHtml(meta ? meta.label : key)}</button>`;
                }).join('');
            }
        }

        function hapusHalamanKategoriProduk(categoryKey) {
            if (!requireAdmin('menyembunyikan kategori')) return;
            if (!hiddenProductCategories.includes(categoryKey)) hiddenProductCategories.push(categoryKey);
            if (currentGalleryFilter === categoryKey) { currentGalleryFilter = 'Semua'; currentStatueSubCategoryFilter = 'Semua'; }
            renderCategoryNavigationAndFilters(); renderCategoryPageCards(); renderStatueSubCategoryNavAndBar(); renderGallery();
            scheduleAutoSave('Halaman kategori disembunyikan');
        }

        function pulihkanHalamanKategoriProduk(categoryKey) {
            if (!requireAdmin('memulihkan kategori')) return;
            hiddenProductCategories = hiddenProductCategories.filter((k) => k !== categoryKey);
            renderCategoryNavigationAndFilters(); renderCategoryPageCards(); renderStatueSubCategoryNavAndBar(); renderGallery();
            scheduleAutoSave('Halaman kategori dipulihkan');
        }

        async function gantiBgKategori(event, categoryKey) {
            if (!requireAdmin('mengganti BG kategori')) return;
            const file = event.target?.files?.[0];
            if (!file) return;
            try {
                categoryBackgrounds[categoryKey] = await readCleanPhoto(file);
                renderCategoryPageCards();
                scheduleAutoSave(`BG "${categoryKey}" diperbarui`);
                showToast(`Latar belakang kategori "${categoryKey}" diperbarui.`);
            } catch (e) { showToast('Gagal memuat gambar latar.', true); }
            finally { if (event.target) event.target.value = ''; }
        }

        function resetBgKategori(categoryKey) {
            if (!requireAdmin('mereset BG kategori')) return;
            delete categoryBackgrounds[categoryKey];
            renderCategoryPageCards();
            scheduleAutoSave(`BG "${categoryKey}" direset`);
        }

        function renderStatueSubCategoryNavAndBar() {
            const isAllMode = currentGalleryFilter === 'Semua';
            const allSubs = isAllMode ? [] : getSubCategoriesForCategory(currentGalleryFilter);
            const pillsBox = document.getElementById('statue-subcategory-pills');
            const subcatBar = document.getElementById('statue-subcategory-bar');
            const kickerEl = document.getElementById('subcat-bar-kicker');
            const titleEl = document.getElementById('subcat-bar-title');
            const activeInfo = document.getElementById('statue-subcat-active-info');
            const adminBox = document.getElementById('statue-subcat-admin-box');
            const delSubBtn = document.getElementById('btn-delete-active-subcat-items');
            const delSubLabel = document.getElementById('btn-delete-active-subcat-label');

            const shouldShowBar = !isAllMode && (allSubs.length > 0 || (isAdminLoggedIn && allAdminSectionsOpen));
            if (subcatBar) subcatBar.classList.toggle('hidden', !shouldShowBar);
            if (kickerEl) kickerEl.textContent = `Kategori: ${currentGalleryFilter}`;
            if (titleEl) titleEl.textContent = currentGalleryFilter === 'Arca & Patung' ? 'Aneka Jenis Patung & Sub-Kategori' : `Sub-Kategori ${currentGalleryFilter}`;
            if (adminBox) adminBox.classList.toggle('hidden', !(isAdminLoggedIn && allAdminSectionsOpen && !isAllMode));

            if (delSubBtn) {
                const isSpecificSub = isAdminLoggedIn && allAdminSectionsOpen && !isAllMode && currentStatueSubCategoryFilter !== 'Semua';
                delSubBtn.classList.toggle('hidden', !isSpecificSub);
                if (isSpecificSub && delSubLabel) {
                    const subNorm = normalizeSubCategoryLabel(currentStatueSubCategoryFilter).toLowerCase();
                    const subCount = galleryData.filter((i) => i.category === currentGalleryFilter && getItemSubCategory(i).toLowerCase() === subNorm).length;
                    delSubLabel.textContent = `Hapus Semua Isi "${currentStatueSubCategoryFilter}" (${subCount})`;
                }
            }
            if (activeInfo) activeInfo.textContent = currentStatueSubCategoryFilter === 'Semua' ? `Menampilkan semua sub-kategori ${currentGalleryFilter}` : `Sub-kategori aktif: ${currentStatueSubCategoryFilter}`;

            if (pillsBox) {
                const allActive = currentStatueSubCategoryFilter === 'Semua';
                const allHtml = `<button type="button" data-subcat-encoded="${encodeURIComponent('Semua')}" class="px-3.5 py-1.5 rounded-xl text-xs ${allActive ? 'font-bold bg-goldAccent text-stone-950' : 'font-semibold bg-stoneDark text-stone-300 border border-stone-700'} transition">Semua Sub-Kategori</button>`;
                const subHtml = allSubs.map((sub) => {
                    const isActive = currentStatueSubCategoryFilter.toLowerCase() === sub.toLowerCase();
                    return `<button type="button" data-subcat-encoded="${encodeURIComponent(sub)}" class="px-3.5 py-1.5 rounded-xl text-xs ${isActive ? 'font-bold bg-goldAccent text-stone-950' : 'font-semibold bg-stoneDark text-stone-300 hover:text-goldLight border border-stone-700'} transition">${escapeHtml(sub)}</button>`;
                }).join('');
                pillsBox.innerHTML = allHtml + subHtml;
            }
            syncSubCategoryAdminControls();
            syncBulkDeleteActionVisibility();
            renderCategoryBatchUploadBox();
        }

        function syncBulkDeleteActionVisibility() {
            const showPanels = isAdminLoggedIn && allAdminSectionsOpen;
            const box = document.getElementById('admin-category-bulk-actions');
            const hint = document.getElementById('admin-category-bulk-hint');
            const delCatBtn = document.getElementById('btn-delete-active-category-items');
            const delCatLabel = document.getElementById('btn-delete-active-category-label');
            const toolbarBtn = document.getElementById('toolbar-delete-category-items-btn');
            const toolbarLabel = document.getElementById('toolbar-delete-category-label');
            const undoBtn = document.getElementById('btn-undo-gallery-batch');
            const undoLabel = document.getElementById('btn-undo-gallery-label');

            if (box) box.classList.toggle('hidden', !showPanels);
            if (toolbarBtn) toolbarBtn.classList.toggle('hidden', !showPanels);

            const isAll = currentGalleryFilter === 'Semua';
            const catCount = isAll ? galleryData.filter((i) => !hiddenProductCategories.includes(i.category)).length : galleryData.filter((i) => i.category === currentGalleryFilter).length;
            const catText = isAll ? `Hapus Semua Isi Katalog (${catCount})` : `Hapus Semua Isi "${currentGalleryFilter}" (${catCount})`;
            if (delCatBtn) delCatBtn.disabled = catCount === 0;
            if (delCatLabel) delCatLabel.textContent = catText;
            if (toolbarLabel) toolbarLabel.textContent = catText;
            if (hint) hint.textContent = isAll ? `Menampilkan semua kategori aktif (${catCount} produk).` : `Kategori aktif: ${currentGalleryFilter} (${catCount} produk).`;
            if (undoBtn) {
                const hasSnapshot = showPanels && Boolean(lastDeletedGalleryBatch?.items?.length);
                undoBtn.classList.toggle('hidden', !hasSnapshot);
                if (hasSnapshot && undoLabel) undoLabel.textContent = `Undo (${lastDeletedGalleryBatch.items.length})`;
            }
        }

        function tutupModalHapusMassal() {
            pendingBulkDeleteAction = null;
            const modal = document.getElementById('bulk-delete-modal');
            modal?.classList.add('hidden');
            modal?.classList.remove('flex');
        }

        function bukaModalHapusMassal(config) {
            if (!requireAdmin('hapus massal')) return;
            pendingBulkDeleteAction = config;
            document.getElementById('bulk-delete-title').textContent = config.title;
            document.getElementById('bulk-delete-desc').textContent = config.desc;
            document.getElementById('bulk-delete-count').textContent = `${config.count} item`;
            const modal = document.getElementById('bulk-delete-modal');
            modal?.classList.remove('hidden');
            modal?.classList.add('flex');
        }

        function mintaKonfirmasiHapusSemuaKategori() {
            if (!requireAdmin('hapus kategori')) return;
            const isAll = currentGalleryFilter === 'Semua';
            const targets = isAll ? galleryData.filter((i) => !hiddenProductCategories.includes(i.category)) : galleryData.filter((i) => i.category === currentGalleryFilter);
            if (!targets.length) return showToast('Tidak ada produk untuk dihapus.', true);
            bukaModalHapusMassal({ type: isAll ? 'all' : 'category', category: currentGalleryFilter, count: targets.length, title: isAll ? 'Hapus Semua Isi Seluruh Kategori' : `Hapus Semua Isi "${currentGalleryFilter}"`, desc: `Anda akan menghapus ${targets.length} produk. Halaman kategori tetap ada.` });
        }

        function mintaKonfirmasiHapusSemuaSubKategori() {
            if (!requireAdmin('hapus sub-kategori')) return;
            const subNorm = normalizeSubCategoryLabel(currentStatueSubCategoryFilter);
            const targets = galleryData.filter((i) => i.category === 'Arca & Patung' && inferStatueSubCategoryFromItem(i).toLowerCase() === subNorm.toLowerCase());
            if (!targets.length) return showToast('Tidak ada produk pada sub-kategori ini.', true);
            bukaModalHapusMassal({ type: 'subcategory', category: 'Arca & Patung', subCategory: subNorm, count: targets.length, title: `Hapus Semua Isi "${subNorm}"`, desc: `Anda akan menghapus ${targets.length} produk pada sub-kategori "${subNorm}".` });
        }

        function eksekusiHapusMassal() {
            if (!requireAdmin('hapus massal') || !pendingBulkDeleteAction) return;
            const action = pendingBulkDeleteAction;
            let removed = [];
            if (action.type === 'all') {
                removed = galleryData.filter((i) => !hiddenProductCategories.includes(i.category));
                galleryData = galleryData.filter((i) => hiddenProductCategories.includes(i.category));
            } else if (action.type === 'category') {
                removed = galleryData.filter((i) => i.category === action.category);
                galleryData = galleryData.filter((i) => i.category !== action.category);
            } else if (action.type === 'subcategory') {
                const subLower = normalizeSubCategoryLabel(action.subCategory).toLowerCase();
                const catKey = action.category || currentGalleryFilter;
                removed = galleryData.filter((i) => i.category === catKey && getItemSubCategory(i).toLowerCase() === subLower);
                galleryData = galleryData.filter((i) => !(i.category === catKey && getItemSubCategory(i).toLowerCase() === subLower));
            }
            if (removed.length) lastDeletedGalleryBatch = { label: 'batch', items: removed.map((x) => ({ ...x })), timestamp: Date.now() };
            tutupModalHapusMassal();
            tutupModalEditProduk();
            renderCategoryNavigationAndFilters(); renderCategoryPageCards(); renderStatueSubCategoryNavAndBar(); renderGallery();
            scheduleAutoSave(`Hapus ${removed.length} item`);
            showToast(`${removed.length} produk dihapus.`);
        }

        function pulihkanSnapshotTerhapus() {
            if (!requireAdmin('undo hapus') || !lastDeletedGalleryBatch?.items?.length) return;
            const existingIds = new Set(galleryData.map((g) => g.id));
            lastDeletedGalleryBatch.items.forEach((item) => { if (!existingIds.has(item.id)) galleryData.unshift({ ...item }); });
            lastDeletedGalleryBatch = null;
            renderCategoryNavigationAndFilters(); renderCategoryPageCards(); renderStatueSubCategoryNavAndBar(); renderGallery();
            scheduleAutoSave('Undo hapus berhasil');
        }

        function renderStatueSubCategoryBatchUploadBox() {
            const box = document.getElementById('statue-subcategory-batch-upload-box');
            const grid = document.getElementById('statue-subcategory-batch-grid');
            if (!box || !grid) return;
            const showBox = isAdminLoggedIn && allAdminSectionsOpen && currentGalleryFilter !== 'Semua';
            box.classList.toggle('hidden', !showBox);
            if (!showBox) return;

            const activeCat = currentGalleryFilter;
            const items = getSubCategoriesForCategory(activeCat).map((sub) => ({
                key: sub,
                label: sub,
                count: galleryData.filter((i) => i.category === activeCat && getItemSubCategory(i).toLowerCase() === sub.toLowerCase()).length
            }));

            renderBatchUploadCards({
                containerId: 'statue-subcategory-batch-grid',
                items,
                scope: 'subcategory',
                onFilesSelected: async (subKey, fileList) => {
                    if (!requireAdmin('upload batch sub-kategori')) return;
                    const subCat = normalizeSubCategoryLabel(subKey);
                    const files = Array.from(fileList || []).filter((f) => String(f.type || '').startsWith('image/'));
                    if (!files.length) return;
                    for (let i = 0; i < files.length; i++) {
                        setBatchUploadProgress('statue-subcat-batch-progress', i, files.length);
                        const file = files[i];
                        const title = file.name.replace(/\.[^/.]+$/, '').replace(/[-_]+/g, ' ').trim() || `${subCat} ${i + 1}`;
                        const image = await readCleanPhoto(file);
                        const newItem = {
                            id: `prod-sub-${Date.now()}-${i}`, title, category: activeCat,
                            price: 'Hubungi admin', material: materialsData[0]?.name || 'Batu Andesit Hitam',
                            description: `Karya ${activeCat} sub-kategori ${subCat} hasil pahatan SAKA WATU GUNUNG.`, image
                        };
                        if (activeCat === 'Arca & Patung') newItem.statueSubCategory = subCat;
                        else newItem.subCategory = subCat;
                        galleryData.unshift(newItem);
                    }
                    setBatchUploadProgress('statue-subcat-batch-progress', files.length, files.length);
                    currentStatueSubCategoryFilter = subCat;
                    renderCategoryNavigationAndFilters(); renderStatueSubCategoryNavAndBar(); renderCategoryPageCards(); renderGallery();
                    scheduleAutoSave(`Batch ${subCat} tersimpan`);
                    showToast(`${files.length} foto ditambahkan ke sub-kategori ${subCat}.`);
                }
            });
        }

        function pilihSubKategoriPatung(subName, shouldScroll = false) {
            if (currentGalleryFilter === 'Semua') currentGalleryFilter = 'Arca & Patung';
            currentStatueSubCategoryFilter = normalizeSubCategoryLabel(subName);
            ensureGalleryVisible();
            renderCategoryNavigationAndFilters(); renderStatueSubCategoryNavAndBar(); renderCategoryPageCards(); renderGallery();
            if (shouldScroll) document.getElementById('statue-subcategory-bar')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function pilihKategoriDariHalamanKategori(categoryKey) {
            currentGalleryFilter = categoryKey || 'Semua';
            currentStatueSubCategoryFilter = 'Semua';
            ensureGalleryVisible();
            renderCategoryNavigationAndFilters(); renderStatueSubCategoryNavAndBar(); renderCategoryPageCards(); renderGallery();
            const target = currentGalleryFilter !== 'Semua' ? (document.getElementById('statue-subcategory-bar') || document.getElementById('gallery-grid')) : document.getElementById('gallery-grid');
            target?.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function bukaHalamanKategoriProduk(categoryKey = 'Semua', scroll = true) {
            const page = document.getElementById('kategori-produk-page');
            page?.classList.remove('hidden');
            pilihKategoriDariHalamanKategori(categoryKey);
            if (scroll) page?.scrollIntoView({ behavior: 'smooth' });
        }

        function tutupHalamanKategoriProduk() {
            document.getElementById('kategori-produk-page')?.classList.add('hidden');
        }

        function tambahJenisPatungKustom() {
            if (!requireAdmin('menambah sub-kategori')) return;
            const input = document.getElementById('new-statue-subcat-input');
            const val = normalizeSubCategoryLabel(input?.value || '');
            if (!val || val === 'Semua') return;
            const activeCat = currentGalleryFilter === 'Semua' ? 'Arca & Patung' : currentGalleryFilter;
            if (activeCat === 'Arca & Patung') {
                if (!DEFAULT_STATUE_SUBCATEGORIES.includes(val) && !customStatueSubCategories.includes(val)) {
                    customStatueSubCategories.push(val);
                }
            } else {
                if (!Array.isArray(customCategorySubCategories[activeCat])) customCategorySubCategories[activeCat] = [];
                if (!customCategorySubCategories[activeCat].includes(val)) {
                    customCategorySubCategories[activeCat].push(val);
                }
            }
            if (input) input.value = '';
            currentGalleryFilter = activeCat;
            pilihSubKategoriPatung(val, true);
            scheduleAutoSave('Sub-kategori ditambahkan');
        }

        function renderGallery() {
            const grid = document.getElementById('gallery-grid');
            if (!grid) return;
            ensureGalleryVisible();
            const activeSubNorm = normalizeSubCategoryLabel(currentStatueSubCategoryFilter).toLowerCase();
            const filtered = galleryData.filter((item) => {
                if (hiddenProductCategories.includes(item.category)) return false;
                if (currentGalleryFilter !== 'Semua' && item.category !== currentGalleryFilter) return false;
                if (currentGalleryFilter !== 'Semua' && activeSubNorm !== 'semua') {
                    return getItemSubCategory(item).toLowerCase() === activeSubNorm;
                }
                return true;
            });

            if (!filtered.length) {
                const label = currentStatueSubCategoryFilter !== 'Semua' ? currentStatueSubCategoryFilter : currentGalleryFilter;
                grid.innerHTML = `<article class="col-span-full bg-stoneCard border border-stone-800 rounded-3xl p-8 text-center space-y-3"><h3 class="font-serif text-xl font-bold text-stone-100">Belum ada karya pada "${escapeHtml(label)}"</h3><button type="button" onclick="pilihKategoriDariHalamanKategori('Semua')" class="px-4 py-2 rounded-xl bg-goldAccent text-stone-950 font-bold text-xs">Lihat Semua Produk</button></article>`;
                return;
            }

            grid.innerHTML = filtered.map((item) => {
                const adminActions = isAdminLoggedIn
                    ? `<div class="absolute top-3 right-3 z-20 flex items-center gap-1.5">
                            <button type="button" onclick="event.stopPropagation(); bukaModalEditProduk('${escapeHtml(item.id)}')" title="Edit Produk" class="bg-stoneCard/95 hover:bg-amber-600 text-goldLight hover:text-stone-950 border border-goldAccent/50 text-[10px] font-bold px-2.5 py-1 rounded-full shadow-lg transition"><i class="fa-solid fa-pen-to-square"></i></button>
                            <button type="button" onclick="event.stopPropagation(); hapusItemGaleri('${escapeHtml(item.id)}')" title="Hapus Produk" class="bg-red-950/95 hover:bg-red-800 text-red-200 border border-red-700/60 text-[10px] font-bold px-2.5 py-1 rounded-full shadow-lg transition"><i class="fa-solid fa-trash"></i></button>
                       </div>`
                    : '';

                return `
                    <article onclick="bukaModalDetailProduk('${escapeHtml(item.id)}')" class="cursor-pointer group relative bg-stoneCard border border-stone-800 hover:border-goldAccent/60 rounded-3xl overflow-hidden shadow-xl transition flex flex-col">
                        ${adminActions}
                        <div class="swg-media-shield aspect-[4/3] bg-stoneDark overflow-hidden">
                            <img src="${escapeHtml(item.image || 'https://placehold.co/800x600/1c1917/d97706?text=Karya+Batu')}" alt="Foto Produk" class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                        </div>
                    </article>
                `;
            }).join('');
        }

        function hapusItemGaleri(id) {
            if (!requireAdmin('menghapus produk katalog')) return;
            const target = galleryData.find((g) => g.id === id);
            if (!target) return;
            lastDeletedGalleryBatch = { label: 'single', items: [{ ...target }], timestamp: Date.now() };
            galleryData = galleryData.filter((g) => g.id !== id);
            renderCategoryNavigationAndFilters();
            renderCategoryPageCards();
            renderStatueSubCategoryNavAndBar();
            renderGallery();
            scheduleAutoSave('Produk katalog dihapus');
            showToast('Produk katalog berhasil dihapus.');
        }

        function bukaModalDetailProduk(id) {
            const item = galleryData.find((g) => g.id === id);
            const modal = document.getElementById('product-detail-modal');
            if (!item || !modal) return;

            const catEl = document.getElementById('pdm-category');
            const imgEl = document.getElementById('pdm-image');
            const editBtn = document.getElementById('pdm-admin-edit-btn');

            if (catEl) catEl.textContent = item.category || 'Koleksi Produk';
            if (imgEl) {
                imgEl.src = item.image || 'https://placehold.co/800x600/1c1917/d97706?text=Karya+Batu';
                window.resetProductModalZoom?.();
            }
            if (editBtn) {
                editBtn.classList.toggle('hidden', !isAdminLoggedIn);
                editBtn.classList.toggle('inline-flex', isAdminLoggedIn);
                editBtn.onclick = () => { tutupModalDetailProduk(); bukaModalEditProduk(item.id); };
            }

            const msg = `Halo Admin Saka Watu Gunung, saya tertarik dengan produk kategori ${item.category} dan ingin konsultasi pemesanan custom.`;
            document.getElementById('pdm-order-btn').onclick = () => {
                tutupModalDetailProduk();
                const custType = document.getElementById('cust-type');
                if (custType && [...custType.options].some((o) => o.value === item.category)) {
                    custType.value = item.category;
                    updateCalculator();
                }
                document.getElementById('kalkulator')?.scrollIntoView({ behavior: 'smooth' });
            };
            document.getElementById('pdm-wa-btn').onclick = () => window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank', 'noopener');
            document.getElementById('pdm-email-btn').onclick = () => { window.location.href = `mailto:${EMAIL_TO}?subject=${encodeURIComponent('Konsultasi Produk ' + item.category)}&body=${encodeURIComponent(msg)}`; };

            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function tutupModalDetailProduk() {
            window.resetProductModalZoom?.();
            const modal = document.getElementById('product-detail-modal');
            modal?.classList.add('hidden');
            modal?.classList.remove('flex');
        }

        function initDetailImageZoom() {
            const ZOOM_LEVELS = [1, 1.8, 2.6, 3.4];
            const modal = document.getElementById('product-detail-modal');
            const container = modal?.querySelector('.swg-zoom-container');
            const img = document.getElementById('pdm-image');
            const badge = container?.querySelector('.swg-zoom-badge');
            if (!modal || !container || !img) return;

            let zoomIndex = 0;
            let originX = 50;
            let originY = 50;

            function applyZoom() {
                const scale = ZOOM_LEVELS[zoomIndex] || 1;
                img.style.transformOrigin = `${originX}% ${originY}%`;
                img.style.transform = scale > 1 ? `scale(${scale})` : 'scale(1)';
                container.classList.toggle('is-max-zoom', zoomIndex === ZOOM_LEVELS.length - 1);

                if (badge) {
                    badge.textContent = scale > 1 ? `${scale}x • Klik lagi` : '1x';
                    badge.classList.toggle('is-visible', scale > 1);
                }
            }

            function updateOriginFromClientPoint(clientX, clientY) {
                const rect = container.getBoundingClientRect();
                if (!rect.width || !rect.height) return;
                const x = ((clientX - rect.left) / rect.width) * 100;
                const y = ((clientY - rect.top) / rect.height) * 100;
                originX = Math.max(0, Math.min(100, x));
                originY = Math.max(0, Math.min(100, y));
            }

            function resetZoom() {
                zoomIndex = 0;
                originX = 50;
                originY = 50;
                applyZoom();
            }

            container.addEventListener('click', (e) => {
                if (e.button !== 0) return;
                updateOriginFromClientPoint(e.clientX, e.clientY);
                zoomIndex = (zoomIndex + 1) % ZOOM_LEVELS.length;
                applyZoom();
            });

            container.addEventListener('mousemove', (e) => {
                if (zoomIndex === 0) return;
                updateOriginFromClientPoint(e.clientX, e.clientY);
                applyZoom();
            });

            container.addEventListener('touchmove', (e) => {
                if (zoomIndex === 0 || !e.touches?.length) return;
                updateOriginFromClientPoint(e.touches[0].clientX, e.touches[0].clientY);
                applyZoom();
            }, { passive: true });

            container.addEventListener('mouseleave', () => {
                if (zoomIndex === 0 && badge) badge.classList.remove('is-visible');
            });

            const observer = new MutationObserver(() => {
                if (modal.classList.contains('hidden')) resetZoom();
            });
            observer.observe(modal, { attributes: true, attributeFilter: ['class'] });

            img.addEventListener('load', resetZoom);
            window.resetProductModalZoom = resetZoom;
        }

        // Edit Product Modal (Admin)
        function populateEditMaterialSelect(selectedVal) {
            const sel = document.getElementById('edit-prod-material-select');
            if (!sel) return;
            sel.innerHTML = materialsData.map((m) => `<option value="${escapeHtml(m.name)}">${escapeHtml(m.name)}</option>`).join('') + `<option value="__manual__">-- Isi Manual --</option>`;
            if ([...sel.options].some((o) => o.value === selectedVal)) sel.value = selectedVal;
            else sel.value = '__manual__';
        }

        function onChangeEditProdMaterialSelect() {
            const sel = document.getElementById('edit-prod-material-select');
            const man = document.getElementById('edit-prod-material-manual');
            if (sel && man && sel.value !== '__manual__') man.value = '';
        }

        function onInputEditProdMaterialManual() {
            const sel = document.getElementById('edit-prod-material-select');
            const man = document.getElementById('edit-prod-material-manual');
            if (sel && man && man.value.trim()) sel.value = '__manual__';
        }

        function bukaModalEditProduk(id) {
            if (!requireAdmin('mengedit produk')) return;
            const item = galleryData.find((g) => g.id === id);
            if (!item) return;
            document.getElementById('edit-prod-id').value = item.id;
            document.getElementById('edit-prod-title').value = item.title || '';
            document.getElementById('edit-prod-desc').value = item.description || '';
            populateEditMaterialSelect(item.material || '');
            const man = document.getElementById('edit-prod-material-manual');
            if (man) man.value = materialsData.some((m) => m.name === item.material) ? '' : (item.material || '');
            updateParagraphCount('edit-prod-desc', 'edit-prod-desc-count');
            const modal = document.getElementById('admin-edit-product-modal');
            modal?.classList.remove('hidden');
            modal?.classList.add('flex');
        }

        function tutupModalEditProduk() {
            const modal = document.getElementById('admin-edit-product-modal');
            modal?.classList.add('hidden');
            modal?.classList.remove('flex');
        }

        function simpanEditProduk(event) {
            event.preventDefault();
            if (!requireAdmin('menyimpan perubahan produk')) return;
            const id = document.getElementById('edit-prod-id').value;
            const title = document.getElementById('edit-prod-title').value.trim();
            const desc = document.getElementById('edit-prod-desc').value.trim();
            const selVal = document.getElementById('edit-prod-material-select').value;
            const manVal = document.getElementById('edit-prod-material-manual').value.trim();
            const material = manVal || (selVal !== '__manual__' ? selVal : 'Batu Andesit Hitam');
            galleryData = galleryData.map((g) => (g.id === id ? { ...g, title, description: desc, material } : g));
            tutupModalEditProduk();
            renderGallery();
            scheduleAutoSave('Produk diperbarui');
            showToast('Perubahan produk berhasil disimpan.');
        }

        // Portfolio Section
        function renderPortfolioFiltersAndSelect() {
            const filtersEl = document.getElementById('swgPfFilters');
            const selectEl = document.getElementById('pf-category-input');
            const adminList = document.getElementById('admin-portfolio-filter-list');
            const dynamicNav = document.getElementById('desktop-portfolio-dynamic-list');

            if (filtersEl) {
                const allBtn = `<button type="button" onclick="setPortfolioFilter('all')" class="swg-pf-chip ${activePortfolioFilter === 'all' ? 'is-active' : ''}">Semua</button>`;
                const chips = portfolioFilters.map((f) => `<button type="button" onclick="setPortfolioFilter('${escapeHtml(f.value)}')" class="swg-pf-chip ${activePortfolioFilter === f.value ? 'is-active' : ''}">${escapeHtml(f.label)}</button>`).join('');
                filtersEl.innerHTML = allBtn + chips;
            }
            if (selectEl) {
                const cats = portfolioFilters.filter((f) => f.type === 'category');
                selectEl.innerHTML = cats.map((c) => `<option value="${escapeHtml(c.value)}">${escapeHtml(c.label)}</option>`).join('');
            }
            if (adminList) {
                adminList.innerHTML = portfolioFilters.map((f) => `
                    <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-stoneDark border border-stone-700 text-stone-200 text-[11px]">
                        <span>${escapeHtml(f.label)} <em class="text-stone-400">(${f.type})</em></span>
                        <button type="button" onclick="hapusFilterPortofolio('${escapeHtml(f.value)}')" class="text-red-400 hover:text-red-300"><i class="fa-solid fa-xmark"></i></button>
                    </span>
                `).join('');
            }
            if (dynamicNav) {
                dynamicNav.innerHTML = portfolioFilters.map((f) => `<a href="#portofolio-produk" onclick="setPortfolioFilter('${escapeHtml(f.value)}')" class="flex items-center space-x-3 px-4 py-2 rounded-xl text-xs font-medium text-stone-200 hover:bg-stone-800 hover:text-goldLight"><i class="fa-solid fa-tag text-goldAccent w-4"></i><span>${escapeHtml(f.label)}</span></a>`).join('');
            }
        }

        function setPortfolioFilter(val) {
            activePortfolioFilter = val || 'all';
            renderPortfolioFiltersAndSelect();
            renderPortfolioGrid();
        }

        function tambahFilterPortofolio(event) {
            event.preventDefault();
            if (!requireAdmin('menambah filter portofolio')) return;
            const label = (document.getElementById('pf-new-filter-label')?.value || '').trim();
            const type = document.getElementById('pf-new-filter-type')?.value || 'category';
            if (!label) return;
            const value = label.toLowerCase().replace(/[^a-z0-9]+/g, '-');
            if (!portfolioFilters.some((f) => f.value === value)) portfolioFilters.push({ value, label, type });
            document.getElementById('admin-portfolio-filter-form')?.reset();
            renderPortfolioFiltersAndSelect();
            scheduleAutoSave('Filter portofolio ditambahkan');
        }

        function hapusFilterPortofolio(value) {
            if (!requireAdmin('menghapus filter portofolio')) return;
            portfolioFilters = portfolioFilters.filter((f) => f.value !== value);
            if (activePortfolioFilter === value) activePortfolioFilter = 'all';
            renderPortfolioFiltersAndSelect(); renderPortfolioGrid();
            scheduleAutoSave('Filter portofolio dihapus');
        }

        function renderPortfolioGrid() {
            const grid = document.getElementById('swgPfGrid');
            if (!grid) return;
            const list = portfolioData.filter((item) => {
                if (activePortfolioFilter === 'all') return true;
                return item.year === activePortfolioFilter || item.category === activePortfolioFilter;
            });
            grid.innerHTML = list.map((item) => {
                let thumbMedia = '';
                if (item.videoUrl) thumbMedia = `<div class="swg-media-shield absolute inset-0 opacity-85 bg-stone-950">${renderVideoEmbedHtml(item.videoUrl, 'object-contain')}</div>`;
                else if (item.photo) thumbMedia = `<div class="swg-media-shield absolute inset-0 opacity-55"><img src="${escapeHtml(item.photo)}" alt="${escapeHtml(item.title)}" class="w-full h-full object-cover"></div>`;

                const adminActions = isAdminLoggedIn
                    ? `<div class="flex gap-1.5" onclick="event.stopPropagation()">
                            <button type="button" onclick="mulaiEditPortofolio('${escapeHtml(item.id)}')" class="px-2.5 py-1 rounded-lg bg-stoneDark text-goldLight border border-goldAccent/40 text-[11px] font-semibold">Edit</button>
                            <button type="button" onclick="hapusPortofolio('${escapeHtml(item.id)}')" class="px-2.5 py-1 rounded-lg bg-red-950/90 text-red-200 border border-red-700/60 text-[11px] font-semibold">Hapus</button>
                       </div>`
                    : '';

                return `
                    <article class="swg-pf-card">
                        <div class="swg-pf-thumb">
                            ${thumbMedia}
                            <span class="swg-pf-badge relative z-10">${escapeHtml(item.badge || `${item.year} • Selesai`)}</span>
                            <span class="swg-pf-thumb-label relative z-10">${escapeHtml(item.thumbText || item.title)}</span>
                        </div>
                        <div class="swg-pf-body">
                            <p class="swg-pf-loc"><i class="fa-solid fa-location-dot mr-1"></i>${escapeHtml(item.location)}</p>
                            <h3>${escapeHtml(item.title)}</h3>
                            <div class="swg-pf-desc">${formatParagraphsHtml(item.summary)}</div>
                            <div class="swg-pf-footer">
                                <button type="button" onclick="bukaModalPortofolio('${escapeHtml(item.id)}')" class="swg-pf-btn-sm">Lihat Detail</button>
                                ${adminActions}
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        }

        function bukaModalPortofolio(id) {
            const item = portfolioData.find((p) => p.id === id);
            const modal = document.getElementById('swgPfModal');
            if (!item || !modal) return;
            document.getElementById('swgPfModalMeta').textContent = item.badge || `${item.year} • Proyek Klien`;
            document.getElementById('swgPfModalTitle').textContent = item.title;
            document.getElementById('swgPfModalLoc').textContent = item.location;
            document.getElementById('swgPfModalDesc').innerHTML = formatParagraphsHtml(item.summary);
            const specsEl = document.getElementById('swgPfModalSpecs');
            specsEl.innerHTML = (item.specs || []).map((s) => `<li>${escapeHtml(s)}</li>`).join('');
            const mediaBox = document.getElementById('swgPfModalMedia');
            if (item.videoUrl) {
                mediaBox.innerHTML = renderVideoEmbedHtml(item.videoUrl, 'object-contain');
                mediaBox.classList.remove('hidden');
            } else if (item.photo) {
                mediaBox.innerHTML = `<img src="${escapeHtml(item.photo)}" alt="${escapeHtml(item.title)}" class="w-full h-full object-cover">`;
                mediaBox.classList.remove('hidden');
            } else {
                mediaBox.innerHTML = '';
                mediaBox.classList.add('hidden');
            }
            const msg = `Halo Admin Saka Watu Gunung, saya tertarik dengan proyek serupa "${item.title}" (${item.location}).`;
            document.getElementById('swgPfWaLink').href = `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`;
            document.getElementById('swgPfEmailLink').href = `mailto:${EMAIL_TO}?subject=${encodeURIComponent('Konsultasi Proyek: ' + item.title)}&body=${encodeURIComponent(msg)}`;
            modal.hidden = false;
        }

        function resetFormPortofolio() {
            pendingPortfolioMedia = { photo: '', video: '' };
            document.getElementById('admin-portfolio-form')?.reset();
            const idEl = document.getElementById('pf-edit-id');
            if (idEl) idEl.value = '';
            const badge = document.getElementById('admin-portfolio-mode-badge');
            if (badge) badge.textContent = 'Mode: Tambah Proyek Baru';
            const hint = document.getElementById('pf-media-hint');
            if (hint) hint.textContent = 'Belum ada media baru dipilih.';
            updateParagraphCount('pf-summary-input', 'portfolio-summary-paragraph-count');
        }

        async function handlePortfolioMediaUpload(event, mediaType) {
            if (!requireAdmin('unggah media portofolio')) return;
            const file = event.target?.files?.[0];
            if (!file) return;
            try {
                const dataUrl = mediaType === 'photo' ? await readCleanPhoto(file) : await readFileAsDataUrl(file);
                pendingPortfolioMedia[mediaType] = dataUrl;
                document.getElementById(`pf-${mediaType}-url-input`).value = '';
                document.getElementById('pf-media-hint').textContent = `${mediaType === 'photo' ? 'Foto' : 'Video'} siap disimpan: ${file.name}`;
            } catch (e) { showToast('Gagal memuat media portofolio.', true); }
            finally { event.target.value = ''; }
        }

        function mulaiEditPortofolio(id) {
            if (!requireAdmin('mengedit portofolio')) return;
            const item = portfolioData.find((p) => p.id === id);
            if (!item) return;
            document.getElementById('pf-edit-id').value = item.id;
            document.getElementById('pf-title-input').value = item.title || '';
            document.getElementById('pf-location-input').value = item.location || '';
            document.getElementById('pf-category-input').value = item.category || 'lanskap';
            document.getElementById('pf-year-input').value = item.year || '2026';
            document.getElementById('pf-badge-input').value = item.badge || '';
            document.getElementById('pf-thumb-input').value = item.thumbText || '';
            pendingPortfolioMedia = { photo: item.photo || '', video: item.videoUrl || '' };
            document.getElementById('pf-photo-url-input').value = /^https?:\/\//i.test(item.photo || '') ? item.photo : '';
            document.getElementById('pf-video-url-input').value = /^https?:\/\//i.test(item.videoUrl || '') ? item.videoUrl : '';
            document.getElementById('pf-summary-input').value = item.summary || '';
            document.getElementById('pf-specs-input').value = (item.specs || []).join('\n');
            document.getElementById('admin-portfolio-mode-badge').textContent = `Mode: Edit "${item.title}"`;
            updateParagraphCount('pf-summary-input', 'portfolio-summary-paragraph-count');
            document.getElementById('admin-portfolio-panel')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function hapusPortofolio(id) {
            if (!requireAdmin('menghapus portofolio')) return;
            portfolioData = portfolioData.filter((p) => p.id !== id);
            renderPortfolioGrid();
            scheduleAutoSave('Portofolio dihapus');
            showToast('Proyek portofolio dihapus.');
        }

        function simpanItemPortofolio(event) {
            event.preventDefault();
            if (!requireAdmin('menyimpan portofolio')) return;
            const editId = (document.getElementById('pf-edit-id')?.value || '').trim();
            const photoUrl = (document.getElementById('pf-photo-url-input')?.value || '').trim();
            const videoUrlInput = (document.getElementById('pf-video-url-input')?.value || '').trim();
            const specs = (document.getElementById('pf-specs-input')?.value || '').split('\n').map((s) => s.trim()).filter(Boolean);
            const payload = {
                id: editId || `pf-${Date.now()}`,
                title: document.getElementById('pf-title-input').value.trim(),
                location: document.getElementById('pf-location-input').value.trim(),
                category: document.getElementById('pf-category-input').value || 'lanskap',
                year: document.getElementById('pf-year-input').value.trim() || '2026',
                badge: document.getElementById('pf-badge-input').value.trim() || `${document.getElementById('pf-year-input').value.trim() || '2026'} • Selesai`,
                thumbText: document.getElementById('pf-thumb-input').value.trim(),
                photo: photoUrl || pendingPortfolioMedia.photo || '',
                videoUrl: videoUrlInput || pendingPortfolioMedia.video || '',
                summary: document.getElementById('pf-summary-input').value.trim(),
                specs
            };
            if (editId) portfolioData = portfolioData.map((p) => (p.id === editId ? payload : p));
            else portfolioData.unshift(payload);
            resetFormPortofolio();
            renderPortfolioGrid();
            scheduleAutoSave('Portofolio tersimpan');
            showToast('Proyek portofolio tersimpan.');
        }

        // Shipping Section
        function renderShippingGallery() {
            const grid = document.getElementById('dokumentasi-pengiriman');
            if (!grid) return;
            grid.innerHTML = shippingData.map((s) => {
                const actions = isAdminLoggedIn
                    ? `<div class="flex gap-2 mt-3 pt-3 border-t border-stone-800">
                            <button type="button" onclick="mulaiEditPengiriman('${escapeHtml(s.id)}')" class="px-2.5 py-1 rounded-lg bg-stone-800 text-goldLight border border-goldAccent/40 text-[11px] font-semibold">Edit</button>
                            <button type="button" onclick="hapusPengiriman('${escapeHtml(s.id)}')" class="px-2.5 py-1 rounded-lg bg-red-950/90 text-red-200 border border-red-700/60 text-[11px] font-semibold">Hapus</button>
                       </div>`
                    : '';
                return `
                    <article class="bg-stoneCard border border-stone-800 rounded-3xl p-5 shadow-xl flex flex-col justify-between">
                        <div>
                            <div class="swg-media-shield aspect-[16/10] rounded-2xl overflow-hidden bg-stoneDark mb-4 border border-stone-800">
                                <img src="${escapeHtml(s.mediaSrc || 'https://placehold.co/800x500/1c1917/d97706?text=Pengiriman')}" alt="${escapeHtml(s.title)}" class="w-full h-full object-cover">
                            </div>
                            <span class="text-[10px] font-bold uppercase tracking-wider text-goldAccent">${escapeHtml(s.stage)}</span>
                            <h4 class="font-serif font-bold text-lg text-stone-100 mt-0.5">${escapeHtml(s.title)}</h4>
                            <p class="text-[11px] text-goldLight mb-2">${escapeHtml(s.destination)}</p>
                            <div class="text-xs text-stone-300 leading-relaxed space-y-1.5">${formatParagraphsHtml(s.notes)}</div>
                        </div>
                        ${actions}
                    </article>
                `;
            }).join('');
        }

        function resetFormPengiriman() {
            pendingShippingPhoto = '';
            document.getElementById('admin-shipping-form')?.reset();
            const idEl = document.getElementById('shipping-edit-id');
            if (idEl) idEl.value = '';
            const badge = document.getElementById('admin-shipping-mode-badge');
            if (badge) badge.textContent = 'Mode: Tambah Tahap Baru';
            const hint = document.getElementById('shipping-media-hint');
            if (hint) hint.textContent = 'Belum ada foto baru dipilih.';
            updateParagraphCount('shipping-notes-input', 'shipping-notes-count');
        }

        async function handleShippingPhotoUpload(event) {
            if (!requireAdmin('unggah foto pengiriman')) return;
            const file = event.target?.files?.[0];
            if (!file) return;
            try {
                pendingShippingPhoto = await readCleanPhoto(file);
                document.getElementById('shipping-photo-input').value = '';
                document.getElementById('shipping-media-hint').textContent = `Foto siap disimpan: ${file.name}`;
            } catch (e) { showToast('Gagal memuat foto pengiriman.', true); }
            finally { event.target.value = ''; }
        }

        function mulaiEditPengiriman(id) {
            if (!requireAdmin('mengedit pengiriman')) return;
            const item = shippingData.find((s) => s.id === id);
            if (!item) return;
            document.getElementById('shipping-edit-id').value = item.id;
            document.getElementById('shipping-stage-input').value = item.stage || '';
            document.getElementById('shipping-title-input').value = item.title || '';
            document.getElementById('shipping-dest-input').value = item.destination || '';
            document.getElementById('shipping-notes-input').value = item.notes || '';
            pendingShippingPhoto = item.mediaSrc || '';
            document.getElementById('shipping-photo-input').value = /^https?:\/\//i.test(item.mediaSrc || '') ? item.mediaSrc : '';
            document.getElementById('admin-shipping-mode-badge').textContent = `Mode: Edit "${item.title}"`;
            updateParagraphCount('shipping-notes-input', 'shipping-notes-count');
            document.getElementById('admin-shipping-panel')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        function hapusPengiriman(id) {
            if (!requireAdmin('menghapus pengiriman')) return;
            shippingData = shippingData.filter((s) => s.id !== id);
            renderShippingGallery();
            scheduleAutoSave('Logistik dihapus');
            showToast('Tahap pengiriman dihapus.');
        }

        function simpanItemPengiriman(event) {
            event.preventDefault();
            if (!requireAdmin('menyimpan pengiriman')) return;
            const editId = (document.getElementById('shipping-edit-id')?.value || '').trim();
            const urlVal = (document.getElementById('shipping-photo-input')?.value || '').trim();
            const payload = {
                id: editId || `ship-${Date.now()}`,
                stage: document.getElementById('shipping-stage-input').value.trim(),
                title: document.getElementById('shipping-title-input').value.trim(),
                destination: document.getElementById('shipping-dest-input').value.trim(),
                notes: document.getElementById('shipping-notes-input').value.trim(),
                mediaSrc: urlVal || pendingShippingPhoto || 'https://placehold.co/800x500/1c1917/d97706?text=Pengiriman'
            };
            if (editId) shippingData = shippingData.map((s) => (s.id === editId ? payload : s));
            else shippingData.push(payload);
            resetFormPengiriman();
            renderShippingGallery();
            scheduleAutoSave('Logistik tersimpan');
            showToast('Tahap pengiriman tersimpan.');
        }

        // Calculator
        function formatRupiah(n) {
            return 'Rp ' + Math.round(n || 0).toLocaleString('id-ID');
        }

        function updateCalculator() {
            const typeKey = document.getElementById('cust-type')?.value || 'Arca & Patung';
            const matId = document.getElementById('cust-material')?.value || '';
            const mat = materialsData.find((m) => m.id === matId) || materialsData[0] || { name: 'Batu Andesit Hitam', multiplier: 1.2 };
            const L = Math.max(10, parseFloat(document.getElementById('cust-length')?.value) || 80);
            const W = Math.max(10, parseFloat(document.getElementById('cust-width')?.value) || 60);
            const H = Math.max(10, parseFloat(document.getElementById('cust-height')?.value) || 120);
            const volM3 = (L * W * H) / 1000000;
            const weightKg = volM3 * 2400;
            const basePrice = volM3 * getCategoryRatePerM3(typeKey) * (mat.multiplier || 1.2);
            const minPrice = Math.max(2500000, basePrice);

            const volBadge = document.getElementById('calc-volume-badge');
            const typeSum = document.getElementById('calc-type-summary');
            const dimSum = document.getElementById('calc-dim-summary');
            const weightSum = document.getElementById('calc-weight-summary');
            const matSum = document.getElementById('calc-mat-summary');
            const priceOut = document.getElementById('calc-price-output');

            if (volBadge) volBadge.textContent = `${volM3.toFixed(2)} m³`;
            if (typeSum) typeSum.textContent = typeKey;
            if (dimSum) dimSum.textContent = `${L} × ${W} × ${H} cm`;
            if (weightSum) weightSum.textContent = `± ${Math.round(weightKg).toLocaleString('id-ID')} kg`;
            if (matSum) matSum.textContent = mat.name;
            if (priceOut) priceOut.textContent = `± ${formatRupiah(minPrice)}`;
        }

        function kirimRingkasanCustomWA() {
            const typeKey = document.getElementById('cust-type')?.value || 'Arca & Patung';
            const matName = document.getElementById('cust-material')?.selectedOptions?.[0]?.textContent || 'Batu Andesit Hitam';
            const L = document.getElementById('cust-length')?.value || 80;
            const W = document.getElementById('cust-width')?.value || 60;
            const H = document.getElementById('cust-height')?.value || 120;
            const notes = document.getElementById('cust-notes')?.value || '-';
            const est = document.getElementById('calc-price-output')?.textContent || '-';
            const msg = `Halo Admin Saka Watu Gunung, saya ingin konsultasi pesanan custom:\n- Jenis: ${typeKey}\n- Material: ${matName}\n- Dimensi: ${L}x${W}x${H} cm\n- Estimasi: ${est}\n- Catatan: ${notes}`;
            window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank', 'noopener');
        }

        // Global Search Modal
        function bukaModalPencarian() {
            const modal = document.getElementById('search-modal');
            const input = document.getElementById('global-search-input');
            modal?.classList.remove('hidden');
            jalankanPencarianGlobal();
            setTimeout(() => input?.focus(), 60);
        }

        function tutupModalPencarian() {
            document.getElementById('search-modal')?.classList.add('hidden');
        }

        function tutupModalPencarianLuar(event) {
            if (event.target?.id === 'search-modal') tutupModalPencarian();
        }

        function bersihkanInputPencarian() {
            const inp = document.getElementById('global-search-input');
            if (inp) inp.value = '';
            jalankanPencarianGlobal();
        }

        function jalankanPencarianGlobal() {
            const q = (document.getElementById('global-search-input')?.value || '').trim().toLowerCase();
            const clearBtn = document.getElementById('clear-search-btn');
            const box = document.getElementById('search-results-container');
            const status = document.getElementById('search-status-text');
            if (clearBtn) clearBtn.classList.toggle('hidden', !q);
            if (!box) return;

            const results = [];
            galleryData.forEach((g) => {
                if (hiddenProductCategories.includes(g.category)) return;
                const hay = `${g.title} ${g.category} ${g.material} ${g.description}`.toLowerCase();
                if (!q || hay.includes(q)) results.push({ type: 'Katalog', title: g.title, sub: `${g.category} • ${g.material}`, action: `bukaModalDetailProduk('${g.id}')` });
            });
            portfolioData.forEach((p) => {
                const hay = `${p.title} ${p.location} ${p.summary}`.toLowerCase();
                if (!q || hay.includes(q)) results.push({ type: 'Portofolio', title: p.title, sub: p.location, action: `bukaModalPortofolio('${p.id}')` });
            });
            trowulanPosts.forEach((t) => {
                const hay = `${t.title} ${t.category} ${t.content}`.toLowerCase();
                if (!q || hay.includes(q)) results.push({ type: 'Trowulan', title: t.title, sub: t.category, action: `document.getElementById('warisan')?.scrollIntoView({behavior:'smooth'})` });
            });

            if (status) status.textContent = `${results.length} hasil ditemukan`;
            if (!results.length) {
                box.innerHTML = `<p class="text-center text-sm text-stone-400 py-6">Tidak ada hasil yang cocok dengan "${escapeHtml(q)}".</p>`;
                return;
            }
            box.innerHTML = results.slice(0, 20).map((r) => `
                <button type="button" onclick="tutupModalPencarian(); ${r.action};" class="w-full text-left p-3.5 rounded-2xl bg-stoneDark hover:bg-stone-800 border border-stone-800 hover:border-goldAccent/50 transition flex items-center justify-between gap-3">
                    <div class="min-w-0">
                        <span class="text-[10px] font-bold uppercase tracking-wider text-goldAccent">${escapeHtml(r.type)}</span>
                        <div class="font-semibold text-sm text-stone-100 truncate">${escapeHtml(r.title)}</div>
                        <div class="text-xs text-stone-400 truncate">${escapeHtml(r.sub)}</div>
                    </div>
                    <i class="fa-solid fa-arrow-right text-goldAccent text-xs flex-shrink-0"></i>
                </button>
            `).join('');
        }

        function syncAllRenders() {
            renderBrandMedia();
            renderTrowulanFeed();
            renderTeamSection();
            renderProcessSection();
            renderMaterialSection();
            renderCategoryNavigationAndFilters();
            renderCategoryPageCards();
            renderStatueSubCategoryNavAndBar();
            renderGallery();
            renderPortfolioFiltersAndSelect();
            renderPortfolioGrid();
            renderShippingGallery();
            updateCalculator();
        }

        function initEventDelegation() {
            document.addEventListener('click', (e) => {
                const adminBtn = e.target.closest('[data-admin-action]');
                if (adminBtn) {
                    const act = adminBtn.getAttribute('data-admin-action');
                    if (act === 'login') { if (isAdminLoggedIn) showToast('Mode Admin sudah aktif.'); else bukaModalLoginAdmin(); }
                    else if (act === 'logout') logoutAdmin();
                    else if (act === 'toggle-all') { if (!requireAdmin('panel admin')) return; allAdminSectionsOpen = !allAdminSectionsOpen; syncAdminModeUI(); }
                    else if (act === 'reset-all') resetSemuaData();
                    return;
                }
                const hideCatBtn = e.target.closest('[data-hide-category]');
                if (hideCatBtn) { e.stopPropagation(); hapusHalamanKategoriProduk(hideCatBtn.getAttribute('data-hide-category')); return; }
                const subBtn = e.target.closest('[data-subcat-encoded]');
                if (subBtn) { pilihSubKategoriPatung(decodeURIComponent(subBtn.getAttribute('data-subcat-encoded') || 'Semua'), true); return; }
                const catNavLink = e.target.closest('[data-category-nav]');
                if (catNavLink) { e.preventDefault(); bukaHalamanKategoriProduk(catNavLink.getAttribute('data-category-nav') || 'Semua', true); document.getElementById('mobile-menu')?.classList.add('hidden'); return; }
                const catFilterEl = e.target.closest('[data-category-filter]');
                if (catFilterEl) { e.preventDefault(); pilihKategoriDariHalamanKategori(catFilterEl.getAttribute('data-category-filter') || 'Semua'); document.getElementById('mobile-menu')?.classList.add('hidden'); return; }
                if (!e.target.closest('#lang-dropdown-wrapper')) document.getElementById('lang-dropdown-menu')?.classList.add('hidden');
            });

            document.getElementById('menu-btn')?.addEventListener('click', () => {
                const menu = document.getElementById('mobile-menu');
                const icon = document.getElementById('menu-icon');
                const hidden = menu?.classList.toggle('hidden');
                if (icon) icon.className = hidden ? 'fa-solid fa-bars text-lg' : 'fa-solid fa-xmark text-lg';
            });

            document.querySelectorAll('.mobile-nav-link').forEach((a) => {
                a.addEventListener('click', () => {
                    document.getElementById('mobile-menu')?.classList.add('hidden');
                    const icon = document.getElementById('menu-icon');
                    if (icon) icon.className = 'fa-solid fa-bars text-lg';
                });
            });

            document.getElementById('swgPfClose')?.addEventListener('click', () => { document.getElementById('swgPfModal').hidden = true; });
            document.getElementById('swgPfModal')?.addEventListener('click', (e) => { if (e.target.id === 'swgPfModal') e.currentTarget.hidden = true; });

            function buildContactMsg() {
                const name = document.getElementById('swgName')?.value.trim() || '';
                const email = document.getElementById('swgEmail')?.value.trim() || '';
                const topic = document.getElementById('swgTopic')?.value || 'Konsultasi';
                const message = document.getElementById('swgMessage')?.value.trim() || '';
                const status = document.getElementById('swgStatus');
                if (!name || !message) {
                    if (status) status.textContent = 'Mohon isi Nama Anda dan Pesan / Kebutuhan Karya terlebih dahulu.';
                    return null;
                }
                return `Halo Saka Watu Gunung,\nNama: ${name}\nEmail: ${email || '-'}\nTopik: ${topic}\nPesan:\n${message}`;
            }

            document.getElementById('swgSendWa')?.addEventListener('click', () => {
                const msg = buildContactMsg();
                if (!msg) return;
                window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank', 'noopener');
                document.getElementById('swgStatus').textContent = 'Membuka WhatsApp...';
            });
            document.getElementById('swgSendMail')?.addEventListener('click', () => {
                const msg = buildContactMsg();
                if (!msg) return;
                const topic = document.getElementById('swgTopic')?.value || 'Konsultasi';
                window.location.href = `mailto:${EMAIL_TO}?subject=${encodeURIComponent(topic + ' - Saka Watu Gunung')}&body=${encodeURIComponent(msg)}`;
                document.getElementById('swgStatus').textContent = 'Membuka aplikasi email...';
            });
            document.getElementById('swgCopyText')?.addEventListener('click', () => {
                const msg = buildContactMsg();
                if (!msg) return;
                const ta = document.createElement('textarea');
                ta.value = msg;
                document.body.appendChild(ta);
                ta.select();
                document.execCommand('copy');
                document.body.removeChild(ta);
                document.getElementById('swgStatus').textContent = 'Pesan berhasil disalin ke clipboard.';
            });

            document.addEventListener('keydown', (e) => {
                if ((e.ctrlKey || e.metaKey) && e.altKey && e.key.toLowerCase() === 'a') {
                    e.preventDefault();
                    if (isAdminLoggedIn) {
                        allAdminSectionsOpen = !allAdminSectionsOpen;
                        syncAdminModeUI();
                    } else {
                        bukaModalLoginAdmin();
                    }
                    return;
                }
                if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k') { e.preventDefault(); bukaModalPencarian(); }
                if (e.key === 'Escape') {
                    tutupModalPencarian(); tutupModalDetailProduk(); tutupModalEditProduk(); tutupModalLoginAdmin(); tutupModalHapusMassal();
                    const pfModal = document.getElementById('swgPfModal');
                    if (pfModal) pfModal.hidden = true;
                }
            });
        }

        document.addEventListener('DOMContentLoaded', async () => {
            const yr = document.getElementById('footer-year');
            if (yr) yr.textContent = String(new Date().getFullYear());
            await loadInitialState();
            initEventDelegation();
            initDetailImageZoom();
            syncAllRenders();
        });
    </script>
</body>
</html>
