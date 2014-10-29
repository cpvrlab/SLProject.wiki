#summary Build instructions for the framework documentation
*Download Doxygen and the Graphviz tool*
  * Doxygen is a tool that can generate an HTML documentation from the source code.
  * You can download it for free at: http://www.stack.nl/~dimitri/doxygen/
  * Install Doxygen with default options.
  * For the graphics inside the documentation Doxygen uses the Graphviz tool.
  * You can download it for free at: http://www.graphviz.org/
  * Install the Graphviz tool with default option.

*Generate the HTML-Documentation*
  * Under Windows: Double-click the batch file _GenerateHTMLDoc.bat_.
    * It goes to the folder _lib-SLProject_ and calls the _dogygen.exe_ tool.
    * The documentation is generated into the folder _`_`doc_.
    * After generation it opens the default browser with the _index.html_ page.
  * Under Linux or OSX: Open a terminal an navigate to the folder _lib-SLProject_
    * call the _doxygen_ tool.
    * The documentation is generated into the folder _`_`doc_
    * After generation open the _index.html_ page inside the _`_`doc_ folder.