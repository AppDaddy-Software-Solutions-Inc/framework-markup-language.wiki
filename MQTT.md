## Overview  <!-- omit in toc -->
The [`MQTT`](./MQTT) Datasource is a direct link to Active MQ. This can be used to subscribe to, access and send messages to specific topics. The Datasource uses all of its base widget properties and transforms such as FILTER. For more information on Active MQ and MQTT, visit https://activemq.apache.org/.

#### Table of Contents <!-- omit in toc -->
- [Usage](#usage)
		- [Ideals:](#ideals)
		- [Restrictions:](#restrictions)
- [Examples](#examples)
	- [Other Widgets You May Find Useful](#other-widgets-you-may-find-useful)

## Usage
The [`MQTT`] Datasource is used to listen to, read, and write to ActiveMQ Streams. It uses the same `Properties` as [`Datasource`] and ['POSTBROKER']. System wide messages can be broadcast across multiple templates by placing the MQTT broker at the root template ie. MAIN.xml. Elements in the posting body are converted to a table and can be FILTERED.

#### Ideals:
 - To message users, admins, and interface with active mq.
- To alert users using system wide messages.

#### Restrictions: 
 - The MQTT widget uses only non-durable subscriptions.
 - A user must be connected to the network to be subscribed.
- Body and Topic are the only automatically added bindables.

## Examples
```xml
<MQTT id="DB1" method="read" url=":61614/chat" type="append"/> <!--This is a subscription listening to the chat topic-->
<MQTT id="PB1" method="write" body="{newmsg}" url=":61614/chat">
</MQTT> <!--This is a subscription to post to the chat topic-->

```
These are two MQTT widgets using read and write, showing how to call the widget.

```xml
<MQTT id="DB1" url="mqtt://appdaddy.co:61614/chat" type="append"/> <!--This is a subscription listening to the chat topic-->
<MQTT id="PB1" url="mqtt://appdaddy.co:61614/chat">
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
</MQTT> <!--This is a subscription to post to the chat topic-->
<COLUMN>
<BOX width="100%" height="50%">
<LIST data="DB1" height="80%">
	<ITEM>
			<COL>
			<PADDING all="10">
			<TEXT label="{topic}" color="black" size="11"/>
			<TEXT value="{message}" color="black" size="11"/>
			</PADDING>
			</COL>
	</ITEM>
</LIST>
</BOX>
		<BOX width="100%">
		<INPUT hint="new message" id="newmsg" lines="6" width="100%"/>
		<BUTTON label="Send" onclick="PB1.start();newmsg.set('')" color="grey"/>
		</BOX>

	</COLUMN>	
</TEMPLATE>

```

This is an example of a live chat style template, where a user can send and receive messages to a topic.

```

### Other Widgets You May Find Useful
- [Datasources](./Datasources)
- [`CALC`](./Calc)
- [`PIVOT`](./Pivot)
- [`SORT`](./Sort)