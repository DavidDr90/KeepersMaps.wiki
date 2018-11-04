# DB Design, Locations and API
#### Date: 31.10.2018, Location: Keepers Office
## Present
* David Recanati
* Doron Yaakobi - Keepers VP
* David Hakakyan - Keepers NLP Expert
* Philip ??? - Keepers Server Side Expert

## Subject to discuss
1. Locations - How to get the locations from the users and how to manage all the data in the DB.
2. Subject NLP - Basic dictionary approach, and how to deal with multi subjects message.
3. Project time line.

## Decisions
1. We will use the exciting system. Right now the keepers app save the child location evrey 15 minutes, so in the future when a new message will arrive the system will match the message time stemp to the last location of the child and will save this location to the DB. In this approach we will not change anything in the client side and all the loctions collection will happend in the server side.
2. for now we will use a basic dictionary approach for categories the input messages. The keepers team will create a new subjects dictionary and will insert it after the currnet NPL dictionary. For multi subject messages the message will categories to each of the subject in it, for example if in one message the child wrote on drugs and crime there will be two new entris one for drugs and one for crime.
3. We decided on the following deadlines: <br/>
Subject NLP - 1.12.18 <br/>
Locations - 1.1.19 <br/>
Keepers REST API - 15.1.19 <br/>

## Meeting Summery:
The meeting summery that was send to the Keepers Team and the Project Advisor
<div dir="rtl">
להלן סיכום הפגישה שהתקיימה ביום 31.10.18 במשרדי Keepers בבית אליאנס בירושלים:

1. ב-DB כרגע אין התאמה בין המידע על ההודעה מבחינת דרגת חומרה לבין המיקום ממנו נשלח ההודעה,
מכיוון שהפרויקט מבוסס על  מיקם שליחת ההודעה יש להצליב בין המידע שנאסף על ידי מערכת ה-GPS של האפליקציה לבין מערכת ההודעות ולאחד בין השתיים

1. הוסכם שמבחינת התייחסות גילאי הילדים המשתמשים באפליקציה הינם: 6-17
1. בסוף ההודעה הנוכחית מפורט מבנה האובייקט אותו ה-API צריך לספק.
1.  במידה ויש כמה נושאים באותה הודעה - היא תשוייך לכל אותם הנושאים - כלומר יכולה להיות הודעה אחת שמקוטלגת גם כסמים וגם כאלימות, רשימת הנושאים תיוצג על ידי מספר משתנים בוליאנים (Booleans).
1.  הוסכם שה-API לא ישלח כלל את ההודעה עצמה אלא רק את ה-Metadata ששייך להודעה.
1.  יש ליצור זיהוי משתמש על ידי שם משתמש וסיסמה - הוחלט שהמימוש בפרוייקט יעשה לפי רצוני ובעתיד הצוות של Keepers ישנה את זה במידה וימצא לנכון.
1.  תאריכים עליהם הוסכם:
  * 1.12.18 - סיום עבודה על ה-NLP שאחראי על החלוקה לקטגוריות
  * 1.1.19 - סיום עובדה על איחוד המיקומים עם ההודעות
  * 15.1.19 - סיום עבודה על REST API.

מבנה האובייקט המחזיק את המידע שמתקבל מה-DB:

* location
* date and time
* strength
* subjects
* gender
* child age
* platform

בנוסף כדי שהשימוש ב-API יהיה אידיאלי צריכה להיות פונקציה עבור כל שדה, לדוגמא פונקציה שמחזירה את כל המידע על ילדים בגיל 8, או פונקציה שמחזירה את כל ההודעות שנכתבו ביום מסוים. 
</div>
