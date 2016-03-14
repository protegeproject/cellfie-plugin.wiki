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

## STEP 2 - Creating Sub-Class Declaration Axiom

The main task to work with Cellfie is to create the _Transformation Rules_ using the MappingMaster DSL syntax and functions. In this step we are going to create a simple sub-class declaration axiom from **Grocery Items** sheet. In particular we are interested to say "All rows in column A is subclass of `GroceryItem`, and column B is subclass of `FoodStuff`.

![Grocery Items sheet](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/grocery-items-sheet.png)

To make the "transformation" formula as above, select the **Add** button and insert these parameters below:
* Sheet name: `Grocery Item`
* Start column: `A`
* End column: `A`
* Start row: `2`
* End row: `+`

The parameters above set a selection range in the target sheet from A2 to A14. Continue to the text field by typing:
```
Class: @A*
   SubClassOf: GroceryItem
```
and select **OK** to save it.

> **Important Note**: when we explicitly mentioned an entity name (i.e., class, property or individual) in the transformation rule, that entity must already be presented in the ontology.

Repeat the same steps to create the other sub-class declaration axiom.

## STEP 3 - Creating Annotation Assertion Axiom

We are going to modify the existing rule to add this assertion axiom. Double-click on the "Class: @A* SubClassOf: GroceryItem" rule to open the edit dialog. Modify the parameters to include the last column such that we are now selecting from A2 to D14.
* Sheet name: `Grocery Item`
* Start column: `A`
* End column: `+`
* Start row: `2`
* End row: `+` 

Append the existing rule by typing a new rule as follows:
```
Class: @A*
   SubClassOf: GroceryItem
   Annotations: rdfs:comment @C*,
                foaf:depiction @D*(mm:IRI)
```
By default, every property assertion axiom will be assumed to have a literal value. In order to tell Cellfie that the actual value is an IRI (rather than a literal) we need to append the `mm:IRI` directive.

 