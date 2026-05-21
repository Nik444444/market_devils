# Market Devils — Deploy на Vercel

## Шаг 1 — Получи API ключ
Иди на https://console.anthropic.com → API Keys → Create Key
Скопируй ключ (начинается с sk-ant-...)

## Шаг 2 — Залей на GitHub
1. Создай новый репо на github.com (назови market-devils)
2. Залей эту папку:
   git init
   git add .
   git commit -m "Market Devils"
   git remote add origin https://github.com/ТВОЙ_ЮЗЕР/market-devils.git
   git push -u origin main

## Шаг 3 — Деплой на Vercel
1. Иди на vercel.com → New Project → Import из GitHub
2. В разделе Environment Variables добавь:
   Name: VITE_ANTHROPIC_API_KEY
   Value: sk-ant-твой_ключ
3. Нажми Deploy

## Готово!
Vercel даст тебе URL типа https://market-devils.vercel.app
Этот URL вставляй в Telegram бота как WebApp
