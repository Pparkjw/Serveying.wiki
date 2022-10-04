1.GeoPackage를 다운받고 내용보기

![4-1](https://user-images.githubusercontent.com/112857765/193875607-1960ed32-0d94-49e9-8f34-4e98a5deee73.png)
![4-2](https://user-images.githubusercontent.com/112857765/193875934-d7644528-09ed-48ce-b1ef-483179cb8f8a.png)

2.자료의 투영정보 확인하기
![4-3](https://user-images.githubusercontent.com/112857765/193876498-69218d72-8d8b-40d1-859c-df58517c193a.png)

3.EPSG 코드로 CRS 설정하기
![4-4](https://user-images.githubusercontent.com/112857765/193877430-e01bb917-5dee-4a44-bf45-ce31844ca6e0.png)

4.다른 CRS로 재투영하기
![4-5](https://user-images.githubusercontent.com/112857765/193877464-1c1c92b7-76d4-4a04-a443-1e576f4857f7.png)

5.WorldClim data 다운받기
![4-1](https://user-images.githubusercontent.com/112857765/193877524-7f74b2ce-76be-4e37-ab6e-7d9da8318632.png)

6.1월부터 12월까지의 평균 온도 자료 R로 불러들이기 & raster stack하기
![4-6](https://user-images.githubusercontent.com/112857765/193878497-289c8d0b-7b1c-4076-82c3-cb91a4c24d3c.png)
![4-7](https://user-images.githubusercontent.com/112857765/193878609-21e4b3ce-bf92-4395-8cb4-a1d05aa45bab.png)
![4-8](https://user-images.githubusercontent.com/112857765/193878619-cff4cff5-ee66-42db-aefc-9dea8e786d44.png)

7.호주의 주요도시 위치 및 이름 설정하기 & raster::extract() 함수로 주요도시의 매월 평균온도 추출하기
![4-9](https://user-images.githubusercontent.com/112857765/193878697-17c6672e-3ca5-4993-be59-41163da7bd1e.png)
![4-10](https://user-images.githubusercontent.com/112857765/193878713-2d5e120e-0cf9-46d1-a50e-20f5f44bee77.png)

  
```
코드

library(sf)
library(here)
library(raster)
library(fs)
library(tidyverse)

#gpkg안에 있는것 확인하기
st_layers(here("C:/R_prac", "gadm36_AUS.gpkg"))

#호주 전체에 대한 GeoPackage 레이어 읽기
Ausoutline <- st_read(here("C:/R_prac", "gadm36_AUS.gpkg"), 
                      layer='gadm36_AUS_0')

#print 기능으로 sp객체의 좌표 참조 시스템 확인
print(Ausoutline)

#proj4 이용(좌표 참조 시스템을 식별하기위한 방법)
st_crs(Ausoutline)$proj4string

#EPSG코드 설정하기
Ausoutline <- Ausoutline %>%
  st_set_crs(., 4326)

#더 간결하게
Ausoutline <- st_read(here("C:/R_prac", "gadm36_AUS.gpkg"), 
                      layer='gadm36_AUS_0') %>% 
  st_set_crs(4326)

#공간 데이터 재투영
AusoutlinePROJECTED <- Ausoutline %>%
  st_transform(.,3112)

print(AusoutlinePROJECTED)

#sf에서 sp로 변환
AusoutlineSP <- Ausoutline %>%
  as(., "Spatial")

#sp에서 sf로 변환
AusoutlineSF <- AusoutlineSP %>%
  st_as_sf()

#world_clim_data
jan <- raster(here("C:/R_prac", "wc2.1_5m_tavg_01.tif"))

jan

plot(jan)

# set the proj 4 to a new object
newproj<-"+proj=moll +lon_0=0 +x_0=0 +y_0=0 +ellps=WGS84 +datum=WGS84 +units=m +no_defs"
# get the jan raster and give it the new proj4
pr1 <- jan %>%
  projectRaster(., crs=newproj)
plot(pr1)

pr1 <- pr1 %>%
  projectRaster(., crs="+init=epsg:4326")
plot(pr1)

#3.5.3 데이터 로딩
dir_info("C:/R_prac/")

listfiles<-dir_info("C:/R_prac/") %>%
  filter(str_detect(path, ".tif")) %>%
  dplyr::select(path)%>%
  pull()

#have a look at the file names 
listfiles

worldclimtemp <- listfiles %>%
  stack()

#have a look at the raster stack
worldclimtemp

# access the january layer
worldclimtemp[[1]]

month <- c("Jan", "Feb", "Mar", "Apr", "May", "Jun", 
           "Jul", "Aug", "Sep", "Oct", "Nov", "Dec")

names(worldclimtemp) <- month

worldclimtemp$Jan

#3.5.4래스터 위치
site <- c("Brisbane", "Melbourne", "Perth", "Sydney", "Broome", "Darwin", "Orange", 
          "Bunbury", "Cairns", "Adelaide", "Gold Coast", "Canberra", "Newcastle", 
          "Wollongong", "Logan City" )
lon <- c(153.03, 144.96, 115.86, 151.21, 122.23, 130.84, 149.10, 115.64, 145.77, 
         138.6, 153.43, 149.13, 151.78, 150.89, 153.12)
lat <- c(-27.47, -37.91, -31.95, -33.87, 17.96, -12.46, -33.28, -33.33, -16.92, 
         -34.93, -28, -35.28, -32.93, -34.42, -27.64)
#Put all of this inforamtion into one list 
samples <- data.frame(site, lon, lat, row.names="site")
# Extract the data from the Rasterstack for all points 
AUcitytemp<- raster::extract(worldclimtemp, samples)

#AUcitytemp의 행에 도시 이름 추가
Aucitytemp2 <- AUcitytemp %>% 
  as_tibble()%>% 
  add_column(Site = site, .before = "Jan")

#3.6.1 데이터 준비
Perthtemp <- Aucitytemp2 %>%
  filter(site=="Perth")

Perthtemp <- Aucitytemp2[3,]

plot(Ausoutline$geom)

#load the rmapshaper package
library(rmapshaper)
#simplify the shapefile
#keep specifies the % of points
#to keep
AusoutSIMPLE<-Ausoutline %>%
  ms_simplify(.,keep=0.05)

plot(AusoutSIMPLE$geom)

print(Ausoutline)

#this works nicely for rasters
crs(worldclimtemp)

Austemp <- Ausoutline %>%
  # now crop our temp data to the extent
  crop(worldclimtemp,.)

# plot the output
plot(Austemp)

```