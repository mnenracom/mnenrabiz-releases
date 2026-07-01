# МНЕНРАБИЗНЕС 0.1 Alpha 1

Первая публичная тестовая версия Windows-программы для анализа финансовых отчётов Ozon.

[![Скачать Setup](https://img.shields.io/badge/Скачать_Setup-Рекомендуется-0B5FFF?style=for-the-badge&logo=windows)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.1.0-alpha.1/MnenraBiz-0.1.0-alpha.1-win-x64-setup.exe)
[![Portable](https://img.shields.io/badge/Portable-Без_установки-2F855A?style=for-the-badge)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.1.0-alpha.1/MnenraBiz-0.1.0-alpha.1-win-x64-portable.exe)
[![SHA-256](https://img.shields.io/badge/SHA--256-Проверить-805AD5?style=for-the-badge)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.1.0-alpha.1/SHA256SUMS.txt)

## Основные Возможности

- импорт отчёта реализации Ozon;
- импорт отчёта начислений;
- загрузка базы себестоимости;
- финансовый Dashboard;
- аналитика по дням;
- анализ товаров;
- ТОП и антирейтинг;
- расходы и факторы финансового результата;
- контроль себестоимости;
- контроль возвратов;
- прозрачная расшифровка показателей до операций и строк Excel;
- Excel-экспорт;
- локальное хранение сохранённых периодов.

## Скачать

### Setup - рекомендуется

Файл: `MnenraBiz-0.1.0-alpha.1-win-x64-setup.exe`
Размер: `91 769 178` bytes (`87.52 MiB`)
SHA-256: `c57266903f701d33dab85066af617014ee53c198829c3213dc94b2f3e5fcec47`

Установка программы с ярлыком Windows. Это основной рекомендуемый вариант.

### Portable

Файл: `MnenraBiz-0.1.0-alpha.1-win-x64-portable.exe`
Размер: `79 971 359` bytes (`76.27 MiB`)
SHA-256: `526ebd70b05aff53d606e07492f3f6963ededfaca0bcca67b82650601ec2a29f`

Запуск без установки.

## Важно

Это Alpha-версия для тестирования. Установочные файлы не подписаны цифровой подписью, поэтому Windows SmartScreen может показать предупреждение.

Начисления Ozon не равны автоматически:

- фактическому банковскому перечислению;
- текущему доступному балансу;
- окончательной бухгалтерской прибыли бизнеса.

Точная прибыль может быть недоступна, если:

- не заполнена себестоимость отдельных товаров;
- не уточнён физический статус возвратов.

Налоги и внешние расходы бизнеса в Alpha 1 не рассчитываются. Wildberries ещё не реализован.

## Системные Требования

- Windows 10/11;
- 64-bit.

## Проверка Файлов

SHA-256 опубликованы в `SHA256SUMS.txt`:

```text
c57266903f701d33dab85066af617014ee53c198829c3213dc94b2f3e5fcec47  MnenraBiz-0.1.0-alpha.1-win-x64-setup.exe
526ebd70b05aff53d606e07492f3f6963ededfaca0bcca67b82650601ec2a29f  MnenraBiz-0.1.0-alpha.1-win-x64-portable.exe
```

Проверка в PowerShell:

```powershell
Get-FileHash .\MnenraBiz-0.1.0-alpha.1-win-x64-setup.exe -Algorithm SHA256
Get-FileHash .\MnenraBiz-0.1.0-alpha.1-win-x64-portable.exe -Algorithm SHA256
```
