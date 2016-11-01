### Функции, которых нет в Java (надо будет реализовать):  

stopifnot(boolean array of variable size) // при невыполнении заданных условий можно просто выкидывать JGdsfmtException, где пишется, что n- ное условие не выполняется  

normalizePath // https://stat.ethz.ch/R-manual/R-devel/library/base/html/normalizePath.html  

as.data.frame  

match.arg

Класс Cluster  

parallel::splitIndices   

parallel::clusterApply  

gdsApplySetStart  

gdsApplyCall  

gdsObjWriteAll  

gdsObjWriteData  

gdsAssign  




### Функции, которых нет в Java, но их можно не реализовывать:    

setOldClass и setMethod, names и class, attr // судя по всему, какие-то R'овские костыли, должно в теории заменяться обычным java-ооп.  

file(filename, "wb") из createfn.gds  // как я понял, просто создает файл  

inherits // http://stackoverflow.com/questions/3504870/how-to-test-if-one-java-class-extends-another-at-runtime  

invisible() //надо спросить у кого-нибудь, что значит invisible без аргументов, как например в closefn.gds  

seq_along  

print // может быть, реализовывать все-таки придется  

missing  

sprintf  

identical  

rep  

match.fun // вместо функции можно передавать обьект, хранящий эту функцию (это единственная его цель)

sapply  

.Platform$OS.type  

prod  





### Функции, которые мы обьявляем как native и не реализуем их (вызываем их из JNI): 

**Аргументы указанных функций можно посмотреть в исходниках CoreArray, мы возьмем Java аналоги для JNI типов (т.е. для jint берем int и так далее)**  

gdsCreateGDS  

gdsOpenGDS  

gdsCloseGDS  

gdsSyncGDS  

gdsTidyUp  

gdsGetConnection  

gdsDiagInfo  

gdsDiagInfo2  

gdsNodeChildCnt  

gdsNodeName  

gdsRenameNode  

gdsNodeEnumName  

gdsNodeIndex  

gdsGetFolder  

gdsNodeObjDesp  

gdsAddNode  

gdsAddFolder  

gdsAddFile  

gdsGetFile  

gdsDeleteNode  

gdsPutAttr2  

gdsPutAttr  

gdsGetAttr  

gdsDeleteAttr  

gdsObjCompress  

gdsObjCompressClose  

gdsObjSetDim  

gdsObjAppend  

gdsObjAppend2  

gdsObjReadData  

gdsObjReadExData  

gdsDataFmt  

gdsApplySetStart

gdsApplyCall  

gdsApplyCreateSelection  

gdsCache  

gdsMoveTo  



