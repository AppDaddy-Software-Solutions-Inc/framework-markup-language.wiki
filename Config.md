## CONFIG.xml

When the user connects an app to the FML store (mobile and desktop), or navigates to a web site in their browser, the FML looks for the file <b>config.xml</b> in order to configure the application. <b>Config.xml</b> contains information on which page to load first, which page to use for login purposes, how pages refresh as well as default theme information.

The properties are defined below. All properties are defined a XML elements and are defined in <b>uppercase</b>.


## Properties
| Name            | Default | Description |
|-----------------|--------|-------------|
|NAME             |       | The app's name. This is used in various spots
|COMPANY          |       | The name of the company
|                 |       | 
|ICON             |       | The url of the default icon. This is used in the mobile FML store when a new application is added.
|ICON_LIGHT       | ICON  | The url of the icon to use when the application theme is set to <b>light</b> (default).
|ICON_DARK        | ICON  | The url of the icon to use when the application theme is set to <b>dark</b>.
|                 |       | 
|REFRESH          | false | If the page template is should be reloaded on each and every visit. When set to <b>true</b>, every time the page is opened, FML attempts to replas the page from the server. When set to <b>false</b>, the page is only loaded on the users first visit to the page, unless it has not already been cached from a previous session. 
| SINGLE_PAGE_APPLICATION | false | If the user can navigate to individual pages without going through the home page. When set to <b>true</b>, FML will not allow navigation to a page other than the <b>HOME_PAGE</b> unless the page header is marked <b>linkable="true"</b>. When set to <b>false</b> (the dafault), FML will allow navigation to a sub-page other than the <b>HOME_PAGE</b> unless the page header is marked <b>linkable="false"</b>.
|                 |       | 


## Example config.xml file

```
 <CONFIG>        
        <COMPANY value="AppDaddt Software"/>
        <NAME value="FML"/> 
		
        <ICON value="resources/images/appdaddy-head-color.svg"/>
	<ICON_LIGHT	value="resources/images/appdaddy-black.svg"/>
	<ICON_DARK value="resources/images/appdaddy-white.svg"/>

	<!-- Splash Screen Settings -->
        <SPLASH value="images/logo.svg"/>
        <SPLASH_WIDTH value="25%"/>
        <SPLASH_DURATION value="2"/>
        <SPLASH_BACKGROUND value="#FDFCF6"/>
		
	<!-- Theme -->
	<COLOR value="#47c4fb"/>
	<BRIGHTNESS value="light"/> <!-- dark/light/system/platform --> 
	<FONT value="Roboto"/> <!-- Case Sensitive https://fonts.google.com/ Fonts -->
	<TRANSITION value="platform"/>

	<!-- Template Pages and Page Behavior -->
        <HOME_PAGE value="resources/main.xml"/>
	<LOGIN_PAGE value="templates/login.xml"/>
        <REFRESH value="true"/>
        <SINGLE_PAGE_APPLICATION value="false"/>
		
	<!-- Mirror API end point -->
	<MIRROR_API value="resources/list"/>
		
	<!-- Default true. On user "refresh" in browser, if set to false, the page currently shown will reload. If true or omitted the home page loads.> 
        <SHOW_HOME_PAGE_ON_REFRESH value="false"/>
		
	<!-- Firebase Authentication -->
	<FIREBASE_API_KEY value="AIzaSyCkWjzo9j6BQZfc1xYsRkpRsgKnovWo3II"/>
	<FIREBASE_AUTH_DOMAIN value="immersive-learning-platform.firebaseapp.com"/>
    </CONFIG>
```