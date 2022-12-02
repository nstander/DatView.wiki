# Common Filters

The generally available filters which act on fields are:


* **Between** which keeps all frames with a value greater than or equal to the min and less than the max for the field
* **Less Than** which keeps all frames with a value less than the provided max
* **Greater than equal to** which keeps all frames with a value greater than or equal to the
provided minimum
* **In** which is only available for categorical fields and ensures that the value is in the set of
allowed values. For example, you could say the centering of the unit cell has to be in the set of "C,P" and any other values such as A,B,I,F,H, and R would be excluded.


There are also combination filters that control the boolean operator for combining filters. Combination filters have "child" filters in the filter tree where the operator determines how all child nodes are combined. The default top level "AND" filter means the selection must meet all filters. The available combination filters are "AND" and "OR".

# Comparison Mode Filters

Some filters are unique to comparison mode because they act on files produced by datcompare.py which contain sets of equivalent frames. These filters are:

* **Min** which keeps the item from the set of equivalent items that has the minimum value for the particular field. Note that if the minimum occurs multiple times then the first time it occurs is kept.
* **Max** which keeps the item from the set of equivalent items that has the maximum value for the particular field. Note that if the maximum occurs multiple times then the first time it occurs is kept.
* **All Same** which keeps all items in the set of equivalent items if all have the same value
* **Any Different** which keeps all items in the set of equivalent items if at least one is
different. Note that the NULL value of -1 is technically different than a non-null value. This means if you select any frames where the diffraction resolution limit changed, you'll get the patterns where the diffraction resolution limit changed AND the patterns where only some were indexed.
* **All Between** which keeps all items in each set of equivalent items if they are all within range
* **Any Between** which keeps all items in a set of equivalent items if at least one is within range.

# XML Filter File Format

Filters can be saved to xml format and reloaded. The save option is available from the File menu and from the Configuration panel Filters section. Loading is available as a command line switch and from the Configuration Panel filters section. An example xml file is:

```
<filters>
  <and active="True">
    <lessthan active="True" min="12.7206762534" max="13.0891177614" field="a"/>
    <greaterequal active="True" min="22.3246451613" max="22.9852903226" field="b"/>
    <between active="False" min="29.0491905212" max="32.8694400787" field="c"/>
    <between active="False" min="88.005279541" max="91.9954376221" field="alpha"/>
    <between active="True" min="88.0299301147" max="92.0006790161" field="beta"/>
    <between active="False" min="88.0265274048" max="91.9100875854" field="gamma"/>
    <inset active="True" set="1,3" field="multi"/>
    <inset active="True" set="P" field="cent"/>
    <inset active="True" set="PSII_S,PSII_V" field="sample"/>
  </and>
</filters>
```

The "active" attribute of a filter is equivalent to the check box in the GUI. Filters are never deleted, only inactivated. This design decision ensures that the filter corresponding to a particular plot is on or off but never gets deleted prematurely.