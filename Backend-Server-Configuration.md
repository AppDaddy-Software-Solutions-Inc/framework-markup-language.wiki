## Table of Contents

## Getting Started / Backend Requirements

## CONFIG.XML
|name|type|
|:-|:-:|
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

*`HOME_PAGE` succeeds the now deprecated `DEFAULT_TEMLATE`*

*`COLOR_SCHEME` succeeds the now deprecated `PRIMARY_COLOR`*

### Documentation you may find useful

 > FML Applications can be ran without a backend using the `system.dart` -> `appConfig.Local` build for non-web platforms