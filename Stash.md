

Example (requires values be in the stash, see events to stash values)

```xml
<STASH id="STASH" autoexecute="true" />
<SCROLLER>
<ROW valign="end">
	<TEXT style="h3" color="{THEME.primary}" >Stash</TEXT>
	<PAD left="12" bottom="6">
		<TEXT size="18" color="{THEME.primary}">({SYSTEM.domain})</TEXT>
	</PAD>
</ROW>
<PAD top="30" />
<BOX height="={SYSTEM.screenheight} - 250">
	<TABLE id="stashtabl" data="STASH">
		<TH> <!-- Table Header -->
			<TD sort="key">
				<TEXT label="Key" />
			</TD>
			<TD sort="value">
				<TEXT label="Value" />
			</TD>
		</TH>
		<TR> <!-- Table Rows -->
			<TD>
				<TEXT label="{data.key}" />
			</TD>
			<TD>
				<TEXT label="{data.value}" />
			</TD>
		</TR>
	</TABLE>
</BOX>
```