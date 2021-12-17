# How to use XReport

## Creating a new template

To add a new template click on the card with the plus icon. This will navigate you to the editor page, and you can start working on your template.

![Add new template](https://github.com/wpmed92/xreport/blob/master/assets/adding_new_template.png)

After you're on the editor screen, you can start with adding a name to your template. Type the name in the input field on top of the form.

![Add new template](https://github.com/wpmed92/xreport/blob/master/assets/enter_title.png)

## Your first component

By clicking on the "plus" button on the bottom of the form, a drop-down menu will open with all the form elements you can choose from.

![Choose a component](https://github.com/wpmed92/xreport/blob/master/assets/choose_a_component.png)

* Text field: simple text input, allows any alphanumerical characters
* Plain text: non-editable text, can be used to show additional information about a question
* Number field: numerical input, allows only numbers
* Calculated field: non-editable, can be used to show the output of a calculation executed in FormScript, for example: `numLymphNodes = numMesorectal + numExtraMesoractal`, where `numLyphNodes` is the scriptAlias for the calculated field, `numMesorectal` and `numExtraMesorectal` are number fields
* Boolean field: a simple checkbox, can be used for "Yes/No" questions
* Single choice field: shows a list of options where only one can be selected
* Dropdown: same as the single choice field, but with a dropdown menu visual appearance
* Multiple choice field: shows a list of options where multiple options can be selected
* Textarea: used to allow the user to input text that may span multiple lines
* Date: used to input date
* Header: used the visually separate sections
* Information: non-editable text, similar to plain text, but it will be only shown if the user clicks on the question mark
* Rating scale: tabular input format, see details later in the tutorial
* Image: provided an url, it will show the image

## Editing a field

To edit or delete a component bring your cursor over it. A pencil and a minus icon will show. Click on the pencil to edit, and on the minus icon to delete the field.

![Edit or delete field](https://github.com/wpmed92/xreport/blob/master/assets/editing_a_field.png)

## Single and multiple choice fields

The following properties are editable:

* Field name: the label which will be visible on the form
* Script alias: the variable name by which we can access a field from FormScript code
* Options: here you can list the options the user can select from for the given single choice, or multiple choice field. The options should be semi-colon separated.

After your modifications click on "Save", then on the "X" icon in the top-right corner of the field editor.

![Single choice field](https://github.com/wpmed92/xreport/blob/master/assets/single_choice_editing.png)

## Rating scale

Rating scales show inputs in tabular format. You can use them to add a grading system, or simply to group questions that logically belong together.

The following properties are editable:

* Script alias: the variable name by which we can access a field from FormScript code
* Title: this is the name of the rating scale
* Values (text): these are the names of the columns, the input values in text format
* Values (scores): these are the scores associated to each column
* Parameters: these are the names of the rows, or you can think of these as the questions the user wants to ask

![Rating scale](https://github.com/wpmed92/xreport/blob/master/assets/table_editing.png)






