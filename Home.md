# Welcome to Java Normalizer!

***

## What does this program do? 
This program transforms a Java Source code into a standardised form. For example :- 
`class test`
`{`
`void main()`
`{`
`int a = 2;`
`System.out.println(a);`
`}`
`}`
GETS TRANSFORMED TO:-

`class c0`
`{`
`void c0_m0()`
`{`
`int c0_m0_v0 = 2;`
`System.out.println(c0_m0_v0);`
`}`
`}`

I think this might give you an idea. 

***

## How to use?
### Prerequisites
* JDK 11 (Oracle or OpenJDK)
Warning:- Using a lower version JDK will result in version mismatch errors. 

### Using standalone jar file 
Use  the Normalizer0_1_1.jar available in resources folder available in develop branch of this repository. You can use directly from the terminal, console, command prompt. Type in **java -jar Normalizer0_1_1.jar** which will open a short wiki explaining the various attributes and flags which can be used with this jar. This has not been discussed here. 

### Embedding in your source
Import the Normalizer jar file into your project and use the command `import cosinesim.*;` at the top of your code along with other import statements. Input code should be in the String data type and in UTF-8 format. It is very important that the UTF-8 compatibility is maintained or the process might fail. 
 
              `String out = Structuring.str2ret(inp);`
out = Output code in string. 
inp = Input code in String. 

***
# Issues
This is a beta software and you will encounter many bugs or issues with it. Please report it on this repo and I will be glad to sort that out. 

***

Project by Shivang. (sng.shivang[at]gmail.com)
Under- Dr. Balwinder Sodhi 
Indian Institute of Technology, Ropar, PB India