<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Veloria – Timeless Elegance, Refined for You</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&amp;family=Roboto:wght@300;400;500&amp;display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"/>

  <style>
    :root {
      --color-gold: #a67c52;
      --color-dark: #0f0f0f;
      --color-light: #fdfaf5;
      --color-gray: #777;
    }

    body.dark {
      --color-gold: #d4af37;
      --color-dark: #f5f0e8;
      --color-light: #121212;
      --color-gray: #aaa;
    }

    * { margin:0; padding:0; box-sizing:border-box; }
    body {
      font-family: 'Roboto', sans-serif;
      background: var(--color-light);
      color: var(--color-dark);
      line-height: 1.7;
      transition: background 0.4s, color 0.4s;
    }

    /* HEADER */
    header {
      position: fixed;
      top: 0; left: 0; right: 0;
      background: var(--color-light);
      box-shadow: 0 3px 15px rgba(0,0,0,0.08);
      z-index: 1000;
    }

    .top-bar {
      background: var(--color-dark);
      color: #fff;
      text-align: center;
      padding: 9px;
      font-size: 0.9rem;
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 18px 6%;
      max-width: 1450px;
      margin: 0 auto;
    }

    .logo {
      font-family: 'Playfair Display', serif;
      font-size: 2.5rem;
      font-weight: 700;
      color: var(--color-gold);
      text-decoration: none;
      letter-spacing: 1px;
    }

    .nav-links {
      display: flex;
      gap: 35px;
      list-style: none;
      position: relative;
    }

    .nav-links a {
      color: var(--color-dark);
      text-decoration: none;
      font-weight: 500;
      transition: color 0.3s;
    }

    .nav-links a:hover { color: var(--color-gold); }

    /* Dropdown */
    .dropdown {
      position: relative;
    }
    .dropdown-content {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      background: var(--color-light);
      box-shadow: 0 8px 25px rgba(0,0,0,0.1);
      border-radius: 8px;
      padding: 12px 0;
      min-width: 190px;
      z-index: 999;
    }
    .dropdown:hover .dropdown-content { display: block; }
    .dropdown-content a {
      display: block;
      padding: 10px 20px;
      color: var(--color-dark);
    }
    .dropdown-content a:hover { background: #f5f0e8; color: var(--color-gold); }

    .nav-right {
      display: flex;
      align-items: center;
      gap: 20px;
    }

    .cart-icon {
      font-size: 1.55rem;
      cursor: pointer;
      position: relative;
    }
    .cart-icon::after {
      content: "3";
      position: absolute;
      top: -8px; right: -10px;
      background: var(--color-gold);
      color: #000;
      font-size: 0.75rem;
      width: 18px; height: 18px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .dark-toggle {
      font-size: 1.4rem;
      cursor: pointer;
      background: none;
      border: none;
    }

    /* HERO */
    .hero {
      height: 92vh;
      min-height: 680px;
      background: linear-gradient(rgba(15,15,15,0.55), rgba(15,15,15,0.65)),
                  url('https://i.pinimg.com/1200x/93/25/a4/9325a49d049b2fe154b6ac59cd80e156.jpg') center/cover no-repeat;
      color: white;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      margin-top: 75px;
    }

    .hero-content h1 {
      font-family: 'Playfair Display', serif;
      font-size: 5.2rem;
      margin-bottom: 1rem;
    }
    .hero-content .slogan {
      font-size: 1.6rem;
      font-style: italic;
      margin-bottom: 2.5rem;
      opacity: 0.95;
    }

    .btn {
      display: inline-block;
      background: var(--color-gold);
      color: #000;
      padding: 16px 42px;
      text-decoration: none;
      font-weight: 600;
      border-radius: 50px;
      transition: all 0.4s;
    }
    .btn:hover {
      transform: translateY(-4px);
      box-shadow: 0 15px 35px rgba(166,124,82,0.4);
    }

    /* SECTIONS */
    .about, .products, .testimonial, .newsletter {
      padding: 100px 6%;
      max-width: 1450px;
      margin: 0 auto;
    }

    .section-title {
      text-align: center;
      font-family: 'Playfair Display', serif;
      font-size: 3rem;
      margin-bottom: 60px;
    }

    /* PRODUCTS */
    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 35px;
    }

    .product-card {
      background: var(--color-light);
      border-radius: 14px;
      overflow: hidden;
      box-shadow: 0 8px 30px rgba(0,0,0,0.07);
      transition: all 0.4s;
    }
    body.dark .product-card { background: #1e1e1e; }

    .product-card:hover {
      transform: translateY(-15px);
      box-shadow: 0 25px 50px rgba(0,0,0,0.15);
    }

    .product-img {
      width: 100%;
      height: 340px;
      object-fit: cover;
    }

    .product-info {
      padding: 24px;
      text-align: center;
    }
    .product-info h3 {
      font-family: 'Playfair Display', serif;
      font-size: 1.4rem;
      margin-bottom: 10px;
    }
    .price {
      color: var(--color-gold);
      font-size: 1.45rem;
      font-weight: 700;
    }

    /* TESTIMONIAL */
    .testimonial {
      background: #f8f1e9;
    }
    body.dark .testimonial { background: #1e1e1e; }

    .testimonial-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 40px;
    }

    .testimonial-card {
      background: white;
      padding: 35px;
      border-radius: 12px;
      box-shadow: 0 6px 20px rgba(0,0,0,0.05);
    }
    body.dark .testimonial-card { background: #2a2a2a; color: #ddd; }

    .testimonial-card p {
      font-style: italic;
      margin-bottom: 20px;
      font-size: 1.1rem;
    }

    /* NEWSLETTER */
    .newsletter {
      background: var(--color-dark);
      color: white;
      text-align: center;
    }

    .newsletter form {
      max-width: 480px;
      margin: 30px auto 0;
      display: flex;
      gap: 10px;
    }
    .newsletter input {
      flex: 1;
      padding: 16px;
      border: none;
      border-radius: 50px;
      font-size: 1rem;
    }
    .newsletter button {
      background: var(--color-gold);
      color: #000;
      border: none;
      padding: 16px 32px;
      border-radius: 50px;
      cursor: pointer;
      font-weight: 600;
    }

    /* FOOTER */
    footer {
      background: var(--color-dark);
      color: #ddd;
      padding: 80px 6% 40px;
      text-align: center;
    }
    footer .social a {
      color: var(--color-gold);
      margin: 0 15px;
      font-size: 1.6rem;
      transition: color 0.3s;
    }
    footer .social a:hover { color: #fff; }

    @media (max-width: 768px) {
      .hero-content h1 { font-size: 3.8rem; }
      .nav-links { gap: 20px; }
      .section-title { font-size: 2.4rem; }
    }
  </style>
</head>
<body>

  <!-- TOP BAR -->
  <div class="top-bar">
    Miễn phí vận chuyển toàn quốc cho đơn từ 1.500.000 VNĐ • Bảo hành trọn đời
  </div>

  <!-- HEADER -->
  <header>
    <nav>
      <a href="#home" class="logo">Veloria</a>

      <ul class="nav-links">
        <li><a href="#home">Trang chủ</a></li>
        <li class="dropdown">
          <a href="#">Danh mục ▼</a>
          <ul class="dropdown-content">
            <li><a href="#">Nhẫn</a></li>
            <li><a href="#">Dây chuyền</a></li>
            <li><a href="#">Bông tai</a></li>
            <li><a href="#">Lắc tay &amp; Vòng</a></li>
            <li><a href="#">Bộ sưu tập đặc biệt</a></li>
          </ul>
        </li>
        <li><a href="#about">Về chúng tôi</a></li>
        <li><a href="#products">Sản phẩm</a></li>
        <li><a href="#testimonial">Khách hàng nói gì</a></li>
      </ul>

      <div class="nav-right">
        <div class="cart-icon">🛍️</div>
        <button onclick="toggleDarkMode()" class="dark-toggle" title="Chuyển chế độ tối">
          <i class="fas fa-moon"></i>
        </button>
      </div>
    </nav>
  </header>

  <!-- HERO -->
  <section id="home" class="hero">
    <div class="hero-content">
      <h1>Veloria</h1>
      <p class="slogan">Timeless Elegance, Refined for You</p>
      <a href="#products" class="btn">Khám phá bộ sưu tập</a>
    </div>
  </section>

  <!-- ABOUT -->
  <section id="about" class="about">
    <h2 class="section-title">Về Veloria</h2>
    <p style="font-size:1.15rem; max-width:820px; margin:0 auto; color:var(--color-gray);">
      Veloria được sinh ra từ niềm đam mê với vẻ đẹp thuần khiết và tinh thần thủ công châu Âu. 
      Mỗi thiết kế là sự kết hợp hài hòa giữa nghệ thuật, chất liệu cao cấp và tư duy tối giản, 
      tạo nên những món trang sức mang giá trị vượt thời gian. 
      Veloria không chạy theo xu hướng – chúng tôi theo đuổi sự thanh lịch bền vững, 
      dành cho những người hiểu rằng đẳng cấp nằm ở sự tinh tế.
    </p>
  </section>

  <!-- PRODUCTS -->
  <section id="products" class="products">
    <h2 class="section-title">Bộ sưu tập nổi bật</h2>
    <div class="products-grid">

      <div class="product-card">
        <img src="https://i.pinimg.com/control1/1200x/2e/27/56/2e2756a85d4274a538bc42e88bc4cf67.jpg" class="product-img" alt="Dây chuyền">
        <div class="product-info">
          <h3>Dây chuyền Thanh Lịch Gold Station</h3>
          <div class="price">890.000 ₫</div>
          <a href="#" class="btn">Xem chi tiết</a>
        </div>
      </div>

      <div class="product-card">
        <img src="https://i.pinimg.com/736x/3f/3a/2a/3f3a2a36c7cc389f9acaba63d84abb6e.jpg" class="product-img" alt="Nhẫn">
        <div class="product-info">
          <h3>Nhẫn Rose Gold</h3>
          <div class="price">500.000 ₫</div>
          <a href="#" class="btn">Xem chi tiết</a>
        </div>
      </div>

      <div class="product-card">
        <img src="https://i.pinimg.com/control1/736x/1b/15/8b/1b158b5b51b6d84c71cd8121c47836d9.jpg" class="product-img" alt="Bông tai">
        <div class="product-info">
          <h3>Bông tai Ngọc trai Baroque</h3>
          <div class="price">550.000 ₫</div>
          <a href="#" class="btn">Xem chi tiết</a>
        </div>
      </div>

      <div class="product-card">
        <img src="https://i.pinimg.com/736x/2f/00/52/2f005200c458f8df349054351e7411db.jpg" class="product-img" alt="Lắc tay">
        <div class="product-info">
          <h3>Vòng thời thượng</h3>
          <div class="price">500.000 ₫</div>
          <a href="#" class="btn">Xem chi tiết</a>
        </div>
      </div>

      <div class="product-card">
        <img src="https://i.pinimg.com/736x/a6/4e/d5/a64ed5c77370d33e0d94d8c8ac09291a.jpg" class="product-img" alt="Dây chuyền">
        <div class="product-info">
          <h3>Bộ sưu tập SummerTime</h3>
          <div class="price">1.200.000 ₫</div>
          <a href="#" class="btn">Xem chi tiết</a>
        </div>
      </div>

      <div class="product-card">
        <img src="https://xaviajewels.com/cdn/shop/files/round-cut-floral-halo-diamond-ring-closeup.jpg?v=1756107133&width=1200" class="product-img" alt="Nhẫn">
        <div class="product-info">
          <h3>Nhẫn Halo Floral</h3>
          <div class="price">650.000 ₫</div>
          <a href="#" class="btn">Xem chi tiết</a>
        </div>
      </div>

      <div class="product-card">
        <img src="https://m.media-amazon.com/images/I/71yZCGIhtiL._AC_UY1000_.jpg" class="product-img" alt="Lắc tay">
        <div class="product-info">
          <h3>Lắc tay Bypass Rose Gold</h3>
          <div class="price">450.000 ₫</div>
          <a href="#" class="btn">Xem chi tiết</a>
        </div>
      </div>

      <div class="product-card">
        <img src="https://m.media-amazon.com/images/I/51-fkImJkNL._AC_UY1000_.jpg" class="product-img" alt="Bông tai">
        <div class="product-info">
          <h3>Bông tai Ngọc trai Freshwater</h3>
          <div class="price">880.000 ₫</div>
          <a href="#" class="btn">Xem chi tiết</a>
        </div>
      </div>

    </div>
  </section>

  <!-- TESTIMONIAL -->
  <section id="testimonial" class="testimonial">
    <h2 class="section-title">Khách hàng nói gì</h2>
    <div class="testimonial-grid">
      <div class="testimonial-card">
        <p>“Mình mua nhẫn đính hôn ở Veloria, chất lượng vàng thật 100%, thiết kế cực tinh tế. Chồng mình khen mãi!”</p>
        <strong>— Lan Anh, Hà Nội</strong>
      </div>
      <div class="testimonial-card">
        <p>“Dây chuyền ngọc trai quá đẹp, đeo hàng ngày vẫn sáng bóng. Bảo hành trọn đời thật sự rất yên tâm.”</p>
        <strong>— Thu Trang, TP.HCM</strong>
      </div>
      <div class="testimonial-card">
        <p>“Mình thích nhất là phong cách tối giản nhưng vẫn sang trọng. Giao hàng nhanh, đóng gói xinh lắm!”</p>
        <strong>— Minh Châu, Đà Nẵng</strong>
      </div>
    </div>
  </section>

  <!-- NEWSLETTER + CONTACT -->
  <section id="contact" class="newsletter">
    <h2 style="font-family:'Playfair Display',serif;font-size:2.4rem;">Đăng ký nhận tin &amp; ưu đãi</h2>
    <p style="margin:15px 0 25px;">Nhận ngay mã giảm 10% cho đơn hàng đầu tiên</p>
    
    <form onsubmit="alert('Cảm ơn bạn đã đăng ký!'); return false;">
      <input type="email" placeholder="Email của bạn" required>
      <button type="submit">Đăng ký</button>
    </form>

    <p style="margin-top:50px;font-size:1.1rem;">Hoặc liên hệ trực tiếp:</p>
    <p style="margin:8px 0;">
      <strong>Hotline:</strong> 098xxx6886<br>
      <strong>Email:</strong> vel.oriajewerly@gmail.com
    </p>
  </section>

  <!-- FOOTER -->
  <footer>
    <p style="font-family:'Playfair Display',serif;font-size:2rem;color:#fff;margin-bottom:15px;">Veloria</p>
    <p>Timeless Elegance, Refined for You</p>
    
    <div class="social" style="margin:30px 0;">
      <a href="https://www.instagram.com/vel.oria.jewerly?igsh=aTAyNmJ1eTQxbTQ0&utm_source=qr" target="_blank"><i class="fab fa-instagram"></i></a>
      <a href="https://www.facebook.com/share/1BtYiDbv4L/?mibextid=wwXIfr" target="_blank"><i class="fab fa-facebook"></i></a>
    </div>

    <p style="margin:20px 0;">
      Hotline: 098xxx6886 &nbsp; | &nbsp; Email: vel.oriajewerly@gmail.com
    </p>
    <p>© 2026 Veloria Jewelry – Tất cả quyền được bảo lưu.</p>
  </footer>

  <script>
    // ========== SMOOTH SCROLL CHO MENU ==========
    document.querySelectorAll('.nav-links a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function(e) {
        const href = this.getAttribute('href');
        if (href !== '#' && href !== '') {
          e.preventDefault();
          const target = document.querySelector(href);
          if (target) {
            target.scrollIntoView({
              behavior: 'smooth',
              block: 'start'
            });
          }
        }
      });
    });

    // ========== DARK MODE (KHÔNG LỖI SANDBOX) ==========
    function toggleDarkMode() {
      const isDark = document.body.classList.toggle('dark');
      
      try {
        localStorage.setItem('darkMode', isDark ? 'true' : 'false');
      } catch (e) {
        // Bỏ qua lỗi sandbox (file:// hoặc iframe)
      }
    }

    // Khôi phục dark mode
    try {
      if (localStorage.getItem('darkMode') === 'true') {
        document.body.classList.add('dark');
      }
    } catch (e) {
      // Bỏ qua lỗi sandbox
    }
  </script>
</body>
</html>
