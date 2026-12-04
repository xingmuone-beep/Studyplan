
<!DOCTYPE html>
<html lang="zh-TW">
    <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>專注讀書計畫 - 登入</title>
  <style>
    /* 1. 顏色系統公式 (60-30-10 護眼配色) */
    :root {
      --bg-60: #F4F5F0;       /* 60% 米白紙張背景 */
      --card-30: #FFFFFF;     /* 30% 純白卡片 */
      --accent-10: #4A7C59;   /* 10% 專注森林綠 */
      --accent-hover: #3A6346;
      --text-main: #2C332E;
      --text-sub: #6C7570;
      --border-color: #DCE0DC;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    /* 2. 置中排版公式 (Flexbox 垂直水平置中) */
    body {
      background-color: var(--bg-60);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 16px; /* 8pt 網格間距 */
    }

    /* 3. 登入卡片與同心圓角公式 */
    .login-card {
      background: var(--card-30);
      width: 100%;
      max-width: 400px;
      padding: 32px 24px; /* 上下 32px, 左右 24px */
      border-radius: 24px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.06);
    }

    .header {
      text-align: center;
      margin-bottom: 24px;
    }

    /* 模組化字級公式: 基準 16px * 1.5 = 24px */
    .header h1 {
      font-size: 24px;
      margin-bottom: 8px;
      color: var(--accent-10);
    }

    .header p {
      font-size: 14px;
      color: var(--text-sub);
    }

    /* 表單元件間距 */
    .input-group {
      margin-bottom: 16px;
      position: relative;
    }

    .input-group label {
      display: block;
      font-size: 14px;
      font-weight: 600;
      margin-bottom: 8px;
    }

    /* 手機觸控高度公式: 48px + 字體 16px 防自動縮放 */
    .input-group input {
      width: 100%;
      height: 48px;
      padding: 0 16px;
      font-size: 16px;
      border: 1.5px solid var(--border-color);
      border-radius: 12px;
      outline: none;
      transition: border-color 0.2s;
    }

    .input-group input:focus {
      border-color: var(--accent-10);
    }

    /* 顯示/隱藏密碼按鈕 */
    .toggle-pwd {
      position: absolute;
      right: 16px;
      top: 38px;
      background: none;
      border: none;
      color: var(--text-sub);
      font-size: 14px;
      cursor: pointer;
    }

    /* 10% 強調色主按鈕 */
    .btn-primary {
      width: 100%;
      height: 48px;
      background-color: var(--accent-10);
      color: white;
      font-size: 16px;
      font-weight: bold;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      margin-top: 8px;
      transition: background 0.2s;
    }

    .btn-primary:active {
      background-color: var(--accent-hover);
      transform: scale(0.98); /* 點擊微縮小回饋感 */
    }

    .switch-mode {
      text-align: center;
      margin-top: 24px;
      font-size: 14px;
      color: var(--text-sub);
    }

    .switch-mode span {
      color: var(--accent-10);
      font-weight: bold;
      cursor: pointer;
      text-decoration: underline;
    }

    /* 登入後的簡易歡迎畫面 (模擬跳轉) */
    .hidden {
      display: none;
    }
  </style>
</head>
<body>

  <!-- 登入 / 註冊區塊 -->
  <div class="login-card" id="auth-box">
    <div class="header">
      <h1 id="form-title"> 讀書空間 </h1>
      <p id="form-subtitle">登入</p>
    </div>

    <form id="auth-form">
      <div class="input-group">
        <label for="username">學習者暱稱 / 帳號</label>
        <input type="text" id="username" placeholder="請輸入你的名字/帳號" required>
      </div>

      <div class="input-group">
        <label for="password">密碼</label>
        <input type="password" id="password" placeholder="請輸入密碼 " minlength="4" required>
        <button type="button" class="toggle-pwd" onclick="togglePassword()">顯示</button>
      </div>

      <button type="submit" class="btn-primary" id="submit-btn">開始今日讀書</button>
    </form>

    <div class="switch-mode">
      <p id="switch-text">尚未建立帳號：<span onclick="toggleMode()">點此建立新帳號</span></p>
    </div>
  </div>

  <!-- 登入成功後的畫面預覽 -->
  <div class="login-card hidden" id="dashboard-box" style="text-align: center;">
    <h1 style="color: var(--accent-10); margin-bottom: 16px;">🎉 歡迎回來！</h1>
    <p id="welcome-user" style="font-size: 18px; margin-bottom: 24px;"></p>
    <p style="color: var(--text-sub); font-size: 14px; margin-bottom: 24px;">
      開始
      </p>
    <button class="btn-primary" style="background-color: #888;" onclick="logout()">登出帳號</button>
  </div>

  <script>
    let isRegisterMode = false;

    // 1. 網頁載入時檢查是否已經登入過 (LocalStorage 記憶公式)
    window.onload = function() {
      const savedUser = localStorage.getItem('studyApp_user');
      if (savedUser) {
        showDashboard(savedUser);
      }
    };

    // 2. 切換「登入」與「註冊」文字
    function toggleMode() {
      isRegisterMode = !isRegisterMode;
      document.getElementById('form-title').innerText = isRegisterMode ? '🌱 建立讀書帳號' : '📚 專注讀書計畫';
      document.getElementById('submit-btn').innerText = isRegisterMode ? '註冊並開始' : '開始今日讀書';
      document.getElementById('switch-text').innerHTML = isRegisterMode 
        ? '已經有帳號了？<span onclick="toggleMode()">返回登入</span>' 
        : '還沒有帳號？<span onclick="toggleMode()">建立新帳號</span>';
    }

    // 3. 密碼顯示 / 隱藏切換
    function togglePassword() {
      const pwdInput = document.getElementById('password');
      const toggleBtn = document.querySelector('.toggle-pwd');
      if (pwdInput.type === 'password') {
        pwdInput.type = 'text';
        toggleBtn.innerText = '隱藏';
      } else {
        pwdInput.type = 'password';
        toggleBtn.innerText = '顯示';
      }
    }

    // 4. 處理表單送出與本機存檔
    document.getElementById('auth-form').addEventListener('submit', function(e) {
      e.preventDefault(); // 防止網頁重新整理
      const username = document.getElementById('username').value.trim();
      const password = document.getElementById('password').value;

      if (username && password.length >= 4) {
        // 將帳號存入手機瀏覽器記憶空間
        localStorage.setItem('studyApp_user', username);
        showDashboard(username);
      }
    });

    // 5. 切換畫面函數
    function showDashboard(username) {
      document.getElementById('auth-box').classList.add('hidden');
      document.getElementById('dashboard-box').classList.remove('hidden');
      document.getElementById('welcome-user').innerText = `你好，${username}`;
    }

    function logout() {
      localStorage.removeItem('studyApp_user');
      document.getElementById('dashboard-box').classList.add('hidden');
      document.getElementById('auth-box').classList.remove('hidden');
      document.getElementById('auth-form').reset();
    }
  </script>

</body>
</html>
