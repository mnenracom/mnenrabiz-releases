# МНЕНРАБИЗНЕС

Локальная Windows-программа для анализа финансовых отчётов Ozon и Wildberries, себестоимости и финансового результата.

> Текущая версия: **0.3.0 Alpha 3**
> Статус: **публичное тестирование**
> Платформа: **Windows 10/11, 64-bit**

[![Скачать Setup](https://img.shields.io/badge/Скачать_Setup-Рекомендуется-0B5FFF?style=for-the-badge&logo=windows)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.3.0-alpha.1/MNENRABIZ-Setup-0.3.0-alpha.1.exe)
[![Portable](https://img.shields.io/badge/Portable-Без_установки-2F855A?style=for-the-badge)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.3.0-alpha.1/MNENRABIZ-Portable-0.3.0-alpha.1.exe)
[![Страница релиза](https://img.shields.io/badge/Страница_релиза-v0.3.0--alpha.1-4A5568?style=for-the-badge&logo=github)](https://github.com/mnenracom/mnenrabiz-releases/releases/tag/v0.3.0-alpha.1)
[![SHA-256](https://img.shields.io/badge/SHA--256-Проверить-805AD5?style=for-the-badge)](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.3.0-alpha.1/SHA256SUMS.txt)

![Общий Dashboard МНЕНРАБИЗНЕС 0.3 Alpha 3](assets/alpha-3-combined-dashboard.png)

## Скриншоты Alpha 3

| Ozon | Wildberries |
| --- | --- |
| ![Финансовый Dashboard Ozon](assets/alpha-3-ozon-dashboard.png) | ![Финансовый Dashboard Wildberries](assets/alpha-3-wildberries-dashboard.png) |

| Контроль себестоимости | Пояснение расчёта |
| --- | --- |
| ![Контроль отсутствующей себестоимости](assets/alpha-3-cost-control.png) | ![Пояснение финансового расчёта](assets/alpha-3-calculation.png) |

![Настройка PDF по итогам периода](assets/alpha-3-pdf-preview.png)

## Что Это

МНЕНРАБИЗНЕС помогает продавцам Ozon и Wildberries разбирать финансовые отчёты, учитывать себестоимость и видеть продажи, возвраты, расходы, расчётный финансовый результат, предварительную прибыль и банковские поступления. Банк показывается отдельно от прибыли и не меняет её расчёт.

## Новое В Alpha 3

- Wildberries: кабинеты, недельные финансовые отчёты, ZIP/XLSX import, выплаты, расходы, продажи, возвраты и предварительная прибыль;
- Combined Dashboard Ozon + Wildberries с единым периодом, вкладом площадок и календарным сравнением;
- встроенный Cost Catalog с редактированием, Excel import/export и контролем товаров без себестоимости;
- PDF по итогам периода для Ozon, Wildberries и общего раздела;
- безопасное Demo только для чтения, которое можно открыть без собственных файлов;
- обновлённое обучение первого запуска и восстановление последнего рабочего раздела.

## Что Умеет Alpha 3

- импортировать финансовые отчёты Ozon;
- импортировать недельные отчёты Wildberries из XLSX, ZIP или папки выгрузок;
- учитывать продажи, возвраты, начисления, расходы и себестоимость;
- сравнивать Ozon и Wildberries за единый период;
- отдельно сверять банковские поступления;
- показывать предварительные суммы, диапазоны и ограничения исходных данных;
- объяснять состав финансовых показателей;
- экспортировать локальные XLSX и PDF.

## Как Начать

1. Скачайте **Setup**.
2. Установите приложение.
3. При первом запуске пройдите или пропустите обучение.
4. Для знакомства можно сразу открыть Demo.
5. Для своих данных выберите Ozon или Wildberries.
6. Импортируйте поддерживаемые отчёты.
7. Заполните себестоимость.
8. При необходимости добавьте банковскую выписку.
9. Проверьте Dashboard и пояснения расчётов.
10. Сформируйте PDF по итогам периода.

## Что Скачать

| Вариант | Для кого |
| --- | --- |
| [Setup](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.3.0-alpha.1/MNENRABIZ-Setup-0.3.0-alpha.1.exe) | Рекомендуется большинству пользователей |
| [Portable](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.3.0-alpha.1/MNENRABIZ-Portable-0.3.0-alpha.1.exe) | Запуск без установки |
| [SHA256SUMS.txt](https://github.com/mnenracom/mnenrabiz-releases/releases/download/v0.3.0-alpha.1/SHA256SUMS.txt) | Проверка целостности файлов |
| [Страница релиза](https://github.com/mnenracom/mnenrabiz-releases/releases/tag/v0.3.0-alpha.1) | Release notes и файлы Alpha 3 |

## Системные Требования

- Windows 10 version 1809 или новее либо Windows 11;
- 64-bit processor.

## Конфиденциальность

- отчёты и расчёты обрабатываются локально;
- исходные файлы не изменяются;
- приложение не отправляет пользовательские финансовые файлы разработчику;
- рабочие наборы, настройки и банковские сопоставления сохраняются на компьютере пользователя.

## Важные Ограничения Alpha 3

- Alpha предназначена для тестирования и может содержать ошибки;
- Setup и Portable не подписаны коммерческой цифровой подписью, поэтому Windows SmartScreen может показать предупреждение о неизвестном издателе;
- банковское поступление не является прибылью и не меняет её расчёт;
- товары без себестоимости не считаются товарами с нулевой себестоимостью;
- прибыль может быть предварительной или показываться диапазоном при неполных данных;
- расходы Wildberries на границах календарного периода могут быть оценочными;
- налоги не рассчитываются;
- приложение не является бухгалтерской системой или налоговой декларацией.

Не отключайте Windows Defender или SmartScreen. Перед запуском сверяйте SHA-256 скачанных файлов.

## Проверка Загрузки

Скачайте `SHA256SUMS.txt` со страницы релиза и сравните SHA-256:

```powershell
Get-FileHash .\MNENRABIZ-Setup-0.3.0-alpha.1.exe -Algorithm SHA256
Get-FileHash .\MNENRABIZ-Portable-0.3.0-alpha.1.exe -Algorithm SHA256
```

Для Alpha 3 опубликованы значения:

```text
afe5b6bef3773c2dae77663469312f19feefdd4a0230e6795b614d0c2e426792  MNENRABIZ-Setup-0.3.0-alpha.1.exe
971fbd4238f2839cda3d9a4ed9630530da31090f9e0aeffb208eca84497423c4  MNENRABIZ-Portable-0.3.0-alpha.1.exe
```

## Обратная Связь

Ошибки и предложения можно отправлять через [GitHub Issues](https://github.com/mnenracom/mnenrabiz-releases/issues).

## О Репозитории

Этот публичный репозиторий содержит страницу программы, публичные release notes и ссылки на загрузку. Исходный код приложения здесь не публикуется. История Alpha 1 и Alpha 2 сохранена в предыдущих GitHub Releases.
