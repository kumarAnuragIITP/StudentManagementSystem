# 🎓 Student Management System

A Python-based desktop application built using **Tkinter and MongoDB** to efficiently manage student information, academic results, fee records, faculty details, and other institutional data.

## 🛠️ Technologies Used

- Python
- Tkinter (GUI)
- MongoDB & MongoDB Compass
- Pillow
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- PyTorch
- ReportLab

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/kumarAnuragIITP/StudentManagementSystem.git
cd StudentManagementSystem
```

### 2. Install Required Libraries

```bash
pip install pillow pymongo matplotlib seaborn pandas numpy scikit-learn torch reportlab
```

### 3. Configure MongoDB

- Install [MongoDB Community Server](https://www.mongodb.com/try/download/community).
- Install [MongoDB Compass](https://www.mongodb.com/products/tools/compass).
- Open MongoDB Compass and connect using:

```text
mongodb://localhost:27017
```

- Create a database named `student_management`.
- Create the required collections:
  - `users`
  - `students`
  - `faculty`
  - `and other collections`
### 4. Import Database Files

**Important:** Before running the application, import the provided database files from the `database` folder into their corresponding MongoDB collections.

The folder contains initial records, including:

| CSV File | Description |
|---|---|
| `students.csv` | Student information |
| `result.csv` | Student examination results |
| `fees.csv` | Student fee records |
| Other CSV/JSON files | Additional application data |

**Steps to import:**

1. Open MongoDB Compass.
2. Connect to your local MongoDB server.
3. Select the `student_management` database.
4. Open the corresponding collection.
5. Click **Add Data → Import JSON or CSV file**.
6. Select the required file from the project's `database` folder.
7. Choose the appropriate file format (CSV or JSON).
8. Import the records into the matching collection.
9. Repeat the process for all provided database files.

Ensure that collection names match the database configuration used in the application.

### 5. Run the Application

After completing the installation and database configuration, execute:

```bash
python main.py
```

The Student Management System will launch.

## 📌 Requirements

- Python 3.10 or later
- MongoDB Community Server
- MongoDB Compass
- Required Python libraries
- Active MongoDB database connection



## 🔒 Important Notes

- Import all required database files before running the application.
- Ensure MongoDB is running and properly connected.
- Do not rename database files or collections without updating the application configuration.
- Never upload private student information, passwords, or database credentials to a public repository.

---

**Developed using Python, Tkinter, and MongoDB.**
