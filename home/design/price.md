### 가격 상세 보기 페이지 api
1. 가격 상세 보기 페이지 표와 그래프 api
- url: http://j10a701.p.ssafy.io/api/all/{categoryId}
- categoryId는 1~6사이의 숫자이며 그 의미는 다음과 같다.
  1 : 채소 - 잎(디폴트)
  2 : 채소 - 열매
  3 : 채소 - 뿌리
  4 : 곡물
  5 : 과일
  6 : 구황작물
- response
``` JSON
{
	data: {
		apple: {
		  low: {-4: {price:Integer,ratio:Double}, -3: {}, -2: {}, ..., 2:{}},
		  mid: {-4: {price:Integer, date:Date,ratio:Double}, ...},
		  good: {-4: {price:Integer, date:Date,ratio:Double}, ...},
		  best: {-4: {price:Integer, date:Date,ratio:Double}, ...}  
		},
		bae: {
			
		},
		daepa: {
		
		},
		...,
		table:[
		{name : String, present: Integer, future: Integer, ratio: Double, nickname: String, unit:String},
		...
		]
	}
	msg: String
	code: 200
}
```