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
    <h1>Welcome to Second Innings</h1>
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
    <section>
      <h2>Contact Us</h2>
      <form action="#" method="post">
        <label for="name">Name:</label><br />
        <input type="text" id="name" name="name" required /><br /><br />

        <label for="email">Email:</label><br />
        <input type="email" id="email" name="email" required /><br /><br />

        <label for="address">Address:</label><br />
        <input type="text" id="address" name="address" /><br /><br />

        <label for="phone">Phone Number:</label><br />
        <input type="tel" id="phone" name="phone" pattern="[0-9]{10}" required /><br /><br />

        <button type="submit">Submit</button>
      </form>
    </section>
  </main>

  <footer>
    <p>&copy; 2025 Second Innings – All Sports | Play On. Pass It On.</p>
  </footer>

</body>
</html>
