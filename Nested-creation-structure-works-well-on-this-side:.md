##OptionGroup in Option entity
```
//in Option.cfc, the optionGroup.cfc is defined
property name="optionGroup" cfc="OptionGroup" fieldtype="many-to-one" fkcolumn="optionGroupID";
```
Need to test opposite side

## accessContents (Content) in AccountContentAccess.cfc entity
```
//in AccountContentAccess.cfc, the association is defined:
property name="accessContents" singularname="accessContent" cfc="Content" type="array" fieldtype="many-to-many" linktable="SwAccountContentAccessContent" fkcolumn="accountContentAccessID" inversejoincolumn="contentID"; // USE: contents
```
Need to test opposite side

## Sku in OrderItem.cfc entity
```
//in OrderItem.cfc, the property is defined as
property name="sku" hb_populateEnabled="public" cfc="Sku" fieldtype="many-to-one" fkcolumn="skuID" hb_cascadeCalculate="true" fetch="join";
// in Sku.cfc, the property is defined as
property name="orderItems" singularname="orderItem" fieldtype="one-to-many" fkcolumn="skuID" cfc="OrderItem" inverse="true" lazy="extra";
```

## DefaultSku (SKU) in Product.cfc side
sku.product only works when associate defaultSku (SKU) from Product side
```
//In Product.cfc
property name="defaultSku" cfc="Sku" fieldtype="many-to-one" fkcolumn="defaultSkuID" cascade="delete" fetch="join";
//In Sku.cfc
property name="product" cfc="Product" fieldtype="many-to-one" fkcolumn="productID" hb_cascadeCalculate="true";
```

## Associate Options in SKu does not work in ProductTest.cfc in the function getOptionGroupsTest()
> Many-to-many Associations! answers this problem
```
//in sku.cfc, the options property is defined as (Many-to-many):
property name="options" singularname="option" cfc="Option" fieldtype="many-to-many" linktable="SwSkuOption" fkcolumn="skuID" inversejoincolumn="optionID";
```

## SKu associated from EventRegistation side
Only works on EventRegistration side nested.
```
//In sku.cfc
property name="eventRegistrations" singularname="eventRegistration" fieldtype="one-to-many" fkcolumn="skuID" cfc="EventRegistration" inverse="true" cascade="all-delete-orphan" lazy="extra";
//in EventRegistration.cfc
property name="sku" cfc="Sku" fieldtype="many-to-one" fkcolumn="skuID";
```

## Brand.cfc associated from Product.cfc works well, but the opposite does not work
```
//In Product.cfc
property name="brand" cfc="Brand" fieldtype="many-to-one" fkcolumn="brandID" hb_optionsNullRBKey="define.none" fetch="join";
//In Brand.cfc
property name="products" singularname="product" cfc="Product" type="array" fieldtype="one-to-many" fkcolumn="brandID" inverse="true";
```
