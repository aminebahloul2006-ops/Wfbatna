# Wfbatna
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Wonder Food Batna</title>
    <script>
        // Adding XSS prevention
        function sanitizeInput(input) {
            const temp = document.createElement('div');
            temp.textContent = input;
            return temp.innerHTML;
        }
    </script>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Welcome to Wonder Food Batna!</h1>
    </header>
    <main>
        <section>
            <h2>Popular Dishes</h2>
            <ul>
                <li>Dish 1</li>
                <li>Dish 2</li>
            </ul>
        </section>
        <form id="searchForm" onsubmit="return false;">
            <input type="text" id="searchInput" placeholder="Search for food..." required>
            <button type="submit">Search</button>
        </form>
    </main>
    <footer>
        <p>&copy; 2026 Wonder Food Batna</p>
    </footer>
    <script>
        document.getElementById('searchForm').onsubmit = function() {
            const query = sanitizeInput(document.getElementById('searchInput').value);
            alert('Searching for: ' + query);
            // Handle search functionality here
            return false; // Prevent form submission
        };
    </script>
</body>
</html>