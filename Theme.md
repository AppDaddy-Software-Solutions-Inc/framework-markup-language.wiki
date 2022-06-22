## Overview

```diff
- Theme is primarily a color theme with very few configurations for other stylistic properties. 
- Currently Theme is undergoing large changes that will require a new system and for that reason 
- the current system will remain in place without updates until then.
```

**NEW SCHEME** (blue)
![](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/main/doc/img/Flutter%20Theming.png)

Theme Attributes:

**`<ELEMENT />`**| `value=`  
:------|:------
brightness| "light" / "dark"
  primaryColor| Color
  primaryColorLight| Color
  primaryColorDark| Color
  accentColor| Color
  canvasColor| Color
  scaffoldBackgroundColor| Color
  bottomAppBarColor| Color
  cardColor| Color
  dividerColor| Color
  highlightColor| Color
  splashColor| Color
  selectedRowColor| Color
  unselectedWidgetColor| Color
  disabledColor| Color
  buttonColor| Color
  toggleableActiveColor| Color
  secondaryHeaderColor| Color
  cursorColor| Color
  textSelectionColor| Color
  textSelectionHandleColor| Color
  backgroundColor| Color
  dialogBackgroundColor| Color
  indicatorColor| Color
  hintColor| Color
  errorColor| Color

Global Theme Example:
This is a global theme to apply to the entire application. To utilize it create a xml file called `THEME.xml` in the root of your web directory.
```
<TEMPLATE id="globaltheme">
	<THEME>
		<SCAFFOLDBACKGROUNDCOLOR value="#88FFA500" />
		<ACCENTCOLOR value="#40000000" />
		<CARDCOLOR value="#FFA500" />
	</THEME>
</TEMPLATE>
```


In-line Wrapping Example:
This applies the scoped theme on a widget and its children for specific template styling. To utilize it wrap a `THEME` widget around anything within a regular template.
```

	<THEME>
		<SCAFFOLDBACKGROUNDCOLOR value="#88FFA500" />
		<ACCENTCOLOR value="#40000000" />
		<CARDCOLOR value="#FFA500" />
		<MENU title="Themed-Menu">
			<ITEM title="Menu Item" subtitle="with theme" icon="build" url="menu1"/>
		</MENU>  
	</THEME>

```



