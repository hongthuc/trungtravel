<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Trung Travel - Thuê Xe Tự Lái &amp; Có Tài Xế Đà Nẵng | trungtravel.com</title>
    <meta name="description" content="Trung Travel (trungtravel.com) chuyên cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng. Hotline: 0905.810.167.">

    <!-- Ảnh thumbnail logo khi chia sẻ link trang web (Open Graph & Twitter Card) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://trungtravel.com/">
    <meta property="og:title" content="Trung Travel - Thuê Xe Tự Lái &amp; Du Lịch Đà Nẵng | trungtravel.com">
    <meta property="og:description" content="Dịch vụ cho thuê xe tự lái đời mới, xe điện VinFast, xe có tài xế 4-29 chỗ &amp; Limousine tại Đà Nẵng. Giao xe tận nơi, giá ưu đãi. Hotline: 0905.810.167.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1YDQGcYfsiqzHQt5rsL71Xf9M2Bo7m2CZ&amp;sz=w1000">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1YDQGcYfsiqzHQt5rsL71Xf9M2Bo7m2CZ=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Trung Travel - Thuê Xe Đà Nẵng | trungtravel.com">
    <meta name="twitter:description" content="Thuê xe tự lái &amp; có tài xế uy tín tại Đà Nẵng. Liên hệ: 0905.810.167.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1YDQGcYfsiqzHQt5rsL71Xf9M2Bo7m2CZ&amp;sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1YDQGcYfsiqzHQt5rsL71Xf9M2Bo7m2CZ&amp;sz=w256">

    <!-- Google Fonts: Inter & Roboto (chuẩn Flatsome) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome 6 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0B4F8A',    /* Xanh dương đậm chủ đạo theo logo du lịch */
                            dark: '#073763',       /* Xanh navy đậm */
                            light: '#EBF4FC',      /* Xanh nhạt nền */
                            accent: '#F58220',     /* Cam vàng nổi bật theo logo */
                            accentHover: '#DC6B0E',
                            sale: '#D26E4B'        /* Màu badge giảm giá chuẩn Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* =========================================================
           CẤU HÌNH CHUNG & CHỐNG TRÀN VIỀN / LỆCH PHẢI (FLATSOME STYLE)
           ========================================================= */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: #333333;
            background-color: #FFFFFF;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .ux-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .ux-container {
                width: 98%;
                max-width: 98%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* =========================================================
           MENU DANH MỤC CHUẨN FLATSOME (1 HÀNG, KHÔNG XUỐNG DÒNG TÊN)
           ========================================================= */
        .nav-desktop-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px 14px;
            margin: 0;
            padding: 0;
            list-style: none;
        }
        @media (min-width: 1280px) {
            .nav-desktop-list {
                gap: 4px 22px;
            }
        }
        .nav-desktop-item {
            position: relative;
        }
        .nav-desktop-link {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            white-space: nowrap; /* Bắt buộc không xuống dòng tên danh mục */
            font-size: 12.5px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.02em;
            color: #FFFFFF;
            padding: 11px 4px;
            transition: color 0.2s ease;
        }
        @media (min-width: 1280px) {
            .nav-desktop-link {
                font-size: 13px;
                padding: 12px 6px;
            }
        }
        .nav-desktop-link:hover {
            color: #FFD166;
        }

        /* Dropdown Submenu Flatsome */
        .nav-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-top: 3px solid #F58220;
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(7, 55, 99, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }
        .nav-desktop-item:hover .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown a {
            display: block;
            padding: 9px 16px;
            font-size: 13px;
            font-weight: 500;
            color: #334155;
            white-space: nowrap;
            transition: background-color 0.15s, color 0.15s, padding-left 0.15s;
        }
        .nav-dropdown a:hover {
            background-color: #EBF4FC;
            color: #0B4F8A;
            padding-left: 20px;
        }

        /* =========================================================
           BANNER TỰ TRƯỢT CHUYÊN NGHIỆP:
           - Điện thoại: đúng 300 × 250 px, căn giữa an toàn
           - Máy tính: đúng tỷ lệ 1920 × 1000 px
           ========================================================= */
        .banner-wrapper {
            width: 100%;
            display: flex;
            justify-content: center;
            background-color: #F8FAFC;
        }
        .hero-slider {
            position: relative;
            overflow: hidden;
            /* Kích thước chuẩn 300x250 px trên điện thoại */
            width: 300px;
            max-width: 100%;
            height: 250px;
            border-radius: 10px;
            margin: 10px auto;
            box-shadow: 0 6px 20px rgba(7, 55, 99, 0.12);
            background-color: #073763;
        }
        @media (min-width: 768px) {
            .hero-slider {
                width: 100%;
                max-width: 1920px;
                height: auto;
                aspect-ratio: 1920 / 1000;
                border-radius: 12px;
                margin: 12px auto 0 auto;
            }
        }
        .hero-slides-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .hero-slide {
            position: relative;
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            overflow: hidden;
        }

        /* =========================================================
           TIÊU ĐỀ DANH MỤC CHUẨN FLATSOME (SECTION TITLE)
           ========================================================= */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E5E7EB;
            margin-bottom: 16px;
            gap: 8px;
        }
        .flatsome-section-title h2 {
            position: relative;
            margin: 0;
            padding-bottom: 8px;
            font-size: 14px;
            font-weight: 700;
            text-transform: uppercase;
            color: #0B4F8A;
            letter-spacing: 0.02em;
            line-height: 1.3;
        }
        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 16px;
                padding-bottom: 10px;
            }
        }
        .flatsome-section-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -2px;
            width: 100%;
            height: 2px;
            background-color: #F58220;
        }

        /* =========================================================
           CARD SẢN PHẨM CHUẨN FLATSOME (TÊN CHỮ NHỎ, KHÔNG CẮT CHỮ, % GÓC TRÁI TRÊN)
           ========================================================= */
        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #EAECEF;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
            position: relative;
        }
        .flatsome-product-card:hover {
            box-shadow: 0 8px 24px rgba(11, 79, 138, 0.12);
            border-color: #CBD5E1;
            transform: translateY(-2px);
        }
        .flatsome-thumb {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            background-color: #F1F5F9;
            overflow: hidden;
        }
        .flatsome-thumb img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.45s ease;
            display: block;
        }
        .flatsome-product-card:hover .flatsome-thumb img {
            transform: scale(1.05);
        }

        /* Badge % giảm giá chuẩn Flatsome nằm góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: #D26E4B;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
            line-height: 1;
        }
        @media (min-width: 768px) {
            .flatsome-sale-badge {
                width: 42px;
                height: 42px;
                font-size: 12px;
                top: 10px;
                left: 10px;
            }
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền và không thiếu chữ */
        .flatsome-product-title {
            font-size: 12px;
            font-weight: 600;
            color: #1E293B;
            line-height: 1.4;
            word-break: break-word;
            overflow-wrap: break-word;
            margin: 0;
        }
        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13px;
            }
        }

        /* Thanh cuộn ngang mượt cho dải danh mục nhanh trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* =========================================================
           CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO - FACEBOOK - HOTLINE)
           ========================================================= */
        .floating-contact-wrap {
            position: fixed;
            right: 12px;
            bottom: 18px;
            z-index: 90;
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: flex-end;
        }
        @media (min-width: 768px) {
            .floating-contact-wrap {
                right: 20px;
                bottom: 24px;
                gap: 12px;
            }
        }
        .float-btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            height: 44px;
            min-width: 44px;
            border-radius: 9999px;
            color: #FFFFFF;
            font-weight: 600;
            font-size: 13px;
            text-decoration: none;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            position: relative;
        }
        @media (min-width: 768px) {
            .float-btn {
                padding: 0 16px 0 12px;
                height: 46px;
            }
        }
        .float-btn:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 6px 18px rgba(0, 0, 0, 0.28);
        }
        .float-btn-hotline {
            background: linear-gradient(135deg, #EF4444, #DC2626);
            animation: pulseRing 2s infinite;
        }
        .float-btn-zalo {
            background: linear-gradient(135deg, #0084FF, #0068FF);
        }
        .float-btn-fb {
            background: linear-gradient(135deg, #1877F2, #0C5DC7);
        }
        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(239, 68, 68, 0); }
            100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); }
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- =========================================================
         HEADER CHUẨN FLATSOME (2 HÀNG):
         - Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ đặt xe (KHÔNG có nút Gọi ngay)
         - Hàng dưới: Danh mục 1 hàng gọn đẹp trên máy tính
         ========================================================= -->
    <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG TRÊN: LOGO + TÌM KIẾM + GIỎ HÀNG -->
        <div class="ux-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-6">
                <!-- Nút Menu Mobile -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden inline-flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light shrink-0">
                    <i class="fa-solid fa-bars text-lg"></i>
                </button>

                <!-- Logo Trung Travel (chỉnh gọn nhỏ lại) -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                    <div class="h-10 md:h-11 w-auto flex items-center">
                        <img
                            src="https://drive.google.com/thumbnail?id=1YDQGcYfsiqzHQt5rsL71Xf9M2Bo7m2CZ&sz=w400"
                            data-fallback="https://lh3.googleusercontent.com/d/1YDQGcYfsiqzHQt5rsL71Xf9M2Bo7m2CZ=w400"
                            alt="Logo Trung Travel"
                            class="h-10 md:h-11 w-auto max-w-[115px] md:max-w-[135px] object-contain rounded"
                            onerror="handleDriveImgError(this, 'TRUNG TRAVEL')"
                        >
                    </div>
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm md:text-base font-extrabold tracking-tight text-brand-primary uppercase">TRUNG TRAVEL</span>
                        <span class="text-[10px] font-medium text-slate-500">trungtravel.com • Đà Nẵng</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm (Desktop hiển thị trực tiếp, Mobile gọn đẹp) -->
                <div class="hidden md:block flex-1 max-w-xl relative">
                    <form id="desktopSearchForm" class="relative flex items-center">
                        <input
                            id="desktopSearchInput"
                            type="text"
                            placeholder="Tìm xe tự lái, xe điện VinFast, xe có tài, tuyến điểm..."
                            autocomplete="off"
                            class="w-full h-10 pl-4 pr-11 text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1.5 w-8 h-8 rounded-full bg-brand-primary text-white hover:bg-brand-dark flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="desktopSearchResults" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl max-h-80 overflow-y-auto z-50"></div>
                </div>

                <!-- Nhóm phải: Nút tìm kiếm Mobile + Giỏ đặt xe -->
                <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
                    <!-- Nút mở tìm kiếm trên mobile -->
                    <button id="mobileSearchToggle" type="button" aria-label="Tìm kiếm" class="md:hidden inline-flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100">
                        <i class="fa-solid fa-magnifying-glass text-base"></i>
                    </button>

                    <!-- Nút Giỏ hàng / Giỏ đặt xe chuẩn Flatsome -->
                    <button id="openCartBtn" type="button" class="inline-flex items-center gap-2 h-10 px-3 sm:px-4 rounded-full border border-brand-primary/25 bg-brand-light/70 hover:bg-brand-primary hover:text-white text-brand-primary transition group">
                        <div class="relative">
                            <i class="fa-solid fa-cart-shopping text-sm sm:text-base"></i>
                            <span id="cartCountBadge" class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold flex items-center justify-center">0</span>
                        </div>
                        <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ đặt xe</span>
                    </button>
                </div>
            </div>

            <!-- Thanh tìm kiếm xổ xuống trên Mobile -->
            <div id="mobileSearchBox" class="hidden md:hidden mt-2 pt-2 border-t border-slate-100 relative">
                <form id="mobileSearchForm" class="relative flex items-center">
                    <input
                        id="mobileSearchInput"
                        type="text"
                        placeholder="Nhập tên xe (Vios, Carnival, VF5, 16 chỗ...)"
                        autocomplete="off"
                        class="w-full h-9 pl-3.5 pr-10 text-xs bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary"
                    >
                    <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 w-7 h-7 rounded-full bg-brand-primary text-white flex items-center justify-center">
                        <i class="fa-solid fa-magnifying-glass text-[11px]"></i>
                    </button>
                </form>
                <div id="mobileSearchResults" class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-slate-200 rounded-xl shadow-lg max-h-64 overflow-y-auto z-50"></div>
            </div>
        </div>

        <!-- HÀNG DƯỚI: THANH DANH MỤC TRÊN MÁY TÍNH (VIẾT LIỀN 1 HÀNG, KHÔNG XUỐNG DÒNG TÊN DANH MỤC) -->
        <nav class="hidden lg:block bg-brand-primary w-full border-t border-brand-dark/30" aria-label="Danh mục chính">
            <div class="ux-container">
                <ul class="nav-desktop-list">
                    <li class="nav-desktop-item">
                        <a href="#trang-chu" class="nav-desktop-link">Trang chủ</a>
                    </li>
                    <li class="nav-desktop-item">
                        <a href="#gioi-thieu" class="nav-desktop-link">Giới thiệu</a>
                    </li>
                    <li class="nav-desktop-item">
                        <a href="#thue-xe-tu-lai" class="nav-desktop-link">
                            <span>Thuê xe tự lái</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#cat-4-cho">Thuê xe 4 chỗ tự lái</a>
                            <a href="#cat-5-cho">Thuê xe 5 chỗ tự lái</a>
                            <a href="#cat-7-cho">Thuê xe 7 chỗ tự lái</a>
                            <a href="#cat-xe-dien">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
                            <a href="#cat-so-san-tu-dong" onclick="filterTransmission('all')">Thuê xe số sàn / Số tự động</a>
                        </div>
                    </li>
                    <li class="nav-desktop-item">
                        <a href="#cat-co-tai" class="nav-desktop-link">
                            <span>Thuê xe có tài xế</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#cat-co-tai">Thuê xe 4 chỗ có tài</a>
                            <a href="#cat-co-tai">Thuê xe 7 chỗ có tài</a>
                            <a href="#cat-co-tai">Thuê xe 16 chỗ</a>
                            <a href="#cat-co-tai">Thuê xe 29 chỗ</a>
                            <a href="#cat-co-tai">Thuê xe Limousine cao cấp</a>
                        </div>
                    </li>
                    <li class="nav-desktop-item">
                        <a href="#cat-dich-vu" class="nav-desktop-link">
                            <span>Dịch vụ &amp; Tuyến điểm</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown">
                            <a href="#cat-dich-vu">Đưa đón sân bay Đà Nẵng</a>
                            <a href="#cat-dich-vu">Thuê xe đi Hội An – Cù Lao Chàm</a>
                            <a href="#cat-dich-vu">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                            <a href="#cat-dich-vu">Thuê xe đi Huế – Lăng Cô</a>
                            <a href="#cat-dich-vu">Thuê xe cưới hỏi / Sự kiện</a>
                            <a href="#cat-dich-vu">Thuê xe theo tháng</a>
                        </div>
                    </li>
                    <li class="nav-desktop-item">
                        <a href="#bang-gia" class="nav-desktop-link">Bảng giá</a>
                    </li>
                    <li class="nav-desktop-item">
                        <a href="#tin-tuc" class="nav-desktop-link">Tin tức</a>
                    </li>
                    <li class="nav-desktop-item">
                        <a href="#lien-he" class="nav-desktop-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- THANH DANH MỤC TRƯỢT NGANG NHANH GỌN TRÊN ĐIỆN THOẠI -->
        <div class="lg:hidden bg-brand-primary px-2.5 py-1.5 border-t border-brand-dark/20">
            <div class="flex items-center gap-2 overflow-x-auto no-scrollbar">
                <a href="#cat-4-cho" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white bg-white/15 hover:bg-brand-accent px-2.5 py-1 rounded-full transition">Xe 4 chỗ</a>
                <a href="#cat-5-cho" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white bg-white/15 hover:bg-brand-accent px-2.5 py-1 rounded-full transition">Xe 5 chỗ</a>
                <a href="#cat-7-cho" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white bg-white/15 hover:bg-brand-accent px-2.5 py-1 rounded-full transition">Xe 7 chỗ</a>
                <a href="#cat-xe-dien" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white bg-white/15 hover:bg-brand-accent px-2.5 py-1 rounded-full transition">Xe điện VinFast</a>
                <a href="#cat-co-tai" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white bg-white/15 hover:bg-brand-accent px-2.5 py-1 rounded-full transition">Xe có tài xế</a>
                <a href="#cat-dich-vu" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white bg-white/15 hover:bg-brand-accent px-2.5 py-1 rounded-full transition">Dịch vụ &amp; Tuyến</a>
                <a href="#bang-gia" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white bg-white/15 hover:bg-brand-accent px-2.5 py-1 rounded-full transition">Bảng giá</a>
                <a href="#tin-tuc" class="shrink-0 whitespace-nowrap text-[11px] font-semibold text-white bg-white/15 hover:bg-brand-accent px-2.5 py-1 rounded-full transition">Tin tức</a>
            </div>
        </div>
    </header>

    <!-- =========================================================
         MENU DRAWER TRÊN ĐIỆN THOẠI (ĐẦY ĐỦ DANH MỤC CHA & CON)
         ========================================================= -->
    <div id="mobileDrawerBackdrop" class="hidden fixed inset-0 bg-black/50 z-[95] transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85vw] bg-white z-[100] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
            <div class="flex items-center gap-2">
                <img src="https://drive.google.com/thumbnail?id=1YDQGcYfsiqzHQt5rsL71Xf9M2Bo7m2CZ&sz=w200" alt="Trung Travel" class="h-8 w-auto bg-white rounded px-1 py-0.5 object-contain" onerror="handleDriveImgError(this, 'TT')">
                <span class="font-bold text-sm uppercase tracking-wide">TRUNG TRAVEL</span>
            </div>
            <button id="closeMobileDrawer" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-white">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2 px-3 space-y-1 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block px-3 py-2.5 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary rounded-lg">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2.5 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary rounded-lg">Giới thiệu</a>

            <!-- Accordion: Thuê xe tự lái -->
            <div class="border-t border-slate-100 pt-1">
                <button type="button" class="accordion-toggle w-full flex items-center justify-between px-3 py-2.5 font-semibold text-slate-800 hover:bg-brand-light rounded-lg">
                    <span>Thuê xe tự lái</span>
                    <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
                </button>
                <div class="accordion-content hidden pl-4 pr-2 pb-2 space-y-1 text-xs text-slate-600">
                    <a href="#cat-4-cho" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe 4 chỗ tự lái</a>
                    <a href="#cat-5-cho" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe 5 chỗ tự lái</a>
                    <a href="#cat-7-cho" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe 7 chỗ tự lái</a>
                    <a href="#cat-xe-dien" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
                    <a href="#cat-so-san-tu-dong" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe số sàn / Số tự động</a>
                </div>
            </div>

            <!-- Accordion: Thuê xe có tài xế -->
            <div class="border-t border-slate-100 pt-1">
                <button type="button" class="accordion-toggle w-full flex items-center justify-between px-3 py-2.5 font-semibold text-slate-800 hover:bg-brand-light rounded-lg">
                    <span>Thuê xe có tài xế</span>
                    <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
                </button>
                <div class="accordion-content hidden pl-4 pr-2 pb-2 space-y-1 text-xs text-slate-600">
                    <a href="#cat-co-tai" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe 4 chỗ có tài</a>
                    <a href="#cat-co-tai" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe 7 chỗ có tài</a>
                    <a href="#cat-co-tai" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe 16 chỗ</a>
                    <a href="#cat-co-tai" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe 29 chỗ</a>
                    <a href="#cat-co-tai" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe Limousine cao cấp</a>
                </div>
            </div>

            <!-- Accordion: Dịch vụ & Tuyến điểm -->
            <div class="border-t border-slate-100 pt-1">
                <button type="button" class="accordion-toggle w-full flex items-center justify-between px-3 py-2.5 font-semibold text-slate-800 hover:bg-brand-light rounded-lg">
                    <span>Dịch vụ &amp; Tuyến điểm</span>
                    <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
                </button>
                <div class="accordion-content hidden pl-4 pr-2 pb-2 space-y-1 text-xs text-slate-600">
                    <a href="#cat-dich-vu" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Đưa đón sân bay Đà Nẵng</a>
                    <a href="#cat-dich-vu" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe đi Hội An – Cù Lao Chàm</a>
                    <a href="#cat-dich-vu" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                    <a href="#cat-dich-vu" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe đi Huế – Lăng Cô</a>
                    <a href="#cat-dich-vu" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe cưới hỏi / Sự kiện</a>
                    <a href="#cat-dich-vu" class="mobile-nav-link block py-1.5 hover:text-brand-primary">• Thuê xe theo tháng</a>
                </div>
            </div>

            <a href="#bang-gia" class="mobile-nav-link block px-3 py-2.5 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary rounded-lg border-t border-slate-100">Bảng giá</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2.5 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary rounded-lg">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-link block px-3 py-2.5 font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary rounded-lg">Liên hệ</a>
        </div>
        <div class="p-3 bg-slate-50 border-t border-slate-200 text-xs text-slate-600">
            <p class="font-semibold text-brand-primary">Hotline / Zalo: 0905.810.167</p>
            <p class="mt-0.5">Địa chỉ: TP. Đà Nẵng</p>
        </div>
    </aside>

    <!-- =========================================================
         PHẦN 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
         - Desktop: 1920 × 1000 px | Mobile: 300 × 250 px
         - Toàn bộ chữ và hình ảnh nằm gọn trong khung, cách xa viền
         ========================================================= -->
    <section id="trang-chu" class="banner-wrapper pb-2 md:pb-4">
        <div class="ux-container flex justify-center">
            <div id="heroSlider" class="hero-slider" aria-label="Banner khuyến mãi Trung Travel">
                <div id="heroSlidesTrack" class="hero-slides-track">

                    <!-- BANNER 1: THUÊ XE TỰ LÁI ĐÀ NẴNG -->
                    <div class="hero-slide" style="background: linear-gradient(125deg, #062C4F 0%, #0B4F8A 55%, #1269B0 100%);">
                        <!-- Lớp nền ảnh xe mờ dịu tạo chiều sâu -->
                        <img
                            src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600"
                            alt="Thuê xe tự lái Đà Nẵng Trung Travel"
                            class="absolute inset-0 w-full h-full object-cover opacity-20 mix-blend-luminosity pointer-events-none"
                            onerror="this.style.display='none'"
                        >
                        <!-- Nội dung cách xa viền an toàn trên cả Mobile 300x250 & Desktop 1920x1000 -->
                        <div class="relative z-10 w-full h-full flex items-center px-5 py-5 md:px-14 lg:px-24 xl:px-32 md:py-10">
                            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-3 md:gap-10 items-center">
                                <!-- Cột chữ bên trái -->
                                <div class="md:col-span-7 text-white text-left space-y-2 md:space-y-5">
                                    <p class="text-[9px] md:text-sm font-bold uppercase tracking-[0.14em] text-[#FFD166] m-0">
                                        TRUNG TRAVEL • TRUNGTRAVEL.COM
                                    </p>
                                    <h1 class="text-[15px] leading-[1.28] md:text-4xl lg:text-5xl xl:text-[56px] font-extrabold md:leading-[1.15] tracking-tight m-0">
                                        THUÊ XE TỰ LÁI ĐÀ NẴNG<br>
                                        <span class="text-[#FFD166]">XE ĐỜI MỚI – GIÁ TỐT NHẤT</span>
                                    </h1>
                                    <p class="text-[11px] leading-[1.45] md:text-base lg:text-lg text-slate-100 max-w-xl m-0">
                                        Đầy đủ xe 4 - 5 - 7 chỗ &amp; xe điện VinFast VF5, VF6, VF7. Giao nhận xe tận nơi sân bay, khách sạn tại Đà Nẵng.
                                    </p>
                                    <ul class="hidden md:flex flex-wrap gap-x-6 gap-y-2 text-sm lg:text-base text-white/95 pt-1">
                                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-[#FFD166]"></i> Thủ tục đơn giản 5 phút</li>
                                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-[#FFD166]"></i> 100% xe sạch đẹp, bảo dưỡng định kỳ</li>
                                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-[#FFD166]"></i> Hỗ trợ 24/7: 0905.810.167</li>
                                    </ul>
                                    <div class="flex items-center gap-2.5 md:gap-4 pt-1.5 md:pt-3">
                                        <a href="#thue-xe-tu-lai" class="inline-flex items-center gap-1.5 bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] md:text-sm lg:text-base font-bold px-3.5 py-1.5 md:px-6 md:py-3 rounded-full shadow-md transition">
                                            <span>Xem xe ngay</span>
                                            <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                        </a>
                                        <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] md:text-sm lg:text-base font-semibold px-3 py-1.5 md:px-5 md:py-3 rounded-full transition">
                                            <span>Nhận báo giá</span>
                                        </a>
                                    </div>
                                </div>

                                <!-- Cột ảnh xe bên phải (chỉ hiển thị trên tablet/desktop để mobile 300x250 thoáng tuyệt đối) -->
                                <div class="hidden md:flex md:col-span-5 justify-end items-center">
                                    <div class="w-full max-w-[540px] bg-white/10 backdrop-blur-sm p-3 lg:p-4 rounded-2xl border border-white/20 shadow-2xl">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1000"
                                            data-fallback="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1000"
                                            alt="Kia Carnival 2022 Trung Travel"
                                            class="w-full aspect-[16/10] object-cover rounded-xl"
                                            onerror="handleDriveImgError(this, 'Trung Travel')"
                                        >
                                        <div class="flex items-center justify-between text-white text-xs lg:text-sm mt-2.5 px-1">
                                            <span class="font-semibold">Dàn xe tự lái &amp; xe điện VinFast đời mới</span>
                                            <span class="font-bold text-[#FFD166]">Từ 650.000₫/ngày</span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2: THUÊ XE CÓ TÀI XẾ & TUYẾN ĐIỂM DU LỊCH -->
                    <div class="hero-slide" style="background: linear-gradient(125deg, #092642 0%, #0E4D7C 52%, #1C6E8C 100%);">
                        <img
                            src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1600"
                            alt="Thuê xe có tài xế Đà Nẵng Trung Travel"
                            class="absolute inset-0 w-full h-full object-cover opacity-20 mix-blend-luminosity pointer-events-none"
                            onerror="this.style.display='none'"
                        >
                        <div class="relative z-10 w-full h-full flex items-center px-5 py-5 md:px-14 lg:px-24 xl:px-32 md:py-10">
                            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-3 md:gap-10 items-center">
                                <!-- Cột chữ bên trái -->
                                <div class="md:col-span-7 text-white text-left space-y-2 md:space-y-5">
                                    <p class="text-[9px] md:text-sm font-bold uppercase tracking-[0.14em] text-[#FFD166] m-0">
                                        DỊCH VỤ DU LỊCH MIỀN TRUNG • ĐÀ NẴNG
                                    </p>
                                    <h2 class="text-[15px] leading-[1.28] md:text-4xl lg:text-5xl xl:text-[56px] font-extrabold md:leading-[1.15] tracking-tight m-0">
                                        XE CÓ TÀI XẾ 4–29 CHỖ<br>
                                        <span class="text-[#FFD166]">&amp; LIMOUSINE CAO CẤP</span>
                                    </h2>
                                    <p class="text-[11px] leading-[1.45] md:text-base lg:text-lg text-slate-100 max-w-xl m-0">
                                        Đưa đón sân bay Đà Nẵng, đi Hội An – Cù Lao Chàm – Bà Nà Hills – Huế – Lăng Cô trọn gói, đúng giờ.
                                    </p>
                                    <ul class="hidden md:flex flex-wrap gap-x-6 gap-y-2 text-sm lg:text-base text-white/95 pt-1">
                                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-[#FFD166]"></i> Tài xế rành đường, nhiệt tình</li>
                                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-[#FFD166]"></i> Giá trọn gói không phát sinh</li>
                                        <li class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-[#FFD166]"></i> Xe cưới hỏi &amp; hợp đồng tháng</li>
                                    </ul>
                                    <div class="flex items-center gap-2.5 md:gap-4 pt-1.5 md:pt-3">
                                        <a href="#cat-co-tai" class="inline-flex items-center gap-1.5 bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] md:text-sm lg:text-base font-bold px-3.5 py-1.5 md:px-6 md:py-3 rounded-full shadow-md transition">
                                            <span>Đặt xe có tài</span>
                                            <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                        </a>
                                        <a href="#cat-dich-vu" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] md:text-sm lg:text-base font-semibold px-3 py-1.5 md:px-5 md:py-3 rounded-full transition">
                                            <span>Xem tuyến điểm</span>
                                        </a>
                                    </div>
                                </div>

                                <!-- Cột ảnh xe bên phải (Desktop) -->
                                <div class="hidden md:flex md:col-span-5 justify-end items-center">
                                    <div class="w-full max-w-[540px] bg-white/10 backdrop-blur-sm p-3 lg:p-4 rounded-2xl border border-white/20 shadow-2xl">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1000"
                                            data-fallback="https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG=w1000"
                                            alt="Thuê xe Limousine cao cấp Đà Nẵng"
                                            class="w-full aspect-[16/10] object-cover rounded-xl"
                                            onerror="handleDriveImgError(this, 'Limousine Đà Nẵng')"
                                        >
                                        <div class="flex items-center justify-between text-white text-xs lg:text-sm mt-2.5 px-1">
                                            <span class="font-semibold">Đưa đón sân bay &amp; Tour Đà Nẵng – Hội An – Huế</span>
                                            <span class="font-bold text-[#FFD166]">Chỉ từ 180.000₫</span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng slider (nhỏ gọn, không che chữ) -->
                <button id="prevSlideBtn" type="button" aria-label="Banner trước" class="hidden md:flex absolute left-4 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/30 hover:bg-brand-accent text-white items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-sm"></i>
                </button>
                <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo" class="hidden md:flex absolute right-4 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/30 hover:bg-brand-accent text-white items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-sm"></i>
                </button>

                <!-- Dấu chấm chỉ thị slide -->
                <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" class="slider-dot w-5 h-1.5 md:w-7 md:h-2 rounded-full bg-brand-accent transition-all" data-index="0" aria-label="Slide 1"></button>
                    <button type="button" class="slider-dot w-2 h-1.5 md:w-2.5 md:h-2 rounded-full bg-white/50 transition-all" data-index="1" aria-label="Slide 2"></button>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 2: GIỚI THIỆU NGẮN GỌN CHUẨN UXBUILDER FLATSOME
         ========================================================= -->
    <section id="gioi-thieu" class="py-5 md:py-7 bg-slate-50 border-y border-slate-100">
        <div class="ux-container">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 md:gap-4">
                <div class="bg-white p-3 md:p-4 rounded-lg border border-slate-200/80 flex items-start gap-2.5">
                    <div class="w-9 h-9 rounded-lg bg-brand-light text-brand-primary flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-car-side text-base"></i>
                    </div>
                    <div>
                        <h3 class="text-xs md:text-sm font-bold text-slate-800">Xe đời mới 100%</h3>
                        <p class="text-[11px] md:text-xs text-slate-500 mt-0.5 leading-snug">Vệ sinh sạch sẽ, kiểm tra an toàn trước mỗi chuyến.</p>
                    </div>
                </div>
                <div class="bg-white p-3 md:p-4 rounded-lg border border-slate-200/80 flex items-start gap-2.5">
                    <div class="w-9 h-9 rounded-lg bg-brand-light text-brand-primary flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-plane-arrival text-base"></i>
                    </div>
                    <div>
                        <h3 class="text-xs md:text-sm font-bold text-slate-800">Giao xe tận nơi</h3>
                        <p class="text-[11px] md:text-xs text-slate-500 mt-0.5 leading-snug">Giao nhận tận nơi sân bay Đà Nẵng, khách sạn, nội thành.</p>
                    </div>
                </div>
                <div class="bg-white p-3 md:p-4 rounded-lg border border-slate-200/80 flex items-start gap-2.5">
                    <div class="w-9 h-9 rounded-lg bg-brand-light text-brand-primary flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-tags text-base"></i>
                    </div>
                    <div>
                        <h3 class="text-xs md:text-sm font-bold text-slate-800">Giá minh bạch</h3>
                        <p class="text-[11px] md:text-xs text-slate-500 mt-0.5 leading-snug">Báo giá rõ ràng trọn gói, ưu đãi cho khách thuê nhiều ngày.</p>
                    </div>
                </div>
                <div class="bg-white p-3 md:p-4 rounded-lg border border-slate-200/80 flex items-start gap-2.5">
                    <div class="w-9 h-9 rounded-lg bg-brand-light text-brand-primary flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-headset text-base"></i>
                    </div>
                    <div>
                        <h3 class="text-xs md:text-sm font-bold text-slate-800">Hỗ trợ 24/7</h3>
                        <p class="text-[11px] md:text-xs text-slate-500 mt-0.5 leading-snug">Đồng hành tư vấn lịch trình và hỗ trợ kỹ thuật mọi lúc.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 3: DANH MỤC SẢN PHẨM CHUẨN FLATSOME
         - Mobile: chia đều 2 cột (grid-cols-2), chữ nhỏ gọn không tràn/thiếu chữ
         - Desktop: 4 cột (lg:grid-cols-4), chiều ngang 98%
         ========================================================= -->
    <main id="thue-xe-tu-lai" class="py-6 md:py-9 space-y-9 md:space-y-12">

        <!-- Bộ lọc nhanh Số tự động / Số sàn / Xe điện (Danh mục: Thuê xe số sàn / Số tự động) -->
        <section id="cat-so-san-tu-dong" class="ux-container">
            <div class="bg-brand-light/70 border border-brand-primary/15 rounded-xl p-3 md:p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
                <div class="flex items-center gap-2">
                    <i class="fa-solid fa-sliders text-brand-primary text-sm"></i>
                    <span class="text-xs md:text-sm font-bold text-brand-primary">Lọc nhanh dòng xe tự lái:</span>
                </div>
                <div class="flex flex-wrap items-center gap-1.5 md:gap-2">
                    <button type="button" onclick="filterTransmission('all')" data-filter="all" class="trans-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-brand-primary text-white transition">Tất cả</button>
                    <button type="button" onclick="filterTransmission('AT')" data-filter="AT" class="trans-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Số tự động (AT)</button>
                    <button type="button" onclick="filterTransmission('MT')" data-filter="MT" class="trans-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Số sàn (MT)</button>
                    <button type="button" onclick="filterTransmission('EV')" data-filter="EV" class="trans-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Xe điện VinFast</button>
                </div>
            </div>
            <!-- Khu vực hiển thị kết quả lọc khi người dùng chọn Số sàn / Số tự động -->
            <div id="transmissionFilterResult" class="hidden mt-4">
                <div class="flatsome-section-title">
                    <h2 id="transmissionFilterHeading">Kết quả lọc xe tự lái</h2>
                    <button type="button" onclick="filterTransmission('all')" class="text-xs font-semibold text-brand-accent hover:underline pb-2">Xem tất cả danh mục</button>
                </div>
                <div id="grid-filtered" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- DANH MỤC 1: THUÊ XE 4 CHỖ TỰ LÁI -->
        <section id="cat-4-cho" class="ux-container scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Thuê xe 4 chỗ tự lái</h2>
                <a href="#form-bao-gia" class="text-[11px] md:text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap pb-2">Đặt xe ngay <i class="fa-solid fa-angle-right ml-0.5"></i></a>
            </div>
            <div id="grid-4-cho" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- DANH MỤC 2: THUÊ XE 5 CHỖ TỰ LÁI -->
        <section id="cat-5-cho" class="ux-container scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Thuê xe 5 chỗ tự lái</h2>
                <a href="#form-bao-gia" class="text-[11px] md:text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap pb-2">Đặt xe ngay <i class="fa-solid fa-angle-right ml-0.5"></i></a>
            </div>
            <div id="grid-5-cho" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- DANH MỤC 3: THUÊ XE 7 CHỖ TỰ LÁI -->
        <section id="cat-7-cho" class="ux-container scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Thuê xe 7 chỗ tự lái</h2>
                <a href="#form-bao-gia" class="text-[11px] md:text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap pb-2">Đặt xe ngay <i class="fa-solid fa-angle-right ml-0.5"></i></a>
            </div>
            <div id="grid-7-cho" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- DANH MỤC 4: THUÊ XE ĐIỆN (VINFAST VF5, VF6, VF7, VF8...) -->
        <section id="cat-xe-dien" class="ux-container scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
                <a href="#form-bao-gia" class="text-[11px] md:text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap pb-2">Đặt xe ngay <i class="fa-solid fa-angle-right ml-0.5"></i></a>
            </div>
            <div id="grid-xe-dien" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- DANH MỤC 5: THUÊ XE CÓ TÀI XẾ -->
        <section id="cat-co-tai" class="ux-container scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Thuê xe có tài xế</h2>
                <a href="#form-bao-gia" class="text-[11px] md:text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap pb-2">Báo giá nhanh <i class="fa-solid fa-angle-right ml-0.5"></i></a>
            </div>
            <div id="grid-co-tai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- DANH MỤC 6: DỊCH VỤ & TUYẾN ĐIỂM -->
        <section id="cat-dich-vu" class="ux-container scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Dịch vụ &amp; Tuyến điểm</h2>
                <a href="#form-bao-gia" class="text-[11px] md:text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap pb-2">Tư vấn lịch trình <i class="fa-solid fa-angle-right ml-0.5"></i></a>
            </div>
            <div id="grid-dich-vu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

    </main>

    <!-- =========================================================
         PHẦN 4: BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME TABS
         ========================================================= -->
    <section id="bang-gia" class="py-8 md:py-10 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="ux-container">
            <div class="flatsome-section-title">
                <h2>Bảng giá thuê xe Đà Nẵng mới nhất</h2>
                <span class="text-[11px] md:text-xs text-slate-500 pb-2">Cập nhật tại trungtravel.com</span>
            </div>

            <!-- Tabs chuyển bảng giá -->
            <div class="flex flex-wrap gap-2 mb-4">
                <button type="button" onclick="switchPriceTab('tu-lai')" id="tab-tu-lai" class="price-tab-btn px-3.5 py-2 rounded-lg text-xs md:text-sm font-semibold bg-brand-primary text-white transition">Bảng giá xe tự lái</button>
                <button type="button" onclick="switchPriceTab('co-tai')" id="tab-co-tai" class="price-tab-btn px-3.5 py-2 rounded-lg text-xs md:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Bảng giá xe có tài xế</button>
                <button type="button" onclick="switchPriceTab('tuyen-diem')" id="tab-tuyen-diem" class="price-tab-btn px-3.5 py-2 rounded-lg text-xs md:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition">Giá tuyến du lịch &amp; Sân bay</button>
            </div>

            <!-- Nội dung bảng giá -->
            <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse text-xs md:text-sm">
                        <thead class="bg-brand-primary text-white">
                            <tr>
                                <th class="py-3 px-3 md:px-4 font-semibold">Dòng xe / Dịch vụ</th>
                                <th class="py-3 px-3 md:px-4 font-semibold">Phân loại</th>
                                <th class="py-3 px-3 md:px-4 font-semibold text-right">Giá niêm yết</th>
                                <th class="py-3 px-3 md:px-4 font-semibold text-right">Giá ưu đãi</th>
                            </tr>
                        </thead>
                        <tbody id="priceTableBody" class="divide-y divide-slate-100"></tbody>
                    </table>
                </div>
            </div>
            <p class="text-[11px] md:text-xs text-slate-500 mt-2.5">
                * Lưu ý: Giá trên áp dụng cho ngày thường. Quý khách thuê nhiều ngày, thuê theo tháng hoặc đặt sớm vui lòng gửi yêu cầu bên dưới hoặc gọi <a href="tel:0905810167" class="font-bold text-brand-primary">0905.810.167</a> để nhận mức giá tốt nhất.
            </p>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 5: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
         ========================================================= -->
    <section id="form-bao-gia" class="py-8 md:py-11 bg-white scroll-mt-24">
        <div class="ux-container">
            <div class="bg-gradient-to-br from-[#073763] to-[#0B4F8A] rounded-2xl p-5 md:p-8 lg:p-10 text-white shadow-lg">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                    <!-- Thông tin cam kết -->
                    <div class="lg:col-span-5 space-y-4">
                        <p class="text-xs font-bold uppercase tracking-widest text-[#FFD166] m-0">ĐẶT XE NHANH – GIỮ XE SỚM</p>
                        <h2 class="text-xl md:text-2xl lg:text-3xl font-extrabold leading-tight m-0">
                            Gửi Yêu Cầu &amp; Nhận Báo Giá Trọn Gói Trong 5 Phút
                        </h2>
                        <p class="text-xs md:text-sm text-slate-200 leading-relaxed m-0">
                            Điền nhanh thông tin dòng xe bạn cần thuê tại Đà Nẵng. Đội ngũ điều hành <strong>Trung Travel</strong> sẽ liên hệ xác nhận tình trạng xe và gửi ảnh xe thực tế qua Zalo ngay lập tức.
                        </p>
                        <div class="space-y-2.5 pt-1 text-xs md:text-sm">
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-white/15 flex items-center justify-center shrink-0"><i class="fa-solid fa-phone text-[#FFD166] text-xs"></i></span>
                                <span>Hotline / Zalo: <a href="tel:0905810167" class="font-bold text-[#FFD166] hover:underline">0905.810.167</a></span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-white/15 flex items-center justify-center shrink-0"><i class="fa-solid fa-location-dot text-[#FFD166] text-xs"></i></span>
                                <span>Khu vực phục vụ: TP. Đà Nẵng – Hội An – Huế</span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-white/15 flex items-center justify-center shrink-0"><i class="fa-solid fa-globe text-[#FFD166] text-xs"></i></span>
                                <span>Website: <strong>trungtravel.com</strong></span>
                            </div>
                        </div>
                    </div>

                    <!-- Form điền thông tin -->
                    <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-4 md:p-6 shadow-md">
                        <form id="quoteForm" class="space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên <span class="text-red-500">*</span></label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo <span class="text-red-500">*</span></label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0905 xxx xxx" class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Dòng xe / Dịch vụ quan tâm</label>
                                    <select id="qService" class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</option>
                                        <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái (Peugeot 3008, CX5, CX-3, Sonet)</option>
                                        <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái (Sedona, Xpander, Carnival, Sorento)</option>
                                        <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7, VF8...)</option>
                                        <option value="Thuê xe có tài xế">Thuê xe có tài xế (4 - 7 - 16 - 29 chỗ / Limousine)</option>
                                        <option value="Đưa đón sân bay / Tuyến du lịch">Đưa đón sân bay / Tuyến Hội An - Bà Nà - Huế</option>
                                        <option value="Thuê xe cưới hỏi / Theo tháng">Thuê xe cưới hỏi / Thuê xe theo tháng</option>
                                    </select>
                                </div>
                                <div class="grid grid-cols-2 gap-2">
                                    <div>
                                        <label for="qStartDate" class="block text-xs font-semibold text-slate-700 mb-1">Ngày nhận xe</label>
                                        <input id="qStartDate" type="date" class="w-full h-10 px-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                    </div>
                                    <div>
                                        <label for="qEndDate" class="block text-xs font-semibold text-slate-700 mb-1">Ngày trả xe</label>
                                        <input id="qEndDate" type="date" class="w-full h-10 px-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                    </div>
                                </div>
                            </div>

                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú lịch trình / Điểm giao nhận xe</label>
                                <textarea id="qNote" rows="2" placeholder="VD: Giao xe tại sân bay Đà Nẵng lúc 9h sáng, cần xe số tự động..." class="w-full p-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                            </div>

                            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5 pt-1">
                                <button type="submit" class="flex-1 h-11 bg-brand-accent hover:bg-brand-accentHover text-white text-sm font-bold rounded-lg shadow transition flex items-center justify-center gap-2">
                                    <i class="fa-solid fa-paper-plane"></i>
                                    <span>Gửi yêu cầu báo giá ngay</span>
                                </button>
                                <a href="https://zalo.me/0905810167" target="_blank" rel="noopener noreferrer" class="h-11 px-5 bg-[#0068FF] hover:bg-[#0054D1] text-white text-sm font-semibold rounded-lg transition flex items-center justify-center gap-2">
                                    <span>Nhắn Zalo trực tiếp</span>
                                </a>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 6: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC)
         ========================================================= -->
    <section id="tin-tuc" class="py-8 md:py-10 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="ux-container">
            <div class="flatsome-section-title">
                <h2>Tin tức &amp; Kinh nghiệm thuê xe</h2>
                <span class="text-[11px] md:text-xs font-semibold text-slate-500 pb-2">Cẩm nang du lịch Đà Nẵng</span>
            </div>

            <div id="articlesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
        </div>
    </section>

    <!-- =========================================================
         PHẦN 7: FANPAGE FACEBOOK & GOOGLE MAP ĐÀ NẴNG TRÊN TRANG CHỦ
         ========================================================= -->
    <section id="lien-he" class="py-8 md:py-11 bg-white border-t border-slate-200/80 scroll-mt-24">
        <div class="ux-container">
            <div class="flatsome-section-title">
                <h2>Kết nối Fanpage &amp; Bản đồ Trung Travel Đà Nẵng</h2>
                <span class="text-[11px] md:text-xs font-semibold text-brand-primary pb-2">Hotline: 0905.810.167</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6 items-stretch">
                <!-- Cột 1: Fanpage Facebook chính thức -->
                <div class="lg:col-span-5 bg-slate-50 border border-slate-200 rounded-xl p-4 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <div class="flex items-center gap-2.5">
                                <img src="https://drive.google.com/thumbnail?id=1YDQGcYfsiqzHQt5rsL71Xf9M2Bo7m2CZ&sz=w200" alt="Trung Travel Fanpage" class="w-10 h-10 rounded-full object-contain bg-white border border-slate-200 p-0.5" onerror="handleDriveImgError(this, 'TT')">
                                <div>
                                    <h3 class="text-sm font-bold text-slate-800 leading-tight">Trung Travel - Đà Nẵng</h3>
                                    <p class="text-[11px] text-slate-500">Fanpage chính thức cập nhật xe mới mỗi ngày</p>
                                </div>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=100067154372203" target="_blank" rel="noopener noreferrer" class="shrink-0 inline-flex items-center gap-1.5 bg-[#1877F2] hover:bg-[#0C5DC7] text-white text-xs font-semibold px-3 py-1.5 rounded-lg transition">
                                <i class="fa-brands fa-facebook-f"></i>
                                <span>Theo dõi</span>
                            </a>
                        </div>

                        <!-- Facebook Page Plugin Iframe -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-white">
                            <iframe
                                title="Fanpage Facebook Trung Travel"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100067154372203&tabs=timeline&width=500&height=310&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                width="100%"
                                height="310"
                                style="border:none;overflow:hidden;width:100%;"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                            ></iframe>
                        </div>
                    </div>

                    <div class="mt-3 pt-3 border-t border-slate-200 flex items-center justify-between text-xs">
                        <span class="text-slate-600"><i class="fa-brands fa-facebook text-[#1877F2] mr-1"></i> Nhắn tin trực tiếp qua Fanpage</span>
                        <a href="https://www.facebook.com/profile.php?id=100067154372203" target="_blank" rel="noopener noreferrer" class="font-bold text-brand-primary hover:underline">Mở Facebook &rarr;</a>
                    </div>
                </div>

                <!-- Cột 2: Bản đồ Google Map Đà Nẵng -->
                <div class="lg:col-span-7 bg-slate-50 border border-slate-200 rounded-xl p-4 flex flex-col justify-between">
                    <div>
                        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                            <div>
                                <h3 class="text-sm font-bold text-slate-800">Bản đồ chỉ đường – Trung Travel Đà Nẵng</h3>
                                <p class="text-[11px] text-slate-500">Địa chỉ: Thành phố Đà Nẵng • Giao nhận xe toàn khu vực &amp; Sân bay Đà Nẵng</p>
                            </div>
                            <a href="https://maps.google.com/?q=Da+Nang,+Vietnam" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 bg-brand-primary hover:bg-brand-dark text-white text-xs font-semibold px-3 py-1.5 rounded-lg transition">
                                <i class="fa-solid fa-diamond-turn-right"></i>
                                <span>Xem bản đồ lớn</span>
                            </a>
                        </div>

                        <div class="w-full h-[310px] rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
                            <iframe
                                title="Bản đồ Google Map Trung Travel Đà Nẵng"
                                src="https://maps.google.com/maps?q=Da%20Nang%2C%20Vietnam&t=&z=13&ie=UTF8&iwloc=&output=embed"
                                width="100%"
                                height="100%"
                                style="border:0;"
                                allowfullscreen=""
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                    </div>

                    <div class="mt-3 pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
                        <span><i class="fa-solid fa-clock text-brand-accent mr-1"></i> Phục vụ: 24/7 kể cả Chủ Nhật &amp; Lễ Tết</span>
                        <span><i class="fa-solid fa-phone-volume text-brand-primary mr-1"></i> Hotline: <strong class="text-slate-800">0905.810.167</strong></span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME (4 CỘT ĐƠN GIẢN, DỄ CHỈNH TRÊN UXBUILDER)
         ========================================================= -->
    <footer class="bg-[#073763] text-slate-200 pt-10 pb-6">
        <div class="ux-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/15">
                <!-- Cột 1: Thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://drive.google.com/thumbnail?id=1YDQGcYfsiqzHQt5rsL71Xf9M2Bo7m2CZ&sz=w300" alt="Logo Trung Travel" class="h-10 w-auto bg-white rounded px-1.5 py-0.5 object-contain" onerror="handleDriveImgError(this, 'TRUNG TRAVEL')">
                        <div>
                            <div class="text-sm font-extrabold text-white uppercase">TRUNG TRAVEL</div>
                            <div class="text-[11px] text-[#FFD166]">trungtravel.com</div>
                        </div>
                    </div>
                    <p class="text-xs leading-relaxed text-slate-300">
                        Đơn vị chuyên cho thuê xe ô tô tự lái 4 - 5 - 7 chỗ, xe điện VinFast, thuê xe có tài xế 4 - 29 chỗ, Limousine và đưa đón sân bay uy tín tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Thuê xe tự lái -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-1.5 border-b border-brand-accent/70 inline-block">Thuê xe tự lái</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#cat-4-cho" class="hover:text-[#FFD166] transition">Thuê xe 4 chỗ tự lái</a></li>
                        <li><a href="#cat-5-cho" class="hover:text-[#FFD166] transition">Thuê xe 5 chỗ tự lái</a></li>
                        <li><a href="#cat-7-cho" class="hover:text-[#FFD166] transition">Thuê xe 7 chỗ tự lái</a></li>
                        <li><a href="#cat-xe-dien" class="hover:text-[#FFD166] transition">Thuê xe điện VinFast VF5, VF6, VF7</a></li>
                        <li><a href="#cat-so-san-tu-dong" class="hover:text-[#FFD166] transition">Thuê xe số sàn / Số tự động</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Dịch vụ & Tuyến điểm -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-1.5 border-b border-brand-accent/70 inline-block">Dịch vụ &amp; Tuyến điểm</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#cat-co-tai" class="hover:text-[#FFD166] transition">Thuê xe 4 - 7 - 16 - 29 chỗ có tài</a></li>
                        <li><a href="#cat-co-tai" class="hover:text-[#FFD166] transition">Thuê xe Limousine cao cấp</a></li>
                        <li><a href="#cat-dich-vu" class="hover:text-[#FFD166] transition">Đưa đón sân bay Đà Nẵng</a></li>
                        <li><a href="#cat-dich-vu" class="hover:text-[#FFD166] transition">Tuyến Hội An – Bà Nà – Huế</a></li>
                        <li><a href="#cat-dich-vu" class="hover:text-[#FFD166] transition">Xe cưới hỏi / Thuê xe theo tháng</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-1.5 border-b border-brand-accent/70 inline-block">Thông tin liên hệ</h4>
                    <ul class="space-y-2.5 text-xs text-slate-300">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-[#FFD166] mt-0.5"></i>
                            <span>Địa chỉ: TP. Đà Nẵng, Việt Nam</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-[#FFD166]"></i>
                            <span>Hotline: <a href="tel:0905810167" class="font-bold text-white hover:text-[#FFD166]">0905.810.167</a></span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-[#FFD166]"></i>
                            <span>Website: <a href="https://trungtravel.com" class="hover:text-[#FFD166]">trungtravel.com</a></span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-[#FFD166]"></i>
                            <a href="https://www.facebook.com/profile.php?id=100067154372203" target="_blank" rel="noopener noreferrer" class="hover:text-[#FFD166]">Fanpage Trung Travel Đà Nẵng</a>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-slate-400">
                <p class="m-0">&copy; 2026 Trung Travel (trungtravel.com). All rights reserved.</p>
                <p class="m-0">Dịch vụ Thuê Xe Tự Lái &amp; Du Lịch Chuyên Nghiệp Tại Đà Nẵng</p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         (Tương thích mượt mà trên cả máy tính và điện thoại)
         ========================================================= -->
    <div class="floating-contact-wrap" aria-label="Liên hệ nhanh">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905810167" target="_blank" rel="noopener noreferrer" class="float-btn float-btn-zalo" title="Chat Zalo Trung Travel">
            <span class="w-7 h-7 rounded-full bg-white text-[#0068FF] text-[10px] font-extrabold flex items-center justify-center">Zalo</span>
            <span class="hidden md:inline text-xs font-bold">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=100067154372203" target="_blank" rel="noopener noreferrer" class="float-btn float-btn-fb" title="Fanpage Facebook Trung Travel">
            <i class="fa-brands fa-facebook-f text-base w-7 text-center"></i>
            <span class="hidden md:inline text-xs font-bold">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0905810167" class="float-btn float-btn-hotline" title="Gọi Hotline 0905.810.167">
            <i class="fa-solid fa-phone-volume text-base w-7 text-center"></i>
            <span class="hidden md:inline text-xs font-bold">0905.810.167</span>
        </a>
    </div>

    <!-- =========================================================
         DRAWER GIỎ ĐẶT XE (CART DRAWER CHUẨN FLATSOME)
         ========================================================= -->
    <div id="cartBackdrop" class="hidden fixed inset-0 bg-black/50 z-[95]"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[92vw] bg-white z-[100] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
            <h3 class="text-sm font-bold uppercase tracking-wide flex items-center gap-2 m-0">
                <i class="fa-solid fa-cart-shopping"></i>
                <span>Giỏ đặt xe của bạn</span>
            </h3>
            <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-white">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- JS render -->
        </div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-medium text-slate-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-base font-extrabold text-brand-primary">0₫</span>
            </div>
            <button id="checkoutCartBtn" type="button" class="w-full h-10 bg-brand-accent hover:bg-brand-accentHover text-white text-sm font-bold rounded-lg transition">
                Gửi yêu cầu đặt các xe đã chọn
            </button>
        </div>
    </aside>

    <!-- =========================================================
         MODAL XEM NHANH CHI TIẾT XE (FLATSOME QUICK VIEW)
         ========================================================= -->
    <div id="productModal" class="hidden fixed inset-0 z-[110] bg-black/60 flex items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="closeProductModal" type="button" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="productModalContent" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- =========================================================
         MODAL ĐỌC BÀI VIẾT TIN TỨC
         ========================================================= -->
    <div id="articleModal" class="hidden fixed inset-0 z-[110] bg-black/60 flex items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl relative">
            <button id="closeArticleModal" type="button" aria-label="Đóng bài viết" class="sticky top-3 float-right mr-3 mt-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="articleModalContent" class="p-5 sm:p-7"></div>
        </div>
    </div>

    <!-- =========================================================
         THÔNG BÁO TOAST (THAY THẾ HOÀN TOÀN ALERT)
         ========================================================= -->
    <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-[120] hidden max-w-[92vw] sm:max-w-md bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-xl shadow-xl flex items-center gap-2.5">
        <i class="fa-solid fa-circle-check text-[#FFD166] text-base shrink-0"></i>
        <span id="toastMessage"></span>
    </div>

    <!-- =========================================================
         JAVASCRIPT: DỮ LIỆU SẢN PHẨM, SLIDER 3S, TÌM KIẾM, GIỎ HÀNG
         ========================================================= -->
    <script>
        /**
         * Hàm tạo URL ảnh từ Google Drive ID và xử lý fallback an toàn
         */
        function getDriveImg(id) {
            return `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
        }
        function getDriveFallback(id) {
            return `https://lh3.googleusercontent.com/d/${id}=w1000`;
        }
        function handleDriveImgError(imgEl, label) {
            const fallback = imgEl.getAttribute('data-fallback');
            if (fallback && imgEl.src !== fallback) {
                imgEl.removeAttribute('data-fallback');
                imgEl.src = fallback;
                return;
            }
            imgEl.onerror = null;
            const safeText = encodeURIComponent(label || 'Trung Travel');
            imgEl.src = `https://placehold.co/600x450/EBF4FC/0B4F8A?text=${safeText}`;
        }

        /**
         * Định dạng tiền tệ VNĐ chuẩn Flatsome
         */
        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        /**
         * DỮ LIỆU TOÀN BỘ XE & DỊCH VỤ TRUNG TRAVEL (ĐÚNG TÊN & LINK ẢNH THỰC TẾ)
         */
        const PRODUCTS = [
            // 1. Thuê xe 4 chỗ tự lái
            {
                id: 'vios-2021',
                category: '4-cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE VIOS 2021 AT',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                oldPrice: 800000,
                price: 680000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '4 - 5 chỗ',
                fuel: 'Xăng tiết kiệm',
                desc: 'Toyota Vios 2021 số tự động vận hành bền bỉ, cực kỳ tiết kiệm nhiên liệu, khoang hành lý rộng rãi, phù hợp đi công tác và du lịch gia đình nhỏ tại Đà Nẵng – Hội An.'
            },
            {
                id: 'cerato-2020',
                category: '4-cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE KIA CERATO 2020 AT',
                driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
                oldPrice: 900000,
                price: 750000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '4 - 5 chỗ',
                fuel: 'Xăng',
                desc: 'Kia Cerato 2020 AT dáng thể thao trẻ trung, nội thất da sang trọng, điều hòa 2 vùng mát sâu, màn hình giải trí và camera lùi sắc nét.'
            },
            {
                id: 'mazda3-2019',
                category: '4-cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE MAZDA 3 2019',
                driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
                oldPrice: 900000,
                price: 780000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '4 - 5 chỗ',
                fuel: 'Xăng SkyActiv',
                desc: 'Mazda 3 2019 thiết kế KODO thanh lịch, cảm giác lái đầm chắc, có sẵn phiên bản số tự động / hỗ trợ giao xe tận nơi sân bay Đà Nẵng.'
            },
            {
                id: 'elantra-2020',
                category: '4-cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE ELANTRA 2020 AT',
                driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
                oldPrice: 900000,
                price: 760000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '4 - 5 chỗ',
                fuel: 'Xăng',
                desc: 'Hyundai Elantra 2020 số tự động cách âm tốt, khoang ghế sau rộng thoáng, cốp sau lớn thích hợp cho hành trình Đà Nẵng – Lăng Cô – Huế.'
            },

            // 2. Thuê xe 5 chỗ tự lái
            {
                id: 'peugeot-3008-2020',
                category: '5-cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE PEUGEOT 3008 2020',
                driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
                oldPrice: 1300000,
                price: 1100000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ gầm cao',
                fuel: 'Xăng Turbo',
                desc: 'Peugeot 3008 2020 SUV châu Âu đẳng cấp, khoang lái i-Cockpit hiện đại, cửa sổ trời toàn cảnh, vận hành mạnh mẽ khi chinh phục đèo Hải Vân hay Sơn Trà.'
            },
            {
                id: 'cx5-2021',
                category: '5-cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE CX5 2021',
                driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
                oldPrice: 1250000,
                price: 1050000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ gầm cao',
                fuel: 'Xăng',
                desc: 'Mazda CX-5 2021 dòng SUV 5 chỗ được ưa chuộng nhất tại Đà Nẵng: gầm cao tầm nhìn thoáng, nội thất bọc da cao cấp, hệ thống âm thanh sống động.'
            },
            {
                id: 'cx3-2023',
                category: '5-cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE MAZDA CX-3 2023',
                driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
                oldPrice: 1050000,
                price: 890000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ CUV',
                fuel: 'Xăng',
                desc: 'Mazda CX-3 đời 2023 mới tinh, nhỏ gọn linh hoạt trong phố cổ Hội An và trung tâm Đà Nẵng, đầy đủ phanh tay điện tử và cảnh báo an toàn.'
            },
            {
                id: 'sonet-2023',
                category: '5-cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE KIA SONET 2023',
                driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
                oldPrice: 950000,
                price: 800000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ gầm cao',
                fuel: 'Xăng',
                desc: 'Kia Sonet 2023 gầm cao năng động, dễ lái, cực kỳ tiết kiệm xăng, màn hình giải trí hỗ trợ Apple CarPlay / Android Auto dẫn đường tiện lợi.'
            },

            // 3. Thuê xe 7 chỗ tự lái
            {
                id: 'sedona-2019',
                category: '7-cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE SEDONA 2019',
                driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
                oldPrice: 1500000,
                price: 1300000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '7 chỗ rộng lớn',
                fuel: 'Dầu / Xăng',
                desc: 'Kia Sedona 2019 MPV cỡ lớn với cửa lùa điện tiện nghi, 3 hàng ghế cực rộng cho gia đình đông người và nhiều vali du lịch.'
            },
            {
                id: 'xpander-2022',
                category: '7-cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE XPANDER 2022 AT',
                driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
                oldPrice: 1000000,
                price: 850000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '7 chỗ (Có bản MT/AT)',
                fuel: 'Xăng tiết kiệm',
                desc: 'Mitsubishi Xpander 2022 AT mẫu xe 7 chỗ quốc dân êm ái, gầm cao, tiết kiệm nhiên liệu. Trung Travel có sẵn cả bản số tự động (AT) và số sàn (MT).'
            },
            {
                id: 'carnival-2022',
                category: '7-cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE CARNIVAL 2022',
                driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
                oldPrice: 2100000,
                price: 1800000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '7 chỗ VIP',
                fuel: 'Dầu Diesel',
                desc: 'Kia Carnival 2022 hạng thương gia, ghế giữa độc lập êm ái như khoang máy bay, cốp siêu rộng, lựa chọn hàng đầu đón khách VIP và du lịch gia đình cao cấp.'
            },
            {
                id: 'sorento-2021',
                category: '7-cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE KIA SORENTO 2021',
                driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
                oldPrice: 1400000,
                price: 1200000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '7 chỗ SUV',
                fuel: 'Dầu / Xăng',
                desc: 'Kia Sorento 2021 form mới sang trọng, camera 360 độ, dẫn động mạnh mẽ và êm ái trên mọi cung đường miền Trung.'
            },

            // 4. Thuê xe điện VinFast
            {
                id: 'vinfast-vf5',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'Vinfast VF5',
                driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
                oldPrice: 800000,
                price: 650000,
                unit: '/ngày',
                transmission: 'EV',
                seats: '5 chỗ điện',
                fuel: 'Xe điện 100%',
                desc: 'VinFast VF5 xe điện thông minh chạy siêu êm, không mùi xăng, tiết kiệm tối đa chi phí di chuyển trong thành phố Đà Nẵng và Hội An.'
            },
            {
                id: 'vinfast-vf6',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'Vinfast VF6',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                oldPrice: 1050000,
                price: 880000,
                unit: '/ngày',
                transmission: 'EV',
                seats: '5 chỗ SUV điện',
                fuel: 'Xe điện 100%',
                desc: 'VinFast VF6 thiết kế hiện đại, tăng tốc mượt mà, trang bị màn hình lớn trung tâm và trợ lý ảo tiếng Việt cực kỳ thân thiện.'
            },
            {
                id: 'vinfast-vf7',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'Vinfast VF7',
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                oldPrice: 1350000,
                price: 1150000,
                unit: '/ngày',
                transmission: 'EV',
                seats: '5 chỗ C-SUV điện',
                fuel: 'Xe điện 100%',
                desc: 'VinFast VF7 ngoại thất thể thao cá tính, khoang nội thất công nghệ cao, công suất mạnh mẽ và quãng đường di chuyển dài cho mọi chuyến đi.'
            },

            // 5. Thuê xe có tài xế
            {
                id: 'co-tai-4-cho',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 4 chỗ có tài',
                driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
                oldPrice: 900000,
                price: 750000,
                unit: '/chuyến',
                transmission: 'DRIVER',
                seats: '4 chỗ kèm tài xế',
                fuel: 'Trọn gói xăng xe',
                desc: 'Dịch vụ thuê xe 4 chỗ có tài xế lịch sự, thông thạo tuyến điểm Đà Nẵng – Hội An – Bà Nà – Huế. Đón trả tận nơi đúng giờ.'
            },
            {
                id: 'co-tai-7-cho',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 7 chỗ có tài',
                driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
                oldPrice: 1100000,
                price: 950000,
                unit: '/chuyến',
                transmission: 'DRIVER',
                seats: '7 chỗ kèm tài xế',
                fuel: 'Trọn gói xăng xe',
                desc: 'Xe 7 chỗ đời mới (Xpander, Innova, Fortuner, Carnival) kèm tài xế kinh nghiệm, rộng rãi thoải mái cho gia đình và nhóm bạn 5–6 người.'
            },
            {
                id: 'co-tai-16-cho',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 16 chỗ',
                driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
                oldPrice: 1500000,
                price: 1250000,
                unit: '/chuyến',
                transmission: 'DRIVER',
                seats: '16 chỗ (Solati / Transit)',
                fuel: 'Trọn gói xăng xe',
                desc: 'Cho thuê xe 16 chỗ Hyundai Solati & Ford Transit đời mới trần cao thoáng mát, điều hòa cực lạnh, chuyên phục vụ đoàn du lịch và công ty.'
            },
            {
                id: 'co-tai-29-cho',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 29 chỗ',
                driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
                oldPrice: 2600000,
                price: 2200000,
                unit: '/chuyến',
                transmission: 'DRIVER',
                seats: '29 chỗ (Thaco / Universe)',
                fuel: 'Trọn gói xăng xe',
                desc: 'Xe du lịch 29 chỗ bầu hơi êm ái, hầm hành lý rộng lớn, có micro hướng dẫn viên, lý tưởng cho đoàn thể, team building và tham quan liên tỉnh.'
            },
            {
                id: 'co-tai-limousine',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe Limousine cao cấp',
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                oldPrice: 2800000,
                price: 2350000,
                unit: '/chuyến',
                transmission: 'DRIVER',
                seats: '9 - 12 chỗ VIP',
                fuel: 'Trọn gói + Nước suối, Wifi',
                desc: 'DCar Limousine hạng thương gia với ghế da massage chỉnh điện, wifi tốc độ cao, cổng sạc USB từng ghế – nâng tầm trải nghiệm đón khách VIP.'
            },

            // 6. Dịch vụ & Tuyến điểm
            {
                id: 'dv-san-bay',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Đưa đón sân bay Đà Nẵng',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                oldPrice: 250000,
                price: 180000,
                unit: '/lượt',
                transmission: 'SERVICE',
                seats: 'Xe 4 - 29 chỗ',
                fuel: 'Trọn gói phí sân bay',
                desc: 'Đưa đón sân bay Quốc tế Đà Nẵng về trung tâm thành phố, biển Mỹ Khê, Hội An, Bà Nà. Tài xế cầm bảng tên đón tận sảnh, không tính phí chờ trễ chuyến.'
            },
            {
                id: 'dv-hoi-an',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Hội An – Cù Lao Chàm',
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                oldPrice: 450000,
                price: 350000,
                unit: '/chiều',
                transmission: 'SERVICE',
                seats: 'Xe 4 - 29 chỗ',
                fuel: '1 chiều / Khứ hồi',
                desc: 'Xe riêng đưa đón tận khách sạn Đà Nẵng đi phố cổ Hội An, Rừng Dừa Bảy Mẫu, cảng Cửa Đại đi Cù Lao Chàm với giờ giấc linh hoạt.'
            },
            {
                id: 'dv-ba-na',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                oldPrice: 500000,
                price: 380000,
                unit: '/chiều',
                transmission: 'SERVICE',
                seats: 'Xe 4 - 29 chỗ',
                fuel: '1 chiều / 2 chiều trong ngày',
                desc: 'Chuyên tuyến xe riêng đi Sun World Bà Nà Hills và Công viên suối khoáng nóng Núi Thần Tài. Hỗ trợ đặt vé cáp treo nhanh không phải xếp hàng.'
            },
            {
                id: 'dv-hue-lang-co',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Huế – Lăng Cô',
                driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
                oldPrice: 1600000,
                price: 1350000,
                unit: '/chuyến',
                transmission: 'SERVICE',
                seats: 'Xe 4 - 29 chỗ',
                fuel: 'Trọn gói qua hầm / đèo Hải Vân',
                desc: 'Hành trình khám phá đèo Hải Vân, vịnh Lăng Cô, đầm Lập An và Cố đô Huế trong ngày với xe đời mới sạch đẹp và tài xế chu đáo.'
            },
            {
                id: 'dv-cuoi-hoi',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe cưới hỏi / Sự kiện',
                driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
                oldPrice: 1800000,
                price: 1500000,
                unit: '/gói',
                transmission: 'SERVICE',
                seats: 'Xe hoa + Xe rước dâu',
                fuel: 'Hỗ trợ trang trí hoa xe',
                desc: 'Cung cấp trọn gói xe hoa sang trọng và đoàn xe 7 – 16 – 29 chỗ đưa đón họ hàng cưới hỏi, hội nghị, sự kiện tại Đà Nẵng & Quảng Nam.'
            },
            {
                id: 'dv-theo-thang',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe theo tháng',
                driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
                oldPrice: 16000000,
                price: 13500000,
                unit: '/tháng',
                transmission: 'SERVICE',
                seats: 'Tự lái hoặc Có tài xế',
                fuel: 'Hợp đồng & Hóa đơn VAT',
                desc: 'Giải pháp thuê xe hợp đồng theo tháng linh hoạt cho doanh nghiệp, chuyên gia nước ngoài và cá nhân tại Đà Nẵng với chi phí tối ưu, xuất hóa đơn đầy đủ.'
            }
        ];

        /**
         * DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ
         */
        const ARTICLES = [
            {
                id: 'bai-1',
                title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng cho người đi lần đầu',
                date: '12/12/2026',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                excerpt: 'Tổng hợp thủ tục cần chuẩn bị, cách kiểm tra xe khi nhận và mẹo tiết kiệm chi phí khi thuê xe tự lái tại Đà Nẵng.',
                body: `
                    <p>Thuê xe tự lái tại Đà Nẵng giúp bạn và gia đình hoàn toàn chủ động thời gian khám phá biển Mỹ Khê, bán đảo Sơn Trà, phố cổ Hội An hay đèo Hải Vân.</p>
                    <h4 class="font-bold text-brand-primary mt-4 mb-1.5">1. Thủ tục thuê xe đơn giản tại Trung Travel</h4>
                    <p>Quý khách chỉ cần chuẩn bị CCCD gắn chip (hoặc Hộ chiếu) và Giấy phép lái xe hạng B1/B2 còn hiệu lực. Trung Travel hỗ trợ xác nhận hồ sơ online trước để bàn giao xe ngay tại sảnh sân bay trong 5 phút.</p>
                    <h4 class="font-bold text-brand-primary mt-4 mb-1.5">2. Mẹo chọn xe phù hợp hành trình</h4>
                    <p>Nếu đi cặp đôi hoặc gia đình 3–4 người, các dòng <strong>Vios 2021 AT, Kia Cerato, Mazda 3</strong> hoặc <strong>xe điện VinFast VF5</strong> cực kỳ tiết kiệm. Nếu đi nhóm 5–7 người hoặc nhiều hành lý, hãy chọn <strong>Xpander, Sedona hoặc Kia Carnival</strong> để thoải mái nhất.</p>
                `
            },
            {
                id: 'bai-2',
                title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 tại Đà Nẵng',
                date: '08/12/2026',
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                excerpt: 'Lý do xe điện VinFast ngày càng được du khách ưa chuộng: chạy êm ái, trạm sạc phủ khắp Đà Nẵng – Hội An và tiết kiệm chi phí.',
                body: `
                    <p>Năm 2026, xu hướng thuê xe điện VinFast (VF5, VF6, VF7) đang bùng nổ tại Đà Nẵng nhờ sự êm ái tuyệt đối, không mùi xăng xe và khả năng tiết kiệm đáng kể chi phí nhiên liệu.</p>
                    <h4 class="font-bold text-brand-primary mt-4 mb-1.5">Hệ thống trạm sạc thuận tiện</h4>
                    <p>Tại Đà Nẵng, Hội An và dọc tuyến đường biển Võ Nguyên Giáp có hàng chục trạm sạc nhanh VinFast đặt tại trung tâm thương mại, bãi đỗ xe và khách sạn. Trung Travel luôn bàn giao xe với mức pin đầy để bạn yên tâm xuất phát ngay.</p>
                `
            },
            {
                id: 'bai-3',
                title: 'Lịch trình du lịch Đà Nẵng – Hội An – Bà Nà – Huế 4 ngày 3 đêm',
                date: '03/12/2026',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                excerpt: 'Gợi ý cung đường đẹp nhất miền Trung kết hợp thuê xe có tài xế hoặc tự lái giúp chuyến đi trọn vẹn và tiết kiệm thời gian.',
                body: `
                    <p><strong>Ngày 1:</strong> Đón sân bay Đà Nẵng – Nhận phòng khách sạn – Tham quan Ngũ Hành Sơn và dạo phố cổ Hội An buổi tối.</p>
                    <p class="mt-2"><strong>Ngày 2:</strong> Khởi hành sớm đi Sun World Bà Nà Hills check-in Cầu Vàng, làng Pháp – Chiều tắm biển Mỹ Khê.</p>
                    <p class="mt-2"><strong>Ngày 3:</strong> Vượt đèo Hải Vân check-in vịnh Lăng Cô – Tham quan Đại Nội Huế, Chùa Thiên Mụ.</p>
                    <p class="mt-2"><strong>Ngày 4:</strong> Tham quan Chùa Linh Ứng bán đảo Sơn Trà – Mua đặc sản chợ Hàn – Ra sân bay Đà Nẵng.</p>
                `
            },
            {
                id: 'bai-4',
                title: 'Nên thuê xe tự lái hay thuê xe có tài xế khi đi du lịch gia đình?',
                date: '27/11/2026',
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                excerpt: 'So sánh chi tiết ưu điểm của từng hình thức để bạn chọn đúng dịch vụ phù hợp với số lượng thành viên và nhu cầu di chuyển.',
                body: `
                    <p><strong>Thuê xe tự lái</strong> mang lại sự riêng tư tuyệt đối, tự do dừng nghỉ check-in theo ý muốn và rất kinh tế khi gia đình có sẵn người lái vững tay.</p>
                    <p class="mt-2"><strong>Thuê xe có tài xế (4–29 chỗ &amp; Limousine)</strong> phù hợp với đoàn đông người, gia đình có người lớn tuổi/trẻ nhỏ hoặc khi đi cung đường đèo núi như Bà Nà, Đèo Hải Vân. Bạn chỉ cần thư giãn, tài xế Trung Travel sẽ lo toàn bộ lộ trình và chỗ đậu xe.</p>
                `
            }
        ];

        /**
         * RENDER CARD SẢN PHẨM CHUẨN FLATSOME
         */
        function createProductCardHTML(item) {
            const discountPercent = Math.round(((item.oldPrice - item.price) / item.oldPrice) * 100);
            return `
                <article class="flatsome-product-card">
                    <!-- Góc trái trên: % giảm giá chuẩn Flatsome -->
                    <div class="flatsome-sale-badge">-${discountPercent}%</div>

                    <!-- Ảnh sản phẩm -->
                    <div class="flatsome-thumb cursor-pointer" onclick="openProductModal('${item.id}')">
                        <img
                            src="${getDriveImg(item.driveId)}"
                            data-fallback="${getDriveFallback(item.driveId)}"
                            alt="${item.name}"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '${item.name}')"
                        >
                    </div>

                    <!-- Thông tin sản phẩm chữ nhỏ chuẩn Flatsome -->
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <div class="text-[10px] uppercase tracking-wide text-slate-400 font-medium mb-0.5">${item.categoryLabel}</div>
                            <h3 class="flatsome-product-title cursor-pointer hover:text-brand-primary transition" onclick="openProductModal('${item.id}')">
                                ${item.name}
                            </h3>
                        </div>

                        <div class="space-y-2 pt-1">
                            <!-- Giá gạch & Giá giảm chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 leading-tight">
                                <del class="text-[11px] text-slate-400 font-normal">${formatVND(item.oldPrice)}</del>
                                <ins class="text-xs sm:text-[13.5px] font-bold text-brand-primary no-underline">${formatVND(item.price)}<span class="text-[10px] font-medium text-slate-500">${item.unit}</span></ins>
                            </div>

                            <!-- Nút hành động gọn đẹp -->
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${item.id}')" class="flex-1 py-1.5 px-2 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold transition text-center">
                                    Đặt xe
                                </button>
                                <button type="button" onclick="openProductModal('${item.id}')" class="py-1.5 px-2.5 rounded border border-slate-200 hover:border-brand-primary text-slate-600 hover:text-brand-primary text-[11px] font-semibold transition" title="Xem chi tiết">
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderAllCategories() {
            const map = {
                '4-cho': document.getElementById('grid-4-cho'),
                '5-cho': document.getElementById('grid-5-cho'),
                '7-cho': document.getElementById('grid-7-cho'),
                'xe-dien': document.getElementById('grid-xe-dien'),
                'co-tai': document.getElementById('grid-co-tai'),
                'dich-vu': document.getElementById('grid-dich-vu')
            };
            Object.keys(map).forEach(cat => {
                const container = map[cat];
                if (!container) return;
                const items = PRODUCTS.filter(p => p.category === cat);
                container.innerHTML = items.map(createProductCardHTML).join('');
            });
        }

        /**
         * BỘ LỌC SỐ SÀN / SỐ TỰ ĐỘNG / XE ĐIỆN
         */
        function filterTransmission(type) {
            document.querySelectorAll('.trans-filter-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-filter') === type;
                btn.className = isActive
                    ? 'trans-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-brand-primary text-white transition'
                    : 'trans-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition';
            });

            const resultWrap = document.getElementById('transmissionFilterResult');
            const grid = document.getElementById('grid-filtered');
            const heading = document.getElementById('transmissionFilterHeading');

            if (type === 'all') {
                resultWrap.classList.add('hidden');
                return;
            }

            let filtered = [];
            if (type === 'AT') {
                heading.textContent = 'Xe tự lái Số tự động (AT)';
                filtered = PRODUCTS.filter(p => p.transmission === 'AT');
            } else if (type === 'MT') {
                heading.textContent = 'Xe tự lái Số sàn (MT) & Dòng xe phổ thông hỗ trợ số sàn';
                // Hiển thị các dòng có hỗ trợ số sàn (Vios, Xpander, Mazda 3)
                filtered = PRODUCTS.filter(p => ['vios-2021', 'xpander-2022', 'mazda3-2019', 'elantra-2020'].includes(p.id));
            } else if (type === 'EV') {
                heading.textContent = 'Xe điện tự lái VinFast';
                filtered = PRODUCTS.filter(p => p.transmission === 'EV');
            }

            grid.innerHTML = filtered.map(createProductCardHTML).join('');
            resultWrap.classList.remove('hidden');
        }

        /**
         * RENDER BẢNG GIÁ THEO TAB
         */
        function switchPriceTab(tab) {
            document.querySelectorAll('.price-tab-btn').forEach(btn => {
                btn.className = 'price-tab-btn px-3.5 py-2 rounded-lg text-xs md:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition';
            });
            const activeBtn = document.getElementById('tab-' + tab);
            if (activeBtn) {
                activeBtn.className = 'price-tab-btn px-3.5 py-2 rounded-lg text-xs md:text-sm font-semibold bg-brand-primary text-white transition';
            }

            let list = [];
            if (tab === 'tu-lai') {
                list = PRODUCTS.filter(p => ['4-cho', '5-cho', '7-cho', 'xe-dien'].includes(p.category));
            } else if (tab === 'co-tai') {
                list = PRODUCTS.filter(p => p.category === 'co-tai');
            } else {
                list = PRODUCTS.filter(p => p.category === 'dich-vu');
            }

            const tbody = document.getElementById('priceTableBody');
            tbody.innerHTML = list.map(item => `
                <tr class="hover:bg-brand-light/40 transition">
                    <td class="py-2.5 px-3 md:px-4 font-semibold text-slate-800">${item.name}</td>
                    <td class="py-2.5 px-3 md:px-4 text-slate-500">${item.categoryLabel}</td>
                    <td class="py-2.5 px-3 md:px-4 text-right text-slate-400 line-through">${formatVND(item.oldPrice)}</td>
                    <td class="py-2.5 px-3 md:px-4 text-right font-bold text-brand-primary">${formatVND(item.price)}<span class="text-[11px] font-normal text-slate-500">${item.unit}</span></td>
                </tr>
            `).join('');
        }

        /**
         * RENDER DANH MỤC BÀI VIẾT TRANG CHỦ
         */
        function renderArticles() {
            const container = document.getElementById('articlesGrid');
            container.innerHTML = ARTICLES.map(art => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer" onclick="openArticleModal('${art.id}')">
                    <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="${getDriveImg(art.driveId)}"
                            data-fallback="${getDriveFallback(art.driveId)}"
                            alt="${art.title}"
                            loading="lazy"
                            class="w-full h-full object-cover hover:scale-105 transition duration-500"
                            onerror="handleDriveImgError(this, 'Tin tức Trung Travel')"
                        >
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="text-[11px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${art.date}</div>
                            <h3 class="text-xs sm:text-sm font-bold text-slate-800 hover:text-brand-primary leading-snug mb-1.5">${art.title}</h3>
                            <p class="text-xs text-slate-500 leading-relaxed">${art.excerpt}</p>
                        </div>
                        <div class="mt-3 pt-2 border-t border-slate-100 text-xs font-semibold text-brand-primary flex items-center justify-between">
                            <span>Xem chi tiết</span>
                            <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function openArticleModal(id) {
            const art = ARTICLES.find(a => a.id === id);
            if (!art) return;
            document.getElementById('articleModalContent').innerHTML = `
                <div class="text-xs text-slate-400 mb-1.5"><i class="fa-regular fa-calendar mr-1"></i>${art.date} • Trung Travel Đà Nẵng</div>
                <h2 class="text-lg sm:text-xl font-extrabold text-brand-primary leading-snug mb-4">${art.title}</h2>
                <img src="${getDriveImg(art.driveId)}" data-fallback="${getDriveFallback(art.driveId)}" alt="${art.title}" class="w-full aspect-[16/9] object-cover rounded-xl mb-4" onerror="handleDriveImgError(this, 'Trung Travel')">
                <div class="text-sm text-slate-700 leading-relaxed space-y-2">${art.body}</div>
                <div class="mt-6 pt-4 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2">
                    <span class="text-xs text-slate-500">Cần tư vấn đặt xe nhanh? Gọi ngay <strong>0905.810.167</strong></span>
                    <a href="#form-bao-gia" onclick="closeModals()" class="px-4 py-2 bg-brand-accent text-white text-xs font-bold rounded-lg">Nhận báo giá ngay</a>
                </div>
            `;
            document.getElementById('articleModal').classList.remove('hidden');
        }

        /**
         * MODAL XEM NHANH SẢN PHẨM
         */
        function openProductModal(id) {
            const item = PRODUCTS.find(p => p.id === id);
            if (!item) return;
            const discountPercent = Math.round(((item.oldPrice - item.price) / item.oldPrice) * 100);
            document.getElementById('productModalContent').innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-xl overflow-hidden bg-slate-100 aspect-[4/3]">
                        <div class="flatsome-sale-badge">-${discountPercent}%</div>
                        <img src="${getDriveImg(item.driveId)}" data-fallback="${getDriveFallback(item.driveId)}" alt="${item.name}" class="w-full h-full object-cover" onerror="handleDriveImgError(this, '${item.name}')">
                    </div>
                    <div class="space-y-3">
                        <div class="text-[11px] uppercase tracking-wider font-semibold text-brand-accent">${item.categoryLabel}</div>
                        <h3 class="text-lg font-extrabold text-slate-900 leading-snug m-0">${item.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <del class="text-sm text-slate-400">${formatVND(item.oldPrice)}</del>
                            <span class="text-xl font-extrabold text-brand-primary">${formatVND(item.price)}<span class="text-xs font-medium text-slate-500">${item.unit}</span></span>
                        </div>
                        <div class="grid grid-cols-2 gap-2 text-xs bg-slate-50 p-2.5 rounded-lg border border-slate-200/70">
                            <div><span class="text-slate-400 block">Loại xe:</span><strong class="text-slate-700">${item.seats}</strong></div>
                            <div><span class="text-slate-400 block">Vận hành:</span><strong class="text-slate-700">${item.fuel}</strong></div>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed m-0">${item.desc}</p>
                        <div class="flex flex-col gap-2 pt-2">
                            <button type="button" onclick="addToCart('${item.id}'); closeModals(); openCartDrawer();" class="w-full py-2.5 bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold rounded-lg transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ đặt xe
                            </button>
                            <a href="https://zalo.me/0905810167" target="_blank" rel="noopener noreferrer" class="w-full py-2.5 bg-[#0068FF] hover:bg-[#0054D1] text-white text-xs sm:text-sm font-bold rounded-lg text-center transition">
                                Đặt nhanh qua Zalo: 0905.810.167
                            </a>
                        </div>
                    </div>
                </div>
            `;
            document.getElementById('productModal').classList.remove('hidden');
        }

        function closeModals() {
            document.getElementById('productModal').classList.add('hidden');
            document.getElementById('articleModal').classList.add('hidden');
        }

        /**
         * QUẢN LÝ GIỎ ĐẶT XE (CART)
         */
        let cart = [];

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ đặt xe!`);
        }

        function updateCartQty(productId, delta) {
            const idx = cart.findIndex(c => c.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const count = cart.reduce((sum, item) => sum + item.qty, 0);
            const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
            document.getElementById('cartCountBadge').textContent = count;
            document.getElementById('cartTotalPrice').textContent = formatVND(total);

            const container = document.getElementById('cartItemsContainer');
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-slate-400">
                        <i class="fa-solid fa-car-rear text-3xl mb-2 opacity-50"></i>
                        <p class="text-xs">Chưa có xe nào trong giỏ đặt xe.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex items-center gap-3 p-2.5 bg-slate-50 rounded-lg border border-slate-200">
                    <img src="${getDriveImg(item.driveId)}" alt="${item.name}" class="w-16 h-12 object-cover rounded shrink-0" onerror="handleDriveImgError(this, 'Xe')">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-bold text-slate-800 leading-snug">${item.name}</div>
                        <div class="text-xs font-semibold text-brand-primary mt-0.5">${formatVND(item.price)}${item.unit}</div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-white border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-white border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            document.getElementById('cartBackdrop').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }
        function closeCartDrawer() {
            document.getElementById('cartBackdrop').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        /**
         * TÌM KIẾM TỨC THÌ (DESKTOP & MOBILE)
         */
        function setupSearch(inputId, resultsId, formId) {
            const input = document.getElementById(inputId);
            const results = document.getElementById(resultsId);
            const form = document.getElementById(formId);
            if (!input || !results || !form) return;

            function runSearch(query) {
                const q = query.trim().toLowerCase();
                if (!q) {
                    results.classList.add('hidden');
                    return;
                }
                const matches = PRODUCTS.filter(p =>
                    p.name.toLowerCase().includes(q) ||
                    p.categoryLabel.toLowerCase().includes(q) ||
                    p.desc.toLowerCase().includes(q)
                );

                if (matches.length === 0) {
                    results.innerHTML = `<div class="p-3 text-xs text-slate-500 text-center">Không tìm thấy dòng xe phù hợp. Gọi <strong>0905.810.167</strong> để kiểm tra xe ngay.</div>`;
                } else {
                    results.innerHTML = matches.slice(0, 6).map(item => `
                        <div class="flex items-center gap-2.5 p-2.5 hover:bg-brand-light cursor-pointer border-b border-slate-100 last:border-0" onclick="openProductModal('${item.id}'); document.getElementById('${resultsId}').classList.add('hidden');">
                            <img src="${getDriveImg(item.driveId)}" alt="${item.name}" class="w-12 h-9 object-cover rounded shrink-0" onerror="handleDriveImgError(this, 'Xe')">
                            <div class="min-w-0 flex-1">
                                <div class="text-xs font-semibold text-slate-800">${item.name}</div>
                                <div class="text-[11px] font-bold text-brand-primary">${formatVND(item.price)}${item.unit}</div>
                            </div>
                        </div>
                    `).join('');
                }
                results.classList.remove('hidden');
            }

            input.addEventListener('input', (e) => runSearch(e.target.value));
            form.addEventListener('submit', (e) => {
                e.preventDefault();
                runSearch(input.value);
            });
            document.addEventListener('click', (e) => {
                if (!form.contains(e.target) && !results.contains(e.target)) {
                    results.classList.add('hidden');
                }
            });
        }

        /**
         * BANNER SLIDER TỰ TRƯỢT 3 GIÂY (HỖ TRỢ VUỐT TRÊN ĐIỆN THOẠI)
         */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function goToSlide(idx) {
            currentSlide = (idx + totalSlides) % totalSlides;
            const track = document.getElementById('heroSlidesTrack');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            document.querySelectorAll('.slider-dot').forEach((dot, i) => {
                if (i === currentSlide) {
                    dot.classList.remove('bg-white/50', 'w-2', 'md:w-2.5');
                    dot.classList.add('bg-brand-accent', 'w-5', 'md:w-7');
                } else {
                    dot.classList.remove('bg-brand-accent', 'w-5', 'md:w-7');
                    dot.classList.add('bg-white/50', 'w-2', 'md:w-2.5');
                }
            });
        }

        function startAutoSlide() {
            stopAutoSlide();
            sliderTimer = setInterval(() => {
                goToSlide(currentSlide + 1);
            }, 3000); // Tự trượt chuẩn 3 giây
        }

        function stopAutoSlide() {
            if (sliderTimer) clearInterval(sliderTimer);
        }

        /**
         * HIỂN THỊ THÔNG BÁO TOAST
         */
        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            document.getElementById('toastMessage').textContent = msg;
            box.classList.remove('hidden');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('hidden');
            }, 3500);
        }

        /**
         * KHỞI TẠO KHI TRANG TẢI XONG
         */
        window.addEventListener('DOMContentLoaded', () => {
            try {
                // Render sản phẩm, bảng giá, bài viết
                renderAllCategories();
                switchPriceTab('tu-lai');
                renderArticles();
                updateCartUI();

                // Khởi tạo tìm kiếm
                setupSearch('desktopSearchInput', 'desktopSearchResults', 'desktopSearchForm');
                setupSearch('mobileSearchInput', 'mobileSearchResults', 'mobileSearchForm');

                // Khởi tạo banner tự trượt 3 giây
                startAutoSlide();

                const prevBtn = document.getElementById('prevSlideBtn');
                const nextBtn = document.getElementById('nextSlideBtn');
                if (prevBtn) prevBtn.addEventListener('click', () => { goToSlide(currentSlide - 1); startAutoSlide(); });
                if (nextBtn) nextBtn.addEventListener('click', () => { goToSlide(currentSlide + 1); startAutoSlide(); });

                document.querySelectorAll('.slider-dot').forEach(dot => {
                    dot.addEventListener('click', () => {
                        goToSlide(parseInt(dot.getAttribute('data-index'), 10));
                        startAutoSlide();
                    });
                });

                // Vuốt cảm ứng cho banner trên mobile
                const sliderEl = document.getElementById('heroSlider');
                let touchStartX = 0;
                if (sliderEl) {
                    sliderEl.addEventListener('touchstart', (e) => {
                        touchStartX = e.changedTouches[0].screenX;
                        stopAutoSlide();
                    }, { passive: true });
                    sliderEl.addEventListener('touchend', (e) => {
                        const diff = touchStartX - e.changedTouches[0].screenX;
                        if (Math.abs(diff) > 35) {
                            goToSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
                        }
                        startAutoSlide();
                    }, { passive: true });
                }

                // Menu Mobile Drawer
                const mobileDrawer = document.getElementById('mobileDrawer');
                const mobileBackdrop = document.getElementById('mobileDrawerBackdrop');
                const openMobileDrawer = () => {
                    mobileBackdrop.classList.remove('hidden');
                    mobileDrawer.classList.remove('-translate-x-full');
                };
                const closeMobileDrawerFn = () => {
                    mobileBackdrop.classList.add('hidden');
                    mobileDrawer.classList.add('-translate-x-full');
                };
                document.getElementById('mobileMenuBtn').addEventListener('click', openMobileDrawer);
                document.getElementById('closeMobileDrawer').addEventListener('click', closeMobileDrawerFn);
                mobileBackdrop.addEventListener('click', closeMobileDrawerFn);
                document.querySelectorAll('.mobile-nav-link').forEach(link => {
                    link.addEventListener('click', closeMobileDrawerFn);
                });

                // Accordion danh mục con trên Mobile
                document.querySelectorAll('.accordion-toggle').forEach(btn => {
                    btn.addEventListener('click', () => {
                        const content = btn.nextElementSibling;
                        const icon = btn.querySelector('i');
                        content.classList.toggle('hidden');
                        icon.classList.toggle('rotate-180');
                    });
                });

                // Bật/tắt thanh tìm kiếm mobile
                document.getElementById('mobileSearchToggle').addEventListener('click', () => {
                    const box = document.getElementById('mobileSearchBox');
                    box.classList.toggle('hidden');
                    if (!box.classList.contains('hidden')) {
                        document.getElementById('mobileSearchInput').focus();
                    }
                });

                // Giỏ đặt xe
                document.getElementById('openCartBtn').addEventListener('click', openCartDrawer);
                document.getElementById('closeCartBtn').addEventListener('click', closeCartDrawer);
                document.getElementById('cartBackdrop').addEventListener('click', closeCartDrawer);

                document.getElementById('checkoutCartBtn').addEventListener('click', () => {
                    if (cart.length === 0) {
                        showToast('Vui lòng chọn ít nhất 1 dòng xe trước khi gửi yêu cầu.');
                        return;
                    }
                    const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
                    document.getElementById('qNote').value = `Yêu cầu đặt xe từ giỏ hàng: ${summary}`;
                    closeCartDrawer();
                    document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
                    showToast('Đã điền danh sách xe vào form báo giá. Vui lòng nhập SĐT để hoàn tất!');
                });

                // Đóng Modal
                document.getElementById('closeProductModal').addEventListener('click', closeModals);
                document.getElementById('closeArticleModal').addEventListener('click', closeModals);
                document.getElementById('productModal').addEventListener('click', (e) => {
                    if (e.target.id === 'productModal') closeModals();
                });
                document.getElementById('articleModal').addEventListener('click', (e) => {
                    if (e.target.id === 'articleModal') closeModals();
                });

                // Xử lý gửi Form Yêu cầu & Báo giá
                document.getElementById('quoteForm').addEventListener('submit', (e) => {
                    e.preventDefault();
                    const name = document.getElementById('qName').value.trim();
                    const phone = document.getElementById('qPhone').value.trim();
                    if (!name || !phone) {
                        showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại!');
                        return;
                    }
                    showToast(`Cảm ơn ${name}! Trung Travel đã nhận yêu cầu và sẽ gọi lại số ${phone} ngay.`);
                    e.target.reset();
                });
            } catch (err) {
                console.error('Lỗi khởi tạo giao diện:', err);
            }
        });
    </script>
</body>
</html>
