### 프로젝트 기획 및 설계
1. 기획
  - survey
    + 농산물의 주요 산지의 기상에 따라 가격 변동이 있을 수 있음
    + 농산물의 수입/수출량이 가격에 영향을 줄 수 있음
    + 국제 또는 국내 유가 가격 변동이 생산/유통되데 드는 비용에 영향을 줄 수 있음
    + 공급과 수요에 따라 가격 변동이 있을 수 있으므로 도매와 소매가를 예의 주시할 필요가 있음 
  - concept
    + 농산물 가격을 예측하고 예측 데이터를 기반으로 구입할 농산물을 추천해준다.
    + **농산물**과 예언가 **노스트라다무스**를 합쳐 **농스트라다무스**라는 이름을 지었다.
    <br />![logo](uploads/35e9e5d8428cc67e89dfb4477f21e6e4/full_logo_1.png)<br />
  - 차별화 전략
    + 기존의 농산물 시세 예측 사이트를 벤치 마킹하여 과거 데이터와 미래 예측 데이터를 그래프로 제공
    + 이전의 사이트는 데이터를 보여주는데 그쳤다면 **농스트라다무스**는 더 나아가 예측 데이터를 분석하여 _어떤 농산물을 사야하는지 추천_함
    + 예측 데이터를 활용하여 레시피를 추천함으로써 농산물 구입이 자연스럽게 요리로 이어지도록함
