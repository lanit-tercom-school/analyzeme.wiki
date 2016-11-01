Пусть у нас будет класс JGDS.  
Все его методы статические.  
Вот список его публичных методов- они практически дублируют методы, описанные в файлах gdsfmt-main.r и methods.r библиотеки Gdsfmt (но мы заменяем точки на нижнее подчеркивание).  

createfn_gds  

openfn_gds  

closefn_gds  

sync_gds  

cleanup_gds  

showfile_gds  

diagnosis_gds  

cnt_gdsn  

name_gdsn  

rename_gdsn  

ls_gdsn  

index_gdsn  

getfolder_gdsn  

objdesp_gdsn  

add_gdsn  

addfolder_gdsn  

addfile_gdsn  

getfile_gdsn  

delete_gdsn  

put_attr_gdsn  

get_attr_gdsn  

delete_attr_gdsn  

compression_gdsn  

readmode_gdsn  

setdim_gdsn  

permdim_gdsn  

append_gdsn  

read_gdsn  

readex_gdsn  

apply_gdsn  

clusterApply_gdsn  

write_gdsn  

assign_gdsn  

cache_gdsn  

moveto_gdsn  

copyto_gdsn  

is_element_gdsn  

digest_gdsn  

summarize_gdsn  

lasterr_gds  

system_gds  

print_gds_class  

print_gdsn_class    

У него есть также приватные методы, их список ниже. Эти методы нужны для написания кода публичных методов.  
Они делятся на три класса:
### Класс 1: Функции, которых нет в Java и их надо будет реализовать:  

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




###  Класс 2: Функции, которых нет в Java, но их можно не реализовывать:   

Если какая-либо функция R не попала ни в один класс, то она принадлежит этому. 

setOldClass и setMethod, names и class, attr // судя по всему, какие-то R'овские костыли, должно в теории заменяться обычным java-ооп.  

file(filename, "wb") из createfn.gds  // как я понял, просто создает файл  

inherits // http://stackoverflow.com/questions/3504870/how-to-test-if-one-java-class-extends-another-at-runtime  

invisible() //надо спросить у кого-нибудь, что значит invisible без аргументов, как например в closefn.gds  

seq_along  

print,paste // может быть, реализовывать все-таки придется  

missing  

sprintf  

identical  

rep  

match.fun // вместо функции можно передавать обьект, хранящий эту функцию (это единственная его цель)

sapply  

.Platform$OS.type  

prod  

intersect  

unname  

stop  

getOption  

requireNamespace  

crayon просто выбрасываем  

cat  




### Класс 3:  Функции, которые мы обьявляем как native и не реализуем их (вызываем их из c++ через JNI): 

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

gdsCopyTo  

gdsIsElement  

gdsDigest  

gdsSummary  

gdsLastErrGDS  

gdsSystem  

gdsFileSize  

gdsFmtSize

gdsNodeValid  

Если какая- либо функция, вызываемая через .Call тут не указана, то я ее пропустил, но она относится к этому классу.
