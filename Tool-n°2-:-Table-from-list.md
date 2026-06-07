# Table from list

## 🚀 Launch the tool
It's possible to launch the tool into two different ways: 

### Macros section 
1. Open the Macros section Microsoft Word (the ```Developper``` option must be enable) or press ```Alt + F8```.
<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/Setup/MacrosInterface.png" alt="Alt Text" style="width:40%; height:auto;">

2. Select the macro named ```Table_From_List_Form``` and click on the ```Run``` button.

### Word Ribon
1. In the Microsoft Word ribbon, click on the tab named "WordVBAToolkit".
<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/Setup/ToolkitRibbon.png" alt="Alt Text" style="width:80%; height:auto;">

2. Click ont the icon ```Table from list```.

After completing these steps, the following form will appear:

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TableFromList/TableFromListForm.png" alt="Alt Text" style="width:70%; height:auto;">

## ✨ Features
The **Table from list** tool transforms raw data files into highly customized tables within Word. 

### Dynamic Table Layout & Pagination

* **Custom Dimensions:** Define the exact number of rows and columns per table.
* **Smart Pagination:** The system calculates the total number of words in your CSV and automatically generates the required number of pages, creating new tables as needed to accommodate the entire list without cutting data.
* **Shuffle Option:** A "Randomize" feature allows you to shuffle the entire list of words before generating the table.

### Advanced Border Styling

Detailed border configurations below:

* **Line Style:** Choose from various border patterns including solid lines, dashed, dotted, double lines, and more.
* **Color & Width:** Select specific colors for your borders and adjust their thickness to match your document's design charter.
* **Scope:** Apply these settings to the entire table grid, specific outer borders, or internal cell dividers.

### Bulk Text Formatting

Embedded the Tool #1 to style your imported data instantly:

* **Global Styling:** Apply Bold, Italic, Underline**, font sizes, and text colors to all words in the generated tables in a single click.
* **Consistency:** Ensure every cell in your multi-page table follows the exact same visual standards without manual editing.
* **Live Logic:** Just like the Text Formatter, you can configure these styles before generation, ensuring the output is ready-to-use immediately upon creation.

### CSV Integration

* **Seamless Import:** Simply select your .csv file. The tool parses the list of words efficiently, handling large datasets with ease.
* **File Type Delimiter:** Select the columns delimiter used in your file and the column where your words list is stored.
* **Error Handling:** Built-in checks ensure the file is readable and formatted correctly before attempting to generate the tables.

## 📂 File requierements
For the current version, this tool can only process CSV file at the following format: 
* **CSV UTF-8 (Comma delimited)**
* **CSV (Comma delimited)**
* **CSV (MS-DOS)**

The following format are not supported: 
* **CSV (Macintosh)**

The following columns delimiters are supported: 
* **Semicolon "```;```"**
* **Comma "```:```"**
* **Tabulation "```Tab```"**

This tool take one column of the CSV file, count the number of lines with data and copy each line in a table box. To be compliant with this tool, your CSV file need to follow the following structure: 
* **Row 1:** The first row is used for the header (in green in the following picture). The tool ignore this line.
* **Row 2 onwards:** Here stand your words with no size limitation (in orange in the following picture).
> Notes: The tool may take longer to process large amounts of data.

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TableFromList/WordListArchitecture.png" alt="Alt Text" style="width:70%; height:auto;">

A CSV example is available in the "[File example](https://github.com/BeeniGit/WordVBAToolkit/blob/main/example/CSV_example.csv)" section of the repository.

## 🎯  Uses cases
Once your CSV file is ready and you made your table configuration, you can click on the ```OK``` button and a pop-up will apear when the table generation is complete.

Here are some uses cases examples: 
* Generate a table with 3 columns, 4 rows customs border style (Very large, orange and double-dash line), text in Bold and **no shuffle** option.

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TableFromList/TableFromListNoShuffle.png" alt="Alt Text" style="width:80%; height:auto;">
 
* The final result : 

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TableFromList/TableFromListNoShuffleResult.png" alt="Alt Text" style="width:80%; height:auto;">

* Generate a table with 3 columns, 5 rows customs border style (Medium, black and dotted line), text in Bold and **with shuffle** option.

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TableFromList/TableFromListShuffle.png" alt="Alt Text" style="width:80%; height:auto;">

* The final result : 

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TableFromList/TableFromListShuffleResult.png" alt="Alt Text" style="width:80%; height:auto;">

## ❗ Errors list
All of the errors messages that can occur for this tool are listed below :
* **Please select a CSV file** : This error message appears when you click on the ok button but you did not selec the CSV file.
* **No words found in the CSV file** : This error message appears when the macro could not found any words into the CSV file.
* **Please enter numeric values for the columns and rows** : This error message appears when you enter a non numeric character in the rows and columns fields.
* **Please enter at least 1 columns or rows** : This error message appears when you enter a value less than 1 in the rows and columns fields.
* **Please enter fewer than 30 columns or rows** : This error message appears when you enter a value more than 30 in the rows and columns fields.
* **Please enter numeric values for the words column** : This error message appears when you enter a non numeric character in the words columns fields.
* **Please enter at least 1 columns or rows** : This error message appears when you enter a value less than 1 in the words columns fields.
* **Please enter fewer than 30 columns or rows** : This error message appears when you enter a value more than 30 in the words columns fields.

## ⚠️ Limitations
This tool does not support : 
* **CSV (Macintosh)**