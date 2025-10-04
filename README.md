<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Graphic Designer Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;600&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Montserrat', sans-serif;
      background-color: #f4f4f4;
      color: #333;
    }

    header {
      background: linear-gradient(135deg, #1e1e1e, #333);
      color: white;
      padding: 20px 40px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    header h1 {
      font-size: 24px;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 20px;
      font-weight: 600;
    }

    .hero {
      position: relative;
      background: url('https://source.unsplash.com/1600x600/?design,creative') no-repeat center center/cover;
      height: 60vh;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      text-align: center;
    }

    .hero h2 {
      font-size: 48px;
      background: rgba(0, 0, 0, 0.6);
      padding: 20px;
      border-radius: 10px;
    }

    section {
      padding: 60px 40px;
    }

    .about {
      background: white;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 40px;
    }

    .about img {
      width: 300px;
      border-radius: 20px;
    }

    .portfolio {
      background-color: #fafafa;
      text-align: center;
    }

    .portfolio h3 {
      margin-bottom: 30px;
      font-size: 32px;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .gallery div {
      background: white;
      padding: 10px;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      transition: transform 0.3s ease;
    }

    .gallery div:hover {
      transform: scale(1.05);
    }

    .gallery img {
      width: 100%;
      border-radius: 8px;
    }

    .contact {
      background: #eee;
    }

    form {
      max-width: 500px;
      margin: auto;
      display: flex;
      flex-direction: column;
      gap: 15px;
    }

    input, textarea {
      padding: 12px;
      border: none;
      border-radius: 8px;
      font-size: 16px;
    }

    button {
      background: #333;
      color: white;
      padding: 12px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
      transition: background 0.3s ease;
    }

    button:hover {
      background: #555;
    }

    footer {
      text-align: center;
      padding: 20px;
      background: #222;
      color: #ccc;
    }

    /* Decorative SVG Graphic */
    .shape-divider {
      position: relative;
      height: 80px;
      overflow: hidden;
    }

    .shape-divider svg {
      position: absolute;
      top: -1px;
      left: 0;
      width: 100%;
      height: 100%;
    }
  </style>
</head>
<body>

  <header>
    <h1>Dheeraj kadiyam</h1>
    <nav>
      <a href="#I'm here you design your visual fantasy">About</a>
      <a href="#portfolio">Portfolio</a>
      <a href="#@mr.psycho_king_offical>Contact</a>
    </nav>
  </header>

  <div class="hero">
    <h2>Creative Graphic Designer</h2>
  </div>

  <!-- Decorative Shape -->
  <div class="shape-divider">
    <svg viewBox="0 0 1200 120" preserveAspectRatio="no!
ne">
      <path d="M1200 0L0 0 0 120 1200 0z" fill="#ffffff"></path>
    </svg>
  </div>

  <section class="about" id="about">
    <img src="https://source.unsplash.com/300x400/?portrait,designer" alt="![@PhotoFixerBot_08-35-14_UTC](https://github.com/user-attachments/assets/59c80405-b3b1-48e5-9768-b87acdc6366b)
">
    <div>
      <h3>About Me</h3>
      <p>Hello! I'm Dheeraj, a passionate graphic designer with 1/2+ years of experience creating stunning visuals and branding solutions. I love combining art and technology to bring ideas to life.</p>
    </div>
  </section>

  <section class="portfolio" id="portfolio">
    <h3>My Work</h3>
    <div class="gallery">
      <div><img src="https://source.unsplash.com/400x300/?design,1" alt="Project 1"></div>
      <div><img src="https://source.unsplash.com/400x300/?design,2" alt="Project 2"></div>
      <div><img src="https://source.unsplash.com/400x300/?design,3" alt="Project 3"></div>
      <div><img src="https://source.unsplash.com/400x300/?design,4" alt="Project 4"></div>
    </div>
  </section>

  <section class="9701296455" id="contact">
    <h3 style="text-align: center;">Contact Me</h3>
    <form>
     <input type="text" placeholder="Dheeraj kadiyam">
<input type="email" placeholder="kadiyamdheeraj50@gmail.com">
<textarea placeholder="Type your message here..."></textarea>

  </section>

  <footer>
    &copy; 2025 Dheeraj kadiyam | All rights reserved.
  </footer>

</body>
</html>

