SLIDER : [FormField](./FormField)

The **&lt;SLIDER/>** creates a user interactable sliding interface for quickly indicating numeric value(s).

#### Restrictions:
- The minimum must be less than the maximum 
- **&lt;SLIDER/>** can only have even divisions of the full range of values
- **&lt;SLIDER/>** always have an initial value, ensure that where employing Slider you expect and account for that
- **&lt;SLIDER/>** divisions should always divide to a whole number given the range, see [fig.a](#fig-a)

## Attributes :: [FormField](./FormField) (inherited attributes)
| Name            | Type   | Default | Description | Req      |
|-----------------|--------|---------|-------------|:--------:|
| minimum   | num       | n/a   | The minimum value the slider goes down to |✔️|
| maximum   | num       | n/a   | The maximum value the slider goes up to |✔️|
| divisions | num       | null  | How many divisions within the min-max range there should be |
| range     | bool      | false | Should the slider allow for a ranged value |

## Examples

###### (*fig. a*)   
```xml
<FML>
    <CENTER>
        <SLIDER id="s1" color="blue" minimum="1" maximum="4" value="2" width="300" divisions="3"/>
        <SLIDER id="s2" color="cyan" minimum="0" maximum="100" value="100" width="300"/>
        <SLIDER id="s3" color="teal" minimum="0" maximum="100" value="20,60" width="300" range="true"/>
    </CENTER>
</FML>

```

###### (*img. a*)
![Slider Example](https://fml.dev/images/docs/slider.png)

![logo](https://pad.fml.dev/images/wiki-show-example.png) [See it in Action](https://pad.fml.dev/#/templates/fmlpad.xml?example=templates/examples/slider-example1.xml)

## Other Widgets You May Find Useful:
- [`SELECT`](./Select)
- [`INPUT`](./Input)
- [`VAR`](./Variable)

