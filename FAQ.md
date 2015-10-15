**Q:** Is PicoXLSX4j free?<br>
**A:** Yes, it is absolutely free under the MIT license. You can use the library also for commercial applications.<br>

**Q:** Does PicoXLSX4j need an installation of Excel or other (JAR-)libraries to create XLSX files?<br>
**A:** No, PicoXLSX4j only uses built-in functions of the standard JRE (Java 8 or 7)<br>

**Q:** Can PicoXLSX4j also read Excel files?<br>
**A:** No, is is a write-only library. Its main purpose is to provide an easy way to export things to an Excel file.<br>

**Q:** Can PicoXLSX4j also create charts or other elements like shapes or text fields?<br>
**A:** No, only worksheets with cell values are supported.<br>

**Q:** Which data types are supported for the cells?<br>
**A:** Strings (text), numeric types (integer, double, float), boolean, Date and formulas as strings.<br>

**Q:** Can cells be formatted?<br>
**A:** Yes. Styling is supported but not fully tested yet. But basic styles like bold text, cell borders, text alignment, number formats and background colors are implemented and tested.<br>

**Q:** Are Unicode characters as cell value supported?<br>
**A:** Yes, the library supports UTF-8 and was tested with Japanese and Chinese characters.<br>

**Q:** Is it possible to create more than one worksheet in one workbook?<br>
**A:** Yes, there is no limitation, except the memory of your system.<br>

**Q:** Can PicoXLSX4j also be used on mobile platforms like Android ?<br>
**A:** Probably not. A standard JRE is needed. Android apps are written in a Java syntax but uses a different runtime. A port may be possible but not planned yet.<br>

**Q:** Is it possible to use the standard Excel formulas?<br>
**A:** No, unfortunately another syntax is used in OOXML. For example FLOOR is called ROUNDDOWN. The syntax can be looked up in the OOXML documentation or more easy yet, when opening an excel file with the desired formula as ZIP file. Then you can look into the file \xl\worksheets\sheet1.xml (if you took the formula in the first worksheet).<br>

**Q:** What is the easiest way to use PicoXLSX4j?<br>
**A:** You can use the precompiled library ( PicoXLSX4j.jar) and add it to the lib folder of your Java project. You can also add the .java files directly to your project. Please use refactoring to change the package structure.<br>

**Q:** Is there a difference to [PicoXLSX für C#](https://github.com/rabanti-github/PicoXLSX)?<br>
**A:** No, except the coding conventions (using getters and setters instead of properties etc.) PicoXLSX4j is a direct and fully functional port of the C# library.<br>

