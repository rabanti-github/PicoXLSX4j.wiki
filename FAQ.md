**Q:** Is PicoXLSX4j free?<br>
**A:** Yes, it is absolutely free under the MIT license. You can use the library also for commercial applications.<br>

**Q:** What is the purpose of the library?<br>
**A:** The main purpose of PicoXLSX4j is to export data from your application to excel files. Exports are often a requirement in many programs. But Text or CSV  can not carry formatting, formulas or more than one worksheet. The library provides an easy data export.<br>

**Q:** Is there more documentation tan the Wiki and the Readme?<br>
**A:** Plese see the full <b>API-Documentation</b> at: [https://rabanti-github.github.io/PicoXLSX4j/](https://rabanti-github.github.io/PicoXLSX4j/) fo more details<br>

**Q:** Why should anyone use this library? There are powerful solutions like POI.<br>
**A:** This library (originally [PicoXLSX for C#](https://github.com/rabanti-github/PicoXLSX)) was created to provide an exporter for portable programs (e.g. on industrial terminals, test VMs, thin clients, servers). The idea was to create a library with very low requirements to go easy on resources. Other powerful libraries like POI will most likely consume more resources, have various dependencies and are probably harder to handle, whereas PicoXLSX4j has very low requirements, provides a small physical library size and is very easy to use (see demo programs).

**Q:** Why 'Pico'?<br>
**A:** PicoXLSX4j is designed as (relatively) very small library. There are also many limitations like the lack of diagrams or the capability of reading XLSX files. However, such functions may be implemented in other, 'bigger' libraries (like 'NanoXLSX4j') in the future.<br>


**Q:** Does PicoXLSX4j need an installation of Excel or other (JAR-)libraries to create XLSX files?<br>
**A:** No, PicoXLSX4j only uses built-in functions of the standard JRE (Java 8 or 7)<br>

**Q:** Can PicoXLSX4j also read Excel files?<br>
**A:** No, is is a write-only library. Its main purpose is to provide an easy way to export things to an Excel file.<br>

**Q:** Can PicoXLSX4j also create charts or other elements like shapes or text fields?<br>
**A:** No, only worksheets with cell values, formatting and several other options are supported.<br>

**Q:** Which data types are supported for the cells?<br>
**A:** Strings (text), numeric types (integer, long, double, float), boolean, Date and formulas as strings.<br>

**Q:** Can cells be formatted?<br>
**A:** Yes. Styling is supported but not fully tested yet. But basic styles like bold text, cell borders, text alignment, number formats and background colors are implemented and tested.<br>

**Q:** Are Unicode characters as cell value supported?<br>
**A:** Yes, the library supports UTF-8 and was tested with Japanese and Chinese characters.<br>

**Q:** Is it possible to create more than one worksheet in one workbook?<br>
**A:** Yes, there is no limitation, except the memory of your system, respectively limitations by programs like Excel.<br>

**Q:** Can PicoXLSX4j also be used on mobile platforms like Android ?<br>
**A:** Probably not. A standard JRE is needed. Android apps are written in a Java syntax but uses a different runtime. A port may be possible but not planned yet.<br>

**Q:** Is it possible to use the standard Excel formulas?<br>
**A:** No, unfortunately another syntax is used in OOXML. For example FLOOR is called ROUNDDOWN. The syntax can be looked up in the OOXML documentation or more easy yet, when opening an excel file with the desired formula as ZIP file. Then you can look into the file \xl\worksheets\sheet1.xml (if you took the formula in the first worksheet).<br>

**Q:** What is the easiest way to use PicoXLSX4j?<br>
**A:** You can use the precompiled library ( PicoXLSX4j-_[version number]_.jar) and add it to the lib folder of your Java project. You can also add the .java files directly to your project. Please use refactoring to change the package structure.<br>If you work with Maven or another tool that can handle Maven repositores, you can define PicoXLSX4j as dependency (group ID: ch.rabanti, artifact ID: picoxlsx4j)<br>

**Q:** Is there a difference to [PicoXLSX for C#](https://github.com/rabanti-github/PicoXLSX)?<br>
**A:** No, except the coding conventions (using getters and setters instead of properties etc.) PicoXLSX4j is a direct and fully functional port of the C# library.<br>

