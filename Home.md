Welcome to the NestedAssociationResearch wiki!

Some association can be created by nested codes, but some have to use adder or setter.

This research is to find why the system does this.

##Probably:
#### 1. fetch="join";      
> 6/14 mocking data in AccountTest.cfc to test the function getAccountContentAccessesSmartListTest()

In AccountContentAccess.cfc 
```
property name="orderItem" cfc="OrderItem" fieldtype="many-to-one" fkcolumn="orderItemID" fetch="join";
```


##Appendix: In these circumstances, nested structure works well
* AccountContentAccess.cfc when mocking data
```
property name="accessContents" singularname="accessContent" cfc="Content" type="array" fieldtype="many-to-many" linktable="SwAccountContentAccessContent" fkcolumn="accountContentAccessID" inversejoincolumn="contentID"; // USE: contents
```