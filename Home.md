### Welcome to the TopSoft.ExcelExport wiki!

We believe that exporting a bit more complex data to excel isn't as easy task as it seems. We in TopSoft have written couple of solutions that exports data. But every time, every programmer was wiring it in own style and every time inventing bike. 
And finally in last project we invent bike (as always) that we think will be helpful.

Let's start.

We have some complex data. We need this data to be exported to Excel. All we know, that Excel document consist from rows and columns as regular table. It means that for our data we should define models that must represent row of Excel ( not row of table in database ). 

About what we forget ? Right ! Columns. Our model should define mapping from properties to excel columns. Here's come for help CellData attribute. This attribute add mappings to columns, defines font size, color and lot of things. And here comes first step.

1. Define Models that represent Excel rows and add excel-specific attributes to properties.

I think you guess second step. Yes !

2. Populate data to our newly created models.

Now interesting part comes. Although we have excel columns(where our properties must be set) we can't set them without specifying row. We must specify row number every time we render our model. It allow us to render multiple models in same row, skip row and so on....

3. Iterate through our Data Models and render them specifying rows.

Following this rules we believe that always will get best result of exporting data to excel and code will not be confusing as usually. 

Fun part is that we never care how to insert row, cell, set font color, size....all this is under hood.

One time more:

1. Define Models that represent Excel rows and add excel-specific attributes to properties.
2. Populate data to our newly crated models.
3. Iterate through our Data Models and render them specifying rows.