[index.html](https://github.com/user-attachments/files/24577473/index.html)
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Program Studi Teknik Elektro - UNISBA Blitar</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        :root {
            --primary: #003366;
            --secondary: #e63946;
            --accent: #f4a261;
            --light: #f8f9fa;
            --dark: #212529;
            --gray: #6c757d;
            --light-gray: #e9ecef;
            --shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background-color: #f5f7fa;
            color: var(--dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Header & Navigation */
        header {
            background-color: var(--primary);
            color: white;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: var(--shadow);
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 2rem;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .logo img {
            height: 60px;
        }

        .logo-text h1 {
            font-size: 1.5rem;
            font-weight: 700;
        }

        .logo-text p {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        .hamburger-menu {
            background: none;
            border: none;
            color: white;
            font-size: 1.8rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            width: 50px;
            height: 50px;
            border-radius: 5px;
            transition: all 0.3s ease;
        }

        .hamburger-menu:hover {
            background-color: rgba(255, 255, 255, 0.1);
        }

        .nav-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.9);
            z-index: 999;
            display: none;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .nav-overlay.active {
            display: block;
            opacity: 1;
        }

        .nav-menu {
            position: fixed;
            top: 0;
            right: -300px;
            width: 300px;
            height: 100%;
            background-color: white;
            z-index: 1000;
            padding: 2rem;
            overflow-y: auto;
            transition: right 0.4s ease;
            box-shadow: -5px 0 15px rgba(0, 0, 0, 0.1);
        }

        .nav-menu.active {
            right: 0;
        }

        .close-menu {
            background: none;
            border: none;
            font-size: 1.8rem;
            color: var(--primary);
            position: absolute;
            top: 1rem;
            right: 1rem;
            cursor: pointer;
        }

        .nav-menu h2 {
            color: var(--primary);
            margin-bottom: 2rem;
            font-size: 1.5rem;
            border-bottom: 2px solid var(--accent);
            padding-bottom: 0.5rem;
        }

        .nav-links {
            list-style: none;
        }

        .nav-links li {
            margin-bottom: 1.2rem;
        }

        .nav-links a {
            display: flex;
            align-items: center;
            gap: 1rem;
            color: var(--dark);
            text-decoration: none;
            font-weight: 500;
            font-size: 1.1rem;
            padding: 0.8rem 1rem;
            border-radius: 8px;
            transition: all 0.3s ease;
        }

        .nav-links a:hover, .nav-links a.active {
            background-color: var(--primary);
            color: white;
            transform: translateX(5px);
        }

        .nav-links i {
            font-size: 1.2rem;
            width: 25px;
            text-align: center;
        }

        /* Main Content */
        main {
            margin-top: 100px;
            padding: 0 2rem 3rem;
        }

        .dashboard {
            background: linear-gradient(135deg, var(--primary) 0%, #004080 100%);
            color: white;
            border-radius: 15px;
            padding: 3rem 2rem;
            margin-bottom: 3rem;
            box-shadow: var(--shadow);
            position: relative;
            overflow: hidden;
        }

        .dashboard::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 30px 30px;
            opacity: 0.2;
            z-index: 0;
        }

        .dashboard-content {
            position: relative;
            z-index: 1;
        }

        .dashboard h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            font-weight: 700;
        }

        .dashboard p {
            font-size: 1.2rem;
            max-width: 800px;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .dashboard-buttons {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .btn {
            padding: 0.8rem 1.5rem;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            border: none;
            font-size: 1rem;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-primary {
            background-color: var(--accent);
            color: white;
        }

        .btn-primary:hover {
            background-color: #e68935;
            transform: translateY(-3px);
            box-shadow: 0 7px 14px rgba(244, 162, 97, 0.3);
        }

        .btn-secondary {
            background-color: transparent;
            color: white;
            border: 2px solid white;
        }

        .btn-secondary:hover {
            background-color: white;
            color: var(--primary);
            transform: translateY(-3px);
        }

        /* Sections */
        .section-container {
            display: none;
            animation: fadeIn 0.5s ease;
        }

        .section-container.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .section-title {
            color: var(--primary);
            font-size: 2rem;
            margin-bottom: 2rem;
            padding-bottom: 0.5rem;
            border-bottom: 3px solid var(--accent);
            display: inline-block;
        }

        .section-subtitle {
            color: var(--secondary);
            font-size: 1.5rem;
            margin: 1.5rem 0 1rem;
        }

        .content-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-10px);
        }

        .card-header {
            background-color: var(--primary);
            color: white;
            padding: 1.2rem;
            font-weight: 600;
            font-size: 1.2rem;
        }

        .card-body {
            padding: 1.5rem;
        }

        .card-list {
            list-style: none;
        }

        .card-list li {
            padding: 0.7rem 0;
            border-bottom: 1px solid var(--light-gray);
            display: flex;
            align-items: center;
            gap: 0.8rem;
        }

        .card-list li:last-child {
            border-bottom: none;
        }

        .card-list i {
            color: var(--accent);
        }

        /* Photo Gallery */
        .photo-gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 1.5rem;
        }

        .photo-item {
            border-radius: 8px;
            overflow: hidden;
            height: 200px;
            position: relative;
            box-shadow: var(--shadow);
        }

        .photo-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .photo-item:hover img {
            transform: scale(1.05);
        }

        .photo-caption {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(0, 0, 0, 0.7);
            color: white;
            padding: 0.8rem;
            font-size: 0.9rem;
        }

        /* Documentation Carousel */
        .carousel-container {
            margin: 3rem 0;
            position: relative;
            overflow: hidden;
            border-radius: 10px;
            box-shadow: var(--shadow);
        }

        .carousel {
            display: flex;
            transition: transform 0.5s ease;
        }

        .carousel-slide {
            min-width: 100%;
            height: 400px;
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: flex-end;
            padding: 2rem;
            color: white;
            position: relative;
        }

        .carousel-slide::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to top, rgba(0,0,0,0.8) 0%, rgba(0,0,0,0.2) 100%);
            z-index: 0;
        }

        .carousel-content {
            position: relative;
            z-index: 1;
        }

        .carousel-content h3 {
            font-size: 1.8rem;
            margin-bottom: 0.5rem;
        }

        .carousel-nav {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            background-color: rgba(255, 255, 255, 0.2);
            color: white;
            border: none;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            font-size: 1.5rem;
            cursor: pointer;
            transition: all 0.3s ease;
            z-index: 10;
        }

        .carousel-nav:hover {
            background-color: rgba(255, 255, 255, 0.4);
        }

        .carousel-prev {
            left: 20px;
        }

        .carousel-next {
            right: 20px;
        }

        .carousel-dots {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 1rem;
        }

        .carousel-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background-color: var(--light-gray);
            border: none;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .carousel-dot.active {
            background-color: var(--primary);
        }

        /* About Section */
        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
            margin-top: 2rem;
        }

        .about-text p {
            margin-bottom: 1.5rem;
        }

        .video-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .video-item {
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            height: 200px;
            background-color: #ddd;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-weight: 600;
            position: relative;
        }

        .video-item i {
            font-size: 3rem;
            margin-bottom: 1rem;
            color: var(--secondary);
        }

        .video-label {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background-color: var(--primary);
            color: white;
            padding: 0.8rem;
            text-align: center;
            font-weight: 500;
        }

        /* Dosen Section */
        .dosen-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .dosen-card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: all 0.3s ease;
        }

        .dosen-card:hover {
            transform: translateY(-10px);
        }

        .dosen-photo {
            height: 250px;
            overflow: hidden;
        }

        .dosen-photo img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .dosen-info {
            padding: 1.5rem;
        }

        .dosen-info h3 {
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .dosen-info p {
            color: var(--gray);
            margin-bottom: 0.5rem;
        }

        /* Contact Section */
        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .contact-item {
            background-color: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: var(--shadow);
            text-align: center;
            transition: all 0.3s ease;
        }

        .contact-item:hover {
            transform: translateY(-5px);
        }

        .contact-icon {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .contact-item h3 {
            margin-bottom: 1rem;
            color: var(--primary);
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .social-link {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background-color: var(--primary);
            color: white;
            font-size: 1.3rem;
            text-decoration: none;
            transition: all 0.3s ease;
        }

        .social-link:hover {
            transform: translateY(-5px);
            background-color: var(--secondary);
        }

        /* Footer */
        footer {
            background-color: var(--primary);
            color: white;
            padding: 3rem 2rem 1.5rem;
            margin-top: 3rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-section h3 {
            font-size: 1.3rem;
            margin-bottom: 1.5rem;
            color: var(--accent);
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.8rem;
        }

        .footer-links a {
            color: #ddd;
            text-decoration: none;
            transition: all 0.3s ease;
        }

        .footer-links a:hover {
            color: var(--accent);
            padding-left: 5px;
        }

        .copyright {
            text-align: center;
            padding-top: 1.5rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #aaa;
            font-size: 0.9rem;
        }

        /* Utility Classes */
        .hidden {
            display: none !important;
        }

        .text-center {
            text-align: center;
        }

        .mb-3 {
            margin-bottom: 3rem;
        }

        /* Responsive */
        @media (max-width: 992px) {
            .about-content {
                grid-template-columns: 1fr;
            }
            
            .dashboard h1 {
                font-size: 2rem;
            }
            
            .dosen-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
        }

        @media (max-width: 768px) {
            .header-container {
                padding: 1rem;
            }
            
            .logo img {
                height: 50px;
            }
            
            .logo-text h1 {
                font-size: 1.2rem;
            }
            
            main {
                padding: 0 1rem 2rem;
                margin-top: 90px;
            }
            
            .dashboard {
                padding: 2rem 1.5rem;
            }
            
            .content-grid {
                grid-template-columns: 1fr;
            }
            
            .nav-menu {
                width: 280px;
            }
            
            .photo-gallery {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }
            
            .video-container {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 576px) {
            .dashboard-buttons {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .btn {
                width: 100%;
                justify-content: center;
            }
            
            .carousel-slide {
                height: 300px;
            }
            
            .photo-gallery {
                grid-template-columns: 1fr;
            }
            
            .dosen-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <div class="header-container">
            <div class="logo">
                <div class="logo-img">
                    <i class="fas fa-bolt" style="font-size: 2.5rem; color: var(--accent);"></i>
                </div>
                <div class="logo-text">
                    <h1>Teknik Elektro UNISBA</h1>
                    <p>Universitas Islam Balitar Blitar</p>
                </div>
            </div>
            <button class="hamburger-menu" id="hamburgerBtn">
                <i class="fas fa-bars"></i>
            </button>
        </div>
        
        <!-- Navigation Overlay -->
        <div class="nav-overlay" id="navOverlay"></div>
        
        <!-- Navigation Menu -->
        <nav class="nav-menu" id="navMenu">
            <button class="close-menu" id="closeMenu">
                <i class="fas fa-times"></i>
            </button>
            <h2>Menu Navigasi</h2>
            <ul class="nav-links">
                <li><a href="#dashboard" class="nav-link active"><i class="fas fa-home"></i>Dashboard</a></li>
                <li><a href="#sdm" class="nav-link"><i class="fas fa-users"></i>SDM</a></li>
                <li><a href="#inventaris" class="nav-link"><i class="fas fa-building"></i>Inventaris</a></li>
                <li><a href="#kegiatan" class="nav-link"><i class="fas fa-calendar-alt"></i>Kegiatan</a></li>
                <li><a href="#info" class="nav-link"><i class="fas fa-info-circle"></i>Info Akademik</a></li>
                <li><a href="#file" class="nav-link"><i class="fas fa-folder"></i>File & Dokumen</a></li>
                <li><a href="#kerjasama" class="nav-link"><i class="fas fa-handshake"></i>Kerjasama</a></li>
                <li><a href="#himpunan" class="nav-link"><i class="fas fa-user-friends"></i>Himpunan Mahasiswa</a></li>
                <li><a href="#pengabdian" class="nav-link"><i class="fas fa-hands-helping"></i>Pengabdian Masyarakat</a></li>
                <li><a href="#seminar" class="nav-link"><i class="fas fa-chalkboard-teacher"></i>Seminar & Workshop</a></li>
                <li><a href="#kontak" class="nav-link"><i class="fas fa-phone-alt"></i>Kontak</a></li>
            </ul>
        </nav>
    </header>

    <!-- Main Content -->
    <main>
        <!-- Dashboard Section -->
        <section id="dashboard" class="section-container active">
            <div class="dashboard">
                <div class="dashboard-content">
                    <h1>Program Studi Teknik Elektro</h1>
                    <p>Universitas Islam Balitar (UNISBA) Blitar menyelenggarakan pendidikan tinggi di bidang teknik elektro dengan kurikulum berbasis kompetensi yang sesuai dengan kebutuhan industri dan perkembangan teknologi terkini.</p>
                    <div class="dashboard-buttons">
                        <a href="#tentang" class="btn btn-primary"><i class="fas fa-info-circle"></i>Tentang Kami</a>
                        <a href="#kontak" class="btn btn-secondary"><i class="fas fa-envelope"></i>Hubungi Kami</a>
                    </div>
                </div>
            </div>
            
            <!-- Documentation Carousel -->
            <div class="carousel-container">
                <div class="carousel" id="carousel">
                    <div class="carousel-slide" style="background-image: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://images.unsplash.com/photo-1560472354-b33ff0c44a43?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80');">
                        <div class="carousel-content">
                            <h3>Laboratorium Teknik Elektro</h3>
                            <p>Fasilitas lengkap untuk praktikum dan penelitian mahasiswa</p>
                        </div>
                    </div>
                    <div class="carousel-slide" style="background-image: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://images.unsplash.com/photo-1523580494863-6f3031224c94?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80');">
                        <div class="carousel-content">
                            <h3>Kegiatan Perkuliahan</h3>
                            <p>Proses belajar mengajar dengan pendekatan student-centered learning</p>
                        </div>
                    </div>
                    <div class="carousel-slide" style="background-image: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://images.unsplash.com/photo-1532094349884-543bc11b234d?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80');">
                        <div class="carousel-content">
                            <h3>Seminar dan Workshop</h3>
                            <p>Kegiatan untuk meningkatkan kompetensi mahasiswa</p>
                        </div>
                    </div>
                </div>
                <button class="carousel-nav carousel-prev" id="carouselPrev"><i class="fas fa-chevron-left"></i></button>
                <button class="carousel-nav carousel-next" id="carouselNext"><i class="fas fa-chevron-right"></i></button>
                <div class="carousel-dots" id="carouselDots"></div>
            </div>
            
            <!-- Video YouTube Terbaru -->
            <div class="mb-3">
                <h2 class="section-title">Video Terbaru</h2>
                <div class="video-container">
                    <div class="video-item">
                        <i class="fab fa-youtube"></i>
                        <p>Webinar Teknologi 5G</p>
                        <div class="video-label">Video YouTube Terbaru #1</div>
                    </div>
                    <div class="video-item">
                        <i class="fab fa-youtube"></i>
                        <p>Virtual Campus Tour</p>
                        <div class="video-label">Video YouTube Terbaru #2</div>
                    </div>
                </div>
                <p style="text-align: center; margin-top: 1rem;">Kunjungi <a href="https://www.youtube.com" target="_blank" style="color: var(--secondary); font-weight: 600;">channel YouTube kami</a> untuk video lengkap</p>
            </div>
            
            <!-- Tentang Kami -->
            <div id="tentang" class="mb-3">
                <h2 class="section-title">Tentang Kami</h2>
                <div class="about-content">
                    <div class="about-text">
                        <p>Program Studi Teknik Elektro UNISBA Blitar didirikan pada tahun 2005 dengan tujuan untuk mencetak sarjana teknik elektro yang kompeten, berakhlak mulia, dan siap bersaing di dunia kerja.</p>
                        <p>Kami memiliki fasilitas pembelajaran yang lengkap termasuk laboratorium dasar elektro, laboratorium mikrokontroler, laboratorium robotika, dan laboratorium jaringan komputer.</p>
                        <p>Program studi kami telah terakreditasi B oleh BAN-PT dan terus berkomitmen untuk meningkatkan kualitas pendidikan melalui kerjasama dengan industri dan institusi pendidikan lainnya.</p>
                    </div>
                    <div class="about-video">
                        <div class="video-item" style="height: 300px;">
                            <i class="fas fa-play-circle" style="font-size: 4rem; margin-bottom: 1rem;"></i>
                            <p>Video Profil Program Studi</p>
                            <div class="video-label">Tonton di YouTube</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Visi Misi -->
            <div class="mb-3">
                <h2 class="section-title">Visi & Misi</h2>
                <div class="content-grid">
                    <div class="card">
                        <div class="card-header">
                            <i class="fas fa-eye"></i> Visi
                        </div>
                        <div class="card-body">
                            <p>Menjadi program studi teknik elektro yang unggul di tingkat regional pada tahun 2025 dalam pengembangan ilmu pengetahuan dan teknologi elektro yang berlandaskan nilai-nilai Islam.</p>
                        </div>
                    </div>
                    <div class="card">
                        <div class="card-header">
                            <i class="fas fa-bullseye"></i> Misi
                        </div>
                        <div class="card-body">
                            <ul class="card-list">
                                <li><i class="fas fa-check-circle"></i> Menyelenggarakan pendidikan teknik elektro yang berkualitas</li>
                                <li><i class="fas fa-check-circle"></i> Melaksanakan penelitian di bidang teknik elektro</li>
                                <li><i class="fas fa-check-circle"></i> Menerapkan ilmu pengetahuan dan teknologi untuk pengabdian masyarakat</li>
                                <li><i class="fas fa-check-circle"></i> Membangun kerjasama dengan institusi dan industri terkait</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Hubungi Kami -->
            <div id="hubungi" class="mb-3">
                <h2 class="section-title">Hubungi Kami</h2>
                <div class="contact-container">
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <h3>Alamat</h3>
                        <p>Jl. Majapahit No. 4, Blitar, Jawa Timur 66137</p>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-phone"></i>
                        </div>
                        <h3>Telepon</h3>
                        <p>(0342) 801-165</p>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <h3>Email</h3>
                        <p>teknikelektro@unisba-blitar.ac.id</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- SDM Section -->
        <section id="sdm" class="section-container">
            <h2 class="section-title">Sumber Daya Manusia</h2>
            
            <!-- Data Dosen dengan Foto -->
            <h3 class="section-subtitle">Data Dosen</h3>
            <div class="dosen-grid">
                <div class="dosen-card">
                    <div class="dosen-photo">
                        <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Prof. Dr. Ahmad Surya, M.T.">
                    </div>
                    <div class="dosen-info">
                        <h3>Prof. Dr. Ahmad Surya, M.T.</h3>
                        <p><strong>Ketua Program Studi</strong></p>
                        <p>Bidang Keahlian: Sistem Tenaga Listrik</p>
                        <p>Pengalaman: 20 tahun</p>
                    </div>
                </div>
                
                <div class="dosen-card">
                    <div class="dosen-photo">
                        <img src="https://images.unsplash.com/photo-1582750433449-648ed127bb54?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Dr. Rina Wijaya, S.T., M.Eng.">
                    </div>
                    <div class="dosen-info">
                        <h3>Dr. Rina Wijaya, S.T., M.Eng.</h3>
                        <p><strong>Dosen</strong></p>
                        <p>Bidang Keahlian: Elektronika Daya</p>
                        <p>Pengalaman: 15 tahun</p>
                    </div>
                </div>
                
                <div class="dosen-card">
                    <div class="dosen-photo">
                        <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Muhammad Fahmi, S.T., M.Sc.">
                    </div>
                    <div class="dosen-info">
                        <h3>Muhammad Fahmi, S.T., M.Sc.</h3>
                        <p><strong>Dosen</strong></p>
                        <p>Bidang Keahlian: Mikrokontroler & IoT</p>
                        <p>Pengalaman: 10 tahun</p>
                    </div>
                </div>
            </div>
            
            <!-- Data Mahasiswa -->
            <h3 class="section-subtitle" style="margin-top: 3rem;">Data Mahasiswa</h3>
            <div class="content-grid">
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-user-graduate"></i> Data Mahasiswa
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-users"></i> Mahasiswa Aktif: 320 orang</li>
                            <li><i class="fas fa-male"></i> Laki-laki: 210 orang</li>
                            <li><i class="fas fa-female"></i> Perempuan: 110 orang</li>
                            <li><i class="fas fa-graduation-cap"></i> Alumni: 1.250 orang</li>
                            <li><i class="fas fa-chart-line"></i> IPK Rata-rata: 3.45</li>
                            <li><i class="fas fa-briefcase"></i> Tingkat Penyerapan Kerja: 87%</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-print"></i> Cetak Kartu Ujian
                    </div>
                    <div class="card-body">
                        <p>Mahasiswa dapat mencetak kartu ujian (UTS/UAS) melalui sistem akademik online.</p>
                        <div style="margin-top: 1.5rem;">
                            <button class="btn btn-primary" style="width: 100%;"><i class="fas fa-print"></i> Cetak Kartu UTS</button>
                            <button class="btn btn-primary" style="width: 100%; margin-top: 1rem;"><i class="fas fa-print"></i> Cetak Kartu UAS</button>
                            <button class="btn btn-primary" style="width: 100%; margin-top: 1rem;"><i class="fas fa-print"></i> Cetak KRS</button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Inventaris Section -->
        <section id="inventaris" class="section-container">
            <h2 class="section-title">Inventaris</h2>
            <div class="content-grid">
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-chalkboard-teacher"></i> Ruang Kelas
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-door-open"></i> Ruang Kelas A-101 (Kapasitas: 40 orang)</li>
                            <li><i class="fas fa-door-open"></i> Ruang Kelas A-102 (Kapasitas: 35 orang)</li>
                            <li><i class="fas fa-door-open"></i> Ruang Kelas A-201 (Kapasitas: 45 orang)</li>
                            <li><i class="fas fa-door-open"></i> Ruang Kelas A-202 (Kapasitas: 30 orang)</li>
                            <li><i class="fas fa-door-open"></i> Ruang Kelas B-101 (Kapasitas: 50 orang)</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-flask"></i> Laboratorium
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-microchip"></i> Lab. Dasar Elektro</li>
                            <li><i class="fas fa-microchip"></i> Lab. Mikrokontroler & Embedded System</li>
                            <li><i class="fas fa-robot"></i> Lab. Robotika & Otomasi</li>
                            <li><i class="fas fa-network-wired"></i> Lab. Jaringan Komputer</li>
                            <li><i class="fas fa-bolt"></i> Lab. Tenaga Listrik</li>
                            <li><i class="fas fa-satellite-dish"></i> Lab. Telekomunikasi</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-tools"></i> Peralatan Laboratorium
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-desktop"></i> Komputer: 45 unit</li>
                            <li><i class="fas fa-plug"></i> Trainer Kit Elektronika: 25 set</li>
                            <li><i class="fas fa-microchip"></i> Mikrokontroler Arduino: 30 set</li>
                            <li><i class="fas fa-server"></i> Server: 3 unit</li>
                            <li><i class="fas fa-robot"></i> Kit Robotika: 15 set</li>
                            <li><i class="fas fa-wave-square"></i> Oscilloscope: 10 unit</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Kegiatan Section -->
        <section id="kegiatan" class="section-container">
            <h2 class="section-title">Kegiatan</h2>
            
            <!-- Foto Kegiatan Kejuaraan -->
            <h3 class="section-subtitle">Galeri Kejuaraan & Perlombaan</h3>
            <div class="photo-gallery">
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1558618666-fcd25c85cd64?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Juara 1 Lomba Robotika">
                    <div class="photo-caption">Juara 1 Lomba Robotika ITS 2023</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Juara 2 Kontes Jembatan">
                    <div class="photo-caption">Juara 2 Kontes Jembatan Indonesia 2023</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Juara 3 LKTI">
                    <div class="photo-caption">Juara 3 Lomba Karya Tulis Ilmiah 2023</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1542744095-fcf48d80b0fd?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Hackathon IoT">
                    <div class="photo-caption">Juara 1 Hackathon IoT Nasional 2022</div>
                </div>
            </div>
            
            <!-- Jadwal Kegiatan -->
            <h3 class="section-subtitle" style="margin-top: 3rem;">Jadwal & Informasi</h3>
            <div class="content-grid">
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-calendar-alt"></i> Jadwal Perkuliahan
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-clock"></i> Semester Genap 2023/2024</li>
                            <li><i class="fas fa-calendar-day"></i> Mulai: 5 Februari 2024</li>
                            <li><i class="fas fa-calendar-day"></i> UTS: 25 Maret - 1 April 2024</li>
                            <li><i class="fas fa-calendar-day"></i> UAS: 3 - 10 Juni 2024</li>
                            <li><i class="fas fa-download"></i> <a href="#">Download Jadwal Lengkap</a></li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-trophy"></i> Prestasi Mahasiswa
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-award"></i> Juara 1 Lomba Robotika ITS 2023</li>
                            <li><i class="fas fa-award"></i> Juara 2 Kontes Jembatan Indonesia 2023</li>
                            <li><i class="fas fa-award"></i> Juara 3 Lomba Karya Tulis Ilmiah UNESA 2023</li>
                            <li><i class="fas fa-award"></i> Juara 1 Hackathon IoT Nasional 2022</li>
                            <li><i class="fas fa-award"></i> Juara 2 Kompetisi Programming UB 2022</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Info Akademik Section -->
        <section id="info" class="section-container">
            <h2 class="section-title">Info Akademik</h2>
            <div class="content-grid">
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-file-alt"></i> KRS (Kartu Rencana Studi)
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-info-circle"></i> Pengisian KRS Online: 22-30 Januari 2024</li>
                            <li><i class="fas fa-info-circle"></i> Perubahan KRS: 31 Januari - 2 Februari 2024</li>
                            <li><i class="fas fa-info-circle"></i> Batas Pengambilan Mata Kuliah: 24 SKS</li>
                            <li><i class="fas fa-download"></i> <a href="#">Download Form KRS</a></li>
                            <li><i class="fas fa-sign-in-alt"></i> <a href="#">Login Sistem KRS Online</a></li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-graduation-cap"></i> Jadwal Seminar & Sidang
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-calendar-day"></i> Pendaftaran Seminar Proposal: Setiap minggu</li>
                            <li><i class="fas fa-calendar-day"></i> Jadwal Sidang Skripsi Semester Genap: Juni 2024</li>
                            <li><i class="fas fa-calendar-day"></i> Yudisium: 5 Juli 2024</li>
                            <li><i class="fas fa-download"></i> <a href="#">Download Form Seminar Proposal</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Download Form Pendaftaran Sidang</a></li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-info-circle"></i> Informasi Penting
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-exclamation-triangle"></i> Batas bayar SPP: 10 setiap bulan</li>
                            <li><i class="fas fa-exclamation-triangle"></i> Ujian Susulan: Maksimal 7 hari setelah ujian</li>
                            <li><i class="fas fa-exclamation-triangle"></i> Cuti akademik: Dapat diajukan maksimal 2 semester</li>
                            <li><i class="fas fa-download"></i> <a href="#">Download Kalender Akademik 2023/2024</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Download Panduan Akademik</a></li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Kontak Section -->
        <section id="kontak" class="section-container">
            <h2 class="section-title">Kontak & Media Sosial</h2>
            <div class="contact-container">
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fab fa-instagram"></i>
                    </div>
                    <h3>Instagram</h3>
                    <p>@teknikelektro_unisba</p>
                    <a href="#" class="btn btn-primary" style="margin-top: 1rem;"><i class="fab fa-instagram"></i> Follow</a>
                </div>
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fab fa-facebook"></i>
                    </div>
                    <h3>Facebook</h3>
                    <p>Teknik Elektro UNISBA Blitar</p>
                    <a href="#" class="btn btn-primary" style="margin-top: 1rem;"><i class="fab fa-facebook"></i> Like</a>
                </div>
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fab fa-twitter"></i>
                    </div>
                    <h3>Twitter</h3>
                    <p>@ElektroUnisba</p>
                    <a href="#" class="btn btn-primary" style="margin-top: 1rem;"><i class="fab fa-twitter"></i> Follow</a>
                </div>
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fab fa-whatsapp"></i>
                    </div>
                    <h3>WhatsApp</h3>
                    <p>+62 812-3456-7890</p>
                    <a href="#" class="btn btn-primary" style="margin-top: 1rem;"><i class="fab fa-whatsapp"></i> Chat</a>
                </div>
            </div>
            
            <div style="margin-top: 3rem; background-color: white; padding: 2rem; border-radius: 10px; box-shadow: var(--shadow);">
                <h3 class="section-subtitle">Lokasi Kampus</h3>
                <div style="height: 300px; background-color: #ddd; border-radius: 8px; display: flex; align-items: center; justify-content: center; margin-top: 1rem;">
                    <div style="text-align: center;">
                        <i class="fas fa-map-marked-alt" style="font-size: 3rem; color: var(--primary); margin-bottom: 1rem;"></i>
                        <p>Peta Lokasi Kampus UNISBA Blitar</p>
                        <p class="text-center" style="margin-top: 1rem;">Jl. Majapahit No. 4, Blitar, Jawa Timur</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- File & Dokumen Section -->
        <section id="file" class="section-container">
            <h2 class="section-title">File & Dokumen</h2>
            <div class="content-grid">
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-envelope"></i> Surat Menyurat
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-download"></i> <a href="#">Format Surat Permohonan Izin Penelitian</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Format Surat Pengantar Praktek Kerja Lapangan</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Format Surat Keterangan Aktif Kuliah</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Format Surat Permohonan Data</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Format Surat Rekomendasi</a></li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-book"></i> Modul Praktikum
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-download"></i> <a href="#">Modul Praktikum Dasar Elektro</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Modul Praktikum Rangkaian Listrik</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Modul Praktikum Elektronika Dasar</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Modul Praktikum Mikrokontroler</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Modul Praktikum Jaringan Komputer</a></li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-file-pdf"></i> Template & Formulir
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-download"></i> <a href="#">Template Skripsi Teknik Elektro</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Formulir Pengajuan Judul Skripsi</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Formulir Bimbingan Skripsi</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Formulir Permohonan Ujian Komprehensif</a></li>
                            <li><i class="fas fa-download"></i> <a href="#">Formulir Pengajuan Cuti Akademik</a></li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Kerjasama Section -->
        <section id="kerjasama" class="section-container">
            <h2 class="section-title">Kerjasama</h2>
            
            <!-- Foto Kerjasama -->
            <h3 class="section-subtitle">Dokumentasi Kerjasama</h3>
            <div class="photo-gallery">
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Kerjasama dengan PT PLN">
                    <div class="photo-caption">Penandatanganan MOU dengan PT PLN</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1521791136064-7986c2920216?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Kerjasama dengan PT Telkom">
                    <div class="photo-caption">Kunjungan Industri ke PT Telkom</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1542744173-8e7e53415bb0?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Kerjasama dengan Universitas Lain">
                    <div class="photo-caption">Kerjasama Riset dengan ITS</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1559136555-9303baea8ebd?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="International Cooperation">
                    <div class="photo-caption">Kerjasama Internasional dengan UTM Malaysia</div>
                </div>
            </div>
            
            <!-- Daftar Kerjasama -->
            <h3 class="section-subtitle" style="margin-top: 3rem;">Daftar Kerjasama</h3>
            <div class="content-grid">
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-briefcase"></i> Kerjasama PKL & Magang
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-industry"></i> PT. PLN (Persero)</li>
                            <li><i class="fas fa-industry"></i> PT. Telkom Indonesia</li>
                            <li><i class="fas fa-industry"></i> PT. Samsung Electronics Indonesia</li>
                            <li><i class="fas fa-industry"></i> PT. LEN Industri</li>
                            <li><i class="fas fa-industry"></i> PT. Inti (Persero)</li>
                            <li><i class="fas fa-industry"></i> PT. Huawei Tech Investment</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-university"></i> Kerjasama Kampus
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-handshake"></i> Institut Teknologi Bandung (ITB)</li>
                            <li><i class="fas fa-handshake"></i> Universitas Gadjah Mada (UGM)</li>
                            <li><i class="fas fa-handshake"></i> Institut Teknologi Sepuluh Nopember (ITS)</li>
                            <li><i class="fas fa-handshake"></i> Universitas Brawijaya (UB)</li>
                            <li><i class="fas fa-handshake"></i> Universitas Negeri Malang (UM)</li>
                            <li><i class="fas fa-handshake"></i> Politeknik Elektronika Negeri Surabaya (PENS)</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Himpunan Mahasiswa Section -->
        <section id="himpunan" class="section-container">
            <h2 class="section-title">Himpunan Mahasiswa</h2>
            
            <!-- Foto Himpunan -->
            <h3 class="section-subtitle">Kegiatan Himpunan Mahasiswa Teknik Elektro (HMTE)</h3>
            <div class="photo-gallery">
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1540575467063-178a50c2df87?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Kegiatan HMTE">
                    <div class="photo-caption">Pelantikan Pengurus HMTE 2023</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1515187029135-18ee286d815b?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Elektro Expo">
                    <div class="photo-caption">Elektro Expo 2023</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1505373877841-8d25f7d46678?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Bakti Sosial HMTE">
                    <div class="photo-caption">Bakti Sosial di Desa Binaan</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1511632765486-a01980e01a18?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Pelatihan Robotika">
                    <div class="photo-caption">Pelatihan Robotika untuk Siswa SMA</div>
                </div>
            </div>
            
            <!-- Informasi Himpunan -->
            <h3 class="section-subtitle" style="margin-top: 3rem;">Informasi HMTE</h3>
            <div class="content-grid">
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-users"></i> Himpunan Mahasiswa Teknik Elektro (HMTE)
                    </div>
                    <div class="card-body">
                        <p>HMTE UNISBA Blitar merupakan organisasi kemahasiswaan yang menaungi seluruh mahasiswa Program Studi Teknik Elektro.</p>
                        <h4 class="section-subtitle" style="font-size: 1.2rem;">Kegiatan HMTE:</h4>
                        <ul class="card-list">
                            <li><i class="fas fa-calendar-check"></i> Penerimaan Anggota Baru (Setiap tahun)</li>
                            <li><i class="fas fa-calendar-check"></i> Pelatihan Kepemimpinan</li>
                            <li><i class="fas fa-calendar-check"></i> Kegiatan Bakti Sosial</li>
                            <li><i class="fas fa-calendar-check"></i> Lomba Karya Tulis Ilmiah</li>
                            <li><i class="fas fa-calendar-check"></i> Kegiatan Keagamaan</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-trophy"></i> Prestasi HMTE
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-award"></i> Juara 1 Lomba Debat Teknik Nasional 2023</li>
                            <li><i class="fas fa-award"></i> Juara 2 Pekan Ilmiah Mahasiswa Nasional 2022</li>
                            <li><i class="fas fa-award"></i> Juara 3 Lomba Kreativitas Mahasiswa 2022</li>
                            <li><i class="fas fa-award"></i> Penghargaan Organisasi Teraktif 2021</li>
                            <li><i class="fas fa-award"></i> Juara 1 Kepengurusan Terbaik UNISBA 2021</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Pengabdian Masyarakat Section -->
        <section id="pengabdian" class="section-container">
            <h2 class="section-title">Pengabdian Masyarakat</h2>
            
            <!-- Foto Pengabdian -->
            <h3 class="section-subtitle">Dokumentasi Pengabdian kepada Masyarakat</h3>
            <div class="photo-gallery">
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1469571486292-0ba58a3f068b?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Pemasangan Listrik Tenaga Surya">
                    <div class="photo-caption">Pemasangan Listrik Tenaga Surya di Desa Terpencil</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Pelatihan Elektronika">
                    <div class="photo-caption">Pelatihan Perbaikan Peralatan Elektronika</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Penyuluhan Hemat Energi">
                    <div class="photo-caption">Penyuluhan Penghematan Energi Listrik</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1518709268805-4e9042af2176?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Edukasi Energi Terbarukan">
                    <div class="photo-caption">Edukasi Pemanfaatan Energi Terbarukan</div>
                </div>
            </div>
            
            <!-- Informasi Pengabdian -->
            <h3 class="section-subtitle" style="margin-top: 3rem;">Program Pengabdian</h3>
            <div class="content-grid">
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-hands-helping"></i> Program Pengabdian
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-bolt"></i> Pemasangan Listrik Tenaga Surya di Desa Terpencil</li>
                            <li><i class="fas fa-tools"></i> Pelatihan Perbaikan Peralatan Elektronika Rumah Tangga</li>
                            <li><i class="fas fa-lightbulb"></i> Penyuluhan Penghematan Energi Listrik</li>
                            <li><i class="fas fa-solar-panel"></i> Edukasi Pemanfaatan Energi Terbarukan</li>
                            <li><i class="fas fa-wifi"></i> Pemasangan Jaringan Internet di Sekolah Pedesaan</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-map-marked-alt"></i> Lokasi Pengabdian
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-map-pin"></i> Desa Sumberagung, Blitar (2023)</li>
                            <li><i class="fas fa-map-pin"></i> Desa Kalipucung, Tulungagung (2022)</li>
                            <li><i class="fas fa-map-pin"></i> Desa Panggungrejo, Blitar (2021)</li>
                            <li><i class="fas fa-map-pin"></i> Desa Srimulyo, Kediri (2020)</li>
                            <li><i class="fas fa-map-pin"></i> Desa Sidorejo, Blitar (2019)</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Seminar & Workshop Section -->
        <section id="seminar" class="section-container">
            <h2 class="section-title">Seminar & Workshop</h2>
            
            <!-- Foto Seminar -->
            <h3 class="section-subtitle">Dokumentasi Seminar & Workshop</h3>
            <div class="photo-gallery">
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1540575467063-178a50c2df87?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Seminar Nasional">
                    <div class="photo-caption">Seminar Nasional Teknologi 5G 2023</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1545235617-9465d2a55698?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Workshop IoT">
                    <div class="photo-caption">Workshop Internet of Things (IoT)</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1515187029135-18ee286d815b?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Guest Lecture">
                    <div class="photo-caption">Guest Lecture dari PT. PLN</div>
                </div>
                <div class="photo-item">
                    <img src="https://images.unsplash.com/photo-1559136555-9303baea8ebd?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Workshop Embedded System">
                    <div class="photo-caption">Workshop Embedded System 2023</div>
                </div>
            </div>
            
            <!-- Jadwal Seminar -->
            <h3 class="section-subtitle" style="margin-top: 3rem;">Jadwal Seminar & Workshop</h3>
            <div class="content-grid">
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-chalkboard-teacher"></i> Seminar Nasional
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-calendar-day"></i> 15 Maret 2024: Seminar "Teknologi 5G dan Implementasinya"</li>
                            <li><i class="fas fa-calendar-day"></i> 10 Mei 2024: Seminar "Energi Terbarukan untuk Indonesia"</li>
                            <li><i class="fas fa-calendar-day"></i> 5 Juli 2024: Seminar "IoT untuk Smart City"</li>
                            <li><i class="fas fa-calendar-day"></i> 20 September 2024: Seminar "Artificial Intelligence di Era Digital"</li>
                            <li><i class="fas fa-calendar-day"></i> 15 November 2024: Seminar "Cybersecurity di Indonesia"</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-header">
                        <i class="fas fa-laptop-code"></i> Workshop
                    </div>
                    <div class="card-body">
                        <ul class="card-list">
                            <li><i class="fas fa-calendar-day"></i> 22 Februari 2024: Workshop Pemrograman Python</li>
                            <li><i class="fas fa-calendar-day"></i> 18 April 2024: Workshop Internet of Things (IoT)</li>
                            <li><i class="fas fa-calendar-day"></i> 13 Juni 2024: Workshop Robotika untuk Pemula</li>
                            <li><i class="fas fa-calendar-day"></i> 8 Agustus 2024: Workshop Embedded System</li>
                            <li><i class="fas fa-calendar-day"></i> 10 Oktober 2024: Workshop PCB Design</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>Program Studi Teknik Elektro</h3>
                <p>Fakultas Teknik<br>Universitas Islam Balitar (UNISBA) Blitar<br>Jl. Majapahit No. 4, Blitar, Jawa Timur 66137</p>
            </div>
            <div class="footer-section">
                <h3>Tautan Cepat</h3>
                <ul class="footer-links">
                    <li><a href="#dashboard">Dashboard</a></li>
                    <li><a href="#sdm">Data Dosen & Mahasiswa</a></li>
                    <li><a href="#info">Info Akademik</a></li>
                    <li><a href="#file">File & Dokumen</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Layanan</h3>
                <ul class="footer-links">
                    <li><a href="#">Cetak Kartu Ujian</a></li>
                    <li><a href="#">Pengajuan Surat</a></li>
                    <li><a href="#">Pendaftaran Seminar</a></li>
                    <li><a href="#">Informasi Beasiswa</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Kontak Kami</h3>
                <p>Email: teknikelektro@unisba-blitar.ac.id<br>Telepon: (0342) 801-165<br>WhatsApp: +62 812-3456-7890</p>
                <div class="social-links">
                    <a href="#" class="social-link"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="social-link"><i class="fab fa-facebook"></i></a>
                    <a href="#" class="social-link"><i class="fab fa-twitter"></i></a>
                    <a href="#" class="social-link"><i class="fab fa-youtube"></i></a>
                </div>
            </div>
        </div>
        <div class="copyright">
            <p>&copy; 2024 Program Studi Teknik Elektro UNISBA Blitar. Semua Hak Dilindungi.</p>
        </div>
    </footer>

    <script>
        // Navigation Menu Toggle
        const hamburgerBtn = document.getElementById('hamburgerBtn');
        const navOverlay = document.getElementById('navOverlay');
        const navMenu = document.getElementById('navMenu');
        const closeMenu = document.getElementById('closeMenu');
        const navLinks = document.querySelectorAll('.nav-link');

        // Open navigation menu
        hamburgerBtn.addEventListener('click', () => {
            navOverlay.classList.add('active');
            navMenu.classList.add('active');
        });

        // Close navigation menu
        closeMenu.addEventListener('click', closeNavigation);
        navOverlay.addEventListener('click', closeNavigation);

        function closeNavigation() {
            navOverlay.classList.remove('active');
            navMenu.classList.remove('active');
        }

        // Handle navigation links click
        navLinks.forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const targetId = link.getAttribute('href');
                
                // Close navigation menu
                closeNavigation();
                
                // Remove active class from all links
                navLinks.forEach(l => l.classList.remove('active'));
                
                // Add active class to clicked link
                link.classList.add('active');
                
                // Hide all sections
                document.querySelectorAll('.section-container').forEach(section => {
                    section.classList.remove('active');
                });
                
                // Show target section
                document.querySelector(targetId).classList.add('active');
                
                // If target is dashboard, scroll to top
                if (targetId === '#dashboard') {
                    window.scrollTo({ top: 0, behavior: 'smooth' });
                } else {
                    // Scroll to section with offset for header
                    const sectionTop = document.querySelector(targetId).offsetTop - 100;
                    window.scrollTo({ top: sectionTop, behavior: 'smooth' });
                }
            });
        });

        // Carousel Functionality
        const carousel = document.getElementById('carousel');
        const carouselPrev = document.getElementById('carouselPrev');
        const carouselNext = document.getElementById('carouselNext');
        const carouselDots = document.getElementById('carouselDots');
        let currentSlide = 0;
        const totalSlides = 3;

        // Create dots
        for (let i = 0; i < totalSlides; i++) {
            const dot = document.createElement('button');
            dot.classList.add('carousel-dot');
            if (i === 0) dot.classList.add('active');
            dot.addEventListener('click', () => goToSlide(i));
            carouselDots.appendChild(dot);
        }

        // Update carousel position
        function updateCarousel() {
            carousel.style.transform = `translateX(-${currentSlide * 100}%)`;
            
            // Update dots
            document.querySelectorAll('.carousel-dot').forEach((dot, index) => {
                dot.classList.toggle('active', index === currentSlide);
            });
        }

        // Go to specific slide
        function goToSlide(slideIndex) {
            currentSlide = slideIndex;
            updateCarousel();
        }

        // Previous slide
        carouselPrev.addEventListener('click', () => {
            currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
            updateCarousel();
        });

        // Next slide
        carouselNext.addEventListener('click', () => {
            currentSlide = (currentSlide + 1) % totalSlides;
            updateCarousel();
        });

        // Auto slide every 5 seconds
        setInterval(() => {
            currentSlide = (currentSlide + 1) % totalSlides;
            updateCarousel();
        }, 5000);

        // Initialize carousel
        updateCarousel();

        // Smooth scroll for dashboard buttons
        document.querySelectorAll('.dashboard-buttons a').forEach(button => {
            button.addEventListener('click', (e) => {
                if (button.getAttribute('href').startsWith('#')) {
                    e.preventDefault();
                    const targetId = button.getAttribute('href');
                    
                    // Hide all sections
                    document.querySelectorAll('.section-container').forEach(section => {
                        section.classList.remove('active');
                    });
                    
                    // Show target section
                    document.querySelector(targetId).classList.add('active');
                    
                    // Update navigation links
                    navLinks.forEach(link => {
                        link.classList.remove('active');
                        if (link.getAttribute('href') === targetId) {
                            link.classList.add('active');
                        }
                    });
                    
                    // Scroll to section with offset for header
                    const sectionTop = document.querySelector(targetId).offsetTop - 100;
                    window.scrollTo({ top: sectionTop, behavior: 'smooth' });
                }
            });
        });

        // Highlight current section based on scroll position
        window.addEventListener('scroll', () => {
            const sections = document.querySelectorAll('.section-container');
            const scrollPosition = window.scrollY + 150;
            
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.offsetHeight;
                const sectionId = section.getAttribute('id');
                
                if (scrollPosition >= sectionTop && scrollPosition < sectionTop + sectionHeight) {
                    // Update navigation links
                    navLinks.forEach(link => {
                        link.classList.remove('active');
                        if (link.getAttribute('href') === `#${sectionId}`) {
                            link.classList.add('active');
                        }
                    });
                }
            });
        });
    </script>
</body>
</html>
