This page will give you a walkthrough for those who are new to Cellfie plugin. We are going to provide you a step-by-step tutorial that you can follow the each step and at the end you are going to develop a Grocery ontology from an Excel spreadsheet.

In this short tutorial you will:
* learn how to work with Cellfie UI,
* understand some basic yet useful MappingMaster syntax and functions,
* import information and data from a spreadsheet to an OWL ontology.

The estimated completion time: **15-25 minutes**.

## STEP 1 - Starting Cellfie

To start the tutorial, you need first to download and open [posc-groceries.owl](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.owl) in Protégé. This will become our initial ontology that will provide the frame about our grocery information. Feel free to browse the class and property hierarchy tree before continuing.

To open Cellfie, select **Tools > Create axioms from Excel workbook...**

Open the file [posc-groceries.xlsx](https://github.com/protegeproject/github-wiki-resources/blob/master/cellfie/Working-Samples/posc-groceries.xlsx?raw=true) in the **Open Excel Workbook** dialog. The Cellfie window will immediately appear that will open up the input spreadsheet file. Feel free to browse the example sheets.

> **Troubleshooting** Please make sure the base prefix in the Grocery ontology is `http://protege.stanford.edu/ontologies/grocery-ontology/`. You can check this base prefix by selecting the menu **Window > Views > Ontology views > Ontology prefixes**. The base prefix is the one with a blank prefix name.

## STEP 2 - Creating Class Declaration Axiom

The main task working with Cellfie is to create the _Transformation Rules_ using the MappingMaster DSL syntax and functions. In this step we are going to create a simple class declaration axiom from **Grocery Items** sheet. In particular we are interested to declare all cells in column A are names of classes.

![Grocery Items sheet](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/grocery-items-sheet.png)

To start making the "transformation" formula, select the **Add** button and insert these parameters below:
* Sheet name: `Grocery Item`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `+`

The parameters above set a selection range in the target sheet from A2 to A14. Notice the selection wildcard '+' at the "End row" parameter which indicates the selection to the last row index. Continue to the text field by typing:
```
Class: @A*
```
and select **OK** to save it. Click on the "Generate Axioms" button to see the output preview and use the "Cancel" button to close the preview window (we are not doing import yet).

## STEP 3 - Creating Sub-Class Axiom

Next we are interested to add a statement that "all cells in column A are subclass of `GroceryItem`.

Using the previous transformation rule, modify the rule expression as follows: (**Hint**: you can do a double-click over the selected rule to open the edit window).
```
Class: @A*
   SubClassOf: GroceryItem
```
and select **OK** to save it. Again feel free to click on the "Generate Axioms" button to see the preview.

> **Important Note**: when an entity name (i.e., class, property or individual) is explicitly mentioned in the transformation rule, that entity must already present in the ontology. In this case, the class name `GroceryItem` is already in our Grocery ontology.

> **Try It Out**: Repeat the same steps to create another sub-class axiom that states all cells in column B are subclass of `FoodStuff`.

## STEP 4 - Creating Annotation Assertion Axiom

We can add more statements to include some annotations in our "SubClassOf-GroceryItem" axiom. Notice that adding these annotations require the selection range to be extended. So first we need to modify the selection range parameters to include the last column such that we are now selecting from A2 to D14.
* Sheet name: `Grocery Item`
* Start column: `A`
* End column: `+`
* Start row: `2`
* End row: `+` 

Append the existing rule by typing the annotation assertions as follows:
```
Class: @A*
   SubClassOf: GroceryItem
   Annotations: rdfs:comment @C*,
                foaf:depiction @D*(mm:IRI)
```
By default, every property assertion axiom will be assumed to have a literal value. In order to tell Cellfie that the actual value is an IRI (rather than a literal) we need to append the `mm:IRI` directive.

Additionally use the `xml:lang` directive if you want to add the language information in the comment property.
```
Class: @A*
   SubClassOf: GroceryItem
   Annotations: rdfs:comment @C*(xml:lang="en"),
                foaf:depiction @D*(mm:IRI)
```

## STEP 5 - Creating Some Value Restriction Axiom

We are now moving to **Food Ingredient** sheet. This sheet contains the recipe of each food stuff in our grocery catalogue. Do the adding new transformation rule and insert these parameters as follows:
* Sheet name: `Food Ingredient`
* Start column: `A`
* End column: `B`
* Start row: `2`
* End row: `+` 
* Rule:
```
Class: @A*
   SubClassOf: hasIngredient some @B*
```

## STEP 6 - Creating Individual Declaration Axiom

We are going to use the **Nutritional Info** sheet to create some individuals that belong to `NutritionalInformation` class.

* Sheet name: `Nutritional Info`
* Start column: `A`
* End column: `+`
* Start row: `2`
* End row: `+` 
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
```

Creating names for individuals can be a tricky work especially when the spreadsheet doesn't provide these names. Cellfie has two options to generate each individual name automatically: `mm:hashEncode` or `mm:uuidEncode`. The difference between both is that the first option will use the input cell value to generate the name rather than to auto-generate it as in UUID encoding option.

Feel free to experiment on these two options by selecting **Generate Axioms** and scroll the preview window to see the output names.

## STEP 7 - Creating Individual Assertion Axiom

Now we would like to include some properties and the values into our individuals.

* Sheet name: `Nutritional Info`
* Start column: `A`
* End column: `+`
* Start row: `2`
* End row: `+` 
```
Individual: @A*(mm:hashEncode)
   Types: NutritionalInformation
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
   Types: NutritionalInformation
   Facts: productName @A*,
          hasTotalFat @B*(xsd:decimal),
          hasSaturatedFat @C*(xsd:decimal),
          hasSugar @I*(xsd:integer)
```

## STEP 9 - Using Functions

It is possible to improve our numeric presentation by using the `mm:decimalFormat` function. This function allows you to create a custom pattern for leading zero and thousands separator, e.g., "###,###.00"

```
Individual: @A*(mm:uuidEncode)
   Types: NutritionalInformation
   Facts: productName @A*,
          hasTotalFat @B*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSaturatedFat @C*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSugar @I*(xsd:integer)
```

Use the `mm:capturing` function to extract a particular text segment from the sheet cells. The function takes a regular expression (regex) to extract the text. The example below will capture the amount of sodium contained in the food item without the measurement unit.

```
Individual: @A*(mm:uuidEncode)
   Types: NutritionalInformation
   Facts: productName @A*,
          hasTotalFat @B*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSaturatedFat @C*(xsd:decimal mm:decimalFormat("##0.00")),
          hasSugar @I*(xsd:integer),
          hasSodium @F*(xsd:integer mm:capturing("([0-9]+)"))
```

## STEP 10 - Import Axioms to Ontology

When you are done with writing the transformation rules, you can test your formulas by selecting the **Generate Axioms** button and preview the results. When you are ready to import to the ontology, you can select one of these two options:
* **Add to current ontology** - Cellfie will insert all the generated axioms to the current active ontology
* **Add to a new ontology** - Cellfie will create a new ontology and insert all the generated axioms there. The active ontology will become an imported ontology which is automatically embedded in the new ontology.

For this exercise, select **Add to current ontology** and see the new axioms in the Grocery ontology.

## Conclusion

MappingMaster provides the flexibility to import spreadsheet data to OWL ontology constructs. For more information please refer to the [MappingMaster wiki](https://github.com/protegeproject/mapping-master/wiki/MappingMasterDSL) to get the complete syntax and functions guide.

## Help and Support

The complete transformation rules for this tutorial can be found [here](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.json).

If you have questions about MappingMaster or Cellfie, please address them to us via [Protégé User Support](http://protege.stanford.edu/support.php) mailing list.
