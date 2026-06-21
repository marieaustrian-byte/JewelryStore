# JewelryStore — Интернет-магазин бижутерии (MVP)

## Назначение проекта
Веб-приложение для продажи бижутерии. Покупатели могут просматривать каталог, добавлять товары в корзину и оформлять заказы. Администраторы управляют товарами, категориями и заказами.

## Структура решения
Проект построен на **Clean Architecture**:

| Проект | Назначение |
|--------|------------|
| `JewelryStore.Domain` | Сущности, перечисления, интерфейсы репозиториев |
| `JewelryStore.Application` | DTO, интерфейсы сервисов, бизнес-логика |
| `JewelryStore.Infrastructure` | Реализация репозиториев, DbContext, миграции |
| `JewelryStore.Web` | Blazor Server UI, настройка DI и middleware |
| `JewelryStore.Tests` | Unit-тесты (NUnit) |

## Используемые технологии
- **.NET 8.0**
- **Blazor Server**
- **Entity Framework Core** (Code-First)
- **MS SQL Server** (LocalDB)
- **ASP.NET Core Identity**
- **Bootstrap 5**

## Инструкция по запуску

### Требования
- Visual Studio 2022
- .NET 8.0 SDK
- SQL Server LocalDB

### Шаги
1. Клонировать репозиторий:
   ```bash
   git clone <ссылка на репозиторий>