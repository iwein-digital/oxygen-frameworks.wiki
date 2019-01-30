The Framework offers several function that allow the user to compose XML text more efficiently. In this page you can find a brief description of all functions.

# Main Tabs

Most function are divided into different categories, that correspond with one of the five main tabs: "Insert Tags", "Attributes", "Abbreviation", "Full Words", "Special Characters".

![alt text](img/main_tabs.png)

Each of these categories groups together a set of related functions:

**[Insert Tags](#insert-tags)** = Most functions that insert XML elements and some other general content objects (except abbreviations, see below).

**[Attributes](#attributes)** = Functions that change or add attributes.

**[Abbreviation](#abbreviation)** = Abbreviations are XML elements, but they have their own tab.

**[Full Words](#full-words)** = Functions that insert commonly occuring words with abbreviations or other phenomena that need a specific encoding.

**[Special Characters](#sp-char)** = Functions that add a single special character (not XML elements)

Below there is a detailed description of each of these.

There is also special reduced tab with very common commands (abbr, regularize, new-word) and two special actions: delete current word and delete current tag. These can be found with the following symbols:

![alt text](img/delete-word-tag.png)

The first of these symbols deletes (delete current word) the current \<w> element, even if standing in one of its decendants. So, if you are in an \<am> inside a \<choice> inside a \<w>, this button will delete that \<w> element and all its descendants.

The second of these symbols (unwrap), deletes the current tag, but leaves the element content intact. So, for example, if you are inside a \<hi> element and press this button, the \<hi> tag will disappear, but the text will remain:

	Before: <w><hi>U</hi>nd</w>    After: <w>Und</w>

<a name="insert-tags"></a>
# Insert Tags 

### Regularize (+ First Section x=>y)

Shortcut: Shift + Cmd + R / Shift + Ctrl + R

This is the main function to encode regularizations, adding content inside an \<orig> and a \<reg> elements within a \<choice> element. The function works in two different ways, depending if some text is selected or not. If no text is selected, all the elements are added empty and need to be manually completed by the user. If some text is selected, it will be used as content for the \<orig> element. 

As the program has been designed for Middle High German texts, the most common regularization is u-v and i-j. For that reason, if one of those letters is selected, the function automatically assings the selected letter to \<orig> and the corresponding regularization to \<reg>. For example, if an "u" is selected, the final result is:

	<choice><orig>u</orig><reg>v</reg></choice>

If a j is selected, the final result is:

	<choice><orig>j</orig><reg>i</reg></choice>

This is the "smart" and fast way to create abbreviations for i/j and u/v, however, it is also possible to insert them using the four explicit options: u=v, v=>u, i=>j, j=>i. These options insert the first character within the \<orig> element and the second in the \<reg> element. So, for example, the u=>v option creates the following code:

	<choice><orig>u</orig><reg>v</reg></choice>

### Add, Del, Subst, Damage 

To understand how to use the elements in this section, consult the Guidelines.

**Add** inserts an \<add> element. A dialogue-box requires to include the attribute @place, which indicates the place the content has been added. If the @place= "above", the content will be represented as superindex.

**Del** inserts a \<del> element. The content of the element is represented with a strike through. This does not mean that the text has been deleted using this method in the source. It could be underlines, or erased, but the representation in the framework will always be strikethrough, in order to easily identify the element and avoid confusion with other visualizations.

**Subst** Inserts the combination of \<subst>\<del>content\</del>\<add>content\</add>\</subst>. It's used when an addition is clearly used to replace a deletion. If text is selected when using this function, that content will be added inside the \<del>. If not, then the space inside the element will be left to complete by the user. The element \<add> is always added without content and needs to be inserted by the user. A combobox will ask for the relevant attributes for the \<del> (@rendition) and the \<add> (@rendition or @placeRef) elements. If \<del> has @rendition="hc:Adapted", the same will be automatically added to \<add>. In all other values of @rendition for \<del>, a combobox will ask the user for the value of the attribute @hei:placeRef, which indicates where the addition has taken place. 

**Damage** inserts a \<damage> element.

### Pb, Cb

Insert \<pb> (page break) or \<cb> (column break) element. The dialogue-box will ask for the value of the attribute @n, which is the corresponding folio/column number. For \<pb> the format 1r/1v is expected. For \<cb>, the format 1r-a/1r-b/1r-c is expected.

If you want to know the previous folio number, the best way is to place the mouse cursor over a \<lb>. 

### Decoration, Initial, Rubric

These commands insert elements related to highlighting of text through font color and font style.

**Decoration(red)** inserts a \<hi> element with the attribute **@rend="decoration color:red"**. If the color of the decoration is not red, you should change it to "decoration color:xxxx". However, most decorations are red. The decoration is a stroke of color ink on one or more letters used to highlight them (not to indicate their deletion!) Example decoration can be found in the first letter of every line [Cgm 714](https://digi.ub.uni-heidelberg.de/diglit_protected/bsb_cgm714_foll147-161/0002/image)

**Initial** inserts a \<hi> element with the attribute **@rend="initial"**. A dialogue-box ask for the color of the initial, which is added to the content of the @rend attribute as "color:xxxx". The options are "red", "blue" and "gold".

**Rubric** inserts a \<hi> element with the attribute @rend="color:red". This is shared with the decoration and initials, but without any additions means that the text is written in a normal size and style, but with red colored ink.

### Lb

Inserts a \<lb> element. A dialogue box asks for the value of the attribute @n, which must have a numerical value. A value is suggested on the box, which corresponds to the value of the @n attribute of the previous \<lb> plus one. This makes their inclusion easier, and helps to check if the intended value is correct, but you should always double check, because in some cases the suggested value might not be correct.

### Metamark, Note, Pc

Metamark inserts a \<metamark> element.

Note inserts a \<note> element.

Pc inserts a \<pc> element, with the attribute @type = "ms".

### Comment

Inserts a comment with <!---     ---->. This is not an xml element, but a comment that will normally not be read when parsing the file. It's a comment meant for future human readers, particularly the correctors of the file.

### New Stanza, New Verse

New Stanza inserts a \<lg> element with two verses (\<l>), each of them including a \<lb> and five \<w>. This will always be added after the current \<lg>, even in standing in one of its descendants.

New Verse includes a \<l> element including a \<lb> and five \<w>. This will always be added after the current \<l>, even in standing in one of its descendants.

### New Word

Inserts a new \<w> element. If standing on a \<l> element, the \<w> element is inserted in the current space within the \<l>. If standing in any line-level element (\<w>, \<pc>, \<metamark>) it is inserted after the current element. If standing in an element whose ancestor is a \<w> element (\<hi>, \<am>, \<reg>, etc.) the new \<w> is inserted after that ancestor \<w>.

<a name="attributes"></a>
# Attributes

### Verse and Line Number

Verse Number inserts the attribute @n in the current \<l> element (if standing on a \<l>) or in the ancestor \<l> (if not standing on a <l>). The number must be inserted using a dialogue box.

Line Number inserts the attribute @n in the current \<lb> (if standing on a \<lb>) or in the preceding \<lb> (if not standing on a \<lb>). The number must be inserted using a dialogue box. A value is suggested in the dialogue box, which corresponds to the value of the @n attribute of the previous \<lb> plus one. This makes their inclusion easier, and helps to check if the intended value is correct, but you should always double check, because in some cases the suggested value might not be correct.

### Indent

Inserts the attribute @rend= "indent" at the self-or-ancestor \<l> element.

### Join

Adds the attribute @join to the current element. This attribute indicates that two tokens (\<w>, \<pc>, etc.) are not divided by whitespace in the source. The dialogue box asks if the value of the attribute should be "right", "left" or "both". This value indicates where the token is connected to another one. For that reason, if two tokens are connected, the first one will have the attribute @join= "right", the second one @join= "left". "both" means, that the token is connected on both sides. 

When adding this attribute on one element, the function automatically adds the corresponding attribute in the element for the connected token (if possible). So, if you add @join= "right" to one \<w> element, the following \<w> or \<pc> will get the attribute @join= "left". If you add @join= "left", the previous token will get the attribute @join= "right" If you add the attribute @join= "both", the token the previous token get the attribute @join= "right" and the following token the attribute @join= "left". If there is no corresponding sibling element, then the attribute is only added in the current element.


### Broken-word
Adds the attribute @part to the current element. This attribute indicates that two \<w> elements are divided by some other element (\<pc>, \<lb>, etc.), but should be considered as only one token. The dialogue box asks if the value of the attribute should be "I" (for initial) or "F" (for final). The first part of the token will have the attribute @part= "I", the second one @part= "F".

When adding this attribute on one element, the function automatically adds the corresponding attribute in the element for the other part of the word (if possible). So, if you add @part= "I" to one \<w> element, the following \<w> will get the attribute @part= "F". If you add @part= "F", the previous \<w> will get the attribute @part= "I". If there is no corresponding sibling \<w> element, then the attribute is only added in the current element.

<a name="abbreviation"></a>
# Abbreviation

## Abbr (Shift + Cmd + A / Shift + Ctrl + A)

Inserts the whole code for a complete abbreviation with expansion:

	<choice><am></am><ex></ex></choice>

The content is inserted through a dialogue box which asks in turn:
1. The base letter. On which letter is the abbreviation sign located.
2. The abbreviation sign, with suggestions.
3. The expansion (should include the base letter and the expanded abbreviation)

If a letter is selected prior to activating the function, that letter is suggested as the base letter in the first dialogue box.

<a name="full-words"></a>
# Full words

Insert the encoding for commonly occurring full words. The options are:

1.This is the encoding for vn̄, which regularizes the first *v* to *u* and expands the abbreviation on the *n*:

	<choice><orig>v</orig><reg>u</reg></choice><choice><am>n̄</am><ex>nd</ex></choice>


<a name="sp-char"></a>
# Special Characters

These options insert one or more characters, without any tags. 








