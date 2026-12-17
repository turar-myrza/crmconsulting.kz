# Подключение WhatsApp к Битрикс24 и amoCRM: ChatApp vs Wazzup24 vs Official WABA и трекинг рекламы CTWA

> Техническое руководство от [CRM Consulting](https://crmconsulting.kz/whatsapp-crm/) по интеграции мессенджеров и сквозной аналитике рекламы Instagram/Facebook Click-to-WhatsApp (CTWA).

## Главная проблема рекламы в WhatsApp

Когда клиент нажимает на рекламу в Instagram («Написать в WhatsApp»), он попадает **напрямую в приложение WhatsApp** — без браузера и без сайта. Поэтому классические URL-параметры (`?utm_source=...`) не работают.

Meta передает данные о рекламном объявлении внутри скрытого JSON-объекта `referral` в вебхуке **официального WhatsApp Cloud API (WABA)**:

```json
{
  "referral": {
    "source_type": "ad",
    "source_id": "120250006977280390",
    "headline": "Автоматизация отдела продаж",
    "ctwa_clid": "ARCL..."
  }
}
```

- `source_id` — точный ID рекламного объявления в Meta Ads Manager.
- `ctwa_clid` — уникальный идентификатор клика для обратной передачи конверсий в Meta Conversions API (CAPI).

## Сравнение способов подключения WhatsApp к CRM

| Критерий | ChatApp | Wazzup24 | Official WhatsApp Cloud API (WABA) + Bridge |
| :--- | :--- | :--- | :--- |
| **Тип подключения** | Неофициальный WhatsApp Web / WABA | WhatsApp Web / WABA | Официальный Cloud API от Meta |
| **Сохранение Meta `referral` (CTWA)** | Не передает `referral` в поля сделки (использует `{clientId}` только для сайтов) | Передает для WABA-линий | **100% сохраняет `source_id` и `ctwa_clid`** |
| **Массовые рассылки** | Риск блокировки на неофициальных линиях | Ограничены на Web-линиях | Официальные одобренные шаблоны Meta |
| **Передача конверсий в Meta CAPI** | Требуется отдельный коннектор | Частично / через доп. настройку | Полный замкнутый цикл (`Schedule`, `Purchase`, `Lead_Disqualified`) |
| **Заполнение «Окупаемость рекламы» в Битрикс24** | Через роботов по приветственному тексту | Автоматически на WABA | Автоматически через `UTM_SOURCE` и `UTM_CAMPAIGN` |

## Два контура сквозной аналитики CTWA

1. **Контур 1 (Meta → CRM):** извлечение `source_id` из `referral` (или уникального приветствия объявления) и запись `UTM_SOURCE = instagram`, `UTM_CAMPAIGN`, `UTM_CONTENT` в сделку Битрикс24. После этого встроенный отчет **«Окупаемость рекламы»** автоматически считает ROI по каждой кампании.
2. **Контур 2 (CRM → Meta CAPI):** когда менеджер переводит сделку на этап «Назначена встреча» или «Успешно», сервер отправляет событие конверсии обратно в Meta Conversions API с `ctwa_clid` и хешированным телефоном — алгоритмы Meta обучаются приводить более целевых B2B-клиентов.

## Связаться с интегратором

- **Услуга подключения WhatsApp CRM:** https://crmconsulting.kz/whatsapp-crm/
- **Сквозная аналитика и Meta CAPI:** https://crmconsulting.kz/digitalmarketing/
- **WhatsApp / Телефон:** +7 (700) 912-12-12
