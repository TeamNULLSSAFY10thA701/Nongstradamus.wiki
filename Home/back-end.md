## Back End 구현
- 패키지 구조<br/>
📦java<br/>
 ┗ 📂com<br/>
 ┃ ┗ 📂a701<br/>
 ┃ ┃ ┗ 📂nongstradamus<br/>
 ┃ ┃ ┃ ┣ 📂advice<br/>
 ┃ ┃ ┃ ┃ ┗ 📜GlobalExceptionHandler.java<br/>
 ┃ ┃ ┃ ┣ 📂common<br/>
 ┃ ┃ ┃ ┃ ┣ 📜CommonDto.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📜CorsConfig.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📜CustomPhysicalNamingStrategy.java<br/>
 ┃ ┃ ┃ ┃ ┗ 📜OpenAPIManager.java<br/>
 ┃ ┃ ┃ ┣ 📂data<br/>
 ┃ ┃ ┃ ┃ ┣ 📂dto<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DomesticOilDto.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalOilDto.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OriginDto.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PriceHistoryDto.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeDto.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TradeDto.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WeatherDto.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WholesaleMarketDto.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂entity<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DomesticOilEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalOilEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OriginEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PriceHistoryEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PriceHistoryRawEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProductEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TradeEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WeatherEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WeatherOriginCodeEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WholesaleMarketEntity.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂mapper<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DomesticOilMapper.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalOilMapper.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OriginMapper.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PriceHistoryMapper.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeMapper.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TradeMapper.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WeatherMapper.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WholesaleMarketMapper.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂repository<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DomesticOilRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalOilRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜OriginRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PriceHistoryRawRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PriceHistoryRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProductRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TradeRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WeatherOriginCodeRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WeatherRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WholesaleMarketRepository.java<br/>
 ┃ ┃ ┃ ┃ ┗ 📂service<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DomesticOilService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜DomesticOilServiceImpl.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalOilService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜GlobalOilServiceImpl.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProductDataService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProductDataServiceImpl.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeDataService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeDataServiceImpl.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TradeDataService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜TradeDataServiceImpl.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WeatherDataService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WeatherDataServiceImpl.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜WholesaleMarketDataService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜WholesaleMarketDataServiceImpl.java<br/>
 ┃ ┃ ┃ ┣ 📂main<br/>
 ┃ ┃ ┃ ┃ ┣ 📂controller<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜MainController.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂dto<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ProductInfoDto.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂entity<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PricePredictEntity.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂repositoryv
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PricePredictRepository.java<br/>
 ┃ ┃ ┃ ┃ ┗ 📂service<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜MainService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜MainServiceImpl.java<br/>
 ┃ ┃ ┃ ┣ 📂price<br/>
 ┃ ┃ ┃ ┃ ┣ 📂controller<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜AllController.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂dto<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PriceGraphDto.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PriceTableDto.java<br/>
 ┃ ┃ ┃ ┃ ┗ 📂service<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜AllService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜AllServiceImpl.java<br/>
 ┃ ┃ ┃ ┣ 📂recipe<br/>
 ┃ ┃ ┃ ┃ ┣ 📂controller<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RecipeController.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂dto<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeRecommandDto.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RecipeTitleDto.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂entity<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeRecommandEntity.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RecipeViewEntity.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂mapper<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RecipeRecommandMapper.java<br/>
 ┃ ┃ ┃ ┃ ┣ 📂repository<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeRecommandRepository.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RecipeViewRepository.java<br/>
 ┃ ┃ ┃ ┃ ┗ 📂service<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeSchedulerService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeSchedulerServiceImpl.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┣ 📜RecipeService.java<br/>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜RecipeServieImpl.java<br/>
 ┃ ┃ ┃ ┗ 📜NongstradamusApplication.java<br/>