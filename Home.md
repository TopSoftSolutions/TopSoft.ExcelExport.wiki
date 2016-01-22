Welcome to the TopSoft.ExcelExport wiki!

We believe that exporting a bit more complex data to excel isn't as easy task as it seems. We in TopSoft have written couple of solutions that exports data. But every time, every programmer was wiring it in own style and every time inventing bike. 
And finally in last project we invent bike (as always) that maybe will be helpful.

Let's imagine.
We have some complex data. We need this data to be exported to Excel. All we know, that Excel document consist from rows and columns as regular table. It means that for our data we should define models that must represent row of Excel ( not row of table in database ). 

About what we forget ? Right ! Columns. Our model should define mapping from properties to excel columns. Here's come for help `CellData` attribute. This attribute add mappings to columns, defines font size, color and lot of things. And here comes first step.

1. Define Models that represent Excel rows and add excel-specific attributes to properties.




