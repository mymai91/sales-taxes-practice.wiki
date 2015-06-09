# Comments on your code

##1. Avoid misspelled words in comments and names.

`EXTEMP -> EXEMPT` - if you use ruby mine there will be a warning so that you can fix it.

##2. Checking an item in existing array:

Instead of doing complicated thing:

```
product = item[:product].split(' ')
combine_product = (EXEMPT_PRODUCT + product)
filter_product = combine_product.uniq
combine_product.length != filter_product.length
```

There is a `include?` build-in method of Array class.

```
product = item[:product].split(' ')`
EXEMPT_PRODUCT.include? product
```

##3. Do not create object every time

```
if BillItem.new(item).bill_item?
   item = BillItem.new(item).item
   puts "#{ _quantity(item) }, #{ item[:product] }, #{ _price_with_sales_taxes_item(item) }"
end
```

Create object like this:

```
var bill_item = BillItem.new(item)
if bill_item.validated? # saying this item is validated or not - much clearer
    bill_item.print() # this should be written inside BillItem class - not from outside - ENCAPSULATION
end
```

##4. Don't use a dictionary to store attribute of class:

In class BillItem, you are using @item - a dictionary to store all attributes of the class which is not a good practice.

How to improve?

- Parse the input data in constructor if you want to pass a dictionary to constructor.

- Better: Pass name, quantity, price to constructor

```
def initialize(name, quantity, price)
   ...
end
```

##5. Avoid error-hazard method like this:

```
def _value(key, method)
   !!(@item[key].public_send(method) > 0)
end
```

This is a simple problem, we don't ever need to use `send` or `public_send` in the solution. I'll explain to you tomorrow.

 
*There is another comments but I need My to start step by step before jumping into a problem like this.
First of all, I need My to describe the project by a class diagram like this: http://en.wikipedia.org/wiki/Class_diagram`
