
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>فخامة المنزل | أثاث منزلي بجودة عالمية</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #8B7355;
            --primary-dark: #6B5A45;
            --secondary: #D4C4A8;
            --accent: #C9A96E;
            --dark: #2C2416;
            --light: #FAF8F5;
            --white: #FFFFFF;
            --gray: #8A8A8A;
            --light-gray: #F0EDE8;
            --shadow: 0 4px 20px rgba(44, 36, 22, 0.08);
            --shadow-lg: 0 10px 40px rgba(44, 36, 22, 0.12);
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Cairo', sans-serif;
            background: var(--light);
            color: var(--dark);
            line-height: 1.7;
            overflow-x: hidden;
        }
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--light); }
        ::-webkit-scrollbar-thumb { background: var(--primary); border-radius: 4px; }
        
        /* Header */
        .header {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            background: rgba(250, 248, 245, 0.95);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid rgba(139, 115, 85, 0.1);
            transition: var(--transition);
        }
        .header.scrolled { box-shadow: var(--shadow); }
        .header-inner {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 30px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            height: 80px;
        }
        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
        }
        .logo-icon {
            width: 45px;
            height: 45px;
            background: var(--primary);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            font-size: 20px;
        }
        .logo-text {
            font-size: 24px;
            font-weight: 800;
            color: var(--dark);
        }
        .logo-text span { color: var(--primary); }
        .nav-links {
            display: flex;
            gap: 35px;
            list-style: none;
        }
        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 600;
            font-size: 15px;
            position: relative;
            transition: var(--transition);
        }
        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            right: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: var(--transition);
        }
        .nav-links a:hover::after,
        .nav-links a.active::after { width: 100%; }
        .nav-links a:hover { color: var(--primary); }
        .header-actions {
            display: flex;
            align-items: center;
            gap: 20px;
        }
        .icon-btn {
            width: 42px;
            height: 42px;
            border-radius: 50%;
            border: none;
            background: var(--light-gray);
            color: var(--dark);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 16px;
            transition: var(--transition);
            position: relative;
        }
        .icon-btn:hover {
            background: var(--primary);
            color: var(--white);
            transform: translateY(-2px);
        }
        .cart-count {
            position: absolute;
            top: -5px;
            right: -5px;
            width: 20px;
            height: 20px;
            background: var(--accent);
            color: var(--white);
            border-radius: 50%;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 24px;
            color: var(--dark);
            cursor: pointer;
        }

        /* Hero */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 120px 30px 60px;
            background: linear-gradient(135deg, var(--light) 0%, var(--secondary) 100%);
            position: relative;
            overflow: hidden;
        }
        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -20%;
            width: 800px;
            height: 800px;
            background: radial-gradient(circle, rgba(201, 169, 110, 0.15) 0%, transparent 70%);
            border-radius: 50%;
        }
        .hero-inner {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }
        .hero-content { position: relative; z-index: 1; }
        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: var(--white);
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 14px;
            font-weight: 600;
            color: var(--primary);
            margin-bottom: 25px;
            box-shadow: var(--shadow);
        }
        .hero-title {
            font-size: 56px;
            font-weight: 800;
            line-height: 1.2;
            color: var(--dark);
            margin-bottom: 20px;
        }
        .hero-title span {
            color: var(--primary);
            position: relative;
        }
        .hero-title span::after {
            content: '';
            position: absolute;
            bottom: 5px;
            right: 0;
            width: 100%;
            height: 12px;
            background: rgba(201, 169, 110, 0.3);
            z-index: -1;
            border-radius: 4px;
        }
        .hero-desc {
            font-size: 18px;
            color: var(--gray);
            margin-bottom: 35px;
            max-width: 500px;
        }
        .hero-buttons { display: flex; gap: 15px; }
        .btn {
            padding: 14px 35px;
            border-radius: 12px;
            font-family: 'Cairo', sans-serif;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            transition: var(--transition);
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            border: none;
        }
        .btn-primary {
            background: var(--primary);
            color: var(--white);
            box-shadow: 0 4px 15px rgba(139, 115, 85, 0.3);
        }
        .btn-primary:hover {
            background: var(--primary-dark);
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(139, 115, 85, 0.4);
        }
        .btn-outline {
            background: transparent;
            color: var(--dark);
            border: 2px solid var(--dark);
        }
        .btn-outline:hover {
            background: var(--dark);
            color: var(--white);
        }
        .hero-stats {
            display: flex;
            gap: 40px;
            margin-top: 50px;
            padding-top: 30px;
            border-top: 1px solid rgba(139, 115, 85, 0.2);
        }
        .stat-item h3 {
            font-size: 32px;
            font-weight: 800;
            color: var(--primary);
        }
        .stat-item p {
            font-size: 14px;
            color: var(--gray);
            font-weight: 600;
        }
        .hero-image { position: relative; }
        .hero-image img {
            width: 100%;
            border-radius: 24px;
            box-shadow: var(--shadow-lg);
        }
        .floating-card {
            position: absolute;
            background: var(--white);
            padding: 15px 20px;
            border-radius: 16px;
            box-shadow: var(--shadow-lg);
            display: flex;
            align-items: center;
            gap: 12px;
            animation: float 3s ease-in-out infinite;
        }
        .floating-card.card-1 {
            top: 20%;
            left: -30px;
            animation-delay: 0s;
        }
        .floating-card.card-2 {
            bottom: 15%;
            right: -20px;
            animation-delay: 1.5s;
        }
        .floating-card img {
            width: 50px;
            height: 50px;
            border-radius: 10px;
            object-fit: cover;
        }
        .floating-card-info h4 { font-size: 14px; font-weight: 700; }
        .floating-card-info p { font-size: 13px; color: var(--gray); }
        .floating-card-info .price {
            color: var(--primary);
            font-weight: 700;
            font-size: 15px;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        /* Categories */
        .categories {
            padding: 100px 30px;
            background: var(--white);
        }
        .section-header {
            text-align: center;
            max-width: 600px;
            margin: 0 auto 60px;
        }
        .section-label {
            display: inline-block;
            background: rgba(139, 115, 85, 0.1);
            color: var(--primary);
            padding: 6px 20px;
            border-radius: 50px;
            font-size: 13px;
            font-weight: 700;
            margin-bottom: 15px;
        }
        .section-title {
            font-size: 40px;
            font-weight: 800;
            color: var(--dark);
            margin-bottom: 15px;
        }
        .section-desc {
            color: var(--gray);
            font-size: 16px;
        }
        .categories-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 25px;
        }
        .category-card {
            position: relative;
            border-radius: 20px;
            overflow: hidden;
            cursor: pointer;
            height: 280px;
            transition: var(--transition);
        }
        .category-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-lg);
        }
        .category-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }
        .category-card:hover img { transform: scale(1.1); }
        .category-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            padding: 30px 20px 20px;
            background: linear-gradient(transparent, rgba(44, 36, 22, 0.8));
            color: var(--white);
        }
        .category-overlay h3 {
            font-size: 20px;
            font-weight: 700;
            margin-bottom: 5px;
        }
        .category-overlay p { font-size: 13px; opacity: 0.8; }
        .category-overlay .arrow {
            position: absolute;
            top: 20px;
            left: 20px;
            width: 40px;
            height: 40px;
            background: var(--white);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--dark);
            transform: translateX(-60px);
            transition: var(--transition);
        }
        .category-card:hover .arrow { transform: translateX(0); }

        /* Products */
        .products {
            padding: 100px 30px;
            background: var(--light);
        }
        .products-header {
            max-width: 1400px;
            margin: 0 auto 50px;
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
        }
        .filter-tabs { display: flex; gap: 10px; }
        .filter-tab {
            padding: 10px 25px;
            border-radius: 50px;
            border: 2px solid var(--light-gray);
            background: var(--white);
            font-family: 'Cairo', sans-serif;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            color: var(--dark);
        }
        .filter-tab.active,
        .filter-tab:hover {
            background: var(--primary);
            color: var(--white);
            border-color: var(--primary);
        }
        .products-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 25px;
        }
        .product-card {
            background: var(--white);
            border-radius: 20px;
            overflow: hidden;
            transition: var(--transition);
            position: relative;
        }
        .product-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-lg);
        }
        .product-badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: var(--accent);
            color: var(--white);
            padding: 5px 12px;
            border-radius: 8px;
            font-size: 12px;
            font-weight: 700;
            z-index: 2;
        }
        .product-image {
            position: relative;
            height: 280px;
            overflow: hidden;
            background: var(--light-gray);
        }
        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }
        .product-card:hover .product-image img { transform: scale(1.08); }
        .product-actions {
            position: absolute;
            bottom: 15px;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            display: flex;
            gap: 10px;
            opacity: 0;
            transition: var(--transition);
        }
        .product-card:hover .product-actions {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }
        .action-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: none;
            background: var(--white);
            color: var(--dark);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 14px;
            transition: var(--transition);
            box-shadow: var(--shadow);
        }
        .action-btn:hover {
            background: var(--primary);
            color: var(--white);
        }
        .product-info { padding: 20px; }
        .product-category {
            font-size: 12px;
            color: var(--primary);
            font-weight: 700;
            margin-bottom: 5px;
        }
        .product-name {
            font-size: 17px;
            font-weight: 700;
            color: var(--dark);
            margin-bottom: 8px;
        }
        .product-rating {
            display: flex;
            align-items: center;
            gap: 5px;
            margin-bottom: 12px;
        }
        .stars { color: #FFB800; font-size: 13px; }
        .rating-count { font-size: 13px; color: var(--gray); }
        .product-price {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .current-price {
            font-size: 22px;
            font-weight: 800;
            color: var(--primary);
        }
        .old-price {
            font-size: 15px;
            color: var(--gray);
            text-decoration: line-through;
        }

        /* Why Us */
        .why-us {
            padding: 100px 30px;
            background: var(--white);
        }
        .why-us-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
        }
        .why-card {
            text-align: center;
            padding: 40px 25px;
            border-radius: 20px;
            background: var(--light);
            transition: var(--transition);
        }
        .why-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow);
        }
        .why-icon {
            width: 70px;
            height: 70px;
            background: var(--primary);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            color: var(--white);
            font-size: 28px;
        }
        .why-card h3 {
            font-size: 20px;
            font-weight: 700;
            margin-bottom: 10px;
        }
        .why-card p {
            font-size: 14px;
            color: var(--gray);
        }

        /* Testimonials */
        .testimonials {
            padding: 100px 30px;
            background: linear-gradient(135deg, var(--dark) 0%, var(--primary-dark) 100%);
            color: var(--white);
        }
        .testimonials .section-label {
            background: rgba(255, 255, 255, 0.1);
            color: var(--secondary);
        }
        .testimonials .section-title { color: var(--white); }
        .testimonials .section-desc { color: rgba(255, 255, 255, 0.7); }
        .testimonials-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }
        .testimonial-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 35px;
            transition: var(--transition);
        }
        .testimonial-card:hover {
            background: rgba(255, 255, 255, 0.1);
            transform: translateY(-5px);
        }
        .testimonial-stars {
            color: #FFB800;
            font-size: 16px;
            margin-bottom: 15px;
        }
        .testimonial-text {
            font-size: 15px;
            line-height: 1.8;
            margin-bottom: 25px;
            opacity: 0.9;
        }
        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        .testimonial-author img {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            object-fit: cover;
            border: 2px solid var(--accent);
        }
        .author-info h4 { font-size: 16px; font-weight: 700; }
        .author-info p { font-size: 13px; opacity: 0.7; }

        /* Newsletter */
        .newsletter {
            padding: 80px 30px;
            background: var(--light);
        }
        .newsletter-inner {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
            background: var(--white);
            padding: 60px;
            border-radius: 30px;
            box-shadow: var(--shad
