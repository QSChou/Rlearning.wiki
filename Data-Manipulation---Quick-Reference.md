

#### SQL & R 

##### Query
     where conditions
     SQL-> 'in'   R -> %in%
     example: 
     SQL -> '='   R -> '=='
     example: 
     SQL -> 'like' R -> 
     join 
     SQL -> inner join, outer join, left join
     R -> merge(x,y,by.x= "x's join key", by.y="y's join key", all = "cases")
     cases: 1 all = TRUE
            2 all = FALSE
            3 all.x = TRUE; left join
                         
##### Update & Insert
     Update Value with rule:
     R example: dt$NewCol <- sapply(dt$RuleCol,FUN = function(RuleCol) tranFun(RuleCol) )
##### Schema Change



Reference
[15 easy solution for data frame in R](https://www.datacamp.com/community/tutorials/15-easy-solutions-data-frame-problems-r)


#### Long to wide or wide to long

##### 如何將直列轉成橫列; 或者將橫列轉成直列~

 use the reshape function of the state package to do the transformation

`library(stats)`  



































































































































































































