At the time of writing this, the client for Typescript Angular 2 generated via the Swagger On-line Code Editor  is not compatible with Angular 5.

As an alternative https://github.com/cyclosproject/ng-swagger-gen  will be used. It has been installed in the front-end projects as a development dependency.

The only current downside to using this tool is that each API's client has to be generated into a separate directory or else previous clients and their models will be removed. This means that there is still some manual coding that has to be done but at least 99% of the work is done.

To use the tool ensure that you have pulled the latest versions of the front end projects and run "npm install". After that proceed as follows.

Step 1:
In you console of choice (cmd or powershell etc), open the base directory of the angular app (eg "C:\your local path\FrontEnd\backOffice").

Step 2:
Enter the following command: node_modules\.bin\ng-swagger-gen -i <URL to web API Swagger endpoint> -o <relative destination path>

The relative destination endpoint is relative to the base path of the app (eg src/app/services/companies)

This will generate the API client code containing the models and API client. Again, any existing code in the destination directory will be overwritten, so be careful.

Step 3:
At the time of writing, the API clients are all being lumped together in the services directory of the Angular app. You will have to copy your generated models etc. to the respective sub directories located there.

Step 4:
Update the api.module.ts, models.ts and services.ts files to include the relavant services and models.

Step 5:
Add a service specific base URL property to the environment objects of the app (eg. companyApiBaseUrl: 'http:/....'). Remember to add it to all environment objects.

Step 6:
Open the new API client Typescript file in the services/services directory of the app (eg yourServiceName.service.ts) and add the following line to the constructor just above the call to super:

config.rootUrl = environment.yourServiceBaseUrl;

Replace "yourServiceBaseUrl" with the name of the property as configured in step 5

That's it.
