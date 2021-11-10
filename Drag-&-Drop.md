tbd...

```
<T>
    <VAR id="dragtarget" value="" />
    <VAR id="droptarget" value="" />
    <VAR id="tempvalue" value="" />
    <VAR id="temphint" value="" />
    <COLUMN>
        <ROW>
            <COLUMN shrinkwrap="true">
                <CONTAINER width="200" height="68" color="#cccccc">
                    <DRAGGABLE id="ddrag1" ondrag="set('dragtarget', 'ddinput1')" ondrop="set('{droptarget}.value', '{ddinput1.value}');set('{droptarget}.hint', '{ddinput1.hint}');set('{dragtarget}.value', '{tempvalue}');set('{dragtarget}.hint', '{temphint}');">
                        <DROPPABLE id="ddrop1" accept="ddrag2,ddrag3" ondrop="set('droptarget', 'ddinput1');set('tempvalue','{ddinput1.value}');set('temphint','{ddinput1.hint}');">
                            <CONTAINER color="#dddddd">
                                <PADDING all="10">
                                    <ROW>
                                        <INPUT id="ddinput1" width="140" value="" color="#aaaaaa" hint="Day" border="outline" />
                                        <ICON icon="drag_handle" color="#222222"/> 
                                    </ROW>
                                </PADDING>
                            </CONTAINER>
                        </DROPPABLE>
                    </DRAGGABLE>
                </CONTAINER>
            </COLUMN>
            <COLUMN shrinkwrap="true">
                <CONTAINER width="200" height="68" color="#cccccc">
                    <DRAGGABLE id="ddrag2" ondrag="set('dragtarget', 'ddinput2')" ondrop="set('{droptarget}.value', '{ddinput2.value}');set('{droptarget}.hint', '{ddinput2.hint}');set('{dragtarget}.value', '{tempvalue}');set('{dragtarget}.hint', '{temphint}');">
                        <DROPPABLE id="ddrop2" accept="ddrag1,ddrag3" ondrop="set('droptarget', 'ddinput2');set('tempvalue','{ddinput2.value}');set('temphint','{ddinput2.hint}');">
                            <CONTAINER color="#dddddd">
                                <PADDING all="10">
                                    <ROW>
                                        <INPUT id="ddinput2" width="140" value="" color="#aaaaaa" hint="Month" border="outline" />
                                        <ICON icon="drag_handle" color="#222222"/> 
                                    </ROW>
                                </PADDING>
                            </CONTAINER>
                        </DROPPABLE>
                    </DRAGGABLE>
                </CONTAINER>
            </COLUMN>
            <COLUMN shrinkwrap="true">
                <CONTAINER width="200" height="68" color="#cccccc">
                    <DRAGGABLE id="ddrag3" ondrag="set('dragtarget', 'ddinput3')" ondrop="set('{droptarget}.value', '{ddinput3.value}');set('{droptarget}.hint', '{ddinput3.hint}');set('{dragtarget}.value', '{tempvalue}');set('{dragtarget}.hint', '{temphint}');">
                        <DROPPABLE id="ddrop3" accept="ddrag1,ddrag2" ondrop="set('droptarget', 'ddinput3');set('tempvalue','{ddinput3.value}');set('temphint','{ddinput3.hint}');">
                            <CONTAINER color="#dddddd">
                                <PADDING all="10">
                                    <ROW>
                                        <INPUT id="ddinput3" width="140" value="" color="#aaaaaa" hint="Year" border="outline" />
                                        <ICON icon="drag_handle" color="#222222"/>
                                    </ROW>
                                </PADDING>
                            </CONTAINER>
                        </DROPPABLE>
                    </DRAGGABLE>
                </CONTAINER>
            </COLUMN>
        </ROW>
    </COLUMN>
</T>

```