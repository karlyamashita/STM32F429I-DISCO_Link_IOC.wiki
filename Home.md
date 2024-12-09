### Current Software used
* STM32CubeIDE 1.17.0
* TouchGFX 4.24.1

### Linking the IOC file
When TouchGFX generates code, it doesn't add the IOC file to the STM32CubeIDE project tree. Below is the instructions that will link the IOC file to the STM32CubeIDE project tree

* From STM32CubeIDE, go to File>Import

![file import](https://github.com/user-attachments/assets/2cb1fbbb-00aa-45de-8b9d-e9d79dd9728b)

* Existing Project

![existing_next](https://github.com/user-attachments/assets/b65934bd-f750-4084-8ec6-936cde676c5a)

* Click Browse

![browse](https://github.com/user-attachments/assets/06be6cfc-7c09-40bc-80c0-646ca1e8c29a)

* Go to project path and Select Folder

![Browse_selectFolder](https://github.com/user-attachments/assets/36083a00-6adb-44da-96bf-1e1274a8b845)

* Click Finish

![finish](https://github.com/user-attachments/assets/c6d2809f-81a9-4684-bbad-8878c83bd7ff)

* Expand the Project Tree. You can see that the IOC file is not shown.

![no_ioc_projectTree](https://github.com/user-attachments/assets/cc0660e2-6082-47ac-bda6-d3ca845b54e4)

* In Windows Explorer, go to the project folder and copy IOC file. In the STM32CubeIDE, select the project and paste the IOC file. 

![copypasteioc](https://github.com/user-attachments/assets/855f92cc-4711-42bd-92b5-bb1e0ef1ca13)

* If you try to open the file from STM32CubeIDE, you will get an error. The reason is because the IOC file does not match the project name. The next step will fix the issue.

![invalid_ioc](https://github.com/user-attachments/assets/8ff83578-fa10-4faf-ace6-203a1132990e)

* Select the IOC file and right click to bring up context menu and rename. Be sure to rename the IOC file exactly the same as the project, paying attention to the hyphen/underscore characters.

![renaame_ioc](https://github.com/user-attachments/assets/cbcb8eee-0b3d-45b5-bcc1-bc876780bab7)

* Now you should be able to double click the IOC file and it should open. 


### When modifying the IOC
* You will get an warning due to FreeRTOS setting not correctly set. Click NO so we can fix it.

![warning_USE_NEW_REENTRANT](https://github.com/user-attachments/assets/0bc8ca4d-836a-4b88-bdee-f3dc26b92e42)

* Go to FreeRTOS->Advance Settings. **Enable** USE_NEWLIB_REENTRANT 

![freertos_USE_NEWLIB_REENTRANT](https://github.com/user-attachments/assets/e222ecd8-cf29-4a43-8ff0-0ea29a13b103)

* Now you should be able generate code without any warnings.

### Linking the TouchGFX file

* Navigate to the TouchGFX folder. 

![navigate totouchgfx file](https://github.com/user-attachments/assets/110b4a75-fc7d-4932-9feb-381eea2b1f8b)

* Edit the file in a text editor. Rename the file to the same name as the IOC file that you previously renamed. If you don't rename this line, TouchGFX will fail to generate code.

![rename_line60](https://github.com/user-attachments/assets/787da995-8fa4-4c44-8b4c-baf4830d24a5)

* You can copy/paste the TouchGFX file into the STM32CubeIDE project just like you did with the IOC file.

* Now you can double click the TouchGFX file which will open it in TouchGFX IDE

### Multiple TouchGFX projects
If you have multiple projects that use the same development board, you can't import the projects into STM32CubeIDE at the same time. The reason is because the projects use the same name, even when you created the project in TouchGFX with a different name. 

Yeah, TouchGFX is lame that it doesn't use the name that you created the project with, but instead uses the Development board name. It's been over 4+ years and ST still can't seem to fix this issue.

See this video that shows you how to rename the project to a usable name so you can have multiple instances of projects that use the same development board. https://youtu.be/AizWAlbU4Og?si=zFLwsbVpNUa0qTIo
