Welcome to the NestedAssociationResearch wiki!

Some association can be created by nested codes, but some have to use adder or setter.

This research is to find why the system does this.

##Probably:
#### 1. fetch="join";      
> 6/14 mocking data in AccountTest.cfc in the function getAccountContentAccessesSmartListTest(). The OrderItem entity and Order entity got the problem. 

In OrderItem.cfc, the property is like this:
```
property name="order" hb_populateEnabled="false" cfc="Order" fieldtype="many-to-one" fkcolumn="orderID" hb_cascadeCalculate="true" fetch="join";
```
In AccountContentAccess.cfc , the property orderItem is like this
```
property name="orderItem" cfc="OrderItem" fieldtype="many-to-one" fkcolumn="orderItemID" fetch="join";
```


##Appendix: In these circumstances, nested structure works well
* AccountContentAccess.cfc when mocking data
```
property name="accessContents" singularname="accessContent" cfc="Content" type="array" fieldtype="many-to-many" linktable="SwAccountContentAccessContent" fkcolumn="accountContentAccessID" inversejoincolumn="contentID"; // USE: contents
```