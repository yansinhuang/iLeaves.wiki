As the backstage management system is not yet complete, the following operations will be performed by calling the API manually. For details, please refer to the [API document](https://ezbot2.docs.apiary.io/#).

## Apply for a business account
Please fill out this [form](https://docs.google.com/forms/d/e/1FAIpQLSfu9wVBvJsymmLp9niJKw-TEO00D2g0dxOFjwCPFElA9Dwwpw/viewform?usp=sf_link) to request a business account.

## Create a department
- Use `/department/create` to create a department
- If you haven't created an employee, you only need to enter `ubn` and `name`. We will assign the supervisor [later](#Assign a supervisor)

## Create an employee
- Use `/staff/create` to create an employee
- Enter an employee's personal information, assign him/her to a department, and create a default password for them.

## Assign a supervisor
- Use `/department/update` to assign a supervisor, who is also an employee, for a department