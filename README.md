 GUI ATM System (C++ & Qt)

Overview
This is a GUI-based ATM project developed using C++ and Qt.  
It simulates a basic ATM system where users can log in using a PIN and perform standard banking operations such as:

- Check balance  
- Deposit money  
- Withdraw money  
- Logout

The project separates banking logic (Account class) from user interface logic (MainWindow class).



 Features
- PIN-based authentication  
- Secure balance management  
- Deposit and withdraw operations  
- Graphical user interface with buttons and dialogs  



Project Structure
- account.h / account.cpp → Handles bank account logic
- mainwindow.h / mainwindow.cpp → Handles GUI and button actions 
- main.cpp → Entry point, launches the application



 How to Run
1. Install Qt Creator (recommended)  
2. Open the project folder in Qt Creator 
3. Build and run the project  
4. Use default PIN: 1234 and starting balance: 5000



 Note
- Core C++ logic can work in any IDE, but GUI requires Qt framework.  
- Buttons are disabled before login to ensure security.



Author
Abira Farooqi

