## Functional
- Persisting data entered by the user (use case 5.1)
- Authentication & Authorization
  - The application distinguishes between applicants and recruiters.
  - It’s impossible to submit an application without first registering at the web site. A registered and logged in user can submit a job application.
- Job application
  - Must contain personal information, competence profile and availability.
  - Not for a specific position
- Applications can be sorted according to different attributes.
- Applications have three states. Accepted, rejected or unhandled.
- Must be compatible with Edge, Firefox, Chrome and Safari.
- Must be a cloud application
- It must be easy to later develop a mobile application, which can manage the recruiter’s use cases.
- Error handling
  - Always present an appropriate error message to the user.
- All functionality described in use case 5.1, 5.2 and 5.4 must have a browser view
- Data migration. 
  - All data in the existing DB must exist in the new DB. You must explain how you handle lacking data, for example a user without a password, but you don’t have to implement that.
### Use case 5.1
- Create an account. 
  - If a field is empty, the system must notify the user and return the same form.
  - Registers the created account
  - Display a confirmation message
### Use case 5.2
- Login
  - If a field is missing, the system returns the same form with an appropriate error message.
  - If the system can not authenticate the actor, it tells that the login failed
  - Upon success show the originally requested page.
### Use case 5.3 (optional)
- Job application requirements 
  - Applicant chooses an area of expertise from a list, specifying time of experience.
  - System records the data and presents it
  - Above is repeated until applicant is satisfied
  - Applicant specifies availability periods.
  - System records the data and presents it.
  - Repeated until applicant is satisfied
  - System presents all the information
  - Applicant confirm application or cancel
  - System register the application and display a confirmation message.
### Use case 5.4
- List all applicants
  - The recruiter chooses to list all applications
  - View with all applications showing full name of applicant and application status. The status is either accepted, rejected or unhandled.
## Non-functional (All requirements that do not concern what the program should do, but how it should work are non-functional requirements)
- Packaging
  - Main code will be available in a Github repository
  - Code will be well documented with correct doc-comments for the language used.
  - Live application will be available by deployment in a cloud service
- Security Requirements
  - It should not be able to access and modify data in a forbidden manner. Examples of this would be a non authenticated user accessing the database or a user with wrong authentication accessing data they shouldn’t.
  - Always make verification checks on data inputted from the user.
- Design goals
  - Code should follow one standard layer architecture.
  - The components should have low coupling and high cohesion
  - The components should be constructed so that it is easy to add additional functions, such as when the database receives additional tables or tables receive additional columns.
  - Functions should be created in a way that they accept generic data and produces generic data, thus allowing for reusability in other projects.
  - Responsive design with basic framework for mobile application view
