[[https://github.com/lanit-tercom-school/analyzeme/blob/dev/wiki/images/CoreArray%20interfaces.png|alt=octocat]]
Зеленым цветом указан язык, на котором реализована библиотека.

Стрелка значит "A использует библиотеку B (через мост / напрямую)"

Из картинки видно, что так или иначе придется ссылаться на CoreArray, других библиотек нет.

У CoreArray есть две обертки, написанные автором- GDSFormat и gdsfmt.

GWASTools просто ссылается на gdsfmt, он включен в схему, потому что имеет много возможностей для конвертации GDS в другие форматы.

Сейчас реализованы связи 2,4.

Предполагается, что для связи 1 (Java->GDSFormat) будет использоваться JNI, так как JNA гораздо медленнее.

Для связи 2 используется Rserve. (rJava плохо задокументирована и странно работает).


Результаты скорости на бенчмарке вида (на Rserve код делает аналогичные вещи):


library(gdsfmt)

library(tictoc)

t<-as.numeric(Sys.time())

invisible((genofile <- openfn.gds("c:/tercom/1000_genomes_eur.gds")))

invisible((g <- read.gdsn(index.gdsn(genofile, "genotype"), start=c(1,1), count=c(50,1500))))

closefn.gds(genofile);

print(as.numeric(Sys.time())-t,digits = 3)

Связь 2: 0.01-0.013 sec;

Связь 4: 0.002-0.003 sec;
