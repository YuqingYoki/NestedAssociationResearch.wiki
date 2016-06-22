Welcome to the NestedAssociationResearch wiki!

Some association can be created by nested codes, but some have to use adder or setter.

This research is to find why the system does this.

##Probably:
#### 1. OrderItem & Order     
> 6/14 mocking data in AccountTest.cfc in the function getAccountContentAccessesSmartListTest(). The OrderItem entity and Order entity got the problem. 

In OrderItem.cfc, the property is like this:
```
property name="order" hb_populateEnabled="false" cfc="Order" fieldtype="many-to-one" fkcolumn="orderID" hb_cascadeCalculate="true" fetch="join";
```
In Order.cfc, the orderItems propertiy is defined as:
```
property name="orderItems" hb_populateEnabled="public" singularname="orderItem" cfc="OrderItem" fieldtype="one-to-many" fkcolumn="orderID" cascade="all-delete-orphan" inverse="true";
```
#### 2. Integration & AccountAuthentication
> in getActiveAccountAuthentications_ExistedAuthz_Test(), the getIntegration() only works when integration is created before accountAuthentication entity is created.


AccountAuthentication.cfc defines the property integration like this:
```
property name="integration" cfc="Integration" fieldtype="many-to-one" fkcolumn="integrationID" hb_optionsNullRBKey="define.select";
```
From Integration side, no association with AccountAuthentication defined

#### 3. Product.cfc & Sku.cfc
Cannot create defaultSku inside product
```
property name="defaultSku" cfc="Sku" fieldtype="many-to-one" fkcolumn="defaultSkuID" cascade="delete" fetch="join";
```

##Association created from one side
####1. OrderItem.cfc & Order.cfc
Link ORDER in ORDERITEM entity side does not work, the difference shows:
```
//in OrderItem.cfc
property name="order" hb_populateEnabled="false" cfc="Order" fieldtype="many-to-one" fkcolumn="orderID" hb_cascadeCalculate="true" fetch="join";

//in Order.cfc
property name="orderItems" hb_populateEnabled="public" singularname="orderItem" cfc="OrderItem" fieldtype="one-to-many" fkcolumn="orderID" cascade="all-delete-orphan" inverse="true";
```
##Appendix: In these circumstances, nested structure works well
#### AccountContentAccess.cfc when mocking data
```
property name="accessContents" singularname="accessContent" cfc="Content" type="array" fieldtype="many-to-many" linktable="SwAccountContentAccessContent" fkcolumn="accountContentAccessID" inversejoincolumn="contentID"; // USE: contents
```

#### Sku can be created in OrderItem entity in nest way
```
//in OrderItem.cfc, the property is defined as
property name="sku" hb_populateEnabled="public" cfc="Sku" fieldtype="many-to-one" fkcolumn="skuID" hb_cascadeCalculate="true" fetch="join";
// in Sku.cfc, the property is defined as
property name="orderItems" singularname="orderItem" fieldtype="one-to-many" fkcolumn="skuID" cfc="OrderItem" inverse="true" lazy="extra";
```
