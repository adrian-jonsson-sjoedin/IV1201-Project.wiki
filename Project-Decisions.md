## Version Control
GitHub: Development is created as issues which we create branches for. Create pull requests and first merge into main-dev and then when tests are passed we can merge into main. Pull request needs to be approved by one other project member. 
## Workflow
Create issues in GitHub of things needing to be implemented. Try to keep every issue as specific as possible and to just one functionality. When done, create a pull request and start on the next issue.
## IDE
Visual Studio Code. Don’t format on save since that can create merge conflicts. Make sure to have the extension Live Share installed.
## Build Tools
Node.js
## Code Styles
Function and variables should named after exactly what they do. No abbreviation. If a function name is to long it most likely do to much. Follow Java convention. 

JSdoc should exist for all functions, even private functions. During development it is okay to have inline comments but they should later be removed.

The files in the client should use PascalCase while the files in the server uses camelCase.
The file structure in the client should follow the MVP pattern.

Views can have index files for easy export of components to the presenter.

## Decisions regarding servers and frameworks
Client side rendering with a monolithic architecture. 

Express.js
Sequelize for database management 

Sequelize-auto to auto generate database models

JavaScript with React

Jest - for testing of javascript code (potentially)
MVP/MVC

MySQL - for the database

React-Bootstrap for styling. Easy and the focus on this course isn’t on design 

React-Router for page navigation. William have used it before

First write in normal JavaScript, when everything works we might rewrite it with Recoil for state management.
