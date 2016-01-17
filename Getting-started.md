# Creating a new workbook
`Workbook workbook = new Workbook("test1.xlsx", "Sheet1");`<br>
This is the most common constructor. You can define the filename and the name of the first worksheet. This worksheet will also be the current worksheet after creating the workbook.<br>

#Creating an additional worksheet
`workbook.addWorksheet("Sheet2");`<br>
The new created worksheet will be the current worksheet. To set another worksheet as current sheet, use `workbook.setCurrentWorksheet("Sheet1");`.<br>

#Adding cells
`workbook.getCurrentWorksheet().addNextCell("Test");` or `workbook.getCurrentWorksheet().addNextCell(22.589);` <br>
addNextCell() adds values to a cell and sets the "cursor" to the next column (default) or row.<br>

`workbook.getCurrentWorksheet().addCell("ABC", "A1");` or `workbook.getCurrentWorksheet().addCell(true, 0, 4);`<br>
addCell() adds values to the passed cell address. The address can be a string like "A1" or the column and row number (zero-based). In this case 0 is "A" and 4 is "5" &rarr; "A5".<br>

`workbook.getCurrentWorksheet().addStringCellRange(values, "A4:C4");` (values is a List<> of 3 values like strings etc.)<br>
addStringCellRange() adds a range of values to the passed cell range. The Range can be in the form "A4:C4" or as start address and end address.<br>
There are several methods to add cell ranges (unfortunately, Java cannot handle ArrayLists with generic content as overloaded method):<br>
*  addObjectCellRange() &rarr; general purpose
*  addStringCellRange() &rarr; for Strings
*  addIntegerCellRange() &rarr; for Integers (int32)
*  addDoubleCellRange() &rarr; for Doubles (64 bit)
*  addFloatCellRange() &rarr; for Floats (32 bit)
*  addDateCellRange() &rarr; for Dates
*  addBooleanCellRange() &rarr; for Boolean

If using addNextCell() you can jump to the next row or column with ` workbook.getCurrentWorksheet().goToNextRow();` or `workbook.getCurrentWorksheet().goToNextColumn();`<br>
The direction for addNextCell() can be set by `workbook.getCurrentWorksheet().setCurrentCellDirection(Worksheet.CellDirection.RowToRow);` or `workbook.getCurrentWorksheet().setCurrentCellDirection(Worksheet.CellDirection.ColumnToColumn);`.<br>

#Using styles
[TBD]<br>

#Saving the workbook
`workbook.save();` or `workbook.saveAs("C:\\temp\\test2.xlsx"); `

