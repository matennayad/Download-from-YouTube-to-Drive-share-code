# 📖 מדריך API: שרת ההורדות

הדרכים לשלוח בקשות לשרת ההורדות מיוטיוב. רוב המשתמשים לא צריכים את
המדריך הזה: הטופס, המייל והתוסף לדפדפן עוברים דרך גוגל ושולחים את
הבקשות לבד.

---

## 🌐 כתובת השרת

```
https://YOUR-DOWNLOAD-SERVICE.up.railway.app
```

את הכתובת מקבלים ב-Railway: Settings → Networking → Generate Domain.

## 🔑 אימות

כל נקודת קצה רגישה דורשת כותרת:

```
X-API-KEY: <ה-API_KEY שלכם>
```

זה אותו ערך שהוגדר ב-Railway (Variables) ובסקריפט ההורדות.
ללא מפתח נגישים רק `GET /` (בדיקת תקינות) ו-`GET /job/<jobId>` (מעקב).

## 📡 נקודות הקצה

| נקודת קצה | שיטה | מטרה |
|---|---|---|
| `/` | GET | בדיקת תקינות |
| `/download` | POST | הורדת סרטון מיוטיוב לדרייב |
| `/formats` | POST | אילו איכויות זמינות לקישור |
| `/tampermonkey-download` | POST | הורדה מהירה (משמש את התוסף, דרך ה-Web App) |
| `/channel/preview` | POST | תצוגה מקדימה של ערוץ |
| `/channel/download` | POST | הורדת ערוץ שלם כעבודת רקע |
| `/job/<jobId>` | GET | מעקב אחרי עבודה |
| `/job/<jobId>/cancel` | POST | ביטול עבודה |
| `/diag/drive` | GET | בדיקת החיבור לדרייב |

---

# 🚀 דרכים לשלוח בקשה

| דרך | עובר דרך | למי זה מתאים |
|---|---|---|
| **טופס ההורדות** | Google Forms + Apps Script | כולם. הדרך הרגילה |
| **פקודה במייל** | Gmail + Apps Script | משתמשים מאושרים (`docs/EMAIL_COMMANDS.md`) |
| **כפתור ביוטיוב** | Tampermonkey → Web App של גוגל | מי שהתקין את התוסף |
| **כפתור בגיטהאב** | GitHub Actions | מנהל המערכת, לבדיקות |

## כפתור בגיטהאב

**פעם אחת:** במאגר שלכם בגיטהאב → **Settings → Secrets and variables →
Actions → New repository secret**, והוסיפו שניים:

| שם | ערך |
|---|---|
| `DOWNLOAD_SERVICE_URL` | כתובת השרת, בלי `/` בסוף |
| `API_KEY` | המפתח שלכם |

**בכל שימוש:**
1. במאגר → לשונית **Actions** → **Send download request** → **Run workflow**.
2. בוחרים `download`, מדביקים קישור יוטיוב ובוחרים `video` או `audio`.
3. לוחצים **Run workflow**. בסיום מופיע בסיכום ההרצה קישור לקובץ בדרייב.

הפעולה `health` בודקת שהשרת חי ושהחיבור לדרייב תקין.

---

# 📚 דוגמאות curl

## סרטון בודד

```bash
curl -X POST "https://YOUR-DOWNLOAD-SERVICE.up.railway.app/download" \
  -H "Content-Type: application/json" \
  -H "X-API-KEY: CHANGE_ME_API_KEY" \
  -d '{"url": "https://www.youtube.com/watch?v=XXXX", "format": "audio"}'
```

התשובה כוללת `driveLink`: הקישור לקובץ בדרייב.

## ערוץ שלם

```bash
# תצוגה מקדימה
curl -X POST ".../channel/preview" -H "X-API-KEY: ..." \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.youtube.com/@channel"}'

# הורדה (מחזיר jobId)
curl -X POST ".../channel/download" -H "X-API-KEY: ..." \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.youtube.com/@channel", "format": "audio"}'

# מעקב
curl ".../job/<jobId>"
```

פרטים נוספים על ערוצים: `docs/CHANNELS.md`.

---

# ❓ פתרון בעיות

| תופעה | סיבה | פתרון |
|---|---|---|
| 401 unauthorized | מפתח שגוי או חסר | השוו את `X-API-KEY` ל-Variables ב-Railway |
| "Sign in to confirm you're not a bot" | יוטיוב חוסם את השרת | הוסיפו `YOUTUBE_COOKIES` ב-Railway |
| הקובץ לא עולה לדרייב | הגשר לדרייב לא מחובר | הריצו בגיטהאב את פעולת `health` ובדקו את `DRIVE_TOKEN_BRIDGE_URL` |
| עבודה תקועה ב-running | עדיין מוריד או מעלה | ערוץ גדול לוקח זמן. עקבו ב-`/job/<jobId>` |
