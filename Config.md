## CONFIG.xml

When the user connects an app to the FML store (mobile and desktop), or navigates to a web site in their browser, the FML looks for the file <b>config.xml</b> in order to configure the application. <b>Config.xml</b> contains information on which page to load first, which page to use for login purposes, how pages refresh as well as default theme information.

The properties are defined below. All properties are defined a XML elements and are defined in <b>uppercase</b>.


## Properties
| Name            | Default | Description |
|-----------------|--------|-------------|
|REFRESH          | false | If the page template is should be reloaded on each and every visit. If set to <b>true</b>, every time the page is opened, FML attempts to replas the page from the server. When set to <b>false</b>, the page is only loaded on the users first visit to the page, unless it has not already been cached from a previous session. 


## Example config.xml file

```
 <CONFIG>
        <REFRESH value="true"/>

        <NAME value="TEST"/> 
        <COMPANY value="Test Application"/>
        <LOGO value="resources/images/small-logo.png"/>
		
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
		<!--LLoyds color #03694b-->
		<BRIGHTNESS value="light"/> <!-- dark/light/system/platform --> 
		<FONT value="Roboto"/> <!-- Case Sensitive https://fonts.google.com/ Fonts -->
		<TRANSITION value="platform"/>

		<HOME_PAGE value="resources/main.xml"/>
		<LOGIN_PAGE value="templates/login.xml"/>
		
		<MIRROR_API value="resources/list"/>
		
		<!-- Default true. On user "refresh" in browser, if set to false, the page currently shown will reload. If true or omitted the home page loads. --> 
		<SHOW_HOME_PAGE_ON_REFRESH value="false"/>
		
		<!-- Authentication -->
		<FIREBASE_API_KEY value="AIzaSyCkWjzo9j6BQZfc1xYsRkpRsgKnovWo3II"/>
		<FIREBASE_AUTH_DOMAIN value="immersive-learning-platform.firebaseapp.com"/>
    </CONFIG>
```