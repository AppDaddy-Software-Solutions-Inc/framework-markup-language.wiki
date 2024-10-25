## **&lt;FORM/>** : [**&lt;BOX/>**](./BOX)

The &lt;FORM/> widget its used to group one or more form [field](./FormField)'s together and **post** their serialized **value**'s to a [data source](./DataSource) when the &lt;FORM/> is submitted via a call to its **submit()** method.

When one of the forms [field](./FormField)'s are modified by the user, the form's **dirty** property is set to **true**. If the form is **dirty**, any attempt to exit the form before calling **save()** or **submit()** invokes the default dialog to **continue** or **quit**. This behavior can be defeated by setting the **warnonexit** property to **false**.

The structure of the posting body can be set <u>manually</u> by defining a static &lt;BODY/> tag inside of the &lt;FORM/>. Typically the **body** is formatted in either [xml](https://en.wikipedia.org/wiki/XML) or [json](https://en.wikipedia.org/wiki/JSON).

If no static &lt;BODY/> tag is defined, the form automatically formats the body when **submit()** is called. Any [field](./FormField)'s that have been modified by the user are serialized. Any [field](./FormField)'s that are hidden (**visible=false**) are ignored unless the fields **post** property is **true**.

Before a &lt;FORM/> can be submitted, the &lt;FORM/> does a validation. This involves checking to make sure all **mandatory** fields that are **visible** have a value and none of its field's are **alarming**. &lt;FORM/>'s with missing or incorrect values <u>cannot be submitted</u>.

## Attributes
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| postbroker      | string |         | A comma `;` separated list of [`data source`](./datasource) **id**'s used for **submitting** the form ||
| post            | bool   |         | The default override for [form field](./FormField)'s which do not define their own **post** property. If null this value is ignored.| |
| status          | string | incomplete | Valid values are **incomplete** and **complete**. Typically this is managed by the system when the form is successfully submitted. Forms which are marked as **complete** <u>cannot</u> be re-submitted | |
| mandatory       | bool   | false  | The default for [form field](./FormField)'s which do not define their own **mandatory** property. | |
| autosave        | bool   | false  | When set, the form is automatically serialized and written to permanent storage when a field is changed. This is normally used for **offline** execution or for partially completed forms that are to be compelted at a later date. | |
| geocode         | bool   | false  | If set, [gps](./GPS)'s data is collected automatically when filling out the form. When a field is changed, the **latitude**, **longitude** and **altitude** is tagged along with the **user** which changed the field and the **time** the field was modified.| |
| warnonexit      | bool   | true  | If the form is dirty, a warning dialog is automatically displayed prompting the user to continue or cancel.| |


## Properties
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| dirty  | bool   | false   | The property gets marked automatically when a form [field](./FormField) is manually edited (**touched**). This can be set manually however it is discouraged. | |

## [Events](./Events)
| Name            | Description |
|-----------------|-------------|
| onsubmit | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute after the form is submitted | 
| onfail | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute if the form submission fails | 
| onvalidate | A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute if form validation succeeds | 
| oninvalid| A list of `;` separated [event](./Events)'s to [evaluate](./Eval) and execute if form validation fails | 

## Methods
| Name            | Description |
|-----------------|-------------|
| save()          | Saves the form to the permanent storage.  | |
| submit()        | Submits the form to each [`data source`](./datasource) defined n the **postbroker** property |
| clear()         | Clears all form [field](./FormField) values | |
| clean()         | Sets each form [field](./FormField)'s **dirty** property to **false** and sets the form's **dirty** property to **false**. This is differs from simply setting the forms **dirty** property to **false** in that form field's **dirty** property is not cleared. | 
| validate()      | Validates the form be ensuring all **mandatory** fields are filled out and checks that all field &lt;ALARMS/>(./Alarm)'s are clear. |

## Examples


```xml
<FML>
	<FILEPICKER id="fp1" allow=".jpg,.png"/>
	<POST id="ds1" url="https://fml.dev/api/demo/user/image" onsuccess="alert('success','{ds1.statusmessage}')" onfail="alert('error','{ds1.statusmessage}')">
		<BODY>
			<![CDATA[<User><email>{email}</email><picture>{fp1.data.file}</picture></User>]]>
		</BODY>
	</POST>
	<!-- formats the file size with commas -->
	<VARIABLE id="formattedsize" value="=number({fp1.data.size},false,false,false)"/>
	<SCROLLER>
		<BOX center="true">
			<TEXT label="URL"/>
			<BOX expand="false" width="400" border="all" pad="10" radius="5">
				<TEXT label="{ds1.url}"/>
			</BOX>
			<PAD top="10"/>
			<TEXT label="POSTING BODY"/>
			<TEXT label="(picture url will be converted to a data uri when posted)" size="10" color="gray"/>
			<BOX expand="false" width="400" border="all" pad="10" radius="5">
				<TEXT label="{ds1.body}"/>
			</BOX>
			<PAD top="10"/>
			<TEXT label="USER"/>
			<BOX expand="false" width="400" border="all" pad="10" radius="5" bordercolor="{mycolor}" layout="stack" center="true">
				<COL>
					<INPUT id="email" width="200" hint="email"/>
					<PAD top="10"/>
					<TEXT size="12" label="upload image"/>
					<BOX expand="false" width="200" border="all" pad="10" radius="5">
						<IMAGE url="{fp1.data.file}"/>
					</BOX>
					<TEXT size="10" label="**file name** : {fp1.data.name}"/>
					<TEXT size="10" label="**file size** : {formattedsize} bytes"/>
					<PAD top="5"/>
					<LINK onclick="fp1.start()">
						<ICON icon="add_a_photo"/>
					</LINK>
				</COL>
				<BUSY visible="{ds1.busy}" size="50"/>
			</BOX>
			<PAD top="5"/>
			<BUTTON onclick="ds1.start()" label="POST!" type="elevated" enabled="=!{ds1.busy}"/>
		</BOX>
	</SCROLLER>
</FML>
```
###### (*fig. a*)
An example of a form that can both save and retrieve data. All fields are made to be mandatory, and posting will be blocked if not filled out.

```xml
<FORM>
  <input1 type="INPUT">value is here</input1>
  <date2 type="DATEPICKER">5/30/2023</date2>
  <select2 type="SELECT" latitude="43.653226" longitude="-79.3831843" altitude="0" epoch="1685719239559" time="2023-06-02 11:20:39.559">clear</select2>
  <typeahead2 type="TYPEAHEAD">clear</typeahead2>
  <r1 type="RADIO">no</r1>
  <c1 type="CHECK" latitude="43.653226" longitude="-79.3831843" altitude="0" epoch="1685719240223" time="2023-06-02 11:20:40.223">no</c1>
</FORM>
```

###### (*fig. a*)
An example of a the automatic built posting body using complete(). The data body must contain the element names that match the ID's


###### (*Form*)
![Simple FORM example](https://fml.dev/images/docs/FORM-figb.png)


## Other Widgets You May Find Useful:
- [Data Sources](./Datasources)
- [&lt;POST/>](./Post)
- [&lt;CHECKBOX/>](./Checkbox)
- [&lt;DATEPICKER/>](./Datepicker)
- [&lt;INPUT/>](./Input)
- [&lt;RADIO/>](./Radio)
- [&lt;SCRIBBLE/>](./Scribble)
- [&lt;SELECT/>](./Select)
- [&lt;FIELD/>](./Field)
- [&lt;SLIDER/>](./Slider)
- [&lt;SWITCH/>](./Switch)
