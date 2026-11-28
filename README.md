# My-firm<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Garima 🎂</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            min-height: 100vh;
            background: linear-gradient(145deg, #1e1b2e 0%, #2d1b3a 100%);
            font-family: 'Segoe UI', 'Poppins', system-ui, sans-serif;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 16px;
            overflow-x: hidden;
        }
        .birthday-card {
            background: rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 215, 0, 0.3);
            border-radius: 56px;
            padding: 48px 32px;
            max-width: 700px;
            width: 100%;
            text-align: center;
            box-shadow: 0 30px 50px rgba(0, 0, 0, 0.6), 0 0 0 2px rgba(255, 215, 0, 0.1) inset;
            transition: transform 0.3s ease;
            animation: float 5s infinite ease-in-out;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        /* Cake & Candle graphics */
        .cake-container {
            position: relative;
            width: 220px;
            margin: 0 auto 25px;
            filter: drop-shadow(0 12px 10px rgba(0, 0, 0, 0.4));
        }
        .cake {
            position: relative;
            width: 100%;
            height: 110px;
            background: #f7d6a1;
            border-radius: 0 0 25px 25px;
            box-shadow: inset 0 -8px 0 #d4a373, 0 8px 0 #b5835a;
            border: 2px solid #b07d4b;
            border-top: none;
        }
        .cake::before {
            content: "";
            position: absolute;
            top: -22px;
            left: 0;
            width: 100%;
            height: 30px;
            background: #f7d6a1;
            border-radius: 50% / 100% 100% 0 0;
            border: 2px solid #b07d4b;
            border-bottom: none;
            box-sizing: border-box;
        }
        .cake::after {
            content: "";
            position: absolute;
            top: -32px;
            left: 50%;
            transform: translateX(-50%);
            width: 140px;
            height: 32px;
            background: #fae1b3;
            border-radius: 50% / 100% 100% 0 0;
            border: 2px solid #b07d4b;
            border-bottom: none;
            box-sizing: border-box;
        }
        .icing {
            position: absolute;
            top: -16px;
            left: 10%;
            width: 80%;
            height: 26px;
            background: #fff3e0;
            border-radius: 50% / 60% 60% 0 0;
            z-index: 2;
            box-shadow: 0 4px 0 #e0c9a6;
        }
        .candle {
            position: absolute;
            top: -62px;
            left: 50%;
            transform: translateX(-50%);
            width: 16px;
            height: 48px;
            background: linear-gradient(45deg, #ff6b6b, #ee5a5a);
            border-radius: 8px 8px 2px 2px;
            z-index: 5;
            box-shadow: 0 0 0 2px #f1c40f, 0 6px 8px rgba(0, 0, 0, 0.3);
        }
        .candle::before {
            content: "";
            position: absolute;
            top: -18px;
            left: 50%;
            transform: translateX(-50%);
            width: 12px;
            height: 20px;
            background: #ffb347;
            border-radius: 50% 50% 20% 20%;
            filter: blur(1px);
            box-shadow: 0 0 18px #ffaa33, 0 0 35px #ffaa33;
            animation: flicker 0.4s infinite alternate;
        }
        @keyframes flicker {
            0% { transform: translateX(-50%) scale(0.95); opacity: 0.9; box-shadow: 0 0 15px #ffaa33, 0 0 30px #ff8800; }
            100% { transform: translateX(-50%) scale(1.15); opacity: 1; box-shadow: 0 0 25px #ffbb55, 0 0 50px #ffaa33; }
        }

        /* Text styling */
        h1 {
            font-size: 2.8rem;
            font-weight: 800;
            letter-spacing: 2px;
            background: linear-gradient(135deg, #ffe9a7, #ffd966, #f7c948);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 0 25px rgba(255, 215, 0, 0.6);
            margin-bottom: 8px;
            word-break: break-word;
        }
        .birth-date {
            display: inline-block;
            background: #2e1b3b;
            padding: 10px 28px;
            border-radius: 40px;
            font-size: 1.5rem;
            font-weight: 600;
            color: #ffd966;
            border: 1px solid #ffd96680;
            letter-spacing: 1px;
            box-shadow: 0 0 20px #f7c94833;
            margin-bottom: 20px;
            backdrop-filter: blur(5px);
        }
        .message {
            font-size: 1.25rem;
            line-height: 1.8;
            color: #f0e9ff;
            margin: 28px 0 20px;
            padding: 0 8px;
            font-weight: 400;
            text-shadow: 0 2px 5px rgba(0, 0, 0, 0.3);
        }
        .message span {
            display: inline-block;
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); color: #ffb86b; }
        }

        /* Confetti / decorative dots */
        .confetti {
            display: flex;
            justify-content: center;
            gap: 12px;
            margin-top: 28px;
            flex-wrap: wrap;
        }
        .confetti span {
            font-size: 2.2rem;
            animation: bounce 1.8s infinite;
            display: inline-block;
        }
        .confetti span:nth-child(2) { animation-delay: 0.2s; }
        .confetti span:nth-child(3) { animation-delay: 0.4s; }
        .confetti span:nth-child(4) { animation-delay: 0.6s; }
        .confetti span:nth-child(5) { animation-delay: 0.8s; }
        .confetti span:nth-child(6) { animation-delay: 1.0s; }
        .confetti span:nth-child(7) { animation-delay: 1.2s; }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        /* Small signature */
        .signature {
            margin-top: 30px;
            font-size: 1rem;
            color: #b9a7d9;
            letter-spacing: 1px;
            border-top: 1px dashed #ffd96640;
            padding-top: 22px;
            font-style: italic;
        }

        /* Responsive */
        @media (max-width: 480px) {
            .birthday-card { padding: 32px 18px; border-radius: 40px; }
            h1 { font-size: 2.2rem; }
            .birth-date { font-size: 1.2rem; padding: 8px 18px; }
            .message { font-size: 1.05rem; }
            .confetti span { font-size: 1.8rem; }
            .cake-container { width: 180px; }
            .cake { height: 90px; }
        }
    </style>
</head>
<body>

    <div class="birthday-card">
        <!-- Cake + candle graphic -->
        <div class="cake-container">
            <div class="cake">
                <div class="icing"></div>
                <div class="candle"></div>
            </div>
        </div>

        <h1>🎉 HAPPY BIRTHDAY GARIMA 🎉</h1>
        
        <!-- 8 January 2007 (displayed beautifully) -->
        <div class="birth-date">
            📅 8 January 2007
        </div>

        <div class="message">
            <span>✨</span> On this special day, the world got a little brighter because <strong>YOU</strong> were born! <span>✨</span><br>
            Wishing you endless joy, laughter, and all the cake you can eat.  
            May your 8th of January always be filled with love and magic. 🎂💖
        </div>

        <!-- Confetti emojis with bounce -->
        <div class="confetti">
            <span>🎈</span>
            <span>🎁</span>
            <span>🎂</span>
            <span>🌟</span>
            <span>🎊</span>
            <span>💝</span>
            <span>🎉</span>
        </div>

        <div class="signature">
            with love, for the amazing Garima 💫
        </div>
    </div>

</body>
</html>
