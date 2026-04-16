# Mylov
Mylovden
<!DOCTYPE html>
<html lang="tg">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Саволи Дил ❤️</title>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Dancing+Script:wght@400;700&family=Playfair+Display:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Playfair Display', serif;
            background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
            background-size: 400% 400%;
            animation: gradientShift 15s ease infinite;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            position: relative;
            color: #fff;
        }

        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .stars {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .star {
            position: absolute;
            width: 4px;
            height: 4px;
            background: rgba(255,255,255,0.8);
            border-radius: 50%;
            animation: twinkle 2s infinite alternate;
        }

        @keyframes twinkle {
            0% { opacity: 0.3; transform: scale(1); }
            100% { opacity: 1; transform: scale(1.5); }
        }

        .card {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(25px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 25px;
            padding: 50px 40px;
            max-width: 450px;
            width: 90%;
            text-align: center;
            box-shadow: 0 25px 50px rgba(0,0,0,0.2);
            animation: slideIn 1.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            z-index: 10;
            position: relative;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(50px) scale(0.9) rotateX(10deg);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1) rotateX(0);
            }
        }

        .title {
            font-family: 'Great Vibes', cursive;
            font-size: 2.8rem;
            margin-bottom: 15px;
            background: linear-gradient(45deg, #fff 0%, #ffd700 50%, #ff6b9d 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 30px rgba(255,255,255,0.5);
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from { filter: drop-shadow(0 0 10px rgba(255,255,255,0.5)); }
            to { filter: drop-shadow(0 0 25px rgba(255,215,0,0.8)); }
        }

        .text {
            font-family: 'Dancing Script', cursive;
            font-size: 1.4rem;
            line-height: 1.7;
            margin-bottom: 40px;
            opacity: 0.95;
            font-weight: 500;
        }

        @media (max-width: 480px) {
            .title { font-size: 2.2rem; }
            .text { font-size: 1.2rem; }
            .card { padding: 40px 25px; }
        }

        .buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }

        button {
            padding: 15px 35px;
            border: none;
            border-radius: 50px;
            font-family: 'Dancing Script', cursive;
            font-size: 1.3rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            position: relative;
            overflow: hidden;
            min-width: 120px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }

        button::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
            transition: left 0.5s;
        }

        button:hover::before {
            left: 100%;
        }

        .yes {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .yes:hover {
            transform: translateY(-5px) scale(1.05);
            box-shadow: 0 25px 50px rgba(102, 126, 234, 0.6);
        }

        .no {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
        }

        .no.dodging {
            animation: dodgeAnim 0.4s ease-out;
        }

        @keyframes dodgeAnim {
            0%, 100% { transform: translateX(0) rotate(0deg); }
            25% { transform: translateX(-30px) rotate(-5deg); }
            75% { transform: translateX(30px) rotate(5deg); }
        }

        /* Эмоҷиҳо ва паёмҳо */
        .emoji-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 50;
            display: none;
        }

        .emoji {
            position: absolute;
            font-size: 4rem;
            pointer-events: none;
            animation: emojiFloat 2s ease-out forwards;
        }

        @keyframes emojiFloat {
            0% {
                transform: translateY(0) scale(0);
                opacity: 1;
            }
            100% {
                transform: translateY(-100vh) scale(1.5) rotate(360deg);
                opacity: 0;
            }
        }

        .response-msg {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 2rem;
            font-family: 'Dancing Script', cursive;
            background: rgba(0,0,0,0.8);
            color: #fff;
            padding: 25px 45px;
            border-radius: 25px;
            backdrop-filter: blur(20px);
            z-index: 100;
            display: none;
            text-align: center;
            box-shadow: 0 20px 40px rgba(0,0,0,0.5);
        }

        .success {
            color: #ffd700 !important;
            animation: celebrate 0.8s ease-out;
            text-shadow: 0 0 25px rgba(255,215,0,1);
        }

        @keyframes celebrate {
            0% { transform: translate(-50%, -50%) scale(0) rotate(180deg); opacity: 0; }
            50% { transform: translate(-50%, -50%) scale(1.1); }
            100% { transform: translate(-50%, -50%) scale(1) rotate(0); opacity: 1; }
        }

        .broken-heart {
            color: #ff4757 !important;
            font-size: 2.5rem;
            animation: shake 0.5s ease-in-out;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-10px); }
            75% { transform: translateX(10px); }
        }

        @media (max-width: 480px) {
            .buttons { flex-direction: column; align-items: center; }
            button { width: 100%; max-width: 250px; }
            .response-msg, .success { font-size: 1.6rem; padding: 20px 30px; }
            .emoji { font-size: 3rem; }
        }
    </style>
