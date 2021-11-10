You can also open() and close() using the drawer ID

*WIP*

```xml
<DRAWER id="topd" side="top">
	<CONTAINER color1="#f1E393A0" color2="#DFE8F5" start="bottom" end="top" width="100%" height="100%"><CENTER><LINK onclick="close('topd');"><TEXT value="TOP DRAWER" /></LINK></CENTER></CONTAINER>
</DRAWER>

<DRAWER id="bottomd" side="bottom" size="600" handle="true">
	<CONTAINER color1="#f1E393A0" color2="#DFE8F5" start="top" end="bottom" width="100%" height="100%"><CENTER><LINK onclick="close('bottomd');"><TEXT value="BOTTOM DRAWER" /></LINK></CENTER></CONTAINER>
</DRAWER>

<DRAWER id="leftd" side="left">
	<CONTAINER color1="#f111998e" color2="#38ef7d" start="right" end="left" width="100%" height="100%"><CENTER><LINK onclick="close('leftd');"><TEXT value="LEFT DRAWER" /></LINK></CENTER></CONTAINER>
</DRAWER>

<DRAWER id="rightd" side="right" size="200" handle="true">
	<CONTAINER color1="#f111998e" color2="#38ef7d" start="left" end="right" width="100%" height="100%"><CENTER><LINK onclick="close('rightd');"><TEXT value="RIGHT DRAWER" /></LINK></CENTER></CONTAINER>
</DRAWER>
```