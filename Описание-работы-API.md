## Проверка работоспособности микросервиса (healthcheck)

`Метод запроса:` GET

`Endpoint:`
[https://thesisttsp2000250824trial.hanatrial.ondemand.com/thesisTts-1.0/check](https://thesisttsp2000250824trial.hanatrial.ondemand.com/thesisTts-1.0/check)

`В случае успешного ответа: ` ответ возвращается в формате JSON
{ 
    "status": "OK" 
}

`В случае ошибки:` возвращается http-код - 503 Service Unavailable
## Получение синтезированной речи по текстовому запросу

`Метод запроса:` POST

`Endpoint:`
[https://thesisttsp2000250824trial.hanatrial.ondemand.com/thesisTts-1.0/get_audio](https://thesisttsp2000250824trial.hanatrial.ondemand.com/thesisTts-1.0/get_audio)

`Тело запроса в формате JSON: `
{ 
    "input": "Привет" 
}

`В случае успешного ответа: ` возвращается массив байт (byte[]) с http-заголовком audio/x-wav

`В случае ошибки в обработке: ` ответ возвращается в формате JSON:
{ 
    "status": "ERROR",
    "description": "err_msg"
}