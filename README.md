# Books-site
Мій сайт про книги

<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BOOKS — Світ книг</title>
<style>
* {
    box-sizing: border-box;
}
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f1eb;
    color: #292929;
}
header {
    background: #263b32;
    color: white;
    text-align: center;
    padding: 35px 15px;
}
header h1 {
    font-size: 42px;
    margin: 0;
    letter-spacing: 5px;
}
nav {
    background: #1b2c25;
    padding: 15px;
    text-align: center;
}
nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
}
.hero {
    text-align: center;
    padding: 55px 20px;
    background: #dce5d9;
}
.hero h2 {
    font-size: 32px;
}
.hero p {
    font-size: 18px;
}
.books {
    padding: 35px 20px;
    text-align: center;
}
.book-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}
.book {
    background: white;
    padding: 25px;
    width: 230px;
    border-radius: 12px;
    box-shadow: 0 3px 10px #0001;
}
.book .emoji {
    font-size: 55px;
}
.book h3 {
    color: #365c46;
}
.about {
    background: #e4e8df;
    padding: 35px;
    text-align: center;
}
footer {
    background: #263b32;
    color: white;
    text-align: center;
    padding: 20px;
}
</style>
</head>
<body>

<header>
    <h1>BOOKS</h1>
    <p>Твій світ цікавих історій</p>
</header>

<nav>
    <a href="#home">Головна</a>
    <a href="#books">Книги</a>
    <a href="#about">Про нас</a>
</nav>

<section class="hero" id="home">
    <h2>Ласкаво просимо у світ книг!</h2>
    <p>Відкривай нові історії, мандруй світами та знаходь улюблених героїв.</p>
</section>

<section class="books" id="books">
    <h2>Популярні книги</h2>
    <div class="book-list">

        <div class="book">
            <div class="emoji">📖</div>
            <h3>Пригоди</h3>
            <p>Захопливі подорожі та неймовірні відкриття.</p>
        </div>

        <div class="book">
            <div class="emoji">🪄</div>
            <h3>Фантастика</h3>
            <p>Чарівні світи, магія та незвичайні події.</p>
        </div>

        <div class="book">
            <div class="emoji">❤️</div>
            <h3>Романтика</h3>
            <p>Історії про дружбу, кохання та почуття.</p>
        </div>

    </div>
</section>

<section class="about" id="about">
    <h2>Про наш сайт</h2>
    <p>BOOKS — це місце для тих, хто любить читати та відкривати нові світи.</p>
    <p>Книги допомагають мріяти, навчатися та розвивати уяву!</p>
</section>

<footer>
    <p>© 2026 BOOKS | Світ книг</p>
    <p>Створено для навчального проєкту</p>
</footer>

</body>
</html>
