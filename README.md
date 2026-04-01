# ourkhanakhajna69
humare paas aao,khana kha jao,age bhi btao
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Restaurant Name - Fine Dining Experience</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
        }

        /* Navigation */
        nav {
            background: #1a1a1a;
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        nav .container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        nav .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #d4af37;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #d4af37;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), 
                        url('https://images.unsplash.com/photo-1517521271051-f512c3d1d4cc?w=1200') center/cover;
            color: white;
            padding: 10rem 2rem;
            text-align: center;
            min-height: 600px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.5rem;
            margin-bottom: 2rem;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
        }

        .btn {
            display: inline-block;
            padding: 1rem 2.5rem;
            background: #d4af37;
            color: #1a1a1a;
            text-decoration: none;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: bold;
            transition: all 0.3s;
            margin: 0 0.5rem;
        }

        .btn:hover {
            background: #f4d03f;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.3);
        }

        .btn-secondary {
            background: transparent;
            border: 2px solid #d4af37;
        }

        .btn-secondary:hover {
            background: #d4af37;
            color: #1a1a1a;
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        /* About Section */
        .about {
            padding: 5rem 2rem;
            background: #f9f9f9;
        }

        .about h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: #1a1a1a;
            text-align: center;
        }

        .about p {
            font-size: 1.1rem;
            line-height: 1.8;
            margin-bottom: 1rem;
            text-align: center;
            color: #555;
        }

        /* Menu Section */
        .menu {
            padding: 5rem 2rem;
            background: white;
        }

        .menu h2 {
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #1a1a1a;
            text-align: center;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .menu-item {
            background: #f9f9f9;
            padding: 2rem;
            border-radius: 8px;
            transition: transform 0.3s, box-shadow 0.3s;
            border-left: 4px solid #d4af37;
        }

        .menu-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }

        .menu-item h3 {
            color: #d4af37;
            margin-bottom: 0.5rem;
            font-size: 1.3rem;
        }

        .menu-item .price {
            color: #1a1a1a;
            font-weight: bold;
            margin-bottom: 0.5rem;
        }

        .menu-item p {
            color: #666;
            font-size: 0.95rem;
        }

        /* Reservation Section */
        .reservation {
            padding: 5rem 2rem;
            background: #1a1a1a;
            color: white;
        }

        .reservation h2 {
            font-size: 2.5rem;
            margin-bottom: 2rem;
            text-align: center;
            color: #d4af37;
        }

        .form-wrapper {
            max-width: 500px;
            margin: 0 auto;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 0.75rem;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
        }

        /* Contact Section */
        .contact {
            padding: 5rem 2rem;
            background: #f9f9f9;
        }

        .contact h2 {
            font-size: 2.5rem;
            margin-bottom: 3rem;
            text-align: center;
            color: #1a1a1a;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            text-align: center;
        }

        .contact-item h3 {
            color: #d4af37;
            margin-bottom: 0.5rem;
        }

        .contact-item p {
            color: #666;
        }

        /* Footer */
        footer {
            background: #1a1a1a;
            color: white;
            text-align: center;
            padding: 2rem;
        }

        footer p {
            margin-bottom: 0.5rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            nav ul {
                flex-direction: column;
                gap: 1rem;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero p {
                font-size: 1.2rem;
            }

            .menu-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <div class="container" style="display: flex; justify-content: space-between; align-items: center;">
            <div class="logo">🍽️ Restaurant</div>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#reservation">Reserve</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <h1>Welcome to Our Restaurant</h1>
        <p>Exceptional cuisine, unforgettable experience</p>
        <button class="btn" onclick="document.getElementById('reservation').scrollIntoView({behavior: 'smooth'})">Reserve Now</button>
        <a href="#menu" class="btn btn-secondary" style="margin-top: 1rem;">View Menu</a>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <h2>About Us</h2>
            <p>
                Welcome to our restaurant, where culinary excellence meets warm hospitality. 
                With over 20 years of experience, we pride ourselves on serving the finest dishes 
                prepared with the freshest ingredients and authentic techniques.
            </p>
            <p>
                Our passionate team of chefs is dedicated to creating memorable dining experiences 
                that celebrate flavors from around the world while maintaining our commitment to quality and sustainability.
            </p>
        </div>
    </section>

    <!-- Menu Section -->
    <section class="menu" id="menu">
        <div class="container">
            <h2>Our Menu</h2>
            <div class="menu-grid">
                <div class="menu-item">
                    <h3>Grilled Salmon</h3>
                    <div class="price">$28.99</div>
                    <p>Fresh Atlantic salmon with lemon butter sauce, served with seasonal vegetables and roasted potatoes.</p>
                </div>
                <div class="menu-item">
                    <h3>Ribeye Steak</h3>
                    <div class="price">$35.99</div>
                    <p>Premium cut aged 28 days, grilled to perfection and topped with herb butter, served with truffle fries.</p>
                </div>
                <div class="menu-item">
                    <h3>Lobster Linguine</h3>
                    <div class="price">$32.99</div>
                    <p>Fresh lobster tossed with handmade linguine in a white wine garlic sauce with fresh basil.</p>
                </div>
                <div class="menu-item">
                    <h3>Duck Confit</h3>
                    <div class="price">$29.99</div>
                    <p>Tender duck leg slow-cooked and served with cherry gastrique and creamed spinach.</p>
                </div>
                <div class="menu-item">
                    <h3>Vegetarian Risotto</h3>
                    <div class="price">$22.99</div>
                    <p>Creamy arborio rice with seasonal mushrooms, truffle oil, and parmesan cheese.</p>
                </div>
                <div class="menu-item">
                    <h3>Chocolate Soufflé</h3>
                    <div class="price">$12.99</div>
                    <p>Decadent warm chocolate soufflé served with vanilla ice cream and fresh berries.</p>
                </div>
<div class="menu-item">
                    <h3>muth</h3>
                    <div class="price">$11.99</div>
                    <p>Do kale aur bade lakde ki muth.mere dusham ke liye bs ihne hi peela peela ke marna chahta hu </p>
                </div>
<div class="menu-item">
                    <h3>gand ka chilka </h3>
                    <div class="price">$1.99</div>
                    <p>isko bna ne ke liye do hathi ki gand fadni hoti h.</p>
                </div>
<div class="menu-item">
                    <h3>chuth kapani</h3>
                    <div class="price">$199.99</div>
                    <p>parveen ko dekh ke ladkion ka jo pani milta hfresh bs chutiyon aur tharkiyon ko hi milega .</p>
                </div>

            </div>
        </div>
    </section>

    <!-- Reservation Section -->
    <section class="reservation" id="reservation">
        <div class="container">
            <h2>Make a Reservation</h2>
            <div class="form-wrapper">
                <form onsubmit="handleReservation(event)">
                    <div class="form-group">
                        <label for="name">Full Name</label>
                        <input type="text" id="name" name="name" required>
                    </div>
                    <div class="form-group">
                        <label for="email">Email</label>
                        <input type="email" id="email" name="email" required>
                    </div>
                    <div class="form-group">
                        <label for="phone">Phone Number</label>
                        <input type="tel" id="phone" name="phone" required>
                    </div>
                    <div class="form-group">
                        <label for="date">Preferred Date</label>
                        <input type="date" id="date" name="date" required>
                    </div>
                    <div class="form-group">
                        <label for="time">Preferred Time</label>
                        <input type="time" id="time" name="time" required>
                    </div>
                    <div class="form-group">
                        <label for="guests">Number of Guests</label>
                        <select id="guests" name="guests" required>
                            <option value="">Select number of guests</option>
                            <option value="1">1 Guest</option>
                            <option value="2">2 Guests</option>
                            <option value="3">3 Guests</option>
                            <option value="4">4 Guests</option>
                            <option value="5">5 Guests</option>
                            <option value="6">6+ Guests</option>
                        </select>
                    </div>
                    <button type="submit" class="btn" style="width: 100%;">Confirm Reservation</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <h2>Contact Us</h2>
            <div class="contact-grid">
                <div class="contact-item">
                    <h3>📍 Location</h3>
                    <p>123 chuth ki gali<br>lund ke side <br>City, State 2 tatte</p>
                </div>
                <div class="contact-item">
                    <h3>📞 Phone</h3>
                    <p>79736 84167<br>Mon-Sun: 11am - 11pm</p>
                </div>
                <div class="contact-item">
                    <h3>✉️ Email</h3>
                    <p>info@restaurant.com<br>reservations@restaurant.com</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Restaurant Name. All rights reserved.</p>
        <p>Follow us on social media for updates and special offers</p>
    </footer>

    <script>
        function handleReservation(event) {
            event.preventDefault();
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const date = document.getElementById('date').value;
            const time = document.getElementById('time').value;
            const guests = document.getElementById('guests').value;
            
            alert(`Reservation confirmed!\n\nName: ${name}\nDate: ${date}\nTime: ${time}\nGuests: ${guests}\n\nA confirmation will be sent to ${email}`);
            
            // Reset form
            event.target.reset();
        }

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });
    </script>
</body>
</html>
