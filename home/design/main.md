### 메인화면 api
1. 오늘 추천 농산물 api
- url: https://j10a701.p.ssafy.io/api/main/today
- response
``` JSON 
{
	data: {
			priceToday: Integer,
			priceTomorrow: Integer,
			mention: Integer,
			name: String,
			nickname: String,
			unit: String
	}
	msg: String
	code: 200
}
```
- 오늘 구입을 추천하는 농작물을 응답한다.
- mention은 다음을 가리킨다. 숫자가 낮을수록 우선순위가 높다.
  0: 가격이 최저가를 찍고 내일 부터 가격이 오르는 경우 → 가격이 내일 오를 거에요. 오늘이 최저가!
  1: 가격 이 하락세에 있는 품목 → 가격이 계속 떨어지고 있어요. 
  2: 가격이 하락한 적은 없지만 크게 오를 품목 → 앞으로 가격이 많이 오를거에요.
  3: 적정한 데이터가 없는 경우 → 추천할 만한 **품목이 없어요.
2. 내일 추천 농산물 api
- url: https://j10a701.p.ssafy.io/api/main/today
- response:
``` JSON
{
	data: {
			priceToday: Integer,
			priceTomorrow: Integer,
			mention: Integer,
			name: String,
			nickname: String,
			unit: String
	}
	msg: String
	code: 200
}
```
- 내일 구입을 추천하는 농산물을 응답한다.
- mention은 다음을 가리킨다. 숫자가 낮을수록 우선순위
  0: 가격이 최저가를 찍고 내일 부터 가격이 오르는 경우 → 가격이 내일 오를 거에요. 오늘이 최저가!
  1: 가격 이 하락세에 있는 품목 → 가격이 계속 떨어지고 있어요. 
  2: 가격이 하락한 적은 없지만 크게 오를 품목 → 앞으로 가격이 많이 오를거에요.
  3: 적정한 데이터가 없는 경우 → 추천할 만한 **품목이 없어요.
3. 오늘 추천 품목 5개 api
- url: https://i10a701.p.ssafy.io/api/main/card
- response:
``` JSON
{
	data: [
		{name: String, nickname: String, unit: String, priceToday: Integer, priceTomorrow: Integer, ratio: Double, rank: Integer},
		{},
		{},
		{},
		{}
	]
	msg: String
	code: 200
}
```
- 오늘 구입을 추천하는 품목 5가지를 응답함