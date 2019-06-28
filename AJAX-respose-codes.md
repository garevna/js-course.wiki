# :clipboard: Status

:ballot_box_with_check: **200** ( OK )

<sup>ответ на успешные `GET`, `PUT`, `PATCH` или `DELETE`</sup>

<sup>Этот код также используется для POST, который не приводит к созданию нового ресурса</sup>

:ballot_box_with_check: **201** ( Created )

<sup>ответ на `POST`, который приводит к созданию нового ресурса</sup>

:ballot_box_with_check: **204** ( Нет содержимого )

<sup>ответ _без тела_ на успешный запрос (например, на запрос `DELETE` )</sup>

:ballot_box_with_check: **400** ( Bad Request )

<sup>запрос искажен ( например, если тело не может быть проанализировано )</sup>

:ballot_box_with_check: **401** ( Unauthorized )

<sup>не указаны или недействительны данные аутентификации</sup>

:ballot_box_with_check: **403** ( Forbidden )

<sup>аутентификация прошла успешно, но пользователь не имеет прав доступа к ресурсу</sup>

:ballot_box_with_check: **404** ( Not found )

<sup>запрашивается несуществующий ресурс</sup>

:ballot_box_with_check: **405** ( Method Not Allowed )

<sup>запрошенный HTTP-метод не разрешен для данного пользователя</sup>

:ballot_box_with_check: **410** ( Gone )

<sup>ресурс в этой endpoint больше не доступен

:ballot_box_with_check: **415** ( Unsupported Media Type )

<sup>в заголовке запроса указан неправильный тип содержимого</sup>

:ballot_box_with_check: **429** ( Too Many Requests )

<sup>пользователь отправил слишком много запросов за заданный промежуток времени</sup>
