### 레시피 추천 페이지 api
1. 추천 레시피 api
- url: https://j10a701.p.ssafy.io/api/recipe/{pageNumber}
- pageNumber는 0~4사이의 페이지 번호
- response
``` JSON
{
	data: [
		{
			title: String, 
			image: String,
			idx: Long // 레시피 번호
		},
		...		
	]
	msg: String
	code: 200
}
```
- 추천 레시피 리스트를 응답
2. 추천 레시피 정렬 api
- url: https://i10a701.p.ssafy.io/api/recipe/sort/{sortBase}/{sortMethod}/{pageNumber}
- sortBase는 natrium, protein, carbohydrate, fat, energy중 하나
- sortMethod는 true(asc), false(desc)중 하나
- response
``` JSON
{
	data: {
			title: String, 
			image: String,
			idx: Long // 레시피 번호
	}
	msg: String
	code: 200
}
```
- 추천 레시피 목록을 정렬 해서 응답
3. 추천 레시피 자세히 보기 api
- url: https://j10a701.p.ssafy.io/api/recipe/detail/{idx}
- idx는 레시피 번호 이다.
- response
``` JSON
{
	data: {
			carbohydrate: Integer,
			energy : Integer,
			fat: Integer,
			natrium : Integer,
			protein: Integer,
			title: String,
			image: String,
			ingredient: String,
			content: String,
			calorie: Integer
	}
	msg: String
	code: 200
}
```
- 특정 레시피의 자세한 내용을 응답