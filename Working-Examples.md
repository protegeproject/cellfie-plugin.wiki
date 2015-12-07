This page gives you a tutorial using some working examples that you can experiment yourself with your Cellfie installation. Please download these resource files [posc-groceries.owl](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/posc-groceries.owl) and [posc-groceries.xlsx](https://github.com/protegeproject/github-wiki-resources/blob/master/cellfie/Working-Samples/posc-groceries.xlsx?raw=true) before starting the tutorial.

Cellfie uses a popup window **Transformation Rule Editor** to help users build the transformation rule. Select the **Add** button in the Transformation Rules panel to get into this window.

<img src="https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/cellfie/Working-Samples/cellfie-rule-editor.png" width="420"/>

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
   SubClassOf: Grocery Item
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