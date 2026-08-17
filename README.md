# Function Calling – Todo Agent

שירות FastAPI קטן שמדגים שימוש ב-OpenAI Function Calling כדי לנהל רשימת משימות (To-Do) בעברית באמצעות שיחה חופשית עם סוכן (agent).

## איך זה עובד

- `main.py` – חושף endpoint יחיד, `POST /chat`, שמקבל הודעת טקסט מהמשתמש ומעביר אותה לסוכן.
- `agent_service.py` – מגדיר את הפונקציות הזמינות לסוכן (הוספה, עדכון, מחיקה ואחזור של משימות) ומתקשר עם מודל השפה של OpenAI כדי להחליט אילו פונקציות להפעיל בהתאם לבקשת המשתמש.
- `todo_service.py` – שכבת הלוגיקה העסקית: מחזיקה את רשימת המשימות בזיכרון ומספקת פעולות CRUD בסיסיות.

## התקנה והרצה

```bash
pip install fastapi uvicorn pydantic openai python-dotenv
```

יש ליצור קובץ `.env` בשורש הפרויקט עם מפתח ה-API:

```
OPENAI_API_KEY=your-api-key-here
```

הרצת השרת:

```bash
uvicorn main:app --reload
```

## שימוש

שליחת בקשה ל-endpoint:

```bash
curl -X POST http://127.0.0.1:8000/chat -H "Content-Type: application/json" -d '{"message": "תוסיף משימה: לקנות חלב"}'
```

## מבנה הפרויקט

```
.
├── main.py            # הגדרת ה-API (FastAPI)
├── agent_service.py    # לוגיקת ה-agent ואינטגרציה עם OpenAI
├── todo_service.py     # ניהול רשימת המשימות
└── .gitignore
```
