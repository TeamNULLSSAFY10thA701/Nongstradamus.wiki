### 프로젝트 기획 및 설계
#### 기획
  1. survey
    + 농산물의 주요 산지의 기상에 따라 가격 변동이 있을 수 있음
    + 농산물의 수입/수출량이 가격에 영향을 줄 수 있음
    + 국제 또는 국내 유가 가격 변동이 생산/유통되데 드는 비용에 영향을 줄 수 있음
    + 공급과 수요에 따라 가격 변동이 있을 수 있으므로 도매와 소매가를 예의 주시할 필요가 있음 
  2. concept
    + 농산물 가격을 예측하고 예측 데이터를 기반으로 구입할 농산물을 추천해준다.
    + **농산물**과 예언가 **노스트라다무스**를 합쳐 **농스트라다무스**라는 이름을 지었다.
    <br />![logo](uploads/35e9e5d8428cc67e89dfb4477f21e6e4/full_logo_1.png)<br />
  3. 차별화 전략
    + 기존의 농산물 시세 예측 사이트를 벤치 마킹하여 과거 데이터와 미래 예측 데이터를 그래프로 제공
    + 이전의 사이트는 데이터를 보여주는데 그쳤다면 **농스트라다무스**는 더 나아가 예측 데이터를 분석하여 _어떤 농산물을 사야하는지 추천_함
    + 예측 데이터를 활용하여 레시피를 추천함으로써 농산물 구입이 자연스럽게 요리로 이어지도록함
#### 설계
  1. 아키테처
    + 사용자는 모바일에서 웹브라우저로 접속
    + Nginx가 프록시 역할을 하여 사용자 리퀘스트는 front server로 그 밖의 리퀘스트는 back server로 보냄
    + 사용자에게 front server에서 응답
    + 프론트 페이지에서 back server로 리퀘스트를 날려 데이터를 받아옴
    + back server는 database(Mariadb)를 조회하여 데이터를 가져오고 가져온 데이터를 가공하여 응답
    + back server에서 매일 자정 데이터를 수집 database에 저장
    + data server(Flask)에서 수집된 데이터를 database에서 조회하여 학습하고 농산물 가격을 예측하여 database에 저장
    + back server에서 매일 4시에 이전 데이터를 지우고 새로운 데이터를 로드
    <br />![architecture](uploads/f24200b0c8f2d964b583533bd828e4a8/architecture.png)<br />
  2. 화면
    + 메인 화면
    <br />![main](uploads/549ad2282d86984e6c653613eeb4bf27/메인수정1.png)<br />
    + 항목별 시세 예측 화면
    <br />![price](uploads/9880550b28b6cf7dc52ef0f24de4c908/품목의_가격_변동_추이_모달_.png)<br />
    + 레시피 추천 화면
     <br />![recipe](uploads/87539a172e87e910442bdabb0a657b6f/오늘의_레시피.png)<br />
  3. api
    + [메인 화면 api](./design/main)
    + [품목별 시세 예측 화면 api](./design/price)
    + [레시피 추천 화면 api](./design/recipe)
   
  4. data base
    + 기본 테이블
    <br />![database](uploads/114ae5320353e32bd5ccfe6988c672c6/농스트라다무스.png)<br />
    + 가상 테이블
    <br />![view](uploads/ae7ea9e7ee2115dc0682243699997fc2/image.png)<br />
    <br />![view](uploads/c9923d302d5fbb084546f528dcdc590a/image.png)<br />
    <br />![view](uploads/aed182d2f571ed961801b118e97c4e5f/image.png)<br />
  5. algorithm
    + 가격 예측: [LightGBM](./design/lgbm)
    + [농산물 추천 알고리즘](./design/recommend)
    + [레시피 추천 알고리즘](./design/recipe)