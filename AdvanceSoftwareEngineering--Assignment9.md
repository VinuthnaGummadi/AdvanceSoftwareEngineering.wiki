### Assignment 9

## Node js Express framework

1. Create a Private REST service that is Mashup of at least two public REST services.
 
2. Use this private web service in your web/mobile/hybrid application3. 

3. Try to use a different web service and create some good use case 

4. Application should have good UI/UX. 

## Created private REST service using TMDB API. Merged two separate API's into one single private REST service.

## Merged data of
### Popular movies list and full movie description.

https://api.themoviedb.org/3/discover/movie?primary_release_year=2017&popularity>50&original_language=en&api_key=XX
and https://api.themoviedb.org/3/movie/'+movie[i].id+'?api_key=XXX

### Best movies list and full movie description.
https://api.themoviedb.org/3/discover/movie?primary_release_year=2016&certification_country=US&certification=R&sort_by=vote_average.desc&api_key=XXX
and https://api.themoviedb.org/3/movie/'+movie[i].id+'?api_key=XXX

### Kids movies list and full movie description
https://api.themoviedb.org/3/discover/movie?certification_country=US&certification.lte=G&sort_by=popularity.desc&api_key=XXX
and https://api.themoviedb.org/3/movie/'+movie[i].id+'?api_key=XXX

### Created async node js for all the three services and successfully started the server. Below are the screenshots of the same.

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/3.JPG)

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/4.JPG)

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/5.JPG)

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/6.JPG)

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/7.JPG)

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/8.JPG)

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/9.JPG)


## Enhanced Assignment 3 : https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/wiki/AdvanceSoftwareEngineering---Assignment-3
## to use the private web service instead of TMDB API.

## Below are the screenshots of the same


![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/1.JPG)

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/2.JPG)

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/10.JPG)

On scroll

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/11.JPG)

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/12.JPG)

On click of movie:

![](https://github.com/VinuthnaGummadi/AdvanceSoftwareEngineering/blob/master/Assignments/Assignment9/documentation/13.JPG)