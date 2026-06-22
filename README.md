<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aura & Verse — Poetic Scented Candles</title>
    
    <!-- Editorial & Minimalist Typography -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=Montserrat:wght@200;300;400&display=swap" rel="stylesheet">

    <style>
        /* CSS Variables for Pastel Color Palette */
        :root {
            --bg-cream: #FAF8F5;
            --pastel-sage: #E3ECE9;
            --pastel-peach: #F6ECE2;
            --pastel-lilac: #EBE6ED;
            --pastel-rose: #F3E6E6;
            --text-dark: #3A3735;
            --text-muted: #7A7571;
            --accent-gold: #D4C3B3;
            --border-color: rgba(58, 55, 53, 0.08);
            --transition-smooth: all 0.6s cubic-bezier(0.16, 1, 0.3, 1);
        }

        /* Base Resets */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--bg-cream);
            color: var(--text-dark);
            font-family: 'Montserrat', sans-serif;
            font-weight: 300;
            line-height: 1.8;
            letter-spacing: 0.02em;
            -webkit-font-smoothing: antialiased;
        }

        /* Typography */
        h1, h2, h3, h4, .serif-font {
            font-family: 'Cormorant Garamond', Georgia, serif;
            font-weight: 300;
        }

        a {
            color: inherit;
            text-decoration: none;
            transition: var(--transition-smooth);
        }

        /* Container */
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        /* Navigation */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background-color: rgba(250, 248, 245, 0.85);
            backdrop-filter: blur(12px);
            z-index: 100;
            border-bottom: 1px solid var(--border-color);
        }

        .nav-inner {
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 90px;
        }

        .brand-logo {
            font-size: 1.8rem;
            letter-spacing: 0.05em;
        }

        .brand-logo span {
            font-family: 'Montserrat', sans-serif;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.3em;
            display: block;
            color: var(--text-muted);
            margin-top: -4px;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 3rem;
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.2em;
        }

        nav a:hover {
            color: var(--accent-gold);
        }

        /* Hero / Introduction */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding-top: 90px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            max-width: 750px;
            z-index: 2;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 5vw, 4.2rem);
            line-height: 1.15;
            margin-bottom: 2rem;
        }

        .hero h1 em {
            font-style: italic;
        }

        .hero-poetry {
            font-family: 'Cormorant Garamond', serif;
            font-size: 1.3rem;
            font-style: italic;
            color: var(--text-muted);
            line-height: 1.6;
            margin-bottom: 3rem;
        }

        .btn-minimal {
            display: inline-block;
            padding: 14px 38px;
            border: 1px solid var(--text-dark);
            border-radius: 50px;
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.2em;
            transition: var(--transition-smooth);
        }

        .btn-minimal:hover {
            background-color: var(--text-dark);
            color: var(--bg-cream);
            transform: translateY(-2px);
        }

        /* Ambient Background Glows */
        .ambient-glow {
            position: absolute;
            border-radius: 50%;
            filter: blur(120px);
            opacity: 0.5;
            z-index: 1;
            pointer-events: none;
        }

        .glow-sage {
            background-color: var(--pastel-sage);
            width: 40vw;
            height: 40vw;
            top: -10%;
            left: -10%;
        }

        .glow-peach {
            background-color: var(--pastel-peach);
            width: 45vw;
            height: 45vw;
            bottom: -15%;
            right: -10%;
        }

        /* Storytelling Intro Section */
        .storytelling-intro {
            padding: 8rem 0;
            background-color: #ffffff;
            border-top: 1px solid var(--border-color);
            border-bottom: 1px solid var(--border-color);
        }

        .intro-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .intro-text h2 {
            font-size: 2.8rem;
            margin-bottom: 1.5rem;
            line-height: 1.2;
        }

        .intro-text p {
            color: var(--text-muted);
            font-size: 1rem;
            margin-bottom: 1.5rem;
        }

        /* Minimal Graphic Placeholder */
        .art-graphic {
            background: linear-gradient(135deg, var(--pastel-lilac), var(--pastel-rose));
            aspect-ratio: 1/1;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        .art-graphic::before {
            content: "✦";
            font-size: 3.5rem;
            color: rgba(255, 255, 255, 0.75);
            animation: pulse 4s infinite ease-in-out;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.7; }
            50% { transform: scale(1.15); opacity: 1; }
        }

        /* Poetic Products Section */
        .collection-section {
            padding: 10rem 0;
        }

        .section-header {
            text-align: center;
            margin-bottom: 7rem;
        }

        .section-header h2 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .section-header p {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.3em;
            color: var(--text-muted);
        }

        /* Asymmetric Poetic Product Showcase */
        .candle-entry {
            display: grid;
            grid-template-columns: 1.2fr 1fr;
            gap: 5rem;
            align-items: center;
            margin-bottom: 10rem;
        }

        .candle-entry:nth-child(even) {
            grid-template-columns: 1fr 1.2fr;
        }

        .candle-entry:nth-child(even) .candle-visual-container {
            order: 2;
        }

        /* Visual representation of a candle */
        .candle-visual-container {
            position: relative;
        }

        .candle-canvas {
            aspect-ratio: 4/5;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.02);
            transition: var(--transition-smooth);
        }

        .candle-canvas:hover {
            transform: scale(0.99);
        }

        /* Candle colors */
        .bg-sage { background-color: var(--pastel-sage); }
        .bg-peach { background-color: var(--pastel-peach); }
        .bg-lilac { background-color: var(--pastel-lilac); }

        /* Minimal Candle Illustration */
        .candle-silhouette {
            width: 110px;
            height: 160px;
            background-color: rgba(255, 255, 255, 0.85);
            border-radius: 4px;
            position: relative;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.03);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Flame animation */
        .candle-silhouette::before {
            content: "";
            position: absolute;
            top: -24px;
            width: 14px;
            height: 24px;
            background: radial-gradient(circle at center, #FFE699 20%, #FFA800 60%, transparent 100%);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            animation: flicker 1.5s infinite alternate ease-in-out;
        }

        @keyframes flicker {
            0% { transform: scale(1) rotate(-1deg); opacity: 0.9; }
            100% { transform: scale(1.08) rotate(1deg); opacity: 1; }
        }

        .candle-label {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            color: var(--text-muted);
            border-top: 1px solid rgba(0,0,0,0.1);
            padding-top: 8px;
            margin-top: 40px;
        }

        /* Poetic Content Side */
        .candle-poetry-box {
            padding: 1rem;
        }

        .candle-meta {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.2em;
            color: var(--text-muted);
            margin-bottom: 0.5rem;
        }

        .candle-title {
            font-size: 2.4rem;
            margin-bottom: 1.5rem;
        }

        /* The Lyrical Poem block */
        .poem-stanza {
            font-family: 'Cormorant Garamond', serif;
            font-size: 1.35rem;
            font-style: italic;
            line-height: 1.7;
            margin-bottom: 2rem;
            color: var(--text-dark);
            white-space: pre-line; /* Keeps line breaks of poetry intact */
        }

        .notes-list {
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 2rem;
        }

        .notes-list span {
            font-weight: 400;
            color: var(--text-dark);
        }

        /* Footer */
        footer {
            background-color: #ffffff;
            padding: 7rem 0 3rem 0;
            border-top: 1px solid var(--border-color);
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 1.5fr repeat(3, 1fr);
            gap: 4rem;
            margin-bottom: 5rem;
        }

        .footer-brand h3 {
            font-size: 1.6rem;
            margin-bottom: 1rem;
        }

        .footer-brand p {
            font-size: 0.85rem;
            color: var(--text-muted);
            max-width: 280px;
        }

        .footer-col h4 {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            margin-bottom: 1.5rem;
            color: var(--text-dark);
            font-weight: 500;
        }

        .footer-col ul {
            list-style: none;
        }

        .footer-col li {
            margin-bottom: 0.8rem;
            font-size: 0.85rem;
        }

        .footer-col a {
            color: var(--text-muted);
        }

        .footer-col a:hover {
            color: var(--text-dark);
            padding-left: 4px;
        }

        .footer-bottom {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-top: 1px solid var(--border-color);
            padding-top: 2rem;
            font-size: 0.75rem;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 0.1em;
        }

        /* Mobile Optimization */
        @media (max-width: 768px) {
            .nav-inner {
                height: 80px;
            }
            nav {
                display: none; /* Simplifies layout for raw view on mobile */
            }
            .intro-grid {
                grid-template-columns: 1fr;
                gap: 3rem;
            }
            .candle-entry, .candle-entry:nth-child(even) {
                grid-template-columns: 1fr;
                gap: 3rem;
                margin-bottom: 6rem;
            }
            .candle-entry:nth-child(even) .candle-visual-container {
                order: 0;
            }
            .footer-grid {
                grid-template-columns: 1fr;
                gap: 2.5rem;
            }
        }
    </style>
</head>
<body>

    <!-- Navigation Header -->
    <header>
        <div class="container nav-inner">
            <a href="#" class="brand-logo">
                Aura & Verse
                <span>Poetic Aromatics</span>
            </a>
            <nav>
                <ul>
                    <li><a href="#story">Our Lore</a></li>
                    <li><a href="#collection">The Poems</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero / Atmospheric Entrance -->
    <section class="hero">
        <div class="ambient-glow glow-sage"></div>
        <div class="ambient-glow glow-peach"></div>

        <div class="hero-content">
            <h1>Scent is the silent memory, <br>and <em>poetry</em> is its voice.</h1>
            <p class="hero-poetry">
                "We capture fleeting landscapes of the mind,<br>
                and pour them into vessels made of wax and verse."
            </p>
            <a href="#collection" class="btn-minimal">Discover the Stanzas</a>
        </div>
    </section>

    <!-- Storytelling Narrative Section -->
    <section id="story" class="storytelling-intro">
        <div class="container">
            <div class="intro-grid">
                
                <div class="intro-text">
                    <h2>The Harmony of Candle & Clef</h2>
                    <p>At **Aura & Verse**, we believe that fragrance shouldn't just occupy a room—it should tell a story. Each candle we pour in our studio is inspired by a specific piece of poetry, capturing a lyrical mood in physical form.</p>
                    <p>We source clean soy wax, natural cotton wicks, and pure botanicals to ensure that when you light an aura, you slowly unwrap a story. Bring a box home, set the flame, and read the verse.</p>
                    <a href="#collection" class="btn-minimal">Browse the Curations</a>
                </div>

                <!-- Abstract graphic representing the glow of candlelight -->
                <div class="art-graphic"></div>

            </div>
        </div>
    </section>

    <!-- The Poetic Candle Collection -->
    <section id="collection" class="collection-section">
        <div class="container">
            
            <div class="section-header">
                <h2>The Verse Collection</h2>
                <p>Light a match, turn the page</p>
            </div>

            <!-- Candle Entry 01: Dawn & Dew -->
            <article class="candle-entry">
                <div class="candle-visual-container">
                    <div class="candle-canvas bg-sage">
                        <div class="candle-silhouette">
                            <p class="candle-label">No. 01</p>
                        </div>
                    </div>
                </div>
                
                <div class="candle-poetry-box">
                    <p class="candle-meta">Canto I — The Awakening</p>
                    <h3 class="candle-title">Dawn & Dew</h3>
                    
                    <!-- Lyrical Poem -->
                    <p class="poem-stanza">
                        A quiet field, a silver thread,
                        The sleepy earth begins to rise.
                        The dewdrop rests upon its bed,
                        Beneath the pale and quiet skies.
                    </p>

                    <p class="notes-list">
                        <span>Aromatic Notes:</span> Wild Mint, Bergamot, Cold Eucalyptus, and Damp Soil.
                    </p>
                    
                    <a href="#" class="btn-minimal">Invite Dawn Inside</a>
                </div>
            </article>

            <!-- Candle Entry 02: Apricot Solace -->
            <article class="candle-entry">
                <div class="candle-visual-container">
                    <div class="candle-canvas bg-peach">
                        <div class="candle-silhouette">
                            <p class="candle-label">No. 02</p>
                        </div>
                    </div>
                </div>
                
                <div class="candle-poetry-box">
                    <p class="candle-meta">Canto II — The Midday Rest</p>
                    <h3 class="candle-title">Apricot Solace</h3>
                    
                    <!-- Lyrical Poem -->
                    <p class="poem-stanza">
                        A slice of sun, a lazy breeze,
                        The warmth of cedar in the air.
                        A golden light among the trees,
                        And peace that finds you sitting there.
                    </p>

                    <p class="notes-list">
                        <span>Aromatic Notes:</span> Ripe Apricot, Cedarwood, Warm Honey, and Dried Thyme.
                    </p>
                    
                    <a href="#" class="btn-minimal">Bask in the Solace</a>
                </div>
            </article>

            <!-- Candle Entry 03: Velvet Dusk -->
            <article class="candle-entry">
                <div class="candle-visual-container">
                    <div class="candle-canvas bg-lilac">
                        <div class="candle-silhouette">
                            <p class="candle-label">No. 03</p>
                        </div>
                    </div>
                </div>
                
                <div class="candle-poetry-box">
                    <p class="candle-meta">Canto III — The Sleep</p>
                    <h3 class="candle-title">Velvet Dusk</h3>
                    
                    <!-- Lyrical Poem -->
                    <p class="poem-stanza">
                        The lavender begins to fold,
                        A cup of milk, a drop of sweet.
                        The stars emerge in quiet gold,
                        To guide the day to soft retreat.
                    </p>

                    <p class="notes-list">
                        <span>Aromatic Notes:</span> French Lavender, Steamed Milk, Tonka Bean, and White Musk.
                    </p>
                    
                    <a href="#" class="btn-minimal">Embrace the Dusk</a>
                </div>
            </article>

        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-grid">
                
                <div class="footer-brand">
                    <h3>Aura & Verse</h3>
                    <p>Hand-poured stories and original lyrics, designed to illuminate the corners of your home.</p>
                </div>

                <div class="footer-col">
                    <h4>The Archives</h4>
                    <ul>
                        <li><a href="#">The Dawn Series</a></li>
                        <li><a href="#">The Solstice Blends</a></li>
                        <li><a href="#">Custom Inscriptions</a></li>
                    </ul>
                </div>

                <div class="footer-col">
                    <h4>The Philosophy</h4>
                    <ul>
                        <li><a href="#">Our Story</a></li>
                        <li><a href="#">Ingredient Lore</a></li>
                        <li><a href="#">The Poetry Journal</a></li>
                    </ul>
                </div>

                <div class="footer-col">
                    <h4>Studio Access</h4>
                    <ul>
                        <li><a href="#">Contact Us</a></li>
                        <li><a href="#">Stockists</a></li>
                        <li><a href="#">Journal</a></li>
                    </ul>
                </div>

            </div>

            <div class="footer-bottom">
                <p>&copy; 2026 Aura & Verse. All poems registered.</p>
                <p>Designed with Intention</p>
            </div>
        </div>
    </footer>

</body>
</html>
