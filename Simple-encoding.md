# Simple encoding

Write an encoding application. The application will remove all spaces from an English text and will print all characters into a square or a rectangle


For example, the sentence "Try not to become a man of success, but rather try to become a man of value." is 58 characters long after cleaning spaces and punctuation, so it is written into a square with 8 rows and 8 columns. 

````
trynotto
becomeam
anofsucc
essbutra
thertryt
obecomea
manofval
ue
````

The coded message is obtained by reading down the columns going left to right. For example, the message above is coded as:

````
tbaetomu renshbae ycoseen nofbrco omsutof teutrmv tacryea omcatal 
````

More examples:

````
What's up dock? -> wso huc apk td 
Over the edge -> otd vhg eee re 
william hill -> wii ial lml lh
````

*Tips*

To round up a number:

```` Java
int result = (int)Math.ceil(8.2); // 9
````
