## Option.cfc & Sku.cfc

####Problem: No matter from which side we create associations , someOption.getSkus() returns empty. Didn't write in! But someSku.getOptions() works well.

They are many-to-many from both sides.

But, there is bi-directory helper methods addSku() function from Option.cfc side
```
    public void function addSku(required any sku) {
		arguments.sku.addOption( this );
	}
	public void function removeSku(required any sku) {
		arguments.sku.removeOption( this );
	}
```
However, no addOptions() function from SKU.cfc side. The function purpose should be as follows that Ryan helped me write it on 6/28. The reason we don't add it in actual file is this many-to-many associates too many Options and Skus, which will be big quantity returns in real data. So, we add these codes in the test function, which very few data related, which is fine.
```
       // Options (many-to-many - owner)
	public void function addOption(required any option) {
		if(arguments.option.isNew() or !hasOption(arguments.option)) {
			arrayAppend(variables.options, arguments.option);
		}
		if(isNew() or !arguments.option.hasSku( this )) {
			arrayAppend(arguments.option.getSkus(), this);
		}
	}
	public void function removeOption(required any option) {
		var thisIndex = arrayFind(variables.options, arguments.option);
		if(thisIndex > 0) {
			arrayDeleteAt(variables.options, thisIndex);
		}
		var thatIndex = arrayFind(arguments.option.getSkus(), this);
		if(thatIndex > 0) {
			arrayDeleteAt(arguments.option.getSkus(), thatIndex);
		}
	}

```
Now the problem solved. getOptionGroupsTest() does his work happily.



## SKU.cfc & STOCK.cfc
Sames things here

```
//in Sku.cfc
property name="stocks" singularname="stock" fieldtype="one-to-many" fkcolumn="skuID" cfc="Stock" inverse="true" hb_cascadeCalculate="true" cascade="all-delete-orphan";
//in Stock.cfc
property name="sku" fieldtype="many-to-one" fkcolumn="skuID" cfc="Sku" hb_cascadeCalculate="true";
```