# effective-eureka

# Html

# <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Effective Eureka</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>Effective Eureka</h1>
    <p>A place for experiments, ideas, and creative breakthroughs.</p>
  </header>

  <main>
    <section id="intro">
      <h2>Welcome</h2>
      <p>
        This project is just getting started. Explore the structure, add new
        features, and build something awesome.
      </p>
      <button id="actionButton">Click Me</button>
    </section>

    <section id="output">
      <h2>Output</h2>
      <p id="message">Nothing yet…</p>
    </section>
  </main>

  <footer>
    <p>© 2026 Effective Eureka</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>

# Css

# /* Basic reset */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  background: #f5f5f5;
  color: #333;
  line-height: 1.6;
  padding: 20px;
}

header {
  text-align: center;
  margin-bottom: 40px;
}

h1 {
  font-size: 2.5rem;
  color: #222;
}

main {
  max-width: 800px;
  margin: 0 auto;
}

section {
  background: white;
  padding: 20px;
  margin-bottom: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

button {
  padding: 10px 20px;
  background: #0078ff;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 15px;
}

button:hover {
  background: #005fcc;
}

footer {
  text-align: center;
  margin-top: 40px;
  color: #777;
}
# Javascript
# document.addEventListener("DOMContentLoaded", () => {
  const button = document.getElementById("actionButton");
  const message = document.getElementById("message");

  button.addEventListener("click", () => {
    const phrases = [
      "Eureka!",
      "Another idea unlocked.",
      "Innovation activated.",
      "You're on a roll.",
      "Breakthrough achieved."
    ];

    const random = phrases[Math.floor(Math.random() * phrases.length)];
    message.textContent = random;
  });
});
