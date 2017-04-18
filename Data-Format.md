# Data Format

## data/data.js File

The data.js file is the current (and most simple) way to keep the data. It only contains one JavaScript array, which can be empty (but of course, that would be pointless):

`var data = [];`

The array must be named `data` (unless you want to modify the DataHandler instanciation in the `init()` method).

## Template objects

The array mentioned above contains the Template objects, which must look like this...

`{`  
    `category : "A category for sorting the data", `  
    `template : "The name of the template", `  
    `content : "The content of the template, see below",`  
    `shortcut : "A short identifier for quickly looking this template up"`  
`}`  

## The content

The content is basically text with the following specifics...

* A line break must be written as `\n` or `\r\n`. When in doubt, use the later one.
* `«currentyear»` will be automatically replaced with the full year, e.g. 2017. Currently, this is the only automatically replaced variable
* `«some Identifier»` will lead to an input being offered on the left side, where the user can enter a value that will replace this. The name ("_some Identifier_" here) is completely arbitrary, use whatever fits your needs. Only one input will be offered if the same identifier name is used more than once (all occurrences will be replaced when the user inputs something)
* `«textarea:some Identifier»` is basically the same as above, only with the user being offered a textarea for multi-line strings instead of a single line
* `«boolean:some Identifier:This text will be inserted»` will offer the user a checkbox. If the checkbox is checked, the text after the 2nd ':' (here "_This text will be inserted_") will be inserted into the text, otherwise nothing will be inserted.

## Duplicate Variable identifiers

A variable identifier can be used multiple times:

* In the case of automatically replaced variables, like `«currentyear»`, this is obviously not a problem.
* If a normal (`«some Identifier»`) identifier is used twice (or more often), only one input will be generated and the value entered there will be used for all occurrences of the variable
* Same is true for a textarea variable (`«textarea:some Identifier»`)
* boolean variables even support multiple values, for example using `«boolean:some Identifier:This text will be inserted»` and `«boolean:some Identifier:Some other text will be inserted»` in the same template will lead to only one checkbox (with the label "some Identifier") being created and the texts "This text will be inserted" as well as "Some other text will be inserted" being inserted into the text if it is checked
* Using an identifier twice in different types of variables, for example `«some Identifier»` and `«textarea:some Identifier»` in the same template, will lead to strange errors, so don't do that, please.

