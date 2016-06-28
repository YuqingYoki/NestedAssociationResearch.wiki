## Option.cfc & Sku.cfc

####Problem: No matter we create associations from which side, someOption.getSkus() returns empty. Didn't write in! But someSku.getOptions() works well.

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
However, no addOptions() function from SKU.cfc side. So Ryan helped me write it on 6/28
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