<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Second Innings – Home</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>

  <header>
    <h1>Welcome to Contact Us</h1>
    <p>Your one-stop shop for jerseys, shoes, and gear across all sports!</p>
  </header>

  <nav>
    <ul>
      <li><a href="index.html">Home</a></li>
      <li><a href="jerseys.html">Jerseys</a></li>
      <li><a href="shoes.html">Shoes</a></li>
      <li><a href="gear.html">Gear</a></li>
      
    </ul>
  </nav>

  <main>


    

  <div class="contact-form">
    <h1>Contact Us</h1>
    <label for="name">Full Name:</label>
<input type="text" id="name" name="name" required />

<label for="email">Email Address:</label>
<input type="email" id="email" name="email" required />

<label for="phone">Phone Number:</label>
<input type="tel" id="phone" name="phone" pattern="[0-9]{10}" required />

<label for="message">Message:</label>

<button type="submit">Submit</button>


</body>
</html>
