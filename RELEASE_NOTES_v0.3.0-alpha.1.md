# МНЕНРАБИЗНЕС 0.3 Alpha 3

Третья публичная Alpha-версия добавляет Wildberries, общий Dashboard двух площадок, встроенный каталог себестоимости, PDF-итоги периода и безопасное Demo.

[![Скачать Setup](https://img.shields.io/badge/Скачать_Setup-Рекомендуется-0B5FFF?style=for-the-badge&logo=windows)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.3.0-alpha.1/MNENRABIZ-Setup-0.3.0-alpha.1.exe)
[![Portable](https://img.shields.io/badge/Portable-Без_установки-2F855A?style=for-the-badge)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.3.0-alpha.1/MNENRABIZ-Portable-0.3.0-alpha.1.exe)
[![SHA-256](https://img.shields.io/badge/SHA--256-Проверить-805AD5?style=for-the-badge)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.3.0-alpha.1/SHA256SUMS.txt)

## Интерфейс Alpha 3

### Общий Dashboard Ozon + Wildberries

![Общий Dashboard Alpha 3](https://raw.githubusercontent.com/mnenracom/mnenrabiz-releases/main/assets/alpha-3-combined-dashboard.png)

Общий раздел показывает расчётный результат и вклад двух площадок, продажи, возвраты, расходы, себестоимость и банковские поступления за единый период. Банк отделён от прибыли.

### Ozon

![Финансовый Dashboard Ozon](https://raw.githubusercontent.com/mnenracom/mnenrabiz-releases/main/assets/alpha-3-ozon-dashboard.png)

Dashboard Ozon показывает предварительную прибыль, начисления, продажи, возвраты, динамику по дням и отдельно сопоставленные банковские поступления.

### Wildberries

![Финансовый Dashboard Wildberries](https://raw.githubusercontent.com/mnenracom/mnenrabiz-releases/main/assets/alpha-3-wildberries-dashboard.png)

Wildberries поддерживает кабинеты, недельные финансовые отчёты, расчётную базу выплаты, продажи, возвраты, расходы, себестоимость и предварительную прибыль.

### Контроль Себестоимости

![Контроль отсутствующей себестоимости](https://raw.githubusercontent.com/mnenracom/mnenrabiz-releases/main/assets/alpha-3-cost-control.png)

Встроенный контроль показывает товары без цены. Отсутствующая себестоимость не считается нулевой и явно влияет на статус предварительной прибыли.

### Пояснение Расчёта

![Пояснение финансового расчёта](https://raw.githubusercontent.com/mnenracom/mnenrabiz-releases/main/assets/alpha-3-calculation.png)

Денежные показатели можно открыть и проверить по понятному составу расчёта Ozon и Wildberries.

### PDF По Итогам Периода

![Настройка PDF](https://raw.githubusercontent.com/mnenracom/mnenrabiz-releases/main/assets/alpha-3-pdf-preview.png)

Пользователь выбирает разделы отчёта и формирует локальный PDF без банковских реквизитов и сырых строк исходных файлов.

## Что Нового

### Wildberries

- кабинеты Wildberries;
- импорт недельных финансовых отчётов из XLSX, ZIP или папки выгрузок;
- выплаты, расходы, продажи, возвраты и предварительная прибыль;
- финансовые недели и календарное представление;
- явные ограничения и оценочные границы периода.

### Общее

- Combined Dashboard Ozon + Wildberries;
- единый период сравнения;
- вклад каждой площадки;
- календарное сравнение продаж, возвратов и финансового результата.

### Себестоимость

- встроенный Cost Catalog;
- редактирование себестоимости внутри программы;
- import/export Excel;
- товары без себестоимости не считаются нулём.

### PDF

- итоги периода;
- отдельные отчёты Ozon и Wildberries;
- общий отчёт двух площадок;
- настройка состава перед сохранением.

### Demo И Первый Запуск

- Demo позволяет посмотреть Ozon, Wildberries и общий раздел без собственных файлов;
- синтетические данные доступны только для чтения;
- обновлено обучение первого запуска;
- восстанавливается последний рабочий раздел.

## Скачать

### Setup, рекомендуется

Файл: `MNENRABIZ-Setup-0.3.0-alpha.1.exe`

Размер: `98 756 425` bytes

SHA-256: `afe5b6bef3773c2dae77663469312f19feefdd4a0230e6795b614d0c2e426792`

Setup устанавливает программу и создаёт Windows shortcuts. Рабочие данные не удаляются автоматически при удалении приложения.

### Portable

Файл: `MNENRABIZ-Portable-0.3.0-alpha.1.exe`

Размер: `98 340 203` bytes

SHA-256: `971fbd4238f2839cda3d9a4ed9630530da31090f9e0aeffb208eca84497423c4`

Portable запускается без установки, но сохраняет настройки и рабочие данные в стандартном пользовательском каталоге приложения.

## Важно

Это тестовая Alpha-версия, которая может содержать ошибки.

Setup и Portable пока не подписаны коммерческой цифровой подписью. Windows SmartScreen может показать предупреждение о неизвестном издателе. Не отключайте Windows Defender или SmartScreen; сверяйте SHA-256 файлов перед запуском.

- банковское поступление не является прибылью и не меняет её расчёт;
- отсутствующая себестоимость не считается нулевой;
- прибыль может быть предварительной или показываться диапазоном;
- расходы Wildberries на границах календарного периода могут быть оценочными;
- налоги не рассчитываются;
- приложение не является бухгалтерской системой или налоговой декларацией.

## Системные Требования

- Windows 10 version 1809 или новее либо Windows 11;
- 64-bit processor.

## Проверка Файлов

SHA-256 опубликованы в `SHA256SUMS.txt`:

```text
afe5b6bef3773c2dae77663469312f19feefdd4a0230e6795b614d0c2e426792  MNENRABIZ-Setup-0.3.0-alpha.1.exe
971fbd4238f2839cda3d9a4ed9630530da31090f9e0aeffb208eca84497423c4  MNENRABIZ-Portable-0.3.0-alpha.1.exe
```

Проверка в PowerShell:

```powershell
Get-FileHash .\MNENRABIZ-Setup-0.3.0-alpha.1.exe -Algorithm SHA256
Get-FileHash .\MNENRABIZ-Portable-0.3.0-alpha.1.exe -Algorithm SHA256
```
