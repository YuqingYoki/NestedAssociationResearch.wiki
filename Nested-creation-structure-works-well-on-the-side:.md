##OptionGroup in Option entity
```
//in Option.cfc, the optionGroup.cfc is defined
property name="optionGroup" cfc="OptionGroup" fieldtype="many-to-one" fkcolumn="optionGroupID";
```

## accessContents (Content) in AccountContentAccess.cfc entity
```
//in AccountContentAccess.cfc, the association is defined:
property name="accessContents" singularname="accessContent" cfc="Content" type="array" fieldtype="many-to-many" linktable="SwAccountContentAccessContent" fkcolumn="accountContentAccessID" inversejoincolumn="contentID"; // USE: contents
```

## Sku in OrderItem.cfc entity
```
//in OrderItem.cfc, the property is defined as
property name="sku" hb_populateEnabled="public" cfc="Sku" fieldtype="many-to-one" fkcolumn="skuID" hb_cascadeCalculate="true" fetch="join";
// in Sku.cfc, the property is defined as
property name="orderItems" singularname="orderItem" fieldtype="one-to-many" fkcolumn="skuID" cfc="OrderItem" inverse="true" lazy="extra";
```
## Associate Options in SKu does not work in ProductTest.cfc in the function getOptionGroupsTest()
> Many-to-many Associations! answers this problem
```
//in sku.cfc, the options property is defined as (Many-to-many):
property name="options" singularname="option" cfc="Option" fieldtype="many-to-many" linktable="SwSkuOption" fkcolumn="skuID" inversejoincolumn="optionID";
```