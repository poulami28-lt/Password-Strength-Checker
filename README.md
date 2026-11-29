# 🔐 Password Strength Checker

A Python-based password security checker that verifies whether a password has been exposed in known data breaches using the **Have I Been Pwned API**.

## 🚀 Features

- Checks whether a password has appeared in known data breaches.
- Uses SHA-1 hashing to generate a password hash.
- Implements the k-anonymity model to protect password privacy.
- Displays the number of times a password has been found in data breaches.
- Handles API response errors.

## 🛠️ Technologies Used

- **Python**
- **Requests** – For making HTTP requests.
- **Hashlib** – For SHA-1 password hashing.
- **Sys** – For handling command-line arguments.
- **Have I Been Pwned API** – For checking exposed passwords.

## ⚙️ How It Works

1. The user provides a password through the command line.
2. The program generates its SHA-1 hash.
3. It separates the first five characters of the hash from the remaining characters.
4. The first five characters are sent to the Have I Been Pwned API.
5. The API returns matching hash suffixes and their breach counts.
6. The program compares the remaining hash characters and displays the result.

**Privacy:** The original password is never sent to the API. Only the first five characters of its SHA-1 hash are sent.

## 💻 Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/poulami28-lt/Password-Strength-Checker.git
```

**2. Navigate to the project folder**

```bash
cd Password-Strength-Checker
```

**3. Install the required library**

```bash
pip install requests
```

**4. Run the program**

```bash
python password1.py YourPassword
```

Replace `YourPassword` with a password you want to check. Avoid using a real password in shared terminals or screenshots.

## 📌 Sample Output

```text
YourPassword was found 5 times...
you should probably change your password!

done!
```

Or, if no match is found:

```text
YourPassword was NOT found. Carry on!

done!
```

*The numbers above are illustrative; actual results depend on the API.*

## 🎯 Learning Outcomes

- Working with Python modules and libraries.
- Understanding SHA-1 hashing.
- Making API requests using Python.
- Understanding password privacy and k-anonymity.
- Handling HTTP responses and exceptions.

## 👩‍💻 Author

**Poulami Mandal**

GitHub: [poulami28-lt](https://github.com/poulami28-lt)