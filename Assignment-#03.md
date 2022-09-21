스크립트  

'library(sf)  
library(tidyverse)  
library(tmap)  

shape <- st_read("C:/statistical-gis-boundaries-london/ESRI/London_Borough_Excluding_MHW.shp")  

summary(shape)  

plot(shape)  

shape %>%   
  st_geometry() %>%  
  plot()  

mycsv <-  read_csv("C:/R_prac/fly_tipping_borough_edit.csv")  
mycsv  

shape <- shape%>%  
  merge(.,  
        mycsv,  
        by.x="GSS_CODE",   
        by.y="Row_Lables")  

shape%>%  
  head(., n=10)  

tmap_mode("plot")  

shape %>%  
  qtm(.,fill = "2017-18")  
  
shape %>%  
  st_write(.,"C:/R_prac/wk1.gpkg",  
           "london_boroughs_fly_tipping",  
           delete_layer=TRUE)  

library(readr)  
library(RSQLite)  

con <- dbConnect(RSQLite::SQLite(),dbname="C:/R_prac/wk1.gpkg")  

con %>%  
  dbListTables()  

con %>%  
  dbWriteTable(.,  
               "original_csv",  
               mycsv,  
               overwrite=TRUE)  

con %>%   
  dbDisconnect()  
'


1.

![1](https://user-images.githubusercontent.com/112857765/191422111-b5d7babc-81e0-4455-a366-cb22945fe683.png)  

2.

![2](https://user-images.githubusercontent.com/112857765/191422129-3fb7181d-b614-4785-b38d-b0c9e91d8a3e.png)


3.

![3](https://user-images.githubusercontent.com/112857765/191422142-459ddb0f-5294-4613-8752-77e09d255496.png)  

4.

![4](https://user-images.githubusercontent.com/112857765/191422182-7ef1ec27-e5d7-4063-a33e-66e458c19480.png)
  
5.

![5](https://user-images.githubusercontent.com/112857765/191422218-ad0bcda6-3833-4e14-9c76-d759d0c35444.png)
