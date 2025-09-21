# Hotel-Management-OOP-Project

This is a Hotel Management tool developed and customized by **Vishwajeet Darekar**.  
It can be used to manage activities like:
- Storing customer details  
- Booking rooms of four different types  
- Ordering food for particular rooms  
- Unbooking rooms and generating the bill  

It also allows checking room features and availability. The program is menu-driven and runs until the user exits.  

File handling has been used to store the current status of the hotel (customer details, booked rooms, food ordered) in a file once the program exits so that when we restart the program, the old details are not lost.  
- The program reads the file at startup to restore the hotel’s state.  
- Writing to the file is done in a **separate thread** for efficiency.  
- A **user-defined exception** is thrown if a user tries to book an already allotted room.  
- Exception handling is properly implemented for unexpected errors.  

---

### 🛠️ Topics Covered
- Classes and Objects  
- Inheritance  
- File Handling with Objects  
- ArrayList  
- Interface Implementation  
- User-defined Exceptions and Exception Handling  

---

### 👨‍💻 Developer
**Vishwajeet Darekar**  
📧 [darekarvishwajeet@gmail.com]  
💻 Passionate about Java, OOPs, and software development.  

---

### 📌 Note
This project was originally an open-source learning project and has been **modified, maintained, and documented by Vishwajeet Darekar** for educational purposes and GitHub portfolio demonstration.
