## 회원가입

****Request****

```jsx
POST /user
```

클라이언트의 요청 본문엔 다음 내용이 포함되어 있습니다.

- 요청 형식: JSON
    - MIME 타입: `application/json`

```json
{
	"email": "string", (required)
	"username": "string", (required)
	"password": "string" (required)
}
```

### **Response**

- Status Code: 201 (성공적으로 생성했을 시)
- Status Code: 401 (생성 실패시)
- Status Code: 500 (서버 에러)

## 로그인

```jsx
POST /user/login
```

클라이언트의 요청 본문엔 다음 내용이 포함되어 있습니다.

- 요청 형식: JSON
    - MIME 타입: `application/json`

```jsx
{
	email: string, (required)
	password: string (required)
} 
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시)
- Status Code: 401 (생성 실패시)
- Status Code: 500 (서버 에러)
## 회원소유카드 요청

```jsx
GET /user/cards
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK

```json
[
	{
		"id": "integer",
		"user_id": "integer",
		"question": "string",
		"answer": "string",
		"likes":[1,2,3,4]
	},
	{
		"id": "integer",
		"user_id": "integer",
		"question": "string",
		"answer": "string",
		"likes":[1,2,3,4]
	},
	{
		"id": "integer",
		"user_id": "integer",
		"question": "string",
		"answer": "string",
		"likes":[1,2,3,4]
	}
]
```

- Status Code: 404 (생성 실패시)
- Status Code: 500 (서버 에러)

## 로그아웃

```jsx
GET /user/logout
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK
- Status Code: 404 (생성 실패시)
- Status Code: 500 (서버 에러)

## 회원수정

```jsx
PATCH /user 
```

클라이언트의 요청 본문엔 다음 내용이 포함되어 있습니다.

- 요청 형식: JSON
    - MIME 타입: `application/json`

```jsx
{
	username: string,
	password: string
}
```

## 회원삭제

```jsx
DELETE /user
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK
- Status Code: 404 (생성 실패시)
- Status Code: 500 (서버 에러)

## 카드조회

```jsx
GET /cards
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK

```json
[
	{
		"id": "integer",
		"user_id": "integer",
		"question": "string",
		"answer": "string",
		"likes":[1,2,3,4]
	},
	{
		"id": "integer",
		"user_id": "integer",
		"question": "string",
		"answer": "string",
		"likes":[1,2,3,4]
	},
	{
		"id": "integer",
		"user_id": "integer",
		"question": "string",
		"answer": "string",
		"likes":[1,2,3,4]
	},
	....
]
```

- Status Code: 404 (생성 실패시)
- Status Code: 500 (서버 에러)

## 카드검색

```jsx
GET /card?keyword={}
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK

```json
[
	{
		"id": "integer",
		"user_id": "integer",
		"question": "string",
		"answer": "string",
		"likes":[1,2,3,4]
	},
	{
		"id": "integer",
		"user_id": "integer",
		"question": "string",
		"answer": "string",
		"likes":[1,2,3,4]
	},
	{
		"id": "integer",
		"user_id": "integer",
		"question": "string",
		"answer": "string",
		"likes":[1,2,3,4]
	},
	....
]
```

- Status Code: 404 (생성 실패시)
- Status Code: 500 (서버 에러)

## 카드생성

```jsx
POST /card
```

클라이언트의 요청 본문엔 다음 내용이 포함되어 있습니다.

- 요청 형식: JSON
    - MIME 타입: `application/json`

```jsx
{
	request: "string", (required)
	answer: "string" (required)
}
```

### **Response**

- Status Code: 201 (성공적으로 생성했을 시) OK
- Status Code: 404 (생성 실패시)
- Status Code: 500 (서버 에러)

## 카드 수정

```jsx
PATCH /card/{card_id}
```

클라이언트의 요청 본문엔 다음 내용이 포함되어 있습니다.

- 요청 형식: JSON
    - MIME 타입: `application/json`

```jsx
{
	request: string,
	answer: string
}
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK
- Status Code: 400 (생성 실패시)
- Status Code: 500 (서버 에러)

## 카드삭제

```jsx
DELETE /card/{card_id}
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK
- Status Code: 400 (생성 실패시)
- Status Code: 500 (서버 에러)

## 카드공유

```jsx
POST /card/{card_id}/share
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK
- Status Code: 400 (생성 실패시)
- Status Code: 500 (서버 에러)

## 좋아요~

```jsx
PATCH /card/{card_id}/like
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK
- Status Code: 400 (생성 실패시)
- Status Code: 500 (서버 에러)

## 좋아요 삭제

```jsx
DELETE /card/{card_id}/like
```

### **Response**

- Status Code: 200 (성공적으로 생성했을 시) OK
- Status Code: 400 (생성 실패시)
- Status Code: 500 (서버 에러)