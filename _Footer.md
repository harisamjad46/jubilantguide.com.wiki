<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Casino Gallery</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0; padding: 0;
      background: #f2f2f2;
      text-align: center;
    }
    h1 { margin: 20px 0; color: #333; }
    .gallery {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 20px;
      padding: 20px;
    }
    .card {
      background: white;
      border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      width: 300px;
      overflow: hidden;
      transition: transform 0.3s;
    }
    .card:hover {
      transform: scale(1.05);
    }
    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }
    .card p {
      padding: 10px;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <h1>Casino Pictures Gallery</h1>

  <div class="gallery">
    <div class="card">
      <img src="https://images.unsplash.com/photo-1605727212331-2d59c68aa7b2?auto=format&fit=crop&w=800&q=80" alt="Casino Slot Machine">
      <p>Slot Machine</p>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1616595073442-30c3b1d88b0b?auto=format&fit=crop&w=800&q=80" alt="Casino Poker Table">
      <p>Poker Table</p>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1603052875853-4306a5f93d57?auto=format&fit=crop&w=800&q=80" alt="Casino Roulette">
      <p>Roulette</p>
    </div>
  </div>

</body>
</html>
