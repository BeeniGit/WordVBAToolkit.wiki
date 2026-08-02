# Contributing to WordVBAToolkit

Thank you for your interest in improving **WordVBAToolkit**! This project aims to provide robust, user-friendly VBA utilities for Word. Whether you want to fix a bug, add a new formatting option, or create a completely new tool, your contributions are welcome.

## 🏗 Project Architecture

The project is built using standard **VBA UserForms** and **Modules**. Understanding the structure is key before making changes.

*   **UserForms (`.frm`)**: These are the visual interfaces.
    *   `TextForm`: The interface for Tool #1 (Characters formatting).
    *   `TableFromListForm`: The interface for Tool #2 (Table from words list).
    *   `AboutForm`: The interface for the about section of the tools
    *   >**Note**: Each form has a corresponding code-behind file (`.frm` and `.frx`).
*   **Modules (`.bas`)**: These contain the core logic and reusable functions.
    *   `Forms`: Contains the form callout for the macro menu or the Word ribbon
    *   `GenericsFunctions`: Contains shared functions (e.g., color converters, text application logic) used by both tools to ensure consistency.
    *   `TextFormatting`: Logic for text formatting and search string into the word file.
    *   `WordListToTable`: Logic for CSV parsing, generating tables, handling pagination, and drawing borders.

## 🛠 How to Modify the Code

