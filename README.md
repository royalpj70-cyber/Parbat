<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Parbat's Website</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f4f4f4;
        }

        header {
            background: #333;
            color: white;
            padding: 15px;
            text-align: center;
        }

        nav {
            background: #555;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 10px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: yellow;
        }

        .hero {
            background: linear-gradient(to right, #4CAF50, #2E8B57);
            color: white;
            padding: 50px;
            text-align: center;
        }

        .hero button {
            padding: 10px 20px;
            margin-top: 15px;
            border: none;
            background: white;
            color: #333;
            cursor: pointer;
            font-size: 16px;
        }

        section {
            padding: 30px;
            text-align: center;
        }

        .about img {
            width: 200px;
            border-radius: 10px;
            margin-top: 15px;
        }

        form {
            margin-top: 20px;
        }

        input, textarea {
            width: 80%;
            padding: 10px;
            margin: 10px;
        }

        button.submit-btn {
            background: #4CAF50;
            color: white;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
        }

        footer {
            background: #222;
            color: white;
            padding: 15px;
            text-align: center;
            margin-top: 20px;
        }
    </style>
</head>

<body>

<header>
    <h1>Parbat's Website</h1>
    <p>Welcome to my awesome website 🚀</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
</nav>

<div class="hero">
    <h2>Hello, I'm Parbat 👋</h2>
    <p>I am learning Web Development</p>
    <button onclick="showMessage()">Click Me</button>
</div>

<section id="about" class="about">
    <h2>About Me</h2>
    <p>I am a Grade 12 student from Nepal learning HTML, CSS, and JavaScript.</p>
    <img src="https://via.placeholder.com/200" alt="Profile Image">
</section>

<section id="contact">
    <h2>Contact Me</h2>
    <form onsubmit="return submitForm()">
        <input type="text" placeholder="Your Name" required><br>
        <input type="email" placeholder="Your Email" required><br>
        <textarea placeholder="Your Message" required></textarea><br>
        <button class="submit-btn">Send Message</button>
    </form>
</section>

<footer>
    <p>© 2026 Parbat Pradhan | All Rights Reserved</p>
</footer>

<script>
    function showMessage() {
        alert("Welcome to my website! 🎉");
    }

    function submitForm() {
        alert("Message sent successfully!");
        return false;
    }
</script>

</body>
</html>
