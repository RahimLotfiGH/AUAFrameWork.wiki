 Every company or project should have its own naming pattern to help us easily understand the previous concepts and add new concepts to the project. Good and consistent naming creates a good flow in your project, thereby increasing code readability and durability. An important feature of a good framework is having a good naming pattern, which all programmers should follow. In this framework, all components are named, such as: folder, file, class, function, variable, etc.

    "You should name a variable with the same care we do in naming a first-born child" (Uncle Bob in Clean Code). 

Each team must use a specific naming pattern, such that if any file is separated from the project, all programmers can specify the exact address of the file from the file name. For the AUA framework, we have suggested the following naming pattern.

 Tip

Keep in mind that you should always try to use common views for APIs . If you could not get common input, be sure to create a separate ViewModel. In most cases, DTO can usually be used for all CRUD operations and there is no need to build a View Model.

Data Model: PersonDm

When the parameters of services or functions are more than 2, it is better to put it in a model object, Because the parameters of a function are certainly related and follow a concept, it deserves to be given a name.
Data Model has nothing to do with entities and APIs, it is only used to pass parameters internally between functions and services. We use DataModel in order to prevent an increase in the number of input and output parameters in functions and services, and use the abbreviation Dm to prevent the lengthening of class names. FunctionName + Dm .
For example, in the function below, there are three parameters as input:
