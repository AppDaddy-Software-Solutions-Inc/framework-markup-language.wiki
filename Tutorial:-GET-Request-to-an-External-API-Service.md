Complete Example
```xml
<!-- https://fml.dev/#/assets/templates/tutorial/get-request-to-an-external-api-service.xml -->
<FML title="Tutorial: GET Request to an External API Service" linkable="true">
    <GET id="GET" url="https://api.agify.io/?name={name}" autoexecute="false" 
    onsuccess="noe({GET.data.age}) ? toast('Undetermined Age', 2) : toast('Name: {name} - Estimated Age: {GET.data.age}', 3)"
    onfail="toast('Something went wrong')">
        <HEADER />
    </GET>
    <BOX width="100%" height="100%" center="true">
        <BOX width="300" height="110" center="true" color="{THEME.primarycontainer}" elevation="2" shadowcolor="#11000000" shadowx="1" shadowy="1">
            <ROW center="true"> 
                <INPUT id="name" hint="Enter a name" color="{THEME.onprimary}" width="180" border="none" />
                <BTN enabled="=!noe({name})" onclick="GET.start();name.set('')" radius="0" width="30">
                    <ICON icon="send" color="{THEME.onprimary}" size="38" />
                </BTN>
            </ROW>
        </BOX>
    </BOX>
</FML>
```