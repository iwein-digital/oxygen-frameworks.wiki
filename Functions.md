The Framework offers several function that allow the user to compose XML text more efficiently. In this page you can find a brief description of all functions.

# Main Tabs

Most function are divided into different categories, that correspond with one of the five main tabs: "Insert Tags", "Attributes", "Abbreviation", "Full Words", "Special Characters".

![alt text](img/main_tabs.png)

Each of these categories groups together a set of related functions:

**Insert Tags** = Most functions that insert XML elements and some other general content objects (except abbreviations, see below).

**Attributes** = Functions that change or add attributes.

**Abbreviation** = Abbreviations are XML elements, but they have their own tab.

**Full Words** = Functions that insert commonly occuring words with abbreviations or other phenomena that need a specific encoding.

**Special Characters** = Functions that add a single special character (not XML elements)

## Insert Tags

### Regularize

Shortcut: Shift + Cmd + R / Shift + Ctrl + R

This is the main function to encode regularizations, adding content inside an <orig> and a <reg> elements within a <choice> element. The function works in two different ways, depending if some text is selected or not. If no text is selected, all the elements are added empty and need to be manually completed by the user. If some text is selected, it will be used as content for the <orig> element. 

As the program has been designed for Middle High German texts, the most common regularization is u-v and i-j. For that reason, if one of those letters is selected, the function automatically assings the selected letter to <orig> and the corresponding regularization to <reg>. For example, if an "u" is selected, the final result is:

	<choice><orig>u</orig><reg>v</reg></choice>

A more 



