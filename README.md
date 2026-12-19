
<!DOCTYPE html>
<html>
<head>
    <title>Share Market Project</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>📈 Share Market Dashboard</h1>
        <p>Track Stock Prices and Market Performance</p>
    </header>

    <div class="container">
        <h2>Stock Market Overview</h2>

        <input type="text" id="search"
        placeholder="Search company..."
        onkeyup="searchStock()">

        <table id="stockTable">
            <tr>
                <th>Company</th>
                <th>Price (₹)</th>
                <th>Change</th>
            </tr>

            <tr>
                <td>Reliance</td>
                <td>1250</td>
                <td class="green">+2.5%</td>
            </tr>

            <tr>
                <td>TCS</td>
                <td>3400</td>
                <td class="red">-1.2%</td>
            </tr>

            <tr>
                <td>Infosys</td>
                <td>1800</td>
                <td class="green">+1.8%</td>
            </tr>

            <tr>
                <td>HDFC Bank</td>
                <td>1650</td>
                <td class="green">+0.9%</td>
            </tr>
        </table>
    </div>

    <footer>
        <p>Share Market Management System | Student Project</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
