<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>InfoCuaca Indonesia - Prakiraan Terkini</title>
    
    <!-- Bootstrap 5 CSS CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Bootstrap Icons CDN -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css">
    
    <!-- Google Fonts (Poppins) untuk tampilan modern -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --primary-gradient: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            --warm-gradient: linear-gradient(135deg, #f6d365 0%, #fda085 100%);
            --night-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --card-shadow: 0 10px 20px rgba(0,0,0,0.08);
            --hover-shadow: 0 15px 30px rgba(0,0,0,0.15);
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: #f4f7f6;
            color: #333;
        }

        /* Navbar Styles */
        .navbar {
            background-color: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            padding: 1rem 0;
        }
        .navbar-brand {
            font-weight: 700;
            color: #0056b3 !important;
            font-size: 1.5rem;
        }
        .nav-link {
            font-weight: 500;
            color: #555;
            margin-left: 1rem;
            transition: color 0.3s;
        }
        .nav-link:hover, .nav-link.active {
            color: #0056b3;
        }

        /* Hero Section */
        .hero-section {
            background: var(--primary-gradient);
            color: white;
            padding: 80px 0;
            border-radius: 0 0 50px 50px;
            margin-bottom: 3rem;
            position: relative;
            overflow: hidden;
        }
        
        .hero-section::before {
            content: '';
            position: absolute;
            top: -50px;
            right: -50px;
            width: 300px;
            height: 300px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
        }

        .hero-title {
            font-weight: 700;
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        /* Search Box Customization */
        .search-box {
            background: white;
            border-radius: 50px;
            padding: 5px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            max-width: 500px;
            margin: 0 auto;
        }
        .search-input {
            border: none;
            outline: none;
            padding: 10px 20px;
            width: 100%;
            border-radius: 50px;
        }
        .search-btn {
            background: #0056b3;
            color: white;
            border: none;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: background 0.3s;
        }
        .search-btn:hover {
            background: #004494;
        }

        /* Weather Cards */
        .weather-card {
            background: white;
            border-radius: 20px;
            border: none;
            box-shadow: var(--card-shadow);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            overflow: hidden;
            margin-bottom: 2rem;
            position: relative;
        }

        .weather-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--hover-shadow);
        }

        .card-header-custom {
            padding: 1.5rem;
            border-bottom: 1px solid #eee;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .city-name {
            font-size: 1.25rem;
            font-weight: 600;
            margin: 0;
        }

        .date-text {
            font-size: 0.85rem;
            color: #888;
        }

        .card-body-custom {
            padding: 2rem;
            text-align: center;
        }

        .weather-icon-lg {
            font-size: 4rem;
            margin-bottom: 1rem;
            display: inline-block;
        }

        .temperature {
            font-size: 3.5rem;
            font-weight: 700;
            line-height: 1;
            margin-bottom: 0.5rem;
        }

        .weather-desc {
            font-size: 1.1rem;
            color: #666;
            text-transform: capitalize;
            font-weight: 500;
        }

        .weather-details {
            display: flex;
            justify-content: space-around;
            padding: 1rem 0;
            background: #f8f9fa;
            border-top: 1px solid #eee;
        }

        .detail-item {
            text-align: center;
            font-size: 0.9rem;
            color: #555;
        }
        .detail-item i {
            color: #0056b3;
            margin-right: 5px;
        }

        /* Section Titles */
        .section-title {
            font-weight: 700;
            margin-bottom: 2rem;
            position: relative;
            display: inline-block;
        }
        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 50px;
            height: 4px;
            background: #0056b3;
            border-radius: 2px;
        }

        /* Map Placeholder */
        .map-container {
            background: #e9ecef;
            border-radius: 20px;
            height: 300px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            background-image: url('https://picsum.photos/seed/indonesia-map/1200/400?blur=2');
            background-size: cover;
            background-position: center;
        }
        .map-overlay {
            background: rgba(255, 255, 255, 0.9);
            padding: 1rem 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        /* News/Alerts Section */
        .news-item {
            display: flex;
            gap: 15px;
            margin-bottom: 1.5rem;
            padding-bottom: 1.5rem;
            border-bottom: 1px solid #eee;
        }
        .news-date {
            min-width: 60px;
            text-align: center;
        }
        .news-day { font-size: 1.5rem; font-weight: 700; line-height: 1; }
        .news-month { font-size: 0.8rem; color: #888; text-transform: uppercase; }
        
        .alert-badge {
            font-size: 0.7rem;
            padding: 4px 8px;
            border-radius: 4px;
            margin-bottom: 5px;
            display: inline-block;
        }

        /* Footer */
        footer {
            background: #2c3e50;
            color: white;
            padding: 3rem 0;
            margin-top: 4rem;
        }
        footer a {
            color: #bdc3c7;
            text-decoration: none;
        }
        footer a:hover { color: white; }

        /* Utilities */
        .text-blue { color: #4facfe; }
        .text-orange { color: #fda085; }
        
        /* Animation */
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
            100% { transform: translateY(0px); }
        }
        .animate-float {
            animation: float 4s ease-in-out infinite;
        }

        /* Responsive Tweaks */
        @media (max-width: 768px) {
            .hero-title { font-size: 1.8rem; }
            .hero-section { padding: 40px 0; }
            .weather-card { margin-bottom: 1.5rem; }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav class="navbar navbar-expand-lg fixed-top">
        <div class="container">
            <a class="navbar-brand" href="#">
                <i class="bi bi-cloud-sun-fill me-2"></i>InfoCuaca
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse justify-content-end" id="navbarNav">
                <ul class="navbar-nav align-items-center">
                    <li class="nav-item">
                        <a class="nav-link active" href="#">Beranda</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#kota-kota">Kota Besar</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#peta">Peta Interaktif</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#berita">Berita & Peringatan</a>
                    </li>
                    <li class="nav-item ms-lg-3">
                        <a href="#" class="btn btn-primary rounded-pill px-4">Download App</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="hero-section mt-5 pt-5 text-center">
        <div class="container position-relative z-1">
            <div class="row justify-content-center">
                <div class="col-lg-8">
                    <h1 class="hero-title animate-float">Cek Prakiraan Cuaca <br>Indonesia Hari Ini</h1>
                    <p class="lead mb-4 opacity-75">Dapatkan informasi terkini mengenai suhu, kelembaban, dan potensi hujan di seluruh wilayah Indonesia.</p>
                    
                    <div class="search-box d-flex">
                        <input type="text" class="search-input" placeholder="Cari nama kota atau provinsi...">
                        <button class="search-btn">
                            <i class="bi bi-search"></i>
                        </button>
                    </div>
                    
                    <div class="mt-4 d-flex justify-content-center gap-4 text-white-50 small">
                        <span><i class="bi bi-thermometer-half me-1"></i> Rata-rata: 29°C</span>
                        <span><i class="bi bi-moisture me-1"></i> Kelembaban: 75%</span>
                        <span><i class="bi bi-wind me-1"></i> Angin: 10 km/h</span>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <main class="container">
        
        <!-- Section: Cuaca Kota Besar -->
        <section id="kota-kota" class="mb-5">
            <div class="text-center mb-5">
                <h2 class="section-title">Cuaca Kota Utama</h2>
                <p class="text-muted">Update real-time untuk pusat bisnis dan pariwisata.</p>
            </div>

            <div class="row">
                <!-- Jakarta -->
                <div class="col-md-6 col-lg-4">
                    <div class="weather-card">
                        <div class="card-header-custom">
                            <div>
                                <h4 class="city-name">Jakarta</h4>
                                <span class="date-text">12:30 WIB</span>
                            </div>
                            <span class="badge bg-warning text-dark"><i class="bi bi-exclamation-triangle me-1"></i>Panas</span>
                        </div>
                        <div class="card-body-custom">
                            <div class="weather-icon-lg text-orange animate-float">
                                <i class="bi bi-sun-fill"></i>
                            </div>
                            <div class="temperature">34°</div>
                            <div class="weather-desc">Cerah Berawan</div>
                        </div>
                        <div class="weather-details">
                            <div class="detail-item">
                                <i class="bi bi-droplet-half"></i> 45%
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-wind"></i> 12 km/j
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-eye"></i> 10 km
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Surabaya -->
                <div class="col-md-6 col-lg-4">
                    <div class="weather-card">
                        <div class="card-header-custom">
                            <div>
                                <h4 class="city-name">Surabaya</h4>
                                <span class="date-text">12:30 WIB</span>
                            </div>
                        </div>
                        <div class="card-body-custom">
                            <div class="weather-icon-lg text-blue animate-float" style="animation-delay: 0.5s;">
                                <i class="bi bi-cloud-rain-heavy-fill"></i>
                            </div>
                            <div class="temperature">28°</div>
                            <div class="weather-desc">Hujan Ringan</div>
                        </div>
                        <div class="weather-details">
                            <div class="detail-item">
                                <i class="bi bi-droplet-half"></i> 85%
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-wind"></i> 18 km/j
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-eye"></i> 5 km
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Denpasar -->
                <div class="col-md-6 col-lg-4">
                    <div class="weather-card">
                        <div class="card-header-custom">
                            <div>
                                <h4 class="city-name">Denpasar</h4>
                                <span class="date-text">13:30 WITA</span>
                            </div>
                        </div>
                        <div class="card-body-custom">
                            <div class="weather-icon-lg text-orange animate-float" style="animation-delay: 1s;">
                                <i class="bi bi-sun-fill"></i>
                            </div>
                            <div class="temperature">32°</div>
                            <div class="weather-desc">Cerah</div>
                        </div>
                        <div class="weather-details">
                            <div class="detail-item">
                                <i class="bi bi-droplet-half"></i> 60%
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-wind"></i> 15 km/j
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-eye"></i> 10 km
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Medan -->
                <div class="col-md-6 col-lg-4">
                    <div class="weather-card">
                        <div class="card-header-custom">
                            <div>
                                <h4 class="city-name">Medan</h4>
                                <span class="date-text">12:30 WIB</span>
                            </div>
                        </div>
                        <div class="card-body-custom">
                            <div class="weather-icon-lg text-secondary animate-float">
                                <i class="bi bi-cloudy-fill"></i>
                            </div>
                            <div class="temperature">29°</div>
                            <div class="weather-desc">Berawan Tebal</div>
                        </div>
                        <div class="weather-details">
                            <div class="detail-item">
                                <i class="bi bi-droplet-half"></i> 80%
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-wind"></i> 5 km/j
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-eye"></i> 8 km
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Makassar -->
                <div class="col-md-6 col-lg-4">
                    <div class="weather-card">
                        <div class="card-header-custom">
                            <div>
                                <h4 class="city-name">Makassar</h4>
                                <span class="date-text">13:30 WITA</span>
                            </div>
                        </div>
                        <div class="card-body-custom">
                            <div class="weather-icon-lg text-primary animate-float" style="animation-delay: 0.5s;">
                                <i class="bi bi-cloud-lightning-rain-fill"></i>
                            </div>
                            <div class="temperature">27°</div>
                            <div class="weather-desc">Hujan Petir</div>
                        </div>
                        <div class="weather-details">
                            <div class="detail-item">
                                <i class="bi bi-droplet-half"></i> 90%
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-wind"></i> 25 km/j
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-eye"></i> 4 km
                            </div>
                        </div>
                    </div>
                </div>

                 <!-- Jayapura -->
                 <div class="col-md-6 col-lg-4">
                    <div class="weather-card">
                        <div class="card-header-custom">
                            <div>
                                <h4 class="city-name">Jayapura</h4>
                                <span class="date-text">14:30 WIT</span>
                            </div>
                        </div>
                        <div class="card-body-custom">
                            <div class="weather-icon-lg text-blue animate-float" style="animation-delay: 1.5s;">
                                <i class="bi bi-cloud-drizzle-fill"></i>
                            </div>
                            <div class="temperature">26°</div>
                            <div class="weather-desc">Gerimis</div>
                        </div>
                        <div class="weather-details">
                            <div class="detail-item">
                                <i class="bi bi-droplet-half"></i> 88%
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-wind"></i> 10 km/j
                            </div>
                            <div class="detail-item">
                                <i class="bi bi-eye"></i> 7 km
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section: Map & Info -->
        <section id="peta" class="mb-5 py-5">
            <div class="row align-items-center">
                <div class="col-lg-5 mb-4 mb-lg-0">
                    <h2 class="fw-bold mb-3">Pola Cuaca Nasional</h2>
                    <p class="text-muted mb-4">
                        Saat ini, Indonesia mengalami transisi musim. Wilayah barat (Sumatera, Jawa bagian barat) diprediksi akan mengalami hujan dengan intensitas sedang hingga lebat di sore hari, sedangkan wilayah timur cenderung lebih kering dan berangin kencang.
                    </p>
                    <ul class="list-unstyled">
                        <li class="mb-3 d-flex align-items-start">
                            <i class="bi bi-check-circle-fill text-primary me-2 mt-1"></i>
                            <div>
                                <strong>Awas Banjir:</strong> Potensi genangan air di Jakarta dan sekitarnya.
                            </div>
                        </li>
                        <li class="mb-3 d-flex align-items-start">
                            <i class="bi bi-check-circle-fill text-primary me-2 mt-1"></i>
                            <div>
                                <strong>Gelombang Tinggi:</strong> Perairan Selatan Jawa dan Laut Sulawesi.
                            </div>
                        </li>
                        <li class="mb-3 d-flex align-items-start">
                            <i class="bi bi-check-circle-fill text-primary me-2 mt-1"></i>
                            <div>
                                <strong>Angin Kencang:</strong> Wilayah Nusa Tenggara.
                            </div>
                        </li>
                    </ul>
                </div>
                <div class="col-lg-7">
                    <div class="map-container shadow-sm rounded-4">
                        <div class="map-overlay text-center">
                            <h4 class="mb-2"><i class="bi bi-map me-2"></i>Peta Satelit Interaktif</h4>
                            <p class="mb-0 text-muted small">Klik untuk melihat radar cuaca secara detail</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section: News -->
        <section id="berita" class="mb-5 pb-5">
            <h2 class="text-center mb-5 section-title">Info & Peringatan Dini</h2>
            <div class="row justify-content-center">
                <div class="col-lg-8">
                    
                    <div class="news-item">
                        <div class="news-date">
                            <div class="news-day text-primary">24</div>
                            <div class="news-month">OKT</div>
                        </div>
                        <div class="news-content">
                            <span class="alert-badge bg-danger text-white">Peringatan Dini</span>
                            <h5 class="fw-bold mb-1">Potensi Hujan Lebat disertai Petir di Jabodetabek</h5>
                            <p class="text-muted small mb-0">BMKG memprediksi hujan akan turun mulai pukul 15.00 WIB. Warga dihimbau waspada terhadap banjir dan pohon tumbang.</p>
                        </div>
                    </div>

                    <div class="news-item">
                        <div class="news-date">
                            <div class="news-day text-primary">23</div>
                            <div class="news-month">OKT</div>
                        </div>
                        <div class="news-content">
                            <span class="alert-badge bg-warning text-dark">Info Cuaca</span>
                            <h5 class="fw-bold mb-1">Suhu Udara Meningkat di Wilayah Pesisir Bali</h5>
                            <p class="text-muted small mb-0">Suhu rata-rata mencapai 34°C dengan indeks UV kategori sangat tinggi. Disarankan menggunakan tabir surya jika beraktivitas di luar ruangan.</p>
                        </div>
                    </div>

                    <div class="news-item border-0 mb-0 pb-0">
                        <div class="news-date">
                            <div class="news-day text-primary">22</div>
                            <div class="news-month">OKT</div>
                        </div>
                        <div class="news-content">
                            <span class="alert-badge bg-info text-white">Maritim</span>
                            <h5 class="fw-bold mb-1">Gelombang Tinggi Capai 4 Meter di Perairan Selatan Jawa</h5>
                            <p class="text-muted small mb-0">Nelayan dan kapal berukuran kecil disarankan untuk tidak melaut sementara waktu demi keselamatan.</p>
                        </div>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="row">
                <div class="col-md-4 mb-4">
                    <h5 class="fw-bold mb-3"><i class="bi bi-cloud-sun-fill me-2"></i>InfoCuaca</h5>
                    <p class="small text-white-50">Platform informasi cuaca terpercaya untuk mendukung aktivitas harian masyarakat Indonesia. Data diperbarui setiap jam.</p>
                </div>
                <div class="col-md-2 mb-4">
                    <h6 class="fw-bold mb-3">Navigasi</h6>
                    <ul class="list-unstyled">
                        <li class="mb-2"><a href="#">Beranda</a></li>
                        <li class="mb-2"><a href="#">Peta Cuaca</a></li>
                        <li class="mb-2"><a href="#">Berita</a></li>
                        <li class="mb-2"><a href="#">Tentang Kami</a></li>
                    </ul>
                </div>
                <div class="col-md-2 mb-4">
                    <h6 class="fw-bold mb-3">Kota Populer</h6>
                    <ul class="list-unstyled">
                        <li class="mb-2"><a href="#">Jakarta</a></li>
                        <li class="mb-2"><a href="#">Surabaya</a></li>
                        <li class="mb-2"><a href="#">Bandung</a></li>
                        <li class="mb-2"><a href="#">Medan</a></li>
                    </ul>
                </div>
                <div class="col-md-4 mb-4">
                    <h6 class="fw-bold mb-3">Berlangganan</h6>
                    <p class="small text-white-50 mb-3">Dapatkan notifikasi peringatan dini cuaca buruk via email.</p>
                    <div class="input-group mb-3">
                        <input type="email" class="form-control" placeholder="Email Anda" aria-label="Email">
                        <button class="btn btn-primary" type="button">Subscribe</button>
                    </div>
                </div>
            </div>
            <hr class="border-secondary">
            <div class="text-center small text-white-50">
                &copy; 2023 InfoCuaca Indonesia. All Rights Reserved. Design for Demo Purpose.
            </div>
        </div>
    </footer>

    <!-- Bootstrap 5 JS Bundle (includes Popper) -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>

    <!-- Simple Interaction Script (Optional for Demo) -->
    <script>
        // Contoh interaksi sederhana untuk tombol pencarian
        document.querySelector('.search-btn').addEventListener('click', function() {
            const input = document.querySelector('.search-input');
            if(input.value.trim() !== "") {
                // Disini biasanya akan memanggil API
                alert('Mencari cuaca untuk: ' + input.value);
            } else {
                alert('Silakan masukkan nama kota.');
            }
        });

        // Efek navbar berubah warna saat scroll
        window.addEventListener('scroll', function() {
            const navbar = document.querySelector('.navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('shadow-sm');
                navbar.style.background = 'rgba(255, 255, 255, 0.98)';
            } else {
                navbar.classList.remove('shadow-sm');
                navbar.style.background = 'rgba(255, 255, 255, 0.95)';
            }
        });
    </script>
</body>
</html>
