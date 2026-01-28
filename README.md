<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vika Training Academy | Courses & Pricing</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root {
            --primary: #004a99; 
            --secondary: #f4b400; 
            --dark: #222;
            --light: #f4f7f6;
            --white: #ffffff;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif; }
        body { line-height: 1.6; color: var(--dark); background: #fff; scroll-behavior: smooth; }

        /* Navigation */
        nav { background: var(--white); padding: 1rem 5%; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; box-shadow: 0 2px 10px rgba(0,0,0,0.1); z-index: 1000; }
        .logo { font-weight: 800; font-size: 1.4rem; color: var(--primary); text-decoration: none; }
        .nav-links { list-style: none; display: flex; align-items: center; }
        .nav-links li { margin-left: 25px; }
        .nav-links a { text-decoration: none; color: var(--dark); font-weight: 600; font-size: 0.9rem; transition: 0.3s; }
        .nav-links a:hover { color: var(--primary); }
        .btn-apply { background: var(--primary); color: white !important; padding: 10px 20px; border-radius: 4px; }

        /* Sections */
        section { padding: 80px 10%; }
        .section-title { text-align: center; margin-bottom: 50px; font-size: 2.2rem; position: relative; padding-bottom: 15px; }
        .section-title::after { content: ''; background: var(--secondary); height: 4px; width: 60px; position: absolute; bottom: 0; left: 50%; transform: translateX(-50%); }

        /* Hero */
        .hero { background: linear-gradient(rgba(0,40,80,0.7), rgba(0,40,80,0.7)), url('https://images.unsplash.com/photo-1581092160562-40aa08e78837?auto=format&fit=crop&q=80&w=1500') center/cover; height: 60vh; color: white; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 0 20px; }
        .hero h1 { font-size: 3rem; text-transform: uppercase; }

        /* Course Table */
        .table-container { overflow-x: auto; margin-top: 20px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); border-radius: 8px; }
        table { width: 100%; border-collapse: collapse; background: white; min-width: 600px; }
        th { background: var(--primary); color: white; text-align: left; padding: 15px; }
        td { padding: 15px; border-bottom: 1px solid #eee; }
        tr:hover { background: #f9f9f9; }
        .price-tag { font-weight: bold; color: var(--primary); }

        /* Gallery Grid */
        .gallery-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 15px; }
        .gallery-item { height: 250px; overflow: hidden; border-radius: 8px; position: relative; cursor: pointer; }
        .gallery-item img { width: 100%; height: 100%; object-fit: cover; transition: 0.5s; }
        .gallery-item:hover img { transform: scale(1.1); }

        /* Form Styling */
        .contact-container { display: grid; grid-template-columns: 1fr 1fr; gap: 50px; background: var(--light); padding: 40px; border-radius: 12px; }
        .contact-form input, .contact-form textarea { width: 100%; padding: 12px; margin-bottom: 15px; border: 1px solid #ddd; border-radius: 4px; }
        .contact-form button { background: var(--primary); color: white; border: none; padding: 15px 30px; border-radius: 4px; cursor: pointer; font-weight: bold; width: 100%; }

        /* WhatsApp Float */
        .whatsapp-float { position: fixed; bottom: 20px; right: 20px; background: #25d366; color: white; width: 60px; height: 60px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 30px; box-shadow: 2px 2px 10px rgba(0,0,0,0.2); z-index: 1000; text-decoration: none; }

        footer { background: #111; color: #ccc; padding: 60px 10% 20px; display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 40px; }
        .footer-bottom { grid-column: 1 / -1; text-align: center; border-top: 1px solid #333; padding-top: 20px; margin-top: 20px; }

        @media (max-width: 768px) {
            .nav-links { display: none; }
            .contact-container { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <a href="https://wa.me/27730245555" class="whatsapp-float" target="_blank"><i class="fab fa-whatsapp"></i></a>

    <nav>
        <a href="#" class="logo">VIKA ACADEMY</a>
        <ul class="nav-links">
            <li><a href="#courses">Courses</a></li>
            <li><a href="#prices">Pricing</a></li>
            <li><a href="#gallery">Graduation</a></li>
            <li><a href="#contact">Contact</a></li>
            <li><a href="#contact" class="btn-apply">Enroll Now</a></li>
        </ul>
    </nav>

    <header class="hero">
        <h1>Our Courses & Programs</h1>
        <p>Expert-led training for industry-ready professionals.</p>
    </header>

    <section id="prices">
        <h2 class="section-title">Course Price List</h2>
        <div class="table-container">
            <table>
                <thead>
                    <tr>
                        <th>Course Name</th>
                        <th>Duration</th>
                        <th>Accreditation</th>
                        <th>Price (Est.)</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Mineral Processing (NQF L2-L3)</td>
                        <td>Full Course</td>
                        <td>MQA SETA</td>
                        <td class="price-tag">Contact for Quote</td>
                    </tr>
                    <tr>
                        <td>Forklift Operation</td>
                        <td>5 Days</td>
                        <td>TETA / DoL</td>
                        <td class="price-tag">R 1,500</td>
                    </tr>
                    <tr>
                        <td>Working at Heights</td>
                        <td>2 Days</td>
                        <td>SETA</td>
                        <td class="price-tag">R 1,200</td>
                    </tr>
                    <tr>
                        <td>First Aid Level 1</td>
                        <td>2 Days</td>
                        <td>DoL</td>
                        <td class="price-tag">R 850</td>
                    </tr>
                    <tr>
                        <td>Occupational Health & Safety (OHS)</td>
                        <td>3 Days</td>
                        <td>SETA</td>
                        <td class="price-tag">R 2,200</td>
                    </tr>
                </tbody>
            </table>
        </div>
        <p style="margin-top: 20px; font-size: 0.9rem; color: #666;">* Prices are subject to change. Group discounts available for corporate bookings.</p>
    </section>

    <section id="gallery" style="background: var(--light);">
        <h2 class="section-title">Graduation Moments</h2>
        <div class="gallery-grid">
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1523580494863-6f3031224c94?auto=format&fit=crop&q=80&w=500" alt="Students"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1541339907198-e08759dfc3f3?auto=format&fit=crop&q=80&w=500" alt="Certificate"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1523240795612-9a054b0db644?auto=format&fit=crop&q=80&w=500" alt="Workshop"></div>
        </div>
    </section>

    <section id="contact">
        <h2 class="section-title">Enquire Now</h2>
        <div class="contact-container">
            <div class="contact-info">
                <h3>Vika Training Academy</h3>
                <p>Ready to start? Fill in the form and our admissions team will contact you within 24 hours.</p>
                <br>
                <p><strong>Postmasburg:</strong> 053 050 0020</p>
                <p><strong>Mokopane:</strong> 073 024 5555</p>
            </div>
            <div class="contact-form">
                <form action="#" method="POST">
                    <input type="text" placeholder="Full Name" required>
                    <input type="email" placeholder="Email" required>
                    <input type="tel" placeholder="Phone Number" required>
                    <textarea rows="4" placeholder="Which course are you interested in?"></textarea>
                    <button type="submit">Submit Application</button>
                </form>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-col">
            <h4>Locations</h4>
            <p>12 CAM STREET, POSTMASBURG</p>
            <p>GA-MOLEKANA, MOKOPANE</p>
        </div>
        <div class="footer-bottom">
            &copy; 2026 Vika Training Academy. Empowering through education.
        </div>
    </footer>

</body>
</html>
