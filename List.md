# List Widget <!-- omit in toc -->

### Overview
The `LIST` widget creates a single-file list of widgets that is more efficient at displaying list items but offers less versatility than a [`COLUMN`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Row-Column-Widgets-XML-Attributes). A `LIST` can be built from a single `ITEM` with a databroker on the `LIST` or a `LIST` with multiple `ITEM` children created manually within the template, see [example](#Model).

##### Table Of Contents <!-- omit in toc -->
- [Overview](#overview)
- [Attributes](#attributes)
- [Examples](#examples)
      - [View](#view)
      - [Model](#model)
- [Restrictions and Caveats](#restrictions-and-caveats)
    - [Ideals:](#ideals)
    - [Child(ren):](#children)

### Attributes
| Name    | Type    | Default | Description | Req |
|---------|---------|---------|-------------|:---:|
| databroker | String | n/a| Replicates the `ITEM` for each row see [example](#Model) | |
| scrollshadows | Bool | false | Adds a shadow  | |
| direction | String | "vertical" | Determines the direction of the list | |

### Examples
###### View
Two lists in a `ROW`
![List of Items](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/blob/master/doc/img/LIST-FIGA.png)

###### Model
```xml
<ROW>
	<CARD height="600" width="340" padding="0">
		<LIST databroker="DB1">
			<ITEM>
				<CARD>
					<COLUMN align="left">
						<TEXT size="24" color="blue" weight="regular" label="{v}"/>
						<ROW align="left">
							<COLUMN align="right">
								<TEXT size="16" color="#66dd66" weight="regular" label="State Name:"/>
								<TEXT size="16" color="#66dd66" weight="regular" label="State Flag:"/>
								<TEXT size="16" color="#66dd66" weight="regular" label="State Key:"/>
							</COLUMN>
							<COLUMN align="left">
								<TEXT size="16" color="#B2D44C" weight="regular" label=" {v}"/>
								<TEXT size="16" color="#B2D44C" weight="regular" label=" Image Missing"/>
								<TEXT size="16" color="#B2D44C" weight="regular" label=" {k}"/>
							</COLUMN>
						</ROW>
						<ROW align="end">
							<EXPANDED/>
							<ICON icon="keyboard_arrow_right" color="blue" size="48"/>
						</ROW>
					</COLUMN>
				</CARD>
			</ITEM>
		</LIST>
	</CARD>
	<CARD height="140" width="340" padding="0">
		<LIST>
			<ITEM>
				<ROW><TEXT size="18" label="Item A." /><EXPANDED /><ICON size="20" icon="close" /></ROW>
			</ITEM>
			<ITEM>
				<ROW><TEXT size="18" label="Item B." /><EXPANDED /><ICON size="20" icon="close" /></ROW>
			</ITEM>
			<ITEM>
				<ROW><TEXT size="18" label="Item C." /><EXPANDED /><ICON size="20" icon="close" /></ROW>
			</ITEM>
			<ITEM>
				<ROW><TEXT size="18" label="Item D." /><EXPANDED /><ICON size="20" icon="close" /></ROW>
			</ITEM>
			<ITEM>
				<ROW><TEXT size="18" label="Item E." /><EXPANDED /><ICON size="20" icon="close" /></ROW>
			</ITEM>
			<ITEM>
				<ROW><TEXT size="18" label="Item F." /><EXPANDED /><ICON size="20" icon="close" /></ROW>
			</ITEM>
		</LIST>
	</CARD>
</ROW>
```

### Restrictions and Caveats 

> A `LIST` is built solely out of `ITEM` wrapper children

##### Ideals:
`LIST` excels at displaying a single column of many `ITEM`s that is expected to expand far offscreen.

##### Child(ren):
- [`CARD`](https://github.com/AppDaddy-Software-Solutions-Inc/Flutter-Markup-Language/wiki/Card)
