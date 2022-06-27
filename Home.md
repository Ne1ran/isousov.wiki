Данный проект - программа API-сервер, которая может принимать http-запросы от пользователя и возвращать ответы в виде страниц html. В программу интегрирован сборщик модулей фреймворк Maven. С его помощью в проект был импортирован фреймворк Spring с большинством его комплектующих, а также библиотека для валидации данных. Проект работает с базой данный PostgreSQL, в которой хранится необходимая информация для работы программы.

# Функциональные требования. 
Программа должна отвечать на следующие http-запросы:
1. api/register;
2. api/activation?code=<код активации, который был отправлен пользователю>;
3. api/login;
4. api/organization/list;
5. api/organization/{id:.+};
6. api/organization/update;
7. api/organization/save;
8. api/office/list/{orgId:.+};
9. api/office/{id:.+};
10. api/office/update;
11. api/office/save;
12. api/user/list;
13. api/user/{id:.+};
14. api/user/update;
15. api/user/save.

В случае возникновения ошибки в тело запроса должен отправляться текст ошибки.

Диаграмма вариантов использования:

![изображение](https://user-images.githubusercontent.com/77550536/175968553-d6e53944-1573-49ec-87cc-7ba01a6be10d.png)

Диаграмма классов:

![изображение](https://user-images.githubusercontent.com/77550536/175968769-7f579d82-0259-4d8a-8012-e91e68e34a4f.png)

Диаграмма компонентов:

![изображение](https://user-images.githubusercontent.com/77550536/175968999-9a1aeb03-2516-43cd-ac6c-21da012b4348.png)

Диаграмма последовательности:

![изображение](https://user-images.githubusercontent.com/77550536/175969050-59f034cc-6804-4696-9be2-c1dee1756e41.png)

# Интеграция модулей в приложении.
