
# 📞 Phone Book – Python CLI Contact Manager

A simple command-line phone book application built with Python. It allows users to add contacts, store multiple phone numbers for each contact, search for phone numbers, delete contacts, and count saved contacts.

## 🎯 Problem

Managing contact information manually can become inconvenient when the number of contacts increases.

This project provides a simple command-line solution for organizing contact names and their phone numbers through an interactive menu.

## 🛠️ Project Workflow

The application follows a menu-driven workflow:

1. Display the main menu.
2. Ask the user to select an operation.
3. Execute the selected operation.
4. Display the corresponding result message.
5. Ask whether the user wants to continue.
6. Repeat the process until the user exits.

### Available Operations

| Option | Operation | Description |
|---|---|---|
| 1 | Add Contact | Add a new contact with a name and phone number. |
| 2 | Add Number to Contact | Add another phone number to an existing contact. |
| 3 | Search Phone Number | Find a contact's phone number using their name. |
| 4 | Delete Contact | Remove an existing contact and all associated numbers. |
| 5 | Number of Contacts | Display the total number of saved contacts. |
| 6 | Exit | Terminate the application. |

## 🏆 Results

The application successfully demonstrates basic contact management through a command-line interface.

Implemented functionality includes:

- Adding new contacts.
- Preventing duplicate contact names.
- Adding multiple phone numbers to an existing contact.
- Searching for contacts by name.
- Deleting contacts.
- Counting saved contacts.
- Handling invalid menu selections.

No quantitative performance evaluation is applicable to this project.

## 💡 Key Takeaways

Through developing this project, I practiced:

- Working with Python dictionaries.
- Using lists to store multiple values.
- Implementing CRUD-style operations.
- Handling user input with `input()`.
- Using conditional statements and loops.
- Managing application state.
- Implementing a menu-driven command-line interface.
- Working with basic data structures and control flow.

## ⚠️ Limitations

The current implementation has some limitations:

- **No permanent storage:** Contact information is not saved after the program exits.
- **No phone number validation:** Users can enter phone numbers in any format.
- **Case-sensitive search:** Contact names must match the stored names exactly.
- **Limited input validation:** Empty names and invalid phone number formats are not fully handled.
- **No contact editing:** Existing contact names and phone numbers cannot be modified or updated.
- **No graphical interface:** All interactions take place in the terminal.

## 🛠️ Technologies Used

- Python 3
- Python Dictionaries
- Python Lists
- Command-Line Interface (CLI)
- Git
- GitHub

## ⚙️ Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/aghamohammadrafipardis-tech/phone-book.git
```

### 2. Navigate to the Project Directory

```bash
cd phone-book
```

### 3. Run the Application

```bash
python phonebook.py
```

No external Python packages are required.

## 📖 What I Learned

This project helped me strengthen my Python programming fundamentals, especially:

- Understanding dictionary and list operations.
- Designing a simple interactive application.
- Implementing conditional logic.
- Managing multiple operations through a continuous loop.
- Handling user input and displaying appropriate messages.
- Understanding how data structures can be used in practical applications.

## 🚀 Future Improvements

Possible improvements for future versions include:

- Adding permanent data storage using JSON, CSV, or SQLite.
- Implementing phone number validation.
- Supporting case-insensitive contact searches.
- Adding an option to edit contact information.
- Displaying all saved contacts.
- Adding contact categories and favorites.
- Improving error handling and input validation.
- Developing a graphical user interface (GUI).

## 📁 Project Structure

```text
phone-book/
│
├── phonebook.py    # Main application
│
└── README.md       # Project documentation
```

## ▶️ How to Run

After installing Python 3, run the following command from the project directory:

```bash
python phonebook.py
```

The main menu will appear in the terminal. Select an option from 1 to 6 to manage your contacts.

## 👩‍💻 Author

**Pardis Aghamohammadrafi**
