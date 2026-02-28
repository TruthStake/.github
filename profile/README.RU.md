# TruthStake

Платформа предсказательных рынков (prediction market) с on-chain settlement, внутренним токеном и лимитным ордербуком

## О проекте

TruthStake позволяет пользователям торговать исходами событий через условные токены. Платформа объединяет off-chain бекенд для управления каталогом рынков, пользователями и ордерами с on-chain смарт-контрактами для расчётов, обмена токенов и резолюции рынков

## Архитектура

```
USDT (внешний стейблкоин)
        |
  TokenExchange (обмен 1:1, fee 5%)
        |
  SystemToken (SYS, внутренний токен)
        |
  MarketFactory (split/merge/resolve/redeem)
        |
  ConditionalTokens (ERC-1155 outcome tokens)
        |
  Exchange (on-chain limit order book)
```

## Репозитории

### truthstake-api
Python бекенд (ASGI). Пользователи, кошельки, off-chain ордера, каталог рынков, комментарии, нотификации. PostgreSQL, JWT авторизация, интеграционные тесты

### truthstake-contracts
Solidity смарт-контракты (Hardhat). 6 контрактов, все основные с UUPS upgradeable proxy. Деплой скрипты для локальной сети и Sepolia, демо-сценарии с торговлей и резолюцией. 31 тест

### truthstake-web
SvelteKit + Tailwind фронтенд. Каталог рынков, торговля, портфолио, лидерборд, депозит/вывод, профиль, нотификации. Подключение к API и смарт-контрактам

### truthstake-admin
Панель администратора на SvelteKit + Tailwind. Dashboard со статистикой, управление рынками и пользователями, CRUD категорий, Oracle для ручной резолюции рынков

## Смарт-контракты

| Контракт | Назначение |
|---|---|
| MockUSDT | Тестовый ERC-20 (6 decimals), заменяется на реальный USDT на mainnet |
| SystemToken | Внутренний ERC-20, mint/burn через authorized minters (UUPS) |
| TokenExchange | Обмен USDT на SYS по курсу 1 к 1, комиссия 5% (UUPS) |
| ConditionalTokens | ERC-1155 outcome tokens с детерминистическим tokenId (UUPS) |
| MarketFactory | Жизненный цикл рынков, split/merge/resolve/redeem, комиссия 5% (UUPS) |
| Exchange | Лимитный ордербук, цены в basis points 0-10000 (UUPS) |

## Комиссии

TokenExchange берёт 5% с каждого обмена USDT на SYS (в USDT, на treasury). MarketFactory берёт 5% при redeem выигрыша (в SYS, на treasury). Оба параметра настраиваются owner-ом, максимум 10%

## Стек технологий

**Бекенд** — Python, ASGI, PostgreSQL, JWT, bcrypt

**Контракты** — Solidity, Hardhat, OpenZeppelin UUPS, TypeScript тесты

**Веб-клиент** — SvelteKit, TypeScript, Tailwind CSS, Lightweight-charts

**Админка** — SvelteKit 2, Svelte 5, TypeScript, Tailwind CSS

## Быстрый старт

Для локальной разработки нужны Node.js 18+, Python, Docker (для PostgreSQL)

1. Запустить PostgreSQL и бекенд из truthstake-api на порту 8000
2. Запустить Hardhat ноду и задеплоить контракты из truthstake-contracts
3. Запустить веб-клиент из truthstake-web на порту 5173
4. При необходимости запустить админку из truthstake-admin на порту 5174

Подробные инструкции по запуску каждого компонента находятся в README соответствующего репозитория