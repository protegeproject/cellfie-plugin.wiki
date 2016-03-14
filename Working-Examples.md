This wiki page will give you a walkthrough for users who are new to Cellfie plugin. We are going to provide you a step-by-step tutorial that you can follow each step and at the end you are going to develop a Grocery ontology from an Excel spreadsheet.

In this short tutorial you will:
* learn how to work with Cellfie UI,
* understand some basic yet useful MappingMaster syntax and functions,
* import information and data from spreadsheet to an OWL ontology.

The estimate completion time: **15-25 minutes**.

## STEP 1 - Starting Cellfie

To start the tutorial, you need first to download and open [posc-groceries.owl](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.owl) in Protégé. This will become our initial ontology that will provide the frame of our grocery information. Feel free to browse the class and property hierarchy tree.

To open Cellfie, select **Tools > Create axioms from Excel workbook...**

Open the file [posc-groceries.xlsx](https://github.com/protegeproject/github-wiki-resources/blob/master/cellfie/Working-Samples/posc-groceries.xlsx?raw=true) in the **Open Excel Workbook** dialog and select **Open**. The Cellfie dialog window will immediately appear that will open up the given spreadsheet file. Feel free to browse the example sheets.

## STEP 2 - Creating Class Declaration Axiom

The main task to work with Cellfie is to create the _Transformation Rules_ using the MappingMaster DSL syntax and functions. In this step we are going to create a simple class declaration axiom from **Grocery Items** sheet. In particular we are interested to say "All rows in column A is subclass of `GroceryItem`, and column B is subclass of `FoodStuff`.

![Grocery Items sheet](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/grocery-items-sheet.png)

To make the "transformation" formula as above, select the **Add** button and insert these parameters:
* Sheet name: Grocery Item
* Start column: A
* End column: A
* Start row: 2
* End row: +

The parameters above set a selection range in the target sheet from A2 until A14. Continue to the text field by typing:
```
Class: @A*
   SubClassOf: GroceryItem
```
and select **OK** to save it.

### Create SubClassOf axiom
The Excel spreadsheet contains names of grocery items that we would like to model as the children of the existing **Grocery Item** class. Add these values to create the transformation rule in the rule editor:
* Sheet name: `1 - Grocery Items`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `14`
* Rule:
```
Class: @A*
   SubClassOf: GroceryItem
```

### Create AnnotationAssertion axiom
For each new GroceryItem sub-class, we would like to put a label to tell its name as an annotation.
* Sheet name: `1 - Grocery Items`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `14`
* Rule:
```
Class: @A*
   Annotations: skos:altLabel @A*
```

> **Note**: Currently Cellfie failed to recognize _rdfs:label_ annotation as reported as [BUG-38](https://github.com/protegeproject/cellfie-plugin/issues/38)

### Create DataExactCardinality axiom
We would like to specify that for GroceryItem can only have 1 brand name.
* Sheet name: `1 - Grocery Items`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `14`
* Rule:
```
Class: @A*
   EquivalentTo: hasBrand EXACTLY 1
```

### Create IndividualDeclaration axiom
Instead of modeling each grocery item as a class, we would like to have it as a fact/individual with type GroceryItem.
* Sheet name: `1 - Grocery Items`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `14`
* Rule:
```
Individual: @B*
    Types: GroceryItem
```

### Create DataPropertyAssertion axiom
For each grocery item we would like to add the property values, i.e., its name, brand and description.
* Sheet name: `1 - Grocery Items`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `14`
* Rule:
```
Individual: @B*
    Facts: hasProductName @B*, hasBrand @C*, hasDescription @Y*
```