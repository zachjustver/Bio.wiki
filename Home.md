`<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <title>بیوگرافی Zach Justver</title>
  <style>
    body {
      font-family: Tahoma, sans-serif;
      direction: rtl;
      text-align: right;
      background: #111;
      color: #eee;
      margin: 0;
      padding: 0;
    }
    .container {
      max-width: 600px;
      margin: 40px auto;
      background: #222;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 0 20px rgba(255,0,0,0.4);
    }
    img {
      width: 150px;
      border-radius: 50%;
      display: block;
      margin: 0 auto 20px;
    }
    h1, h2 {
      text-align: center;
      color: #ff4444;
    }
    p {
      line-height: 1.8;
    }
    .roles {
      background: #333;
      padding: 10px;
      border-radius: 8px;
      margin-top: 10px;
    }
  </style>
</head>
<body>
  <div class="container">
    <img id="photo" src="" alt="Zach Justver">
    <h1 id="artist_name"></h1>
    <h2 id="name"></h2>
    <p><b>سن:</b> <span id="age"></span></p>
    <p><b>سال تولد:</b> <span id="birth_year"></span></p>
    <p><b>ملیت:</b> <span id="nationality"></span></p>
    <div class="roles">
      <b>نقش‌ها:</b>
      <span id="roles"></span>
    </div>
  </div>

  <script>
    // JSON داخل خود فایل
    const bio = {
      "name": "آرش پورجواد",
      "artist_name": "Zach Justver",
      "age": 19,
      "birth_year": 2006,
      "roles": [
        "ریمیکسر",
        "آهنگ‌ساز",
        "رپر",
        "تنظیم",
        "ترانه‌سرایی",
        "طراحی کاور آهنگ"
      ],
      "nationality": "ایرانی",
      "photo": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcShZAi2W1XQpEsKFRh3ciDmbQ6bcLUoK1kU2g&s"
    };

    // نمایش در HTML
    document.getElementById("photo").src = bio.photo;
    document.getElementById("artist_name").textContent = bio.artist_name;
    document.getElementById("name").textContent = bio.name;
    document.getElementById("age").textContent = bio.age + " سال";
    document.getElementById("birth_year").textContent = bio.birth_year;
    document.getElementById("nationality").textContent = bio.nationality;
    document.getElementById("roles").textContent = bio.roles.join("، ");
  </script>
</body>
</html>`