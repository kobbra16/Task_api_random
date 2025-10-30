# Task_api_random
__Задача__
1.Подготовить GET, POST и PUT запросы для любого реального сервиса. Под реальным сервисом имеется ввиду реально работающий веб-сервис (например, интернет магазин)
2.Запросы должны быть выполнены в POSTMAN.
3.Как минимум один запрос должен содержать токен авторизации
__Результат:__ файл коллекции POSTMAN
Критерии проверки: проверяющий воспроизвести запросы, не совершая дополнительных действий,кроме как открыть присланную коллекцию и выполнить эти запросы


Collection GET,POST,DELETE
```
{
	"info": {
		"_postman_id": "e5730e96-8631-4a5e-98e4-0b0784db5702",
		"name": "In github_dummy_api",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "37226616"
	},
	"item": [
		{
			"name": "Get_User_by_id",
			"request": {
				"auth": {
					"type": "apikey",
					"apikey": [
						{
							"key": "value",
							"value": "{{app-id}}",
							"type": "string"
						},
						{
							"key": "key",
							"value": "app-id",
							"type": "string"
						},
						{
							"key": "in",
							"value": "header",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"url": {
					"raw": "{{dummy_url}}/user/:id",
					"host": [
						"{{dummy_url}}"
					],
					"path": [
						"user",
						":id"
					],
					"variable": [
						{
							"key": "id",
							"value": "60d0fe4f5311236168a109ce"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Create_User",
			"request": {
				"auth": {
					"type": "apikey",
					"apikey": [
						{
							"key": "value",
							"value": "{{app-id}}",
							"type": "string"
						},
						{
							"key": "key",
							"value": "app-id",
							"type": "string"
						},
						{
							"key": "in",
							"value": "header",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\r\n    \"firstName\": \"Rudi\",\r\n    \"lastName\": \"Droste\",\r\n    \"email\": \"rudi123121111@example.com\"\r\n }",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "{{dummy_url}}/user/:id/create",
					"host": [
						"{{dummy_url}}"
					],
					"path": [
						"user",
						":id",
						"create"
					],
					"variable": [
						{
							"key": "id",
							"value": ""
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Update_User",
			"request": {
				"auth": {
					"type": "apikey",
					"apikey": [
						{
							"key": "value",
							"value": "{{app-id}}",
							"type": "string"
						},
						{
							"key": "key",
							"value": "app-id",
							"type": "string"
						},
						{
							"key": "in",
							"value": "header",
							"type": "string"
						}
					]
				},
				"method": "PUT",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\r\n    \"id\": \"60d0fe4f5311236168a109ce\",\r\n    \"title\": \"mr\",\r\n    \"firstName\": \"RRudi1111\",\r\n    \"lastName\": \"DDroste11111\",\r\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "{{dummy_url}}/user/:id?firstName=John&lastName=Doe",
					"host": [
						"{{dummy_url}}"
					],
					"path": [
						"user",
						":id"
					],
					"query": [
						{
							"key": "firstName",
							"value": "John"
						},
						{
							"key": "lastName",
							"value": "Doe"
						}
					],
					"variable": [
						{
							"key": "id",
							"value": "60d0fe4f5311236168a109ce"
						}
					]
				}
			},
			"response": []
		}
	]
}
```
