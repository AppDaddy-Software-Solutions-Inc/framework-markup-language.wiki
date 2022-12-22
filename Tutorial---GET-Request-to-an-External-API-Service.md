## Overview
In this tutorial we will be integrating an open api (🙌 thanks to ageify.io) to perform a HTTP GET request using FML which will guess a persons age based on their name.

#### Result
![GET Interface](https://fml.dev/assets/images/docs/tutorial/get/final.png)

#### Table of Contents <!-- omit in toc -->
- [Overview](#overview)
    - [Result](#result)
- [Project Goals](#project-goals)
- [Topics Covered](#topics-covered)
- [Steps](#steps)
    - [1) Template Setup](#1-template-setup)
    - [2) Building the Interface](#2-building-the-interface)
- [Conclusion](#conclusion)


## Project Goals
- Input that a user can type the name of a person 
- Button that triggers a call to the api endpoint and clears the input
- A GET HTTP datasource with the name as a parameter
- Notification of results with failure handling
- 
## Topics Covered
- Simple Layout and Stylization
- Data Binding from an [Input](./Input) and a [Datasource](./Datasources)
- [Events](./Event) to fire the GET datasource, clear the input and toast() the result from the API
- Common [Evaluation](./Eval) statements

## Steps
#### 1) Template Setup
As always we start by setting up our template

```xml
<FML title="Tutorial: GET Request to an External API Service" linkable="true">

    <GET>
    </GET>

    <BOX width="100%" height="100%" center="true">
    </BOX>

</FML>
```

We have given our template a title and set `linkable=true` which allows direct linking when the application is setup as a single page application. 

We have also created the functional and graphical skeletons for the template adding a `<GET>` datasource and a `<BOX>` widget. The former of which we have given a few common layout attributes to, ensuring the box is the size of the screen and that its children are centered. 

#### 2) Building the Interface

We're going to need a button and an input. Lets put them inside a row within the box we created earlier. 
Note that I am going to use a `<BOX layout="row">` instead of the plain `<ROW>` because we plan on stylizing this more later, for now though lets just set a `color` from our theme.

```xml
<BOX width="300" height="110" layout="row" center="true" color="{THEME.primarycontainer}">
    <INPUT id="name" />
    <BTN onclick="" label="Get Age" />
</BOX>
```

## Conclusion

<details><summary>Open to View the Finished Template</summary>

```xml
<!-- https://fml.dev/#/assets/templates/tutorial/get-request-to-an-external-api-service.xml -->
<FML title="Tutorial: GET Request to an External API Service" linkable="true">

    <GET id="getage" url="https://api.agify.io/?name={name}" autoexecute="false" 
    onsuccess="noe({getage.data.age}) ? toast('Undetermined Age', 2) : toast('Name: {name} - Estimated Age: {getage.data.age}', 3)"
    onfail="toast('Something went wrong')">
        <HEADER />
    </GET>

    <BOX width="100%" height="100%" center="true">
        <BOX width="300" height="110" layout="row" center="true" color="{THEME.primarycontainer}" elevation="2" shadowcolor="#11000000" shadowx="1" shadowy="1">
            <INPUT id="name" hint="Enter a name" color="{THEME.onprimary}" width="180" border="none" />
            <BTN enabled="=!noe({name})" onclick="getage.start();name.set('')" radius="0" width="30">
                <ICON icon="send" color="{THEME.onprimary}" size="38" />
            </BTN>
        </BOX>
    </BOX>
    
</FML>
```

</details>