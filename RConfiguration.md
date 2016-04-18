#RConfiguration
###Диаграмма классов для сохранения настроек R-обработчика
![](http://www.plantuml.com:80/plantuml/png/nLFBReCm4BpxA_PebF05pIMA53Kz915yWKCMwfJO5RQuqFvxRFEmJNDegrIz8C_Ei3lCcbssaQ9SVQGfP0gR5YqaEr_TiZVCviKCnOKBLoLSQ6nALY3qWeuiMidFe51lQrRHavGrCf6GnN02hjQ5vYtIn4ltx8eqrmqN5GXpDjI0ge4q5N1gfXIln1M5flr4S4_Bl-I7_U5qmKA3bXxGv8byag8sRmPVsH58Wua6ZGQPisVTcwBg9QzIQO_UPQD_PVvhAd0lbi3c78xoqhHPvjxSUBRMbh6PQVJHS3JGMSuxTMmeVpPjQJ0YbZlsGLkPRXbq95fAEiKJRkM7oVlkSnY52Uf-QjzQs2EkvlHN_KK8lliSHY7yLmOt)
###Диаграмма фабрики и репозитория
![](http://www.plantuml.com:80/plantuml/png/XP11JiCm44NtEOMNgKflW2e1LIiGwgBq0eCz2PQcTcHFGA7AtN4cYTgagjZbvx__FJEQ84PrUF6ks89c7vfpjhgM-I9RgdDaOAjRLIABcHVM0QaF3jQLQWCCYqorcPQslkw0bOzsQBmqXFJxMWjhopeawLrCrYmz7M1coa192NIXtctanrTXrntoH3HxHmAnSVehU6T_qQXlRuq2O_hz-h1o-3F9TQd16a_ntEpXXFbm2fU-4oHb1WaP_u7goi1Tw66yi94BBmS5HDDjZlujUjUxibbLVvBLuwWxv0qMK1DFOXrv3pnYl87RFm00)

##Пример использования фабрики



``` cpp
   public void run() {
        final String st1 = "{\"rConfType\":\"FakeRConf\",\"name\":\"Example1\",\"activeFlag\":\"true\"}";
        final String st2 = "{\"rConfType\":\"RenjinConf\",\"name\":\"Example2\",\"activeFlag\":\"true\"}";
        final String st3 = "{\"rConfType\":\"RserveConf\",\"name\":\"Example3\",\"activeFlag\":\"true\",\"host\":\"localhost\",\"port\":\"1099\"}";
        IRConf RConf1 = RConfFactory.getRConf(st1);
        System.out.println(RConf1.getName());
        //output:Example1 
        IRConf RConf2 = RConfFactory.getRConf(st2);
        System.out.println(RConf2.getName());
        //output:Example2
        IRConf RConf3 = RConfFactory.getRConf(st3);
        System.out.println(RConf3.getName());
        //output:Example3
    }

```


