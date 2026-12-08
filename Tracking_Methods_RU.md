# Трекинг и устройство трёх сцен

## 1. Track Motion — автомобиль

Исходник: `00_Source/01_car_source.mp4`  
Данные: `01_Tracking_Data/01_Car_Track.csv`  
Композиция: `01_POINT_TRACKING`

Положение автомобиля отслежено по контрастной области кузова на уменьшенной копии кадра. Координаты сглажены и записаны в CSV. Скрипт After Effects переносит их на служебный null `Track_Null_Car_Position_Data`. Выноска находится в `01_Callout` как прозрачная последовательность: линия, панель статуса и прицельный маркер следуют за автомобилем.

Чтобы повторить нативный Track Motion в AE: выдели слой автомобиля → **Window → Tracker → Track Motion → Position**; поставь Feature Region на контрастную деталь кузова; расширь Search Region; нажми Analyze Forward; выбери Edit Target → Track_Null; нажми Apply и оставь X and Y.

## 2. Mocha AE — замена экрана

Исходник: `00_Source/02_phone_source.mp4`  
Данные: `01_Tracking_Data/02_Phone_Planar_Track_Corrected.csv`  
Композиция: `02_MOCHA_AE_SCREEN_REPLACEMENT`

Экран размечен по четырём углам на ключевых кадрах, координаты интерполированы по времени, а интерфейс NOVA покадрово преобразован перспективной гомографией в плоскость дисплея. Физический вырез динамика оставлен видимым через прозрачную область маски. Цветовая маска сохраняет палец поверх интерфейса; исходная яркость экрана слегка подмешана для естественного вида.

Это готовый перспективный экранный композит с покадровыми данными, а не сохранённый нативный проект Mocha (`.mocha`) или экспортированный эффект Mocha AE. Если преподаватель требует проверить именно панель Mocha AE: открой исходный клип в Mocha AE, создай X-Spline вокруг экрана, выполни Track Forwards, поправь Planar Surface по углам дисплея и экспортируй Corner Pin на прекомпозицию UI того же размера, что и видео. Дубликат исходника можно положить сверху в режиме Screen/Add для дополнительного восстановления бликов.

## 3. 3D Camera Tracker и Shadow Catcher

Исходник: `00_Source/03_tunnel_source.mp4`  
Данные: `01_Tracking_Data/03_Floor_Planar_Track.csv`  
Композиция: `03_3D_CAMERA_TRACKER_SHADOW_CATCHER`

Движение плоскости пола оценено по устойчивым точкам и оптическому потоку. Заголовок MOTION и его мягкая тень преобразованы в перспективную плоскость и следуют за поверхностью в течение шота. Текстура заголовка — `05_Graphics/MOTION_3D_Floor_Title_Texture.png`.

Для нативного 3D Camera Tracker: выдели слой исходника → **Tracker → Track Camera**; дождись Analyzing in background и Solving camera; на точках пола выбери Set Ground Plane and Origin; затем Create Shadow Catcher, Camera and Light; добавь 3D Text; включи Cast Shadows; у Shadow Catcher выставь Accepts Shadows: Only; подстрой Light и включи Motion Blur.

Визуальный результат сцены 3 запечён в overlay-последовательность и использует трекинг плоскости пола. Это не подменяет нативный solve 3D Camera Tracker, если его наличие отдельно проверяется преподавателем.
