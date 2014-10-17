To improve the readability of classes we have decided to divide their code into logical sections. Each section has a relevant comment block on top of it.

The used comment pattern for each section is as follows:

    //------------------------ SECTION_NAME --------------------------

Below are the names of all distinguished code sections in SAOS along with their descriptions:

* `LOGIC` - public methods of a class that implement its main functions, e.g. Parser.parse(String) or Math.divide()
* `GETTERS` - Java Beans getters 
* `SETTERS` - Java Beans setters
* `PRIVATE `- class and package private methods
* `HashCode & Equals` - hashCode and equals methods
* `toString` - toString method

