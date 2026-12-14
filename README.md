<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mô Phỏng Điện Thoại & Linh Kiện Tương Tác</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background: radial-gradient(circle at top, #0f172a 0%, #020617 100%);
            color: #f8fafc;
            overflow-x: hidden;
        }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        .liquid-glass {
            background: linear-gradient(145deg, rgba(15, 23, 42, 0.86), rgba(30, 41, 59, 0.78));
            backdrop-filter: blur(26px) saturate(190%);
            -webkit-backdrop-filter: blur(26px) saturate(190%);
            border: 1px solid rgba(255, 255, 255, 0.28);
            box-shadow: 0 24px 48px rgba(0, 0, 0, 0.65), inset 0 1px 1px rgba(255, 255, 255, 0.35);
        }
        .glass-tile {
            background: rgba(255, 255, 255, 0.14);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.22);
            box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.3);
            transition: all 0.2s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .glass-tile:active { transform: scale(0.95); }
        .glass-tile.active-blue {
            background: linear-gradient(135deg, rgba(14, 165, 233, 0.85), rgba(37, 99, 235, 0.85));
            border-color: rgba(186, 230, 253, 0.7);
            box-shadow: 0 0 18px rgba(56, 189, 248, 0.45), inset 0 1px 1px rgba(255, 255, 255, 0.6);
        }

        @keyframes phoneShake {
            0%, 100% { transform: translate(0, 0) rotate(0deg); }
            20% { transform: translate(-4px, 2px) rotate(-1deg); }
            40% { transform: translate(4px, -2px) rotate(1deg); }
            60% { transform: translate(-3px, -2px) rotate(-0.8deg); }
            80% { transform: translate(3px, 2px) rotate(0.8deg); }
        }
        .shake-heavy { animation: phoneShake 0.25s infinite; }

        @keyframes fanSpin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .cooler-fan-spin { animation: fanSpin 0.28s linear infinite; }

        @keyframes swordSlashAnim {
            0% { transform: translate(8px, -14px) rotate(-65deg) scale(1.25); opacity: 1; }
            55% { transform: translate(18px, 6px) rotate(55deg) scale(1.35); opacity: 1; }
            100% { transform: translate(10px, -2px) rotate(-18deg) scale(1); opacity: 1; }
        }
        .sword-slashing { animation: swordSlashAnim 0.26s cubic-bezier(0.22, 1, 0.36, 1); }

        @keyframes slashArcFade {
            0% { opacity: 0.95; transform: scale(0.75); }
            100% { opacity: 0; transform: scale(1.35); }
        }
        .slash-arc-fx { animation: slashArcFade 0.28s ease-out forwards; }

        @keyframes fpRipple {
            0% { transform: scale(0.85); opacity: 0.9; }
            100% { transform: scale(1.65); opacity: 0; }
        }
        .fp-scan-ring {
            animation: fpRipple 0.7s cubic-bezier(0.22, 1, 0.36, 1) infinite;
        }
        .fp-active-glow {
            background: radial-gradient(circle, rgba(34, 211, 238, 0.48) 0%, rgba(14, 165, 233, 0.2) 70%, transparent 100%) !important;
            border-color: #22d3ee !important;
            box-shadow: 0 0 28px rgba(34, 211, 238, 0.85), inset 0 0 14px rgba(103, 232, 249, 0.65) !important;
            transform: scale(1.12);
        }

        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            background: rgba(148, 163, 184, 0.25);
            height: 6px;
            border-radius: 999px;
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: #38bdf8;
            cursor: pointer;
            box-shadow: 0 0 10px rgba(56, 189, 248, 0.7);
            border: 2px solid #fff;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-start py-4 px-3 sm:px-6">

    <!-- Header -->
    <header class="w-full max-w-5xl flex flex-wrap items-center justify-between gap-3 mb-4 bg-slate-900/70 border border-slate-800 rounded-2xl px-4 py-3 backdrop-blur-md">
        <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-500 to-indigo-600 flex items-center justify-center shadow-lg shadow-sky-500/20">
                <i class="fa-solid fa-microchip text-white text-lg"></i>
            </div>
            <div>
                <h1 class="text-base sm:text-lg font-extrabold tracking-tight text-white">Smartphone Lab Simulator</h1>
                <p class="text-xs text-slate-400">Tùy chỉnh phần cứng • Face ID / Vân tay • TikTok • Cài đặt</p>
            </div>
        </div>
        <div class="flex items-center gap-2 text-xs">
            <span id="header-temp-badge" class="px-3 py-1.5 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 font-semibold">
                <i class="fa-solid fa-temperature-half mr-1"></i>36.0°C
            </span>
            <span id="header-fps-badge" class="px-3 py-1.5 rounded-full bg-sky-500/15 border border-sky-500/30 text-sky-300 font-semibold">
                <i class="fa-solid fa-gauge-high mr-1"></i>120 FPS
            </span>
        </div>
    </header>

    <main class="w-full max-w-5xl grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

        <!-- CỘT TRÁI: MÔ HÌNH ĐIỆN THOẠI -->
        <section class="lg:col-span-6 flex flex-col items-center">
            <div class="w-full max-w-[350px] flex flex-wrap items-center justify-between gap-1.5 mb-2.5 px-1">
                <span class="text-[11px] font-semibold text-slate-400">
                    <i class="fa-solid fa-hand-pointer text-sky-400 mr-1"></i>Kéo thanh trên mở Trung tâm ĐK
                </span>
                <div class="flex items-center gap-1.5">
                    <button id="btn-toggle-cooler" onclick="toggleCoolerAttach()" class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-800 hover:bg-slate-700 text-cyan-300 border border-cyan-500/40 transition flex items-center gap-1 shadow-md cursor-pointer">
                        <i class="fa-solid fa-snowflake"></i>
                        <span id="btn-cooler-text">Sò lạnh</span>
                    </button>
                    <button onclick="openCooler4DView()" class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-indigo-950/90 hover:bg-indigo-900 text-indigo-200 border border-indigo-400/50 transition flex items-center gap-1 shadow-md cursor-pointer">
                        <i class="fa-solid fa-cube"></i>
                        <span>Sò 4D</span>
                    </button>
                    <button onclick="toggleXrayMode()" class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-800 hover:bg-slate-700 text-sky-300 border border-sky-500/40 transition flex items-center gap-1 shadow-md cursor-pointer">
                        <i class="fa-solid fa-microchip"></i>
                        <span id="btn-xray-text">Linh kiện</span>
                    </button>
                </div>
            </div>

            <!-- Khung Viền Điện Thoại -->
            <div id="phone-chassis" class="relative w-[336px] sm:w-[350px] h-[680px] rounded-[46px] p-[11px] bg-gradient-to-b from-slate-700 via-slate-800 to-slate-900 shadow-[0_25px_70px_rgba(0,0,0,0.85),inset_0_0_2px_rgba(255,255,255,0.4)] transition-all duration-300 select-none">

                <!-- Nút bấm cứng cạnh phải -->
                <button onclick="adjustVolume(12)" title="Tăng âm lượng" class="absolute -right-[5px] top-[125px] w-[5px] h-[44px] bg-slate-600 hover:bg-sky-400 rounded-r-md cursor-pointer transition"></button>
                <button onclick="adjustVolume(-12)" title="Giảm âm lượng" class="absolute -right-[5px] top-[180px] w-[5px] h-[44px] bg-slate-600 hover:bg-sky-400 rounded-r-md cursor-pointer transition"></button>
                <button onclick="toggleScreenPower()" title="Nút Nguồn (Khóa / Mở màn hình)" class="absolute -right-[5px] top-[248px] w-[5px] h-[64px] bg-rose-500/80 hover:bg-rose-400 rounded-r-md cursor-pointer transition"></button>

                <!-- Huy hiệu Sò lạnh gắn trên lưng máy -->
                <div id="cooler-back-badge" onclick="openCooler4DView()" class="hidden cursor-pointer absolute -left-3 top-28 z-30 bg-slate-900/95 border border-cyan-400/60 rounded-2xl px-2.5 py-2 shadow-[0_0_20px_rgba(34,211,238,0.45)] flex flex-col items-center gap-1 backdrop-blur-md">
                    <div class="w-8 h-8 rounded-full bg-gradient-to-tr from-blue-600 to-cyan-400 flex items-center justify-center text-white shadow-inner">
                        <i class="fa-solid fa-fan text-sm cooler-fan-spin"></i>
                    </div>
                    <span id="cooler-badge-temp" class="text-[10px] font-extrabold text-cyan-300">-19.0°C</span>
                    <span id="cooler-badge-watts" class="text-[9px] text-slate-300 font-semibold">27W</span>
                </div>

                <!-- Màn hình hiển thị bên trong -->
                <div id="phone-screen" class="relative w-full h-full rounded-[36px] overflow-hidden bg-slate-950 flex flex-col justify-between">

                    <!-- Hình nền động -->
                    <div id="phone-wallpaper" class="absolute inset-0 bg-gradient-to-br from-indigo-950 via-slate-900 to-sky-950 transition-all duration-500">
                        <div class="absolute -top-16 -left-16 w-56 h-56 rounded-full bg-sky-500/20 blur-3xl"></div>
                        <div class="absolute bottom-10 -right-12 w-60 h-60 rounded-full bg-purple-600/20 blur-3xl"></div>
                    </div>

                    <!-- Thanh Trạng Thái & Dynamic Island -->
                    <div id="phone-status-bar" class="relative z-30 flex items-start justify-between px-4 pt-2.5 pb-1 text-[11px] font-semibold text-white cursor-ns-resize select-none">
                        <span id="status-time" class="pt-1">09:41</span>

                        <!-- Dynamic Island -->
                        <div id="dynamic-island"
                             onpointerdown="event.stopPropagation()"
                             onpointerup="event.stopPropagation()"
                             onclick="event.stopPropagation(); toggleDynamicIsland()"
                             class="relative z-40 mx-auto bg-black border border-white/15 rounded-[22px] shadow-[0_6px_22px_rgba(0,0,0,0.85)] transition-all duration-300 ease-out cursor-pointer overflow-hidden w-[108px] h-[25px] flex flex-col justify-center">
                            <div id="di-compact" class="w-full h-[25px] px-2.5 flex items-center justify-between gap-1.5">
                                <span id="di-left-pill" class="flex items-center gap-1 text-[10px] font-bold text-cyan-300 truncate">
                                    <span class="w-2 h-2 rounded-full bg-slate-800 border border-slate-700 inline-block"></span>
                                </span>
                                <span id="di-right-pill" class="text-[10px] font-extrabold text-white truncate"></span>
                            </div>
                            <div id="di-expanded" class="hidden px-3 pb-2.5 pt-1 text-left"></div>
                        </div>

                        <div class="flex items-center gap-1.5 pt-1">
                            <span id="status-temp" class="text-[10px] text-emerald-300">36°C</span>
                            <i class="fa-solid fa-wifi text-[10px]"></i>
                            <div class="flex items-center gap-0.5">
                                <span id="status-battery-text" class="text-[10px]">88%</span>
                                <i class="fa-solid fa-battery-three-quarters text-emerald-400 text-xs"></i>
                            </div>
                        </div>
                    </div>

                    <!-- Vùng cảm ứng kéo mở Trung tâm điều khiển -->
                    <div id="cc-pull-zone" title="Kéo xuống để mở Trung tâm điều khiển" class="relative z-20 w-full h-4 flex items-center justify-center cursor-ns-resize touch-none">
                        <div class="w-12 h-1 rounded-full bg-white/30 hover:bg-white/70 transition"></div>
                    </div>

                    <!-- MÀN HÌNH CHÍNH (HOME SCREEN) -->
                    <div id="home-screen" class="relative z-10 flex-1 flex flex-col justify-between px-5 pt-1 pb-4">
                        <!-- Widget thông tin máy -->
                        <div class="mt-1 p-3.5 rounded-2xl bg-white/10 backdrop-blur-md border border-white/15 shadow-lg">
                            <div class="flex items-center justify-between">
                                <span class="text-[10px] uppercase tracking-wider text-sky-300 font-bold">Thiết bị mô phỏng</span>
                                <span id="home-fps-pill" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300">120 FPS</span>
                            </div>
                            <h2 id="home-device-name" class="text-base font-extrabold text-white mt-0.5 truncate">Galaxy S26 Ultra</h2>
                            <div class="flex items-center justify-between text-[11px] text-slate-300 mt-1.5">
                                <span id="home-chip-label"><i class="fa-solid fa-microchip text-sky-400 mr-1"></i>SD 8 Elite Gen 5 • 16GB</span>
                                <span id="home-ram-label">RAM: 4.2 / 16 GB</span>
                            </div>
                            <div class="w-full h-1.5 bg-slate-800/80 rounded-full mt-2 overflow-hidden">
                                <div id="home-ram-bar" class="h-full bg-gradient-to-r from-sky-400 to-indigo-400 rounded-full transition-all duration-300" style="width: 26%"></div>
                            </div>
                        </div>

                        <!-- Lưới Ứng dụng -->
                        <div class="grid grid-cols-3 gap-2.5 my-auto py-1">
                            <button onclick="openApp('settings')" class="flex flex-col items-center gap-1 group cursor-pointer">
                                <div class="w-[52px] h-[52px] rounded-2xl bg-gradient-to-br from-slate-400 to-slate-600 flex items-center justify-center text-white text-xl shadow-lg group-active:scale-90 transition">
                                    <i class="fa-solid fa-gear"></i>
                                </div>
                                <span class="text-[10px] font-semibold text-slate-200">Cài đặt</span>
                            </button>

                            <button onclick="openApp('tiktok')" class="flex flex-col items-center gap-1 group cursor-pointer">
                                <div class="w-[52px] h-[52px] rounded-2xl bg-black border border-slate-700 flex items-center justify-center text-white text-xl shadow-[0_0_16px_rgba(236,72,153,0.45)] group-active:scale-90 transition relative overflow-hidden">
                                    <i class="fa-brands fa-tiktok text-cyan-300 translate-x-[1.5px] translate-y-[1px] absolute"></i>
                                    <i class="fa-brands fa-tiktok text-rose-500 -translate-x-[1.5px] -translate-y-[1px] absolute"></i>
                                    <i class="fa-brands fa-tiktok text-white relative"></i>
                                </div>
                                <span class="text-[10px] font-semibold text-slate-200">TikTok</span>
                            </button>

                            <button onclick="openApp('cooler_app')" class="flex flex-col items-center gap-1 group cursor-pointer">
                                <div class="w-[52px] h-[52px] rounded-2xl bg-gradient-to-br from-sky-400 to-blue-600 flex items-center justify-center text-white text-xl shadow-lg shadow-sky-500/30 group-active:scale-90 transition">
                                    <i class="fa-solid fa-snowflake"></i>
                                </div>
                                <span class="text-[10px] font-semibold text-slate-200">X16Pro Lạnh</span>
                            </button>

                            <button onclick="openApp('benchmark')" class="flex flex-col items-center gap-1 group cursor-pointer">
                                <div class="w-[52px] h-[52px] rounded-2xl bg-gradient-to-br from-rose-500 via-orange-500 to-amber-500 flex items-center justify-center text-white text-xl shadow-lg shadow-orange-500/35 group-active:scale-90 transition">
                                    <i class="fa-solid fa-gauge-high"></i>
                                </div>
                                <span class="text-[10px] font-semibold text-slate-200">AnTuTu Test</span>
                            </button>

                            <button onclick="openApp('game_medium')" class="flex flex-col items-center gap-1 group cursor-pointer">
                                <div class="w-[52px] h-[52px] rounded-2xl bg-gradient-to-br from-amber-500 to-orange-600 flex items-center justify-center text-white text-xl shadow-lg shadow-orange-500/25 group-active:scale-90 transition">
                                    <i class="fa-solid fa-khanda"></i>
                                </div>
                                <span class="text-[10px] font-semibold text-slate-200">Liên Quân</span>
                            </button>

                            <button onclick="openApp('game_heavy')" class="flex flex-col items-center gap-1 group cursor-pointer">
                                <div class="w-[52px] h-[52px] rounded-2xl bg-gradient-to-br from-rose-500 to-purple-700 flex items-center justify-center text-white text-xl shadow-lg shadow-rose-500/30 group-active:scale-90 transition">
                                    <i class="fa-solid fa-fire-flame-curved"></i>
                                </div>
                                <span class="text-[10px] font-semibold text-slate-200">Genshin Nặng</span>
                            </button>

                            <button onclick="openApp('game_light')" class="flex flex-col items-center gap-1 group cursor-pointer">
                                <div class="w-[52px] h-[52px] rounded-2xl bg-gradient-to-br from-emerald-400 to-teal-600 flex items-center justify-center text-white text-xl shadow-lg shadow-emerald-500/25 group-active:scale-90 transition">
                                    <i class="fa-solid fa-dove"></i>
                                </div>
                                <span class="text-[10px] font-semibold text-slate-200">Flappy Nhẹ</span>
                            </button>

                            <button onclick="openApp('cpuz')" class="flex flex-col items-center gap-1 group cursor-pointer">
                                <div class="w-[52px] h-[52px] rounded-2xl bg-gradient-to-br from-purple-500 to-indigo-700 flex items-center justify-center text-white text-xl shadow-lg shadow-purple-500/25 group-active:scale-90 transition">
                                    <i class="fa-solid fa-chart-line"></i>
                                </div>
                                <span class="text-[10px] font-semibold text-slate-200">CPU-Z Info</span>
                            </button>

                            <button onclick="toggleScreenPower()" class="flex flex-col items-center gap-1 group cursor-pointer">
                                <div class="w-[52px] h-[52px] rounded-2xl bg-gradient-to-br from-emerald-500 to-cyan-700 flex items-center justify-center text-white text-xl shadow-lg group-active:scale-90 transition">
                                    <i class="fa-solid fa-fingerprint"></i>
                                </div>
                                <span class="text-[10px] font-semibold text-slate-200">Khóa Máy</span>
                            </button>
                        </div>

                        <!-- Thanh Dock dưới cùng -->
                        <div class="p-2.5 rounded-3xl bg-white/10 backdrop-blur-xl border border-white/15 flex items-center justify-around">
                            <button onclick="openApp('settings')" class="w-11 h-11 rounded-2xl bg-slate-600/80 flex items-center justify-center text-white active:scale-90 transition cursor-pointer">
                                <i class="fa-solid fa-gear"></i>
                            </button>
                            <button onclick="openApp('tiktok')" class="w-11 h-11 rounded-2xl bg-slate-900 border border-slate-700 flex items-center justify-center text-white active:scale-90 transition cursor-pointer">
                                <i class="fa-brands fa-tiktok"></i>
                            </button>
                            <button onclick="openApp('game_medium')" class="w-11 h-11 rounded-2xl bg-orange-500/80 flex items-center justify-center text-white active:scale-90 transition cursor-pointer">
                                <i class="fa-solid fa-gamepad"></i>
                            </button>
                            <button onclick="openControlCenter()" class="w-11 h-11 rounded-2xl bg-sky-500/80 flex items-center justify-center text-white active:scale-90 transition cursor-pointer">
                                <i class="fa-solid fa-sliders"></i>
                            </button>
                        </div>
                    </div>

                    <!-- CỬA SỔ ỨNG DỤNG ĐANG MỞ -->
                    <div id="active-app-window" class="hidden relative z-20 flex-1 min-h-0 flex flex-col bg-slate-950/95 backdrop-blur-xl">
                        <div id="active-app-header" class="flex items-center justify-between px-4 py-2 border-b border-slate-800 shrink-0">
                            <button onclick="goHome()" class="text-xs font-bold text-sky-400 hover:text-sky-300 flex items-center gap-1 cursor-pointer">
                                <i class="fa-solid fa-chevron-left"></i> Trang chính
                            </button>
                            <span id="app-window-title" class="text-xs font-extrabold text-white">Ứng dụng</span>
                            <button onclick="goHome()" class="w-6 h-6 rounded-full bg-slate-800 text-slate-300 text-xs flex items-center justify-center cursor-pointer">
                                <i class="fa-solid fa-xmark"></i>
                            </button>
                        </div>
                        <div id="app-window-body" class="flex-1 min-h-0 p-3 flex flex-col overflow-y-auto no-scrollbar"></div>
                    </div>

                    <!-- LỚP SOI LINH KIỆN BÊN TRONG (X-RAY) -->
                    <div id="xray-overlay" class="hidden absolute inset-0 z-25 bg-slate-950/92 backdrop-blur-md p-4 pt-11 flex flex-col justify-between">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-extrabold text-sky-400 uppercase tracking-wider">
                                <i class="fa-solid fa-layer-group mr-1"></i>Cấu trúc phần cứng bên trong
                            </span>
                            <button onclick="toggleXrayMode()" class="text-[11px] bg-slate-800 px-2.5 py-1 rounded-full text-slate-200 cursor-pointer">Đóng</button>
                        </div>
                        <div class="relative flex-1 my-2 rounded-2xl border border-sky-500/30 bg-slate-900/90 p-3 flex flex-col justify-between overflow-hidden">
                            <div class="h-14 rounded-xl bg-slate-800/90 border border-slate-700 p-2 flex items-center justify-between">
                                <div class="flex items-center gap-2">
                                    <div class="w-9 h-9 rounded-full bg-slate-950 border-2 border-sky-400/60 flex items-center justify-center">
                                        <div class="w-4 h-4 rounded-full bg-sky-500/40"></div>
                                    </div>
                                    <div>
                                        <div class="text-[10px] font-bold text-white">Cụm Camera 200MP OIS</div>
                                        <div class="text-[9px] text-slate-400">Cảm biến 1-inch • Quay 8K</div>
                                    </div>
                                </div>
                                <span class="text-[9px] px-1.5 py-0.5 rounded bg-sky-500/20 text-sky-300">Sẵn sàng</span>
                            </div>
                            <div class="grid grid-cols-2 gap-2 my-1">
                                <div class="relative rounded-xl bg-gradient-to-br from-amber-500/20 to-rose-600/20 border border-amber-400/50 p-2.5 flex flex-col justify-between">
                                    <div class="flex items-center justify-between">
                                        <span class="text-[9px] font-bold text-amber-300 uppercase">SoC Chính</span>
                                        <i class="fa-solid fa-microchip text-amber-400 text-xs"></i>
                                    </div>
                                    <div id="xray-soc-name" class="text-[11px] font-extrabold text-white mt-1 truncate">SD 8 Elite Gen 5</div>
                                    <div id="xray-soc-temp" class="text-[11px] font-black text-emerald-300 mt-0.5">36.0°C • Load 18%</div>
                                </div>
                                <div class="rounded-xl bg-indigo-500/15 border border-indigo-400/40 p-2.5 flex flex-col justify-between">
                                    <div class="flex items-center justify-between">
                                        <span class="text-[9px] font-bold text-indigo-300 uppercase">LPDDR5X RAM</span>
                                        <i class="fa-solid fa-memory text-indigo-400 text-xs"></i>
                                    </div>
                                    <div id="xray-ram-cap" class="text-[11px] font-extrabold text-white mt-1">16 GB RAM</div>
                                    <div id="xray-ram-usage" class="text-[10px] text-indigo-200 mt-0.5">Đang dùng: 4.2 GB</div>
                                </div>
                            </div>
                            <div class="rounded-xl bg-cyan-500/10 border border-cyan-400/40 px-3 py-2 flex items-center justify-between">
                                <div>
                                    <div class="text-[10px] font-bold text-cyan-300">Tản nhiệt Buồng Hơi Vapor Chamber</div>
                                    <div class="text-[9px] text-slate-300">Dẫn nhiệt đồng nguyên chất</div>
                                </div>
                                <i class="fa-solid fa-wind text-cyan-300"></i>
                            </div>
                            <div class="h-24 rounded-xl bg-emerald-500/15 border border-emerald-400/50 p-3 flex flex-col justify-between">
                                <div class="flex items-center justify-between">
                                    <span class="text-[10px] font-extrabold text-emerald-300 uppercase"><i class="fa-solid fa-bolt mr-1"></i>Pin Silicon-Carbon</span>
                                    <span class="text-[10px] font-bold text-slate-200">4.18V • 5500mAh</span>
                                </div>
                                <div class="w-full h-3 bg-slate-950 rounded-full overflow-hidden border border-slate-700">
                                    <div class="h-full bg-gradient-to-r from-emerald-400 to-lime-400" style="width: 88%"></div>
                                </div>
                                <div class="flex justify-between text-[9px] text-slate-300">
                                    <span>Tình trạng pin: 100% Tốt</span>
                                    <span>88%</span>
                                </div>
                            </div>
                        </div>
                        <p class="text-[10px] text-center text-slate-400">Gắn Sò lạnh X16Pro để xem nhiệt độ SoC hạ sâu</p>
                    </div>

                    <!-- MÀN HÌNH XEM SÒ LẠNH 4D -->
                    <div id="cooler-4d-overlay" class="hidden absolute inset-0 z-30 bg-slate-950/96 backdrop-blur-xl p-3.5 pt-11 flex flex-col justify-between select-none">
                        <div class="flex items-center justify-between">
                            <div>
                                <span class="text-xs font-extrabold text-cyan-300 flex items-center gap-1.5">
                                    <i class="fa-solid fa-cube text-indigo-400"></i> X16Pro • Mô Hình 4D
                                </span>
                                <p class="text-[10px] text-slate-400">Kéo xoay 360° để soi cánh quạt & đóng băng</p>
                            </div>
                            <button onclick="closeCooler4DView()" class="px-2.5 py-1 rounded-full bg-slate-800 hover:bg-slate-700 text-xs font-bold text-white cursor-pointer">Đóng</button>
                        </div>
                        <div class="relative flex-1 my-2 rounded-2xl overflow-hidden border border-cyan-500/35 bg-gradient-to-b from-slate-900 via-indigo-950/60 to-slate-950 shadow-inner">
                            <canvas id="cooler-4d-canvas" class="w-full h-full block cursor-grab active:cursor-grabbing"></canvas>
                            <div id="cooler-4d-frost-badge" class="absolute top-2.5 left-2.5 px-2.5 py-1 rounded-full bg-slate-950/80 border border-cyan-400/40 text-[10px] font-bold text-cyan-200 backdrop-blur-md">
                                ❄️ Đang kết tinh băng tuyết
                            </div>
                            <div class="absolute bottom-2.5 inset-x-2.5 flex items-center justify-between text-[10px] bg-slate-950/75 border border-white/10 rounded-xl px-2.5 py-1.5 backdrop-blur-md">
                                <span id="cooler-4d-temp" class="font-extrabold text-cyan-300">-19.0°C</span>
                                <span id="cooler-4d-rpm" class="font-bold text-amber-300">6800 RPM</span>
                                <span id="cooler-4d-watts" class="font-bold text-emerald-300">27W</span>
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-1.5">
                            <button onclick="rotateCooler4DPreset('front')" class="py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-[10px] font-bold text-sky-300 cursor-pointer">Mặt Quạt</button>
                            <button onclick="rotateCooler4DPreset('back')" class="py-1.5 rounded-xl bg-cyan-600/30 hover:bg-cyan-600/50 border border-cyan-400/40 text-[10px] font-bold text-cyan-200 cursor-pointer">Mặt Đóng Băng</button>
                            <button onclick="toggleCoolerOverclock(); updateCooler4DStats();" class="py-1.5 rounded-xl bg-rose-600/30 hover:bg-rose-600/50 border border-rose-400/40 text-[10px] font-bold text-rose-200 cursor-pointer">Ép Xung Sò</button>
                        </div>
                    </div>

                    <!-- TRUNG TÂM ĐIỀU KHIỂN & THÔNG BÁO (KÉO XUỐNG / KÉO LÊN) -->
                    <div id="control-center" class="hidden pointer-events-none absolute inset-0 z-50 liquid-glass p-4 pt-11 flex flex-col justify-between transition-transform duration-300 ease-out touch-none" style="transform: translateY(-100%);">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-xs font-extrabold text-white tracking-wide drop-shadow">Trung Tâm Điều Khiển & Thông Báo</span>
                                <button onclick="closeControlCenter()" class="w-7 h-7 rounded-full bg-white/15 hover:bg-white/25 text-white text-xs flex items-center justify-center cursor-pointer">
                                    <i class="fa-solid fa-xmark"></i>
                                </button>
                            </div>

                            <!-- Cụm Kết Nối & Trình Phát Nhạc -->
                            <div class="grid grid-cols-2 gap-2.5 mb-2.5">
                                <div class="glass-tile rounded-2xl p-2.5 grid grid-cols-2 gap-2">
                                    <button id="cc-wifi" onclick="toggleCcTile('cc-wifi', 'Wi-Fi: kiet dz')" class="active-blue rounded-xl p-2 flex flex-col items-center justify-center gap-0.5 text-white cursor-pointer">
                                        <i class="fa-solid fa-wifi text-xs"></i>
                                        <span class="text-[8px] font-bold leading-none truncate max-w-full">kiet dz</span>
                                    </button>
                                    <button id="cc-bt" onclick="toggleCcTile('cc-bt', 'Bluetooth')" class="active-blue rounded-xl p-2 flex items-center justify-center text-white cursor-pointer">
                                        <i class="fa-brands fa-bluetooth-b text-sm"></i>
                                    </button>
                                    <button id="cc-data" onclick="toggleCcTile('cc-data', 'Mạng 5G')" class="rounded-xl bg-white/10 p-2 flex flex-col items-center justify-center gap-0.5 text-white cursor-pointer">
                                        <i class="fa-solid fa-tower-broadcast text-xs"></i>
                                        <span class="text-[8px] font-bold leading-none truncate max-w-full">5G Pro</span>
                                    </button>
                                    <button id="cc-air" onclick="toggleCcTile('cc-air', 'Chế độ Máy bay')" class="rounded-xl bg-white/10 p-2 flex items-center justify-center text-white cursor-pointer">
                                        <i class="fa-solid fa-plane text-sm"></i>
                                    </button>
                                </div>

                                <!-- Trình phát nhạc "Thiên Lý Ơi" -->
                                <div class="glass-tile rounded-2xl p-2.5 flex flex-col justify-between text-white">
                                    <div class="flex items-center justify-between gap-1">
                                        <div class="flex items-center gap-1.5 min-w-0">
                                            <div class="w-7 h-7 rounded-lg bg-gradient-to-tr from-sky-500 to-indigo-600 flex items-center justify-center shrink-0 shadow">
                                                <i class="fa-solid fa-music text-[10px]"></i>
                                            </div>
                                            <div class="overflow-hidden">
                                                <div id="cc-music-title" class="text-[10px] font-extrabold truncate">Thiên Lý Ơi</div>
                                                <div id="cc-music-artist" class="text-[8px] text-sky-200 truncate">Lặp lại • Sẵn sàng</div>
                                            </div>
                                        </div>
                                        <label class="px-1.5 py-0.5 rounded bg-white/15 hover:bg-white/25 text-[8px] font-bold text-cyan-200 cursor-pointer shrink-0">
                                            Tệp
                                            <input type="file" accept="audio/*,video/*" onchange="loadCustomMediaFile(event)" class="hidden">
                                        </label>
                                    </div>
                                    <div class="w-full h-1 bg-white/20 rounded-full overflow-hidden my-1">
                                        <div id="cc-music-progress" class="h-full bg-cyan-300 rounded-full transition-all duration-200" style="width: 0%"></div>
                                    </div>
                                    <div class="flex items-center justify-around text-xs pt-0.5">
                                        <button onclick="restartMusicTrack()" class="opacity-80 hover:opacity-100 cursor-pointer p-1"><i class="fa-solid fa-backward-step"></i></button>
                                        <button id="cc-play-btn" onclick="toggleMusicPlay()" class="w-7 h-7 rounded-full bg-white/25 hover:bg-white/35 flex items-center justify-center cursor-pointer shadow"><i class="fa-solid fa-play"></i></button>
                                        <button onclick="toggleMusicLoop()" id="cc-loop-btn" class="text-cyan-300 opacity-100 cursor-pointer p-1"><i class="fa-solid fa-repeat"></i></button>
                                    </div>
                                </div>
                            </div>

                            <!-- Thanh trượt Độ Sáng & Âm Lượng -->
                            <div class="grid grid-cols-2 gap-2.5 mb-2.5">
                                <div class="glass-tile rounded-2xl p-2.5">
                                    <div class="flex items-center justify-between text-[10px] text-white font-semibold mb-1.5">
                                        <span><i class="fa-solid fa-sun text-amber-300 mr-1"></i>Độ sáng</span>
                                        <span id="cc-bright-val">85%</span>
                                    </div>
                                    <input type="range" min="20" max="100" value="85" oninput="setScreenBrightness(this.value)" class="w-full">
                                </div>

                                <div class="glass-tile rounded-2xl p-2.5">
                                    <div class="flex items-center justify-between text-[10px] text-white font-semibold mb-1.5">
                                        <span><i class="fa-solid fa-volume-high text-sky-300 mr-1"></i>Âm lượng</span>
                                        <span id="cc-vol-val">75%</span>
                                    </div>
                                    <input id="cc-vol-slider" type="range" min="0" max="100" value="75" oninput="setVolume(this.value)" class="w-full">
                                </div>
                            </div>

                            <!-- Các nút chức năng bổ sung -->
                            <div class="grid grid-cols-4 gap-2 mb-2.5">
                                <button id="cc-torch" onclick="toggleFlashlight()" class="glass-tile rounded-2xl py-2 flex flex-col items-center gap-1 text-white cursor-pointer">
                                    <i class="fa-solid fa-flashlight text-sm"></i>
                                    <span class="text-[9px] font-semibold">Đèn pin</span>
                                </button>
                                <button onclick="boostRamNow()" class="glass-tile rounded-2xl py-2 flex flex-col items-center gap-1 text-white cursor-pointer">
                                    <i class="fa-solid fa-rocket text-sm text-emerald-300"></i>
                                    <span class="text-[9px] font-semibold">Dọn RAM</span>
                                </button>
                                <button id="cc-perf" onclick="togglePerformanceMode()" class="glass-tile rounded-2xl py-2 flex flex-col items-center gap-1 text-white cursor-pointer">
                                    <i class="fa-solid fa-gauge-max text-sm text-amber-300"></i>
                                    <span class="text-[9px] font-semibold">Ép Xung</span>
                                </button>
                                <button onclick="toggleCoolerAttach()" class="glass-tile rounded-2xl py-2 flex flex-col items-center gap-1 text-white cursor-pointer">
                                    <i class="fa-solid fa-snowflake text-sm text-cyan-300"></i>
                                    <span class="text-[9px] font-semibold">Sò Lạnh</span>
                                </button>
                            </div>

                            <!-- Thông báo hệ thống -->
                            <div class="space-y-1.5">
                                <div class="glass-tile rounded-xl px-3 py-2 flex items-center justify-between text-white">
                                    <div class="flex items-center gap-2 min-w-0">
                                        <span class="w-6 h-6 rounded-lg bg-cyan-500/30 flex items-center justify-center text-cyan-300 text-xs shrink-0"><i class="fa-solid fa-snowflake"></i></span>
                                        <div class="truncate">
                                            <div class="text-[10px] font-extrabold">X16Pro Cooling Lab</div>
                                            <div class="text-[9px] text-slate-300 truncate">Sẵn sàng làm lạnh sâu xuống -30°C</div>
                                        </div>
                                    </div>
                                    <span class="text-[9px] text-slate-400 shrink-0">Bây giờ</span>
                                </div>
                                <div class="glass-tile rounded-xl px-3 py-2 flex items-center justify-between text-white">
                                    <div class="flex items-center gap-2 min-w-0">
                                        <span class="w-6 h-6 rounded-lg bg-emerald-500/30 flex items-center justify-center text-emerald-300 text-xs shrink-0"><i class="fa-solid fa-shield-halved"></i></span>
                                        <div class="truncate">
                                            <div class="text-[10px] font-extrabold">Face ID & Vân tay</div>
                                            <div class="text-[9px] text-slate-300 truncate">Bảo mật sinh trắc học đang hoạt động</div>
                                        </div>
                                    </div>
                                    <span class="text-[9px] text-slate-400 shrink-0">1p trước</span>
                                </div>
                            </div>
                        </div>

                        <div id="cc-close-handle" class="flex flex-col items-center gap-1 pt-2 pb-1 cursor-ns-resize select-none" onclick="closeControlCenter()">
                            <span class="text-[10px] text-white/80 font-semibold">Kéo lên hoặc chạm để đóng</span>
                            <div class="w-24 h-1.5 rounded-full bg-white/70"></div>
                        </div>
                    </div>

                    <!-- LỚP PHỦ ĐỘ SÁNG & ĐÈN PIN -->
                    <div id="brightness-dimmer" class="pointer-events-none absolute inset-0 z-30 bg-black transition-opacity duration-200" style="opacity: 0.1"></div>
                    <div id="flashlight-beam" class="pointer-events-none hidden absolute inset-0 z-25 bg-amber-100/20 mix-blend-screen"></div>

                    <!-- MÀN HÌNH KHÓA CHUẨN iOS: BƯỚC 1 MÀN HÌNH CHÍNH -> VUỐT LÊN HIỆN MẬT MÃ -> NHẬP ĐÚNG MỚI MỞ KHÓA -->
                    <div id="screen-off-overlay" class="hidden absolute inset-0 z-[55] bg-slate-950 overflow-hidden select-none">
                        <!-- Màn hình tối hẳn khi bấm nút nguồn tắt màn hình lúc đang khóa -->
                        <div id="lock-blackout-view" onclick="wakeLockScreen()" class="hidden absolute inset-0 z-30 bg-black flex flex-col items-center justify-center text-slate-500 cursor-pointer">
                            <div class="text-4xl font-thin text-slate-400 tracking-widest mb-2">09:41</div>
                            <p class="text-[11px] text-slate-500">Chạm màn hình hoặc bấm nút nguồn để bật sáng</p>
                        </div>

                        <!-- Hình nền màn hình khóa kín hoàn toàn (không xuyên thấu ứng dụng bên dưới) -->
                        <div class="absolute inset-0 bg-gradient-to-b from-slate-700 via-slate-800 to-zinc-900">
                            <div class="absolute inset-0 bg-[radial-gradient(circle_at_50%_38%,rgba(255,255,255,0.22),transparent_62%)]"></div>
                            <div class="absolute bottom-0 inset-x-0 h-44 bg-gradient-to-t from-black/75 to-transparent"></div>
                        </div>

                        <!-- BƯỚC 1: MÀN HÌNH KHÓA CHÍNH (HIỂN THỊ ĐỒNG HỒ LỚN + VUỐT LÊN) -->
                        <div id="lock-cover-view" class="relative z-10 w-full h-full flex flex-col justify-between px-5 pt-11 pb-4 text-white transition-all duration-300">
                            <div class="flex flex-col items-center text-center">
                                <div onclick="triggerFaceIdScan()" class="w-9 h-9 rounded-full bg-white/15 backdrop-blur-md border border-white/25 flex items-center justify-center mb-1.5 cursor-pointer hover:bg-white/25 transition" title="Chạm để quét Face ID">
                                    <i id="lock-cover-icon" class="fa-solid fa-lock text-xs text-white"></i>
                                </div>
                                <div id="lock-cover-hint" class="text-[11px] font-semibold text-white/85">Thứ 2, 14 thg 12</div>
                                <div id="aod-clock" class="text-6xl font-thin tracking-tight text-white mt-0.5 drop-shadow">09:41</div>
                            </div>

                            <!-- Giữa màn hình: Cảm biến vân tay giữ để quét, thả tay mất hiệu ứng -->
                            <div class="flex flex-col items-center gap-1.5 my-auto">
                                <div class="relative flex items-center justify-center">
                                    <span id="lock-fp-ripple-1" class="hidden pointer-events-none absolute inset-0 rounded-full border-2 border-cyan-300 fp-scan-ring"></span>
                                    <span id="lock-fp-ripple-2" class="hidden pointer-events-none absolute inset-0 rounded-full border border-sky-200 fp-scan-ring" style="animation-delay: 0.32s;"></span>
                                    <button id="lock-fingerprint-btn"
                                            onpointerdown="event.stopPropagation(); startFingerprintHold(event)"
                                            onpointerup="event.stopPropagation(); cancelFingerprintHold()"
                                            onpointerleave="cancelFingerprintHold()"
                                            onpointercancel="cancelFingerprintHold()"
                                            oncontextmenu="return false;"
                                            class="relative z-10 w-16 h-16 rounded-full bg-white/10 border-2 border-white/40 shadow-[0_0_24px_rgba(255,255,255,0.2)] flex items-center justify-center text-white text-3xl cursor-pointer backdrop-blur-md transition-all duration-150 touch-none">
                                        <i class="fa-solid fa-fingerprint pointer-events-none"></i>
                                    </button>
                                </div>
                                <span id="lock-fp-hint" class="text-[10px] text-white/80 font-medium">Chạm giữ vân tay để quét hoặc vuốt lên nhập mã</span>
                            </div>

                            <!-- Đáy màn hình khóa: Đèn pin, Thanh vuốt lên, Camera -->
                            <div class="space-y-3">
                                <div class="flex items-center justify-between px-3">
                                    <button onclick="event.stopPropagation(); toggleFlashlight()" class="w-11 h-11 rounded-full bg-black/40 hover:bg-black/60 border border-white/20 backdrop-blur-md flex items-center justify-center text-white text-sm active:scale-90 cursor-pointer transition" title="Đèn pin">
                                        <i class="fa-solid fa-flashlight"></i>
                                    </button>
                                    <button onclick="event.stopPropagation(); showLockPasscodeStep()" class="px-4 py-2 rounded-full bg-white/15 hover:bg-white/25 border border-white/25 backdrop-blur-md text-[11px] font-bold text-white cursor-pointer transition">
                                        <i class="fa-solid fa-chevron-up mr-1"></i>Vuốt lên mở khóa
                                    </button>
                                    <button onclick="event.stopPropagation(); showPhoneToast('Mở nhanh Camera từ màn hình khóa')" class="w-11 h-11 rounded-full bg-black/40 hover:bg-black/60 border border-white/20 backdrop-blur-md flex items-center justify-center text-white text-sm active:scale-90 cursor-pointer transition" title="Camera">
                                        <i class="fa-solid fa-camera"></i>
                                    </button>
                                </div>
                                <div onclick="event.stopPropagation(); showLockPasscodeStep()" class="w-full flex flex-col items-center gap-1 cursor-pointer">
                                    <div class="w-32 h-1.5 rounded-full bg-white shadow"></div>
                                </div>
                            </div>
                        </div>

                        <!-- BƯỚC 2: GIAO DIỆN NHẬP MẬT MÃ (HIỆN RA SAU KHI VUỐT LÊN) -->
                        <div id="lock-passcode-view" class="hidden relative z-20 w-full h-full bg-slate-950/92 backdrop-blur-2xl flex flex-col justify-between p-5 pt-12 pb-5 text-white">
                            <div class="flex flex-col items-center text-center">
                                <div id="lock-faceid-box" onclick="triggerFaceIdScan()" class="w-12 h-12 rounded-2xl bg-white/10 border border-white/20 flex items-center justify-center mb-2 cursor-pointer hover:bg-white/20 transition">
                                    <i id="lock-faceid-icon" class="fa-solid fa-face-smile text-2xl text-emerald-400"></i>
                                </div>
                                <div id="lock-status-msg" class="text-xs font-extrabold text-white">Nhập mật mã</div>
                                <div id="lock-dots" class="flex items-center justify-center gap-3.5 mt-3"></div>
                            </div>

                            <!-- Bàn phím số 4 số / 6 số -->
                            <div id="lock-passcode-area" class="flex flex-col items-center my-auto">
                                <div class="grid grid-cols-3 gap-3">
                                    <button onclick="pressLockDigit('1')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">1</button>
                                    <button onclick="pressLockDigit('2')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">2</button>
                                    <button onclick="pressLockDigit('3')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">3</button>
                                    <button onclick="pressLockDigit('4')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">4</button>
                                    <button onclick="pressLockDigit('5')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">5</button>
                                    <button onclick="pressLockDigit('6')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">6</button>
                                    <button onclick="pressLockDigit('7')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">7</button>
                                    <button onclick="pressLockDigit('8')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">8</button>
                                    <button onclick="pressLockDigit('9')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">9</button>
                                    <button onclick="triggerFaceIdScan()" title="Quét Face ID" class="w-[56px] h-[56px] rounded-full bg-emerald-500/20 hover:bg-emerald-500/35 border border-emerald-400/40 text-emerald-300 text-lg flex items-center justify-center cursor-pointer transition">
                                        <i class="fa-solid fa-face-smile"></i>
                                    </button>
                                    <button onclick="pressLockDigit('0')" class="w-[56px] h-[56px] rounded-full bg-white/15 hover:bg-white/25 active:scale-90 text-xl font-bold text-white cursor-pointer transition">0</button>
                                    <button onclick="deleteLockDigit()" title="Xóa số" class="w-[56px] h-[56px] rounded-full bg-white/10 hover:bg-white/20 text-slate-200 text-base flex items-center justify-center cursor-pointer transition">
                                        <i class="fa-solid fa-delete-left"></i>
                                    </button>
                                </div>
                            </div>

                            <div class="flex items-center justify-between px-4 text-xs font-bold">
                                <button onpointerdown="startFingerprintHold(event)" onpointerup="cancelFingerprintHold()" onpointerleave="cancelFingerprintHold()" onpointercancel="cancelFingerprintHold()" class="text-cyan-300 hover:text-cyan-200 flex items-center gap-1.5 py-1.5 px-2.5 rounded-full bg-cyan-500/15 border border-cyan-400/30 cursor-pointer touch-none">
                                    <i class="fa-solid fa-fingerprint"></i> Giữ Vân tay
                                </button>
                                <button onclick="backToLockCover()" class="text-slate-300 hover:text-white py-1.5 px-2.5 cursor-pointer">
                                    Hủy
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- HIỆU ỨNG CHÁY NỔ DO QUÁ NHIỆT -->
                    <div id="explosion-overlay" class="hidden absolute inset-0 z-50 bg-gradient-to-b from-red-950 via-black to-slate-950 flex flex-col items-center justify-center p-6 text-center">
                        <div class="w-20 h-20 rounded-full bg-rose-600/30 border-2 border-rose-500 flex items-center justify-center mb-4 animate-bounce">
                            <i class="fa-solid fa-explosion text-4xl text-rose-400"></i>
                        </div>
                        <h3 class="text-lg font-black text-rose-400 uppercase tracking-wide">Thiết Bị Đã Phát Nổ!</h3>
                        <p id="explosion-reason" class="text-xs text-slate-300 mt-2 leading-relaxed">
                            Nhiệt độ SoC vượt ngưỡng 105°C gây phồng pin và cháy bo mạch chủ.
                        </p>
                        <button onclick="repairDevice()" class="mt-5 px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs shadow-lg shadow-emerald-500/30 transition cursor-pointer">
                            <i class="fa-solid fa-screwdriver-wrench mr-1.5"></i>Khôi Phục & Thay Linh Kiện Mới
                        </button>
                    </div>

                    <!-- Thông báo nổi nhỏ (Toast) bên trong điện thoại -->
                    <div id="phone-toast" class="pointer-events-none opacity-0 absolute bottom-16 left-1/2 -translate-x-1/2 z-[60] px-3.5 py-1.5 rounded-full bg-slate-900/95 border border-white/20 text-[11px] font-semibold text-white shadow-xl transition-opacity duration-200 whitespace-nowrap">
                        Thông báo
                    </div>

                    <!-- Thanh điều hướng Home Bar dưới đáy -->
                    <div onclick="goHome()" class="relative z-30 w-full py-1.5 flex justify-center cursor-pointer">
                        <div class="w-28 h-1 rounded-full bg-white/50 hover:bg-white transition"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- CỘT PHẢI: BẢNG ĐIỀU KHIỂN PHẦN CỨNG & MÔ PHỎNG TẢI -->
        <section class="lg:col-span-6 w-full flex flex-col gap-4">
            <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-4 shadow-xl">
                <div class="flex items-center justify-between mb-3">
                    <h2 class="text-sm font-extrabold text-white flex items-center gap-2">
                        <i class="fa-solid fa-sliders text-sky-400"></i> Cấu Hình Phần Cứng
                    </h2>
                    <span class="text-[11px] text-slate-400">Tùy chỉnh trực tiếp</span>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mb-3">
                    <div>
                        <label class="block text-[11px] text-slate-400 font-semibold mb-1">Tên điện thoại</label>
                        <input id="input-device-name" type="text" value="Galaxy S26 Ultra" oninput="updateDeviceName(this.value)" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs font-bold text-white focus:outline-none focus:border-sky-500">
                    </div>
                    <div>
                        <label class="block text-[11px] text-slate-400 font-semibold mb-1">Chọn nhanh mẫu máy</label>
                        <select id="select-preset" onchange="applyPreset(this.value)" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-2.5 py-2 text-xs font-semibold text-sky-300 focus:outline-none focus:border-sky-500 cursor-pointer">
                            <option value="s26">Galaxy S26 Ultra (SD 8 Elite Gen 5)</option>
                            <option value="ip18">iPhone 18 Pro Max (Apple A20 Pro)</option>
                            <option value="rog10">ROG Phone 10 Pro (SD 8 Elite Gen 5)</option>
                            <option value="vivo_x300">Vivo X300 Pro (Dimensity 9500)</option>
                            <option value="sd6elite">POCO F8 Pro (Snapdragon 6 Elite)</option>
                            <option value="sd5elite">Redmi Turbo 5 (Snapdragon 5 Elite)</option>
                            <option value="pixel11">Pixel 11 Pro XL (Tensor G6)</option>
                            <option value="redmi_note">Redmi Note 14 (Helio G99)</option>
                        </select>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-[11px] text-slate-400 font-semibold mb-1">Vi xử lý (SoC)</label>
                        <select id="select-chip" onchange="handleChipSelect(this.value)" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-2.5 py-2 text-xs font-semibold text-amber-300 focus:outline-none focus:border-sky-500 cursor-pointer">
                            <option value="SD 8 Elite Gen 5|3nm|4.80 GHz|1.02|1.36">SD 8 Elite Gen 5 (Đầu bảng)</option>
                            <option value="Apple A20 Pro|2nm|4.45 GHz|0.95|1.28">Apple A20 Pro (Siêu mượt)</option>
                            <option value="Dimensity 9500|3nm|4.35 GHz|1.05|1.22">Dimensity 9500 (Flagship)</option>
                            <option value="Snapdragon 6 Elite|3nm|4.10 GHz|1.04|1.14">Snapdragon 6 Elite (Cận cao cấp)</option>
                            <option value="Snapdragon 5 Elite|4nm|3.85 GHz|1.06|1.06">Snapdragon 5 Elite (Tầm trung mạnh)</option>
                            <option value="Tensor G6|3nm|3.90 GHz|1.18|0.92">Google Tensor G6 (Tầm cao)</option>
                            <option value="Helio G99|6nm|2.20 GHz|1.15|0.55">MediaTek Helio G99 (Phổ thông)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[11px] text-slate-400 font-semibold mb-1">Dung lượng RAM</label>
                        <select id="select-ram" onchange="updateRamCapacity(this.value)" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-2.5 py-2 text-xs font-semibold text-indigo-300 focus:outline-none focus:border-sky-500 cursor-pointer">
                            <option value="4">4 GB RAM</option>
                            <option value="8">8 GB RAM</option>
                            <option value="12">12 GB RAM</option>
                            <option value="16" selected>16 GB RAM (Flagship)</option>
                            <option value="24">24 GB RAM (Gaming Pro)</option>
                        </select>
                    </div>
                </div>
            </div>

            <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-4 shadow-xl">
                <div class="flex items-center justify-between mb-2">
                    <h2 class="text-sm font-extrabold text-white flex items-center gap-2">
                        <i class="fa-solid fa-fire text-rose-400"></i> Thử Tải & Nhiệt Độ Hệ Thống
                    </h2>
                    <span id="panel-thermal-state" class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300">Mát mẻ</span>
                </div>

                <div class="mb-3">
                    <div class="flex justify-between text-xs mb-1">
                        <span class="text-slate-300 font-semibold">Mức tải CPU / GPU thủ công</span>
                        <span id="panel-cpu-val" class="font-extrabold text-sky-400">18%</span>
                    </div>
                    <input id="slider-cpu-load" type="range" min="5" max="100" value="18" oninput="setManualCpuLoad(this.value)" class="w-full">
                </div>

                <div class="grid grid-cols-3 gap-2 mb-3">
                    <button onclick="setManualCpuLoad(15)" class="py-2 px-2 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-500/30 text-emerald-300 text-xs font-bold transition cursor-pointer">
                        <i class="fa-solid fa-snowflake mr-1"></i>Nghỉ Ngơi
                    </button>
                    <button onclick="setManualCpuLoad(65)" class="py-2 px-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/30 text-amber-300 text-xs font-bold transition cursor-pointer">
                        <i class="fa-solid fa-gamepad mr-1"></i>Chơi Game
                    </button>
                    <button onclick="triggerOverheatStress()" class="py-2 px-2 rounded-xl bg-rose-500/20 hover:bg-rose-500/30 border border-rose-500/40 text-rose-300 text-xs font-bold transition cursor-pointer">
                        <i class="fa-solid fa-radiation mr-1"></i>Ép Quá Nhiệt
                    </button>
                </div>

                <div class="grid grid-cols-3 gap-2 bg-slate-950/90 border border-slate-800 rounded-xl p-2.5 text-center">
                    <div>
                        <div class="text-[10px] text-slate-400">Nhiệt độ SoC</div>
                        <div id="metric-temp" class="text-sm font-black text-emerald-400 mt-0.5">36.0°C</div>
                    </div>
                    <div class="border-x border-slate-800">
                        <div class="text-[10px] text-slate-400">Tốc độ khung hình</div>
                        <div id="metric-fps" class="text-sm font-black text-sky-400 mt-0.5">120 FPS</div>
                    </div>
                    <div>
                        <div class="text-[10px] text-slate-400">Mức ngốn RAM</div>
                        <div id="metric-ram" class="text-sm font-black text-indigo-400 mt-0.5">4.2 / 16 GB</div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <script>
        function generateTiktokVideos() {
            const authors = ['@kietdz.tech', '@lienquan.pro', '@chip.lab', '@solanh.x16', '@review.dienthoai', '@chill.nhac', '@gaming.vn', '@ai.studio'];
            const topics = [
                'Test Sò lạnh X16Pro 30W đóng băng mặt lưng khi chiến Genshin Max Settings! ❄️🔥',
                'Combo 3 chiêu + ném bom hủy diệt trong Liên Quân Arena ⚔️💣',
                'So sánh Snapdragon 8 Elite Gen 5 vs Snapdragon 6 Elite khi ép xung 100% CPU 💥',
                'Đêm mưa nghe giai điệu chill trên Dynamic Island 🌧️🎶',
                'Thử thách đo điểm AnTuTu trên ROG Phone 10 Pro gắn tản nhiệt 24GB RAM 🏆',
                'Soi linh kiện buồng hơi Vapor Chamber và pin Silicon-Carbon bên trong máy 🔬',
                'Trải nghiệm vuốt mượt 120Hz và bật chế độ Ép Xung cực hạn ⚡',
                'Kiểm tra độ ổn định FPS sau 30 phút combat tổng liên tục 🎮'
            ];
            const gradients = [
                'from-sky-900 via-indigo-950 to-slate-950',
                'from-amber-900 via-orange-950 to-slate-950',
                'from-rose-900 via-purple-950 to-slate-950',
                'from-emerald-900 via-teal-950 to-slate-950',
                'from-cyan-900 via-blue-950 to-slate-950',
                'from-fuchsia-900 via-slate-900 to-black'
            ];
            const icons = ['fa-snowflake', 'fa-khanda', 'fa-microchip', 'fa-music', 'fa-gauge-high', 'fa-fire-flame-curved', 'fa-bolt', 'fa-gamepad'];
            const colors = ['text-cyan-300', 'text-amber-300', 'text-rose-300', 'text-emerald-300', 'text-sky-300', 'text-purple-300'];
            const scales = [
                [261.63, 293.66, 329.63, 392.00, 440.00],
                [293.66, 329.63, 392.00, 440.00, 523.25],
                [220.00, 261.63, 329.63, 392.00, 493.88],
                [246.94, 293.66, 369.99, 440.00, 587.33],
                [196.00, 246.94, 293.66, 369.99, 440.00],
                [233.08, 277.18, 349.23, 415.30, 523.25]
            ];
            const genres = [
                { name: 'Vinahouse Bass Remix', wave: 'sawtooth', bass: 65.41, tempo: 185 },
                { name: 'Chill Lo-Fi Piano', wave: 'triangle', bass: 82.41, tempo: 260 },
                { name: 'Cyberpunk Synthwave', wave: 'square', bass: 73.42, tempo: 205 },
                { name: 'Phonk Drift Beat', wave: 'sawtooth', bass: 55.00, tempo: 175 },
                { name: 'Acoustic Guitar Ballad', wave: 'sine', bass: 87.31, tempo: 280 },
                { name: 'Future Bass Drop', wave: 'triangle', bass: 61.74, tempo: 195 },
                { name: 'Trap Gaming Beat', wave: 'sawtooth', bass: 58.27, tempo: 190 },
                { name: 'Deep House Night', wave: 'sine', bass: 73.42, tempo: 220 }
            ];
            const songTitles = [
                'Thiên Lý Ơi (EDM Remix)',
                'Đêm Mưa Thành Phố (Lo-Fi)',
                'Chiến Thần Arena (Phonk)',
                'Băng Giá X16Pro (Synth)',
                'Ánh Sao Đêm Nay (Piano)',
                'Bùng Nổ FPS (Future Bass)',
                'Gió Cuốn Mây Bay (Chill)',
                'Nhịp Đập Gaming (Trap)'
            ];

            const list = [];
            for (let i = 0; i < 100; i++) {
                const g = genres[i % genres.length];
                const st = songTitles[(i + Math.floor(i / 8)) % songTitles.length];
                list.push({
                    id: i + 1,
                    author: authors[i % authors.length],
                    title: `[Video #${i + 1}] ${topics[i % topics.length]} #xuhuong #video${i + 1}`,
                    music: `${st} • ${g.name} (#${i + 1})`,
                    genre: g.name,
                    waveType: g.wave,
                    bassFreq: g.bass * (1 + (i % 5) * 0.06),
                    gradient: gradients[i % gradients.length],
                    icon: icons[i % icons.length],
                    iconColor: colors[i % colors.length],
                    likes: 12500 + ((i * 7919) % 450000),
                    comments: 320 + ((i * 419) % 12000),
                    shares: 840 + ((i * 613) % 25000),
                    liked: false,
                    followed: false,
                    scale: scales[i % scales.length],
                    tempo: g.tempo + (i % 4) * 12,
                    seed: i + 1,
                    commentList: [
                        { user: '@minh.tech', text: 'Nhạc cuốn quá, sò lạnh quay tít mù luôn! ❄️🎶', positive: true },
                        { user: '@linh.gamer', text: 'Quá hay bạn ơi, thả tim liền ❤️', positive: true }
                    ]
                });
            }
            return list;
        }

        const state = {
            deviceName: 'Galaxy S26 Ultra',
            chipName: 'SD 8 Elite Gen 5',
            chipProcess: '3nm',
            chipClock: '4.80 GHz',
            chipHeatFactor: 1.02,
            chipPerfFactor: 1.36,
            ramTotal: 16,
            ramUsed: 4.2,
            cpuLoad: 18,
            temperature: 36.0,
            fps: 120,
            battery: 88,
            brightness: 85,
            volume: 75,
            screenOn: true,
            flashlight: false,
            xrayMode: false,
            exploded: false,
            screenBlackout: false,
            currentApp: null,
            dynamicIslandExpanded: false,
            lastDiStateKey: '',

            music: {
                isPlaying: false,
                loop: true,
                title: 'Thiên Lý Ơi',
                artist: 'Lặp lại liên tục',
                customUrl: null
            },

            coolerAttached: false,
            coolerPowered: true,
            coolerWatts: 27,
            coolerOverclock: false,
            coolerMode: 'extreme',

            flappy: { birdY: 110, velocity: 0, pipeX: 280, gapY: 110, score: 0 },

            moba: {
                px: 65,
                py: 95,
                dirX: 1,
                dirY: 0,
                angle: 0,
                enemyHp: 200,
                enemyMaxHp: 200,
                cd1: 0,
                cd2: 0,
                cd3: 0,
                projectiles: [],
                bombs: [],
                graphics: 'normal',
                swordDrawn: false,
                swordTimer: 0
            },

            tiktok: {
                currentIndex: 0,
                history: [0],
                historyPos: 0,
                soundOn: true,
                showComments: false,
                positivePresets: [
                    'Quá đỉnh luôn bạn ơi! 🔥❤️',
                    'Sò lạnh X16Pro mát cực đã! ❄️👏',
                    'Video hay quá, ủng hộ bạn 100 điểm! 🌟',
                    'Test chi tiết và mượt mà thật sự! 👍',
                    'Chúc kênh ngày càng phát triển nhé! 🚀✨'
                ],
                videos: generateTiktokVideos()
            },

            benchmark: {
                running: false,
                progress: 0,
                stage: 'Sẵn sàng đo điểm',
                lastResult: null,
                timerId: null
            },

            settings: {
                subpage: null,
                search: '',
                airplane: false,
                wifi: true,
                wifiName: 'kiet dz 5G',
                bluetooth: true,
                cellular: true,
                hotspot: false,
                lowPower: false,
                darkMode: true,
                trueTone: true,
                wallpaperIdx: 0,
                haptics: true,
                focusMode: 'Không làm phiền',
                security: {
                    faceIdEnabled: true,
                    fingerprintEnabled: true,
                    passcodeEnabled: true,
                    passcodeLength: 4,
                    passcode: '1234',
                    inputBuffer: ''
                }
            }
        };

        let audioCtx = null;
        function playBeep(freq = 520, duration = 0.06) {
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.state === 'suspended') audioCtx.resume();
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sine';
                osc.frequency.value = freq;
                gain.gain.value = (state.volume / 100) * 0.08;
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start();
                osc.stop(audioCtx.currentTime + duration);
            } catch (e) {}
        }

        function showPhoneToast(msg) {
            const toast = document.getElementById('phone-toast');
            if (!toast) return;
            toast.textContent = msg;
            toast.classList.remove('opacity-0');
            toast.classList.add('opacity-100');
            clearTimeout(toast._t);
            toast._t = setTimeout(() => {
                toast.classList.remove('opacity-100');
                toast.classList.add('opacity-0');
            }, 1800);
        }

        // ================= TRÌNH PHÁT NHẠC "THIÊN LÝ ƠI" =================
        let musicAudioEl = null;
        let defaultThienLyUrl = null;

        function buildThienLyWavBlobUrl() {
            if (defaultThienLyUrl) return defaultThienLyUrl;
            const sampleRate = 22050;
            const melody = [
                [329.63, 0.35], [392.00, 0.35], [440.00, 0.55], [392.00, 0.35],
                [329.63, 0.35], [293.66, 0.35], [329.63, 0.70], [0, 0.20],
                [329.63, 0.35], [392.00, 0.35], [440.00, 0.50], [523.25, 0.45],
                [493.88, 0.45], [440.00, 0.45], [392.00, 0.80], [0, 0.25],
                [440.00, 0.35], [523.25, 0.35], [587.33, 0.55], [523.25, 0.35],
                [440.00, 0.35], [392.00, 0.35], [440.00, 0.75], [0, 0.20]
            ];
            const totalSamples = Math.floor(melody.reduce((acc, [, d]) => acc + d, 0) * sampleRate);
            const buffer = new ArrayBuffer(44 + totalSamples * 2);
            const view = new DataView(buffer);
            const writeStr = (offset, str) => { for (let i = 0; i < str.length; i++) view.setUint8(offset + i, str.charCodeAt(i)); };
            writeStr(0, 'RIFF'); view.setUint32(4, 36 + totalSamples * 2, true); writeStr(8, 'WAVE');
            writeStr(12, 'fmt '); view.setUint32(16, 16, true); view.setUint16(20, 1, true); view.setUint16(22, 1, true);
            view.setUint32(24, sampleRate, true); view.setUint32(28, sampleRate * 2, true); view.setUint16(32, 2, true); view.setUint16(34, 16, true);
            writeStr(36, 'data'); view.setUint32(40, totalSamples * 2, true);

            let offset = 44;
            for (const [freq, dur] of melody) {
                const count = Math.floor(dur * sampleRate);
                for (let i = 0; i < count; i++) {
                    const t = i / sampleRate;
                    let sample = 0;
                    if (freq > 0) {
                        const env = Math.min(1, t * 25) * Math.exp(-t * 2.4);
                        sample = (Math.sin(2 * Math.PI * freq * t) * 0.55 + Math.sin(2 * Math.PI * freq * 2 * t) * 0.2) * env;
                    }
                    view.setInt16(offset, Math.max(-1, Math.min(1, sample)) * 26000, true);
                    offset += 2;
                }
            }
            defaultThienLyUrl = URL.createObjectURL(new Blob([buffer], { type: 'audio/wav' }));
            return defaultThienLyUrl;
        }

        function ensureMusicAudio() {
            if (!musicAudioEl) {
                musicAudioEl = document.createElement('audio');
                musicAudioEl.loop = state.music.loop;
                musicAudioEl.src = state.music.customUrl || buildThienLyWavBlobUrl();
                musicAudioEl.addEventListener('timeupdate', () => {
                    const bar = document.getElementById('cc-music-progress');
                    if (bar && musicAudioEl.duration) bar.style.width = `${(musicAudioEl.currentTime / musicAudioEl.duration) * 100}%`;
                });
            }
            musicAudioEl.volume = state.volume / 100;
            musicAudioEl.loop = state.music.loop;
            return musicAudioEl;
        }

        function loadCustomMediaFile(event) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;
            const url = URL.createObjectURL(file);
            state.music.customUrl = url;
            state.music.title = file.name.replace(/\.[^/.]+$/, '');
            const audio = ensureMusicAudio();
            audio.src = url;
            audio.play().then(() => { state.music.isPlaying = true; updateMusicUi(); }).catch(() => {});
        }

        function toggleMusicPlay() {
            const audio = ensureMusicAudio();
            if (state.music.isPlaying) {
                audio.pause();
                state.music.isPlaying = false;
                updateMusicUi();
            } else {
                stopTiktokMusic();
                audio.play().then(() => {
                    state.music.isPlaying = true;
                    updateMusicUi();
                    showPhoneToast(`Đang phát: ${state.music.title}`);
                }).catch(() => {});
            }
        }

        function restartMusicTrack() {
            const audio = ensureMusicAudio();
            audio.currentTime = 0;
            if (!state.music.isPlaying) toggleMusicPlay();
        }

        function toggleMusicLoop() {
            state.music.loop = !state.music.loop;
            if (musicAudioEl) musicAudioEl.loop = state.music.loop;
            updateMusicUi();
        }

        function updateMusicUi() {
            const titleEl = document.getElementById('cc-music-title');
            const artistEl = document.getElementById('cc-music-artist');
            const playBtn = document.getElementById('cc-play-btn');
            if (titleEl) titleEl.textContent = state.music.title;
            if (artistEl) artistEl.textContent = state.music.isPlaying ? 'Đang phát • Lặp lại' : 'Tạm dừng • Lặp lại';
            if (playBtn) playBtn.innerHTML = state.music.isPlaying ? '<i class="fa-solid fa-pause"></i>' : '<i class="fa-solid fa-play"></i>';
            state.lastDiStateKey = '';
            updateDynamicIsland();
        }

        // ================= TÙY CHỈNH PHẦN CỨNG =================
        function updateDeviceName(val) {
            state.deviceName = val.trim() || 'Smartphone Custom';
            document.getElementById('home-device-name').textContent = state.deviceName;
        }

        function applyPreset(preset) {
            const nameInput = document.getElementById('input-device-name');
            const chipSel = document.getElementById('select-chip');
            const ramSel = document.getElementById('select-ram');
            const map = {
                s26: ['Galaxy S26 Ultra', 0, '16'],
                ip18: ['iPhone 18 Pro Max', 1, '12'],
                rog10: ['ROG Phone 10 Pro', 0, '24'],
                vivo_x300: ['Vivo X300 Pro', 2, '16'],
                sd6elite: ['POCO F8 Pro', 3, '12'],
                sd5elite: ['Redmi Turbo 5', 4, '12'],
                pixel11: ['Pixel 11 Pro XL', 5, '12'],
                redmi_note: ['Redmi Note 14', 6, '8']
            };
            const item = map[preset] || map.s26;
            nameInput.value = item[0];
            chipSel.selectedIndex = item[1];
            ramSel.value = item[2];
            updateDeviceName(item[0]);
            handleChipSelect(chipSel.value);
            updateRamCapacity(item[2]);
        }

        function handleChipSelect(val) {
            const [name, proc, clock, heat, perf] = val.split('|');
            state.chipName = name;
            state.chipProcess = proc;
            state.chipClock = clock;
            state.chipHeatFactor = parseFloat(heat);
            state.chipPerfFactor = parseFloat(perf || '1.0');
            document.getElementById('home-chip-label').innerHTML = `<i class="fa-solid fa-microchip text-sky-400 mr-1"></i>${state.chipName} • ${state.ramTotal}GB`;
            document.getElementById('xray-soc-name').textContent = state.chipName;
            showPhoneToast(`Chip ${state.chipName}`);
        }

        function updateRamCapacity(val) {
            state.ramTotal = parseInt(val, 10);
            document.getElementById('home-chip-label').innerHTML = `<i class="fa-solid fa-microchip text-sky-400 mr-1"></i>${state.chipName} • ${state.ramTotal}GB`;
            document.getElementById('xray-ram-cap').textContent = `${state.ramTotal} GB RAM`;
        }

        function setManualCpuLoad(val) {
            state.cpuLoad = parseInt(val, 10);
            document.getElementById('slider-cpu-load').value = state.cpuLoad;
            document.getElementById('panel-cpu-val').textContent = `${state.cpuLoad}%`;
        }

        function triggerOverheatStress() {
            setManualCpuLoad(100);
            if (!(state.coolerAttached && state.coolerPowered)) {
                state.temperature = Math.max(state.temperature, 89);
                showPhoneToast('CẢNH BÁO: Ép xung 100% không tản nhiệt!');
            } else {
                showPhoneToast('Sò lạnh X16Pro đang kìm nhiệt ép xung!');
            }
        }

        // ================= ĐIỀU KHIỂN TRUNG TÂM ĐIỀU KHIỂN & MÀN HÌNH =================
        function openControlCenter() {
            const cc = document.getElementById('control-center');
            cc.classList.remove('hidden', 'pointer-events-none');
            cc.classList.add('pointer-events-auto');
            cc.style.transition = 'transform 0.28s cubic-bezier(0.22, 1, 0.36, 1)';
            requestAnimationFrame(() => { cc.style.transform = 'translateY(0%)'; });
            playBeep(620, 0.04);
        }

        function closeControlCenter() {
            const cc = document.getElementById('control-center');
            cc.classList.remove('pointer-events-auto');
            cc.classList.add('pointer-events-none');
            cc.style.transition = 'transform 0.25s cubic-bezier(0.22, 1, 0.36, 1)';
            cc.style.transform = 'translateY(-100%)';
            setTimeout(() => {
                if (cc.style.transform === 'translateY(-100%)') cc.classList.add('hidden');
            }, 260);
            playBeep(440, 0.04);
        }

        function toggleCcTile(id, label) {
            const el = document.getElementById(id);
            const active = el.classList.toggle('active-blue');
            if (!active) el.classList.add('bg-white/10');
            else el.classList.remove('bg-white/10');
            showPhoneToast(`${label}: ${active ? 'Bật' : 'Tắt'}`);
            playBeep(active ? 700 : 480, 0.04);
        }

        function setScreenBrightness(val) {
            state.brightness = parseInt(val, 10);
            document.getElementById('cc-bright-val').textContent = `${state.brightness}%`;
            const opacity = Math.max(0, (100 - state.brightness) * 0.0075);
            document.getElementById('brightness-dimmer').style.opacity = opacity.toFixed(2);
        }

        function setVolume(val) {
            state.volume = parseInt(val, 10);
            document.getElementById('cc-vol-val').textContent = `${state.volume}%`;
            const slider = document.getElementById('cc-vol-slider');
            if (slider) slider.value = state.volume;
            if (musicAudioEl) musicAudioEl.volume = state.volume / 100;
            showPhoneToast(`Âm lượng: ${state.volume}%`);
        }

        function adjustVolume(delta) {
            const next = Math.max(0, Math.min(100, state.volume + delta));
            setVolume(next);
            playBeep(540 + next * 3, 0.04);
        }

        // ================= MÀN HÌNH KHÓA: FACE ID, VÂN TAY & MẬT MÃ 4 SỐ / 6 SỐ =================
        function lockDeviceNow() {
            if (state.exploded) return;
            state.screenOn = false;
            state.screenBlackout = false;
            state.settings.security.inputBuffer = '';
            const blackout = document.getElementById('lock-blackout-view');
            if (blackout) blackout.classList.add('hidden');
            backToLockCover();
            renderLockScreenUi();
            document.getElementById('screen-off-overlay').classList.remove('hidden');
            playBeep(380, 0.05);
        }

        function wakeLockScreen() {
            state.screenBlackout = false;
            const blackout = document.getElementById('lock-blackout-view');
            if (blackout) blackout.classList.add('hidden');
            backToLockCover();
            renderLockScreenUi();
            playBeep(620, 0.04);
        }

        function toggleScreenPower() {
            if (state.exploded) return;
            // Nếu đang mở máy -> khóa máy ngay
            if (state.screenOn) {
                lockDeviceNow();
                return;
            }
            // Nếu đang ở màn hình khóa -> bấm nút nguồn sẽ tắt đen / bật sáng lại màn hình khóa (KHÔNG tự mở khóa)
            state.screenBlackout = !state.screenBlackout;
            const blackout = document.getElementById('lock-blackout-view');
            if (state.screenBlackout) {
                cancelFingerprintHold();
                if (blackout) blackout.classList.remove('hidden');
                playBeep(340, 0.04);
            } else {
                wakeLockScreen();
            }
        }

        let fpHoldTimer = null;
        function showLockPasscodeStep() {
            const cover = document.getElementById('lock-cover-view');
            const passView = document.getElementById('lock-passcode-view');
            if (cover) cover.classList.add('hidden');
            if (passView) passView.classList.remove('hidden');
            state.settings.security.inputBuffer = '';
            renderLockScreenUi();
            playBeep(660, 0.04);
        }

        function backToLockCover() {
            const cover = document.getElementById('lock-cover-view');
            const passView = document.getElementById('lock-passcode-view');
            if (passView) passView.classList.add('hidden');
            if (cover) cover.classList.remove('hidden');
            state.settings.security.inputBuffer = '';
            renderLockScreenUi();
        }

        function unlockPhoneSuccess(methodLabel) {
            state.screenOn = true;
            state.screenBlackout = false;
            state.settings.security.inputBuffer = '';
            cancelFingerprintHold();
            const blackout = document.getElementById('lock-blackout-view');
            if (blackout) blackout.classList.add('hidden');
            const lockEl = document.getElementById('screen-off-overlay');
            if (lockEl) lockEl.classList.add('hidden');
            showPhoneToast(`Đã mở khóa bằng ${methodLabel}!`);
            playBeep(880, 0.07);
        }

        function renderLockScreenUi() {
            const sec = state.settings.security;
            const dotsEl = document.getElementById('lock-dots');
            const passArea = document.getElementById('lock-passcode-area');
            const fpBtn = document.getElementById('lock-fingerprint-btn');
            const fpHint = document.getElementById('lock-fp-hint');
            const faceIcon = document.getElementById('lock-faceid-icon');
            const msgEl = document.getElementById('lock-status-msg');
            const coverHint = document.getElementById('lock-cover-hint');

            if (passArea) passArea.classList.toggle('hidden', !sec.passcodeEnabled);
            if (fpBtn) fpBtn.classList.toggle('opacity-30', !sec.fingerprintEnabled);
            if (fpHint) fpHint.textContent = sec.fingerprintEnabled ? 'Chạm giữ vân tay để quét hoặc vuốt lên nhập mã' : 'Vân tay đang tắt trong Cài đặt';
            if (faceIcon) faceIcon.className = `fa-solid fa-face-smile text-2xl ${sec.faceIdEnabled ? 'text-emerald-400' : 'text-slate-500'}`;
            if (coverHint) coverHint.textContent = 'Thứ 2, 14 thg 12';
            if (msgEl) {
                msgEl.textContent = sec.passcodeEnabled
                    ? `Nhập mật mã ${sec.passcodeLength} số`
                    : 'Chạm Face ID hoặc giữ Vân tay để mở khóa';
            }

            if (dotsEl && sec.passcodeEnabled) {
                let html = '';
                for (let i = 0; i < sec.passcodeLength; i++) {
                    const filled = i < sec.inputBuffer.length;
                    html += `<span class="w-3.5 h-3.5 rounded-full border border-white transition ${filled ? 'bg-white scale-110' : 'bg-transparent'}"></span>`;
                }
                dotsEl.innerHTML = html;
            }
        }

        function startFingerprintHold(e) {
            if (e && e.preventDefault) e.preventDefault();
            const sec = state.settings.security;
            const msgEl = document.getElementById('lock-status-msg');
            const coverHint = document.getElementById('lock-cover-hint');
            const fpHint = document.getElementById('lock-fp-hint');
            const btn = document.getElementById('lock-fingerprint-btn');
            const r1 = document.getElementById('lock-fp-ripple-1');
            const r2 = document.getElementById('lock-fp-ripple-2');

            if (!sec.fingerprintEnabled) {
                if (msgEl) msgEl.textContent = 'Vân tay chưa được bật trong Cài đặt!';
                if (coverHint) coverHint.textContent = 'Vân tay đang tắt • Vuốt lên nhập mật mã';
                playBeep(260, 0.08);
                return;
            }

            if (btn) btn.classList.add('fp-active-glow');
            if (r1) r1.classList.remove('hidden');
            if (r2) r2.classList.remove('hidden');
            if (msgEl) msgEl.textContent = 'Đang quét vân tay... Giữ nguyên ngón tay';
            if (coverHint) coverHint.textContent = 'Đang quét vân tay...';
            if (fpHint) fpHint.textContent = 'Đang nhận diện vân tay...';
            playBeep(740, 0.05);

            clearTimeout(fpHoldTimer);
            fpHoldTimer = setTimeout(() => {
                clearFingerprintVisualFx();
                unlockPhoneSuccess('Vân tay');
            }, 460);
        }

        function clearFingerprintVisualFx() {
            const btn = document.getElementById('lock-fingerprint-btn');
            const r1 = document.getElementById('lock-fp-ripple-1');
            const r2 = document.getElementById('lock-fp-ripple-2');
            if (btn) btn.classList.remove('fp-active-glow');
            if (r1) r1.classList.add('hidden');
            if (r2) r2.classList.add('hidden');
        }

        function cancelFingerprintHold() {
            if (fpHoldTimer) {
                clearTimeout(fpHoldTimer);
                fpHoldTimer = null;
            }
            clearFingerprintVisualFx();
            if (!state.screenOn) {
                renderLockScreenUi();
            }
        }

        function pressLockDigit(digit) {
            const sec = state.settings.security;
            if (!sec.passcodeEnabled || sec.inputBuffer.length >= sec.passcodeLength) return;
            sec.inputBuffer += digit;
            renderLockScreenUi();
            playBeep(620, 0.03);

            if (sec.inputBuffer.length === sec.passcodeLength) {
                if (sec.inputBuffer === sec.passcode) {
                    setTimeout(() => unlockPhoneSuccess(`Mật mã ${sec.passcodeLength} số`), 120);
                } else {
                    const msgEl = document.getElementById('lock-status-msg');
                    if (msgEl) {
                        msgEl.textContent = 'Sai mật mã! Vui lòng thử lại';
                        msgEl.className = 'text-xs font-extrabold text-rose-400';
                    }
                    playBeep(240, 0.12);
                    setTimeout(() => {
                        sec.inputBuffer = '';
                        if (msgEl) msgEl.className = 'text-xs font-extrabold text-white';
                        renderLockScreenUi();
                    }, 450);
                }
            }
        }

        function deleteLockDigit() {
            state.settings.security.inputBuffer = state.settings.security.inputBuffer.slice(0, -1);
            renderLockScreenUi();
            playBeep(460, 0.03);
        }

        function triggerFaceIdScan() {
            const sec = state.settings.security;
            const msgEl = document.getElementById('lock-status-msg');
            const coverHint = document.getElementById('lock-cover-hint');
            const box = document.getElementById('lock-faceid-box');
            if (!sec.faceIdEnabled) {
                if (msgEl) msgEl.textContent = 'Face ID chưa được bật trong Cài đặt!';
                if (coverHint) coverHint.textContent = 'Face ID đang tắt • Vuốt lên nhập mật mã';
                playBeep(260, 0.08);
                return;
            }
            if (msgEl) msgEl.textContent = 'Đang quét khuôn mặt Face ID...';
            if (coverHint) coverHint.textContent = 'Đang quét khuôn mặt Face ID...';
            if (box) box.classList.add('animate-pulse', 'border-emerald-400');
            playBeep(700, 0.04);
            setTimeout(() => {
                if (box) box.classList.remove('animate-pulse', 'border-emerald-400');
                unlockPhoneSuccess('Face ID');
            }, 450);
        }

        function triggerFingerprintScan() {
            const sec = state.settings.security;
            const msgEl = document.getElementById('lock-status-msg');
            const coverHint = document.getElementById('lock-cover-hint');
            const btn = document.getElementById('lock-fingerprint-btn');
            if (!sec.fingerprintEnabled) {
                if (msgEl) msgEl.textContent = 'Vân tay chưa được bật trong Cài đặt!';
                if (coverHint) coverHint.textContent = 'Vân tay đang tắt • Vuốt lên nhập mật mã';
                playBeep(260, 0.08);
                return;
            }
            if (msgEl) msgEl.textContent = 'Đang đọc dấu vân tay...';
            if (coverHint) coverHint.textContent = 'Đang đọc dấu vân tay...';
            if (btn) btn.classList.add('bg-cyan-400/40', 'scale-110');
            playBeep(760, 0.04);
            setTimeout(() => {
                if (btn) btn.classList.remove('bg-cyan-400/40', 'scale-110');
                unlockPhoneSuccess('Vân tay');
            }, 360);
        }

        function toggleFlashlight() {
            state.flashlight = !state.flashlight;
            document.getElementById('flashlight-beam').classList.toggle('hidden', !state.flashlight);
            toggleCcTile('cc-torch', 'Đèn pin');
        }

        function boostRamNow() {
            state.ramUsed = Math.max(2.4, state.ramUsed - 2.2);
            showPhoneToast('Đã giải phóng 2.2 GB RAM!');
            playBeep(820, 0.06);
        }

        function togglePerformanceMode() {
            const next = state.cpuLoad >= 90 ? 25 : 100;
            setManualCpuLoad(next);
            toggleCcTile('cc-perf', 'Chế độ Ép Xung');
        }

        function toggleXrayMode() {
            state.xrayMode = !state.xrayMode;
            document.getElementById('xray-overlay').classList.toggle('hidden', !state.xrayMode);
            document.getElementById('btn-xray-text').textContent = state.xrayMode ? 'Đóng Soi' : 'Linh kiện';
            playBeep(660, 0.05);
        }

        // ================= DYNAMIC ISLAND =================
        function toggleDynamicIsland() {
            state.dynamicIslandExpanded = !state.dynamicIslandExpanded;
            state.lastDiStateKey = '';
            updateDynamicIsland();
            playBeep(state.dynamicIslandExpanded ? 740 : 520, 0.04);
        }

        function updateDynamicIsland() {
            const island = document.getElementById('dynamic-island');
            const compact = document.getElementById('di-compact');
            const expanded = document.getElementById('di-expanded');
            const leftPill = document.getElementById('di-left-pill');
            const rightPill = document.getElementById('di-right-pill');
            if (!island || !compact || !expanded) return;

            const coolerOn = state.coolerAttached && state.coolerPowered;
            const cTemp = getCoolerTemp();
            const cRpm = getCoolerRpm();

            if (state.dynamicIslandExpanded) {
                island.style.width = '248px';
                island.style.height = '106px';
                island.style.borderRadius = '26px';
                compact.classList.add('hidden');
                expanded.classList.remove('hidden');

                const diKey = `exp|${state.music.isPlaying ? 1 : 0}|${coolerOn ? 1 : 0}|${state.music.title}`;
                if (state.lastDiStateKey !== diKey) {
                    state.lastDiStateKey = diKey;
                    expanded.innerHTML = `
                        <div class="flex items-center justify-between mb-1.5" onpointerdown="event.stopPropagation()" onpointerup="event.stopPropagation()" onclick="event.stopPropagation()">
                            <span class="text-[10px] font-extrabold text-cyan-300 truncate max-w-[145px]">
                                ${state.music.isPlaying ? state.music.title : (coolerOn ? `X16Pro ${cTemp.toFixed(1)}°C` : 'Dynamic Island')}
                            </span>
                            <span id="di-exp-stat" class="text-[9px] font-bold text-slate-300">${coolerOn ? `${cRpm} RPM` : `${state.fps} FPS`}</span>
                        </div>
                        <div class="grid grid-cols-3 gap-1.5" onpointerdown="event.stopPropagation()" onpointerup="event.stopPropagation()" onclick="event.stopPropagation()">
                            <button onclick="toggleMusicPlay()" class="py-1.5 rounded-xl ${state.music.isPlaying ? 'bg-pink-500/30 border border-pink-400/50 text-pink-200' : 'bg-white/10 text-slate-200'} text-[9px] font-bold cursor-pointer">
                                ${state.music.isPlaying ? 'Dừng' : 'Nhạc'}
                            </button>
                            <button onclick="toggleCoolerAttach(); state.lastDiStateKey=''; updateDynamicIsland();" class="py-1.5 rounded-xl ${coolerOn ? 'bg-cyan-500/30 border border-cyan-400/50 text-cyan-200' : 'bg-white/10 text-slate-200'} text-[9px] font-bold cursor-pointer">
                                ${coolerOn ? 'Tắt Sò' : 'Bật Sò'}
                            </button>
                            <button onclick="toggleDynamicIsland()" class="py-1.5 rounded-xl bg-white/15 text-white text-[9px] font-bold cursor-pointer">
                                Thu gọn
                            </button>
                        </div>
                    `;
                } else {
                    const statEl = document.getElementById('di-exp-stat');
                    if (statEl) statEl.textContent = coolerOn ? `${cRpm} RPM` : `${state.fps} FPS`;
                }
            } else {
                state.lastDiStateKey = '';
                island.style.height = '25px';
                island.style.borderRadius = '22px';
                expanded.classList.add('hidden');
                compact.classList.remove('hidden');
                if (state.music.isPlaying) {
                    island.style.width = '156px';
                    leftPill.innerHTML = `<i class="fa-solid fa-music text-pink-400"></i><span class="text-pink-200 truncate max-w-[76px]">${state.music.title}</span>`;
                    rightPill.textContent = `II`;
                } else if (coolerOn) {
                    island.style.width = '144px';
                    leftPill.innerHTML = `<i class="fa-solid fa-snowflake text-cyan-300"></i><span class="text-cyan-200">${cTemp.toFixed(0)}°C</span>`;
                    rightPill.textContent = `${state.fps} FPS`;
                } else {
                    island.style.width = '106px';
                    leftPill.innerHTML = `<span class="w-2.5 h-2.5 rounded-full bg-slate-900 border border-slate-700 inline-block"></span>`;
                    rightPill.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-indigo-950 inline-block"></span>`;
                }
            }
        }

        // ================= SÒ LẠNH X16PRO & MÔ HÌNH 4D =================
        function getCoolerTemp() {
            if (!state.coolerPowered) return 27.0;
            if (state.coolerOverclock) return -22.0 - ((state.coolerWatts - 5) / 25) * 8.0;
            return -5.0 - ((state.coolerWatts - 5) / 25) * 16.5;
        }

        function getCoolerRpm() {
            if (!state.coolerPowered) return 0;
            if (state.coolerOverclock) return Math.round(7500 + ((state.coolerWatts - 5) / 25) * 2500);
            return Math.round(2800 + ((state.coolerWatts - 5) / 25) * 4000);
        }

        function toggleCoolerAttach() {
            state.coolerAttached = !state.coolerAttached;
            const badge = document.getElementById('cooler-back-badge');
            const btnText = document.getElementById('btn-cooler-text');
            if (badge) badge.classList.toggle('hidden', !state.coolerAttached);
            if (btnText) btnText.textContent = state.coolerAttached ? 'Tháo Sò' : 'Sò lạnh';
            showPhoneToast(state.coolerAttached ? 'Đã gắn Sò lạnh X16Pro!' : 'Đã tháo Sò lạnh X16Pro');
            if (state.currentApp === 'cooler_app') renderCoolerApp();
            if (state.currentApp === 'tiktok') renderTiktokApp();
        }

        function toggleCoolerPower() {
            state.coolerPowered = !state.coolerPowered;
            if (state.currentApp === 'cooler_app') renderCoolerApp();
            updateCooler4DStats();
        }

        function setCoolerWatts(val) {
            state.coolerWatts = parseInt(val, 10);
            if (state.currentApp === 'cooler_app') renderCoolerApp();
            updateCooler4DStats();
        }

        function toggleCoolerOverclock() {
            state.coolerOverclock = !state.coolerOverclock;
            if (state.coolerOverclock) state.coolerPowered = true;
            if (state.currentApp === 'cooler_app') renderCoolerApp();
            updateCooler4DStats();
        }

        let cooler4dAnimId = null;
        let cooler4dYaw = 0.55;
        let cooler4dPitch = 0.25;
        let cooler4dSpin = 0;

        function openCooler4DView() {
            document.getElementById('cooler-4d-overlay').classList.remove('hidden');
            updateCooler4DStats();
            initCooler4DCanvas();
        }

        function closeCooler4DView() {
            document.getElementById('cooler-4d-overlay').classList.add('hidden');
            if (cooler4dAnimId) cancelAnimationFrame(cooler4dAnimId);
        }

        function rotateCooler4DPreset(face) {
            if (face === 'front') { cooler4dYaw = 0.1; cooler4dPitch = 0.1; }
            else if (face === 'back') { cooler4dYaw = Math.PI - 0.15; cooler4dPitch = 0.15; }
        }

        function updateCooler4DStats() {
            const t = getCoolerTemp();
            const r = getCoolerRpm();
            const tEl = document.getElementById('cooler-4d-temp');
            const rEl = document.getElementById('cooler-4d-rpm');
            const wEl = document.getElementById('cooler-4d-watts');
            const fEl = document.getElementById('cooler-4d-frost-badge');
            if (tEl) tEl.textContent = `${t.toFixed(1)}°C`;
            if (rEl) rEl.textContent = `${r} RPM`;
            if (wEl) wEl.textContent = `${state.coolerPowered ? state.coolerWatts : 0}W`;
            if (fEl) {
                fEl.textContent = t <= -15
                    ? '❄️ Đóng băng mặt lưng cực dày!'
                    : (t < 0 ? '🧊 Đang ngưng tụ sương lạnh' : '🌡️ Chế độ nghỉ (Không đóng băng)');
            }
        }

        function initCooler4DCanvas() {
            const canvas = document.getElementById('cooler-4d-canvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            let dragging = false, lastX = 0, lastY = 0;
            canvas.onpointerdown = (e) => { dragging = true; lastX = e.clientX; lastY = e.clientY; };
            window.addEventListener('pointerup', () => { dragging = false; });
            canvas.onpointermove = (e) => {
                if (!dragging) return;
                cooler4dYaw += (e.clientX - lastX) * 0.015;
                cooler4dPitch = Math.max(-1.1, Math.min(1.1, cooler4dPitch + (e.clientY - lastY) * 0.015));
                lastX = e.clientX; lastY = e.clientY;
            };
            function draw4D() {
                if (document.getElementById('cooler-4d-overlay').classList.contains('hidden')) return;
                const rect = canvas.getBoundingClientRect();
                canvas.width = rect.width || 290;
                canvas.height = rect.height || 360;
                const cx = canvas.width / 2, cy = canvas.height / 2;
                ctx.clearRect(0, 0, canvas.width, canvas.height);

                const rpm = getCoolerRpm();
                const temp = getCoolerTemp();
                cooler4dSpin += (rpm / 6000) * 0.25;

                const scaleX = Math.cos(cooler4dYaw);
                const sinX = Math.sin(cooler4dYaw);
                const isBackFace = scaleX < 0;
                const rx = Math.max(26, Math.abs(scaleX) * 108);
                const ry = 108;
                const bodyDepth = Math.abs(sinX) * 38;
                const depthOffsetX = -sinX * 38;

                // Hào quang lạnh tỏa ra xung quanh
                const glow = ctx.createRadialGradient(cx, cy, 18, cx, cy, 150);
                glow.addColorStop(0, temp < 0 ? 'rgba(34,211,238,0.42)' : 'rgba(148,163,184,0.16)');
                glow.addColorStop(1, 'rgba(2,6,23,0)');
                ctx.fillStyle = glow;
                ctx.fillRect(0, 0, canvas.width, canvas.height);

                ctx.save();
                ctx.translate(cx - depthOffsetX * 0.45, cy + Math.sin(cooler4dPitch) * 14);

                // Vẽ thân khối trụ 3D có độ dày & khe tản nhiệt bên hông
                if (bodyDepth > 2) {
                    const sideGrad = ctx.createLinearGradient(0, -ry, 0, ry);
                    sideGrad.addColorStop(0, '#475569');
                    sideGrad.addColorStop(0.5, '#0f172a');
                    sideGrad.addColorStop(1, '#334155');
                    ctx.fillStyle = sideGrad;

                    ctx.beginPath();
                    ctx.ellipse(depthOffsetX, 0, rx, ry, 0, 0, Math.PI * 2);
                    ctx.fill();

                    ctx.fillRect(Math.min(0, depthOffsetX), -ry, Math.abs(depthOffsetX), ry * 2);

                    // Các khe thoát gió tản nhiệt chạy dọc thân sò lạnh
                    ctx.strokeStyle = state.coolerOverclock ? 'rgba(244,63,94,0.55)' : 'rgba(56,189,248,0.45)';
                    ctx.lineWidth = 1.5;
                    for (let vy = -ry + 18; vy <= ry - 18; vy += 14) {
                        const halfChord = Math.sqrt(Math.max(0, 1 - (vy / ry) ** 2)) * rx;
                        ctx.beginPath();
                        ctx.moveTo(-halfChord * 0.2, vy);
                        ctx.lineTo(depthOffsetX + halfChord * 0.2, vy);
                        ctx.stroke();
                    }
                }

                // Viền vát kim loại mặt chính
                ctx.fillStyle = '#0f172a';
                ctx.strokeStyle = temp < 0 ? '#38bdf8' : '#64748b';
                ctx.lineWidth = 4;
                ctx.beginPath();
                ctx.ellipse(0, 0, rx, ry, 0, 0, Math.PI * 2);
                ctx.fill();
                ctx.stroke();

                if (!isBackFace) {
                    // MẶT QUẠT TẢN NHIỆT TRÒN TO & VÒNG LED RGB
                    ctx.strokeStyle = state.coolerOverclock ? '#f43f5e' : '#22d3ee';
                    ctx.lineWidth = 5;
                    ctx.beginPath();
                    ctx.ellipse(0, 0, rx * 0.86, ry * 0.86, 0, 0, Math.PI * 2);
                    ctx.stroke();

                    // Lồng quạt 7 cánh quay 3D theo góc nghiêng
                    ctx.save();
                    ctx.scale(Math.max(0.24, Math.abs(scaleX)), 1);
                    ctx.rotate(cooler4dSpin);
                    for (let i = 0; i < 7; i++) {
                        ctx.rotate((Math.PI * 2) / 7);
                        const bladeGrad = ctx.createLinearGradient(0, 0, 82, 0);
                        bladeGrad.addColorStop(0, '#0284c7');
                        bladeGrad.addColorStop(1, state.coolerOverclock ? '#fb7185' : '#67e8f9');
                        ctx.fillStyle = bladeGrad;
                        ctx.beginPath();
                        ctx.moveTo(0, 0);
                        ctx.quadraticCurveTo(34, -18, 82, -5);
                        ctx.quadraticCurveTo(52, 18, 0, 0);
                        ctx.fill();
                    }

                    // Trục tâm quạt X16Pro lớn nổi khối
                    ctx.fillStyle = '#090d16';
                    ctx.strokeStyle = '#38bdf8';
                    ctx.lineWidth = 2.5;
                    ctx.beginPath();
                    ctx.arc(0, 0, 25, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.stroke();

                    ctx.fillStyle = '#e0f2fe';
                    ctx.font = 'bold 9px Inter, sans-serif';
                    ctx.textAlign = 'center';
                    ctx.textBaseline = 'middle';
                    ctx.fillText('X16Pro', 0, 0);
                    ctx.restore();
                } else {
                    // MẶT ĐÓNG BĂNG TEC TRÒN LỚN (BỀ MẶT ÁP LƯNG ĐIỆN THOẠI)
                    const iceGrad = ctx.createRadialGradient(0, 0, 10, 0, 0, 98);
                    if (temp <= -12) {
                        iceGrad.addColorStop(0, '#ffffff');
                        iceGrad.addColorStop(0.55, '#bae6fd');
                        iceGrad.addColorStop(1, '#38bdf8');
                    } else if (temp < 0) {
                        iceGrad.addColorStop(0, '#e0f2fe');
                        iceGrad.addColorStop(1, '#0284c7');
                    } else {
                        iceGrad.addColorStop(0, '#475569');
                        iceGrad.addColorStop(1, '#1e293b');
                    }
                    ctx.fillStyle = iceGrad;
                    ctx.beginPath();
                    ctx.ellipse(0, 0, rx * 0.88, ry * 0.88, 0, 0, Math.PI * 2);
                    ctx.fill();

                    // Tinh thể bông tuyết kết tinh trên mặt lạnh
                    if (temp < 0) {
                        ctx.save();
                        ctx.scale(Math.max(0.24, Math.abs(scaleX)), 1);
                        ctx.strokeStyle = 'rgba(255, 255, 255, 0.94)';
                        ctx.lineWidth = 2;
                        for (let i = 0; i < 8; i++) {
                            const a = (i / 8) * Math.PI * 2;
                            const len = temp <= -12 ? 82 : 58;
                            const ex = Math.cos(a) * len;
                            const ey = Math.sin(a) * len;
                            ctx.beginPath();
                            ctx.moveTo(0, 0);
                            ctx.lineTo(ex, ey);
                            ctx.stroke();

                            // Nhánh tinh thể phụ
                            const midX = Math.cos(a) * (len * 0.58);
                            const midY = Math.sin(a) * (len * 0.58);
                            ctx.beginPath();
                            ctx.moveTo(midX, midY);
                            ctx.lineTo(midX + Math.cos(a + 0.6) * 16, midY + Math.sin(a + 0.6) * 16);
                            ctx.moveTo(midX, midY);
                            ctx.lineTo(midX + Math.cos(a - 0.6) * 16, midY + Math.sin(a - 0.6) * 16);
                            ctx.stroke();
                        }
                        ctx.restore();
                    }
                }
                ctx.restore();

                cooler4dAnimId = requestAnimationFrame(draw4D);
            }
            if (cooler4dAnimId) cancelAnimationFrame(cooler4dAnimId);
            draw4D();
        }

        // ================= ĐIỀU HƯỚNG ỨNG DỤNG =================
        function openApp(appId) {
            if (state.exploded) return;
            state.currentApp = appId;
            document.getElementById('home-screen').classList.add('hidden');
            document.getElementById('active-app-window').classList.remove('hidden');

            const titles = {
                settings: 'Cài đặt',
                cooler_app: 'Sò lạnh X16Pro',
                tiktok: 'TikTok (100 Video)',
                benchmark: 'AnTuTu Benchmark',
                game_light: 'Flappy Bird',
                game_medium: 'Liên Quân Arena',
                game_heavy: 'Genshin 3D RT',
                cpuz: 'CPU-Z Thông Số'
            };
            document.getElementById('app-window-title').textContent = titles[appId] || 'Ứng dụng';

            if (appId === 'settings') { state.settings.subpage = null; renderSettingsApp(); }
            else if (appId === 'cooler_app') renderCoolerApp();
            else if (appId === 'tiktok') { setManualCpuLoad(32); renderTiktokApp(); startTiktokVideoMusic(state.tiktok.currentIndex); }
            else if (appId === 'benchmark') renderBenchmarkApp();
            else if (appId === 'game_light') { setManualCpuLoad(26); renderFlappyApp(); }
            else if (appId === 'game_medium') { setManualCpuLoad(56); renderMobaApp(); }
            else if (appId === 'game_heavy') { setManualCpuLoad(96); renderHeavyGameApp(); }
            else if (appId === 'cpuz') renderCpuzApp();

            playBeep(680, 0.05);
        }

        function goHome() {
            state.currentApp = null;
            stopTiktokMusic();
            document.getElementById('active-app-window').classList.add('hidden');
            document.getElementById('home-screen').classList.remove('hidden');
            setManualCpuLoad(18);
            playBeep(500, 0.04);
        }

        // ================= APP CÀI ĐẶT CHUẨN iOS (FACE ID & MẬT MÃ 4 SỐ / 6 SỐ) =================
        function renderSettingsToggleHtml(checked, onclickCode) {
            return `
                <button onclick="event.stopPropagation(); ${onclickCode}" class="w-11 h-6 rounded-full p-0.5 transition-colors duration-200 cursor-pointer shrink-0 ${checked ? 'bg-[#34c759]' : 'bg-slate-300'}">
                    <div class="w-5 h-5 rounded-full bg-white shadow transition-transform duration-200 ${checked ? 'translate-x-5' : 'translate-x-0'}"></div>
                </button>
            `;
        }

        function setPasscodeType(len) {
            const sec = state.settings.security;
            sec.passcodeLength = len;
            sec.passcode = len === 6 ? '123456' : '1234';
            showPhoneToast(`Đã chuyển sang mật mã ${len} số`);
            renderSettingsApp();
        }

        function saveCustomPasscode() {
            const sec = state.settings.security;
            const inp = document.getElementById('settings-new-pass-input');
            if (!inp) return;
            const clean = inp.value.replace(/\D/g, '');
            if (clean.length !== sec.passcodeLength) {
                showPhoneToast(`Vui lòng nhập đủ ${sec.passcodeLength} chữ số!`);
                return;
            }
            sec.passcode = clean;
            showPhoneToast(`Đã lưu mật mã ${sec.passcodeLength} số mới!`);
            playBeep(820, 0.05);
            renderSettingsApp();
        }

        function renderSettingsApp(keepFocus = false) {
            const body = document.getElementById('app-window-body');
            if (!body) return;
            const s = state.settings;
            const q = (s.search || '').trim().toLowerCase();

            if (s.subpage) {
                let subContent = '';
                if (s.subpage === 'Face ID & Mật mã') {
                    const sec = s.security;
                    subContent = `
                        <div class="bg-white rounded-2xl divide-y divide-slate-100 text-xs font-bold text-slate-900 shadow-sm">
                            <div class="p-3 flex items-center justify-between">
                                <span class="flex items-center gap-2"><i class="fa-solid fa-face-smile text-emerald-500"></i> Mở khóa bằng Face ID</span>
                                ${renderSettingsToggleHtml(sec.faceIdEnabled, "state.settings.security.faceIdEnabled = !state.settings.security.faceIdEnabled; renderSettingsApp();")}
                            </div>
                            <div class="p-3 flex items-center justify-between">
                                <span class="flex items-center gap-2"><i class="fa-solid fa-fingerprint text-cyan-500"></i> Quét Vân Tay (Touch ID)</span>
                                ${renderSettingsToggleHtml(sec.fingerprintEnabled, "state.settings.security.fingerprintEnabled = !state.settings.security.fingerprintEnabled; renderSettingsApp();")}
                            </div>
                            <div class="p-3 flex items-center justify-between">
                                <span class="flex items-center gap-2"><i class="fa-solid fa-lock text-indigo-500"></i> Bật Mật mã số</span>
                                ${renderSettingsToggleHtml(sec.passcodeEnabled, "state.settings.security.passcodeEnabled = !state.settings.security.passcodeEnabled; renderSettingsApp();")}
                            </div>
                        </div>

                        <div class="bg-white rounded-2xl p-3 space-y-2.5 text-xs font-bold text-slate-900 shadow-sm">
                            <div class="text-[11px] text-slate-500">Định dạng mật mã số</div>
                            <div class="grid grid-cols-2 gap-2">
                                <button onclick="setPasscodeType(4)" class="py-2 rounded-xl border text-xs font-extrabold cursor-pointer ${sec.passcodeLength === 4 ? 'bg-[#007aff] text-white border-[#007aff]' : 'bg-slate-50 text-slate-700 border-slate-200'}">
                                    Mật mã 4 số
                                </button>
                                <button onclick="setPasscodeType(6)" class="py-2 rounded-xl border text-xs font-extrabold cursor-pointer ${sec.passcodeLength === 6 ? 'bg-[#007aff] text-white border-[#007aff]' : 'bg-slate-50 text-slate-700 border-slate-200'}">
                                    Mật mã 6 số
                                </button>
                            </div>
                            <div class="pt-1">
                                <label class="block text-[11px] text-slate-500 mb-1">Đặt mật mã mới (${sec.passcodeLength} chữ số)</label>
                                <div class="flex gap-2">
                                    <input id="settings-new-pass-input" type="password" inputmode="numeric" maxlength="${sec.passcodeLength}" value="${sec.passcode}" placeholder="Nhập ${sec.passcodeLength} số" class="flex-1 bg-slate-100 border border-slate-200 rounded-xl px-3 py-2 text-xs font-extrabold tracking-widest text-slate-900 focus:outline-none focus:border-sky-500">
                                    <button onclick="saveCustomPasscode()" class="px-3.5 py-2 rounded-xl bg-emerald-500 text-white font-extrabold text-xs cursor-pointer">Lưu</button>
                                </div>
                            </div>
                        </div>

                        <button onclick="toggleScreenPower()" class="w-full py-2.5 rounded-2xl bg-slate-900 text-white font-extrabold text-xs shadow cursor-pointer flex items-center justify-center gap-2">
                            <i class="fa-solid fa-lock"></i> Khóa màn hình để test vuốt lên nhập mật mã
                        </button>
                    `;
                } else {
                    subContent = `
                        <div class="bg-white rounded-2xl p-3.5 space-y-2 text-xs text-slate-800 shadow-sm">
                            <div class="font-extrabold text-sm text-slate-900">${s.subpage}</div>
                            <p class="text-[11px] text-slate-500">Thiết bị: ${state.deviceName} • Chip: ${state.chipName} • RAM: ${state.ramTotal}GB</p>
                        </div>
                    `;
                }

                body.innerHTML = `
                    <div class="flex-1 bg-[#f2f2f7] text-slate-900 -m-3 p-3 flex flex-col gap-3 overflow-y-auto no-scrollbar select-none">
                        <div class="flex items-center justify-between pt-0.5">
                            <button onclick="state.settings.subpage = null; renderSettingsApp();" class="text-xs font-bold text-[#007aff] flex items-center gap-1 cursor-pointer">
                                <i class="fa-solid fa-chevron-left"></i> Cài đặt
                            </button>
                            <span class="text-xs font-extrabold text-slate-900">${s.subpage}</span>
                            <button onclick="goHome()" class="text-xs font-bold text-[#007aff] cursor-pointer">Xong</button>
                        </div>
                        ${subContent}
                    </div>
                `;
                return;
            }

            const groups = [
                [
                    { label: 'Chế độ máy bay', icon: 'fa-plane', bg: 'bg-[#ff9500]', toggle: true, checked: s.airplane, action: "state.settings.airplane = !state.settings.airplane; renderSettingsApp();" },
                    { label: 'WLAN', icon: 'fa-wifi', bg: 'bg-[#007aff]', sub: 'WLAN' },
                    { label: 'Bluetooth', icon: 'fa-brands fa-bluetooth-b', bg: 'bg-[#007aff]', sub: 'Bluetooth' },
                    { label: 'Pin', icon: 'fa-battery-three-quarters', bg: 'bg-[#34c759]', sub: 'Pin' }
                ],
                [
                    { label: 'Cài đặt chung', icon: 'fa-gear', bg: 'bg-[#8e8e93]', sub: 'Cài đặt chung' },
                    { label: 'Màn hình & Độ sáng', icon: 'fa-sun', bg: 'bg-[#007aff]', sub: 'Màn hình & Độ sáng' },
                    { label: 'Trung tâm điều khiển', icon: 'fa-sliders', bg: 'bg-[#8e8e93]', fn: 'openControlCenter()' }
                ],
                [
                    { label: 'Face ID & Mật mã', icon: 'fa-face-smile', bg: 'bg-[#34c759]', sub: 'Face ID & Mật mã' },
                    { label: 'Nhà phát triển', icon: 'fa-hammer', bg: 'bg-[#8e8e93]', sub: 'Nhà phát triển' }
                ]
            ];

            body.innerHTML = `
                <div class="flex-1 bg-[#f2f2f7] text-slate-900 -m-3 p-3 flex flex-col justify-between overflow-hidden select-none">
                    <div class="flex-1 overflow-y-auto no-scrollbar space-y-3 pb-3">
                        <div class="flex items-center justify-between pt-0.5">
                            <h2 class="text-2xl font-black tracking-tight text-black">Cài đặt</h2>
                            <button onclick="goHome()" class="text-xs font-bold text-[#007aff] cursor-pointer">Xong</button>
                        </div>

                        <div onclick="state.settings.subpage = 'Face ID & Mật mã'; renderSettingsApp();" class="bg-white rounded-2xl p-3 flex items-center justify-between shadow-sm active:bg-slate-50 cursor-pointer">
                            <div class="flex items-center gap-3 min-w-0">
                                <div class="w-12 h-12 rounded-full bg-gradient-to-br from-amber-300 via-orange-400 to-rose-400 flex items-center justify-center text-white text-lg font-black shadow-inner shrink-0">
                                    KA
                                </div>
                                <div class="min-w-0">
                                    <div class="text-sm font-extrabold text-black truncate">Kiệt Anh</div>
                                    <div class="text-[10px] text-slate-500 truncate">Tài khoản Apple, iCloud+, v.v.</div>
                                </div>
                            </div>
                            <i class="fa-solid fa-chevron-right text-slate-300 text-xs"></i>
                        </div>

                        ${groups.map(grp => {
                            const items = grp.filter(it => !q || it.label.toLowerCase().includes(q));
                            if (items.length === 0) return '';
                            return `
                                <div class="bg-white rounded-2xl divide-y divide-slate-100 shadow-sm overflow-hidden">
                                    ${items.map(it => `
                                        <div onclick="${it.toggle ? '' : (it.fn ? it.fn : `state.settings.subpage='${it.sub}'; renderSettingsApp();`)}" class="px-3 py-2.5 flex items-center justify-between active:bg-slate-50 cursor-pointer">
                                            <div class="flex items-center gap-2.5 min-w-0">
                                                <div class="w-6 h-6 rounded-lg ${it.bg} flex items-center justify-center text-white text-xs shrink-0">
                                                    <i class="${it.icon.startsWith('fa-brands') ? it.icon : 'fa-solid ' + it.icon}"></i>
                                                </div>
                                                <span class="text-xs font-semibold text-black truncate">${it.label}</span>
                                            </div>
                                            ${it.toggle
                                                ? renderSettingsToggleHtml(it.checked, it.action)
                                                : `<i class="fa-solid fa-chevron-right text-slate-300 text-[10px]"></i>`}
                                        </div>
                                    `).join('')}
                                </div>
                            `;
                        }).join('')}
                    </div>

                    <div class="pt-1.5 bg-[#f2f2f7]">
                        <div class="bg-white/95 border border-slate-200/80 rounded-2xl px-3 py-2 flex items-center gap-2 shadow-sm">
                            <i class="fa-solid fa-magnifying-glass text-slate-400 text-xs"></i>
                            <input id="settings-search-input" type="text" value="${s.search}" oninput="state.settings.search = this.value; renderSettingsApp(true);" placeholder="Tìm kiếm" class="flex-1 bg-transparent text-xs font-medium text-slate-900 placeholder-slate-400 focus:outline-none">
                            <i class="fa-solid fa-microphone text-slate-400 text-xs"></i>
                        </div>
                    </div>
                </div>
            `;

            if (keepFocus) {
                const inp = document.getElementById('settings-search-input');
                if (inp) { inp.focus(); inp.setSelectionRange(inp.value.length, inp.value.length); }
            }
        }

        // ================= APP SÒ LẠNH X16PRO =================
        function renderCoolerApp() {
            const body = document.getElementById('app-window-body');
            const cTemp = getCoolerTemp();
            const cRpm = getCoolerRpm();
            body.innerHTML = `
                <div class="flex flex-col gap-2.5 select-none pb-2">
                    <div class="rounded-2xl bg-gradient-to-br from-slate-800 via-slate-900 to-slate-950 border border-slate-700 p-3 text-white shadow-lg">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-xs font-extrabold">X16Pro</span>
                            <span class="text-[10px] font-bold text-emerald-400">${state.coolerAttached ? 'Đã kết nối' : 'Chưa gắn vào máy'}</span>
                        </div>
                        <div class="flex items-center justify-between gap-3">
                            <div class="w-16 h-16 rounded-full bg-slate-950 border-2 border-cyan-400 flex items-center justify-center">
                                <i class="fa-solid fa-fan text-2xl text-cyan-300 ${state.coolerPowered ? 'cooler-fan-spin' : ''}"></i>
                            </div>
                            <div class="flex-1 space-y-1 text-xs">
                                <div class="flex justify-between"><span class="text-slate-400">Quạt:</span><strong>${cRpm} RPM</strong></div>
                                <div class="flex justify-between"><span class="text-slate-400">Công suất:</span><strong class="text-amber-300">${state.coolerPowered ? state.coolerWatts : 0}W</strong></div>
                                <div class="flex justify-between"><span class="text-slate-400">Nhiệt độ:</span><strong class="text-cyan-300">${cTemp.toFixed(1)}°C</strong></div>
                            </div>
                        </div>
                    </div>
                    <div class="rounded-2xl bg-slate-100 text-slate-900 p-3 space-y-2.5 shadow">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-extrabold">Công tắc nguồn</span>
                            <button onclick="toggleCoolerPower()" class="px-3 py-1 rounded-full text-[10px] font-extrabold cursor-pointer ${state.coolerPowered ? 'bg-teal-500 text-white' : 'bg-slate-300 text-slate-600'}">
                                ${state.coolerPowered ? 'BẬT' : 'TẮT'}
                            </button>
                        </div>
                        <input type="range" min="5" max="30" value="${state.coolerWatts}" oninput="setCoolerWatts(this.value)" class="w-full">
                        <button onclick="toggleCoolerOverclock()" class="w-full py-2 rounded-xl text-xs font-extrabold cursor-pointer ${state.coolerOverclock ? 'bg-rose-500 text-white' : 'bg-white border border-slate-200'}">
                            ${state.coolerOverclock ? 'Đang Ép xung 10000 RPM (-30°C)' : 'Bật Ép xung Sò (-30°C)'}
                        </button>
                        <button onclick="toggleCoolerAttach()" class="w-full py-2 rounded-xl font-extrabold text-xs cursor-pointer ${state.coolerAttached ? 'bg-rose-100 text-rose-700' : 'bg-sky-600 text-white'}">
                            ${state.coolerAttached ? 'Tháo Sò lạnh' : 'Gắn Sò lạnh vào máy'}
                        </button>
                    </div>
                </div>
            `;
        }

        // ================= APP TIKTOK (100 VIDEO KHÔNG TRÙNG LẶP + BÌNH LUẬN TÍCH CỰC) =================
        let tiktokMusicTimer = null;
        function stopTiktokMusic() {
            if (tiktokMusicTimer) { clearInterval(tiktokMusicTimer); tiktokMusicTimer = null; }
        }

        function playRichMusicStep(v, step) {
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.state === 'suspended') audioCtx.resume();
                const now = audioCtx.currentTime;
                const vol = (state.volume / 100) * 0.085;
                if (vol <= 0.001) return;

                // 1. Giai điệu chính (Lead Synth / Piano / Guitar theo từng thể loại)
                const noteIdx = ((step * (2 + (v.seed % 3)) + v.seed + Math.floor(step / 3)) % v.scale.length);
                const octave = (step % 6 === 0) ? 2.0 : ((step % 4 === 2) ? 1.5 : 1.0);
                const leadOsc = audioCtx.createOscillator();
                const leadGain = audioCtx.createGain();
                leadOsc.type = v.waveType || 'triangle';
                leadOsc.frequency.setValueAtTime(v.scale[noteIdx] * octave, now);
                leadGain.gain.setValueAtTime(vol, now);
                leadGain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);
                leadOsc.connect(leadGain);
                leadGain.connect(audioCtx.destination);
                leadOsc.start(now);
                leadOsc.stop(now + 0.17);

                // 2. Trống Kick / Sub-Bass ở các phách mạnh
                if (step % 2 === 0) {
                    const bassOsc = audioCtx.createOscillator();
                    const bassGain = audioCtx.createGain();
                    bassOsc.type = 'sine';
                    bassOsc.frequency.setValueAtTime(v.bassFreq * 1.8, now);
                    bassOsc.frequency.exponentialRampToValueAtTime(Math.max(42, v.bassFreq * 0.75), now + 0.14);
                    bassGain.gain.setValueAtTime(vol * 1.35, now);
                    bassGain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
                    bassOsc.connect(bassGain);
                    bassGain.connect(audioCtx.destination);
                    bassOsc.start(now);
                    bassOsc.stop(now + 0.16);
                }

                // 3. Hi-hat / Nhịp gõ cao ở các phách lẻ
                if (step % 2 === 1) {
                    const hatOsc = audioCtx.createOscillator();
                    const hatGain = audioCtx.createGain();
                    hatOsc.type = 'square';
                    hatOsc.frequency.setValueAtTime(1400 + (v.seed % 7) * 180, now);
                    hatGain.gain.setValueAtTime(vol * 0.28, now);
                    hatGain.gain.exponentialRampToValueAtTime(0.001, now + 0.045);
                    hatOsc.connect(hatGain);
                    hatGain.connect(audioCtx.destination);
                    hatOsc.start(now);
                    hatOsc.stop(now + 0.05);
                }
            } catch (e) {}
        }

        function startTiktokVideoMusic(videoIdx) {
            stopTiktokMusic();
            if (!state.tiktok.soundOn || state.currentApp !== 'tiktok') return;
            const v = state.tiktok.videos[videoIdx];
            if (!v) return;
            let step = 0;
            const playNote = () => {
                if (state.currentApp !== 'tiktok' || !state.tiktok.soundOn) { stopTiktokMusic(); return; }
                playRichMusicStep(v, step);
                step++;
            };
            playNote();
            tiktokMusicTimer = setInterval(playNote, v.tempo);
        }

        function formatSocialCount(num) {
            if (num >= 1000) return (num / 1000).toFixed(1).replace(/\.0$/, '') + 'K';
            return String(num);
        }

        function renderTiktokApp() {
            const body = document.getElementById('app-window-body');
            const tk = state.tiktok;
            const v = tk.videos[tk.currentIndex];
            const coolerOn = state.coolerAttached && state.coolerPowered;
            const coolerTempStr = coolerOn ? `${getCoolerTemp().toFixed(1)}°C` : '27.0°C';
            const coolerRpmStr = coolerOn ? `${getCoolerRpm()} RPM` : 'Chờ gắn';

            body.innerHTML = `
                <div id="tiktok-feed-card" class="relative flex-1 rounded-2xl overflow-hidden bg-gradient-to-b ${v.gradient} border border-slate-800 flex flex-col justify-between p-3.5 select-none touch-none">
                    <div class="flex items-center justify-between text-xs font-bold z-10">
                        <span class="px-2 py-0.5 rounded-full bg-black/40 text-[10px] text-white/85">Đã xem ${tk.history.length}/100</span>
                        <div class="flex items-center gap-3">
                            <span class="text-white/60">Follow</span>
                            <span class="text-white border-b-2 border-white pb-0.5">Dành cho bạn</span>
                        </div>
                        <button onclick="toggleTiktokSound()" class="w-7 h-7 rounded-full bg-black/45 border border-white/15 text-white text-[11px] flex items-center justify-center cursor-pointer">
                            <i class="fa-solid ${tk.soundOn ? 'fa-volume-high text-cyan-300' : 'fa-volume-xmark text-rose-400'}"></i>
                        </button>
                    </div>

                    <div onclick="openCooler4DView()" class="z-10 mt-2 self-start px-2.5 py-1.5 rounded-2xl bg-slate-950/75 border border-cyan-400/45 backdrop-blur-md flex items-center gap-2 shadow-[0_0_18px_rgba(34,211,238,0.3)] cursor-pointer">
                        <div class="w-7 h-7 rounded-full bg-gradient-to-tr from-blue-600 to-cyan-400 flex items-center justify-center text-white shrink-0">
                            <i class="fa-solid fa-fan text-xs ${coolerOn ? 'cooler-fan-spin' : ''}"></i>
                        </div>
                        <div class="leading-tight">
                            <div class="text-[10px] font-extrabold text-cyan-300 flex items-center gap-1">
                                <span>Sò lạnh X16Pro</span>
                                <span class="px-1 rounded bg-cyan-500/20 text-[8px] text-white">${coolerOn ? 'ĐANG CHẠY' : 'XEM 4D'}</span>
                            </div>
                            <div class="text-[9px] text-slate-200 font-semibold">${coolerTempStr} • ${coolerRpmStr}</div>
                        </div>
                    </div>

                    <div ondblclick="toggleTiktokLike(true)" class="my-auto flex flex-col items-center justify-center text-center px-4 cursor-pointer">
                        <div class="w-20 h-20 rounded-3xl bg-white/10 backdrop-blur-md border border-white/20 flex items-center justify-center shadow-2xl mb-2.5 animate-pulse">
                            <i class="fa-solid ${v.icon} text-4xl ${v.iconColor}"></i>
                        </div>
                        <span class="px-2.5 py-0.5 rounded-full bg-black/45 border border-white/15 text-[10px] text-white/85">
                            Vuốt lên / xuống để chuyển video
                        </span>
                    </div>

                    <div class="absolute right-2.5 bottom-16 z-20 flex flex-col items-center gap-3">
                        <div class="relative flex flex-col items-center">
                            <div class="w-9 h-9 rounded-full bg-slate-900 border-2 border-white flex items-center justify-center text-white text-xs font-bold shadow-lg">
                                <i class="fa-solid fa-user"></i>
                            </div>
                            <button onclick="toggleTiktokFollow()" class="mt-[-7px] px-1.5 py-0.5 rounded-full text-[9px] font-extrabold shadow cursor-pointer ${v.followed ? 'bg-emerald-500 text-slate-950' : 'bg-rose-500 text-white'}">
                                ${v.followed ? 'Đã ĐK' : '+ ĐK'}
                            </button>
                        </div>

                        <button onclick="toggleTiktokLike()" class="flex flex-col items-center gap-0.5 cursor-pointer active:scale-125 transition">
                            <i class="fa-solid fa-heart text-2xl drop-shadow ${v.liked ? 'text-rose-500' : 'text-white'}"></i>
                            <span class="text-[10px] font-bold text-white">${formatSocialCount(v.likes)}</span>
                        </button>

                        <button onclick="openTiktokComments()" class="flex flex-col items-center gap-0.5 cursor-pointer active:scale-110 transition">
                            <i class="fa-solid fa-comment-dots text-2xl text-white drop-shadow"></i>
                            <span class="text-[10px] font-bold text-white">${formatSocialCount(v.comments)}</span>
                        </button>

                        <button onclick="shareTiktokVideo()" class="flex flex-col items-center gap-0.5 cursor-pointer active:scale-110 transition">
                            <i class="fa-solid fa-share text-2xl text-white drop-shadow"></i>
                            <span class="text-[10px] font-bold text-white">${formatSocialCount(v.shares)}</span>
                        </button>
                    </div>

                    <div class="z-10 pr-12 space-y-1">
                        <div class="flex items-center gap-2">
                            <span class="text-xs font-extrabold text-white">${v.author}</span>
                            <button onclick="toggleTiktokFollow()" class="px-2 py-0.5 rounded-md text-[10px] font-bold cursor-pointer ${v.followed ? 'bg-white/20 text-white' : 'bg-rose-500 text-white'}">
                                ${v.followed ? 'Đã đăng ký' : 'Đăng ký'}
                            </button>
                        </div>
                        <p class="text-[11px] text-slate-100 leading-snug line-clamp-2">${v.title}</p>
                        <div class="flex items-center justify-between pt-1">
                            <div class="text-[10px] text-sky-300 flex items-center gap-1.5 truncate max-w-[175px]">
                                <i class="fa-solid fa-compact-disc text-pink-400 animate-spin" style="animation-duration: 3s;"></i>
                                <span class="truncate">${v.music}</span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button onclick="prevTiktokVideo()" class="w-7 h-7 rounded-full bg-white/15 hover:bg-white/25 text-white text-xs flex items-center justify-center cursor-pointer">
                                    <i class="fa-solid fa-chevron-up"></i>
                                </button>
                                <button onclick="nextTiktokVideo()" class="w-7 h-7 rounded-full bg-white/15 hover:bg-white/25 text-white text-xs flex items-center justify-center cursor-pointer">
                                    <i class="fa-solid fa-chevron-down"></i>
                                </button>
                            </div>
                        </div>
                    </div>

                    ${tk.showComments ? `
                        <div onclick="event.stopPropagation()" class="absolute inset-x-0 bottom-0 z-30 h-[72%] rounded-t-3xl bg-slate-950/96 border-t border-white/20 p-3 flex flex-col justify-between backdrop-blur-xl">
                            <div class="flex items-center justify-between pb-2 border-b border-slate-800">
                                <span class="text-xs font-extrabold text-white">${formatSocialCount(v.comments)} bình luận tích cực</span>
                                <button onclick="closeTiktokComments()" class="w-6 h-6 rounded-full bg-slate-800 text-slate-300 text-xs flex items-center justify-center cursor-pointer">
                                    <i class="fa-solid fa-xmark"></i>
                                </button>
                            </div>
                            <div class="flex-1 overflow-y-auto no-scrollbar py-2 space-y-2">
                                ${v.commentList.map(c => `
                                    <div class="rounded-xl bg-white/5 border border-white/10 p-2">
                                        <div class="flex items-center justify-between text-[10px]">
                                            <span class="font-bold text-sky-300">${c.user}</span>
                                            <span class="px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[8px] font-bold">✨ Tích cực</span>
                                        </div>
                                        <div class="text-[11px] text-white mt-0.5">${c.text}</div>
                                    </div>
                                `).join('')}
                            </div>
                            <div class="pt-2 border-t border-slate-800 space-y-1.5">
                                <div class="text-[10px] font-bold text-emerald-300">Chạm để chọn bình luận tích cực:</div>
                                <div class="flex flex-wrap gap-1.5 max-h-24 overflow-y-auto no-scrollbar">
                                    ${tk.positivePresets.map((txt, idx) => `
                                        <button onclick="postPositiveTiktokComment(${idx})" class="px-2.5 py-1 rounded-full bg-emerald-500/20 hover:bg-emerald-500/35 border border-emerald-400/40 text-[10px] font-semibold text-emerald-100 cursor-pointer text-left">
                                            ${txt}
                                        </button>
                                    `).join('')}
                                </div>
                            </div>
                        </div>
                    ` : ''}
                </div>
            `;

            const card = document.getElementById('tiktok-feed-card');
            if (card) {
                let startY = null;
                let moved = false;
                card.addEventListener('pointerdown', (e) => {
                    if (state.tiktok.showComments || e.target.closest('button')) return;
                    startY = e.clientY;
                    moved = false;
                    card.style.transition = 'none';
                    if (card.setPointerCapture) {
                        try { card.setPointerCapture(e.pointerId); } catch (err) {}
                    }
                });
                card.addEventListener('pointermove', (e) => {
                    if (startY === null) return;
                    const dy = e.clientY - startY;
                    if (Math.abs(dy) > 6) moved = true;
                    const clamped = Math.max(-110, Math.min(110, dy));
                    card.style.transform = `translateY(${clamped * 0.45}px)`;
                });
                const finishSwipe = (e) => {
                    if (startY === null) return;
                    const dy = e.clientY - startY;
                    startY = null;
                    card.style.transition = 'transform 0.22s ease-out';
                    card.style.transform = 'translateY(0px)';
                    if (dy < -28) nextTiktokVideo();
                    else if (dy > 28) prevTiktokVideo();
                };
                card.addEventListener('pointerup', finishSwipe);
                card.addEventListener('pointercancel', () => {
                    startY = null;
                    card.style.transition = 'transform 0.2s ease-out';
                    card.style.transform = 'translateY(0px)';
                });
                card.addEventListener('wheel', (e) => {
                    if (state.tiktok.showComments) return;
                    e.preventDefault();
                    if (card._wheelLock) return;
                    card._wheelLock = true;
                    setTimeout(() => { card._wheelLock = false; }, 260);
                    if (e.deltaY > 15) nextTiktokVideo();
                    else if (e.deltaY < -15) prevTiktokVideo();
                }, { passive: false });
            }
        }

        function toggleTiktokSound() {
            state.tiktok.soundOn = !state.tiktok.soundOn;
            if (state.tiktok.soundOn) startTiktokVideoMusic(state.tiktok.currentIndex);
            else stopTiktokMusic();
            renderTiktokApp();
        }

        function nextTiktokVideo() {
            const tk = state.tiktok;
            tk.showComments = false;
            if (tk.historyPos < tk.history.length - 1) {
                tk.historyPos++;
                tk.currentIndex = tk.history[tk.historyPos];
            } else {
                const seen = new Set(tk.history);
                const unseen = [];
                for (let i = 0; i < tk.videos.length; i++) if (!seen.has(i)) unseen.push(i);
                if (unseen.length === 0) {
                    showPhoneToast('Bạn đã xem hết 100/100 video không trùng lặp!');
                    return;
                }
                const nextIdx = unseen[Math.floor(Math.random() * unseen.length)];
                tk.history.push(nextIdx);
                tk.historyPos = tk.history.length - 1;
                tk.currentIndex = nextIdx;
            }
            renderTiktokApp();
            startTiktokVideoMusic(tk.currentIndex);
        }

        function prevTiktokVideo() {
            const tk = state.tiktok;
            tk.showComments = false;
            if (tk.historyPos > 0) {
                tk.historyPos--;
                tk.currentIndex = tk.history[tk.historyPos];
                renderTiktokApp();
                startTiktokVideoMusic(tk.currentIndex);
            } else {
                showPhoneToast('Đang ở video đầu tiên của phiên xem');
            }
        }

        function toggleTiktokLike(forceTrue = false) {
            const v = state.tiktok.videos[state.tiktok.currentIndex];
            if (forceTrue && v.liked) return;
            v.liked = !v.liked;
            v.likes += v.liked ? 1 : -1;
            renderTiktokApp();
            playBeep(v.liked ? 880 : 520, 0.04);
        }

        function toggleTiktokFollow() {
            const v = state.tiktok.videos[state.tiktok.currentIndex];
            v.followed = !v.followed;
            renderTiktokApp();
            showPhoneToast(v.followed ? `Đã đăng ký kênh ${v.author}` : `Đã hủy đăng ký ${v.author}`);
            playBeep(760, 0.04);
        }

        function openTiktokComments() {
            state.tiktok.showComments = true;
            renderTiktokApp();
        }

        function closeTiktokComments() {
            state.tiktok.showComments = false;
            renderTiktokApp();
        }

        function postPositiveTiktokComment(presetIdx) {
            const tk = state.tiktok;
            const v = tk.videos[tk.currentIndex];
            const text = tk.positivePresets[presetIdx];
            if (!text) return;
            v.comments += 1;
            v.commentList.unshift({ user: '@kiet.anh (Bạn)', text, positive: true });
            renderTiktokApp();
            showPhoneToast('Đã đăng bình luận tích cực! ✨');
            playBeep(860, 0.05);
        }

        function shareTiktokVideo() {
            const v = state.tiktok.videos[state.tiktok.currentIndex];
            v.shares += 1;
            renderTiktokApp();
            showPhoneToast(`Đã chia sẻ video của ${v.author}!`);
            playBeep(820, 0.05);
        }

        // ================= APP TEST HIỆU NĂNG (ANTUTU BENCHMARK) =================
        const BENCHMARK_RANKING = [
            { phone: 'ROG Phone 10 Pro', chip: 'SD 8 Elite Gen 5', score: 3480000 },
            { phone: 'Galaxy S26 Ultra', chip: 'SD 8 Elite Gen 5', score: 3360000 },
            { phone: 'iPhone 18 Pro Max', chip: 'Apple A20 Pro', score: 3120000 },
            { phone: 'Vivo X300 Pro', chip: 'Dimensity 9500', score: 2950000 },
            { phone: 'POCO F8 Pro', chip: 'Snapdragon 6 Elite', score: 2740000 },
            { phone: 'Redmi Turbo 5', chip: 'Snapdragon 5 Elite', score: 2510000 },
            { phone: 'Pixel 11 Pro XL', chip: 'Tensor G6', score: 2120000 },
            { phone: 'Redmi Note 14', chip: 'Helio G99', score: 455000 }
        ];

        function calculateBenchmarkScore() {
            const perf = state.chipPerfFactor || 1.0;
            const coolerActive = state.coolerAttached && state.coolerPowered;
            const coolingBonus = coolerActive ? (1 + (state.coolerWatts / 30) * 0.14) : 1.0;
            const cpuScore = Math.round(780000 * perf * coolingBonus);
            const gpuScore = Math.round(1150000 * Math.pow(perf, 1.15) * coolingBonus);
            const memScore = Math.round((240000 + state.ramTotal * 14500) * Math.sqrt(perf));
            const uxScore = Math.round(320000 * perf);
            return { total: cpuScore + gpuScore + memScore + uxScore, cpuScore, gpuScore, memScore, uxScore };
        }

        function startChipBenchmark() {
            const bm = state.benchmark;
            if (bm.running) return;
            bm.running = true;
            bm.progress = 0;
            bm.stage = 'Đang test CPU đa nhân...';
            setManualCpuLoad(98);
            renderBenchmarkApp();

            if (bm.timerId) clearInterval(bm.timerId);
            bm.timerId = setInterval(() => {
                if (state.exploded || state.currentApp !== 'benchmark') {
                    clearInterval(bm.timerId);
                    bm.running = false;
                    return;
                }
                bm.progress += 10;
                if (bm.progress >= 100) {
                    bm.progress = 100;
                    bm.running = false;
                    bm.lastResult = calculateBenchmarkScore();
                    clearInterval(bm.timerId);
                    setManualCpuLoad(30);
                    showPhoneToast(`Đạt ${bm.lastResult.total.toLocaleString('vi-VN')} điểm!`);
                }
                renderBenchmarkApp();
            }, 160);
        }

        function renderBenchmarkApp() {
            const body = document.getElementById('app-window-body');
            if (!body) return;
            const bm = state.benchmark;
            const res = bm.lastResult;
            const board = [...BENCHMARK_RANKING];
            if (res) board.push({ phone: `${state.deviceName} (Bạn)`, chip: state.chipName, score: res.total, isCurrent: true });
            board.sort((a, b) => b.score - a.score);
            const maxScore = board[0]?.score || 3480000;

            body.innerHTML = `
                <div class="flex flex-col gap-2.5 text-xs select-none pb-2">
                    <div class="rounded-2xl bg-gradient-to-br from-rose-950/90 via-slate-900 to-amber-950/70 border border-rose-500/30 p-3 shadow-lg">
                        <div class="text-sm font-extrabold text-white truncate">${state.deviceName}</div>
                        <div class="text-[11px] text-slate-300 mt-0.5">${state.chipName} • ${state.ramTotal}GB RAM</div>
                        <div class="mt-3 pt-2.5 border-t border-white/10 flex items-center justify-between">
                            <div>
                                <div class="text-[10px] text-slate-400">Tổng điểm AnTuTu</div>
                                <div class="text-xl font-black text-amber-300">${res ? res.total.toLocaleString('vi-VN') : '--- ---'}</div>
                            </div>
                            <button onclick="startChipBenchmark()" class="px-3.5 py-2 rounded-xl font-extrabold text-xs text-white bg-gradient-to-r from-rose-500 to-amber-500 cursor-pointer">
                                ${bm.running ? `${bm.progress}%` : 'Bắt đầu Test'}
                            </button>
                        </div>
                    </div>
                    <div class="rounded-2xl bg-slate-900/90 border border-slate-800 p-2.5 space-y-2">
                        ${board.map((item, idx) => {
                            const pct = Math.min(100, Math.round((item.score / maxScore) * 100));
                            return `
                                <div class="p-1.5 rounded-xl ${item.isCurrent ? 'bg-amber-500/15 border border-amber-400/50' : 'bg-slate-950/60'}">
                                    <div class="flex items-center justify-between text-[10px] mb-1">
                                        <span class="truncate pr-2 font-bold">#${idx + 1} ${item.phone} (${item.chip})</span>
                                        <span class="font-extrabold text-white shrink-0">${item.score.toLocaleString('vi-VN')}</span>
                                    </div>
                                    <div class="w-full h-1.5 rounded-full bg-slate-800 overflow-hidden">
                                        <div class="h-full rounded-full ${item.isCurrent ? 'bg-amber-400' : 'bg-sky-500'}" style="width: ${pct}%"></div>
                                    </div>
                                </div>
                            `;
                        }).join('')}
                    </div>
                </div>
            `;
        }

        // ================= GAME NHẸ: FLAPPY BIRD =================
        function renderFlappyApp() {
            const body = document.getElementById('app-window-body');
            state.flappy = { birdY: 110, velocity: 0, pipeX: 270, gapY: 100, score: 0 };
            body.innerHTML = `
                <div class="flex-1 flex flex-col justify-between select-none">
                    <div class="flex justify-between text-xs font-bold text-emerald-300">
                        <span>Điểm: <strong id="flappy-score">0</strong></span>
                        <span>Tải nhẹ • Mượt mà</span>
                    </div>
                    <div onclick="flapBird()" class="relative flex-1 my-2 rounded-2xl overflow-hidden bg-gradient-to-b from-sky-500 to-emerald-700 border border-emerald-400/30 cursor-pointer">
                        <div id="flappy-bird" class="absolute left-12 w-7 h-7 rounded-full bg-amber-300 border-2 border-white flex items-center justify-center text-slate-900 text-xs shadow-lg" style="top: 110px;">
                            <i class="fa-solid fa-dove"></i>
                        </div>
                        <div id="flappy-pipe-top" class="absolute w-10 bg-emerald-500 border-2 border-emerald-900 rounded-b-lg" style="left: 270px; top: 0; height: 80px;"></div>
                        <div id="flappy-pipe-bot" class="absolute w-10 bg-emerald-500 border-2 border-emerald-900 rounded-t-lg" style="left: 270px; top: 185px; bottom: 0;"></div>
                    </div>
                    <button onclick="flapBird()" class="w-full py-2.5 rounded-xl bg-emerald-500 text-slate-950 font-extrabold text-xs cursor-pointer">Chạm để Bay Lên!</button>
                </div>
            `;
        }
        function flapBird() { state.flappy.velocity = -5.2; playBeep(720, 0.04); }

        // ================= GAME LIÊN QUÂN ARENA (CÓ HỒI CHIÊU & C3 NÉM BOM) =================
        let mobaMoveInterval = null;
        function startMobaMove(dx, dy) { moveMobaHero(dx, dy); stopMobaMove(); mobaMoveInterval = setInterval(() => moveMobaHero(dx, dy), 55); }
        function stopMobaMove() { if (mobaMoveInterval) { clearInterval(mobaMoveInterval); mobaMoveInterval = null; } }

        function setMobaGraphics(level) {
            state.moba.graphics = level;
            renderMobaApp();
            showPhoneToast(`Đồ họa: ${level.toUpperCase()}`);
        }

        function renderMobaApp() {
            const body = document.getElementById('app-window-body');
            const m = state.moba;
            const gfx = m.graphics;
            const arenaBg = gfx === 'max'
                ? 'bg-gradient-to-br from-indigo-950 via-purple-900/70 to-emerald-950 border-amber-400/60'
                : 'bg-gradient-to-b from-slate-900 to-emerald-950/70 border-slate-700';

            body.innerHTML = `
                <div class="flex-1 flex flex-col justify-between gap-2 select-none">
                    <div class="grid grid-cols-4 gap-1 bg-slate-900 p-1 rounded-xl border border-slate-800 text-[10px] font-bold">
                        <button onclick="setMobaGraphics('low')" class="py-1 rounded-lg cursor-pointer ${gfx === 'low' ? 'bg-emerald-500 text-slate-950' : 'text-slate-400'}">Thấp</button>
                        <button onclick="setMobaGraphics('normal')" class="py-1 rounded-lg cursor-pointer ${gfx === 'normal' ? 'bg-sky-500 text-slate-950' : 'text-slate-400'}">B.Thường</button>
                        <button onclick="setMobaGraphics('high')" class="py-1 rounded-lg cursor-pointer ${gfx === 'high' ? 'bg-amber-500 text-slate-950' : 'text-slate-400'}">Cao</button>
                        <button onclick="setMobaGraphics('max')" class="py-1 rounded-lg cursor-pointer ${gfx === 'max' ? 'bg-rose-500 text-white' : 'text-slate-400'}">Max</button>
                    </div>

                    <div id="moba-arena" class="relative w-full h-[195px] rounded-2xl border overflow-hidden ${arenaBg}">
                        <div id="moba-player-actor" class="absolute w-8 h-8 -translate-x-1/2 -translate-y-1/2 transition-all duration-75" style="left: ${m.px}px; top: ${m.py}px;">
                            <div class="w-8 h-8 rounded-full bg-sky-500 border-2 border-white flex items-center justify-center text-white text-xs font-black shadow-[0_0_15px_rgba(56,189,248,0.8)]">
                                <i class="fa-solid fa-shield-halved"></i>
                            </div>
                            <div id="moba-aim-arrow" class="absolute left-1/2 top-1/2 w-9 h-1 origin-left -translate-y-1/2 pointer-events-none" style="transform: translateY(-50%) rotate(${m.angle}deg);">
                                <div class="w-full h-full bg-gradient-to-r from-cyan-300 to-amber-300 rounded-full relative">
                                    <div class="absolute -right-1.5 -top-1 border-y-4 border-y-transparent border-l-6 border-l-amber-300"></div>
                                </div>
                            </div>
                            <div id="moba-sword-wrap" class="${m.swordDrawn ? '' : 'hidden'} absolute left-1/2 top-1/2 origin-left pointer-events-none" style="transform: translateY(-50%) rotate(${m.angle}deg);">
                                <div id="moba-sword-blade" class="ml-3 w-8 h-1.5 rounded-r-full bg-gradient-to-r from-white via-cyan-300 to-sky-400 shadow-[0_0_12px_#38bdf8] border border-white/80"></div>
                            </div>
                        </div>

                        <div id="moba-enemy-actor" class="absolute w-9 h-9 -translate-x-1/2 -translate-y-1/2 flex flex-col items-center" style="left: 225px; top: 95px;">
                            <div class="w-11 h-1.5 bg-slate-950 rounded-full overflow-hidden border border-white/30 mb-1">
                                <div id="moba-enemy-hp-bar" class="h-full bg-rose-500 transition-all duration-150" style="width: ${(m.enemyHp / m.enemyMaxHp) * 100}%"></div>
                            </div>
                            <div class="w-8 h-8 rounded-full bg-rose-600 border-2 border-amber-300 flex items-center justify-center text-white text-xs shadow-[0_0_15px_rgba(244,63,94,0.8)]">
                                <i class="fa-solid fa-skull"></i>
                            </div>
                        </div>

                        <div id="moba-fx-layer" class="absolute inset-0 pointer-events-none"></div>
                    </div>

                    <div class="flex items-center justify-between gap-2 pt-1">
                        <div class="grid grid-cols-3 gap-1 w-[104px]">
                            <div></div>
                            <button onpointerdown="startMobaMove(0, -1)" onpointerup="stopMobaMove()" onpointerleave="stopMobaMove()" class="h-8 rounded-lg bg-slate-800 active:bg-sky-500 text-white text-xs flex items-center justify-center cursor-pointer"><i class="fa-solid fa-caret-up"></i></button>
                            <div></div>
                            <button onpointerdown="startMobaMove(-1, 0)" onpointerup="stopMobaMove()" onpointerleave="stopMobaMove()" class="h-8 rounded-lg bg-slate-800 active:bg-sky-500 text-white text-xs flex items-center justify-center cursor-pointer"><i class="fa-solid fa-caret-left"></i></button>
                            <div class="h-8 rounded-lg bg-slate-900 border border-slate-800 flex items-center justify-center text-[9px] text-slate-500">MOVE</div>
                            <button onpointerdown="startMobaMove(1, 0)" onpointerup="stopMobaMove()" onpointerleave="stopMobaMove()" class="h-8 rounded-lg bg-slate-800 active:bg-sky-500 text-white text-xs flex items-center justify-center cursor-pointer"><i class="fa-solid fa-caret-right"></i></button>
                            <div></div>
                            <button onpointerdown="startMobaMove(0, 1)" onpointerup="stopMobaMove()" onpointerleave="stopMobaMove()" class="h-8 rounded-lg bg-slate-800 active:bg-sky-500 text-white text-xs flex items-center justify-center cursor-pointer"><i class="fa-solid fa-caret-down"></i></button>
                            <div></div>
                        </div>

                        <div class="flex flex-col items-end gap-1.5">
                            <div class="flex items-center gap-1.5">
                                <button id="moba-btn-c1" onclick="castMobaSkillSlot(1)" class="w-10 h-10 rounded-full bg-sky-600 hover:bg-sky-500 border-2 border-sky-300 text-white font-black text-[10px] shadow cursor-pointer">C1<br>-30</button>
                                <button id="moba-btn-c2" onclick="castMobaSkillSlot(2)" class="w-10 h-10 rounded-full bg-amber-600 hover:bg-amber-500 border-2 border-amber-300 text-white font-black text-[10px] shadow cursor-pointer">C2<br>Lướt</button>
                                <button id="moba-btn-c3" onclick="castMobaSkillSlot(3)" class="w-11 h-11 rounded-full bg-rose-600 hover:bg-rose-500 border-2 border-amber-300 text-white font-black text-[10px] shadow cursor-pointer">C3<br>Bom</button>
                            </div>
                            <button onclick="mobaNormalAttack()" class="px-3.5 py-1.5 rounded-full bg-gradient-to-r from-cyan-500 to-blue-600 hover:brightness-110 border border-white/60 text-white font-extrabold text-[11px] shadow-lg active:scale-95 cursor-pointer">
                                <i class="fa-solid fa-sword mr-1"></i>Đánh thường (-10 máu)
                            </button>
                        </div>
                    </div>
                </div>
            `;
        }

        function moveMobaHero(dx, dy) {
            const m = state.moba;
            const speed = state.fps < 22 ? 4 : 8;
            m.px = Math.max(20, Math.min(275, m.px + dx * speed));
            m.py = Math.max(20, Math.min(175, m.py + dy * speed));
            m.dirX = dx;
            m.dirY = dy;
            m.angle = Math.atan2(dy, dx) * (180 / Math.PI);

            const actor = document.getElementById('moba-player-actor');
            const arrow = document.getElementById('moba-aim-arrow');
            const swordWrap = document.getElementById('moba-sword-wrap');
            if (actor) { actor.style.left = `${m.px}px`; actor.style.top = `${m.py}px`; }
            if (arrow) arrow.style.transform = `translateY(-50%) rotate(${m.angle}deg)`;
            if (swordWrap) swordWrap.style.transform = `translateY(-50%) rotate(${m.angle}deg)`;
        }

        function damageMobaEnemy(amount, label) {
            const m = state.moba;
            if (m.enemyHp <= 0) return;
            m.enemyHp = Math.max(0, m.enemyHp - amount);
            const bar = document.getElementById('moba-enemy-hp-bar');
            if (bar) bar.style.width = `${(m.enemyHp / m.enemyMaxHp) * 100}%`;

            const fx = document.getElementById('moba-fx-layer');
            if (fx) {
                const pop = document.createElement('div');
                pop.className = 'absolute text-xs font-black text-amber-300 drop-shadow animate-bounce';
                pop.style.left = '212px';
                pop.style.top = '65px';
                pop.textContent = label || `-${amount}`;
                fx.appendChild(pop);
                setTimeout(() => pop.remove(), 550);
            }

            if (m.enemyHp === 0) {
                showPhoneToast('Hạ gục mục tiêu! Hồi sinh sau 2s');
                setTimeout(() => {
                    m.enemyHp = m.enemyMaxHp;
                    const b = document.getElementById('moba-enemy-hp-bar');
                    if (b) b.style.width = '100%';
                }, 2000);
            }
        }

        function mobaNormalAttack() {
            const m = state.moba;
            m.swordDrawn = true;
            m.swordTimer = 5.0;
            const swordWrap = document.getElementById('moba-sword-wrap');
            const swordBlade = document.getElementById('moba-sword-blade');
            if (swordWrap) swordWrap.classList.remove('hidden');
            if (swordBlade) {
                swordBlade.classList.remove('sword-slashing');
                void swordBlade.offsetWidth;
                swordBlade.classList.add('sword-slashing');
            }
            if (Math.hypot(225 - m.px, 95 - m.py) <= 75) {
                damageMobaEnemy(10, '-10 ⚔️');
                playBeep(820, 0.05);
            } else {
                playBeep(520, 0.04);
            }
        }

        function castMobaSkillSlot(slot) {
            const m = state.moba;
            const rad = (m.angle * Math.PI) / 180;
            if (slot === 1) {
                if (m.cd1 > 0) { showPhoneToast(`Chiêu 1 đang hồi (${m.cd1.toFixed(1)}s)`); return; }
                m.cd1 = 3.0;
                m.projectiles.push({ x: m.px, y: m.py, vx: Math.cos(rad) * 7.5, vy: Math.sin(rad) * 7.5, life: 45 });
                playBeep(760, 0.05);
            } else if (slot === 2) {
                if (m.cd2 > 0) { showPhoneToast(`Chiêu 2 đang hồi (${m.cd2.toFixed(1)}s)`); return; }
                m.cd2 = 4.0;
                moveMobaHero(m.dirX * 4, m.dirY * 4);
                if (Math.hypot(225 - m.px, 95 - m.py) <= 65) damageMobaEnemy(20, '-20 ⚡');
                playBeep(680, 0.05);
            } else if (slot === 3) {
                if (m.cd3 > 0) { showPhoneToast(`Chiêu 3 đang hồi (${m.cd3.toFixed(1)}s)`); return; }
                m.cd3 = 7.0;
                m.bombs.push({ x: m.px, y: m.py, vx: Math.cos(rad) * 5.2, vy: Math.sin(rad) * 5.2, life: 28 });
                playBeep(560, 0.06);
            }
        }

        function triggerMobaBombExplosion(bx, by) {
            const fx = document.getElementById('moba-fx-layer');
            if (fx) {
                const blast = document.createElement('div');
                blast.className = 'absolute w-28 h-28 -translate-x-1/2 -translate-y-1/2 rounded-full border-4 border-amber-400 bg-gradient-to-r from-rose-500/50 to-amber-400/50 slash-arc-fx';
                blast.style.left = `${bx}px`;
                blast.style.top = `${by}px`;
                fx.appendChild(blast);
                setTimeout(() => blast.remove(), 380);
            }
            if (Math.hypot(225 - bx, 95 - by) <= 78) damageMobaEnemy(80, '-80 💣💥');
            playBeep(220, 0.14);
        }

        // ================= GAME GENSHIN 3D & CPU-Z =================
        function renderHeavyGameApp() {
            document.getElementById('app-window-body').innerHTML = `
                <div class="flex-1 rounded-2xl overflow-hidden bg-gradient-to-b from-purple-950 via-rose-950 to-slate-950 border border-rose-500/40 p-3 flex flex-col justify-between select-none">
                    <div class="flex justify-between text-[10px] font-bold"><span class="text-rose-300">Ray Tracing • 4K Ultra</span><span class="text-amber-300">Tải GPU: 98%</span></div>
                    <div class="my-auto flex flex-col items-center text-center">
                        <div class="w-20 h-20 rounded-full bg-gradient-to-tr from-rose-500 to-amber-400 animate-spin flex items-center justify-center shadow-[0_0_30px_rgba(244,63,94,0.7)]" style="animation-duration: 3s;">
                            <i class="fa-solid fa-dragon text-3xl text-white"></i>
                        </div>
                        <p class="text-[11px] text-rose-200 font-bold mt-3">Đang render hiệu ứng hạt nặng...</p>
                    </div>
                </div>
            `;
        }

        function renderCpuzApp() {
            document.getElementById('app-window-body').innerHTML = `
                <div class="space-y-2 text-xs">
                    <div class="p-3 rounded-xl bg-slate-900 border border-slate-800">
                        <div class="text-[10px] text-sky-400 font-bold uppercase">Thiết bị & Chipset</div>
                        <div class="text-sm font-extrabold text-white mt-0.5">${state.deviceName}</div>
                        <div class="text-slate-300 mt-1">SoC: <strong>${state.chipName}</strong> (${state.chipProcess}) • ${state.chipClock}</div>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-900 border border-slate-800">
                        <div class="text-[10px] text-emerald-400 font-bold uppercase">Bộ nhớ & Nhiệt độ</div>
                        <div class="text-slate-300 mt-1">RAM: <strong>${state.ramTotal} GB</strong> • Nhiệt độ: <strong>${state.temperature.toFixed(1)}°C</strong></div>
                    </div>
                </div>
            `;
        }

        function repairDevice() {
            state.exploded = false;
            state.temperature = 36.0;
            state.cpuLoad = 18;
            state.battery = 88;
            document.getElementById('slider-cpu-load').value = 18;
            document.getElementById('panel-cpu-val').textContent = '18%';
            document.getElementById('explosion-overlay').classList.add('hidden');
            document.getElementById('phone-chassis').classList.remove('shake-heavy');
            goHome();
            showPhoneToast('Đã khôi phục thiết bị hoàn hảo!');
        }

        // ================= VÒNG LẶP MÔ PHỎNG =================
        let lastFrameTime = performance.now();
        function simulationLoop(now) {
            const dt = Math.min(0.1, (now - lastFrameTime) / 1000);
            lastFrameTime = now;

            if (!state.exploded) {
                const coolerActive = state.coolerAttached && state.coolerPowered;
                let targetTemp = 34 + (state.cpuLoad * 0.72 * state.chipHeatFactor);
                if (coolerActive) {
                    const coolDrop = (state.coolerWatts / 30) * 34 + (state.coolerOverclock ? 14 : 0);
                    targetTemp = Math.min(54, Math.max(18, targetTemp - coolDrop));
                }
                state.temperature += (targetTemp - state.temperature) * dt * (targetTemp > state.temperature ? 0.48 : 0.65);

                if (!coolerActive && state.temperature >= 105) {
                    state.exploded = true;
                    document.getElementById('explosion-reason').textContent = `Chip ${state.chipName} chạm ngưỡng ${state.temperature.toFixed(1)}°C gây nổ pin!`;
                    document.getElementById('explosion-overlay').classList.remove('hidden');
                    document.getElementById('phone-chassis').classList.remove('shake-heavy');
                    playBeep(140, 0.35);
                }

                let extraRam = state.currentApp === 'game_heavy' ? 6.8 : (state.currentApp === 'game_medium' ? 2.8 : (state.currentApp === 'tiktok' ? 1.4 : 0));
                state.ramUsed = Math.min(state.ramTotal, 2.6 + extraRam + (state.cpuLoad / 100) * 1.2);

                const coolingBonus = coolerActive ? Math.round((state.coolerWatts / 30) * 36 + (state.coolerOverclock ? 12 : 0)) : 0;
                const perf = state.chipPerfFactor || 1.0;
                let targetFps = Math.min(120, Math.round(105 * perf));
                if (state.currentApp === 'game_heavy') {
                    targetFps = coolerActive ? Math.min(60, Math.round((20 + coolingBonus) * perf)) : Math.round(14 * perf);
                } else if (state.currentApp === 'game_medium') {
                    targetFps = Math.min(60, Math.round(58 * perf));
                }
                state.fps = Math.max(8, Math.round(targetFps + (Math.random() * 4 - 2)));

                if (state.currentApp === 'game_light') {
                    const f = state.flappy;
                    f.velocity += 0.28;
                    f.birdY += f.velocity;
                    f.pipeX -= 2.6;
                    if (f.pipeX < -40) { f.pipeX = 280; f.gapY = 55 + Math.random() * 95; f.score += 1; const scEl = document.getElementById('flappy-score'); if (scEl) scEl.textContent = f.score; }
                    if (f.birdY > 240 || f.birdY < 0) { f.birdY = 110; f.velocity = 0; }
                    const bEl = document.getElementById('flappy-bird');
                    const pTop = document.getElementById('flappy-pipe-top');
                    const pBot = document.getElementById('flappy-pipe-bot');
                    if (bEl) bEl.style.top = `${f.birdY}px`;
                    if (pTop) { pTop.style.left = `${f.pipeX}px`; pTop.style.height = `${f.gapY}px`; }
                    if (pBot) { pBot.style.left = `${f.pipeX}px`; pBot.style.top = `${f.gapY + 85}px`; }
                } else if (state.currentApp === 'game_medium') {
                    const m = state.moba;
                    if (m.cd1 > 0) m.cd1 = Math.max(0, m.cd1 - dt);
                    if (m.cd2 > 0) m.cd2 = Math.max(0, m.cd2 - dt);
                    if (m.cd3 > 0) m.cd3 = Math.max(0, m.cd3 - dt);

                    const b1 = document.getElementById('moba-btn-c1');
                    const b2 = document.getElementById('moba-btn-c2');
                    const b3 = document.getElementById('moba-btn-c3');
                    if (b1) { b1.innerHTML = m.cd1 > 0 ? `C1<br>${m.cd1.toFixed(1)}s` : 'C1<br>-30'; b1.classList.toggle('opacity-50', m.cd1 > 0); }
                    if (b2) { b2.innerHTML = m.cd2 > 0 ? `C2<br>${m.cd2.toFixed(1)}s` : 'C2<br>Lướt'; b2.classList.toggle('opacity-50', m.cd2 > 0); }
                    if (b3) { b3.innerHTML = m.cd3 > 0 ? `C3<br>${m.cd3.toFixed(1)}s` : 'C3<br>Bom'; b3.classList.toggle('opacity-50', m.cd3 > 0); }

                    if (m.swordDrawn) {
                        m.swordTimer -= dt;
                        if (m.swordTimer <= 0) {
                            m.swordDrawn = false;
                            const sw = document.getElementById('moba-sword-wrap');
                            if (sw) sw.classList.add('hidden');
                        }
                    }

                    const fx = document.getElementById('moba-fx-layer');
                    if (fx) {
                        fx.querySelectorAll('.moba-proj').forEach(el => el.remove());
                        m.projectiles = m.projectiles.filter(p => {
                            const prevX = p.x, prevY = p.y;
                            p.x += p.vx;
                            p.y += p.vy;
                            p.life--;
                            const hit = Math.hypot(225 - p.x, 95 - p.y) <= 32 || Math.hypot(225 - (prevX + p.x) * 0.5, 95 - (prevY + p.y) * 0.5) <= 32;
                            if (hit) { damageMobaEnemy(30, '-30 🔥'); return false; }
                            if (p.life <= 0) return false;
                            const dot = document.createElement('div');
                            dot.className = 'moba-proj absolute w-4 h-4 -translate-x-1/2 -translate-y-1/2 rounded-full bg-cyan-300 border-2 border-white shadow-[0_0_12px_#38bdf8]';
                            dot.style.left = `${p.x}px`;
                            dot.style.top = `${p.y}px`;
                            fx.appendChild(dot);
                            return true;
                        });

                        m.bombs = m.bombs.filter(b => {
                            b.x += b.vx;
                            b.y += b.vy;
                            b.life--;
                            if (Math.hypot(225 - b.x, 95 - b.y) <= 30 || b.life <= 0) {
                                triggerMobaBombExplosion(b.x, b.y);
                                return false;
                            }
                            const bombEl = document.createElement('div');
                            bombEl.className = 'moba-proj absolute w-6 h-6 -translate-x-1/2 -translate-y-1/2 rounded-full bg-slate-900 border-2 border-amber-400 text-[11px] flex items-center justify-center shadow-[0_0_15px_#f59e0b]';
                            bombEl.style.left = `${b.x}px`;
                            bombEl.style.top = `${b.y}px`;
                            bombEl.textContent = '💣';
                            fx.appendChild(bombEl);
                            return true;
                        });
                    }
                }

                const tStr = `${state.temperature.toFixed(1)}°C`;
                document.getElementById('header-temp-badge').innerHTML = `<i class="fa-solid fa-temperature-half mr-1"></i>${tStr}`;
                document.getElementById('header-fps-badge').innerHTML = `<i class="fa-solid fa-gauge-high mr-1"></i>${state.fps} FPS`;
                document.getElementById('status-temp').textContent = `${Math.round(state.temperature)}°C`;
                document.getElementById('home-fps-pill').textContent = `${state.fps} FPS`;
                document.getElementById('home-ram-label').textContent = `RAM: ${state.ramUsed.toFixed(1)} / ${state.ramTotal} GB`;
                document.getElementById('home-ram-bar').style.width = `${Math.min(100, (state.ramUsed / state.ramTotal) * 100)}%`;

                document.getElementById('metric-temp').textContent = tStr;
                document.getElementById('metric-fps').textContent = `${state.fps} FPS`;
                document.getElementById('metric-ram').textContent = `${state.ramUsed.toFixed(1)} / ${state.ramTotal} GB`;

                const badgeTemp = document.getElementById('cooler-badge-temp');
                const badgeWatts = document.getElementById('cooler-badge-watts');
                if (badgeTemp) badgeTemp.textContent = `${getCoolerTemp().toFixed(1)}°C`;
                if (badgeWatts) badgeWatts.textContent = `${state.coolerPowered ? state.coolerWatts : 0}W`;

                const chassis = document.getElementById('phone-chassis');
                const thermalState = document.getElementById('panel-thermal-state');
                if (state.temperature >= 85) {
                    chassis.classList.add('shake-heavy');
                    thermalState.textContent = 'NGUY HIỂM QUÁ NHIỆT!';
                    thermalState.className = 'text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-rose-500/20 text-rose-300';
                } else {
                    chassis.classList.remove('shake-heavy');
                    thermalState.textContent = state.temperature >= 60 ? 'Đang ấm lên' : 'Mát mẻ';
                    thermalState.className = `text-[11px] font-bold px-2.5 py-0.5 rounded-full ${state.temperature >= 60 ? 'bg-amber-500/20 text-amber-300' : 'bg-emerald-500/15 text-emerald-300'}`;
                }

                updateDynamicIsland();
            }
            requestAnimationFrame(simulationLoop);
        }

        window.onload = function () {
            const statusBar = document.getElementById('phone-status-bar');
            const pullZone = document.getElementById('cc-pull-zone');
            const homeScreen = document.getElementById('home-screen');
            const cc = document.getElementById('control-center');
            let dragStartY = null;
            let closeStartY = null;

            const onPullStart = (e) => {
                if (!state.screenOn) return;
                if (e.target.closest('#dynamic-island, button, input')) return;
                dragStartY = e.clientY;
                if (e.currentTarget && e.currentTarget.setPointerCapture) {
                    try { e.currentTarget.setPointerCapture(e.pointerId); } catch (err) {}
                }
                cc.classList.remove('hidden', 'pointer-events-none');
                cc.classList.add('pointer-events-auto');
                cc.style.transition = 'none';
            };
            const onPullMove = (e) => {
                if (dragStartY === null) return;
                const dy = Math.max(0, Math.min(620, e.clientY - dragStartY));
                cc.style.transform = `translateY(${-100 + (dy / 620) * 100}%)`;
            };
            const onPullEnd = (e) => {
                if (dragStartY === null) return;
                const dy = e.clientY - dragStartY;
                dragStartY = null;
                if (dy > 28) openControlCenter();
                else closeControlCenter();
            };

            [statusBar, pullZone].forEach(el => {
                if (!el) return;
                el.addEventListener('pointerdown', onPullStart);
                el.addEventListener('pointermove', onPullMove);
                el.addEventListener('pointerup', onPullEnd);
                el.addEventListener('pointercancel', () => {
                    if (dragStartY !== null) { dragStartY = null; closeControlCenter(); }
                });
            });

            // Cho phép vuốt từ nửa trên màn hình chính xuống để kéo Trung tâm thông báo
            if (homeScreen) {
                let homePullY = null;
                homeScreen.addEventListener('pointerdown', (e) => {
                    if (!state.screenOn || e.target.closest('button')) return;
                    const rect = homeScreen.getBoundingClientRect();
                    if (e.clientY - rect.top <= 170) {
                        homePullY = e.clientY;
                        cc.classList.remove('hidden', 'pointer-events-none');
                        cc.classList.add('pointer-events-auto');
                        cc.style.transition = 'none';
                    }
                });
                homeScreen.addEventListener('pointermove', (e) => {
                    if (homePullY === null) return;
                    const dy = Math.max(0, Math.min(620, e.clientY - homePullY));
                    cc.style.transform = `translateY(${-100 + (dy / 620) * 100}%)`;
                });
                homeScreen.addEventListener('pointerup', (e) => {
                    if (homePullY === null) return;
                    const dy = e.clientY - homePullY;
                    homePullY = null;
                    if (dy > 32) openControlCenter();
                    else closeControlCenter();
                });
            }

            if (cc) {
                cc.addEventListener('pointerdown', (e) => {
                    if (e.target.closest('button, input, label')) return;
                    closeStartY = e.clientY;
                    if (cc.setPointerCapture) {
                        try { cc.setPointerCapture(e.pointerId); } catch (err) {}
                    }
                    cc.style.transition = 'none';
                });
                cc.addEventListener('pointermove', (e) => {
                    if (closeStartY === null) return;
                    const dy = Math.min(0, e.clientY - closeStartY);
                    cc.style.transform = `translateY(${(dy / 620) * 100}%)`;
                });
                cc.addEventListener('pointerup', (e) => {
                    if (closeStartY === null) return;
                    const dy = e.clientY - closeStartY;
                    closeStartY = null;
                    if (dy < -35) closeControlCenter();
                    else openControlCenter();
                });
            }

            // Vuốt lên trên màn hình khóa chính để hiện bàn phím mật mã
            const lockCover = document.getElementById('lock-cover-view');
            if (lockCover) {
                let lockSwipeY = null;
                lockCover.addEventListener('pointerdown', (e) => {
                    if (e.target.closest('button')) return;
                    lockSwipeY = e.clientY;
                });
                lockCover.addEventListener('pointerup', (e) => {
                    if (lockSwipeY === null) return;
                    const dy = e.clientY - lockSwipeY;
                    lockSwipeY = null;
                    if (dy < -30) showLockPasscodeStep();
                });
            }

            requestAnimationFrame(simulationLoop);
        };
    </script>
</body>
</html>
