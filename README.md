# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

<img width="850" height="235" alt="647325193-248a9a69-77f9-4bc2-8136-66062071cbe6" src="https://github.com/user-attachments/assets/c9b89f8f-a75c-4dce-a042-2d95fb139924" />


## COMMAND AND OUTPUT

Remove the directory "my-folder"

<img width="900" height="278" alt="647325270-24891c6f-ca80-4bed-9e94-2c4b82273a7b" src="https://github.com/user-attachments/assets/3897bd29-ec2e-40d7-a6b6-350e50ada045" />


## COMMAND AND OUTPUT

Create the file Rose.txt

<img width="876" height="383" alt="647325461-282b3977-158f-42ae-b555-53d867dcccd2" src="https://github.com/user-attachments/assets/a03f2a86-a64d-4a66-b120-9b7d2bbf71f0" />


## COMMAND AND OUTPUT
Create the file hello.txt using echo and redirection

<img width="955" height="215" alt="647325626-f38750ac-312d-4fbb-95bd-cad78d4ddb25" src="https://github.com/user-attachments/assets/ad9ba157-4548-420b-839a-3fb0dfa91595" />


## COMMAND AND OUTPUT
Copy the file hello.txt into the file hello1.txt

<img width="875" height="217" alt="647325824-6a3cf721-bd14-4d1f-89e9-bf890d3f2d57" src="https://github.com/user-attachments/assets/748ac7f9-6b14-4c2e-80a9-61aee8f812c6" />


## COMMAND AND OUTPUT

Remove the file hello1.txt

<img width="875" height="217" alt="647325984-1035b213-1d35-440d-b13f-66608b4382d0" src="https://github.com/user-attachments/assets/60779ec1-7d5d-4d16-8dfe-9298dee499a2" />


## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory

<img width="761" height="902" alt="647326108-79b0ad62-62e5-41fa-ae10-a7b35bbda33d" src="https://github.com/user-attachments/assets/e831a8ee-c899-4a85-a152-2cdaa4ac7625" />


## COMMAND AND OUTPUT

List out all the associated file extensions 

<img width="767" height="821" alt="647326207-6fd17ce3-d0f1-411c-9a34-12b0850ae129" src="https://github.com/user-attachments/assets/c8bc1dbd-f6f1-4188-b415-fa83fc76531c" />


## COMMAND AND OUTPUT

Compare the file hello.txt and rose.txt

<img width="945" height="276" alt="647326664-0e382c47-5499-4624-a908-9596e76c9b98" src="https://github.com/user-attachments/assets/d69b400c-f65a-4ba3-b727-4df4ffc10086" />


## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

```

@echo off
set name=John
echo Hello, %name%
pause

```
## OUTPUT

<img width="823" height="103" alt="647326859-6c05af10-2fe3-4f3f-bf02-77f37c15d93e" src="https://github.com/user-attachments/assets/9d4acb73-7e45-4345-8c9b-f75c62187bd4" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

```
@echo off
:START

set /p num=Enter a number: 

set /a rem=%num% %% 2

if %rem%==0 (
    echo The number is Even
) else (
    echo The number is Odd
)

set /p choice=Do you want to continue (Y/N)? 

if /I "%choice%"=="Y" goto START
if /I "%choice%"=="N" goto END

echo Invalid Input
goto START

:END
echo Thank You
pause

```
## OUTPUT

<img width="920" height="235" alt="647327009-3884b7e7-268b-43ab-8bf7-20ee144e74ad" src="https://github.com/user-attachments/assets/daf95daa-f3d0-4bea-b0d9-1d4bc3cef0a3" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.

```
@echo off

for /L %%i in (1,1,5) do (
    echo Number: %%i
)

pause

```
## OUTPUT

<img width="877" height="205" alt="647327169-13661c60-a1d2-4290-bdf8-b58659263667" src="https://github.com/user-attachments/assets/d6376fdf-f983-4a7b-947d-3917943ca241" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

```
@echo off

if exist sample.txt (
    echo sample.txt exists
) else (
    echo sample.txt does not exist
)

pause
```
## OUTPUT

<img width="872" height="110" alt="647327567-9e144503-2532-4d5c-a4b4-76e561eeeda4" src="https://github.com/user-attachments/assets/3de8c752-ed26-4f8a-a15c-46102c7a3e51" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.
```
@echo off

:MENU
echo ====================
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
echo ====================

set /p choice=Enter your choice: 

if %choice%==1 goto HELLO
if %choice%==2 goto CREATE
if %choice%==3 goto EXIT
echo Invalid Choice
goto MENU

:HELLO
echo Hello, World!
pause
goto MENU

:CREATE
echo This is a new file > newfile.txt
echo File Created
pause
goto MENU

:EXIT
echo Goodbye
pause
exit

```
## OUTPUT

<img width="798" height="652" alt="647327618-e26494f4-3a05-43b6-909a-532c23d655f7" src="https://github.com/user-attachments/assets/2a7f1fa4-edef-413e-af6d-bf2629023139" />


# RESULT:
The commands/batch files are executed successfully.

