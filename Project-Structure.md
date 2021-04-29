## Documents ## 
| Name | File | Document id |
| ---- | ---- | ----------- |
| Project structure.pdf | [Project_structure.pdf](uploads/27fa1e273a21e7d8fad6d120dbd49f2b/Project_structure.pdf) | 14.0 |

The libraries we use are javafx, junit and the java api. We use the javafx library to create the gui for the program. Especially javafx.fxml was used along with the Scenebuilder application. The junit library was used to run unit tests for the backend classes and methods. Lastly the java api was used to code the program. We used ArrayList and HashMap to store data and streams to use lambda expressions. To write locally stored files and read them we used java.io. Apart from the java api these are the libraries we used(see picture below).

We have divided backend classes and the frontend classes into two different packages, application and backend. Further the application package contains three packages: exceptions, fileHandling and task. The task package is where the tasks are managed. The gui package is divided into controllers and views. 


```
F:.
│   .gitignore
│   .gitlab-ci.yml
│   pom.xml
│   Readme.md
│   ToDoList.iml
│
├───data
│       .gitkeep
│       mainRegister.ser
│       Readme.md
│
└───src
    ├───main
    │   ├───java
    │   │   └───ntnu
    │   │       └───team1
    │   │           │   Launcher.java
    │   │           │   package-info.java
    │   │           │
    │   │           ├───application
    │   │           │   │   package-info.java
    │   │           │   │
    │   │           │   ├───category
    │   │           │   │       CategoryDialog.java
    │   │           │   │       CategoryListController.java
    │   │           │   │       package-info.java
    │   │           │   │
    │   │           │   ├───helpers
    │   │           │   │       package-info.java
    │   │           │   │       RegisterModifiers.java
    │   │           │   │       StaticMethods.java
    │   │           │   │
    │   │           │   ├───main
    │   │           │   │       App.java
    │   │           │   │       MainApplicationController.java
    │   │           │   │       package-info.java
    │   │           │   │
    │   │           │   └───task
    │   │           │           package-info.java
    │   │           │           ShowByCategoryController.java
    │   │           │           TaskDialog.java
    │   │           │           TaskListController.java
    │   │           │
    │   │           └───backend
    │   │               │   MainRegister.java
    │   │               │   package-info.java
    │   │               │
    │   │               ├───exceptions
    │   │               │       package-info.java
    │   │               │       RemoveException.java
    │   │               │
    │   │               ├───objects
    │   │               │       Category.java
    │   │               │       package-info.java
    │   │               │       Task.java
    │   │               │
    │   │               └───persistence
    │   │                       package-info.java
    │   │                       Read.java
    │   │                       Write.java
    │   │
    │   └───resources
    │       ├───Images
    │       │       addNew.png
    │       │       deleteAll.png
    │       │       edit.png
    │       │       Logo256pxv2.png
    │       │       Logo_Full_res.png
    │       │
    │       └───ntnu
    │           └───team1
    │               └───application
    │                   └───main
    │                       │   MainApplication.fxml
    │                       │
    │                       ├───category
    │                       │       categoryList.fxml
    │                       │
    │                       ├───stylesheets
    │                       │       dialog.css
    │                       │       list.css
    │                       │       MainApplication.css
    │                       │
    │                       └───task
    │                               showByCategory.fxml
    │                               taskList.fxml
    │
    └───test
        └───java
            └───ntnu
                └───team1
                    └───backend
                            MainRegisterTest.java
                            ReadWrite.java
```