2. 설계
  - 아키테처
    + 사용자는 모바일에서 웹브라우저로 접속
    + Nginx가 프록시 역할을 하여 사용자 리퀘스트는 front server로 그 밖의 리퀘스트는 back server로 보냄
    + 사용자에게 front server에서 응답
    + 프론트 페이지에서 back server로 리퀘스트를 날려 데이터를 받아옴
    + back server는 database(Mariadb)를 조회하여 데이터를 가져오고 가져온 데이터를 가공하여 응답
    + back server에서 매일 자정 데이터를 수집 database에 저장
    + data server(Flask)에서 수집된 데이터를 database에서 조회하여 학습하고 농산물 가격을 예측하여 database에 저장
    + back server에서 매일 4시에 이전 데이터를 지우고 새로운 데이터를 로드
    <br />![architecture](uploads/f24200b0c8f2d964b583533bd828e4a8/architecture.png)<br />
  - 화면
    + 메인 화면
    + 항목별 시세 예측 화면
    + 레시피 추천 화면
  - api
    + 메인 화면 api
    <br />![main](uploads/549ad2282d86984e6c653613eeb4bf27/메인수정1.png)<br />
    + 항목별 시세 예측 화면 api
    <br />![price](uploads/9880550b28b6cf7dc52ef0f24de4c908/품목의_가격_변동_추이_모달_.png)<br />
    + 레시피 추천 화면 api
    <br />![recipe](uploads/87539a172e87e910442bdabb0a657b6f/오늘의_레시피.png)<br />
  - data base
    + 기본 테이블
    <br />![database](uploads/114ae5320353e32bd5ccfe6988c672c6/농스트라다무스.png)<br />
    + 가상 테이블
    ```
(
select `p2`.`productId`   AS `productId`,
       `p2`.`productName` AS `productName`,
       `p2`.`productUnit` AS `productUnit`,
       `p2`.`nickname`    AS `nickname`,
       `p2`.`priceToday`  AS `priceToday`,
       `h2`.`price`       AS `priceTomorrow`
from ((select `p1`.`productId`   AS `productId`,
              `p1`.`productName` AS `productName`,
              `p1`.`productUnit` AS `productUnit`,
              `p1`.`nickname`    AS `nickname`,
              `h1`.`price`       AS `priceToday`
       from (`nongstradamus`.`product` `p1` left join `nongstradamus`.`pricePredict` `h1`
             on (`p1`.`productId` = `h1`.`productId`))
       where `h1`.`date` = curdate()
         and `h1`.`grade` = 2) `p2` left join `nongstradamus`.`priceHistory` `h2`
      on (`p2`.`productId` = `h2`.`productId`))
where `h2`.`date` = curdate() - interval 1 day
  and `h2`.`grade` = 2)
    ```
    ```
(
select `p14`.`productId`     AS `productId`,
       `p14`.`productName`   AS `productName`,
       `p14`.`nickname`      AS `nickname`,
       `p14`.`productUnit`   AS `productUnit`,
       `p14`.`priceToday`    AS `priceToday`,
       `p14`.`priceHistory1` AS `priceHistory1`,
       `p14`.`priceHistory2` AS `priceHistory2`,
       `p14`.`priceHistory3` AS `priceHistory3`,
       `p14`.`priceHistory4` AS `priceHistory4`,
       `p14`.`priceHistory5` AS `priceHistory5`,
       `p14`.`priceHistory6` AS `priceHistory6`,
       `p14`.`priceHistory7` AS `priceHistory7`,
       `p14`.`pricePredict1` AS `pricePredict1`,
       `p14`.`pricePredict2` AS `pricePredict2`,
       `p14`.`pricePredict3` AS `pricePredict3`,
       `p14`.`pricePredict4` AS `pricePredict4`,
       `p14`.`pricePredict5` AS `pricePredict5`,
       `pp6`.`price`         AS `pricePredict6`
from ((select `p13`.`productId`     AS `productId`,
              `p13`.`productName`   AS `productName`,
              `p13`.`nickname`      AS `nickname`,
              `p13`.`productUnit`   AS `productUnit`,
              `p13`.`priceToday`    AS `priceToday`,
              `p13`.`priceHistory1` AS `priceHistory1`,
              `p13`.`priceHistory2` AS `priceHistory2`,
              `p13`.`priceHistory3` AS `priceHistory3`,
              `p13`.`priceHistory4` AS `priceHistory4`,
              `p13`.`priceHistory5` AS `priceHistory5`,
              `p13`.`priceHistory6` AS `priceHistory6`,
              `p13`.`priceHistory7` AS `priceHistory7`,
              `p13`.`pricePredict1` AS `pricePredict1`,
              `p13`.`pricePredict2` AS `pricePredict2`,
              `p13`.`pricePredict3` AS `pricePredict3`,
              `p13`.`pricePredict4` AS `pricePredict4`,
              `pp5`.`price`         AS `pricePredict5`
       from ((select `p12`.`productId`     AS `productId`,
                     `p12`.`productName`   AS `productName`,
                     `p12`.`nickname`      AS `nickname`,
                     `p12`.`productUnit`   AS `productUnit`,
                     `p12`.`priceToday`    AS `priceToday`,
                     `p12`.`priceHistory1` AS `priceHistory1`,
                     `p12`.`priceHistory2` AS `priceHistory2`,
                     `p12`.`priceHistory3` AS `priceHistory3`,
                     `p12`.`priceHistory4` AS `priceHistory4`,
                     `p12`.`priceHistory5` AS `priceHistory5`,
                     `p12`.`priceHistory6` AS `priceHistory6`,
                     `p12`.`priceHistory7` AS `priceHistory7`,
                     `p12`.`pricePredict1` AS `pricePredict1`,
                     `p12`.`pricePredict2` AS `pricePredict2`,
                     `p12`.`pricePredict3` AS `pricePredict3`,
                     `pp4`.`price`         AS `pricePredict4`
              from ((select `p11`.`productId`     AS `productId`,
                            `p11`.`productName`   AS `productName`,
                            `p11`.`nickname`      AS `nickname`,
                            `p11`.`productUnit`   AS `productUnit`,
                            `p11`.`priceToday`    AS `priceToday`,
                            `p11`.`priceHistory1` AS `priceHistory1`,
                            `p11`.`priceHistory2` AS `priceHistory2`,
                            `p11`.`priceHistory3` AS `priceHistory3`,
                            `p11`.`priceHistory4` AS `priceHistory4`,
                            `p11`.`priceHistory5` AS `priceHistory5`,
                            `p11`.`priceHistory6` AS `priceHistory6`,
                            `p11`.`priceHistory7` AS `priceHistory7`,
                            `p11`.`pricePredict1` AS `pricePredict1`,
                            `p11`.`pricePredict2` AS `pricePredict2`,
                            `pp3`.`price`         AS `pricePredict3`
                     from ((select `p10`.`productId`     AS `productId`,
                                   `p10`.`productName`   AS `productName`,
                                   `p10`.`nickname`      AS `nickname`,
                                   `p10`.`productUnit`   AS `productUnit`,
                                   `p10`.`priceToday`    AS `priceToday`,
                                   `p10`.`priceHistory1` AS `priceHistory1`,
                                   `p10`.`priceHistory2` AS `priceHistory2`,
                                   `p10`.`priceHistory3` AS `priceHistory3`,
                                   `p10`.`priceHistory4` AS `priceHistory4`,
                                   `p10`.`priceHistory5` AS `priceHistory5`,
                                   `p10`.`priceHistory6` AS `priceHistory6`,
                                   `p10`.`priceHistory7` AS `priceHistory7`,
                                   `p10`.`pricePredict1` AS `pricePredict1`,
                                   `pp2`.`price`         AS `pricePredict2`
                            from ((select `p9`.`productId`     AS `productId`,
                                          `p9`.`productName`   AS `productName`,
                                          `p9`.`nickname`      AS `nickname`,
                                          `p9`.`productUnit`   AS `productUnit`,
                                          `p9`.`priceToday`    AS `priceToday`,
                                          `p9`.`priceHistory1` AS `priceHistory1`,
                                          `p9`.`priceHistory2` AS `priceHistory2`,
                                          `p9`.`priceHistory3` AS `priceHistory3`,
                                          `p9`.`priceHistory4` AS `priceHistory4`,
                                          `p9`.`priceHistory5` AS `priceHistory5`,
                                          `p9`.`priceHistory6` AS `priceHistory6`,
                                          `p9`.`priceHistory7` AS `priceHistory7`,
                                          `pp1`.`price`        AS `pricePredict1`
                                   from ((select `p8`.`productId`     AS `productId`,
                                                 `p8`.`productName`   AS `productName`,
                                                 `p8`.`nickname`      AS `nickname`,
                                                 `p8`.`productUnit`   AS `productUnit`,
                                                 `p8`.`priceToday`    AS `priceToday`,
                                                 `p8`.`priceHistory1` AS `priceHistory1`,
                                                 `p8`.`priceHistory2` AS `priceHistory2`,
                                                 `p8`.`priceHistory3` AS `priceHistory3`,
                                                 `p8`.`priceHistory4` AS `priceHistory4`,
                                                 `p8`.`priceHistory5` AS `priceHistory5`,
                                                 `p8`.`priceHistory6` AS `priceHistory6`,
                                                 `h8`.`price`         AS `priceHistory7`
                                          from ((select `p7`.`productId`     AS `productId`,
                                                        `p7`.`productName`   AS `productName`,
                                                        `p7`.`nickname`      AS `nickname`,
                                                        `p7`.`productUnit`   AS `productUnit`,
                                                        `p7`.`priceToday`    AS `priceToday`,
                                                        `p7`.`priceHistory1` AS `priceHistory1`,
                                                        `p7`.`priceHistory2` AS `priceHistory2`,
                                                        `p7`.`priceHistory3` AS `priceHistory3`,
                                                        `p7`.`priceHistory4` AS `priceHistory4`,
                                                        `p7`.`priceHistory5` AS `priceHistory5`,
                                                        `h7`.`price`         AS `priceHistory6`
                                                 from ((select `p6`.`productId`     AS `productId`,
                                                               `p6`.`productName`   AS `productName`,
                                                               `p6`.`nickname`      AS `nickname`,
                                                               `p6`.`productUnit`   AS `productUnit`,
                                                               `p6`.`priceToday`    AS `priceToday`,
                                                               `p6`.`priceHistory1` AS `priceHistory1`,
                                                               `p6`.`priceHistory2` AS `priceHistory2`,
                                                               `p6`.`priceHistory3` AS `priceHistory3`,
                                                               `p6`.`priceHistory4` AS `priceHistory4`,
                                                               `h6`.`price`         AS `priceHistory5`
                                                        from ((select `p5`.`productId`     AS `productId`,
                                                                      `p5`.`productName`   AS `productName`,
                                                                      `p5`.`nickname`      AS `nickname`,
                                                                      `p5`.`productUnit`   AS `productUnit`,
                                                                      `p5`.`priceToday`    AS `priceToday`,
                                                                      `p5`.`priceHistory1` AS `priceHistory1`,
                                                                      `p5`.`priceHistory2` AS `priceHistory2`,
                                                                      `p5`.`priceHistory3` AS `priceHistory3`,
                                                                      `h5`.`price`         AS `priceHistory4`
                                                               from ((select `p4`.`productId`     AS `productId`,
                                                                             `p4`.`productName`   AS `productName`,
                                                                             `p4`.`nickname`      AS `nickname`,
                                                                             `p4`.`productUnit`   AS `productUnit`,
                                                                             `p4`.`priceToday`    AS `priceToday`,
                                                                             `p4`.`priceHistory1` AS `priceHistory1`,
                                                                             `p4`.`priceHistory2` AS `priceHistory2`,
                                                                             `h4`.`price`         AS `priceHistory3`
                                                                      from ((select `p3`.`productId`     AS `productId`,
                                                                                    `p3`.`productName`   AS `productName`,
                                                                                    `p3`.`nickname`      AS `nickname`,
                                                                                    `p3`.`productUnit`   AS `productUnit`,
                                                                                    `p3`.`priceToday`    AS `priceToday`,
                                                                                    `p3`.`priceHistory1` AS `priceHistory1`,
                                                                                    `h3`.`price`         AS `priceHistory2`
                                                                             from ((select `p2`.`productId`   AS `productId`,
                                                                                           `p2`.`productName` AS `productName`,
                                                                                           `p2`.`productUnit` AS `productUnit`,
                                                                                           `p2`.`nickname`    AS `nickname`,
                                                                                           `p2`.`priceToday`  AS `priceToday`,
                                                                                           `h2`.`price`       AS `priceHistory1`
                                                                                    from ((select `p1`.`productId`   AS `productId`,
                                                                                                  `p1`.`productName` AS `productName`,
                                                                                                  `p1`.`productUnit` AS `productUnit`,
                                                                                                  `p1`.`nickname`    AS `nickname`,
                                                                                                  `h1`.`price`       AS `priceToday`
                                                                                           from (`nongstradamus`.`product` `p1` left join `nongstradamus`.`pricePredict` `h1`
                                                                                                 on (`p1`.`productId` = `h1`.`productId`))
                                                                                           where `h1`.`date` = curdate()
                                                                                             and `h1`.`grade` = 2) `p2` left join `nongstradamus`.`priceHistory` `h2`
                                                                                          on (`p2`.`productId` = `h2`.`productId`))
                                                                                    where `h2`.`date` = curdate() - interval 1 day
                                                                                      and `h2`.`grade` = 2) `p3` left join `nongstradamus`.`priceHistory` `h3`
                                                                                   on (`p3`.`productId` = `h3`.`productId`))
                                                                             where `h3`.`date` = curdate() - interval 2 day
                                                                               and `h3`.`grade` = 2) `p4` left join `nongstradamus`.`priceHistory` `h4`
                                                                            on (`p4`.`productId` = `h4`.`productId`))
                                                                      where `h4`.`date` = curdate() - interval 3 day
                                                                        and `h4`.`grade` = 2) `p5` left join `nongstradamus`.`priceHistory` `h5`
                                                                     on (`p5`.`productId` = `h5`.`productId`))
                                                               where `h5`.`date` = curdate() - interval 4 day
                                                                 and `h5`.`grade` = 2) `p6` left join `nongstradamus`.`priceHistory` `h6`
                                                              on (`p6`.`productId` = `h6`.`productId`))
                                                        where `h6`.`date` = curdate() - interval 5 day
                                                          and `h6`.`grade` = 2) `p7` left join `nongstradamus`.`priceHistory` `h7`
                                                       on (`p7`.`productId` = `h7`.`productId`))
                                                 where `h7`.`date` = curdate() - interval 6 day
                                                   and `h7`.`grade` = 2) `p8` left join `nongstradamus`.`priceHistory` `h8`
                                                on (`p8`.`productId` = `h8`.`productId`))
                                          where `h8`.`date` = curdate() - interval 7 day
                                            and `h8`.`grade` = 2) `p9` left join `nongstradamus`.`pricePredict` `pp1`
                                         on (`p9`.`productId` = `pp1`.`productId`))
                                   where `pp1`.`date` = curdate() + interval 1 day
                                     and `pp1`.`grade` = 2) `p10` left join `nongstradamus`.`pricePredict` `pp2`
                                  on (`p10`.`productId` = `pp2`.`productId`))
                            where `pp2`.`date` = curdate() + interval 2 day
                              and `pp2`.`grade` = 2) `p11` left join `nongstradamus`.`pricePredict` `pp3`
                           on (`p11`.`productId` = `pp3`.`productId`))
                     where `pp3`.`date` = curdate() + interval 3 day
                       and `pp3`.`grade` = 2) `p12` left join `nongstradamus`.`pricePredict` `pp4`
                    on (`p12`.`productId` = `pp4`.`productId`))
              where `pp4`.`date` = curdate() + interval 4 day
                and `pp4`.`grade` = 2) `p13` left join `nongstradamus`.`pricePredict` `pp5`
             on (`p13`.`productId` = `pp5`.`productId`))
       where `pp5`.`date` = curdate() + interval 5 day
         and `pp5`.`grade` = 2) `p14` left join `nongstradamus`.`pricePredict` `pp6`
      on (`p14`.`productId` = `pp6`.`productId`))
where `pp6`.`date` = curdate() + interval 6 day
  and `pp6`.`grade` = 2)
    ```
    ```
(
select `rr`.`recipeRecommandId` AS `recipeRecommandId`,
       `rr`.`recipeId`          AS `recipeId`,
       `r`.`carbohydrate`       AS `carbohydrate`,
       `r`.`energy`             AS `energy`,
       `r`.`fat`                AS `fat`,
       `r`.`natrium`            AS `natrium`,
       `r`.`protein`            AS `protein`,
       `r`.`recipeContent`      AS `recipeContent`,
       `r`.`recipeImage`        AS `recipeImage`,
       `r`.`recipeIngredient`   AS `recipeIngredient`,
       `r`.`recipeTitle`        AS `recipeTitle`
from (`nongstradamus`.`recipeRecommand` `rr` left join `nongstradamus`.`recipe` `r`
      on (`rr`.`recipeId` = `r`.`recipeId`)))
    ```
  - algorithm