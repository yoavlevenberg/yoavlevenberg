<div dir="rtl">

# היי, אני יואב 👋

אני בונה משחקים, אתרים וכלים. כאן אפשר לראות אותם, וחמישה מהם אפשר לנסות ישר בדפדפן, בלי להתקין ובלי להירשם.

## כתבתי לבד, מהשורה הראשונה

### 🕹️ [משחק כיבוש שטח באסמבלי](https://github.com/yoavlevenberg/assembly-game-xonix) (2021, גיל 15)

משחק ל־DOS באסמבלי x86, בלי מנוע ובלי ספריות. השחקן סוגר שטחים בזמן שכדור קופץ על המסך. אם הכדור פוגע בשובל, המשחק נגמר.

- מילוי השטח הוא Flood Fill רקורסיבי. את הרקורסיה למדתי בעצמי במיוחד בשביל המשחק.
- הקוד בודק לבד באיזה צד של השובל נמצא הכדור, וצובע רק את הצד השני.
- הגרפיקה נכתבת ישירות לזיכרון הווידאו, והצלילים יוצאים מהרמקול של המחשב.

### 🖥️ מנהל משימות לרשת: [Double Task Manager](https://github.com/yoavlevenberg/project_code) (2024, פרויקט גמר בכיתה י"ב)

מנהל משימות לכל המחשבים ברשת, ב־Python: רואים מה רץ בכל מחשב, סוגרים תהליכים מרחוק וקובעים מגבלות מעבד וזיכרון.

- שרת שמטפל בכמה מחשבים במקביל, עם פרוטוקול הודעות שהגדרתי בעצמי.
- ההודעות מוצפנות ב־AES, והמפתח נקבע בין הצדדים בהחלפת Diffie-Hellman שמימשתי כתרגיל.
- מסכים למנהל ולמשתמש, ומסד נתונים למחשבים, למגבלות ולמנהלים.

## פרויקטים שאפשר לנסות עכשיו

### ⚽ קריירה: סימולטור כדורגל

יוצרים שחקן בן 17, בוחרים קבוצה ומנסים להגיע כמה שיותר רחוק. ליגות חיות, רגעי הכרעה על מגרש תלת־ממדי, תארים, העברות וסיכום קריירה בסוף. מתאים במיוחד לטלפון.

<a href="https://yoavlevenberg.github.io/football-career-sim/"><img src="https://raw.githubusercontent.com/yoavlevenberg/football-career-sim/HEAD/docs/screenshots/01-create.jpg" width="640" alt="מסך יצירת השחקן: שחקן במדים ירוקים ומגרש לבחירת עמדה"></a>

**[לשחק](https://yoavlevenberg.github.io/football-career-sim/)** | [לקוד](https://github.com/yoavlevenberg/football-career-sim) | React, Three.js

### 🏆 מונדיאל 2026: ליגת ניחושים

משחק ניחושים לקבוצה של 40 חברים על כל 104 משחקי הטורניר: טבלת מובילים, ברקט, פרופיל לכל משתתף וסימולטור "מה אם".

<a href="https://yoavlevenberg.github.io/mundial-2026-predictions/"><img src="https://raw.githubusercontent.com/yoavlevenberg/mundial-2026-predictions/HEAD/docs/screenshots/leaderboard.jpg" width="640" alt="טבלת המובילים של ליגת הניחושים"></a>

**[לדמו](https://yoavlevenberg.github.io/mundial-2026-predictions/)** | [לקוד](https://github.com/yoavlevenberg/mundial-2026-predictions) | React, Vite, Tailwind

### 🖼️ גלריה וירטואלית בתלת־ממד

מוזיאון שמסתובבים בו מחדר לחדר, והתמונות שלך תלויות על הקירות תחת זרקורים. כותבים הקדשה על הקיר ושולחים את הכול במתנה כקובץ אחד. התמונות לא עולות לשום שרת.

<a href="https://yoavlevenberg.github.io/virtual-gallery-3d/"><img src="https://raw.githubusercontent.com/yoavlevenberg/virtual-gallery-3d/HEAD/docs/screenshots/02-hall.png" width="640" alt="חדר במוזיאון עם קירות ירוקים, ציורים במסגרות זהב ופתח לחדר הבא"></a>

**[להיכנס לגלריה](https://yoavlevenberg.github.io/virtual-gallery-3d/)** | [לקוד](https://github.com/yoavlevenberg/virtual-gallery-3d) | React, Three.js

### 🔤 ליגת המילים

משחק כדורגל שמלמד אוצר מילים באנגלית: כל תשובה נכונה היא מסירה קדימה, ואחרי שתי מסירות בועטים לשער. אפשר להוסיף רשימת מילים משלך ולשתף אותה בקישור.

**[לשחק](https://yoavlevenberg.github.io/word-league/)** | [לקוד](https://github.com/yoavlevenberg/word-league) | HTML ו־JavaScript, בלי ספריות

### 📸 פוטו רולט

משחק מסיבה עד 10 שחקנים: כל אחד מעלה תמונות מהטלפון, וכולם מנחשים של מי כל תמונה. השעון מתחיל רק כשהתמונה נטענה אצל כולם, והתשובה נשארת בשרת עד החשיפה, כך שאי אפשר להציץ.

<p dir="rtl"><img src="https://raw.githubusercontent.com/yoavlevenberg/Photo-Roulette/HEAD/docs/screenshots/03-guess.jpg" width="31%" alt="מסך הניחוש: תמונה, שעון ושמות השחקנים"> <img src="https://raw.githubusercontent.com/yoavlevenberg/Photo-Roulette/HEAD/docs/screenshots/04-reveal.jpg" width="31%" alt="מסך החשיפה: של מי התמונה וכמה נקודות קיבלו"> <img src="https://raw.githubusercontent.com/yoavlevenberg/Photo-Roulette/HEAD/docs/screenshots/05-podium.jpg" width="31%" alt="מסך הסיום: הפודיום"></p>

**[לשחק](https://photo-roulette.yoav-apps.workers.dev)** | [לקוד](https://github.com/yoavlevenberg/Photo-Roulette) | React, Cloudflare Workers, WebSocket

</div>
