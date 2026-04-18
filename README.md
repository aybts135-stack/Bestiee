# Bestiee
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Prachuuu 🌌</title>
    <style>
        body, html {
            margin: 0; padding: 0; width: 100%; height: 100%;
            overflow: hidden; font-family: 'Arial', sans-serif;
            display: flex; justify-content: center; align-items: center;
            background: radial-gradient(circle at center, #1b2735 0%, #090a0f 100%);
        }

        /* Universe Elements */
        .stars {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: transparent url('data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyIiBoZWlnaHQ9IjIiIHZpZXdCb3g9IjAgMCAyIDIiPjxjaXJjbGUgY3g9IjEiIGN5PSIxIiByPSIxIiBmaWxsPSIjRkZGIi8+PC9zdmc+') repeat;
            opacity: 0.3; z-index: 0;
        }

        #flow-container {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            z-index: 1; pointer-events: none;
        }

        .item {
            position: absolute; bottom: -50px;
            animation: floatUp linear forwards;
        }

        @keyframes floatUp {
            0% { transform: translateY(0) rotate(0deg); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(-110vh) rotate(360deg); opacity: 0; }
        }

        /* Glass Card */
        #card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            padding: 40px;
            border-radius: 25px;
            text-align: center;
            color: white;
            z-index: 10;
            max-width: 400px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.5);
        }

        h1 { color: #ff80ab; text-shadow: 0 0 10px rgba(255, 128, 171, 0.5); }
        .question { font-size: 1.2rem; margin: 20px 0; font-weight: bold; }

        .btn-group { display: flex; justify-content: center; gap: 15px; margin-top: 20px; }
        
        button {
            padding: 12px 25px; border: none; border-radius: 25px;
            cursor: pointer; font-weight: bold; transition: 0.3s;
        }

        .yes-btn { background: #ff4081; color: white; }
        .no-btn { background: rgba(255,255,255,0.2); color: white; }
        button:hover { transform: scale(1.1); }
    </style>
</head>
<body>

    <div class="stars"></div>
    <div id="flow-container"></div>

    <div id="card">
        <h1>Happy Birthday Prachuuu! 🎂</h1>
        <p>You make my world sparkle like the stars.</p>
        <div class="question">Will you love being my bestie and wifeyyy?</div>
        
        <div class="btn-group" id="actions">
            <button class="yes-btn" onclick="celebrate()">Yes! 💖</button>
            <button class="no-btn" onclick="notHappy()">No</button>
        </div>
    </div>

    <script>
        const container = document.getElementById('flow-container');
        const icons = ['💜', '❤️', '💍', '🍫', '✨'];

        function spawn(fast = false) {
            const el = document.createElement('div');
            el.className = 'item';
            el.innerText = icons[Math.floor(Math.random() * icons.length)];
            el.style.left = Math.random() * 100 + 'vw';
            el.style.fontSize = (Math.random() * 20 + 20) + 'px';
            const duration = fast ? (Math.random() * 2 + 2) : (Math.random() * 5 + 5);
            el.style.animationDuration = duration + 's';
            container.appendChild(el);
            setTimeout(() => el.remove(), duration * 1000);
        }

        // Slow background flow
        let flow = setInterval(() => spawn(), 600);

        function celebrate() {
            const card = document.getElementById('card');
            card.style.background = "rgba(216, 27, 96, 0.8)";
            
            card.innerHTML = `
                <h1>🎉 YAYYY! 🎉</h1>
                <p>I'm the luckiest person in the galaxy!</p>
                <div class="question">Are you happy with this? 🥰</div>
                <button class="yes-btn" onclick="finalStep()">Very Happy! ✨</button>
            `;

            // Increase flow speed
            clearInterval(flow);
            flow = setInterval(() => spawn(true), 100);
        }

        function notHappy() {
            const card = document.getElementById('card');
            card.innerHTML = `
                <h1>🥺 Oh no...</h1>
                <p>My universe just got a little lonely.</p>
                <button class="no-btn" onclick="location.reload()">Give me another chance? ❤️</button>
            `;
            clearInterval(flow);
        }

        function finalStep() {
            document.getElementById('card').innerHTML = `
                <h1>Me too! 😍</h1>
                <p>Happy Birthday again, Prachuuu!</p>
                <div style="font-size: 50px; margin-top: 15px;">💍🍫❤️💜</div>
            `;
        }
    </script>
</body>
</html>
