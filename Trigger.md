`TRIGGER` is called by an event and performs like a if(default), type == 'multi' / elseif, type == 'single'.

example of template usage

```xml
<T>
    <DATABROKER id="db1" url="https://advantagewon.appdaddy.co/api/registration/email/flexmans@hotmail.com" 
    onsuccess="set('txt', '200: OK')"
    onfail="trigger('t1');" />
    <TRIGGER id="t1">
        <CASE when="='{db1.statuscode}' == '400'" call="set('txt', '400: {db1.message}')" />
        <CASE when="='{db1.statuscode}' != '400'" call="set('txt', '{db1.statuscode}: Unexpected error from server, please try again');" />
    </TRIGGER>

    <COLUMN>
        <TEXT id="txt" value="nil" />
    </COLUMN>
</T>
```