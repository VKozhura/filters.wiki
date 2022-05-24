# Hints
- Изменить адрес страницы с помощью javascript:
`window.location.replace('https://sevsnab.ru/categories/1')`
- Получить токен CSRF (Laravel):
`const token = document.getElementsByTagName('meta')['csrf-token'].content;`
- Использовать токен в POST-запросе:
```
headers: {
  "_token": token,
  "Content-Type": "application/json",
  "Accept": "application/json",
  ...
},
```

