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
This is one of the first languages that supported OpenOffice and LibreOffice API communication through macro scripts. The majority of documentation sources are Basic specific and this is by no means something inexplicable. OpenOffice and LibreOffice suites include a Basic IDE for editing and debugging macros.  