[nyrex.txt](https://github.com/user-attachments/files/24083790/nyrex.txt)
index.html 

<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nyrex Client Abonnement</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Nyrex Client - Abonnements</h1>
        <p>Wählen Sie Ihr gewünschtes Abonnement für den Nyrex Client</p>
    </header>

    <section class="subscription-options">
        <div class="option">
            <h2>Lifetime-Abonnement</h2>
            <p>Einmalige Zahlung von 15 USD</p>
            <button onclick="window.location.href='https://www.paypal.com/pay?amount=15&item=nyrex_lifetime'">Jetzt kaufen</button>
        </div>
        <div class="option">
            <h2>Monatliches Abonnement</h2>
            <p>Monatlich 10 USD</p>
            <button onclick="window.location.href='https://www.paypal.com/pay?amount=10&item=nyrex_monthly'">Jetzt abonnieren</button>
        </div>
    </section>

    <footer>
        <p>© 2025 Nyrex Client - Alle Rechte vorbehalten.</p>
    </footer>
</body>
</html>

styles.css

/* Grundlegende Stile für die Website */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f9;
    color: #333;
    text-align: center;
    padding: 20px;
}

header {
    background-color: #0056b3;
    color: white;
    padding: 20px 0;
}

header h1 {
    font-size: 2.5em;
}

header p {
    font-size: 1.2em;
    margin-top: 10px;
}

.subscription-options {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin-top: 40px;
}

.option {
    background-color: #fff;
    border: 1px solid #ddd;
    padding: 20px;
    width: 250px;
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.option h2 {
    font-size: 1.8em;
    color: #0056b3;
    margin-bottom: 10px;
}

.option p {
    font-size: 1.1em;
    margin-bottom: 20px;
}

button {
    background-color: #28a745;
    color: white;
    border: none;
    padding: 10px 20px;
    font-size: 1.2em;
    cursor: pointer;
    border-radius: 5px;
}

button:hover {
    background-color: #218838;
}

footer {
    margin-top: 50px;
    font-size: 0.9em;
    color: #777;
}
