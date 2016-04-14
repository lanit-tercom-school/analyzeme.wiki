#RConfiguration
###Диаграмма классов для сохранения настроек R-обработчика
![](http://www.plantuml.com:80/plantuml/png/jLBB3e8m4BptA_POWlo15sDYz68CV4751QlO6jfmGV_TWj07qKHZlEti3BipIpVfKefYVaiII1NM3NQGR5ntnSwOJfifYXCNVPTmeR4kM8xm5BGaRYG_W4AzgbX9zr9Mo4H4ug42hXQvvWtIo4ctx88qqpKN9GXJ6sf0vK16v4xoYYdb6Mq99Dv71eqxMB-XCs2QwYavIgKTkifQVxS_XZV1u5Kop-OKZlB2Z9bbpjnOTzPceHcxUcSuwkawpZdjML--DcEfjoAKzwmxhFtNq9BWhebDw1_so-EvwLCOt0FKw-0VtDm-4Fiy_v73JP_28CSFCHu0)
###Диаграмма фабрики и репозитория
![](http://www.plantuml.com:80/plantuml/png/XP7HYW8n34NVvoloEAB-mIAiYY283xe_4Diu5ceYRTrbLkRVhPcHqO5bttfxpqr2OZp62Bk5y7659aceRyNqLPQZOWotc30vqq15IStow1Wzx5DmNC4I4uwAQOyTH3mXT_wNpBFEXQ0fZFPh6-xe8j5rFVjmoD-lMbbNNKEMmZ5RW_JxY0DJHyvAePxQk9W-rihE7iYdzuC-6eWrcrCGThzauLkS1RIstK0R1gQVjzmZrLdFPSthBPwfx9R5-PqXBMR9Kw9_eEl5uf_Gv7a3gpTexW00)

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


