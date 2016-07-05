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
Cannot associate defaultSku inside the product
```
property name="defaultSku" cfc="Sku" fieldtype="many-to-one" fkcolumn="defaultSkuID" cascade="delete" fetch="join";
```
The only way is to link PRODUCT inside defaultSku(SKU)
e.g. getOptionsByOptionGroupTest() in ProductTest.cfc

##Association created from one side
####1. OrderItem.cfc & Order.cfc
Link ORDER in ORDERITEM entity side does not work (hb_populateEnabled) the difference shows:
```
//in OrderItem.cfc
property name="order" hb_populateEnabled="false" cfc="Order" fieldtype="many-to-one" fkcolumn="orderID" hb_cascadeCalculate="true" fetch="join";

//in Order.cfc
property name="orderItems" hb_populateEnabled="public" singularname="orderItem" cfc="OrderItem" fieldtype="one-to-many" fkcolumn="orderID" cascade="all-delete-orphan" inverse="true";
```
