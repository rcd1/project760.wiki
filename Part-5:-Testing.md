# Step 1. Module
Implement a module in your system using the C programming language.
The module should contain at least 4 functions. 
## Module Implemented: `BookCopy`
This is a small module that will support the `Catalog & Inventory` and `Circulation` Components!
[View the buggy code!](https://github.com/rcd1/project760/blob/main/buggy_bookcopy.c)
> Let the record state that these errors were the most annoying thing to format... I learned about `pre` html tags from the lab I teach! (Supposedly for preformatted, but github markdown can only do so much...
# Step 2. Splint 
Use the splint tool to identify the vulnerabilities in your code. You must explain each vulnerability.
[The txt file~](https://github.com/rcd1/project760/blob/main/errors.txt)
| Vulnerability | Explanation |
| --- | --- |
| <pre> bookcopy.c: (in function createBookCopy)<br/>bookcopy.c:37:9:<br/>Arrow access from possibly null pointer copy: copy->copyId <br/>A possibly null pointer is dereferenced.  <br/>Value is either the result of a function which may return null <br/>(in which case, code should check it is not null), <br/>or a global, parameter or structure field <br/>declared with the null qualifier. <br/>(Use -nullderef to inhibit warning)<br/>bookcopy.c:35:22: Storage copy may<br/>become null </pre> | We implement a nullcheck and annotate the function so that it can return null.|
| <pre>bookcopy.c: (in function destroyBookCopy)<br/>bookcopy.c:44:10: Implicitly temp storage copy passed as only param:<br/>free (copy)<br/>Temp storage (associated with a formal parameter) is transferred to a<br/>non-temporary reference. The storage may be released or new aliases created.<br/>(Use -temptrans to inhibit warning)</pre>| Added a splint annotation so that ownership is correctly transferred /*only*/ |
|<pre>bookcopy.c:23:5: Function exported but not used outside bookcopy:<br/>isAvailable<br/>A declaration is exported,but not used outside this module. Declaration can<br/>use static qualifier. (Use -exportlocal to inhibit warning)<br/>bookcopy.c:49:1: Definition of isAvailable | I want this function to be used in other modules, so I won't add the static modifier to get rid of this vulnerability. It's just upset the other modules aren't implemented... |

# Step 3. Fix your code such that it avoids the vulnerabilities.
[View the not buggy code!](https://github.com/rcd1/project760/blob/main/bookcopy.c)
