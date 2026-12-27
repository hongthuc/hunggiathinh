<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CÔNG TY TNHH MTV QUẢNG CÁO HƯNG GIA THỊNH | hunggiathinh.com</title>
    <meta name="description" content="Công ty TNHH MTV Quảng Cáo Hưng Gia Thịnh - Chuyên thiết kế, thi công bảng hiệu quảng cáo, chữ nổi Mica, Inox, mặt dựng Alu, hộp đèn LED, Neon Sign chuyên nghiệp tại Đà Nẵng. Hotline: 0905.588.890.">

    <!-- Meta Open Graph & Thumbnail khi chia sẻ link trang web (lấy ảnh logo trang web) -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="hunggiathinh.com">
    <meta property="og:title" content="CÔNG TY TNHH MTV QUẢNG CÁO HƯNG GIA THỊNH - Bảng Hiệu Quảng Cáo Đà Nẵng">
    <meta property="og:description" content="Thiết kế & thi công bảng hiệu chữ nổi, hộp đèn, mặt dựng Alu, đèn LED quảng cáo trọn gói tại 305 Bùi Tấn Diên, An Khê, Đà Nẵng. Hotline: 0905.588.890.">
    <meta property="og:url" content="https://hunggiathinh.com">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/12knrQZLdSpKmdt23JsN9xvFnTuf87vyd=w1000">
    <meta property="og:image:alt" content="Logo Công Ty TNHH MTV Quảng Cáo Hưng Gia Thịnh">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/12knrQZLdSpKmdt23JsN9xvFnTuf87vyd=w1000">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/12knrQZLdSpKmdt23JsN9xvFnTuf87vyd=w256">

    <!-- Font Inter chuẩn hiện đại, sắc nét cho tiếng Việt -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình màu chủ đạo chuẩn nhận diện logo & cấu trúc dễ dựng lại trên Flatsome UX Builder -->
    <style>
        :root {
            /* Màu chủ đạo đồng bộ theo sắc thái thương hiệu Quảng cáo Hưng Gia Thịnh */
            --hgt-primary: #C8102E;       /* Đỏ thương hiệu nổi bật */
            --hgt-primary-dark: #9E0B23;  /* Đỏ đậm khi hover */
            --hgt-secondary: #13294B;     /* Xanh Navy vững chắc */
            --hgt-accent: #F59E0B;        /* Vàng kim ánh sáng */
            --hgt-bg-light: #F7F8FA;      /* Nền xám nhạt chuẩn Flatsome */
            --hgt-border: #E5E7EB;        /* Viền mảnh tinh gọn */
            --hgt-text: #1F2937;          /* Chữ chính dễ đọc */
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: var(--hgt-text);
            background-color: #FFFFFF;
            scroll-behavior: smooth;
        }

        /* Khung chứa chiều ngang bằng 98% màn hình trên máy tính, tuyệt đối không tràn viền */
        .hgt-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }

        @media (min-width: 1024px) {
            .hgt-container {
                width: 98%;
                max-width: 98%;
                padding-left: 10px;
                padding-right: 10px;
            }
        }

        /* Chuẩn Banner tự trượt: 300x250 trên điện thoại, 1920x1000 trên máy tính */
        .hgt-hero-frame {
            position: relative;
            width: 100%;
            overflow: hidden;
            aspect-ratio: 300 / 250; /* Tỷ lệ chuẩn 300x250 px trên điện thoại */
            background-color: var(--hgt-secondary);
            border-radius: 10px;
        }

        @media (min-width: 768px) {
            .hgt-hero-frame {
                aspect-ratio: 1920 / 1000; /* Tỷ lệ chuẩn 1920x1000 px trên máy tính */
                border-radius: 12px;
            }
        }

        .hgt-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease, visibility 0.65s ease;
            z-index: 1;
        }

        .hgt-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Dropdown menu mượt mà chuẩn Flatsome trên máy tính */
        .nav-dropdown-parent {
            position: relative;
        }

        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: opacity 0.2s ease, transform 0.2s ease, visibility 0.2s ease;
            pointer-events: none;
        }

        .nav-dropdown-parent:hover > .nav-dropdown-menu,
        .nav-dropdown-parent:focus-within > .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Tiêu đề phân mục phong cách Flatsome Section Title */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E5E7EB;
            padding-bottom: 10px;
            margin-bottom: 18px;
            gap: 10px;
        }

        .flatsome-section-title h2 {
            position: relative;
            margin: 0;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--hgt-secondary);
            letter-spacing: 0.01em;
        }

        .flatsome-section-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -12px;
            width: 100%;
            min-width: 64px;
            height: 2px;
            background-color: var(--hgt-primary);
        }

        /* Thẻ sản phẩm chuẩn Flatsome */
        .flatsome-card {
            background: #FFFFFF;
            border: 1px solid #ECEEF2;
            border-radius: 10px;
            overflow: hidden;
            transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }

        .flatsome-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 22px rgba(19, 41, 75, 0.08);
            border-color: #D1D5DB;
        }

        /* Nhãn % giảm giá góc trái bên trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: var(--hgt-primary);
            color: #FFFFFF;
            font-weight: 700;
            font-size: 11px;
            line-height: 1;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 8px rgba(200, 16, 46, 0.35);
        }

        @media (min-width: 640px) {
            .flatsome-sale-badge {
                width: 42px;
                height: 42px;
                font-size: 12px;
            }
        }

        /* Nút liên hệ nổi bên phải gọn gàng, không làm lệch giao diện */
        @keyframes hgtPulse {
            0% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(200, 16, 46, 0); }
            100% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0); }
        }

        .hotline-pulse {
            animation: hgtPulse 2s infinite;
        }

        /* Đảm bảo ảnh luôn vừa khung */
        img {
            max-width: 100%;
            height: auto;
        }
    </style>
