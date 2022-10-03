## Table of Contents

## Getting Started / Backend Requirements

FML is backend independent, with a few very basic requirements needed for integration. 

> FML Applications can be ran backendless/hybrid as a standard desktop application using the `system.dart`'s `AppConfig = AppConfig.Local` to build and with all/some of the templates included.

1. Template Serving
    Web: The web domain will serve as an automatic prefix for all template references, if you wish to serve the template files from a server other than your web server you can set up an api to dynamically serve them.
    Mobile/Desktop: The frontend system needs a domain specified either in `system.dart`'s `defaultDomain` or by allowing user to manually enter a domain with `system.dart`'s `AppConfig = AppConfig.Varible` so it knows where to get templates. 

    ex: Your application is hosted at https://fml.dev, all the templates are statically stored under your parent directory in a folder called `templates` (ensure the folder and all files have read access permissions). To open a template named `faq` call `open('templates/faq.xml')` which goes to `https://fml.dev/templates/faq.xml` 
    
2. Configuration Files
3. API Data Serving 
4. Web Server (Only required for a web frontend)


## config.xml
|name|type|
|:-|-:|
|`APP_ICON` | (string, url) |
|`APPLICATION_NAME` | (string) |
|`BRIGHTNESS` | (string, light/dark) |
|`COLOR_SCHEME` | (string) |
|`DEFAULT_PAGE` | (string, url) |
|`FIREBASE_API_KEY` | (string) |
|`FIREBASE_AUTH_DOMAIN` | (string) |
|`FML_VERSION` | (string, semantic v.) |
|`FONT` | (string, google font) |
|`HASHKEY` | (string) |
|`HOME_PAGE` | (string, url) |
|`LOGIN_PAGE` | (string, url) |
|`MIRROR_API` | (string, url) |
|`REFRESH` | (bool) |
|`UNAUTHORIZED_PAGE` | (string, url)|  

### Documentation you may find useful
