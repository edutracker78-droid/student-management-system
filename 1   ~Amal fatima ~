// Display all students
void displayStudents(Student s[], int count) {
    if (count == 0) {
        cout << "No student records found.\n";
        return;
    }

    for (int i = 0; i < count; i++) {
        cout << "\nStudent " << i + 1 << endl;
        cout << "Name: " << s[i].name << endl;
        cout << "Roll Number: " << s[i].rollNo << endl;
        cout << "Marks: " << s[i].marks << endl;
        cout << "Attendance: " << s[i].attendance << "%\n";
    }
}

// Search student
void searchStudent(Student s[], int count) {
    int roll;

    cout << "Enter Roll Number to Search: ";
    cin >> roll;

    int index = searchIndex(s, count, roll);

    if (index == -1) {
        cout << "Student not found!\n";
    } else {
        cout << "Name: " << s[index].name << endl;
        cout << "Roll Number: " << s[index].rollNo << endl;
        cout << "Marks: " << s[index].marks << endl;
        cout << "Attendance: " << s[index].attendance << "%\n";
    }
}

// Update student record
void updateStudent(Student s[], int count) {
    int roll;

    cout << "Enter Roll Number to Update: ";
    cin >> roll;

    int index = searchIndex(s, count, roll);

    if (index == -1) {
        cout << "Student not found!\n";
    } else {
        cout << "Enter New Name: ";
        cin >> s[index].name;

        cout << "Enter New Marks: ";
        cin >> s[index].marks;

        cout << "Enter New Attendance: ";
        cin >> s[index].attendance;

        cout << "Record updated successfully!\n";
    }
}
