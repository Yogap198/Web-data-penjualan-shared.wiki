Welcome to the Web-data-penjualan-shared wiki!
<!DOCTYPE html>
<html>
  <head>
    <title>Redirecting...</title>
    <meta http-equiv="refresh" content="0; URL=login.html" />
  </head>
  <body></body>
</html>
<!DOCTYPE html>
<html>
<head>
  <title>Login - Penjualan</title>
  <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-auth-compat.js"></script>
  <script src="firebase.js"></script>
</head>
<body>
  <h2>Login</h2>
  <input type="email" id="email" placeholder="Email" />
  <input type="password" id="password" placeholder="Password" />
  <button onclick="login()">Login</button>
  <script>
    function login() {
      const email = document.getElementById('email').value;
      const password = document.getElementById('password').value;
      firebase.auth().signInWithEmailAndPassword(email, password)
        .then(() => window.location.href = 'dashboard.html')
        .catch(e => alert('Login gagal: ' + e.message));
    }
  </script>
</body>
</html>
<!DOCTYPE html>
<html>
<head>
  <title>Dashboard</title>
  <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-auth-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-firestore-compat.js"></script>
  <script src="firebase.js"></script>
</head>
<body>
  <h2>Dashboard</h2>
  <button onclick="logout()">Logout</button>
  <script src="app.js"></script>
</body>
</html>
// Ganti konfigurasi berikut dengan milikmu dari Firebase Console
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "SENDER_ID",
  appId: "APP_ID"
};
firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.firestore();
function logout() {
  firebase.auth().signOut().then(() => {
    window.location.href = 'login.html';
  });
}
# Shared Web Penjualan

Aplikasi web sederhana untuk dua orang mencatat penjualan, pengeluaran, dan stok barang.

## Fitur
- Login email/password (Firebase)
- Input penjualan dan pengeluaran
- Rekap laba rugi dan stok

