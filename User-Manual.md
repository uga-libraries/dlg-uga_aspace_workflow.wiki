# Quick Start
1. Install the program by downloading the .exe file from the latest [release](https://github.com/uga-libraries/dlg-uga_aspace_workflow/releases)
2. Follow the on-screen instructions to install the application, then run it.
3. Login to your local ArchivesSpace instance with your ArchivesSpace credentials, including your username, password, and API URL
4. Enter the barcodes or top container URIs in the left column, separated by newline (enter) of the archival objects you want retrieved and parsed
5. Select your repository (click SAVE to remember this selection)
6. Select the ASpace>DLG Template file that will be used to copy to make the new spreadsheet. This will be saved.
7. Select START
8. The GUI may go unresponsive if there are a lot of archival objects. Let it run until the START button is active.
9. Select Open Output Folder to find the new spreadsheet

# Process

## ArchivesSpace Login
Upon starting the application, the user must first log in to their ArchivesSpace instance, entering the following info:
- ArchivesSpace username (not saved to defaults)
- ArchivesSpace password (not saved to defaults)
- ArchivesSpace API URL (saved to defaults)

![ArchivesSpace_login_popup](https://github.com/uga-libraries/dlg-uga_aspace_workflow/assets/62658840/f262661b-332f-4819-8497-bf4639ff43f7)

Click "Save and Continue" to login and continue to the main screen. Your username and password will not be saved next time you log in, but your API URL will be saved. If there are any errors with logging in, a popup screen should appear displaying the error. Contact your local system administrator or create an [issue](https://github.com/uga-libraries/dlg-uga_aspace_workflow/issues) for help troubleshooting any errors. See example error below:

![ArchivesSpace_login_error_message](https://github.com/uga-libraries/dlg-uga_aspace_workflow/assets/62658840/6b3102f5-0693-43ad-9433-775bb7ee8c5a)

## Main Screen
Here is where you will enter your barcodes, select your ArchivesSpace repository, and your spreadsheet template file. First, enter the barcodes of the top containers OR the top container URIs found in ArchivesSpace in the "Enter Barcodes or Top Container URIs" box, separated by newline.

![Enter_barcodes_or_top_container_uris_box_highlighted](https://github.com/uga-libraries/dlg-uga_aspace_workflow/assets/62658840/e38c7d2d-5dde-4441-9db1-054b4f7e50cb)

Next, select your repository from the drop-down menu. This list is automatically generated when you login to ArchivesSpace. Click "SAVE" to save this selection to your default.

![select_repo_from_dropdown](https://github.com/uga-libraries/dlg-uga_aspace_workflow/assets/62658840/25d09404-4ebc-4a04-8871-762e48e62d52)

Either click "Select ASpace>DLG Template" and select the spreadsheet template from the File Explorer or fill in the filepath in the blank box. Only .xlsx file types are allowed and will appear if you select to browse via the file explorer.

![select_spreadsheet_template_file](https://github.com/uga-libraries/dlg-uga_aspace_workflow/assets/62658840/5a066db0-6094-494c-9892-1659e6c12d60)

Click "START" to begin the process. The application will print out statements of what archival objects it has found and is populating in the spreadsheet in the Console window below. If there are any errors with particular archival objects, you will see a question mark at the end of the generated DLG ID

![run_aspace_dlg_spreadsheet_generator-001](https://github.com/uga-libraries/dlg-uga_aspace_workflow/assets/62658840/4ffbfac0-88b4-4528-9e1b-4ce5684552c5)

To see the spreadsheet that was generated, select "Open Output Folder". It will open File Explorer to the folder where the new spreadsheet is found.

![output_folder_with_spreadsheet](https://github.com/uga-libraries/dlg-uga_aspace_workflow/assets/62658840/7fd5bf1b-5228-4bfd-9c43-ae742c9bb526)

## Defaults
The following settings can be set to save for a user after they select an option:

- ArchivesSpace API URL
- ArchivesSpace Repository (must click "SAVE")
- ASpace>DLG Template file

The output folder where new spreadsheets are generated defaults to "output_files" folder generated when first running the application. This folder exists on the same file level as the program files.
