# Santiagowwed
esta es mi primera página 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi Primera Página Web</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
            text-align: center;
        }
        h1 {
            color: #333;
        }
        p {
            color: #555;
        }
        button {
            padding: 10px 20px;
            background-color: #4CAF50;
            color: white;
            border: none;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>¡Hola soy Santiago!</h1>
    <p>Esta es mi primera página web.</p>
    <button onclick="saludar()">HAZ CLIC AQUÍ</button>
    
    <script>
        function saludar() {
            alert("¡HOLA! Gracias por visitar mi página 😊");
        }
    </script>
</body>
</html>