# ToDo List - Server

שרת Minimal API (.NET) לניהול משימות, עם מסד MySQL.

## דרישות
.NET SDK, Docker (או MySQL)

## מסד הנתונים
docker run --name todo-mysql -e MYSQL_ROOT_PASSWORD=YOUR_PASSWORD -e MYSQL_DATABASE=ToDoDB -p 3306:3306 -d mysql:8.0

ליצור בו את הטבלה Items עם העמודות: Id (מפתח ראשי, AUTO_INCREMENT), Name (varchar 100), IsComplete (tinyint 1).

## הגדרת חיבור
ליצור קובץ appsettings.Development.json עם מחרוזת החיבור:
Server=localhost;Port=3306;Database=ToDoDB;User=root;Password=YOUR_PASSWORD

## הרצה
dotnet run

השרת מאזין על http://localhost:5005
Swagger: http://localhost:5005/swagger