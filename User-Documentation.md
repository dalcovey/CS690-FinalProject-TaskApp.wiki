This document instructs how to use the application once running.

## Run the Application
- Follow the steps in [Deployment Documation](https://github.com/dalcovey/CS690-FinalProject-TaskApp/wiki/Deployment-Documentation) to run locally.

## Use the Application
### Main Menu
- Here, you can select between the Vendors, Volunteers, or Events menus. Access the menus using the arrow keys and press <kbd>Enter</kbd>.

![image](https://github.com/user-attachments/assets/8ac066d5-b868-4929-8733-4d61c665a88b)

### Vendor Menu
- Add a vendor, remove a vendor, list all vendors, or return to the Main Menu. Options are navigated the same way as the Main Menu, using the arrow keys.

![image](https://github.com/user-attachments/assets/6faa6bb7-afa8-4710-b4d5-433d45787008)

### Volunteer Menu
- Add a volunteer, remove a volunteer, list all volunteers, or return to the Main Menu. Same method of selecting an option as the Vendor Menu.

![image](https://github.com/user-attachments/assets/0e67675c-f914-43f0-b2b7-fb723a35b64e)

### Event Menu
- The Event Menu has the same first three options as the other two menus. On top of those options, you may also select to assign a volunteer and/or a vendor to an event. 

![image](https://github.com/user-attachments/assets/0595991a-abae-4de9-9a14-98521c86b46b)

- Adding an Event will ask for both an Event name as well as a date. The date must be in the format of `yyyy-mm-dd`

![image](https://github.com/user-attachments/assets/c217b501-2645-456f-9866-2120e6de1abd)

- Assigning a volunteer to an event will first ask users select an event, then select a volunteer to assign. These IDs can also be viewed beforehand by selecting to List Events or List Volunteers. After successful assignment a confirmation message will display.

![image](https://github.com/user-attachments/assets/f6488f05-9b7f-42db-9e49-4fab8bcfe891)

- Assigning a vendor to an event takes similar ID input. Multiple Volunteers and Vendors may be assigned to each Event. 

![image](https://github.com/user-attachments/assets/d28ed680-2c5b-4d35-8ff3-547bf35fe628)

- While listing Volunteers only lists Volunteers and Vendors only lists Vendors, listing Events will display each event along with all associated Volunteers and Vendors.

_Note: All Volunteer, Vendor, and Event information is stored locally in separate .json files kept in the same directory as the application._