</head>
<body class="bg-white text-gray-800 antialiased">

    <!-- ======================== HEADER CHUẨN FLATSOME ======================== -->
    <!-- Hàng trên: Logo gọn nhỏ, Thanh tìm kiếm, Giỏ hàng (Không để nút gọi ngay tránh tràn viền) -->
    <!-- Hàng dưới: Danh mục chính 1 hàng gọn đẹp trên máy tính -->
    <header id="site-header" class="sticky top-0 z-40 bg-white border-b border-gray-200 shadow-sm w-full">

        <!-- HÀNG TRÊN HEADER -->
        <div class="hgt-container py-2.5 sm:py-3">
            <div class="flex items-center justify-between gap-2 sm:gap-4 w-full">

                <!-- Nút Menu Mobile + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 sm:gap-3 shrink-0">
                    <button id="mobile-menu-open" type="button" aria-label="Mở danh mục"
                        class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-[#13294B] hover:bg-gray-100 transition">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 group" title="Quảng Cáo Hưng Gia Thịnh - hunggiathinh.com">
                        <img
                            src="https://lh3.googleusercontent.com/d/12knrQZLdSpKmdt23JsN9xvFnTuf87vyd=w400"
                            data-gdrive-id="12knrQZLdSpKmdt23JsN9xvFnTuf87vyd"
                            alt="Logo Quảng Cáo Hưng Gia Thịnh"
                            class="h-8 sm:h-10 lg:h-11 w-auto object-contain rounded"
                            onerror="handleDriveImageError(this, 'HGT LOGO')"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-[13px] lg:text-[15px] font-extrabold tracking-tight text-[#13294B] group-hover:text-[#C8102E] transition">HƯNG GIA THỊNH</span>
                            <span class="text-[10px] lg:text-[11px] font-medium text-gray-500">hunggiathinh.com</span>
                        </div>
                    </a>
                </div>

                <!-- Ô tìm kiếm sản phẩm ở hàng trên (Desktop & Tablet) -->
                <form id="desktop-search-form" class="hidden md:flex flex-1 max-w-xl mx-2 lg:mx-6" onsubmit="handleSearchSubmit(event, 'desktop-search-input')">
                    <div class="relative flex w-full">
                        <input
                            id="desktop-search-input"
                            type="text"
                            placeholder="Tìm bảng hiệu, chữ nổi Mica, Inox, hộp đèn, mặt dựng Alu..."
                            class="w-full h-10 pl-4 pr-11 text-sm bg-gray-50 border border-gray-300 rounded-l-lg focus:outline-none focus:bg-white focus:border-[#C8102E] transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm"
                            class="h-10 px-4 bg-[#C8102E] hover:bg-[#9E0B23] text-white rounded-r-lg transition flex items-center justify-center shrink-0">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11A6 6 0 1 1 5 11a6 6 0 0 1 12 0z"/>
                            </svg>
                        </button>
                    </div>
                </form>

                <!-- Khu vực Tìm kiếm (Mobile) & Giỏ hàng (Mọi thiết bị) -->
                <div class="flex items-center gap-2 shrink-0">
                    <!-- Nút bật tìm kiếm nhanh trên điện thoại -->
                    <button id="mobile-search-toggle" type="button" aria-label="Tìm kiếm"
                        class="md:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-gray-700 hover:bg-gray-100 transition">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11A6 6 0 1 1 5 11a6 6 0 0 1 12 0z"/>
                        </svg>
                    </button>

                    <!-- Nút Giỏ hàng chuẩn Flatsome -->
                    <button id="cart-open-btn" type="button" onclick="openCartDrawer()"
                        class="inline-flex items-center gap-2 h-9 sm:h-10 px-3 sm:px-3.5 rounded-lg border border-gray-200 bg-gray-50 hover:border-[#C8102E] hover:bg-red-50/40 text-[#13294B] transition">
                        <div class="relative">
                            <svg class="w-5 h-5 text-[#C8102E]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                            </svg>
                            <span id="cart-count-badge"
                                class="absolute -top-2 -right-2 min-w-[18px] h-[18px] px-1 rounded-full bg-[#C8102E] text-white text-[10px] font-bold flex items-center justify-center">0</span>
                        </div>
                        <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
                    </button>
                </div>
            </div>

            <!-- Thanh tìm kiếm mở rộng trên điện thoại -->
            <form id="mobile-search-bar" class="hidden md:hidden mt-2.5" onsubmit="handleSearchSubmit(event, 'mobile-search-input')">
                <div class="flex w-full">
                    <input
                        id="mobile-search-input"
                        type="text"
                        placeholder="Tìm bảng hiệu, hộp đèn, chữ nổi..."
                        class="w-full h-9 pl-3 pr-2 text-xs bg-gray-50 border border-gray-300 rounded-l-lg focus:outline-none focus:border-[#C8102E]"
                    >
                    <button type="submit" class="h-9 px-3.5 bg-[#C8102E] text-white text-xs font-semibold rounded-r-lg shrink-0">
                        Tìm
                    </button>
                </div>
            </form>
        </div>

        <!-- HÀNG DƯỚI HEADER: THANH DANH MỤC CHÍNH (DESKTOP 1 HÀNG LIỀN KHÔNG XUỐNG DÒNG TÊN DANH MỤC) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-[#13294B] text-white border-t border-white/10">
            <div class="hgt-container">
                <ul class="flex flex-wrap items-center justify-between xl:justify-start xl:gap-1 py-0 m-0 list-none">
                    <li>
                        <a href="#trang-chu" class="block px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-[#C8102E] transition">
                            TRANG CHỦ
                        </a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="block px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-[#C8102E] transition">
                            GIỚI THIỆU
                        </a>
                    </li>

                    <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
                    <li class="nav-dropdown-parent">
                        <a href="#dich-vu-bang-hieu" class="flex items-center gap-1 px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-[#C8102E] transition">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <!-- Mega Dropdown gọn đẹp 5 nhóm dịch vụ -->
                        <div class="nav-dropdown-menu absolute left-0 top-full w-[860px] max-w-[92vw] bg-white text-gray-800 shadow-2xl border border-gray-200 rounded-b-xl p-5 z-50">
                            <div class="grid grid-cols-3 gap-5 text-[12.5px]">
                                <!-- Nhóm 1 -->
                                <div>
                                    <button type="button" onclick="selectCategoryAndScroll('chu-noi')" class="text-left font-bold text-[#C8102E] uppercase text-[12px] pb-1.5 mb-2 border-b border-gray-200 w-full hover:underline">
                                        Bảng hiệu chữ nổi
                                    </button>
                                    <ul class="space-y-1.5 list-none p-0 m-0">
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('chu-noi')" class="block hover:text-[#C8102E] transition">Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('chu-noi')" class="block hover:text-[#C8102E] transition">Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('chu-noi')" class="block hover:text-[#C8102E] transition">Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('chu-noi')" class="block hover:text-[#C8102E] transition">Chữ nổi Alu</a></li>
                                    </ul>
                                </div>
                                <!-- Nhóm 2 -->
                                <div>
                                    <button type="button" onclick="selectCategoryAndScroll('hop-den')" class="text-left font-bold text-[#C8102E] uppercase text-[12px] pb-1.5 mb-2 border-b border-gray-200 w-full hover:underline">
                                        Bảng hiệu hộp đèn
                                    </button>
                                    <ul class="space-y-1.5 list-none p-0 m-0">
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('hop-den')" class="block hover:text-[#C8102E] transition">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('hop-den')" class="block hover:text-[#C8102E] transition">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('hop-den')" class="block hover:text-[#C8102E] transition">Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('hop-den')" class="block hover:text-[#C8102E] transition">Hộp đèn LED vẫy</a></li>
                                    </ul>
                                </div>
                                <!-- Nhóm 3 -->
                                <div>
                                    <button type="button" onclick="selectCategoryAndScroll('den-led')" class="text-left font-bold text-[#C8102E] uppercase text-[12px] pb-1.5 mb-2 border-b border-gray-200 w-full hover:underline">
                                        Bảng hiệu đèn LED &amp; Điện tử
                                    </button>
                                    <ul class="space-y-1.5 list-none p-0 m-0">
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('den-led')" class="block hover:text-[#C8102E] transition">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('den-led')" class="block hover:text-[#C8102E] transition">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('den-led')" class="block hover:text-[#C8102E] transition">Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>
                                <!-- Nhóm 4 -->
                                <div>
                                    <button type="button" onclick="selectCategoryAndScroll('mat-dung')" class="text-left font-bold text-[#C8102E] uppercase text-[12px] pb-1.5 mb-2 border-b border-gray-200 w-full hover:underline">
                                        Mặt dựng &amp; Trang trí nội ngoại thất
                                    </button>
                                    <ul class="space-y-1.5 list-none p-0 m-0">
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('mat-dung')" class="block hover:text-[#C8102E] transition">Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('mat-dung')" class="block hover:text-[#C8102E] transition">Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('mat-dung')" class="block hover:text-[#C8102E] transition">Tranh dán tường, decal kính văn phòng</a></li>
                                    </ul>
                                </div>
                                <!-- Nhóm 5 -->
                                <div class="col-span-2">
                                    <button type="button" onclick="selectCategoryAndScroll('nganh-nghe')" class="text-left font-bold text-[#C8102E] uppercase text-[12px] pb-1.5 mb-2 border-b border-gray-200 w-full hover:underline">
                                        Dịch vụ theo ngành nghề
                                    </button>
                                    <ul class="grid grid-cols-2 gap-x-4 gap-y-1.5 list-none p-0 m-0">
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('nganh-nghe')" class="block hover:text-[#C8102E] transition">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('nganh-nghe')" class="block hover:text-[#C8102E] transition">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('nganh-nghe')" class="block hover:text-[#C8102E] transition">Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('nganh-nghe')" class="block hover:text-[#C8102E] transition">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
                    <li class="nav-dropdown-parent">
                        <a href="#du-an-da-lam" class="flex items-center gap-1 px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-[#C8102E] transition">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-gray-800 shadow-xl border border-gray-200 rounded-b-xl py-2 z-50 text-[13px]">
                            <a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-gray-50 hover:text-[#C8102E] transition">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                            <a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-gray-50 hover:text-[#C8102E] transition">Hộp đèn / LED vẫy</a>
                            <a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-gray-50 hover:text-[#C8102E] transition">Backdrop lễ tân / Văn phòng</a>
                            <a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-gray-50 hover:text-[#C8102E] transition">Chữ nổi nghệ thuật / Neon Sign</a>
                        </div>
                    </li>

                    <li>
                        <a href="#bang-gia" class="block px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-[#C8102E] transition">
                            BẢNG GIÁ
                        </a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="block px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-[#C8102E] transition">
                            TIN TỨC
                        </a>
                    </li>
                    <li>
                        <a href="#lien-he" class="block px-3 xl:px-4 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-[#C8102E] transition">
                            LIÊN HỆ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>
    </header>

    <!-- ======================== MENU TRƯỢT TRÊN ĐIỆN THOẠI (MOBILE DRAWER) ======================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200" onclick="closeMobileDrawer()"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[84%] max-w-[320px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 bg-[#13294B] text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh mục trang web</span>
            <button type="button" onclick="closeMobileDrawer()" aria-label="Đóng menu" class="w-8 h-8 rounded-lg hover:bg-white/10 flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-[13px]">
            <a href="#trang-chu" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-[#13294B] hover:bg-gray-50">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-[#13294B] hover:bg-gray-50">GIỚI THIỆU</a>

            <!-- Accordion Dịch vụ -->
            <div>
                <button type="button" onclick="toggleMobileSubmenu('mobile-sub-dichvu')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-[#13294B] hover:bg-gray-50">
                    <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                    <svg class="w-4 h-4 text-gray-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                    </svg>
                </button>
                <div id="mobile-sub-dichvu" class="hidden bg-gray-50 px-4 py-2 space-y-2 text-[12.5px]">
                    <a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('chu-noi'); closeMobileDrawer();" class="block py-1.5 text-gray-700 font-medium hover:text-[#C8102E]">• Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</a>
                    <a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('hop-den'); closeMobileDrawer();" class="block py-1.5 text-gray-700 font-medium hover:text-[#C8102E]">• Bảng hiệu hộp đèn (Hiflex, Hút nổi, LED vẫy)</a>
                    <a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('den-led'); closeMobileDrawer();" class="block py-1.5 text-gray-700 font-medium hover:text-[#C8102E]">• Bảng hiệu đèn LED &amp; Điện tử</a>
                    <a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('mat-dung'); closeMobileDrawer();" class="block py-1.5 text-gray-700 font-medium hover:text-[#C8102E]">• Mặt dựng Alu &amp; Trang trí nội ngoại thất</a>
                    <a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('nganh-nghe'); closeMobileDrawer();" class="block py-1.5 text-gray-700 font-medium hover:text-[#C8102E]">• Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <!-- Accordion Dự án -->
            <div>
                <button type="button" onclick="toggleMobileSubmenu('mobile-sub-duan')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-[#13294B] hover:bg-gray-50">
                    <span>DỰ ÁN ĐÃ LÀM</span>
                    <svg class="w-4 h-4 text-gray-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                    </svg>
                </button>
                <div id="mobile-sub-duan" class="hidden bg-gray-50 px-4 py-2 space-y-2 text-[12.5px]">
                    <a href="#du-an-da-lam" onclick="closeMobileDrawer()" class="block py-1.5 text-gray-700 hover:text-[#C8102E]">• Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                    <a href="#du-an-da-lam" onclick="closeMobileDrawer()" class="block py-1.5 text-gray-700 hover:text-[#C8102E]">• Hộp đèn / LED vẫy</a>
                    <a href="#du-an-da-lam" onclick="closeMobileDrawer()" class="block py-1.5 text-gray-700 hover:text-[#C8102E]">• Backdrop lễ tân / Văn phòng</a>
                    <a href="#du-an-da-lam" onclick="closeMobileDrawer()" class="block py-1.5 text-gray-700 hover:text-[#C8102E]">• Chữ nổi nghệ thuật / Neon Sign</a>
                </div>
            </div>

            <a href="#bang-gia" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-[#13294B] hover:bg-gray-50">BẢNG GIÁ</a>
            <a href="#tin-tuc" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-[#13294B] hover:bg-gray-50">TIN TỨC</a>
            <a href="#lien-he" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-[#13294B] hover:bg-gray-50">LIÊN HỆ</a>
        </div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-[#13294B]">QUẢNG CÁO HƯNG GIA THỊNH</p>
            <p>305 Bùi Tấn Diên, An Khê, Đà Nẵng</p>
            <p>Hotline: <a href="tel:0905588890" class="font-bold text-[#C8102E]">0905.588.890</a></p>
        </div>
    </aside>

    <!-- ======================== NỘI DUNG CHÍNH TRANG CHỦ ======================== -->
    <main id="trang-chu" class="w-full">

        <!-- 1. BANNER TỰ TRƯỢT 3 GIÂY (DESKTOP 1920x1000 px | MOBILE 300x250 px) -->
        <!-- Thiết kế hình ảnh & chữ nằm trọn bên trong banner, chữ nổi bật và cách xa viền an toàn -->
        <section class="pt-3 sm:pt-4 pb-4 sm:pb-6">
            <div class="hgt-container">
                <div id="hero-slider" class="hgt-hero-frame shadow-lg select-none">

                    <!-- SLIDE 1 -->
                    <div class="hgt-slide active">
                        <!-- Nền gradient cao cấp + ảnh công trình thực tế mờ hài hòa -->
                        <img
                            src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1400"
                            data-gdrive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                            alt="Thi công bảng hiệu chữ nổi Quảng Cáo Hưng Gia Thịnh"
                            class="absolute inset-0 w-full h-full object-cover object-center opacity-35"
                            onerror="handleDriveImageError(this, 'HƯNG GIA THỊNH')"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-[#0B1B34]/95 via-[#13294B]/88 to-[#9E0B23]/75"></div>

                        <!-- Vùng an toàn cách xa viền (padding lớn trên cả điện thoại và máy tính) -->
                        <div class="relative z-10 w-full h-full flex items-center px-8 py-5 sm:px-14 sm:py-8 md:px-20 md:py-12 lg:px-24">
                            <div class="grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center w-full">
                                <!-- Cột chữ nổi bật -->
                                <div class="md:col-span-7 text-white space-y-2 sm:space-y-3.5 md:space-y-5">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-[#FBBF24]">
                                        CÔNG TY TNHH MTV QUẢNG CÁO HƯNG GIA THỊNH
                                    </p>
                                    <h1 class="text-[17px] leading-[1.25] sm:text-3xl md:text-4xl lg:text-5xl font-extrabold tracking-tight drop-shadow">
                                        THI CÔNG BẢNG HIỆU<br>
                                        <span class="text-[#FDE047]">CHỮ NỔI • MẶT DỰNG ALU</span>
                                    </h1>
                                    <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-xl">
                                        Gia công trực tiếp tại xưởng Đà Nẵng — Chữ Mica, Inox 304, Alu, Hộp đèn. Khảo sát &amp; thiết kế 3D miễn phí.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#form-bao-gia" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-[#C8102E] hover:bg-[#a60d26] text-white text-[11px] sm:text-sm md:text-base font-bold shadow-md transition">
                                            Nhận Báo Giá Ngay
                                        </a>
                                        <a href="#dich-vu-bang-hieu" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold transition">
                                            Xem Sản Phẩm
                                        </a>
                                    </div>
                                </div>

                                <!-- Khung ảnh minh họa bên phải (chỉ hiện trên máy tính/tablet để trên điện thoại 300x250 chữ thoáng hoàn toàn) -->
                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-[420px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-[#13294B]">
                                        <img
                                            src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy=w900"
                                            data-gdrive-id="1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                                            alt="Chữ nổi inox vàng đồng 304"
                                            class="w-full h-full object-cover"
                                            onerror="handleDriveImageError(this, 'CHỮ NỔI INOX')"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- SLIDE 2 -->
                    <div class="hgt-slide">
                        <img
                            src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w1400"
                            data-gdrive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                            alt="Hộp đèn LED Neon Sign và màn hình LED Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover object-center opacity-35"
                            onerror="handleDriveImageError(this, 'ĐÈN LED QUẢNG CÁO')"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-[#7F091C]/95 via-[#13294B]/90 to-[#0B1B34]/85"></div>

                        <!-- Vùng an toàn cách xa viền -->
                        <div class="relative z-10 w-full h-full flex items-center px-8 py-5 sm:px-14 sm:py-8 md:px-20 md:py-12 lg:px-24">
                            <div class="grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center w-full">
                                <div class="md:col-span-7 text-white space-y-2 sm:space-y-3.5 md:space-y-5">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-[#FBBF24]">
                                        XƯỞNG SẢN XUẤT 305 BÙI TẤN DIÊN, AN KHÊ, ĐÀ NẴNG
                                    </p>
                                    <h2 class="text-[17px] leading-[1.25] sm:text-3xl md:text-4xl lg:text-5xl font-extrabold tracking-tight drop-shadow">
                                        HỘP ĐÈN LED • NEON SIGN<br>
                                        <span class="text-[#FDE047]">MÀN HÌNH LED QUẢNG CÁO</span>
                                    </h2>
                                    <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-xl">
                                        Nổi bật cả ngày lẫn đêm cho Spa, Quán Cafe, Shop thời trang &amp; Công ty. Thi công đúng hẹn — bảo hành tận nơi.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-[#F59E0B] hover:bg-[#d97706] text-[#13294B] text-[11px] sm:text-sm md:text-base font-extrabold shadow-md transition">
                                            Xem Bảng Giá
                                        </a>
                                        <a href="#du-an-da-lam" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-sm md:text-base font-semibold transition">
                                            Dự Án Đã Làm
                                        </a>
                                    </div>
                                </div>

                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-[420px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-[#13294B]">
                                        <img
                                            src="https://lh3.googleusercontent.com/d/1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk=w900"
                                            data-gdrive-id="1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk"
                                            alt="Hộp đèn hút nổi mica chữ nhật"
                                            class="w-full h-full object-cover"
                                            onerror="handleDriveImageError(this, 'HỘP ĐÈN LED')"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút điều hướng Trái / Phải sát mép an toàn -->
                    <button type="button" onclick="prevSlide()" aria-label="Banner trước"
                        class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                        </svg>
                    </button>
                    <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo"
                        class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                        </svg>
                    </button>

                    <!-- Chấm chỉ báo Slide -->
                    <div class="absolute bottom-2 sm:bottom-3.5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" aria-label="Slide 1" class="hero-dot w-6 h-1.5 rounded-full bg-white transition-all"></button>
                        <button type="button" onclick="goToSlide(1)" aria-label="Slide 2" class="hero-dot w-2.5 h-1.5 rounded-full bg-white/50 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- 2. GIỚI THIỆU NGẮN GỌN (CHUẨN ROW 2 CỘT FLATSOME) -->
        <section id="gioi-thieu" class="py-6 sm:py-10 bg-[#F7F8FA] border-y border-gray-200/80">
            <div class="hgt-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base lg:text-lg">Giới thiệu Quảng Cáo Hưng Gia Thịnh</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 lg:gap-8 items-center">
                    <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm text-gray-700 leading-relaxed">
                        <h3 class="text-base sm:text-xl font-bold text-[#13294B]">
                            CÔNG TY TNHH MTV QUẢNG CÁO HƯNG GIA THỊNH — ĐỒNG HÀNH NÂNG TẦM THƯƠNG HIỆU TẠI ĐÀ NẴNG
                        </h3>
                        <p>
                            Với xưởng sản xuất trực tiếp tại <strong>305 Bùi Tấn Diên, An Khê, Đà Nẵng</strong> cùng đội ngũ kỹ thuật viên lành nghề, <strong>Quảng Cáo Hưng Gia Thịnh</strong> chuyên tư vấn, thiết kế và thi công trọn gói các hạng mục bảng hiệu chữ nổi Mica, Inox 304, Tôn sơn tĩnh điện, hộp đèn hút nổi, bảng LED ma trận, Neon Sign và ốp mặt dựng Aluminium.
                        </p>
                        <p>
                            Chúng tôi cam kết sử dụng vật tư chính hãng, máy cắt CNC/Laser độ chính xác cao, tiến độ thi công nhanh gọn và chính sách bảo hành minh bạch cho mọi cửa hàng, spa, quán cafe, showroom và doanh nghiệp.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                            <div class="bg-white border border-gray-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-[#C8102E]">100%</div>
                                <div class="text-[11px] sm:text-xs text-gray-600 mt-0.5">Gia công tại xưởng</div>
                            </div>
                            <div class="bg-white border border-gray-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-[#C8102E]">Miễn phí</div>
                                <div class="text-[11px] sm:text-xs text-gray-600 mt-0.5">Khảo sát &amp; tư vấn</div>
                            </div>
                            <div class="bg-white border border-gray-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-[#C8102E]">Đúng hẹn</div>
                                <div class="text-[11px] sm:text-xs text-gray-600 mt-0.5">Thi công trọn gói</div>
                            </div>
                            <div class="bg-white border border-gray-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-[#C8102E]">12–24 Tháng</div>
                                <div class="text-[11px] sm:text-xs text-gray-600 mt-0.5">Bảo hành tận nơi</div>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden border border-gray-200 bg-white shadow-sm aspect-[16/10]">
                            <img
                                src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN=w900"
                                data-gdrive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                                alt="Thi công mặt dựng Alu Quảng Cáo Hưng Gia Thịnh"
                                class="w-full h-full object-cover"
                                onerror="handleDriveImageError(this, 'HƯNG GIA THỊNH')"
                            >
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. DỊCH VỤ / LOẠI BẢNG HIỆU (LƯỚI SẢN PHẨM CHUẨN FLATSOME) -->
        <section id="dich-vu-bang-hieu" class="py-7 sm:py-10">
            <div class="hgt-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base lg:text-lg">Dịch vụ / Loại bảng hiệu</h2>
                    <span id="search-status-text" class="hidden text-xs text-[#C8102E] font-medium"></span>
                </div>

                <!-- Thanh lọc danh mục trang chủ nhỏ gọn, viết liền không gãy dòng bên trong tên danh mục -->
                <div id="category-filter-bar" class="flex flex-wrap items-center gap-1.5 sm:gap-2 mb-5">
                    <button type="button" data-cat="all" onclick="filterProducts('all')"
                        class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap border transition bg-[#C8102E] text-white border-[#C8102E]">
                        Tất cả (18)
                    </button>
                    <button type="button" data-cat="chu-noi" onclick="filterProducts('chu-noi')"
                        class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-[#C8102E] hover:text-[#C8102E]">
                        Bảng hiệu chữ nổi
                    </button>
                    <button type="button" data-cat="hop-den" onclick="filterProducts('hop-den')"
                        class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-[#C8102E] hover:text-[#C8102E]">
                        Bảng hiệu hộp đèn
                    </button>
                    <button type="button" data-cat="den-led" onclick="filterProducts('den-led')"
                        class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-[#C8102E] hover:text-[#C8102E]">
                        Bảng hiệu đèn LED &amp; Điện tử
                    </button>
                    <button type="button" data-cat="mat-dung" onclick="filterProducts('mat-dung')"
                        class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-[#C8102E] hover:text-[#C8102E]">
                        Mặt dựng &amp; Trang trí
                    </button>
                    <button type="button" data-cat="nganh-nghe" onclick="filterProducts('nganh-nghe')"
                        class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-[#C8102E] hover:text-[#C8102E]">
                        Dịch vụ theo ngành nghề
                    </button>
                    <button id="clear-search-btn" type="button" onclick="resetSearchAndFilter()"
                        class="hidden px-3 py-1.5 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap border border-red-200 bg-red-50 text-[#C8102E] hover:bg-red-100 transition">
                        ✕ Xóa bộ lọc
                    </button>
                </div>

                <!-- Danh sách sản phẩm phân theo nhóm hoặc theo bộ lọc (Mobile 2 cột, Desktop 4 cột) -->
                <div id="products-container" class="space-y-8"></div>
            </div>
        </section>

        <!-- 4. DỰ ÁN ĐÃ LÀM -->
        <section id="du-an-da-lam" class="py-7 sm:py-10 bg-[#F7F8FA] border-y border-gray-200/80">
            <div class="hgt-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base lg:text-lg">Dự án đã làm</h2>
                    <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-[#C8102E] hover:underline whitespace-nowrap">
                        Đặt thi công →
                    </a>
                </div>

                <!-- 2 cột trên điện thoại, 4 cột trên máy tính -->
                <div id="projects-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
            </div>
        </section>

        <!-- 5. BẢNG GIÁ THAM KHẢO -->
        <section id="bang-gia" class="py-7 sm:py-10">
            <div class="hgt-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base lg:text-lg">Bảng giá thi công bảng hiệu tham khảo</h2>
                    <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-[#C8102E] hover:underline whitespace-nowrap">
                        Báo giá chi tiết →
                    </a>
                </div>

                <div class="bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse text-xs sm:text-sm">
                            <thead>
                                <tr class="bg-[#13294B] text-white">
                                    <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách vật tư tiêu chuẩn</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Đơn vị</th>
                                    <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Đơn giá tham khảo</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-200">
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-[#13294B]">Chữ nổi Mica (có đèn / không đèn)</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Mica Đài Loan dày 2–5mm, uốn nổi chân, tích hợp LED module siêu sáng</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-[#C8102E] whitespace-nowrap">950.000₫ – 1.500.000₫</td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-[#13294B]">Chữ nổi Inox 304 (vàng gương, trắng xước)</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Inox 304 chống gỉ, cắt laser chuẩn xác, có thể kết hợp hắt chân LED</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-[#C8102E] whitespace-nowrap">2.800.000₫ – 3.800.000₫</td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-[#13294B]">Chữ nổi Tôn sơn tĩnh điện / Alu</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Tôn kẽm dày 1mm sơn tĩnh điện bền màu hoặc Alu ngoài trời 3mm</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-[#C8102E] whitespace-nowrap">950.000₫ – 2.100.000₫</td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-[#13294B]">Ốp mặt dựng Alu (Aluminium)</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Khung sắt hộp mạ kẽm, tấm Alu Alcorest/Triều Chen ngoài trời</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-[#C8102E] whitespace-nowrap">520.000₫ – 680.000₫</td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-[#13294B]">Hộp đèn Hiflex / Hộp đèn Mica hút nổi</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Khung nhôm định hình, đèn LED chiếu sáng đều, in UV sắc nét</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">m² / Bộ</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-[#C8102E] whitespace-nowrap">520.000₫ – 1.250.000₫</td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-3 sm:px-4 font-semibold text-[#13294B]">Bảng LED ma trận / Neon Sign / Màn hình LED</td>
                                    <td class="py-3 px-3 sm:px-4 text-gray-600">Module LED P5/P10 ngoài trời chống nước, nguồn chuẩn công suất</td>
                                    <td class="py-3 px-3 sm:px-4 whitespace-nowrap">Bộ / m²</td>
                                    <td class="py-3 px-3 sm:px-4 font-bold text-[#C8102E] whitespace-nowrap">Từ 1.150.000₫</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    <div class="px-4 py-3 bg-gray-50 border-t border-gray-200 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 text-xs text-gray-600">
                        <span>* Đơn giá thực tế phụ thuộc vào kích thước, vị trí lắp đặt và bản vẽ thiết kế cụ thể.</span>
                        <a href="#form-bao-gia" class="inline-flex items-center justify-center px-4 py-2 rounded-lg bg-[#C8102E] hover:bg-[#9E0B23] text-white font-semibold transition whitespace-nowrap">
                            Yêu cầu khảo sát miễn phí
                        </a>
                    </div>
                </div>
            </div>
        </section>

        <!-- 6. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) -->
        <section id="tin-tuc" class="py-7 sm:py-10 bg-[#F7F8FA] border-y border-gray-200/80">
            <div class="hgt-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base lg:text-lg">Tin tức &amp; Kiến thức quảng cáo</h2>
                </div>

                <!-- 2 cột trên điện thoại, 4 cột trên máy tính -->
                <div id="news-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
            </div>
        </section>

        <!-- 7. FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
        <section id="form-bao-gia" class="py-7 sm:py-10">
            <div class="hgt-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base lg:text-lg">Gửi yêu cầu tư vấn &amp; báo giá nhanh</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 lg:gap-8">
                    <!-- Cột thông tin hỗ trợ -->
                    <div class="lg:col-span-5 bg-[#13294B] text-white rounded-xl p-5 sm:p-7 flex flex-col justify-between space-y-5">
                        <div class="space-y-3">
                            <h3 class="text-base sm:text-xl font-bold leading-snug">
                                Nhận báo giá gốc tận xưởng chỉ sau 15 phút
                            </h3>
                            <p class="text-xs sm:text-sm text-gray-200 leading-relaxed">
                                Để lại thông tin nhu cầu làm bảng hiệu, hộp đèn hoặc mặt dựng Alu. Kỹ thuật viên <strong>Quảng Cáo Hưng Gia Thịnh</strong> sẽ liên hệ tư vấn chất liệu tối ưu chi phí và hẹn lịch đo đạc tận nơi tại Đà Nẵng.
                            </p>
                        </div>

                        <div class="space-y-3 text-xs sm:text-sm border-t border-white/15 pt-4">
                            <div class="flex items-start gap-2.5">
                                <svg class="w-4 h-4 text-[#FBBF24] mt-0.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a2 2 0 01-2.828 0l-4.243-4.243a8 8 0 1111.314 0z"/>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                                </svg>
                                <span><strong>Địa chỉ:</strong> 305 Bùi Tấn Diên, An Khê, Đà Nẵng</span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <svg class="w-4 h-4 text-[#FBBF24] shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                                </svg>
                                <span><strong>Hotline / Zalo:</strong> <a href="tel:0905588890" class="text-[#FDE047] font-bold hover:underline">0905.588.890</a></span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <svg class="w-4 h-4 text-[#FBBF24] shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9"/>
                                </svg>
                                <span><strong>Website:</strong> hunggiathinh.com</span>
                            </div>
                        </div>
                    </div>

                    <!-- Cột Form nhập yêu cầu -->
                    <div class="lg:col-span-7 bg-white border border-gray-200 rounded-xl p-5 sm:p-7 shadow-sm">
                        <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1.5">Họ và tên *</label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full h-10 px-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C8102E]">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1.5">Số điện thoại / Zalo *</label>
                                    <input id="q-phone" type="tel" required placeholder="VD: 0905.xxx.xxx"
                                        class="w-full h-10 px-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C8102E]">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1.5">Loại bảng hiệu quan tâm</label>
                                    <select id="q-service" class="w-full h-10 px-3 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-[#C8102E]">
                                        <option value="Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)</option>
                                        <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                                        <option value="Bảng hiệu đèn LED & Điện tử (Ma trận / Neon Sign / Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử</option>
                                        <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                                        <option value="Bảng hiệu theo ngành nghề (Spa, Cafe, Shop, Công ty)">Bảng hiệu theo ngành nghề (Spa, Cafe, Shop, Công ty)</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-size" class="block text-xs font-semibold text-gray-700 mb-1.5">Kích thước dự kiến (nếu có)</label>
                                    <input id="q-size" type="text" placeholder="VD: Ngang 4m x Cao 1.2m"
                                        class="w-full h-10 px-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C8102E]">
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1.5">Nội dung yêu cầu chi tiết</label>
                                <textarea id="q-note" rows="3" placeholder="Mô tả vị trí lắp đặt, yêu cầu đèn chiếu sáng hoặc tiến độ cần hoàn thành..."
                                    class="w-full p-3.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C8102E]"></textarea>
                            </div>

                            <!-- Khung thông báo thành công nội trang -->
                            <div id="quote-feedback" class="hidden p-3.5 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs sm:text-sm font-medium"></div>

                            <button type="submit"
                                class="w-full sm:w-auto px-7 h-11 rounded-lg bg-[#C8102E] hover:bg-[#9E0B23] text-white text-sm font-bold shadow transition">
                                GỬI YÊU CẦU BÁO GIÁ
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- 8. BẢN ĐỒ GOOGLE MAPS & FANPAGE FACEBOOK NGAY TRÊN TRANG CHỦ -->
        <section id="lien-he" class="py-7 sm:py-10 bg-[#F7F8FA] border-t border-gray-200">
            <div class="hgt-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base lg:text-lg">Bản đồ chỉ đường &amp; Fanpage chính thức</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 lg:gap-6">
                    <!-- Cột Google Map -->
                    <div class="lg:col-span-7 bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between gap-2">
                            <span class="text-xs sm:text-sm font-bold text-[#13294B]">Bản đồ: 305 Bùi Tấn Diên, An Khê, Đà Nẵng</span>
                            <a href="https://maps.google.com/?q=305+B%C3%B9i+T%E1%BA%A5n+Di%C3%AAn,+An+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer"
                                class="text-[11px] sm:text-xs font-semibold text-[#C8102E] hover:underline whitespace-nowrap">
                                Mở Google Maps →
                            </a>
                        </div>
                        <div class="w-full h-[320px] sm:h-[380px] bg-gray-100">
                            <iframe
                                title="Bản đồ Công ty TNHH MTV Quảng Cáo Hưng Gia Thịnh"
                                src="https://maps.google.com/maps?q=305%20B%C3%B9i%20T%E1%BA%A5n%20Di%C3%AAn%2C%20An%20Kh%C3%AA%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen>
                            </iframe>
                        </div>
                    </div>

                    <!-- Cột Fanpage Facebook -->
                    <div class="lg:col-span-5 bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between gap-2">
                            <span class="text-xs sm:text-sm font-bold text-[#13294B]">Fanpage Facebook Quảng Cáo Hưng Gia Thịnh</span>
                            <a href="https://www.facebook.com/quangcaodana" target="_blank" rel="noopener noreferrer"
                                class="text-[11px] sm:text-xs font-semibold text-[#1877F2] hover:underline whitespace-nowrap">
                                Xem Fanpage →
                            </a>
                        </div>
                        <div class="p-3 sm:p-4 flex-1 flex flex-col items-center justify-between gap-3 bg-gray-50/50">
                            <!-- Khung nhúng Facebook Page Plugin chuẩn responsive -->
                            <div class="w-full overflow-hidden rounded-lg border border-gray-200 bg-white">
                                <iframe
                                    title="Fanpage Facebook Công ty Quảng Cáo Hưng Gia Thịnh"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fquangcaodana&tabs=timeline&width=500&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full h-[290px] sm:h-[300px] border-0"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                                </iframe>
                            </div>

                            <!-- Thẻ truy cập nhanh Fanpage luôn hiển thị rõ ràng -->
                            <a href="https://www.facebook.com/quangcaodana" target="_blank" rel="noopener noreferrer"
                                class="w-full flex items-center justify-between gap-3 px-4 py-2.5 rounded-lg bg-[#1877F2] hover:bg-[#1465ce] text-white transition">
                                <div class="flex items-center gap-2.5 min-w-0">
                                    <svg class="w-5 h-5 shrink-0" fill="currentColor" viewBox="0 0 24 24">
                                        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
                                    </svg>
                                    <span class="text-xs sm:text-sm font-semibold truncate">facebook.com/quangcaodana</span>
                                </div>
                                <span class="text-xs font-bold whitespace-nowrap bg-white/20 px-2.5 py-1 rounded">Theo dõi</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ======================== FOOTER CHUẨN FLATSOME ======================== -->
    <footer class="bg-[#13294B] text-gray-200 pt-10 pb-6 border-t-4 border-[#C8102E]">
        <div class="hgt-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 lg:gap-8 pb-8 border-b border-white/15">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/12knrQZLdSpKmdt23JsN9xvFnTuf87vyd=w300"
                            data-gdrive-id="12knrQZLdSpKmdt23JsN9xvFnTuf87vyd"
                            alt="Logo Hưng Gia Thịnh"
                            class="h-10 w-auto object-contain bg-white p-1 rounded"
                            onerror="handleDriveImageError(this, 'HGT')"
                        >
                        <div>
                            <div class="text-sm font-bold text-white leading-tight">HƯNG GIA THỊNH</div>
                            <div class="text-[11px] text-gray-300">hunggiathinh.com</div>
                        </div>
                    </div>
                    <p class="text-xs text-gray-300 leading-relaxed">
                        <strong>CÔNG TY TNHH MTV QUẢNG CÁO HƯNG GIA THỊNH</strong> — Chuyên thiết kế, gia công và thi công bảng hiệu quảng cáo, hộp đèn, chữ nổi, mặt dựng Alu chuyên nghiệp tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Liên hệ -->
                <div class="space-y-2.5 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide">Thông tin liên hệ</h4>
                    <p><strong>Địa chỉ:</strong> 305 Bùi Tấn Diên, An Khê, Đà Nẵng</p>
                    <p><strong>Hotline / Zalo:</strong> <a href="tel:0905588890" class="text-[#FDE047] font-bold hover:underline">0905.588.890</a></p>
                    <p><strong>Website:</strong> <a href="https://hunggiathinh.com" class="hover:underline">hunggiathinh.com</a></p>
                    <p><strong>Fanpage:</strong> <a href="https://www.facebook.com/quangcaodana" target="_blank" rel="noopener noreferrer" class="hover:underline">fb.com/quangcaodana</a></p>
                </div>

                <!-- Cột 3: Danh mục dịch vụ -->
                <div class="space-y-2 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide">Dịch vụ chính</h4>
                    <ul class="space-y-1.5 list-none p-0 m-0">
                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('chu-noi')" class="hover:text-[#FDE047] transition">Bảng hiệu chữ nổi Mica, Inox, Alu</a></li>
                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('hop-den')" class="hover:text-[#FDE047] transition">Hộp đèn Hiflex, Hút nổi, LED vẫy</a></li>
                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('den-led')" class="hover:text-[#FDE047] transition">LED ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('mat-dung')" class="hover:text-[#FDE047] transition">Ốp mặt dựng Alu, Vách ngăn CNC</a></li>
                        <li><a href="#dich-vu-bang-hieu" onclick="selectCategoryAndScroll('nganh-nghe')" class="hover:text-[#FDE047] transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Liên kết nhanh -->
                <div class="space-y-2 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide">Hỗ trợ khách hàng</h4>
                    <ul class="space-y-1.5 list-none p-0 m-0">
                        <li><a href="#gioi-thieu" class="hover:text-[#FDE047] transition">Giới thiệu công ty</a></li>
                        <li><a href="#du-an-da-lam" class="hover:text-[#FDE047] transition">Dự án đã thi công</a></li>
                        <li><a href="#bang-gia" class="hover:text-[#FDE047] transition">Bảng giá thi công tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-[#FDE047] transition">Tin tức &amp; kinh nghiệm làm bảng hiệu</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-[#FDE047] transition">Gửi yêu cầu khảo sát &amp; báo giá</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-gray-400 text-center sm:text-left">
                <p>© 2026 CÔNG TY TNHH MTV QUẢNG CÁO HƯNG GIA THỊNH (hunggiathinh.com). Bản quyền đã được bảo hộ.</p>
                <p>305 Bùi Tấn Diên, An Khê, Đà Nẵng • Hotline: 0905.588.890</p>
            </div>
        </div>
    </footer>

    <!-- ======================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ======================== -->
    <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905588890" target="_blank" rel="noopener noreferrer" aria-label="Nhắn Zalo 0905.588.890"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055d4] text-white rounded-full shadow-lg p-1.5 sm:pl-3.5 sm:pr-2 sm:py-1.5 transition">
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
            <span class="w-9 h-9 rounded-full bg-white text-[#0068FF] font-extrabold text-xs flex items-center justify-center shrink-0">Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/quangcaodana" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465ce] text-white rounded-full shadow-lg p-1.5 sm:pl-3.5 sm:pr-2 sm:py-1.5 transition">
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
            <span class="w-9 h-9 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
                </svg>
            </span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0905588890" aria-label="Gọi Hotline 0905.588.890"
            class="hotline-pulse group flex items-center gap-2 bg-[#C8102E] hover:bg-[#9E0B23] text-white rounded-full shadow-xl p-1.5 sm:pl-3.5 sm:pr-2 sm:py-1.5 transition">
            <span class="hidden sm:inline text-xs font-extrabold whitespace-nowrap">0905.588.890</span>
            <span class="w-9 h-9 rounded-full bg-white text-[#C8102E] flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                </svg>
            </span>
        </a>
    </div>

    <!-- ======================== NGĂN KÉO GIỎ HÀNG (FLATSOME MINI CART) ======================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200" onclick="closeCartDrawer()"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-200 bg-[#13294B] text-white">
            <span class="font-bold text-sm uppercase">Giỏ hàng &amp; Dự toán</span>
            <button type="button" onclick="closeCartDrawer()" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg hover:bg-white/10 flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-700">Tạm tính:</span>
                <span id="cart-total-price" class="text-base font-extrabold text-[#C8102E]">0₫</span>
            </div>
            <button type="button" onclick="proceedCartToQuote()"
                class="w-full py-2.5 rounded-lg bg-[#C8102E] hover:bg-[#9E0B23] text-white text-xs sm:text-sm font-bold transition">
                Gửi danh sách này để nhận báo giá
            </button>
        </div>
    </aside>

    <!-- ======================== MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT ======================== -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-black/60" onclick="if(event.target === this) closeDetailModal()">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeDetailModal()" aria-label="Đóng"
                class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
            <div id="detail-modal-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- Thông báo nổi nhỏ (Toast) thay thế alert() -->
    <div id="toast-box" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-lg bg-[#13294B] text-white text-xs sm:text-sm font-medium shadow-xl"></div>

    <!-- ======================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ======================== -->
    <script>
        // =========================================================================
        // 1. TIỆN ÍCH TẢI ẢNH GOOGLE DRIVE CÓ FALLBACK AN TOÀN
        // =========================================================================
        function getDriveImgUrl(id, width = 800) {
            return `https://lh3.googleusercontent.com/d/${id}=w${width}`;
        }

        function handleDriveImageError(imgEl, fallbackLabel) {
            const step = Number(imgEl.dataset.errStep || '0');
            const driveId = imgEl.dataset.gdriveId;
            if (step === 0 && driveId) {
                imgEl.dataset.errStep = '1';
                imgEl.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w1000`;
            } else {
                imgEl.onerror = null;
                const safeText = encodeURIComponent(fallbackLabel || 'Hung Gia Thinh');
                imgEl.src = `https://placehold.co/600x450/13294B/FFFFFF?text=${safeText}`;
            }
        }

        function formatVND(num) {
            return num.toLocaleString('vi-VN') + '₫';
        }

        // =========================================================================
        // 2. DỮ LIỆU DANH MỤC, SẢN PHẨM, DỰ ÁN & BÀI VIẾT ĐẦY ĐỦ
        // =========================================================================
        const CATEGORY_GROUPS = [
            { id: 'chu-noi', title: 'Bảng hiệu chữ nổi' },
            { id: 'hop-den', title: 'Bảng hiệu hộp đèn' },
            { id: 'den-led', title: 'Bảng hiệu đèn LED & Điện tử' },
            { id: 'mat-dung', title: 'Mặt dựng & Trang trí nội ngoại thất' },
            { id: 'nganh-nghe', title: 'Dịch vụ theo ngành nghề' }
        ];

        const PRODUCTS = [
            // --- Bảng hiệu chữ nổi ---
            {
                id: 'sp-1',
                group: 'chu-noi',
                subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 1650000,
                price: 1350000,
                unit: '/m²',
                desc: 'Mặt mica vàng Đài Loan xuyên sáng sắc nét kết hợp viền hông inox vàng gương sang trọng, tích hợp LED hắt sáng mặt bền bỉ ngoài trời.'
            },
            {
                id: 'sp-2',
                group: 'chu-noi',
                subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 3600000,
                price: 2950000,
                unit: '/m²',
                desc: 'Gia công từ inox 304 vàng đồng cao cấp chống gỉ sét tuyệt đối, cắt laser sắc cạnh, phù hợp bảng hiệu mặt tiền công ty, showroom và spa.'
            },
            {
                id: 'sp-3',
                group: 'chu-noi',
                subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 2400000,
                price: 1950000,
                unit: '/m²',
                desc: 'Chữ nổi tôn kẽm sơn tĩnh điện theo màu thương hiệu, độ cứng vượt trội, chuyên dùng cho bộ chữ kích thước lớn trên tòa nhà và nhà xưởng.'
            },
            {
                id: 'sp-4',
                group: 'chu-noi',
                subCategory: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1150000,
                price: 950000,
                unit: '/m²',
                desc: 'Chữ nổi chất liệu Aluminium nhẹ, chịu nắng mưa tốt, đa dạng màu sắc và mức chi phí tối ưu cho cửa hàng, đại lý.'
            },

            // --- Bảng hiệu hộp đèn ---
            {
                id: 'sp-5',
                group: 'hop-den',
                subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 650000,
                price: 520000,
                unit: '/m²',
                desc: 'Hộp đèn khung sắt mạ kẽm, mặt bạt Hiflex xuyên sáng in kỹ thuật số độ phân giải cao, trang bị hệ thống đèn LED tiết kiệm điện.'
            },
            {
                id: 'sp-6',
                group: 'hop-den',
                subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1150000,
                price: 920000,
                unit: '/bộ',
                desc: 'Hộp đèn 2 mặt mica hút nổi kích thước 40cmx60cm, viền nhôm định hình chống thấm nước, in UV trực tiếp sắc nét, dễ thu hút người đi đường.'
            },
            {
                id: 'sp-7',
                group: 'hop-den',
                subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1200000,
                price: 980000,
                unit: '/bộ',
                desc: 'Tranh điện siêu mỏng khung nhôm nắp bật/nắp hít, tấm dẫn sáng đều đẹp, dễ dàng thay đổi hình ảnh menu cho quán cafe, trà sữa, showroom.'
            },
            {
                id: 'sp-8',
                group: 'hop-den',
                subCategory: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 2450000,
                price: 1990000,
                unit: '/bộ',
                desc: 'Biển vẫy LED ruồi 2 mặt siêu sáng với hiệu ứng nhấp nháy nổi bật, khung nhôm kín nước bền bỉ, giúp khách hàng nhận diện từ xa.'
            },

            // --- Bảng hiệu đèn LED & Điện tử ---
            {
                id: 'sp-9',
                group: 'den-led',
                subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 6500000,
                price: 5400000,
                unit: '/m²',
                desc: 'Bảng LED ma trận P10/P5 đơn sắc hoặc full màu chống nước ngoài trời, thay đổi nội dung chạy chữ khuyến mãi linh hoạt qua điện thoại/WiFi.'
            },
            {
                id: 'sp-10',
                group: 'den-led',
                subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1450000,
                price: 1150000,
                unit: '/bộ',
                desc: 'Đèn Neon Sign LED Silicon uốn theo logo, slogan trên nền mica trong suốt, ánh sáng rực rỡ, an toàn điện 12V, lý tưởng cho quán cafe, bar, studio.'
            },
            {
                id: 'sp-11',
                group: 'den-led',
                subCategory: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 14500000,
                price: 11900000,
                unit: '/m²',
                desc: 'Cung cấp và lắp đặt màn hình LED quảng cáo trong nhà và ngoài trời độ phân giải cao, trình chiếu video sống động, thu hút mạnh mẽ.'
            },

            // --- Mặt dựng & Trang trí nội ngoại thất ---
            {
                id: 'sp-12',
                group: 'mat-dung',
                subCategory: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm ALu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 680000,
                price: 550000,
                unit: '/m²',
                desc: 'Thi công ốp mặt dựng Aluminium toàn bộ mặt tiền cửa hàng, showroom, tòa nhà với kết cấu khung sắt chắc chắn, bề mặt phẳng mịn hiện đại.'
            },
            {
                id: 'sp-13',
                group: 'mat-dung',
                subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1350000,
                price: 1080000,
                unit: '/m²',
                desc: 'Gia công vách ngăn hoa văn CNC trên chất liệu gỗ MDF, nhựa PVC Pima, Alu hoặc kim loại sắc nét, tăng thẩm mỹ không gian nội thất.'
            },
            {
                id: 'sp-14',
                group: 'mat-dung',
                subCategory: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 350000,
                price: 280000,
                unit: '/m²',
                desc: 'In và thi công tranh dán tường 3D khổ lớn, decal mờ cắt chữ kính văn phòng sắc nét, chống ẩm mốc và dễ vệ sinh.'
            },

            // --- Dịch vụ theo ngành nghề ---
            {
                id: 'sp-15',
                group: 'nganh-nghe',
                subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 6800000,
                price: 5600000,
                unit: '/trọn gói',
                desc: 'Thiết kế & thi công trọn gói bảng hiệu Spa, thẩm mỹ viện phong cách sang trọng, tinh tế với chữ nổi inox vàng gương kết hợp đèn LED ấm.'
            },
            {
                id: 'sp-16',
                group: 'nganh-nghe',
                subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 5500000,
                price: 4450000,
                unit: '/trọn gói',
                desc: 'Giải pháp bảng hiệu mặt tiền, hộp đèn vẫy và đèn Neon trang trí ấn tượng cho quán cafe, trà sữa, nhà hàng tại Đà Nẵng.'
            },
            {
                id: 'sp-17',
                group: 'nganh-nghe',
                subCategory: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 5900000,
                price: 4850000,
                unit: '/trọn gói',
                desc: 'Thi công bảng hiệu shop thời trang, mỹ phẩm, showroom nổi bật nhận diện thương hiệu, bố cục tinh gọn, thu hút khách ngay từ ánh nhìn đầu tiên.'
            },
            {
                id: 'sp-18',
                group: 'nganh-nghe',
                subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 4500000,
                price: 3690000,
                unit: '/trọn gói',
                desc: 'Thi công bảng hiệu công ty, bảng tên phòng ban, bảng chỉ dẫn nhà xưởng chuẩn quy chuẩn nhận diện doanh nghiệp, độ bền cao.'
            }
        ];

        const PROJECTS = [
            {
                id: 'da-1',
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'Đà Nẵng',
                desc: 'Hạng mục ốp mặt dựng Alu kết hợp chữ nổi đèn LED mặt tiền nổi bật, thi công trọn gói hoàn thiện nhanh cho Quán sữa chua cô Tây.'
            },
            {
                id: 'da-2',
                category: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'Đà Nẵng',
                desc: 'Thi công hệ thống hộp đèn nhận diện và biển vẫy chuẩn bộ nhận diện thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                id: 'da-3',
                category: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'Đà Nẵng',
                desc: 'Thiết kế và lắp đặt vách Backdrop quầy lễ tân kết hợp logo chữ nổi hắt sáng sang trọng, nâng tầm hình ảnh chuyên nghiệp cho doanh nghiệp.'
            },
            {
                id: 'da-4',
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'Đà Nẵng',
                desc: 'Gia công bộ chữ nổi nghệ thuật và đèn Neon Sign tạo điểm nhấn trang trí ấn tượng cho không gian kinh doanh.'
            }
        ];

        const NEWS_POSTS = [
            {
                id: 'tt-1',
                title: 'Kinh nghiệm chọn chất liệu làm bảng hiệu quảng cáo bền đẹp tại Đà Nẵng',
                date: '18/12/2026',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Khí hậu ven biển Đà Nẵng đòi hỏi vật liệu bảng hiệu chống ăn mòn tốt. Tìm hiểu cách chọn Alu, Inox 304 và Mica chuẩn để dùng bền trên 5 năm.',
                content: 'Đà Nẵng có đặc thù khí hậu nắng gió và độ ẩm hơi muối biển cao, vì vậy khi đầu tư bảng hiệu mặt tiền, chủ cửa hàng nên ưu tiên tấm Alu ngoài trời độ phủ nhôm từ 0.10mm trở lên, khung sắt hộp mạ kẽm sơn chống gỉ và chữ nổi Inox 304 hoặc Mica Đài Loan chính hãng. Lựa chọn đúng vật tư ngay từ đầu giúp bảng hiệu giữ màu đẹp lâu dài và hạn chế tối đa chi phí sửa chữa về sau.'
            },
            {
                id: 'tt-2',
                title: 'So sánh chữ nổi Mica và chữ nổi Inox 304: Nên chọn loại nào?',
                date: '10/12/2026',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'Phân tích ưu nhược điểm, độ sáng ban đêm và mức giá giữa chữ nổi Mica đèn LED và chữ nổi Inox vàng gương cho từng mô hình kinh doanh.',
                content: 'Chữ nổi Mica có ưu thế đa dạng màu sắc, xuyên sáng mặt rực rỡ vào buổi tối và chi phí hợp lý, rất hợp cho quán ăn, shop, nhà thuốc. Trong khi đó, chữ nổi Inox 304 vàng gương hoặc trắng xước mang lại vẻ sang trọng, đẳng cấp vượt trội cho spa, thẩm mỹ viện và trụ sở công ty. Xu hướng được ưa chuộng nhất hiện nay là kết hợp mặt Mica xuyên sáng với viền Inox vàng gương.'
            },
            {
                id: 'tt-3',
                title: 'Bí quyết thiết kế hộp đèn hút nổi & LED vẫy thu hút khách ban đêm',
                date: '02/12/2026',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Lắp đặt hộp đèn hút nổi mica vuông góc với lề đường giúp tăng gấp đôi khả năng nhận diện cửa hàng từ hai chiều giao thông.',
                content: 'Với những tuyến phố đông đúc tại Đà Nẵng, người đi đường thường khó quan sát trực diện bảng hiệu chính nếu bị cây xanh che khuất. Một chiếc hộp đèn hút nổi mica 40x60cm hoặc hộp đèn LED vẫy 2 mặt lắp ở tầm nhìn 2.8m – 3.5m sẽ ngay lập tức tạo điểm nhấn nổi bật cả ngày lẫn đêm, thu hút khách ghé cửa hàng hiệu quả.'
            },
            {
                id: 'tt-4',
                title: 'Quy trình khảo sát, thiết kế 3D và thi công bảng hiệu tại Hưng Gia Thịnh',
                date: '25/11/2026',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                excerpt: 'Tìm hiểu quy trình 5 bước chuyên nghiệp từ tiếp nhận yêu cầu, đo đạc thực tế đến gia công tại xưởng 305 Bùi Tấn Diên và bảo hành.',
                content: 'Tại Công ty TNHH MTV Quảng Cáo Hưng Gia Thịnh, mọi công trình đều tuân thủ quy trình 5 bước minh bạch: (1) Tiếp nhận nhu cầu và tư vấn giải pháp; (2) Khảo sát, đo đạc miễn phí tận nơi; (3) Lên bản vẽ phối cảnh và báo giá chi tiết; (4) Gia công trực tiếp bằng máy CNC/Laser tại xưởng 305 Bùi Tấn Diên; (5) Lắp đặt an toàn, nghiệm thu và bảo hành dài hạn.'
            }
        ];

        // =========================================================================
        // 3. QUẢN LÝ TRẠNG THÁI BỘ LỌC, TÌM KIẾM & GIỎ HÀNG
        // =========================================================================
        let activeCategory = 'all';
        let activeSearchQuery = '';
        let cart = [];

        function calcDiscountPercent(oldPrice, price) {
            if (!oldPrice || oldPrice <= price) return 0;
            return Math.round(((oldPrice - price) / oldPrice) * 100);
        }

        function createProductCardHTML(item) {
            const discount = calcDiscountPercent(item.oldPrice, item.price);
            return `
                <article class="flatsome-card group">
                    <div class="relative aspect-[4/3] bg-gray-100 overflow-hidden cursor-pointer" onclick="openProductModal('${item.id}')">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img
                            src="${getDriveImgUrl(item.driveId, 700)}"
                            data-gdrive-id="${item.driveId}"
                            alt="${item.name}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            onerror="handleDriveImageError(this, '${item.name.replace(/'/g, '')}')"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] uppercase tracking-wide text-gray-400 mb-1 break-words leading-snug">
                                ${item.subCategory}
                            </p>
                            <h3 onclick="openProductModal('${item.id}')"
                                class="text-[12.5px] sm:text-[13.5px] font-medium text-gray-800 hover:text-[#C8102E] cursor-pointer leading-snug break-words whitespace-normal mb-2 transition">
                                ${item.name}
                            </h3>
                        </div>
                        <div class="pt-1 border-t border-gray-100 space-y-2">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <del class="text-[11px] sm:text-[12px] text-gray-400 font-normal">${formatVND(item.oldPrice)}</del>
                                <ins class="no-underline text-[13px] sm:text-[14px] font-bold text-[#C8102E]">${formatVND(item.price)}</ins>
                                <span class="text-[10px] sm:text-[11px] text-gray-500">${item.unit}</span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${item.id}')"
                                    class="flex-1 py-1.5 px-2 rounded-md bg-[#13294B] hover:bg-[#C8102E] text-white text-[11px] sm:text-xs font-semibold transition">
                                    Thêm giỏ hàng
                                </button>
                                <button type="button" onclick="openProductModal('${item.id}')" aria-label="Xem chi tiết"
                                    class="py-1.5 px-2.5 rounded-md border border-gray-200 hover:border-[#C8102E] text-gray-600 hover:text-[#C8102E] text-[11px] sm:text-xs font-semibold transition">
                                    Xem
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderProducts() {
            const container = document.getElementById('products-container');
            const statusText = document.getElementById('search-status-text');
            const clearBtn = document.getElementById('clear-search-btn');

            const query = activeSearchQuery.trim().toLowerCase();

            // Lọc sản phẩm theo danh mục & từ khóa tìm kiếm
            const filtered = PRODUCTS.filter(p => {
                const matchCat = activeCategory === 'all' || p.group === activeCategory;
                const matchSearch = !query ||
                    p.name.toLowerCase().includes(query) ||
                    p.subCategory.toLowerCase().includes(query) ||
                    p.desc.toLowerCase().includes(query);
                return matchCat && matchSearch;
            });

            if (query) {
                statusText.textContent = `Kết quả cho "${activeSearchQuery}": ${filtered.length} sản phẩm`;
                statusText.classList.remove('hidden');
                clearBtn.classList.remove('hidden');
            } else {
                statusText.classList.add('hidden');
                if (activeCategory !== 'all') {
                    clearBtn.classList.remove('hidden');
                } else {
                    clearBtn.classList.add('hidden');
                }
            }

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="bg-gray-50 border border-gray-200 rounded-xl p-8 text-center space-y-3">
                        <p class="text-sm text-gray-600">Không tìm thấy sản phẩm nào phù hợp với từ khóa "<strong>${activeSearchQuery}</strong>".</p>
                        <button type="button" onclick="resetSearchAndFilter()" class="px-4 py-2 rounded-lg bg-[#C8102E] text-white text-xs font-semibold">
                            Xem tất cả sản phẩm
                        </button>
                    </div>
                `;
                return;
            }

            // Nếu đang ở chế độ "Tất cả" và không có từ khóa tìm kiếm, hiển thị từng nhóm rõ ràng chuẩn Flatsome
            if (activeCategory === 'all' && !query) {
                container.innerHTML = CATEGORY_GROUPS.map(group => {
                    const groupItems = filtered.filter(item => item.group === group.id);
                    if (!groupItems.length) return '';
                    return `
                        <div class="space-y-3.5">
                            <div class="flex items-center justify-between border-b border-gray-200 pb-2">
                                <h3 class="text-[13px] sm:text-[15px] font-bold uppercase text-[#13294B] tracking-tight">
                                    ${group.title}
                                </h3>
                                <button type="button" onclick="filterProducts('${group.id}')" class="text-[11px] sm:text-xs font-semibold text-[#C8102E] hover:underline whitespace-nowrap">
                                    Xem nhóm →
                                </button>
                            </div>
                            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4">
                                ${groupItems.map(createProductCardHTML).join('')}
                            </div>
                        </div>
                    `;
                }).join('');
            } else {
                container.innerHTML = `
                    <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4">
                        ${filtered.map(createProductCardHTML).join('')}
                    </div>
                `;
            }
        }

        function filterProducts(catId) {
            activeCategory = catId;
            document.querySelectorAll('.cat-tab-btn').forEach(btn => {
                const isSelected = btn.dataset.cat === catId;
                if (isSelected) {
                    btn.className = 'cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap border transition bg-[#C8102E] text-white border-[#C8102E]';
                } else {
                    btn.className = 'cat-tab-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-[12px] font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-[#C8102E] hover:text-[#C8102E]';
                }
            });
            renderProducts();
        }

        function selectCategoryAndScroll(catId) {
            activeSearchQuery = '';
            const dInput = document.getElementById('desktop-search-input');
            const mInput = document.getElementById('mobile-search-input');
            if (dInput) dInput.value = '';
            if (mInput) mInput.value = '';
            filterProducts(catId);
            const target = document.getElementById('dich-vu-bang-hieu');
            if (target) target.scrollIntoView({ behavior: 'smooth' });
        }

        function handleSearchSubmit(event, inputId) {
            event.preventDefault();
            const inputEl = document.getElementById(inputId);
            activeSearchQuery = inputEl ? inputEl.value.trim() : '';
            activeCategory = 'all';
            filterProducts('all');
            const target = document.getElementById('dich-vu-bang-hieu');
            if (target) target.scrollIntoView({ behavior: 'smooth' });
        }

        function resetSearchAndFilter() {
            activeSearchQuery = '';
            activeCategory = 'all';
            const dInput = document.getElementById('desktop-search-input');
            const mInput = document.getElementById('mobile-search-input');
            if (dInput) dInput.value = '';
            if (mInput) mInput.value = '';
            filterProducts('all');
        }

        // =========================================================================
        // 4. HIỂN THỊ DỰ ÁN ĐÃ LÀM & TIN TỨC
        // =========================================================================
        function renderProjects() {
            const grid = document.getElementById('projects-grid');
            grid.innerHTML = PROJECTS.map(project => `
                <article class="flatsome-card group cursor-pointer" onclick="openProjectModal('${project.id}')">
                    <div class="relative aspect-[4/3] bg-gray-100 overflow-hidden">
                        <img
                            src="${getDriveImgUrl(project.driveId, 700)}"
                            data-gdrive-id="${project.driveId}"
                            alt="${project.name}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            onerror="handleDriveImageError(this, '${project.name.replace(/'/g, '')}')"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] uppercase tracking-wide text-[#C8102E] font-semibold mb-1 break-words leading-snug">
                                ${project.category}
                            </p>
                            <h3 class="text-[12.5px] sm:text-[13.5px] font-semibold text-[#13294B] group-hover:text-[#C8102E] leading-snug break-words whitespace-normal transition">
                                ${project.name}
                            </h3>
                        </div>
                        <p class="text-[11px] text-gray-500 mt-2">Thi công tại ${project.location}</p>
                    </div>
                </article>
            `).join('');
        }

        function renderNews() {
            const grid = document.getElementById('news-grid');
            grid.innerHTML = NEWS_POSTS.map(post => `
                <article class="flatsome-card group cursor-pointer" onclick="openNewsModal('${post.id}')">
                    <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                        <img
                            src="${getDriveImgUrl(post.driveId, 600)}"
                            data-gdrive-id="${post.driveId}"
                            alt="${post.title}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                            onerror="handleDriveImageError(this, 'TIN TỨC')"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="text-[10px] sm:text-[11px] text-gray-400 mb-1">${post.date}</div>
                            <h3 class="text-[12.5px] sm:text-[13.5px] font-semibold text-[#13294B] group-hover:text-[#C8102E] leading-snug break-words whitespace-normal mb-1.5 transition">
                                ${post.title}
                            </h3>
                            <p class="hidden sm:block text-xs text-gray-600 leading-relaxed">${post.excerpt}</p>
                        </div>
                        <span class="inline-block mt-2 text-[11px] sm:text-xs font-semibold text-[#C8102E]">Đọc bài viết →</span>
                    </div>
                </article>
            `).join('');
        }

        // =========================================================================
        // 5. MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN / TIN TỨC
        // =========================================================================
        function openProductModal(id) {
            const item = PRODUCTS.find(p => p.id === id);
            if (!item) return;
            const discount = calcDiscountPercent(item.oldPrice, item.price);
            const body = document.getElementById('detail-modal-body');
            body.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-xl overflow-hidden border border-gray-200 bg-gray-100 aspect-[4/3]">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img src="${getDriveImgUrl(item.driveId, 900)}" data-gdrive-id="${item.driveId}" alt="${item.name}"
                            class="w-full h-full object-cover" onerror="handleDriveImageError(this, '${item.name.replace(/'/g, '')}')">
                    </div>
                    <div class="space-y-3">
                        <p class="text-xs font-semibold uppercase text-gray-400">${item.subCategory}</p>
                        <h3 class="text-base sm:text-lg font-bold text-[#13294B] leading-snug">${item.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <del class="text-sm text-gray-400">${formatVND(item.oldPrice)}</del>
                            <span class="text-xl font-extrabold text-[#C8102E]">${formatVND(item.price)}</span>
                            <span class="text-xs text-gray-500">${item.unit}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${item.desc}</p>
                        <ul class="text-xs text-gray-600 space-y-1 bg-gray-50 p-3 rounded-lg border border-gray-100">
                            <li>✓ Khảo sát đo đạc &amp; tư vấn chất liệu miễn phí tại Đà Nẵng</li>
                            <li>✓ Gia công trực tiếp tại xưởng 305 Bùi Tấn Diên</li>
                            <li>✓ Bảo hành kỹ thuật 12 – 24 tháng</li>
                        </ul>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
                                class="flex-1 py-2.5 px-4 rounded-lg bg-[#C8102E] hover:bg-[#9E0B23] text-white text-xs sm:text-sm font-bold transition">
                                Thêm vào giỏ hàng
                            </button>
                            <button type="button" onclick="requestQuoteForProduct('${item.name.replace(/'/g, "\\'")}')"
                                class="py-2.5 px-4 rounded-lg bg-[#13294B] hover:bg-[#0e1f3a] text-white text-xs sm:text-sm font-semibold transition">
                                Báo giá ngay
                            </button>
                        </div>
                    </div>
                </div>
            `;
            showDetailModal();
        }

        function openProjectModal(id) {
            const project = PROJECTS.find(p => p.id === id);
            if (!project) return;
            const body = document.getElementById('detail-modal-body');
            body.innerHTML = `
                <div class="space-y-4">
                    <div class="rounded-xl overflow-hidden border border-gray-200 bg-gray-100 aspect-[16/10]">
                        <img src="${getDriveImgUrl(project.driveId, 1000)}" data-gdrive-id="${project.driveId}" alt="${project.name}"
                            class="w-full h-full object-cover" onerror="handleDriveImageError(this, '${project.name.replace(/'/g, '')}')">
                    </div>
                    <div class="space-y-2">
                        <p class="text-xs font-bold uppercase text-[#C8102E]">${project.category}</p>
                        <h3 class="text-lg sm:text-xl font-bold text-[#13294B]">${project.name}</h3>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${project.desc}</p>
                        <div class="pt-2">
                            <button type="button" onclick="requestQuoteForProduct('Thi công mẫu dự án: ${project.name.replace(/'/g, "\\'")}')"
                                class="px-5 py-2.5 rounded-lg bg-[#C8102E] hover:bg-[#9E0B23] text-white text-xs sm:text-sm font-bold transition">
                                Nhận báo giá mẫu công trình này
                            </button>
                        </div>
                    </div>
                </div>
            `;
            showDetailModal();
        }

        function openNewsModal(id) {
            const post = NEWS_POSTS.find(n => n.id === id);
            if (!post) return;
            const body = document.getElementById('detail-modal-body');
            body.innerHTML = `
                <div class="space-y-4">
                    <div class="text-xs text-gray-400">Đăng ngày ${post.date} • Quảng Cáo Hưng Gia Thịnh</div>
                    <h3 class="text-lg sm:text-xl font-bold text-[#13294B] leading-snug">${post.title}</h3>
                    <div class="rounded-xl overflow-hidden border border-gray-200 aspect-[16/9]">
                        <img src="${getDriveImgUrl(post.driveId, 900)}" data-gdrive-id="${post.driveId}" alt="${post.title}"
                            class="w-full h-full object-cover" onerror="handleDriveImageError(this, 'TIN TỨC')">
                    </div>
                    <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${post.content}</p>
                    <div class="p-3.5 rounded-lg bg-gray-50 border border-gray-200 text-xs text-gray-700 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
                        <span>Cần tư vấn thiết kế &amp; thi công bảng hiệu tại Đà Nẵng?</span>
                        <a href="tel:0905588890" class="font-bold text-[#C8102E] whitespace-nowrap">Hotline: 0905.588.890</a>
                    </div>
                </div>
            `;
            showDetailModal();
        }

        function showDetailModal() {
            const modal = document.getElementById('detail-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detail-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function requestQuoteForProduct(productLabel) {
            closeDetailModal();
            const noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = `Tôi muốn nhận báo giá chi tiết cho hạng mục: ${productLabel}.`;
            }
            const formSec = document.getElementById('form-bao-gia');
            if (formSec) formSec.scrollIntoView({ behavior: 'smooth' });
        }

        // =========================================================================
        // 6. GIỎ HÀNG TƯƠNG TÁC
        // =========================================================================
        function addToCart(productId) {
            const item = PRODUCTS.find(p => p.id === productId);
            if (!item) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...item, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${item.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(c => c.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cart-count-badge');
            const listEl = document.getElementById('cart-items-list');
            const totalEl = document.getElementById('cart-total-price');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-10 text-xs sm:text-sm text-gray-500 space-y-2">
                        <p>Chưa có hạng mục nào trong giỏ hàng.</p>
                        <p class="text-xs text-gray-400">Hãy chọn bảng hiệu hoặc hộp đèn để nhận dự toán nhanh.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex items-start gap-3 p-2.5 border border-gray-200 rounded-lg bg-white">
                    <img src="${getDriveImgUrl(item.driveId, 200)}" data-gdrive-id="${item.driveId}" alt="${item.name}"
                        class="w-14 h-14 rounded object-cover shrink-0 border border-gray-100"
                        onerror="handleDriveImageError(this, 'SP')">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</p>
                        <p class="text-xs font-bold text-[#C8102E] mt-0.5">${formatVND(item.price)} <span class="font-normal text-gray-400">${item.unit}</span></p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            const overlay = document.getElementById('cart-overlay');
            const drawer = document.getElementById('cart-drawer');
            overlay.classList.remove('hidden');
            setTimeout(() => {
                overlay.classList.remove('opacity-0');
                drawer.classList.remove('translate-x-full');
            }, 10);
        }

        function closeCartDrawer() {
            const overlay = document.getElementById('cart-overlay');
            const drawer = document.getElementById('cart-drawer');
            overlay.classList.add('opacity-0');
            drawer.classList.add('translate-x-full');
            setTimeout(() => overlay.classList.add('hidden'), 250);
        }

        function proceedCartToQuote() {
            if (cart.length === 0) {
                showToast('Vui lòng thêm sản phẩm vào giỏ hàng trước.');
                return;
            }
            const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join('; ');
            closeCartDrawer();
            const noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = `Yêu cầu báo giá các hạng mục đã chọn: ${summary}.`;
            }
            const formSec = document.getElementById('form-bao-gia');
            if (formSec) formSec.scrollIntoView({ behavior: 'smooth' });
        }

        // =========================================================================
        // 7. SLIDER BANNER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT CẢM ỨNG
        // =========================================================================
        let currentSlide = 0;
        let sliderTimer = null;
        const slides = document.querySelectorAll('.hgt-slide');
        const dots = document.querySelectorAll('.hero-dot');

        function updateSliderView() {
            slides.forEach((s, idx) => {
                s.classList.toggle('active', idx === currentSlide);
            });
            dots.forEach((d, idx) => {
                if (idx === currentSlide) {
                    d.classList.add('w-6', 'bg-white');
                    d.classList.remove('w-2.5', 'bg-white/50');
                } else {
                    d.classList.remove('w-6', 'bg-white');
                    d.classList.add('w-2.5', 'bg-white/50');
                }
            });
        }

        function nextSlide() {
            currentSlide = (currentSlide + 1) % slides.length;
            updateSliderView();
            resetSliderAutoplay();
        }

        function prevSlide() {
            currentSlide = (currentSlide - 1 + slides.length) % slides.length;
            updateSliderView();
            resetSliderAutoplay();
        }

        function goToSlide(idx) {
            currentSlide = idx;
            updateSliderView();
            resetSliderAutoplay();
        }

        function resetSliderAutoplay() {
            if (sliderTimer) clearInterval(sliderTimer);
            sliderTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % slides.length;
                updateSliderView();
            }, 3000); // Tự trượt đúng 3 giây
        }

        // Hỗ trợ vuốt trái/phải trên điện thoại cho banner
        (function initSliderSwipe() {
            const sliderEl = document.getElementById('hero-slider');
            if (!sliderEl) return;
            let startX = 0;
            sliderEl.addEventListener('touchstart', e => {
                startX = e.changedTouches[0].screenX;
            }, { passive: true });
            sliderEl.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - startX;
                if (Math.abs(diff) > 40) {
                    if (diff < 0) nextSlide();
                    else prevSlide();
                }
            }, { passive: true });
        })();

        // =========================================================================
        // 8. MENU MOBILE & FORM YÊU CẦU BÁO GIÁ
        // =========================================================================
        const mobileMenuBtn = document.getElementById('mobile-menu-open');
        const mobileSearchToggle = document.getElementById('mobile-search-toggle');

        if (mobileMenuBtn) {
            mobileMenuBtn.addEventListener('click', () => {
                const overlay = document.getElementById('mobile-drawer-overlay');
                const drawer = document.getElementById('mobile-drawer');
                overlay.classList.remove('hidden');
                setTimeout(() => {
                    overlay.classList.remove('opacity-0');
                    drawer.classList.remove('-translate-x-full');
                }, 10);
            });
        }

        function closeMobileDrawer() {
            const overlay = document.getElementById('mobile-drawer-overlay');
            const drawer = document.getElementById('mobile-drawer');
            overlay.classList.add('opacity-0');
            drawer.classList.add('-translate-x-full');
            setTimeout(() => overlay.classList.add('hidden'), 250);
        }

        function toggleMobileSubmenu(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        if (mobileSearchToggle) {
            mobileSearchToggle.addEventListener('click', () => {
                const bar = document.getElementById('mobile-search-bar');
                bar.classList.toggle('hidden');
                if (!bar.classList.contains('hidden')) {
                    document.getElementById('mobile-search-input').focus();
                }
            });
        }

        function handleQuoteSubmit(event) {
            event.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            const service = document.getElementById('q-service').value;
            const feedback = document.getElementById('quote-feedback');

            feedback.innerHTML = `Cảm ơn <strong>${name}</strong>! Quảng Cáo Hưng Gia Thịnh đã nhận được yêu cầu báo giá cho hạng mục <strong>${service}</strong> và sẽ liên hệ lại số <strong>${phone}</strong> trong thời gian sớm nhất.`;
            feedback.classList.remove('hidden');
            document.getElementById('quote-form').reset();
            showToast('Gửi yêu cầu báo giá thành công!');
        }

        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toast-box');
            box.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('hidden');
            }, 2600);
        }

        // =========================================================================
        // 9. KHỞI TẠO TRANG KHI TẢI XONG
        // =========================================================================
        window.addEventListener('DOMContentLoaded', () => {
            renderProducts();
            renderProjects();
            renderNews();
            updateCartUI();
            updateSliderView();
            resetSliderAutoplay();
        });
    </script>
</body>
</html>