### 1. Softwares requierements 
To contribute, you will need a local installation of the following softwares : 
1.  **Microsoft Word** with the Developer tab enabled
2.  **Office RibbonX Editor** from the git repo of Fernandreu : [Office RibbonX Editor Repo](https://github.com/fernandreu/office-ribbonx-editor)

### 2. Setup Your Environment
*   From blank file  
    1.  Clone the repository or download the source code.
    2.  Open a blank Word document and save it as a .dotm file.
    3.  Press `Alt + F11` to open the **VBA Editor**.
    4.  Go to `File > Import File...` and select the `.frm` and `.bas` files from the project folder.
*   From WordVBAToolkit template
    1.  Clone the repository or download the source code.
    2.  Open the `WordVBAToolkit_template.dotm`.
    3.  Press `Alt + F11` to open the **VBA Editor**.

### 3. Making Changes
*   **UI Changes**: Open the specific UserForm in the editor. You can drag and drop new controls (buttons, labels, comboboxes) from the Toolbox.
    *   *Tip*: Always name your controls logically (e.g., `btnShuffle`, `cmbFontSize`) to keep the code readable.
*   **Logic Changes**: Double-click a control or open a Module to edit the VBA code.
    *   Ensure you adhere to the existing coding style (indentation, variable naming).
    *   If you add a feature to one tool that could be useful for the other, try to use the existing logic into `GenericsFunctions` and generate a specific module for your new tool.
*   If you add a new tool, you need to update the `Forms` file by adding two ways to call your tool. 
    1.   Callout for the Word ribbon 

    ```
    Sub Launch{yourToolName}Form(control As IRibbonControl)
        {yourToolName}.show
    End Sub
    ```

    2.   Callout for the macro section

    ```
    Sub {your_Tool_Name}_Form()
        {yourToolName}.show
    End Sub
    ```
    3. Once you have made these modifications, you need to add the new tool to the ribbon. For this open your word file .dotm with the tool **Office RibbonX Editor**. In the .xml file add the new button to the ribbon using the following structure :
    ```
    <button id="btn{yourToolName}"
            label="{your Tool Name}"
            imageMso="{Word Icon that describe your tool}"
            size="large"
            onAction="Launch{yourToolName}Form" />
    ```

### 4. Testing Your Changes
Before exporting, thoroughly test your modification:
*   Test with edge cases (e.g., empty CSV, very long strings, special characters like `;`).
*   Ensure the "Live Preview" (if applicable) updates correctly.
*   Verify that existing features still work (regression testing).
*   Verify if your tool can be launch in the both ways (macro section and word ribbon).

### 5. Making uses cases examples and screen
Before exporting your code, please make tools screen and example to add to the project:

## 📤 How to Export Code Modifications

GitHub cannot directly read `.dotm` or internal VBA project files. You must export your modified components as text files to commit them.

### Step-by-Step Export Process

1.  **Open the VBA Editor** (`Alt + F11`) in Word with your modified project loaded.
2.  **Select the Component**: In the "Project Explorer" window (usually on the left), click on the specific UserForm or Module you modified.
    *   *Note*: You must export each file individually.
3.  **Export the File**:
    *   Right click (or press `Ctrl + E`).
    *   Navigate to your local clone of the `WordVBAToolkit` repository folder.
    *   **Crucial**: Save the file with the **exact same name** as the original file it is replacing (e.g., `frmTextFormatter.frm`).
    *   Ensure the file type is correct (`.frm` for forms, `.bas` for modules).
4.  **Repeat**: Do this for every file you added or modified.
5.  If you add a new tool and change the ribbon, copy and paste the xml line into the WordVBAToolkit_Ribbon.xml file.
6.  **Template update** : Update the WordVBAToolkit_template with all of your modules and ribbon modifications in the template folder of your local repo.

### 📂 File Structure for Commit
Your local folder should look like this before committing:
```text
/WordVBAToolkit
  ├── /example
  │   ├── CSV_example.csv
  │   ├── Formatting_example.docx
  │   ├── TableFromListNoShuffle_Example.docx
  │   ├── TableFromListShuffle_Example.docx
  │   └── {Newtools} example
  ├── /images
  │   ├── /Setup
  │   │   ├── Setup pictures used for readme and wiki project
  │   │   └── ...
  │   ├── /TableFromList
  │   │   ├── Tool pictures used for readme and wiki project
  │   │   └── ...
  │   ├── /TextFormatting
  │   │   ├── Tool pictures used for readme and wiki project
  │   │   └── ...
  │   └── /{Newtools}
  │       ├── Tool pictures used for readme and wiki project
  │       └── ...
  ├── /src
  │   ├── /forms
  │   │   ├── AboutForm.frm
  │   │   ├── AboutForm.frx (Auto-generated binary resource file, mandatory)
  │   │   ├── TableFromListForm.frm
  │   │   ├── TableFromListForm.frx (Auto-generated binary resource file, mandatory)
  │   │   ├── TableFromListForm.frm
  │   │   ├── TableFromListForm.frx (Auto-generated binary resource file, mandatory)
  │   │   ├── {Newtools}.frm
  │   │   └── {Newtools}.frx (Auto-generated binary resource file, mandatory)
  │   ├── /modules
  │   │   ├── Config.bas
  │   │   ├── Config_Ribbon.bas
  │   │   ├── Forms.bas
  │   │   ├── GenericsFunctions.bas
  │   │   ├── TextFormatting.bas
  │   │   ├── WordListToTable.bas
  │   │   └── {Newtools}.bas 
  │   └── /ribbon
  │       └── WordVBAToolkit_Ribbon.xml
  ├── /template
  │   └── WordVBAToolkit_template.dotm
  ├── LICENSE
  └── README.md
```
> Important: Do not forget the `.frx` files associated with UserForms. These contain the binary data for images and control properties. Without them, the form may appear broken when imported by others.

## 🚀 Submitting Your Contribution
1.  Commit: Commit your exported `.frm`, `.frx`, and `.bas` files to your local Git branch.
```bash
git add src/*.frm src/*.frx src/*.bas
git commit -m "feat: added shuffle option to CSV importer"
```
2.  Push: Push your branch to your forked repository.
3.  Pull Request: Open a Pull Request (PR) against the **main** branch of the original repository.
   *  Describe clearly what you changed.
   *  Include screenshots of the new UI if applicable.
   *  Explain how to test the new feature.

❓ Need Help?
If you are unsure about the architecture or how to export a specific component, please open an Issue on GitHub with the label `question` before starting your work. We are happy to guide you!