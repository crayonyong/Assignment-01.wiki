- gadm36_AUS.gpkg 다운 받고, 내용 보기  

- 이 자료의 투영 정보 확인하기  

- EPSG 코드로 CRS 설정하기  

- 다른 CRS로 재투영하기  

- WorldClim data 다운받기   

- 1월부터 12월까지의 평균 온도 자료 R로 불러들이기  

- raster stack하기  

- 호주의 주요도시 위치 및 이름 설정하기  

- raster::extract() 함수로 주요도시의 매월 평균온도 추출하기  
library(sf)    
library(here)  
library(raster)  
st_layers(here("prac3_data", "gadm36_AUS.gpkg"))  
library(sf)  
Ausoutline <- st_read(here("prac3_data", "gadm36_AUS.gpkg"),   
                      layer='gadm36_AUS_0')  
print(Ausoutline)  
library(sf)  
st_crs(Ausoutline)$proj4string  
Ausoutline <- Ausoutline %>%  
  st_set_crs(., 4326)  
Ausoutline <- st_read(here("prac3_data", "gadm36_AUS.gpkg"),   
                      layer='gadm36_AUS_0') %>%   
  st_set_crs(4326)  
AusoutlinePROJECTED <- Ausoutline %>%  
  st_transform(.,3112)  

print(AusoutlinePROJECTED)  
#From sf to sp  
AusoutlineSP <- Ausoutline %>%  
  as(., "Spatial")  

#From sp to sf  
AusoutlineSF <- AusoutlineSP %>%  
  st_as_sf()  


library(raster)  
jan<-raster(here("prac3_data", "wc2.1_5m_tavg_01.tif"))  
# have a look at the raster layer jan  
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

library(fs)  
dir_info("prac3_data")   

Aucitytemp2 <- AUcitytemp %>%   
  as_tibble()%>%   
  add_column(., Site = site, .before = "Jan")  


library(tidyverse)  
listfiles<-dir_info("prac3_data/") %>%   
  filter(str_detect(path, ".tif")) %>%  
  dplyr::select(path)%>%  
  pull()  

#have a look at the file names   
listfiles  

worldclimtemp <- listfiles %>%  
  stack()  
#have a look at the raster stack  
worldclimtemp  
worldclimtemp[[1]]  
month <- c("Jan", "Feb", "Mar", "Apr", "May", "Jun",   
           "Jul", "Aug", "Sep", "Oct", "Nov", "Dec")  
names(worldclimtemp) <- month  
worldclimtemp$Jan  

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

Aucitytemp2 <- AUcitytemp %>%   
  as_tibble()%>%   
  add_column(Site = site, .before = "Jan")  
plot(AUcitytemp)  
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
crs(worldclimtemp)  
Austemp <- Ausoutline %>%  
  # now crop our temp data to the extent  
  crop(worldclimtemp,.)  

# plot the output  
plot(Austemp)    
