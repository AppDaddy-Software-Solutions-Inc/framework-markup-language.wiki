## Overview  <!-- omit in toc -->
The [`MQTT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Filter) databroker is a direct link to Active MQ. This can be used to subscribe to, access and send messages to specific topics. The databroker uses all of its base widget properties and transforms such as FILTER. For more information on Active MQ and MQTT, visit https://activemq.apache.org/.

#### Table Of Contents  <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
		- [Parent:](#parent)
		- [Children:](#children)
- [Widget Attributes](#widget-attributes)
- [Examples](#examples)
				- [(*fig. a*)](#fig-a)
				- [(*fig. b*)](#fig-b)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`MQTT`] databroker is used to listen to, read, and write to ActiveMQ Streams. It uses the same `Properties` as [`DATABROKER`] and ['POSTBROKER']. System wide messages can be broadcast across multiple templates by placing the MQTT broker at the root template ie. MAIN.xml. Elements in the posting body are converted to a table and can be FILTERED.

#### Ideals:
 - To message users, admins, and interface with active mq.
- To alert users using system wide messages.

#### Restrictions: 
 - The MQTT widget uses only non-durable subscriptions.
 - A user must be connected to the network to be subscribed.
- Body and Topic are the only automatically added bindables.


## Examples
```xml
<DATABROKER id="DB1" url="mqtt://appdaddy.co:61614/chat" type="append"/> <!--This is a subscription listening to the chat topic-->
<POSTBROKER id="PB1" body="{newmsg}" url="mqtt://appdaddy.co:61614/chat">
</POSTBROKER> <!--This is a subscription to post to the chat topic-->

```
These are two MQTT urls on a postbroker and databroker, showing how to call the widget.



```xml
<DATABROKER id="DB1" url="mqtt://appdaddy.co:61614/chat" onsuccess="alert('warning', 'New {DB1.topic} Message', '{DB1.message}')"/> 
```

This is an example of an alert triggered by a new message from the MQTT broker nested in MAIN.


```xml
<DATABROKER id="DB1" url="mqtt://appdaddy.co:61614/chat" type="append"/> <!--This is a subscription listening to the chat topic-->
<POSTBROKER id="PB1" url="mqtt://appdaddy.co:61614/chat">
<BODY>
<MQ>
	<from>
		{SYSTEM.username}
	</from>
	<message>
		{newmsg}
	</message>
</MQ>
</BODY>
</POSTBROKER> <!--This is a subscription to post to the chat topic-->
<COLUMN>
<CARD width="100%" height="50%">
<LIST databroker="DB1" height="80%">
	<ITEM>
			<COLUMN>
			<PADDING all="10">
			<TEXT label="{topic}" color="black" size="11"/>
			<TEXT value="{message}" color="black" size="11"/>
			</PADDING>
			</COLUMN>
	</ITEM>
</LIST>
</CARD>
		<CARD width="100%">
		<INPUT hint="new message" id="newmsg" lines="6" width="100%"/>
		<BUTTON label="Send" onclick="post('PB1');set('newmsg','')" color="grey"/>
		</CARD>

	</COLUMN>	
</TEMPLATE>

```

This is an example of a live chat style template, where a user can send and receive messages to a topic.

```


### Other Widgets You May Find Useful
- [`DATABROKER`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Databroker)
- [`CALC`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Calc)
- [`PIVOT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Pivot)
- [`SORT`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Sort)