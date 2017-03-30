This tutorial will give you a quick introduction of Cellfie plugin. We are going to guide you step-by-step through the process of building an ontology from Excel spreadsheets. We are going to spend the time to complete our model about grocery items.

In this short tutorial you will learn:
* how to work with the plugin UI,
* some basic mapping syntax to create the rules that will translate tabular data into OWL axioms,
* how to import the generated OWL axioms into your OWL ontology.

A good knowledge about [OWL 2 language](https://www.w3.org/TR/owl2-primer/) is necessary to get the meaning of the OWL axioms mentioned in this tutorial.

The estimated completion time: **30-45 minutes**.

## Setup and Installation

The Cellfie plugin is part of Protégé 5.x distribution so you don't need to do any installation. However, you might need to upgrade the version occasionally by checking it manually at **File > Check for plugins...**.

For the tutorial, you will need these files to download:
- [Grocery ontology](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.owl) -- alternative URL: https://git.io/vPhdf,
- [Excel workbook](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/grocery-item.xlsx) -- alternative URL: https://git.io/vSLqS
- (optional) [Transformation rules](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/grocery-item.json) -- alternative URL: https://git.io/vSLq7

(Use "Save Link As..." from the right mouse click if the download didn't happen immediately)

## STEP 1 - Starting Cellfie

Open the grocery ontology using Protégé by double-clicking the OWL file.

Go to the menu bar and select **Tools > Create axioms from Excel workbook...** to start the Cellfie plugin. Select the Excel file to load and Cellfie will appear with the content of the Excel file.

<img src="https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/cellfie-2.1.0-ui.png" width="800">

Working with Cellfie is about creating the _Transformation Rules_ that define the mapping between the tabular data and the OWL axiom structure. The rule is written in [Manchester Syntax](https://www.w3.org/TR/owl2-manchester-syntax/) that is very user-friendly for writing OWL axioms in a plain text.

The following steps will show you how to create these rules for different OWL axiom types.

## STEP 2 - Creating Class Declaration Axiom

In this step, we are going to create a simple rule for the class declaration axiom. We are going to use the "Grocery Items" sheet from the example Excel workbook.

In the Cellfie window on your screen, find and click the **Add** button and fill out the create form as below:
* Sheet name: `Grocery Item`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `+`

The input values above specify a cell range selection from A2 to A14 in the "Grocery Item" sheet. Notice the character '+' at the "End row" field. This "wildcard" character will instruct Cellfie to replace the character with the last row index in the spreadsheet. It will work similarly if you put this wildcard into the "End column" field, such that, Cellfie will look the last column label instead.

> **Note**: Starting from Cellfie version 2.1.0, you can click-and-drag inside the Workbook view to fill out the cell range selection automatically.

Next, type the expression below inside the "Rule" field and select **OK** to save it.
```
Class: @A*
```
> **Note**: The `@A*` is called the _cell reference notation_. The notation is composed of 3 elements: `@`, `column-name`, `row-number`. Use the asterisk `*` to specify the "go-through-all" meaning. For example, in the expression above, the asterisk will go through all the rows within the specified cell range selection, such that, Cellfie will look for values at cell: A2, A3, ..., A13, A14.

Click the "Generate Axioms" button at the bottom and a preview window will appear with a list of generated axioms. Those class axioms are the result of executing our initial rule.

For now, close the preview window by selecting the "Cancel" button.

## STEP 3 - Creating Sub-Class Axiom

In this step, we are going to create a rule for the subclassof axioms. We are going to append this rule into our previous rule.

Do a double-click on our previous rule and go to the "Rule" field. Modify the string to apprear as follows:
```
Class: @A*
   SubClassOf: GroceryItem
```

> **Note**: When an entity name is explicitly mentioned in the rule, Cellfie will require the name to be present in the ontology, or otherwise it will complain: entity not found. In the example above, the class `GroceryItem` must already be typed int the ontology.

Select "Generate Axioms" to see the output preview. And again, for now, select "Cancel" to close the window.

## STEP 4 - Creating Some Value Restriction Axiom

In this step, we are going to create a rule for the some-value restriction axioms. We are going to append again this rule into our previous rule.

Do a double-click on our previous rule and go to the "Rule" field. Modify the string to appear as follows:
```
Class: @A*
   SubClassOf: GroceryItem, containsFoodStuff some @B*
```

Select "Generate Axioms" and see the output preview.

> **Exercise 1**: Go to the "Food Ingredient" sheet and create one SubClassOf rule. Hint: the rule should use the SomeValuesFrom restriction of `hasIngredient` property.

> **Exercise 2**: Go to the "Food Stuff Organization" sheet and create another SubClassOf rule. Hint: the rule should reflect the concept hierarchy between the columns.

## STEP 5 - Creating Annotation Assertion Axiom

In this step, we are going to add two annotations in each of our class declaration axioms, i.e., `rdfs:comment` and `foaf:depiction`.

Add two extra lines for the annotation assertions such that our previous subclass rule becomes as follow:
```
Class: @A*
   SubClassOf: GroceryItem, containsFoodStuff some @B*
   Annotations: rdfs:comment @C*,
                foaf:depiction @D*(IRI)
```

> **Note**: By default, Cellfie considers the annotation assertion value as a string. To change the type into an IRI, append the `IRI` directive after the cell reference notation (see the `foaf:depiction` example above)

We could also add a detail about the language used in the annotation by appending the `xml:lang` directive like so:
```
Class: @A*
   SubClassOf: GroceryItem, containsFoodStuff some @B*
   Annotations: rdfs:comment @C*(xml:lang="en"),
                foaf:depiction @D*(IRI)
```

## STEP 6 - Creating Class Assertion Axiom

In this step, we are going to create some class assertions for the `NutritionalInformation` class from the "Nutritional Info" sheet.

Add a new rule and fill out the input parameters as below:
* Sheet name: `Nutritional Info`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `+` 
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
```

> **Note**: Every OWL entity requires a unique identifier. Your data model in the spreadsheet might not give you the cells for creating the identifiers. Cellfie provides two options to generate a unique identifier by drawing it out either from the cell value or the cell address. The `mm:hashEncode` will generate the hash string based on the cell value and the `mm:uuidEncode` will generate a unique identifier based on the cell location in the spreadsheet.

## STEP 7 - Creating Property Assertion Axiom

Next, we now are going to add some property assertions to our class assertion.

Add three extra lines for our property assertions such that our previous class assertion rule becomes as below:
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
   Facts: hasTotalFat @B*,
          hasSaturatedFat @C*,
          hasSugar @I*
```

Select "Generate Axioms" and see the output preview.

## STEP 8 - Assigning Datatypes

Notice the string type in all property assertion values. Remember, Cellfie considers assertion values as a string by default. You can change the type by explicitly specifying the datatype in the rule.

> **Note**: Cellfie supports 13 standard datatypes which are:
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

Modify the previous property assertions by assigning the proper datatype for our nutritional facts as below:
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
   Facts: hasTotalFat @B*(xsd:decimal),
          hasSaturatedFat @C*(xsd:decimal),
          hasSugar @I*(xsd:integer)
```

Select "Generate Axioms" and see the output preview.

## STEP 9 - Using Functions

In this step, we are going to use some of the built-in functions that are useful for doing a bit of string manipulation of the cell values.

We are going to create a custom numeric presentation by using the `mm:decimalFormat` function. Let's have a nice decimal format for the total fat and the saturated fat using that function as follow:
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
   Facts: hasTotalFat @B*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSaturatedFat @C*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSugar @I*(xsd:integer)
```

Next, we can do also a text extraction using a regular expression (regex) through the `mm:capturing` function. Let's add the amount of sodium by capturing its value without the measurement unit from column F as follow:
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
   Facts: hasTotalFat @B*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSaturatedFat @C*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSugar @I*(xsd:integer),
          hasSodium @F*(xsd:integer mm:capturing("([0-9]+)"))
```

Select "Generate Axioms" and see the output preview.

> **Exercise 3**: Add a label annotation using the `rdfs:label` property with the value appeared as "Nutritional Information for x" where x is coming from each cell in column A. Hint: use the function `mm:prepend` to print the sub-text "Nutritional Information for " before the cell value.

## STEP 10 - Creating Individual Value Restriction Axiom

In this step, we are going to create individual value restriction axioms from the "Nutritional Info" sheet.

Add a new rule and fill out the input parameters as below:
* Sheet name: `Nutritional Info`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `+` 
```
Class: @A* 
   SubClassOf: hasNutritionalInfo value @A*(mm:hashEncode)
```

Notice that we are using the same hash encoding to generate an identifier that will be identical to the previous individuals so that we are referring to the right individual as the value restriction.

Select "Generate Axioms" and see the output preview.

## STEP 11 - Import Axioms to Ontology

The options to import axioms are available in the "Generate Axioms" window.

> **Note**: Starting from version 2.1.0, you have the option to pick which transformation rules for generating the axioms.

There are two options to import axioms to an ontology:
* **Add to current ontology** - Cellfie will insert all the generated axioms to the currently active ontology
* **Add to a new ontology** - Cellfie will create a new ontology and insert all the generated axioms. The new ontology will have an import axiom that will point to the original ontology.

Select the **Add to current ontology** button and see the new axioms in the Grocery ontology.

## Conclusion

MappingMaster provides the functionality to import bulk spreadsheet data to OWL ontology constructs. For more information please refer to the [MappingMaster wiki](https://github.com/protegeproject/mapping-master/wiki/MappingMasterDSL) to get the complete syntax and functions guide.

## Bonus: Importing Class Hierarchy

If you have a spreadsheet that encodes a class hierarchy, you can perform a bulk data import using Cellfie. Download and run [this example](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/food-stuff.zip) to learn how the import could be done in Cellfie. 

## Help and Support

If you have questions about MappingMaster or Cellfie, please address them to us via [Protégé User Support](http://protege.stanford.edu/support.php) mailing list.