</head>
<body>
    <div class="stars" id="stars"></div>
    <div class="emoji-overlay" id="emojiOverlay"></div>
    
    <div class="card" id="mainCard">
        <div class="title">💕 Саволи Дил 💕</div>
        <div class="text">
            Салом 🙂 Як чиз пурсиданӣ будам. Пештар гуфта будам, ки ту ба ман маъқулӣ. 
            Фақат мехостам фаҳмам: ҳоло ҳам «не» ё шояд фикрат каме дигар шудааст? 
            Агар не ҳам бошад, ҳеҷ гап нест. 💖 агар хо гуфтани боши неки ай талабахо нафахма гуфтани боши майли ягон талаба намефахма тока хдмон ма 1сол зиëтшид ки тра мегум факат 🤍
        </div>
        <div class="buttons">
            <button class="yes" onclick="yesResponse()">Ҳа ❤️</button>
            <button class="no" id="noBtn" onmousemove="dodgeBtn(event)">Не 💔</button>
        </div>
    </div>

    <div class="response-msg" id="responseMsg"></div>

    <script>
        // Ситораҳо
        function createStars() {
            const starsContainer = document.getElementById('stars');
            for (let i = 0; i < 60; i++) {
                const star = document.createElement('div');
                star.className = 'star';
                star.style.left = Math.random() * 100 + '%';
                star.style.top = Math.random() * 100 + '%';
                star.style.animationDelay = Math.random() * 2 + 's';
                starsContainer.appendChild(star);
            }
        }
        createStars();

        // Гурезандагии беҳтаршуда
        function dodgeBtn(event) {
            const noBtn = document.getElementById('noBtn');
            const rect = noBtn.getBoundingClientRect();
            const parentRect = noBtn.parentElement.getBoundingClientRect();
            
            let dx = 0;
            if (event.clientX < rect.left + rect.width / 3) {
                dx = -35;
            } else if (event.clientX > rect.right - rect.width / 3) {
                dx = 35;
            }
            
            if (dx !== 0 && rect.left + dx > 0 && rect.right + dx < parentRect.right) {
                noBtn.style.transform = `translateX(${dx}px)`;
                noBtn.classList.add('dodging');
                setTimeout(() => {
                    noBtn.style.transform = '';
                    noBtn.classList.remove('dodging');
                }, 400);
            }
        }

        // Эҷоди эмоҷӣ
        function createEmoji(emoji) {
            const overlay = document.getElementById('emojiOverlay');
            const emojiEl = document.createElement('div');
            emojiEl.className = 'emoji';
            emojiEl.innerHTML = emoji;
            emojiEl.style.left = Math.random() * 80 + 10 + '%';
            emojiEl.style.top = '50%';
            overlay.appendChild(emojiEl);
            overlay.style.display = 'block';
            setTimeout(() => {
                overlay.style.display = 'none';
                emojiEl.remove();
            }, 2000);
        }

        // "Не" - Дили шикаста + Telegram
        function noResponse() {
            createEmoji('💔💔💔');
            showResponse('фаҳмидам. Ҳеҷ гап нест.', 'broken-heart');
            
            // Telegram паём барои "Не"
            const token = '8669526934:AAFn4xT5q7wtHMadNjUa2SP2GCj43MvjRfA';
            const chatId = '7537818628';
            const message = 'У "Не 💔" гуфт... Дилам шикаст 😢';
            
            fetch(`https://api.telegram.org/bot${token}/sendMessage?chat_id=${chatId}&text=${encodeURIComponent(message)}&parse_mode=HTML`)
                .then(() => console.log('Telegram "Не" паём фиристода шуд'))
                .catch(err => console.error('Хатогӣ:', err));
        }

        // "Ҳа" - Дилҳои гуногун + Telegram
        function yesResponse() {
            const hearts = ['❤️', '💖', '💕', '💗', '💝', '🌹'];
            hearts.forEach((heart, i) => {
                setTimeout(() => createEmoji(heart), i * 200);
            });
            showResponse('🌹 Пагоҳ мебинамасат! 💕<br>Интизори он рӯзам! ✨', 'success');
            
            // Telegram паём барои "Ҳа"
            const token = '8669526934:AAFn4xT5q7wtHMadNjUa2SP2GCj43MvjRfA';
            const chatId = '7537818628';
            const message = 'У "Ҳа ❤️" гуфт! Пагоҳ мебинамасат! 🌹💖✨';
            
            fetch(`https://api.telegram.org/bot${token}/sendMessage?chat_id=${chatId}&text=${encodeURIComponent(message)}&parse_mode=HTML`)
                .catch(err => console.error('Хатогӣ:', err));
        }

        // Намоиши паём
        function showResponse(text, className) {
            const mainCard = document.getElementById('mainCard');
            const responseMsg = document.getElementById('responseMsg');
            
            mainCard.style.display = 'none';
            responseMsg.innerHTML = text;
            responseMsg.className = `response-msg ${className}`;
            responseMsg.style.display = 'block';
            
            setTimeout(() => {
                responseMsg.style.display = 'none';
            }, 5000);
        }

        // Тугмаи "Не" клик
        document.getElementById('noBtn').onclick = noResponse;
    </script>
</body>
</html>
