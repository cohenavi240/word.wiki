Welcome to the word wiki!
אחד הדברים שמודולים בקרנל מאפשרים לעשות הוא להוסיף binary formats למערכת.Binary format הוא מבנה נתונים האחראי על הרצת תכניות – executables.
התפקיד של מודולים בקרנל הוא להוסיף יכולות חדשות למערכת ההפעלה לינוקס – device drivers. העיצוב הנפוץ הוא הוספת פיצ'רים חדשים בזמן ריצה.
ניתן להוסיף יכולת של הוספת פורמט בינארי חדש – גם של executable וגם של shared libraries. אפשר להוסיף loaders כדי לטעון binary formats חדשים ולהריץ אותם באמצעות "chmod +x".

איך מתבצעת הרצה של קובץ
כשקוראים ל-system call exec(), מתבצעת קריאה לפונקציה do_execve() שנמצאת ב-fs/exec.c. 
התפקיד שלה הוא לבדוק שגיאות ולמלא את ה- linux_binprm struct(binary parameter).
בשלב הבא והאחרון מתבצעת קריאה ל-search_binary_handler() שנמצאת גם בקובץ fs/exec.c.
בשלב הזה מתבצע "הקסם" – הפונקציה מקבלת מצביע ל-linux_binprm struct שהפונקציה do_execve() יצרה, והיא (search_binary_handler) סורקת רשימה של פורמטים בינאריים רשומים (registered binary formats) המיוצגים ע"י מערך של struct linux_binfmt.
הפונקציה מעבירה לכל אחד מהמפעילים במערך של ה-linux_binfmt את המצביע ל-linux_binprm וכל אחד מהמפעילים קורא לפונקציה load_binary עם המצביע ל-linux_binprm שאתחלנו.

רישום של פורמטים בינאריים חדשים
היישום של exec() מעניין, אבל לינוקס מציעה יותר: רישום של binary formats חדשים בזמן ריצה.
היישום הוא די פשוט, אך הוא כרוך בהתעסקות עם מבני נתונים משוכללים, וגם הקוד ומבני הנתונים חייבים להכיל את המורכבות הבסיסית.
הליבה של פורמט בינארי מיוצג בקרנל ע"י מבנה – struct linux_binfmt:
 
שלוש המתודות המוגדרות משומשות לטובת: הרצת קובץ executable, טעינת shared library, ויצירת core dump.
המצביע next משומש ע"י search_binary_handler() כאשר הוא עובר על כל רשימת ה-binary format.
ה-long use_count משומש גם ע"י ה-search_binary_handler() ע"מ לקבוע האם ה-binary format נמצא במודול בקרנל כדי למנוע rmmod בלתי צפוי שלו (p->binfmt->use_count)*.

המודול, לאחר מכן, משתמש בשתי הפונקציות הבאות כדי לרשום את עצמו ולמחוק את עצמו מהמערך של ה-linux_binfmt. כל אחת מהפונקציות מקבלת מצביע ל-struct linux_binprm.
int init_module(void) 
	return register_binfmt(&custom_binfmt);
void cleanup_module(void)
	unregister_binfmt(&custom_binfmt);

