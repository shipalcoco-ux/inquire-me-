<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cat Inquiry Form 🐱</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="container">
    <h1>🐾 Send a Message Meow! 🐾</h1>
    <p class="subtitle">We’d love to hear from you 💌🐱</p>

    <form id="inquiryForm">
      <label>🐱 Your Name</label>
      <input type="text" placeholder="Kitty Name..." required />

      <label>📧 Email</label>
      <input type="email" placeholder="youremail@meow.com" required />

      <label>💬 Your Message</label>
      <textarea placeholder="Type your message here nya~" required></textarea>

      <button type="submit">Send Message 🐾</button>
    </form>

    <p class="footer">Made with love & cats 💖🐈</p>
  </div>

  <script src="script.js"></script>
</body>
</html>body {
  margin: 0;
  font-family: "Comic Sans MS", "Poppins", sans-serif;
  background: linear-gradient(135deg, #ffd6e8, #ffeaf4);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.container {
  background: #fff0f6;
  padding: 30px;
  border-radius: 25px;
  width: 90%;
  max-width: 400px;
  box-shadow: 0 10px 25px rgba(255, 182, 193, 0.4);
  text-align: center;
}

h1 {
  color: #ff69b4;
  margin-bottom: 5px;
}

.subtitle {
  font-size: 14px;
  color: #c71585;
  margin-bottom: 20px;
}

label {
  display: block;
  text-align: left;
  margin: 10px 0 5px;
  color: #d63384;
  font-size: 14px;
}

input, textarea {
  width: 100%;
  padding: 10px;
  border-radius: 12px;
  border: 2px solid #ffc0cb;
  outline: none;
  font-size: 14px;
  background-color: #fff;
  transition: 0.3s;
}

input:focus, textarea:focus {
  border-color: #ff69b4;
  box-shadow: 0 0 8px #ffb6c1;
}

textarea {
  resize: none;
  height: 80px;
}

button {
  margin-top: 15px;
  width: 100%;
  padding: 12px;
  border: none;
  border-radius: 20px;
  background: #ff69b4;
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background: #ff85c1;
  transform: scale(1.05);
}

.footer {
  margin-top: 15px;
  font-size: 12px;
  color: #c71585;
}
