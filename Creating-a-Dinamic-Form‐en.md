# Creating a Dynamic Form:
This short guide will help you create dynamic forms with my app.

## Screen Location
First, we must locate the two main parts of the screen: the Form Space and the Editing Space:

### Form Space:
This is the left half of the screen dedicated to creating the dynamic form. At first, you will always see a spinner instead of the form until the form configuration is saved (using the Save button).

### Editing Space:
This is the right half of the screen. Here you will find the JSON Editor with its respective input for uploading JSON files and the Validate button. Once the form is verified as valid, the Save button is enabled. The Save button makes the spinner disappear and the form appears, as long as the form meets the requirements of this application. You can find more information about the requirements in [[Configuration JSON structure | Configuration JSON structure]].

![image](https://github.com/user-attachments/assets/ac453546-da52-4c66-bd13-5ecea24fb7c1)

## Creating Forms Quickly

Now you can create forms from the "JSON Editor," but I recommend uploading one of the forms already stored in the following folder: [Data Folder](https://github.com/c2ksoria/technical_test_tandem/tree/main/src/data).

Quick Steps:

* Click the "Upload JSON from your computer" button.
* Find one of the JSON files in the "data" folder and upload it.
* Now the new file is visible in the "JSON Editor." You can make any changes you deem necessary.

* You must validate that the uploaded file meets the necessary requirements: that it is a valid JSON and that it contains the "fileds" and "formTitle" fields. To do this, you must use the "Validate" button.
* If the validation is successful, the "Save" button appears, and when you click it, the uploaded form dynamically appears in the "JSON Editor."

Now you can test each and every validation.

## Alert Messages and Validations

In each of the screens of the "Form Room" and "Edit Room" spaces, we have alert messages; both are used in different situations.

The one located in the "Edit Room" is used to:

* Evaluate valid JSON. The message displayed is similar to the following:
`The uploaded file is not a valid JSON. Expected ',' or '}' after property value in JSON at position 2372 (line 101 column 1)
* Evaluate the existence of the fields "fileds" and "formTitle". The message you see will be similar to this:
`Invalid structure: Field "fields" is missing`

The alert message in the "Form Space" serves another type of function:

* Displays validation error messages when attempting to submit when there are incomplete fields. This would be a general alert for the application and is not customizable. You will see the following message: `Please correct the indicated fields.`
* When the form is successfully submitted: `Form submitted successfully.`
* When the form has been completed with all the rules for each field and the general or global rules, but there was an error on the backend that receives the form. You will see a message similar to this:
`Error submitting the form. Try again.`
* When the general or global rules are not met. These messages are completely dynamically configurable. For example, if two password fields are evaluated, the message could be:
`The passwords do not match.`

Below you can see different alert messages:

![image](https://github.com/user-attachments/assets/01c9645f-b1b6-46fd-b5a9-3411c0e2766d)

![image](https://github.com/user-attachments/assets/643194d6-3823-486a-8867-0ddb0ec955ed)

![image](https://github.com/user-attachments/assets/958b84f5-33ad-46de-9937-60bac9acd 3ac)

![image](https://github.com/user-attachments/assets/97e2ab46-2af6-4ccd-931d-9015a3b76967)

![image](https://github.com/user-attachments/assets/f21322d2-bdac-4b9c-8c42-a71a45598b50)

![image](https://github.com/user-attachments/assets/f1e5b2ed-7403-4199-b3c8-df7e0dd68209)