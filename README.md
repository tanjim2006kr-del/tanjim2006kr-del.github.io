<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio & AI Calculator</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
            padding: 40px 20px;
        }
        .container {
            display: flex;
            max-width: 1100px;
            width: 100%;
            gap: 30px;
        }
        .card {
            background: #ffffff;
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.08);
            padding: 40px;
            flex: 1;
        }
        .portfolio-side {
            flex: 1.2;
        }
        .calculator-side {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .profile-header {
            text-align: center;
            margin-bottom: 25px;
        }
        .profile-header h2 {
            font-size: 28px;
            color: #1a1a1a;
            margin-bottom: 5px;
        }
        .profile-header p {
            color: #666;
            font-style: italic;
        }
        .line {
            height: 1px;
            background: #e0e0e0;
            margin: 20px 0;
        }
        .section-title {
            font-size: 18px;
            color: #007bff;
            border-left: 4px solid #007bff;
            padding-left: 10px;
            margin: 25px 0 15px 0;
        }
        .section-content {
            color: #444;
            line-height: 1.6;
            font-size: 15px;
        }
        .section-content ul {
            list-style: none;
        }
        .section-content li {
            margin-bottom: 8px;
        }
        /* New Project Section Styles */
        .project-item {
            background: #f8f9fa;
            border-left: 4px solid #28a745;
            padding: 15px;
            border-radius: 6px;
            margin-top: 15px;
        }
        .project-item h4 {
            color: #2c3e50;
            margin-bottom: 5px;
        }
        .project-link {
            font-size: 13px;
            color: #007bff;
            text-decoration: none;
            font-weight: bold;
        }
        /* Buttons Styles */
        .social-links {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }
        .social-btn {
            display: inline-block;
            padding: 10px 15px;
            border-radius: 6px;
            text-decoration: none;
            color: white;
            font-weight: 500;
            font-size: 14px;
        }
        .email-btn { background-color: #e74c3c; }
        .linkedin-btn { background-color: #0077b5; }

        /* Calculator Specific Styles */
        .calc-title {
            font-size: 22px;
            color: #1a1a1a;
            margin-bottom: 20px;
            font-weight: 600;
        }
        .calculator {
            background-color: #2c3e50;
            border-radius: 12px;
            padding: 20px;
            width: 100%;
            max-width: 340px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }
        .calc-screen {
            width: 100%;
            height: 60px;
            background-color: #1a252f;
            border: none;
            border-radius: 6px;
            color: #ffffff;
            font-size: 24px;
            text-align: right;
            padding: 0 15px;
            margin-bottom: 20px;
        }
        .calc-keys {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
        }
        .calc-btn {
            height: 50px;
            border: none;
            border-radius: 6px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            background-color: #ecf0f1;
            color: #2c3e50;
            transition: background 0.2s;
        }
        .calc-btn:hover { background-color: #bdc3c7; }
        .op-btn { background-color: #e67e22; color: white; }
        .op-btn:hover { background-color: #d35400; }
        .clear-btn { background-color: #e74c3c; color: white; }
        .clear-btn:hover { background-color: #c0392b; }
        .equal-btn { background-color: #2ecc71; color: white; grid-column: span 2; }
        .equal-btn:hover { background-color: #27ae60; }
        .zero-btn { grid-column: span 2; }
    </style>
</head>
<body>

<div class="container">
    <div class="card portfolio-side">
        <div class="profile-header">
            <h2>Tanjim Khan</h2>
            <p>Computer Engineering Student</p>
        </div>
        <div class="line"></div>

        <div class="section-title">Introduction</div>
        <div class="section-content">
            Hello! I am a passionate student currently pursuing my studies in Computer Engineering. I love exploring new technologies, coding, and building innovative solutions with the help of modern AI tools.
        </div>

        <div class="section-title">Education</div>
        <div class="section-content">
            <strong>Konkuk University</strong><br>
            Introduction to Computer Engineering (2026)
        </div>

        <div class="section-title">Skills</div>
        <div class="section-content">
            HTML5, CSS3, JavaScript (Basic), Prompt Engineering, GitHub Collaboration.
        </div>

        <div class="section-title">My Projects</div>
        <div class="section-content">
            <div class="project-item">
                <h4>📱 Interactive AI Calculator</h4>
                <p>A smart web calculator built using HTML, CSS, and JavaScript, designed with an interactive UI.</p>
                <a href="https://github.com/tanjim2006kr-del" target="_blank" class="project-link">View Code on GitHub</a>
            </div>
        </div>

        <div class="section-title">Contact Information</div>
        <div class="section-content">
            <p>GitHub: <a href="https://github.com/tanjim2006kr-del" target="_blank" style="color: #007bff; text-decoration: none;">github.com/tanjim2006kr-del</a></p>
            <div class="social-links">
                <a href="mailto:your-email@example.com" class="social-btn email-btn">📧 Email Me</a>
                <a href="https://linkedin.com/" target="_blank" class="social-btn linkedin-btn">💼 LinkedIn</a>
            </div>
        </div>
    </div>

    <div class="card calculator-side">
        <div class="calc-title">Interactive AI Calculator</div>
        <div class="calculator">
            <input type="text" class="calc-screen" value="" disabled />
            <div class="calc-keys">
                <button class="calc-btn clear-btn" onclick="clearScreen()">C</button>
                <button class="calc-btn op-btn" onclick="input('/')">/</button>
                <button class="calc-btn op-btn" onclick="input('*')">*</button>
                <button class="calc-btn op-btn" onclick="input('-')">-</button>
                
                <button class="calc-btn" onclick="input('7')">7</button>
                <button class="calc-btn" onclick="input('8')">8</button>
                <button class="calc-btn" onclick="input('9')">9</button>
                <button class="calc-btn op-btn" onclick="input('+')">+</button>
                
                <button class="calc-btn" onclick="input('4')">4</button>
                <button class="calc-btn" onclick="input('5')">5</button>
                <button class="calc-btn" onclick="input('6')">6</button>
                <button class="calc-btn" onclick="input('.')">.</button>
                
                <button class="calc-btn" onclick="input('1')">1</button>
                <button class="calc-btn" onclick="input('2')">2</button>
                <button class="calc-btn" onclick="input('3')">3</button>
                <button class="calc-btn equal-btn" onclick="calculate()">=</button>
                
                <button class="calc-btn zero-btn" onclick="input('0')">0</button>
            </div>
        </div>
    </div>
</div>

<script>
    const screen = document.querySelector('.calc-screen');
    function input(value) { screen.value += value; }
    function clearScreen() { screen.value = ''; }
    function calculate() {
        try { screen.value = eval(screen.value); } 
        catch (error) { screen.value = 'Error'; }
    }
</script>

</body>
</html>
