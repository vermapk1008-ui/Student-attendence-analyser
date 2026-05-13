import os

MIN_ATTENDANCE = 75


# ----------------------------
# STUDENT CLASS
# ----------------------------

class Student:

    def __init__(self, student_id, name):
        self.student_id = student_id
        self.name = name
        self.subjects = {}

    def add_subject(self, subject_name, total_classes, attended_classes):

        self.subjects[subject_name] = {
            "total": total_classes,
            "attended": attended_classes
        }

    def calculate_percentage(self, subject_name):

        subject = self.subjects[subject_name]

        if subject["total"] == 0:
            return 0

        return (subject["attended"] / subject["total"]) * 100

    def shortage_details(self, subject_name):

        percentage = self.calculate_percentage(subject_name)

        if percentage >= MIN_ATTENDANCE:
            return 0

        total = self.subjects[subject_name]["total"]
        attended = self.subjects[subject_name]["attended"]

        extra_classes = 0

        while ((attended + extra_classes) / (total + extra_classes)) * 100 < MIN_ATTENDANCE:
            extra_classes += 1

        return extra_classes

    def generate_report(self):

        print("\n===================================")
        print("      STUDENT ATTENDANCE REPORT")
        print("===================================")

        print(f"Student ID   : {self.student_id}")
        print(f"Student Name : {self.name}")

        for subject in self.subjects:

            total = self.subjects[subject]["total"]
            attended = self.subjects[subject]["attended"]

            percentage = self.calculate_percentage(subject)

            print("\n-----------------------------------")
            print(f"Subject Name      : {subject}")
            print(f"Total Classes     : {total}")
            print(f"Attended Classes  : {attended}")
            print(f"Attendance %      : {percentage:.2f}%")

            if percentage >= MIN_ATTENDANCE:
                print("Status            : ELIGIBLE ✅")
            else:
                shortage = self.shortage_details(subject)

                print("Status            : SHORTAGE ❌")
                print(f"Classes Required  : {shortage}")

        print("===================================\n")


# ----------------------------
# FILE HANDLING
# ----------------------------

FILE_NAME = "students.txt"


def save_student(student):

    with open(FILE_NAME, "a") as file:

        for subject in student.subjects:

            total = student.subjects[subject]["total"]
            attended = student.subjects[subject]["attended"]

            data = (
                f"{student.student_id},"
                f"{student.name},"
                f"{subject},"
                f"{total},"
                f"{attended}\n"
            )

            file.write(data)


def view_all_records():

    if not os.path.exists(FILE_NAME):

        print("\nNo records found.\n")
        return

    print("\n=========== ALL RECORDS ===========\n")

    with open(FILE_NAME, "r") as file:

        records = file.readlines()

        if len(records) == 0:
            print("No data available.\n")
            return

        for record in records:
            print(record.strip())

    print()


# ----------------------------
# LOGIN SYSTEM
# ----------------------------

ADMIN_USERNAME = "admin"
ADMIN_PASSWORD = "1234"


def login():

    print("\n========== LOGIN ==========\n")

    username = input("Enter Username : ")
    password = input("Enter Password : ")

    if username == ADMIN_USERNAME and password == ADMIN_PASSWORD:
        print("\nLogin Successful ✅\n")
        return True

    else:
        print("\nInvalid Username or Password ❌\n")
        return False


# ----------------------------
# MAIN MENU
# ----------------------------

def main():

    if not login():
        return

    while True:

        print("========= MAIN MENU =========")
        print("1. Add Student")
        print("2. View Records")
        print("3. Exit")

        choice = input("\nEnter your choice : ")

        # ---------------- ADD STUDENT ----------------

        if choice == "1":

            student_id = input("\nEnter Student ID : ")
            name = input("Enter Student Name : ")

            student = Student(student_id, name)

            num_subjects = int(input("Enter Number of Subjects : "))

            for i in range(num_subjects):

                print(f"\nEnter Details for Subject {i + 1}")

                subject_name = input("Subject Name : ")

                total_classes = int(input("Total Classes Conducted : "))

                attended_classes = int(input("Classes Attended : "))

                if attended_classes > total_classes:
                    print("Invalid Input! Attended classes cannot exceed total classes.")
                    continue

                student.add_subject(
                    subject_name,
                    total_classes,
                    attended_classes
                )

            student.generate_report()

            save_student(student)

            print("Record Saved Successfully ✅\n")

        # ---------------- VIEW RECORDS ----------------

        elif choice == "2":

            view_all_records()

        # ---------------- EXIT ----------------

        elif choice == "3":

            print("\nThank You...\n")
            break

        else:
            print("\nInvalid Choice ❌\n")


# ----------------------------
# PROGRAM START
# ----------------------------

main()
