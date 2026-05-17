# Students-Database-System
This is the Students Database System in C++.
#include <iostream>
#include <fstream>
#include <cstring>
using namespace std;

struct Student
{
    int roll;
    char name[30];
    char className[20];
};

// log-in function
bool login()
{
    char username[20];
    char password[20];

    const char correctUser[] = "admin";
    const char correctPass[] = "1234";

    for (int attempt = 1; attempt <= 3; attempt++)
    {
        cout << "\nLOGIN (" << attempt << "/3)";
        cout << "\nUsername: ";
        cin >> username;
        cout << "Password: ";
        cin >> password;

        if (strcmp(username, correctUser) == 0 &&
            strcmp(password, correctPass) == 0)
        {
            cout << "\nLogin successful!\n";
            return true;
        }
        else
        {
            cout << "\nInvalid credentials!\n";
        }
    }

    cout << "\nToo many failed attempts. Program terminated.\n";

    return false;
}

// add student function
void addStudent()
{
    ofstream file;
    Student s;

    file.open("students.txt", ios::app);

    cout << "\nEnter Roll Number: ";
    cin >> s.roll;

    cin.ignore();
    cout << "Enter Name: ";
    cin.getline(s.name, 30);

    cout << "Enter Class: ";
    cin.getline(s.className, 20);

    file << s.roll << "\t"
         << s.name << "\t"
         << s.className << endl;

    file.close();
    cout << "\nStudent added successfully.\n";
}

// add displayall Function
void displayAll()
{
    ifstream file;
    Student s;

    file.open("students.txt");

    if (!file)
    {
        cout << "\nNo records found.\n";
        return;
    }

    cout << "\nROLL\tNAME\t\tCLASS\n";
    cout << "-----------------------------------\n";

    while (file >> s.roll)
    {
        file.ignore();
        file.getline(s.name, 30, '\t');
        file.getline(s.className, 20);

        cout << s.roll << "\t"
             << s.name << "\t\t"
             << s.className << endl;
    }

    file.close();
}

// add searchStudent function
void searchStudent()
{
    ifstream file;
    Student s;
    int r;
    bool found = false;

    cout << "\nEnter Roll Number to search: ";
    cin >> r;

    file.open("students.txt");

    while (file >> s.roll)
    {
        file.ignore();
        file.getline(s.name, 30, '\t');
        file.getline(s.className, 20);

        if (s.roll == r)
        {
            cout << "\nRecord Found\n";
            cout << "Roll  : " << s.roll << endl;
            cout << "Name  : " << s.name << endl;
            cout << "Class : " << s.className << endl;
            found = true;
            break;
        }
    }

    if (!found)
        cout << "\nStudent not found.\n";

    file.close();
}

// add delete student function
void deleteStudent()
{
    ifstream file;
    ofstream temp;
    Student s;
    int r;

    cout << "\nEnter Roll Number to delete: ";
    cin >> r;

    file.open("students.txt");
    temp.open("temp.txt");

    while (file >> s.roll)
    {
        file.ignore();
        file.getline(s.name, 30, '\t');
        file.getline(s.className, 20);

        if (s.roll != r)
        {
            temp << s.roll << "\t"
                 << s.name << "\t"
                 << s.className << endl;
        }
    }

    file.close();
    temp.close();

    remove("students.txt");
    rename("temp.txt", "students.txt");

    cout << "\nRecord deleted (if existed).\n";
}

// add edit student function
void editStudent()
{
    ifstream file;
    ofstream temp;
    Student s;
    int r;
    bool found = false;

    cout << "\nEnter Roll Number to edit: ";
    cin >> r;

    file.open("students.txt");
    temp.open("temp.txt");

    while (file >> s.roll)
    {
        file.ignore();
        file.getline(s.name, 30, '\t');
        file.getline(s.className, 20);

        if (s.roll == r)
        {
            cout << "\nCurrent Record\n";
            cout << "Name  : " << s.name << endl;
            cout << "Class : " << s.className << endl;

            cin.ignore();
            cout << "\nEnter New Name: ";
            cin.getline(s.name, 30);

            cout << "Enter New Class: ";
            cin.getline(s.className, 20);

            found = true;
        }

        temp << s.roll << "\t"
             << s.name << "\t"
             << s.className << endl;
    }

    file.close();
    temp.close();

    remove("students.txt");
    rename("temp.txt", "students.txt");

    if (found)
        cout << "\nRecord updated successfully.\n";
    else
        cout << "\nStudent not found.\n";
}

// main function
int main()
{
    if (!login())
        return 0;

    int choice;

    do
    {
        cout << "\n==============================";
        cout << "\n STUDENT MANAGEMENT SYSTEM ";
        cout << "\n==============================";
        cout << "\n1. Add Student";
        cout << "\n2. Display All Students";
        cout << "\n3. Search Student";
        cout << "\n4. Delete Student";
        cout << "\n5. Edit Student";
        cout << "\n6. Exit";
        cout << "\n\nEnter choice: ";
        cin >> choice;

        switch (choice)
        {
        case 1:
            addStudent();
            break;
        case 2:
            displayAll();
            break;
        case 3:
            searchStudent();
            break;
        case 4:
            deleteStudent();
            break;
        case 5:
            editStudent();
            break;
        case 6:
            cout << "\nExiting...\n";
            break;
        default:
            cout << "\nInvalid choice.\n";
        }

    } while (choice != 6);

    return 0;
}
