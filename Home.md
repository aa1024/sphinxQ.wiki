### Welcome to the sphinxQ wiki!

## Tags

Here are some tags that can be used in the code as comments and it will be automatically parsed and included in the documents.

### @name

Title of the documented page that will be displayed as a link on the main index page.

    /# @name sample Sample functions to demonstrate the usage of tags for document generation

### @package

Logical group name, it can be used to with multiple files (`@name`). This will be used for grouping the various @name under the same `@package` name on the index page.

    /# @name sample Sample functions to demonstrate the usage of tags for document generation
    /# @package example

### @desc

Explanation of the function, package, parameters etc. it will be used as paragraph when the documents are generated. Any comment without any tag will also be considered as `@desc`.
    
    /# @desc  Stores the trades
or

    /# Stores the trades


@function

Name of the function displayed as document section title. The rest of the content will be displayed as a paragraph. 

    /# @function foo A sample function to generate 
    /#. an inline table for input parameter dictionary


@code

Literal code block to be displayed on the generated documents.

    /# @code show dict





