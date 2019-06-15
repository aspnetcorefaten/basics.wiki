## project structure 
the project root become (wwwroot) which contains all static files 

## application settings  instead of web.config
appsettings.json

## projectName.csproj 

## request processing pipeline 
the request handle throw the pipeline in server called middeleware it is like a function that handle the coming request 
in the previous version in aspnet the request pipeline is heavy weight and we don't have control this pipeline now we can customize this pipeline and add only the middelware that we need which improve the performance  
