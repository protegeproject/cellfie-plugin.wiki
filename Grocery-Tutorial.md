This page will give you a walkthrough for those who are new to Cellfie plugin. We are going to provide you a step-by-step tutorial for developing a Grocery ontology from an Excel workbook.

In this short tutorial you will:
* learn how to work with Cellfie UI,
* understand some basic yet useful MappingMaster syntax and directives,
* convert Excel cells to OWL axioms and import them into an OWL ontology.

The estimated completion time: **20-30 minutes**.

## STEP 1 - Starting Cellfie

Before we begin the tutorial, you need first to download the example ontology [posc-groceries.owl](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.owl) and the Excel workbook [posc-groceries.xlsx](https://github.com/protegeproject/github-wiki-resources/blob/master/cellfie/Working-Samples/posc-groceries.xlsx?raw=true). The ontology is the baseline for our grocery ontology model. Feel free to browse the class and property hierarchy before continuing.

To start the Cellfie plugin, select **Tools > Create axioms from Excel workbook...**

Load the Excel file in the prompted dialog and Cellfie will appear with the content of the Excel file. Feel free to browse the given sheets.

## STEP 2 - Creating Class Declaration Axiom

Working with Cellfie is about creating the _Transformation Rules_ that define the mapping between the cell values and the OWL axiom structure. In this step, we are going to create a simple class declaration axiom from the **Grocery Items** sheet. In particular, we are going to declare all cells in column A as OWL classes.

![Grocery Items sheet](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/grocery-items-sheet.png)

To start making the "transformation" formula, select the **Add** button and type all these parameters below:
* Sheet name: `Grocery Item`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `+`

The parameters above place a cell range selection in the "Grocery Item" from A2 to A14. Notice the selection wildcard '+' at the "End row" parameter. The wildcard tells Cellfie to pick the row until the last index. The wildcard works similarly for the "End column" parameter.

> **Observe**: Starting from version 1.6, use the interactive mode to fill the input parameters by making a cell range selection in the Workbook view.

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
> **Observe**: Cellfie requires the entity (i.e., class, property or individual) to be present in the ontology when its name is explicitly typed in the transformation rule. In the example above, our Grocery ontology has already the class name `GroceryItem`.

Select the "Generate Axioms" to see the preview.

> **Try It Out**: Repeat the same steps to create another subclass axiom that states all cells in column B are the subclass of `FoodStuff`.

## STEP 4 - Creating Annotation Assertion Axiom

We are going to add more statements by including two annotations in our "SubClassOf-GroceryItem" axiom.

Modify the existing rule by typing two extra lines for our annotation assertions as below:
```
Class: @A*
   SubClassOf: GroceryItem
   Annotations: rdfs:comment @C*,
                foaf:depiction @D*(IRI)
```
> **Observe**: By default, Cellfie treats annotation assertion values as a Literal. To change the type as an IRI, append the `IRI` directive after the cell reference notation (see the `foaf:depiction` example above)

Inform the detail about the language in the annotation by appending the `xml:lang` directive.
```
Class: @A*
   SubClassOf: GroceryItem
   Annotations: rdfs:comment @C*(xml:lang="en"),
                foaf:depiction @D*(IRI)
```

## STEP 5 - Creating Some Value Restriction Axiom

We are now moving to the **Food Ingredient** sheet. This sheet contains the recipe of each food stuff in our grocery catalog.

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

We are going to use the **Nutritional Info** sheet to create some individuals and they belong to `NutritionalInformation` class.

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

Creating names for individuals can be a tricky work especially when the spreadsheet doesn't provide these names. Cellfie has two options to generate each individual name automatically: `mm:hashEncode` or `mm:uuidEncode`. The difference between both is that the first option will use the input cell value to generate the name rather than to auto-generate it as in UUID encoding option.

Feel free to experiment with these two options by selecting **Generate Axioms** and scroll the preview window to see the output names.

## STEP 7 - Creating Property Assertion Axiom

Now we would like to include some values into our individual's properties. So let's create a new transformation rule and add these parameters below:
* Sheet name: `Nutritional Info`
* Start column: `A`
* End column: `+`
* Start row: `2`
* End row: `+` 
```
Individual: @A*(mm:hashEncode)
   Facts: productName @A*,
          hasTotalFat @B*,
          hasSaturatedFat @C*,
          hasSugar @I*
```
The example above includes 4 data properties with the corresponding value locations in the spreadsheeet.

## STEP 8 - Assigning Datatypes

Notice that if you select **Generate Axioms** again, all the values for the individual properties are in string datatype (remember, by default Cellfie assumes property assertions always be a string literal value). In order to change the type you can use the datatype directives. Cellfie supports 13 standard datatypes to accommodate your needs:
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

We can revise our initial rule to use the proper datatypes following the nutritional facts in our spreadsheet, such as:
```
Individual: @A*(mm:uuidEncode)
   Facts: productName @A*,
          hasTotalFat @B*(xsd:decimal),
          hasSaturatedFat @C*(xsd:decimal),
          hasSugar @I*(xsd:integer)
```

## STEP 9 - Using Functions

It is possible to improve our numeric presentation by using the `mm:decimalFormat` function. This function allows you to create a custom pattern for leading zero and thousands separator, e.g., "###,###.00"

```
Individual: @A*(mm:uuidEncode)
   Facts: productName @A*,
          hasTotalFat @B*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSaturatedFat @C*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSugar @I*(xsd:integer)
```

Use the `mm:capturing` function to extract a particular text segment from the sheet cells. The function takes a regular expression (regex) to extract the text. The example below will capture the amount of sodium contained in the food item without the measurement unit.

```
Individual: @A*(mm:uuidEncode)
   Facts: productName @A*,
          hasTotalFat @B*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSaturatedFat @C*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSugar @I*(xsd:integer),
          hasSodium @F*(xsd:integer mm:capturing("([0-9]+)"))
```

## STEP 10 - Import Axioms to Ontology

When you are done with writing the transformation rules, you can test your formulas by selecting the **Generate Axioms** button and preview the results. When you are ready to import to the ontology, you can select one of these two options:
* **Add to current ontology** - Cellfie will insert all the generated axioms to the currently active ontology
* **Add to a new ontology** - Cellfie will create a new ontology and insert all the generated axioms there. The active ontology will become an imported ontology which is automatically embedded in the new ontology.

For this exercise, select **Add to current ontology** and see the new axioms in the Grocery ontology.

## Conclusion

MappingMaster provides the flexibility to import spreadsheet data to OWL ontology constructs. For more information please refer to the [MappingMaster wiki](https://github.com/protegeproject/mapping-master/wiki/MappingMasterDSL) to get the complete syntax and functions guide.

## Help and Support

The complete transformation rules for this tutorial can be found [here](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.json).

If you have questions about MappingMaster or Cellfie, please address them to us via [Protégé User Support](http://protege.stanford.edu/support.php) mailing list.
