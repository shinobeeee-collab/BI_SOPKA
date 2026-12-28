    05.12.2026

Setup:

1. Docker Desktop Installer.exe
2. OpenJDK21U-jdk_x64_windows_hotspot_21.0.13.1_2
3. Git-2.56.1.2-64-bit

   06.12.2026

4. В докере реализованы БД - Апач Кафка - Фронт
5. БД подключена через DBeaver

   12.12.2026

   Конфиг — application.properties. Там написано, к какой БД подключаться.
   "C:\Users\Ilya\Desktop\BI_diplom\analytics-service\target\classes\application.properties"
   Точка входа — AnalyticsServiceApplication.java с main(). Это как main в обычной Java.
   "C:\Users\Ilya\Desktop\BI_diplom\analytics-service\src\main\java\ru\sopka\analytics\AnalyticsServiceApplication.java"
   Контроллер — DeviceController.java. Принимает HTTP-запросы.
   "C:\Users\Ilya\Desktop\BI_diplom\analytics-service\src\main\java\ru\sopka\analytics\device\DeviceController.java"
   Репозиторий — DeviceRepository.java. Ходит в БД через SQL.
   "C:\Users\Ilya\Desktop\BI_diplom\analytics-service\src\main\java\ru\sopka\analytics\device\DeviceRepository.java"
   Модель — Device.java. Просто структура данных.
   "C:\Users\Ilya\Desktop\BI_diplom\analytics-service\src\main\java\ru\sopka\analytics\device\Device.java"

Когда вы запускаете main(), Spring Boot:

    читает application.properties;

    открывает соединение с PostgreSQL;

    регистрирует контроллеры (те, что помечены @RestController);

    запускает веб-сервер на порту 8082.

Проверка по докеру
C:\Users\Ilya\Desktop\BI_diplom>docker compose ps
Запуск через Maven SpringBoot
C:\Users\Ilya\Desktop\BI_diplom\analytics-service>mvnw.cmd spring-boot:run

    13.12.2026

"C:\Users\Ilya\Desktop\BI_diplom\bi-frontend\src\types\device.ts" Он должен описывать то, что принимает POST (без id, потому что id генерирует БД):

"C:\Users\Ilya\Desktop\BI_diplom\bi-frontend\src\services\api.ts"

"C:\Users\Ilya\Desktop\BI_diplom\bi-frontend\src\pages\Dashboard.tsx"
Основной фронт

27.12.2026
Deepseek навайбкодил новый фронт
C:\Users\Ilya\Desktop\BI_diplom\bi-frontend>npm run dev
