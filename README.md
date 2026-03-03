# academic_management.py

from pathlib import Path

class AcademicManagementSystem:
    
    def __init__(self, directory_path):
        """
        Constructor that initializes the directory.
        Creates the directory if it does not exist.
        """
        self.directory_path = Path(directory_path)
        self.directory_path.mkdir(parents=True, exist_ok=True)
        self.file_path = self.directory_path / "students.txt"

    def store_student_info(self, reg_no, name, level):
        """
        Stores student information inside students.txt
        Appends data without overwriting previous records.
        """
        with self.file_path.open(mode='a', encoding='utf-8') as file:
            file.write(f"RegNo: {reg_no}\n")
            file.write(f"Name: {name}\n")
            file.write(f"Level: {level}\n")
            file.write("------------------\n")

    def read_student_info(self):
        """
        Reads and displays all stored student records.
        Handles case where file does not exist.
        """
        if not self.file_path.exists():
            print("No student records found.")
            return
        
        with self.file_path.open(mode='r', encoding='utf-8') as file:
            content = file.read()
            print("===== STUDENT RECORDS =====")
            print(content)



            
  //file 2



  # main.py

from academic_management import AcademicManagementSystem

# Create object and pass directory path
ams = AcademicManagementSystem("student_data")

# Store at least two student records
ams.store_student_info("2026001", "Mucyo Hirwa", "Level 5")
ams.store_student_info("2026002", "Pacifique Niyonzima", "Level 6")

# Display all stored records
ams.read_student_info()
