# Kiraa-store
Jual beli barang online melalui link mart
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kira Store | Premium Shopping</title>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #6366f1; /* Indigo vibrant */
            --secondary: #a855f7; /* Purple */
            --dark: #0f172a;
            --light: #f8fafc;
            --text: #334155;
            --whatsapp: #25d366;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #ffffff;
            color: var(--text);
            overflow-x: hidden;
        }

        /* --- Header & Nav --- */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid rgba(0,0,0,0.05);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.2rem 8%;
        }

        .logo {
            font-size: 1.6rem;
            font-weight: 800;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: -1px;
        }

        .nav-links {
            list-style: none;
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 600;
            font-size: 0.9rem;
            transition: 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        /* --- Hero Section --- */
        .hero {
            padding: 10rem 8% 5rem 8%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: radial-gradient(circle at top right, #eef2ff, #ffffff);
            min-height: 90vh;
        }

        .hero-content {
            max-width: 600px;
        }

        .hero-content h1 {
            font-size: 4rem;
            font-weight: 800;
            color: var(--dark);
            line-height: 1.1;
            margin-bottom: 1.5rem;
        }

        .hero-content span {
            color: var(--primary);
        }

        .hero-content p {
            font-size: 1.1rem;
            margin-bottom: 2.5rem;
            color: #64748b;
            max-width: 500px;
        }

        /* --- WhatsApp Button --- */
        .btn-wa {
            display: inline-flex;
            align-items: center;
            padding: 1.1rem 2.2rem;
            background-color: var(--whatsapp);
            color: white;
            text-decoration: none;
            border-radius: 12px;
            font-weight: 700;
            font-size: 1rem;
            transition: all 0.3s ease;
            box-shadow: 0 10px 20px rgba(37, 211, 102, 0.2);
        }

        .btn-wa:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 30px rgba(37, 211, 102, 0.3);
            background-color: #1eb954;
        }

        /* --- Featured Products --- */
        .products {
            padding: 6rem 8%;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-header h2 {
            font-size: 2.5rem;
            color: var(--dark);
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2.5rem;
        }

        .card {
            background: white;
            border-radius: 24px;
            padding: 1rem;
            border: 1px solid #f1f5f9;
            transition: all 0.3s ease;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.05);
        }

        .img-placeholder {
            width: 100%;
            height: 250px;
            background: #f1f5f9;
            border-radius: 18px;
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            color: #94a3b8;
        }

        .card h3 {
            padding: 0 0.5rem;
            color: var(--dark);
            margin-bottom: 0.5rem;
        }

        .card p {
            padding: 0 0.5rem;
            color: #64748b;
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }

        .price {
            padding: 0 0.5rem 0.5rem;
            font-size: 1.25rem;
            font-weight: 800;
            color: var(--primary);
        }

        /* --- Footer --- */
        footer {
            padding: 4rem 8%;
            background: var(--dark);
            color: white;
            text-align: center;
        }

        footer p {
            opacity: 0.6;
            font-size: 0.9rem;
        }

        @media (max-width: 968px) {
            .hero { flex-direction: column; text-align: center; padding-top: 8rem; }
            .hero-content h1 { font-size: 3rem; }
            .nav-links { display: none; }
        }
    </style>
</head>
<body>

    <header>
        <nav>
            <div class="logo">KIRA STORE</div>
            <ul class="nav-links">
                <li><a href="#">New Arrivals</a></li>
                <li><a href="#">Best Seller</a></li>
                <li><a href="#">Categories</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero">
        <div class="hero-content">
            <h1>Elevate Your <span>Lifestyle</span> with Kira.</h1>
            <p>Temukan koleksi produk pilihan berkualitas tinggi yang dirancang untuk mendukung gaya hidup modern kamu.</p>
            <a href="https://wa.me/628979136069" class="btn-wa" target="_blank">
                Chat via WhatsApp
            </a>
        </div>
        <div class="hero-visual">
            <svg width="450" height="350" viewBox="0 0 450 350" fill="none" xmlns="http://www.w3.org/2000/svg">
                <rect width="450" height="350" rx="40" fill="url(#paint0_linear)"/>
                <defs>
                    <linearGradient id="paint0_linear" x1="0" y1="0" x2="450" y2="350" gradientUnits="userSpaceOnUse">
                        <stop stop-color="#6366f1"/>
                        <stop offset="1" stop-color="#a855f7"/>
                    </linearGradient>
                </defs>
                <text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle" fill="white" font-weight="bold" font-size="24">Kira Visuals</text>
            </svg>
        </div>
    </section>

    <section class="products">
        <div class="section-header">
            <h2>Koleksi Terbaru</h2>
        </div>
        <div class="grid">
            <div class="card">
                <div class="img-placeholder">Product Image</div>
                <h3>Premium Item One</h3>
                <p>Kualitas bahan terbaik dengan desain yang minimalis.</p>
                <p class="price">Rp 299.000</p>
            </div>
            <div class="card">
                <div class="img-placeholder">Product Image</div>
                <h3>Exclusive Series</h3>
                <p>Edisi terbatas untuk kamu yang ingin tampil beda.</p>
                <p class="price">Rp 450.000</p>
            </div>
            <div class="card">
                <div class="img-placeholder">Product Image</div>
                <h3>Essentials Pack</h3>
                <p>Kebutuhan harian dengan standar mutu tinggi.</p>
                <p class="price">Rp 125.000</p>
            </div>
        </div>
    </section>

    <footer>
        <h2 style="margin-bottom: 1rem;">KIRA STORE</h2>
        <p>&copy; 2026 Kira Store. High Quality Goods Only.</p>
    </footer>

</body>
</html>
