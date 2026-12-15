# Password Manager (Python + Tkinter)

A simple desktop password manager with a graphical interface, built in Python using Tkinter. Add, look up, list and delete username/password pairs from a small window.

> **Note:** This is a learning project. Passwords are stored in a plain text file and are **not encrypted**. Do not use it to store real passwords.

## Features

- **Add** a username and password
- **Get** the password for a specific username
- **List** all saved username/password pairs
- **Delete** a saved username
- Pop-up messages for success, errors and empty lists
- Input check that stops you from saving empty fields

## Tech Stack

- Python 3
- Tkinter (built-in GUI library, no installation needed)

## Requirements

- Python 3.x installed on your machine

Check your installation with:

```bash
python --version
```

Tkinter comes bundled with Python on Windows and macOS. On some Linux systems you may need to install it:

```bash
sudo apt install python3-tk
```

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/rishabh-pant/Password_Manager.git
   cd Password_Manager
   ```

2. Run the app (replace `main.py` with your file name if different):

   ```bash
   python main.py
   ```

## How to Use

| Button | What it does |
|--------|--------------|
| **Add** | Saves the username and password you typed |
| **Get** | Shows the password for the username you typed |
| **List** | Shows every saved username and password |
| **Delete** | Removes the username you typed |

1. Type a username and password in the fields.
2. Click **Add** to save them.
3. To retrieve one, type only the username and click **Get**.
4. To remove one, type the username and click **Delete**.

## How It Works

- Data is saved in a file called `passwords.txt` in the same folder, one entry per line in the format `username password`.
- The file is created automatically the first time you add an entry.
- **Get**, **List** and **Delete** read the file, and **Delete** rewrites it without the removed user.

## Known Limitations

- Passwords are stored in **plain text**
- Usernames and passwords cannot contain spaces
- The password field shows what you type instead of hiding it

## Future Improvements

- Encrypt stored passwords (for example with the `cryptography` library)
- Hide the password while typing
- Add a master password to open the app
- Add an update/edit option and a password generator
- Use SQLite instead of a text file

## Author

[rishabh-pant](https://github.com/rishabh-pant)
