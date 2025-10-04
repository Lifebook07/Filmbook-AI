# Filmbook.ai — статический лендинг

Этот архив можно перетащить в **Netlify Drop** для моментального деплоя без Git:
1) Открой https://app.netlify.com/drop
2) Перетащи сюда ZIP `filmbook_landing.zip`
3) Получишь адрес вида `https://...netlify.app`

## Подключение домена на Gandi (минимально, только `www` пока)
1) В настройках сайта Netlify добавь домен `www.filmbook.ai`
2) Netlify покажет CNAME-цель вида `your-site.netlify.app`
3) На Gandi создай запись CNAME:
   - Host: `www`
   - Value: `your-site.netlify.app`
4) Подожди распространения DNS. SSL выпустится автоматически.

Чтобы `filmbook.ai` (без www) тоже открывался, на старте сделай редирект в Gandi: `filmbook.ai` → `www.filmbook.ai` (или позже перенеси DNS к Netlify).

## Замена ссылки «Подписаться»
В `index.html` найди `https://example.com/subscribe` и замени на ссылку формы (Mailchimp/Google Form).

— Док
