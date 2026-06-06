# Text formatting
*Best for: Styling specific terms, highlighting keywords, or applying complex styles to text strings.*

It allows you to search for a specific character string and apply a combination of styles (Bold, Italic, Font Size, Color, etc.) instantly. A key feature is its ability to distinguish between **partial matches** (formatting text inside a word) and **whole words**, giving you granular control over where changes are applied. 
The built-in **live preview** ensures that you see the exact result before committing changes to the document.

## 🚀 Launch the tool
It's possible to launch the tool into two different ways: 

### Macros section 
1. Open the Macros section Microsoft Word (the ```Developper``` option must be enable) or press ```Alt + F8```.
<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/Setup/MacrosInterface.png" alt="Alt Text" style="width:40%; height:auto;">

2. Select the macro named ```Text_Formatting_Form``` and click on the ```Run``` button.

### Word Ribon
1. In the Microsoft Word ribbon, click on the tab named "WordVBAToolkit".
<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/Setup/ToolkitRibbon.png" alt="Alt Text" style="width:80%; height:auto;">

2. Click ont the icon ```Text formatting```.

After completing these steps, the following form will appear:

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TextFormatting/TextFormattingForm.png" alt="Alt Text" style="width:70%; height:auto;">

## ✨ Features
The *Text Formatting Tool* offers a comprehensive suite of options to customize the appearance of text directly in the Word document. Designed for flexibility, it allows you to modify existing text or insert new styled content seamlessly.

### Input Syntax & Multi-Search

The tool accepts **any standard character** (letters, numbers, symbols) in the search string, with two specifics exceptions: the **semicolon (`;`)** and **spaces (` `)**.

*   **The Separator Rule:** The semicolon (`;`) is reserved as a **multi-search delimiter**.
*   **The space Rule:** The space(` `) is reserved deleted in every strings at the beginning of the processus.
*   **How it works:** If you enter multiple strings separated by semicolons, the tool will process them as a batch operation, applying the selected formatting to **all** listed strings simultaneously.

**Examples:**
*   **Single Search:** Entering `important` will format only the word "important".
*   **Multi-Search:** Entering `important;urgent;note` will automatically find and format "important", "urgent", and "note" in one click.

> **Information:** If you need to search for a literal semicolon character within your text, this current version does not support it.

### Smart Text Selection
Choose how the tool targets your text with a dedicated toggle button:

* **Partial Match:** Applies formatting to a specific character string found within a word (e.g., changing "log" inside "login").

* **Whole Word:** Restricts formatting to complete words only, ensuring partial matches inside larger words are ignored (e.g., changing "log" only when it appears as a standalone word).

### Styling Controls
A complete toolbar is available to define the visual style of your target text:

* **Basic Styles:** Quick toggle buttons for Bold, Italic, and <u>Underline</u>.

* **Font Size:** A dropdown menu to select specific point sizes (e.g., 10pt, 12pt, 14pt, etc.).

* **Text Color:** A color picker dropdown to apply custom text colors from a predefined palette ( black, red,  blue, green, yellow, brown, purple and grey).

* **Ignore font size and color:** An option that allow you to change only the basic style and not apply changes on the font color and size. 

### Dynamic Live Preview
The form includes a real-time preview panel that automatically updates at every options changes.

## 🎯  Uses cases
When all parameters (strings and formatting options) have been enter, you can click on the ```OK``` button and a pop-up will apear when the formatting is complete.

Here are some uses cases examples on a Lorem ipsum text : 
* Search for partial match the strings **"et"** and **"con"**.

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TextFormatting/FormattingPartialMatchWord.png" alt="Alt Text" style="width:80%; height:auto;">

* Search for the perfect match the string **"et"**.

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TextFormatting/FormattingMatchWord.png" alt="Alt Text" style="width:80%; height:auto;">

* Search for the partial match the string **"t"** and ignore modifications of the font size and font color.

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TextFormatting/FormattingNoModifications.png" alt="Alt Text" style="width:80%; height:auto;">

* The final result : 

<img src="https://github.com/BeeniGit/WordVBAToolkit/blob/main/images/TextFormatting/FormattingResult.png" alt="Alt Text" style="width:80%; height:auto;">

## ❗ Errors list
All of the errors messages that can occur for this tool are listed below :
* **No characters in the field** : This error message appears when there are no **characters** or **spaces (` `)** in the user field.

## ⚠️ Limitations
This tool does not support changing the format of these characters : 
* **semicolon (`;`)**
* **spaces (` `)**