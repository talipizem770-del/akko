
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>צבאות השם - סניף עכו | חיילים של הרבי</title>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --primary-blue: #003366;
            --gold: #f5b800;
            --gold-hover: #d9a300;
            --light-bg: #f4f7fa;
            --white: #ffffff;
            --text-dark: #1e293b;
            --accent-red: #c8102e;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Rubik', sans-serif;
        }

        body {
            background-color: var(--light-bg);
            color: var(--text-dark);
            line-height: 1.6;
        }

        /* Header & Navigation */
        header {
            background-color: var(--primary-blue);
            color: var(--white);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
            border-bottom: 4px solid var(--gold);
        }

        .logo-area {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .logo-badge {
            background-color: var(--gold);
            color: var(--primary-blue);
            font-weight: 800;
            padding: 8px 14px;
            border-radius: 8px;
            font-size: 1.2rem;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .logo-text h1 {
            font-size: 1.4rem;
            font-weight: 800;
            letter-spacing: 0.5px;
        }

        .logo-text span {
            font-size: 0.85rem;
            color: var(--gold);
            display: block;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 20px;
        }

        nav a {
            color: var(--white);
            text-decoration: none;
            font-weight: 600;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--gold);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, rgba(0, 51, 102, 0.92), rgba(0, 34, 68, 0.95)), 
                        radial-gradient(circle at top right, #f5b800 0%, transparent 40%);
            color: var(--white);
            text-align: center;
            padding: 80px 20px;
            border-bottom: 6px solid var(--gold);
        }

        .hero-tag {
            background-color: var(--accent-red);
            color: var(--white);
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.9rem;
            margin-bottom: 15px;
        }

        .hero h2 {
            font-size: 2.8rem;
            font-weight: 800;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 650px;
            margin: 0 auto 30px;
            color: #e2e8f0;
        }

        .cta-btn {
            background-color: var(--gold);
            color: var(--primary-blue);
            padding: 14px 32px;
            font-size: 1.15rem;
            font-weight: 800;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            text-decoration: none;
            display: inline-block;
            transition: transform 0.2s, background-color 0.2s;
            box-shadow: 0 4px 15px rgba(245, 184, 0, 0.4);
        }

        .cta-btn:hover {
            background-color: var(--gold-hover);
            transform: translateY(-3px);
        }

        /* Section Styling */
        section {
            padding: 60px 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            color: var(--primary-blue);
            margin-bottom: 10px;
            font-weight: 800;
        }

        .section-subtitle {
            text-align: center;
            color: #64748b;
            margin-bottom: 40px;
            font-size: 1.1rem;
        }

        /* Activities Grid */
        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
        }

        .card {
            background: var(--white);
            border-radius: 15px;
            padding: 30px 25px;
            text-align: center;
            box-shadow: 0 6px 20px rgba(0,0,0,0.06);
            border-top: 5px solid var(--primary-blue);
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            border-top-color: var(--gold);
        }

        .card-icon {
            font-size: 3rem;
            margin-bottom: 15px;
        }

        .card h3 {
            color: var(--primary-blue);
            margin-bottom: 12px;
            font-size: 1.35rem;
        }

        /* Ranks / Missions Banner */
        .ranks-banner {
            background-color: var(--primary-blue);
            color: var(--white);
            border-radius: 20px;
            padding: 40px;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 20px;
            margin-top: 20px;
            border: 3px solid var(--gold);
        }

        .ranks-info {
            flex: 1;
            min-width: 280px;
        }

        .ranks-info h3 {
            color: var(--gold);
            font-size: 1.8rem;
            margin-bottom: 10px;
        }

        .ranks-badges {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }

        .rank-pill {
            background: rgba(255,255,255,0.12);
            border: 1px solid var(--gold);
            padding: 8px 16px;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.95rem;
        }

        /* Registration Form */
        .form-container {
            background: var(--white);
            max-width: 600px;
            margin: 0 auto;
            padding: 35px;
            border-radius: 16px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.08);
            border-top: 6px solid var(--gold);
        }

        .form-group {
            margin-bottom: 18px;
        }

        .form-group label {
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
            color: var(--primary-blue);
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 12px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            font-size: 1rem;
        }

        .form-group input:focus, .form-group select:focus {
            outline: none;
            border-color: var(--primary-blue);
        }

        .submit-btn {
            width: 100%;
            background-color: var(--primary-blue);
            color: var(--white);
            padding: 14px;
            font-size: 1.1rem;
            font-weight: 800;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .submit-btn:hover {
            background-color: #002244;
        }

        #success-msg {
            display: none;
            background-color: #dcfce7;
            color: #166534;
            padding: 15px;
            border-radius: 8px;
            margin-top: 15px;
            text-align: center;
            font-weight: 600;
        }

        /* Footer */
        footer {
            background-color: #001f3f;
            color: #cbd5e1;
            text-align: center;
            padding: 30px 20px;
            margin-top: 60px;
            border-top: 4px solid var(--gold);
        }

        footer strong {
            color: var(--gold);
        }

        @media (max-width: 768px) {
            .hero h2 { font-size: 2rem; }
            nav { display: none; }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="logo-area">
            <div class="logo-badge">צ"ה</div>
            <div class="logo-text">
                <h1>צבאות השם - עכו</h1>
                <span>כי הרבי מחכה לחיילים שלו!</span>
            </div>
        </div>
        <nav>
            <ul>
                <li><a href="#activities">פעילויות הסניף</a></li>
                <li><a href="#ranks">דרגות ומשימות</a></li>
                <li><a href="#join">הצטרפות לחיילים</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <div class="hero">
        <div class="hero-tag">יחי אדוננו מורנו ורבינו מלך המשיח לעולם ועד</div>
        <h2>ברוכים הבאים לסניף צבאות השם עכו!</h2>
        <p>הבית של ילדי וילדות עכו! פעילויות חווייתיות, כינוסי ענק, מבצעים נושאי פרסים, טיולים וערכים של תורה ומצוות באווירה חסידית ושמחה.</p>
        <a href="#join" class="cta-btn">להרשמה מהירה לסניף ⭐</a>
    </div>

    <!-- Activities Section -->
    <section id="activities">
        <h2 class="section-title">מה מחכה לכם בסניף עכו?</h2>
        <p class="section-subtitle">כל שבוע מלא בתוכן, שמחה ופרסים שווים במיוחד</p>
        
        <div class="grid-3">
            <div class="card">
                <div class="card-icon">🎖️</div>
                <h3>מפגשי סניף שבועיים</h3>
                <p>פעילות מרתקת מדי שבוע הכוללת סיפורים חסידיים, משחקי חברה, חידונים נושאי פרסים והגרלות ענק.</p>
            </div>
            <div class="card">
                <div class="card-icon">🚌</div>
חשוב להשתמש בקוד בזהירות.
טיולים וימי כיף
טיולים מיוחדים בחופשות ובחגים, קעמפ קיץ חווייתי, נסיעות לכינוסי צבאות השם הארציים ועוד.
📖
משימות ומבצעים
מילוי דפי משימה יומיים, לימוד תניא ופסוקים בעל פה, וצבירת נקודות לרכישה ביריד הפרסים של הסניף!
עולים בדרגה בצבאות השם!
כל חייל וחיילת מתקדמים בדרגות האישיות על ידי מילוי המשימות היומיות והשתתפות בפעילות הסניף בעכו.
⭐ טוראי
⭐⭐ רב טוראי
⭐⭐⭐ סמל
🏅 קצין
👑 גנרל

הצטרפו עכשיו לצבאות השם עכו
השאירו פרטים ונחזור אליכם עם כל המידע על זמני הפעילות הקרובים
שם החייל / החיילת:
כיתה:
בחר כיתה...
גן חובה
כיתות א' - ב'
כיתות ג' - ד'
כיתות ה' - ו'
כיתות ז' - ח'


טלפון של ההורה (לוואטסאפ ועדכונים):
שכונה בעכו (אופציונלי):
שליחת הרשמה לסניף 🚀
יישר כח! הפרטים נקלטו בהצלחה. רכזי סניף עכו ייצרו איתכם קשר בהקדם!

צבאות השם - סניף עכו | פועלים בשליחות הרבי מלך המשיח
מופעל על ידי בית חב"ד עכו • כל הזכויות שמורות © 2026
document.getElementById('joinForm').addEventListener('submit', function(e) {
e.preventDefault();
const msg = document.getElementById('success-msg');
msg.style.display = 'block';
this.reset();
});

<FollowUp>
אם תרצה שאעדכן או אוסיף פרטים לקובץ, תוכל לשתף:
* **כתובת מדויקת ושעות פעילות** של הסניף בעכו
* **מספר טלפון או קישור לקבוצת וואטסאפ** של הרכזים
* **תמונות או לוגו ספציפי** שתרצה לשלב בעמוד

אוכל להתאים את הקוד בדיוק לצרכים של הסניף.
</FollowUp>
התשובות מה-AI עלולות לכלול טעויות. מידע נוסף
    
