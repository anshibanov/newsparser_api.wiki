# Документация по методам

## /add/<string:category>/
**POST** Добавить новость

`curl -d '{"link":"https://www.kommersant.ru/doc/4474290"}' -H "Content-Type: application/json" -X POST http://188.235.255.50:5000/add/Politic/`

## /edit/<string:article_id>/
**POST** отредактировать новость 

`curl -d '{"order": 30}' -H "Content-Type: application/json" -X POST http://192.168.2.33:5000/edit/5a4ed60c-30f4-4e5d-a326-ba57d78f6e1e/`

edit может менять не только order, но и все переменные навести (name, text)

## /delete/<string:article_id>/
**GET**

Просто в URL ставим UUID новости, которую нужно удалить

## /read/<string:article_id>/

**GET** получить новость. Отдаёт словарь json

Просто в URL ставим UUID новости, которую нужно получить