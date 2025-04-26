This document instructs how to use the application once running.

## Run the Application
- Follow the steps in [Deployment Documation](https://github.com/dalcovey/CS690-FinalProject-TaskApp/wiki/Deployment-Documentation) to run locally.

## Use the Application
### Main Menu
- Here, you can select between the Vendors, Volunteers, or Events menus. Access the menus by typing a number 1-4 and press <kbd>Enter</kbd>. Alternatively, spelling out "vendors", "volunteers", or "events" and pressing <kbd>Enter</kbd> will also navigate to the same menus.

![image](https://github.com/user-attachments/assets/d96d2159-30af-4fc2-a675-e9f982de8e8e)

### Vendor Menu
- Add a vendor, remove a vendor, list all vendors, or return to the Main Menu. Options are navigated the same way as the Main Menu, typing and pressing enter.

![image](https://github.com/user-attachments/assets/6f4654b1-d31b-4295-b51f-2754f789dbfa)

### Volunteer Menu
- Add a volunteer, remove a volunteer, list all volunteers, or return to the Main Menu. Same method of selecting an option as the Vendor Menu.

![image](https://github.com/user-attachments/assets/922809a0-e245-4336-b1a4-00dae0e525d2)

### Event Menu
- The Event Menu has the same first three options as the other two menus. On top of those options, you may also select to assign a volunteer and/or a vendor to an event. 

![image](https://github.com/user-attachments/assets/8767fae5-6725-4215-9513-d4954e82b10e)

- Adding an Event will ask for both an Event name as well as a date. The date must be in the format of `yyyy-mm-dd`

![image](https://github.com/user-attachments/assets/44f6f2e5-e1e3-4856-b2c0-03c53b3bef91)

- Assigning a volunteer to an event will first ask users to input an event ID, then a Volunteer ID. These IDs can be viewed beforehand by selecting to List Events or List Volunteers. If the IDs entered are valid, a confirmation message will display.

![image](https://github.com/user-attachments/assets/c483c824-8f72-4ed5-9e44-e07556e2c095)

- Assigning a vendor to an event takes similar ID input. Multiple Volunteers and Vendors may be assigned to each Event. 

![image](https://github.com/user-attachments/assets/344b98a0-c751-49d4-b629-3215b765bce5)

- While listing Volunteers only lists Volunteers and Vendors only lists Vendors, listing Events will display each event along with all associated Volunteers and Vendors:

![image](https://github.com/user-attachments/assets/d1030332-789c-46b6-8417-9150ef3e922e)

_Note: All Volunteer, Vendor, and Event information is stored locally in separate .json files kept in the same directory as the application._