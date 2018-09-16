# [ALLOW] blocks


ALLOW will allow you to enable and disbale fields and pages in certain conditions. For example, when you use MyData to create items for an RPG you may want to set who can equip a certain item if it were a sword or an armor, but on an consumable item these settings are useless. With [ALLOW] blocks it's therefore possible to disable these fields.
This feature is solely put in for you own organisation, since neither the save feature nor the exporters will take notice of this.


Please note that the supported expressions in MyData are very very minimal, and there is no support for OR AND XOR and those kinds of operators and there is also no calculation. 

There are basically two types of expressions ALLOW supports

~~~
[ALLOW:myfield]
myfield_a
myfield_b
PAGE:MyPage_a
~~~

This will allow the fields in this allow block if myfield contains a value, or in case it's a boolean(bool) the boolean is set to true.
Also note the "PAGE:" prefix which will block or allow an entire page if myfield contains or doesn't contain a value.
When you type [ALLOW:!myfield] then the fields in the block will only be allowed when "myfield" does not contain any value or in case of a boolean the value if FALSE.



Another thins Allow can do
~~~
[ALLOW:gender = female]
PAGE:Girl_Stuff
!PAGE:Boy_Stuff
~~~
Now the allow will only work if the field "gender" contains value "female". Please note the usage of space *IS REQUIRED*!!!

Also mind the "!" prefix at PAGE:Boy_Stuff. The ! prefix will disable the Boy_Stuff page if gender is female and enable it when it contains any other value.


Of course, this should have the same effect:
~~~
[ALLOW:gender != female]
!PAGE:Girl_Stuff
PAGE:Boy_Stuff
~~~



Now a nice thing to know is that MyData also supports collections:
~~~
[ALLOW:number {} 2,4,6,8,10,12,14,16,18,20]
!PAGE:Odd
PAGE:Even
~~~
Now if the number is any of the noted numbers page "Even" will be enabled and "Odd" won't be.




Notice:
One thing to watch out for... It is technically possible to make multiple allow references to the same page, however always keep in mind that this can confuse MyData which can result into funny things.
Be aware of that!


