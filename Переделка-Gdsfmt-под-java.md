### Функции, которых нет в Java (надо будет реализовать):  

stopifnot(boolean array of variable size) // при невыполнении заданных условий можно просто выкидывать JGdsfmtException, где пишется, что n- ное условие не выполняется  

normalizePath // https://stat.ethz.ch/R-manual/R-devel/library/base/html/normalizePath.html  

### Функции, которых нет в Java, но их можно не реализовывать:    

setOldClass и setMethod, names и class // судя по всему, какие-то R'овские костыли, должно в теории заменяться обычным java-ооп.  

file(filename, "wb") из createfn.gds  // как я понял, просто создает файл  

### Функции, которые мы обьявляем как native и не реализуем их (вызываем их из JNI): 

**Аргументы указанных функций можно посмотреть в исходниках CoreArray**

gdsOpenGDS