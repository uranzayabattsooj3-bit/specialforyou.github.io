<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Sorry 🥺</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #ffd6e8; /* baby pink */
            background-image: url("download.jpg");
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            overflow: hidden;
        }

        .box {
            text-align: center;
            position: relative;
        }

        h1 {
            margin-bottom: 25px;
        }

        button {
            font-size: 20px;
            padding: 10px 25px;
            margin: 10px;
            cursor: pointer;
            border: none;
            border-radius: 8px;
            position: relative;
        }

        #yes {
            background-color: #ff6fa5;
            color: white;
            transition: all 0.3s ease;
        }

        #no {
            background-color: #ddd;
            position: absolute;
        }

        #heart {
            display: none;
            font-size: 100px;
            margin-top: 30px;
            animation: heartbeat 1s infinite;
        }

        @keyframes heartbeat {
            0%   { transform: scale(1); }
            25%  { transform: scale(1.2); }
            50%  { transform: scale(1); }
            75%  { transform: scale(1.2); }
            100% { transform: scale(1); }
        }

        @keyframes bounce {
            0%   { transform: translateY(0); }
            50%  { transform: translateY(-20px); }
            100% { transform: translateY(0); }
        }

        .jump {
            animation: bounce 0.6s infinite;
        }
    </style>
</head>
<body>

<div class="box">
    <h1>Намайг уучлаарай гуйжийййййййн 🥺</h1>

    <button id="yes">Yes</button>
    <button id="no">No</button>

    <div id="heart" class="jump">❤️</div>
</div>

<script>
    const noBtn = document.getElementById("no");
    const yesBtn = document.getElementById("yes");
    const heart = document.getElementById("heart");

    // No товч зугтаах
    noBtn.addEventListener("mouseenter", () => {
        const x = Math.random() * (window.innerWidth - 100);
        const y = Math.random() * (window.innerHeight - 50);

        noBtn.style.left = x + "px";
        noBtn.style.top = y + "px";
    });

    // Yes дарвал зүрх гарна
    yesBtn.addEventListener("click", () => {
        heart.style.display = "block";
        yesBtn.style.display = "none";
        noBtn.style.display = "none";
    });
</script>

</body>
</html>
