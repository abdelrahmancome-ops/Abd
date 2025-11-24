<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sign Up</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">LOGO.</div>

    <nav>
        <a href="#">Home</a>
        <a href="#">Blog</a>
        <a href="#">Services</a>
        <a href="#">About</a>
    </nav>

    <div class="auth-buttons">
        <button class="btn-light">Sign In</button>
        <button class="btn-dark">Sign Up</button>
    </div>
</header>

<section class="form-section">

    <p class="login-text">Have an account? <a href="#">Login</a></p>

    <h2>Sign Up</h2>

    <form>
        <div class="two-cols">
            <div class="input-box">
                <span class="icon">👤</span>
                <input type="text" placeholder="Firstname">
            </div>

            <div class="input-box">
                <span class="icon">👤</span>
                <input type="text" placeholder="Lastname">
            </div>
        </div>

        <div class="input-box">
            <span class="icon">✉️</span>
            <input type="email" placeholder="Email">
        </div>

        <div class="input-box">
            <span class="icon">🔒</span>
            <input type="password" placeholder="Password">
        </div>

        <button class="register-btn">Register</button>

        <div class="bottom-links">
            <label><input type="checkbox"> Remember Me</label>
            <a href="#" class="terms">Terms & conditions</a>
        </div>
    </form>
</section>

</body> 
<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: linear-gradient(to bottom, #d18b52, #1b2f46);
    height: 100vh;
    color: #fff;
}

/* ---------- NAVBAR ---------- */
header {
    width: 100%;
    padding: 20px 60px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 24px;
    font-weight: bold;
}

nav a {
    margin: 0 15px;
    color: #fff;
    text-decoration: none;
    font-size: 16px;
}

.auth-buttons button {
    margin-left: 10px;
    padding: 10px 22px;
    border-radius: 30px;
    border: none;
    cursor: pointer;
}

.btn-light {
    background: #ffffff50;
}

.btn-dark {
    background: #ffffff80;
}

/* ---------- FORM SECTION ---------- */
.form-section {
    width: 100%;
    max-width: 550px;
    margin: auto;
    margin-top: 40px;
    text-align: center;
}

.login-text {
    margin-bottom: 10px;
}

.form-section h2 {
    margin-bottom: 25px;
    font-size: 32px;
}

.two-cols {
    display: flex;
    gap: 10px;
}

.input-box {
    display: flex;
    align-items: center;
    background: #ffffff50;
    margin: 10px 0;
    padding: 12px 18px;
    border-radius: 30px;
}

.input-box .icon {
    margin-right: 10px;
}

.input-box input {
    width: 100%;
    border: none;
    background: transparent;
    outline: none;
    color: #fff;
    font-size: 16px;
}

.register-btn {
    width: 100%;
    padding: 12px;
    background: #ffffff90;
    border: none;
    border-radius: 30px;
    margin-top: 15px;
    cursor: pointer;
}

.bottom-links {
    margin-top: 15px;
    display: flex;
    justify-content: space-between;
}

.bottom-links a {
    color: #fff;
    text-decoration: none;
}
<style\>
</html>