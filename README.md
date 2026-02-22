# 💴 Currency Recognition System Using Image Processing

Namaste! 🙏 Welcome to the Currency Recognition System.

Have you ever wondered how machines can look at a piece of paper and tell you if it's a 100 Rupee note or a 5 Rupee note? Well, this project does exactly that! Built using **Python**, **OpenCV**, and a simple **Tkinter** GUI, this project uses image processing (specifically Template Matching) to detect the value and origin of a currency note from an image.

## 🤔 What does it do?

- **Identifies Currency:** You upload an image of a currency note, and the system tells you its value (e.g., 100, 500) and its currency name (e.g., INR, USD).
- **Currency Conversion:** If it's an Indian Rupee (INR) note, it gives you the equivalent value in Euro and USD. If it is USD, it converts it to INR and Euro.
- **Visual Feedback:** It draws a bounding box around the matched region and displays the matched template so you can see exactly how the machine made its decision.

## 🛠️ Tech Stack Used

- **Python 3.x** - The backbone of our project.
- **OpenCV (`cv2`)** - The magic wand for all the image processing and template matching.
- **NumPy** - For handling all the array and math operations efficiently.
- **Tkinter** - To create a simple, easy-to-use user interface (GUI).

## 🚀 How to Run this Project Locally

Bhai/Dost, setting this up is super easy. Just follow these steps:

### 1. Install Requirements

Make sure you have Python installed on your system. Open your command prompt (cmd) or terminal and run:

```bash
pip install opencv-python numpy
```

### 2. Set Up the Folders

For the magic to work, the system needs to know what it is looking for. Create two folders in your main project directory:

- `testImages`: Put the images of the notes you want to test here.
- `Dataset`: This is your template database. Inside this folder, structure it like this:
  ```text
  Dataset/
   ├── INR/                <-- Currency Name
   │   ├── 100/            <-- Denomination Value
   │   │   └── front.jpg   <-- Actual template image of the note
   │   └── 500/
   │       └── front.jpg
   └── USD/
       └── 1/
           └── front.jpg
  ```
  _(Make sure the template images in the dataset are cropped nicely to match the prominent patterns on the notes for better accuracy!)._

### 3. Run the App!

All set? Just double-click the `run.bat` file in your project folder.
Or, if you prefer the terminal, run:

```bash
python CurrencyRecognition.py
```

### 4. How to Use

1. The app window will open up.
2. Click on **"Upload Currency Image"** and choose a picture from your `testImages` folder.
3. Click on **"Run Template Matching Currency Recognition"**.
4. Boom! The app will scan your dataset, find a match, and show you the results along with real-time equivalent currency conversions! ✨

## 🤝 Contributing

Feel free to fork this project, add more currencies to the tracker (maybe some Euros, Dirhams or Yen?), improve the logic, and raise a Pull Request. Let's make this project even better together!

Happy Coding! 💻✨
