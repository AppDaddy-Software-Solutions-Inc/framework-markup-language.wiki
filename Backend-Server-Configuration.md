## Table of Contents

## Getting Started / Backend Requirements

## CONFIG.XML
|name|
|:-|
|`APPLICATION_NAME` (string)|
|`REFRESH` (bool)|
|`FML_VERSION` (string, semantic v.)|
|`MIRROR_API` (string, url)|
|`LOGIN_PAGE` (string, url)|
|`UNAUTHORIZED_PAGE` (string, url)|
|`DEFAULT_PAGE` (string, url)|
|`HOME_PAGE` (string, url)|
|`FIREBASE_API_KEY` (string)|
|`FIREBASE_AUTH_DOMAIN` (string)|
|`APP_ICON` (string, url)|
|`APPLICATION_NAME` (string)|
|`HASHKEY` (string)|
|`BRIGHTNESS` (string, light/dark)|
|`COLOR_SCHEME` (string)|
|`FONT` (string, google font)|

*`HOME_PAGE` succeeds the now deprecated `DEFAULT_TEMLATE`*

*`COLOR_SCHEME` succeeds the now deprecated `PRIMARY_COLOR`*

### Documentation you may find useful

 > FML Applications can be ran without a backend using the `system.dart` -> `appConfig.Local` build for non-web platforms