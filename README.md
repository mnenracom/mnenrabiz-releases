# МНЕНРАБИЗНЕС

Локальная Windows-программа для анализа финансовых отчётов Ozon из Excel.

> Текущая версия: **0.1.0 Alpha 1**
> Статус: **публичное тестирование**
> Платформа: **Windows 10/11, 64-bit**

[![Скачать Setup](https://img.shields.io/badge/Скачать_Setup-Рекомендуется-0B5FFF?style=for-the-badge&logo=windows)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.1.0-alpha.1/MnenraBiz-0.1.0-alpha.1-win-x64-setup.exe)
[![Portable](https://img.shields.io/badge/Portable-Без_установки-2F855A?style=for-the-badge)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.1.0-alpha.1/MnenraBiz-0.1.0-alpha.1-win-x64-portable.exe)
[![Страница релиза](https://img.shields.io/badge/Страница_релиза-v0.1.0--alpha.1-4A5568?style=for-the-badge&logo=github)](https://github.com/mnenracom/mnenrabiz-releases/releases/tag/v0.1.0-alpha.1)
[![SHA-256](https://img.shields.io/badge/SHA--256-Проверить-805AD5?style=for-the-badge)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.1.0-alpha.1/SHA256SUMS.txt)

![Финансовая панель МНЕНРАБИЗНЕС 0.1 Alpha 1](assets/dashboard-alpha-1-current.png)

## Что Это

МНЕНРАБИЗНЕС помогает разбирать отчёты Ozon и видеть финансовый результат периода: продажи, возвраты, начисления, удержания, расходы, себестоимость, прибыль, динамику по дням, товары и Excel-экспорт.

## Что Умеет Alpha 1

- импорт отчёта реализации Ozon;
- импорт отчёта начислений Ozon;
- импорт базы себестоимости;
- финансовый Dashboard;
- аналитика по дням;
- ТОП и антирейтинг товаров;
- факторы финансового результата;
- контроль отсутствующей себестоимости;
- реестр возвратов;
- расшифровка показателей до операций и строк Excel;
- просмотр операций и строк исходных отчётов;
- сохранение периодов на компьютере пользователя;
- экспорт итогового отчёта в Excel.

## Как Начать

1. Скачайте **Setup**.
2. Установите приложение.
3. Откройте раздел Ozon.
4. Загрузите отчёт реализации, отчёт начислений и базу себестоимости.
5. Проверьте Dashboard.
6. Дополните себестоимость и статусы возвратов при необходимости.
7. Экспортируйте отчёт в Excel.

## Что Скачать

| Вариант | Для кого |
| --- | --- |
| [Setup](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.1.0-alpha.1/MnenraBiz-0.1.0-alpha.1-win-x64-setup.exe) | Рекомендуется большинству пользователей |
| [Portable](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.1.0-alpha.1/MnenraBiz-0.1.0-alpha.1-win-x64-portable.exe) | Запуск без установки |
| [SHA256SUMS.txt](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.1.0-alpha.1/SHA256SUMS.txt) | Проверка целостности файлов |

## Системные Требования

- Windows 10 или Windows 11;
- 64-bit.

## Конфиденциальность

- Excel обрабатываются локально;
- исходные Excel не изменяются;
- данные не отправляются на сервер;
- сохранённые периоды находятся на компьютере пользователя.

## Важные Ограничения Alpha 1

- Wildberries ещё не реализован;
- фактическое банковское перечисление не определяется без отдельного источника;
- доступный к выплате баланс не определяется без API или актуального отчёта;
- точная прибыль требует полной себестоимости;
- точная прибыль требует финальных статусов возвратов;
- налоги не рассчитываются;
- внешние расходы бизнеса не учитываются автоматически;
- установочные файлы Alpha 1 не подписаны цифровой подписью, поэтому Windows SmartScreen может показать предупреждение;
- версия предназначена для тестирования и может содержать ошибки.

## Проверка Загрузки

Скачайте `SHA256SUMS.txt` со страницы релиза и сравните SHA-256 скачанного файла:

```powershell
Get-FileHash .\MnenraBiz-0.1.0-alpha.1-win-x64-setup.exe -Algorithm SHA256
Get-FileHash .\MnenraBiz-0.1.0-alpha.1-win-x64-portable.exe -Algorithm SHA256
```

Для Alpha 1 опубликованы значения:

```text
c57266903f701d33dab85066af617014ee53c198829c3213dc94b2f3e5fcec47  MnenraBiz-0.1.0-alpha.1-win-x64-setup.exe
526ebd70b05aff53d606e07492f3f6963ededfaca0bcca67b82650601ec2a29f  MnenraBiz-0.1.0-alpha.1-win-x64-portable.exe
```

## Обратная Связь

Ошибки и предложения можно отправлять через [GitHub Issues](https://github.com/mnenracom/mnenrabiz-releases/issues).

## О Репозитории

Этот публичный репозиторий содержит страницу программы, публичные release notes и ссылки на загрузку. Исходный код приложения здесь не публикуется.
