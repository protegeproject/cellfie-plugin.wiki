This tutorial will give you a quick introduction of Cellfie plugin. We are going to guide you step-by-step through the process of building an ontology from an Excel workbook about grocery items.

In this short tutorial you will:
* learn on how to work with the plugin UI,
* understand some basic [MappingMaster](https://github.com/protegeproject/mapping-master/wiki/MappingMasterDSL) syntax and directives to create the transformation rules,
* generate the OWL axioms from the Excel spreadsheet and import them into an OWL ontology.

The estimated completion time: **30-45 minutes**.

## Setup and Installation

Cellfie is part of Protégé 5.0 distribution so no installation is required. However, you might need to upgrade its version through the Protégé plugin auto-update, or by checking it manually at **File > Check for plugins...**.

There are three files to download:
- [Grocery ontology](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.owl) -- alternative URL: https://git.io/vPhdf,
- [Excel workbook](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.xlsx) -- alternative URL: https://git.io/vPhdP
- (optional) [Transformation rules](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.json) -- alternative URL: https://git.io/vPjcs

(You might need to use "Save Link As..." in your browser if the download doesn't happen immediately)

The ontology file contains a baseline for the grocery items model, the Excel file contains our dataset and the rule file contains all the transformation rules used in this tutorial. Feel free to review those files before continuing.

## STEP 1 - Starting Cellfie

Open the grocery ontology using Protégé and make sure it is currently the active ontology.

Select **Tools > Create axioms from Excel workbook...** to open the Cellfie window. Load the Excel file in the prompted dialog and Cellfie will appear with the content of the Excel file.

<img src="https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/cellfie-2.1.0-ui.png" width="800">

Working with Cellfie is about creating the _Transformation Rules_ that define the mapping between the cell values and the OWL axiom structure. The following steps will show you how to create these rules for different types of OWL axiom. 

## STEP 2 - Creating Class Declaration Axiom

We are going to create a simple class declaration axiom from the **Grocery Items** sheet. In particular, we are going to declare each cell in column A as an OWL class.

To create a new transformation rule, select the **Add** button and fill out all the parameters as below:
* Sheet name: `Grocery Item`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `+`

The parameters above renders a cell range selection in the "Grocery Item" sheet from A2 to A14. Notice the selection wildcard plus '+' at the "End row" parameter. This wildcard tells Cellfie to use the row up until the last index. It works similarly for the "End column" parameter, i.e., it tells Cellfie to use the column up until the last index.

> **Observe**: Starting from version 2.1.0, you can use the interactive mode to fill out the input parameters by clicking-and-dragging to make a cell range selection in the Workbook view.

Type the expression below inside the "Rule" text area and select **OK** to save it.
```
Class: @A*
```
> **Observe**: The `@A*` is called the cell reference notation. The notation is composed of 3 elements: `@` + `column-name` + `row-number`. The asterisks `*` will follow the values in the column or row parameters, depending on where it is written in the notation. In the example above, the asterisks will inform Cellfie to refer to cells A2, A3, A4, ..., A12, A13, A14.

Select the "Generate Axioms" to see the result preview. Select the "Cancel" button to close the preview window (we are not doing the import yet).

## STEP 3 - Creating Sub-Class Axiom

Next, we are going to create "all cells in column A are the subclass of 'GroceryItem`.

Using the previous transformation rule, modify the rule expression as below and select **OK** to save it. (**Hint**: Use the "Edit" button or do a double-click over the selected rule to open the edit window).
```
Class: @A*
   SubClassOf: GroceryItem
```
> **Observe**: Cellfie requires the entity (i.e., class, property or individual) to be present in the ontology when its name is explicitly mentioned in the transformation rule. In the example above, our Grocery ontology has already the class name `GroceryItem`.

Select the "Generate Axioms" to see the preview.

> **Try It Out**: Repeat the same steps to create another subclass axiom that states all cells in column B are the subclass of `FoodStuff`.

## STEP 4 - Creating Annotation Assertion Axiom

We are going to add more axioms by including two annotations in our "SubClassOf-GroceryItem" axiom.

Modify the existing rule by typing two extra lines for our annotation assertions as below:
```
Class: @A*
   SubClassOf: GroceryItem
   Annotations: rdfs:comment @C*,
                foaf:depiction @D*(IRI)
```
> **Observe**: By default, Cellfie treats annotation assertion values as a String. To change the type as an IRI, append the `IRI` directive after the cell reference notation (see the `foaf:depiction` example above)

Inform the detail about the language in the annotation by appending the `xml:lang` directive.
```
Class: @A*
   SubClassOf: GroceryItem
   Annotations: rdfs:comment @C*(xml:lang="en"),
                foaf:depiction @D*(IRI)
```

## STEP 5 - Creating Some Value Restriction Axiom

We are now switching to the **Food Ingredient** sheet. This sheet contains the recipe of each food stuff in our grocery catalog.

Add a new rule and make sure you have the input parameters as below:
* Sheet name: `Food Ingredient`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `+` 
* Rule:
```
Class: @A*
   SubClassOf: hasIngredient some @B*
```

## STEP 6 - Creating Class Assertion Axiom

We are now switching again to **Nutritional Info** sheet to create some individuals for the `NutritionalInformation` class.

Add a new rule and make sure you have the input parameters as below:
* Sheet name: `Nutritional Info`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `+` 
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
```

> **Observe**: Every OWL entity requires a unique identifier. Your data model in the spreadsheet might leave you out of explicit cells for mapping the names. Cellfie provides two options to generate a unique identifier by using either the cell value or the cell address. The `mm:hashEncode` will generate the hash string of the cell value and the `mm:uuidEncode` will generate a UUID based on the complete cell address.

Feel free to experiment with these two options by generating the axioms and previewing the results.

## STEP 7 - Creating Property Assertion Axiom

We now are going to add some property assertion axioms to the NutritionalInformation individuals.

Modify the previous rule by typing four extra lines for our property assertions as below:
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
   Facts: productName @A*,
          hasTotalFat @B*,
          hasSaturatedFat @C*,
          hasSugar @I*
```

## STEP 8 - Assigning Datatypes

Notice the string datatype in all the values of the property assertions. Remember, Cellfie treats assertion values as a String by default. You can change the datatype by explicitly specifying the type in the rule.

Cellfie supports 13 standard datatypes as follows:
* `xsd:string` (by default)
* `xsd:boolean`
* `xsd:double`
* `xsd:float`
* `xsd:long`
* `xsd:integer`
* `xsd:short`
* `xsd:byte`
* `xsd:decimal`
* `xsd:dateTime`
* `xsd:date`
* `xsd:time`
* `rdf:PlainLiteral` (automatically assumed if you use `xml:lang` directive)

Modify the previous rule by assigning the proper datatype for our nutritional facts in the spreadsheet as below:
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
   Facts: productName @A*,
          hasTotalFat @B*(xsd:decimal),
          hasSaturatedFat @C*(xsd:decimal),
          hasSugar @I*(xsd:integer)
```

## STEP 9 - Using Functions

It is possible to improve our numeric presentation by using the `mm:decimalFormat` function. This function allows you to create a custom pattern for the leading zero and thousands separator, e.g., "###,###.00"

Modify the previous rule by adding a nice decimal format for the total fat and the saturated fat as below:
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
   Facts: productName @A*,
          hasTotalFat @B*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSaturatedFat @C*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSugar @I*(xsd:integer)
```

Use the `mm:capturing` function to extract a particular text segment from a cell using a regular expression (regex).

Let's modify again our previous rule by capturing the amount of sodium without the measurement unit as below:
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
   Facts: productName @A*,
          hasTotalFat @B*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSaturatedFat @C*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSugar @I*(xsd:integer),
          hasSodium @F*(xsd:integer mm:capturing("([0-9]+)"))
```

## STEP 10 - Import Axioms to Ontology

You can test your transformation rules by generating the axioms and looking the result preview. When you are happy with the results, you can now import these axioms to an ontology.

> **Observe**: Starting from version 2.1.0, you have the option to pick which transformation rules for generating the axioms.

There are two options to import axioms to an ontology:
* **Add to current ontology** - Cellfie will insert all the generated axioms to the currently active ontology
* **Add to a new ontology** - Cellfie will create a new ontology and insert all the generated axioms. The new ontology will have an import axiom that will point to the original ontology.

For this exercise, select the **Add to current ontology** button and see the new axioms in the Grocery ontology.

## Conclusion

MappingMaster provides the flexibility to import spreadsheet data to OWL ontology constructs. For more information please refer to the [MappingMaster wiki](https://github.com/protegeproject/mapping-master/wiki/MappingMasterDSL) to get the complete syntax and functions guide.

## Help and Support

If you have questions about MappingMaster or Cellfie, please address them to us via [Protégé User Support](http://protege.stanford.edu/support.php) mailing list.
