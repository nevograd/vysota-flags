[Русский](#ru) · [English](#en)

<a name="ru"></a>

# Политика конфиденциальности приложения «Высота»

Действует с 24 декабря 2026 года.

Приложение «Высота» (Altitude) показывает высоту над уровнем моря, карту и компас и записывает маршруты. Связаться с разработчиком можно по адресу visotaapp@gmail.com.

## Коротко

- В приложении нет регистрации, рекламы и сбора статистики.
- У разработчика нет сервера, на который приложение что-либо отправляет. Разработчик не получает ваши измерения, маршруты, фотографии и координаты.
- Всё, что вы сохраняете, лежит только в памяти вашего телефона.
- В интернет приложение выходит в четырёх случаях, перечисленных ниже. В трёх из них запрос уходит на серверы сторонних сервисов.

## Что хранится в телефоне

В памяти приложения хранятся: журнал измерений (высота, время, координаты, названия точек), записанные и загруженные маршруты, фотографии к точкам, атмосферное давление за последние сутки, настройки, последнее открытое место на карте и намеченный на ней маршрут, сохранённые участки карты и запись о последнем сбое приложения, если он был. Другим приложениям эти данные недоступны. Системное резервное копирование для приложения выключено, поэтому в облачную копию телефона эти данные не попадают.

Удалить всё можно в любой момент: удалите приложение или сотрите его данные в настройках телефона. Отдельные записи, маршруты и фотографии удаляются в самом приложении.

## Что уходит в интернет

1. Карта. Когда вы открываете карту, приложение загружает её участки: схему — с серверов OpenStreetMap (tile.openstreetmap.org), данные о рельефе — из открытого набора Terrain Tiles на Amazon Web Services (s3.amazonaws.com). Сервер получает номера запрошенных участков, то есть видит, какую область вы смотрите, и IP-адрес телефона. Если карта показывает место, где вы находитесь, по запрошенному участку можно примерно судить о вашем местоположении. Точные координаты телефона при этом не передаются.
2. Источник высоты «Карта рельефа». Он выключен, пока вы сами не включите его в настройках. Когда он включён и высоту не удаётся получить из сохранённых в телефоне данных, приложение отправляет сервису Open-Meteo (api.open-meteo.com) координаты телефона с точностью около 10 метров и получает в ответ высоту земли в этой точке. Сервис видит координаты и IP-адрес.
3. Файл настроек. При запуске, не чаще раза в шесть часов, приложение загружает небольшой файл с сервера GitHub (raw.githubusercontent.com). В нём записано, какие функции включены, и адреса поддержки и страницы приложения. Запрос не содержит сведений о вас; сервер видит IP-адрес.
4. То, что отправляете вы сами. Кнопки «Поделиться», отправка координат с экрана «Помощь», выгрузка маршрута или журнала, резервная копия, письмо в поддержку и отчёт о сбое передают данные только в то приложение (почту, мессенджер, облачный диск), которое вы выбрали, и только после вашего нажатия. В письмо в поддержку и в отчёт о сбое приложение вписывает свою версию, версию Android и модель телефона, а в отчёт — ещё описание ошибки и время сбоя. Текст виден целиком до отправки; координаты и измерения в него не добавляются.

Все запросы идут по защищённому соединению (HTTPS). В запросах приложение называет себя («Vysota-Altimeter», для карты и файла настроек — с номером версии): этого требуют картографические сервисы. Идентификаторов устройства и рекламных идентификаторов приложение не использует.

Сторонние сервисы обрабатывают запросы по своим правилам: у OpenStreetMap, Amazon Web Services, Open-Meteo и GitHub есть собственные политики конфиденциальности.

## Разрешения

- Местоположение (точное) — высота по спутникам, ваше положение на карте, координаты на экране «Помощь», стрелка к точке, запись маршрута и сигнал о высоте. Без него высота по спутникам недоступна.
- Уведомления — уведомление во время записи маршрута, сигнал о высоте и предупреждение о быстром падении давления, которое приходит во время записи или слежения за высотой. Запись работает и без них, сигнал о высоте — нет.
- Физическая активность — число шагов в записанном маршруте. Можно не давать.
- Интернет — карта, высота по карте и файл настроек. Выдаётся системой без запроса.

Запись маршрута и сигнал о высоте продолжают получать местоположение, когда экран выключен или приложение свёрнуто. Они работают только после того, как вы сами их включили, и всё это время в шторке висит уведомление с кнопкой остановки. Сами запись маршрута и сигнал о высоте координаты никуда не передают: они остаются в памяти телефона.

Камеру приложение само не использует: снимок делает системное приложение камеры, а из галереи приложение получает только ту фотографию, которую вы выбрали.

## Дети

Приложение не предназначено специально для детей и не собирает ни о ком личных данных.

## Изменения

Если политика изменится, новая редакция с новой датой появится в приложении вместе с обновлением.

## Связь

Вопросы о приложении и об этой политике: visotaapp@gmail.com.

---

<a name="en"></a>

# Privacy policy of the Altitude app

Effective from 24 December 2026.

The Altitude app («Высота») shows your altitude above sea level, a map and a compass, and records routes. You can reach the developer at visotaapp@gmail.com.

## In short

- The app has no sign-up, no ads and no analytics.
- The developer runs no server that the app sends anything to. The developer does not receive your measurements, routes, photos or coordinates.
- Everything you save is kept only on your phone.
- The app goes online in the four cases listed below. In three of them the request goes to the servers of third-party services.

## What is kept on the phone

The app's own storage holds: the journal of measurements (altitude, time, coordinates, names of points), recorded and loaded routes, photos attached to points, the air pressure of the last day, settings, the place on the map you last looked at and the route planned on it, saved parts of the map and a record of the app's latest crash, if there was one. Other apps cannot read this data. The system backup is switched off for the app, so the data does not go into the phone's cloud backup.

You can delete everything at any time: uninstall the app or clear its data in the phone's settings. Single entries, routes and photos are deleted in the app itself.

## What goes to the internet

1. The map. When you open the map, the app downloads its pieces: streets from the OpenStreetMap servers (tile.openstreetmap.org), terrain data from the open Terrain Tiles dataset on Amazon Web Services (s3.amazonaws.com). The server receives the numbers of the pieces asked for, so it sees which area you are looking at, and the phone's IP address. If the map shows the place where you are, the pieces asked for give a rough idea of your location. The phone's exact coordinates are not sent.
2. The "Terrain map" altitude source. It is off until you switch it on in the settings. When it is on and the altitude cannot be had from data saved on the phone, the app sends the phone's coordinates, to about 10 metres, to the Open-Meteo service (api.open-meteo.com) and gets back the ground elevation at that point. The service sees the coordinates and the IP address.
3. The settings file. On start, at most once in six hours, the app downloads a small file from a GitHub server (raw.githubusercontent.com). It says which features are switched on and holds the addresses of the support and of the app's page. The request carries nothing about you; the server sees the IP address.
4. What you send yourself. The Share buttons, sending your coordinates from the Help screen, the export of a route or of the journal, the backup, a letter to the support and a crash report pass data only to the app you choose (mail, a messenger, a cloud drive) and only after you tap. In a letter to the support and in a crash report the app writes its version, the Android version and the phone's model, and in the report also a description of the error and the time of the crash. You see the whole text before it is sent; coordinates and measurements are not added to it.

All requests use an encrypted connection (HTTPS). In its requests the app names itself ("Vysota-Altimeter", with the version number for the map and the settings file), as the map services require. The app uses no device identifiers and no advertising identifiers.

The third-party services handle requests under their own rules: OpenStreetMap, Amazon Web Services, Open-Meteo and GitHub each have a privacy policy of their own.

## Permissions

- Location (precise): altitude from satellites, your position on the map, the coordinates on the Help screen, the arrow to a point, route recording and the altitude alert. Without it there is no altitude from satellites.
- Notifications: the notification shown while a route is recorded, the altitude alert, and the warning that the pressure is falling fast, which comes while a route is recorded or the altitude is watched. Recording works without them, the altitude alert does not.
- Physical activity: the number of steps along a recorded route. You may refuse it.
- Internet: the map, altitude from the map and the settings file. The system grants it without asking.

Route recording and the altitude alert go on receiving your location while the screen is off or the app is in the background. They run only after you start them yourself, and a notification with a stop button stays in view the whole time. Route recording and the altitude alert themselves send the coordinates nowhere: they stay in the phone's storage.

The app does not use the camera itself: the picture is taken by the system camera app, and from the gallery the app receives only the photo you pick.

## Children

The app is not directed at children and collects personal data about no one.

## Changes

If this policy changes, the new text with a new date will come to the app with an update.

## Contact

Questions about the app and this policy: visotaapp@gmail.com.
