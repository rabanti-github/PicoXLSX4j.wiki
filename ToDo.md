* Better documentation (Wiki) &rarr; <b>[API-Documentation](https://rabanti-github.github.io/PicoXLSX4j/)</b> provided.<br>
* Further testing of styling
* Spell checking (Javadoc and code)
* <strike>Implementation of SharedStrings table to reduce the size of generated excel files<strike> (OK, v1.5.2)
* Adding more features like:
  * <strike>Joining of cells</strike> (OK, v1.2.0)
  * <strike>Autofilter</strike> (OK, v1.3.0)
  * <strike>Hidden cells</strike> (OK, v1.3.0)
  * <strike>Selection of cells</strike> (OK, v1.4.0)
  * Color of worksheet tab
  * Data validation
  * ...
* <strike>Consideration: Change numeric types from int, double and float to int, double and <b>long</b> (float is already covered by double, but long has a higher range than int)</strike> (was already implemented)
* Changing of the (intermediate) string based XML generation approach to a pure document/XML object approach
* Keeping library in sync with [PicoXLSX for C#](https://github.com/rabanti-github/PicoXLSX)
* <strike>Port to Java 8</strike> (OK, 13.10.2015)
* <strike>Better handling of exceptions (too many throws in too many classes at the moment)</strike> (OK, 04.11.2015)