Base Theme for reference, some fields are not adjustable, refer to the theme attributes.
```
  fontFamily: 'Roboto',
  brightness: Brightness.light,
  primaryColor: Color(0xff09073d),
  primaryColorBrightness: Brightness.dark,
  primaryColorLight: Color(0xffcfdcfc),
  primaryColorDark: Color(0xff020c26),
  accentColor: Color(0xff196bc2),
  accentColorBrightness: Brightness.dark,
  canvasColor: Color(0xfffafafa),
  scaffoldBackgroundColor: Color(0xfff2f3f7),
  bottomAppBarColor: Color(0xffffffff),
  cardColor: Color(0xfffafbfc),
  dividerColor: Color(0x1f000000),
  highlightColor: Color(0x99b1d4e5),
  splashColor: Color(0x66106def),
  selectedRowColor: Color(0xfff5f8fd),
  unselectedWidgetColor: Color(0x8a000000),
  disabledColor: Color(0x61000022),
  buttonColor: Color(0xffdfe2ed),
  toggleableActiveColor: Color(0xff00aee6),
  secondaryHeaderColor: Color(0xff799eb2),
  cursorColor: Color(0xff1E88E5),
  textSelectionColor: Color(0xaa1E88E5),
  textSelectionHandleColor: Color(0xff1E88E5),
  backgroundColor: Color(0xffb1d4e5),
  dialogBackgroundColor: Color(0xffffffff),
  indicatorColor: Color(0xff00aee6),
  hintColor: Color(0x8a000000),
  errorColor: Color(0xccff2222),
  //////////////////////////////////////////////  Button Theme
  buttonTheme: ButtonThemeData(
    textTheme: ButtonTextTheme.normal,
    minWidth: 88,
    height: 36,
    padding: EdgeInsets.only(top: 0, bottom: 0, left: 16, right: 16),
    shape: RoundedRectangleBorder(
      side: BorderSide(
        color: Color(0xff000000),
        width: 0.0,
        style: BorderStyle.none,
      ),
      borderRadius: BorderRadius.all(Radius.circular(2.0)),
    ),
    alignedDropdown: false,
    buttonColor: Color(0xffdfe2ed),
    disabledColor: Color(0x61000000),
    highlightColor: Color(0x29000000),
    splashColor: Color(0x1f000000),
    focusColor: Color(0x1fffffff),
    hoverColor: Color(0x0affffff),
    colorScheme: ColorScheme(
      primary: Color(0xff08065c),
      primaryVariant: Color(0xff0c0990),
      secondary: Color(0xff1510ef),
      secondaryVariant: Color(0xff0c0990),
      surface: Color(0xffffffff),
      background: Color(0xffa19ff9),
      error: Color(0xffd32f2f),
      onPrimary: Color(0xffffffff),
      onSecondary: Color(0xffffffff),
      onSurface: Color(0xff000000),
      onBackground: Color(0xffffffff),
      onError: Color(0xffffffff),
      brightness: Brightness.light,
    ),
  ),
  cardTheme: CardTheme(
    color: Color(0xfffafbfc),
    shadowColor: Color(0x8a000000),
    elevation: 4.0,
    shape: RoundedRectangleBorder(borderRadius: BorderRadius.all(Radius.circular(4.0)))
  ),
  //////////////////////////////////////////////  Text Theme
  textTheme: TextTheme(
    headline1: TextStyle( /*display4*/
      color: Color(0x8a000000),
      fontSize: 96,
      fontWeight: FontWeight.w300,
      fontStyle: FontStyle.normal,
    ),
    headline2: TextStyle( /*display3*/
      color: Color(0x8a000000),
      fontSize: 60,
      fontWeight: FontWeight.w300,
      fontStyle: FontStyle.normal,
    ),
    headline3: TextStyle( /*display2*/
      color: Color(0x8a000000),
      fontSize: 48,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    headline4: TextStyle( /*display1*/
      color: Color(0x8a000000),
      fontSize: 34,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    headline5: TextStyle( /*headline*/
      color: Color(0xdd000000),
      fontSize: 24,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    headline6: TextStyle( /*title*/
      color: Color(0xdd000000),
      fontSize: 20,
      fontWeight: FontWeight.w600,
      fontStyle: FontStyle.normal,
    ),
    subtitle1: TextStyle( /*subhead*/
      color: Color(0xdd000000),
      fontSize: 16,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    subtitle2: TextStyle(
      color: Color(0xdd000000),
      fontSize: 14,
      fontWeight: FontWeight.w500,
      fontStyle: FontStyle.normal,
    ),
    bodyText1: TextStyle( /*body2*/
      color: Color(0xdd000000),
      fontSize: 16,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    bodyText2: TextStyle( /*body1*/
      color: Color(0xdd000000),
      fontSize: 14,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    caption: TextStyle(
      color: Color(0x8a000000),
      fontSize: 12,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    button: TextStyle(
      color: Color(0xdd000000),
      fontSize: 14,
      fontWeight: FontWeight.w500,
      fontStyle: FontStyle.normal,
    ),
    overline: TextStyle(
      color: Color(0xff000000),
      fontSize: 10,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
  ),
  //////////////////////////////////////////////  Primary Text Theme
  primaryTextTheme: TextTheme(
    headline1: TextStyle( /*display4*/
      color: Color(0x8a050330),
      fontSize: 96,
      fontWeight: FontWeight.w300,
      fontStyle: FontStyle.normal,
    ),
    headline2: TextStyle( /*display3*/
      color: Color(0x8a050330),
      fontSize: 60,
      fontWeight: FontWeight.w300,
      fontStyle: FontStyle.normal,
    ),
    headline3: TextStyle( /*display2*/
      color: Color(0x8a050330),
      fontSize: 48,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    headline4: TextStyle( /*display1*/
      color: Color(0x8a050330),
      fontSize: 34,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    headline5: TextStyle( /*headline*/
      color: Color(0xdd050330),
      fontSize: 24,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    headline6: TextStyle( /*title*/
      color: Color(0xdd050330),
      fontSize: 20,
      fontWeight: FontWeight.w600,
      fontStyle: FontStyle.normal,
    ),
    subtitle1: TextStyle( /*subhead*/
      color: Color(0xdd050330),
      fontSize: 16,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    subtitle2: TextStyle(
      color: Color(0xdd050330),
      fontSize: 14,
      fontWeight: FontWeight.w500,
      fontStyle: FontStyle.normal,
    ),
    bodyText1: TextStyle( /*body2*/
      color: Color(0xdd050330),
      fontSize: 16,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    bodyText2: TextStyle( /*body1*/
      color: Color(0xdd050330),
      fontSize: 14,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    caption: TextStyle(
      color: Color(0x8a050330),
      fontSize: 12,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    button: TextStyle(
      color: Color(0xdd050330),
      fontSize: 14,
      fontWeight: FontWeight.w500,
      fontStyle: FontStyle.normal,
    ),
    overline: TextStyle(
      color: Color(0xff050330),
      fontSize: 10,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
  ),
  //////////////////////////////////////////////  Accent Text Theme
  accentTextTheme: TextTheme(
    headline1: TextStyle( /*display4*/
      color: Color(0x8af5f5f5),
      fontSize: 96,
      fontWeight: FontWeight.w300,
      fontStyle: FontStyle.normal,
    ),
    headline2: TextStyle( /*display3*/
      color: Color(0x8af5f5f5),
      fontSize: 60,
      fontWeight: FontWeight.w300,
      fontStyle: FontStyle.normal,
    ),
    headline3: TextStyle( /*display2*/
      color: Color(0x8af5f5f5),
      fontSize: 48,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    headline4: TextStyle( /*display1*/
      color: Color(0x8af5f5f5),
      fontSize: 34,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    headline5: TextStyle( /*headline*/
      color: Color(0xddf5f5f5),
      fontSize: 24,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    headline6: TextStyle( /*title*/
      color: Color(0xddf5f5f5),
      fontSize: 20,
      fontWeight: FontWeight.w600,
      fontStyle: FontStyle.normal,
    ),
    subtitle1: TextStyle( /*subhead*/
      color: Color(0xddf5f5f5),
      fontSize: 16,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    subtitle2: TextStyle(
      color: Color(0xddf5f5f5),
      fontSize: 14,
      fontWeight: FontWeight.w500,
      fontStyle: FontStyle.normal,
    ),
    bodyText1: TextStyle( /*body2*/
      color: Color(0xddf5f5f5),
      fontSize: 16,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    bodyText2: TextStyle( /*body1*/
      color: Color(0xddf5f5f5),
      fontSize: 14,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    caption: TextStyle(
      color: Color(0x8af5f5f5),
      fontSize: 12,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
    button: TextStyle(
      color: Color(0xddf5f5f5),
      fontSize: 14,
      fontWeight: FontWeight.w500,
      fontStyle: FontStyle.normal,
    ),
    overline: TextStyle(
      color: Color(0xfff5f5f5),
      fontSize: 10,
      fontWeight: FontWeight.w400,
      fontStyle: FontStyle.normal,
    ),
  ),
```
