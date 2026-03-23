# ULTIMANOTICIAMEXICO
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Noticias Hoy</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            margin: 0;
        }
        header {
            background-color: #c40000;
            color: white;
            padding: 15px;
            text-align: center;
            font-size: 28px;
            font-weight: bold;
        }
        .container {
            width: 80%;
            margin: 20px auto;
            background: white;
            padding: 20px;
            box-shadow: 0px 0px 10px rgba(0,0,0,0.2);
        }
        .categoria {
            color: gray;
            font-size: 14px;
        }
        .titulo {
            font-size: 26px;
            font-weight: bold;
            margin-top: 10px;
        }
        .contenido {
            font-size: 18px;
            margin-top: 15px;
            line-height: 1.6;
        }
        .breaking {
            background: yellow;
            color: black;
            padding: 5px;
            font-weight: bold;
            display: inline-block;
        }
        .botones {
            margin-top: 25px;
            text-align: center;
        }
        button {
            padding: 12px 25px;
            font-size: 16px;
            margin: 10px;
            border: none;
            cursor: pointer;
            border-radius: 5px;
            transition: 0.3s;
        }
        .aceptar {
            background-color: #28a745;
            color: white;
        }
        .aceptar:hover {
            background-color: #218838;
        }
        .rechazar {
            background-color: #dc3545;
            color: white;
        }
        .rechazar:hover {
            background-color: #c82333;
        }
        .mensaje {
            margin-top: 20px;
            font-size: 20px;
            text-align: center;
            font-weight: bold;
        }
    </style>
</head>
<body>

<header>ÚLTIMA HORA</header>

<div class="container">
    <div class="categoria">Entretenimiento • Ahora</div>
    <div class="titulo">
        <span class="breaking">EXCLUSIVA</span> Misteriosa invitación sorprende a joven especial
    </div>

    <div class="contenido">
        Fuentes cercanas reportan que una persona muy interesante está siendo invitada 
        a una salida fuera de lo común.

        Según informes, el plan incluye buena compañía, risas y un momento agradable 
        que promete ser inolvidable.

        El responsable de esta invitación ha declarado:
        <br><br>
        <strong>"¿Te gustaría salir conmigo este fin de semana?"</strong>
    </div>

    <div class="botones">
        <button class="aceptar" onclick="aceptar()">Aceptar 💚</button>
        <button class="rechazar" onclick="rechazar()">Rechazar 💔</button>
    </div>

    <div class="mensaje" id="mensaje"></div>
</div>

<script>
function aceptar() {
    document.getElementById("mensaje").innerHTML = "¡Sabía que dirías que sí! 😄 Prepárate para una salida increíble.";
}

function rechazar() {
    document.getElementById("mensaje").innerHTML = "😢 Última hora: el corazón del invitador ha sido ligeramente afectado... pero seguirá intentando.";
}
</script>

</body>
</html>
