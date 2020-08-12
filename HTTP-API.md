---

# Template

---

# POST /api/rooms

Description

```
🎲 채팅방 생성
```

Request Header

```json
Content-Type: "application/json"
```

Request Body

```json
{
	"title": "study spring"
}
```

Response Status Code

```
🐯201 => 생성 성공
```

---

# GET /api/rooms

Description

```
🎲 모든 채팅방 조회 
```

Request Header

```json
Accept: "application/json"
```

Response Status Code

```
🐯200 => OK
```

Response Body

```json
{
	"rooms": [
		{
			"id": 1,
			"title": "spring"
		},
		{
			"id": 2,
			"title": "react"
		}
	]
}
```

---

# GET /api/rooms/{room_id}

Description

```
🎲 채팅방 조회
```

Request Header

```json
Accept: "application/json"
```

Response Status Code

```
🐯200 => OK
```

Response Body

```json
{
	"room": {
			"id": 1,
			"title": "spring"
		},
	"messages": [
		{
			"id": 1,
			"contents": "hi",
			"createdAt": "2019-09-12 12:12:12",    
			"messageType": "text"
		},
		{
			"id": 2,
			"contents": "ok",
			"createdAt": "2019-09-12 12:13:40",
			"messageType": "text"
		}
	]
}
```