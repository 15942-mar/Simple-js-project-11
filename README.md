# Simple-js-project-11
<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مشروع بسيط</title>
  <style>
    body {
      font-family: sans-serif;
      background: #f4f4f4;
      padding: 20px;
      direction: rtl;
      text-align: center;
    }
    .card {
      background: #fff;
      padding: 20px;
      margin: auto;
      width: 300px;
      border-radius: 15px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    button {
      padding: 10px 20px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      margin-top: 10px;
    }
  </style>
</head>
<body>
  <div class="card">
    <h2>مشروع بسيط بلغة JavaScript</h2>
    <p id="msg">اضغط على الزر لعرض رسالة</p>
    <button onclick="showMessage()">اضغط هنا</button>
  </div>

  <script>
    function showMessage() {
      document.getElementById('msg').innerText = 'تم تشغيل الجافاسكريبت بنجاح!';
    }
  </script>
</body>
</html>
