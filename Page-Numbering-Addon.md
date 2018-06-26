During this project, among other extensions, we created an addon to simplify the process of page numbering in LIbreOffice and OpenOffice. With the term addon, we refer to an extension that includes a Graphic User Interface end. 

## Motivation
A reasonable question would be why such an addon is needed, considering the fact that LibreOffice has already implemented a superset of other editor's functionallity, including page numberung.


In order to add simple page numbering to a document in LibreOffice, you have to understand the whole page styling mechanism, when footers are enabled and for how many pages dows a page style range extend. In addition to this, a whole and complete understanding of page breaks and page offsets is required in order to achieve something seemingly straightforward, numbering that starts from a following of the first page with counting initiating from a greater than "1" value. 
## Introduction
At this point we should take a look at the final dialog, and consider the functionality that must be included in our extension:

![Dialog](https://i.imgur.com/mKqsgTs.png)   

Aformentioned properties and functionality is shown above, while maintaining a simple user interface.

## Implementation
During the first period of our GSOC project, we decided to implement this addon in two languages, LO Basic and Python. We should now justify this choice. 
### LO Basic
This is one of the first languages that supported OpenOffice and LibreOffice API communication through macro scripts. The majority of documentation sources are Basic specific and this is by no means something inexplicable. OpenOffice and LibreOffice suites include a Basic IDE for editing and debugging macros. Additionally, LibreOffice eases the distribution of such basic macros, giving the option to either attach macros to specific documents or install them globally to the suite.

However, the main advnantage of Basic macros that leads to their populatrity over other implementations is the fact that the whole API is manipulated with an abstract model. When other languages use interfaces that have to be implemented in order to use API methods, Basic macros have services that directly include all of those methods. Moreover, accessing open intances of LibreOffice is straightforward comparing to other languages that have to develop complex code in order to acquire a remote component context.
### Python and others
While Basic macros are easier to construct, this level of abstraction comes with some disadvantages a programmer has to take into account while deciding the final implementation language. Basic is by no means a full featured language. Scaling a Basic macro can be difficult and debugging is not as simple as in other modern languages.
 
Basic was firstly introduced to support inter-compatibility across OpenOffice and Microsoft Office macro scripts attached to documents. This means that VBA coding principles characteriuze Basic macros. 

Using Basic leads to many "reinventing-the-wheel" situations. Sorting algorithms, optimized dictionaries and other structs have to be written from scratch, sacrificing performance and stability of large scale LibreOffice extensions. 
In addition to these, Basic coding standards do not appeal to new programmers. This means that documentation is fairly old and supported only by those people that managed to get familiar with Basic's standards. Trying to get help for a Basic implementation clearly reveals the aformentioned drawback. At this point we should mention that there is a great amount of people willing to help with macro coding mainly at the following forums:
* [OpenOffice Forum](https://forum.openoffice.org/en/forum/)      
* [Ask LibreOffice](https://ask.libreoffice.org/en/questions/)     

Taking into consideration all of the following points, we decided to prototype our addons using Basic macro scripting and then port the implementation to Python for the finalized version.