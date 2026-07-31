# QR Code Generator using Python

A simple and beginner-friendly Python project that generates a **QR Code** for any URL entered by the user. The generated QR code is displayed directly in a Jupyter Notebook using the `qrcode` library.

---

## 📌 Project Overview

This project demonstrates how to create QR codes in Python with just a few lines of code. Users simply enter a URL, and the application generates a scannable QR code instantly.

This project is ideal for beginners learning Python, external libraries, and basic user input handling.

---

## 🚀 Features

* Generate QR codes for any valid URL
* Simple and easy-to-understand Python code
* Displays the QR code directly in Jupyter Notebook
* Lightweight and beginner-friendly
* Uses the popular `qrcode` Python library

---

## 🛠️ Technologies Used

* Python 3.x
* qrcode Library
* Pillow (Image Processing)
* Jupyter Notebook

---

## 📂 Project Structure

```text
QR-Code-Generator/
│
├── QR_Code_Generator.ipynb
├── README.md
└── requirements.txt
```

---

## 📦 Installation

### Clone the repository

```bash
git clone https://github.com/your-username/QR-Code-Generator.git
```

Navigate to the project folder

```bash
cd QR-Code-Generator
```

Install the required libraries

```bash
pip install qrcode[pil]
```

or

```bash
pip install qrcode pillow
```

---

## ▶️ How to Run

Run the Jupyter Notebook and execute the code.

When prompted, enter a URL.

Example:

```text
Enter the URL:
https://www.github.com
```

The program will generate and display a QR code.

Output:

```text
QR Code was generated!!
```

---

## 💻 Sample Code

```python
import qrcode

URL = input("Enter the URL: ").strip()

qr = qrcode.QRCode()
qr.add_data(URL)

img = qr.make_image()
img.show()
```

---

## 🎯 Learning Outcomes

Through this project, I learned:

* Working with third-party Python libraries
* Taking user input
* Creating QR codes programmatically
* Displaying images in Jupyter Notebook
* Building simple automation projects

---

## 🔮 Future Improvements

* Save QR code automatically as a PNG image
* Allow users to specify the filename
* Generate coloured QR codes
* Add a company logo inside the QR code
* Create a desktop GUI using Tkinter
* Build a web version using Streamlit or Flask
* Generate QR codes for text, emails, phone numbers, and Wi-Fi credentials

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

If you'd like to improve this project, feel free to fork the repository and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

It helps others discover the project and motivates me to build more Python and Data Analytics projects.
