# calculator#include <iostream> #include <string> using namespace std;  
  
// Base Class: Person class Person { protected:     string name;     int rollNo;  
  
public:  
    Person(string n, int r) {         name = n;         rollNo = 
r;  
    }  
  
    virtual void displayInfo() {  
        cout << "\n===== Student Information =====\n";         cout << "Name: " << name << endl;         cout << "Roll 
No: " << rollNo << endl;  
    }  
};  
  
// Derived Class: Student class Student : public Person { protected:  
    int totalSubjects;  
    int credits[50];   // Array for subject credits     
char grades[50];   // Array for subject grades  
  
public:  
    Student(string n, int r, int t) : Person(n, r) {         totalSubjects = t;  
    }  
  
    void inputSubjects() {  
        cout << "\nEnter details for " << totalSubjects << " subjects:\n";         
for (int i = 0; i < totalSubjects; i++) {             cout << "Subject " << i + 
1 << " Credit: ";             cin >> credits[i];              cout << "Subject " << i + 1 << " Grade (A/B/C/D/E/F): ";             
cin >> grades[i];  
        }  
    }  
  
    // Accessors  
    int getCredit(int i) { return credits[i]; }     char 
getGrade(int i) { return grades[i]; }     int getTotalSubjects() { return totalSubjects; }  
};  
// Result Class class Result : public Student { public:  
 
 
    Result(string n, int r, int t) : Student(n, r, t) {}  
  
    // Convert Grade to Grade Point (No "O" grade)     int gradeToPoint(char grade) {         switch 
(toupper(grade)) {             case 'A': return 10;             case 'B': return 9;             case 'C': return 8;             case 'D': return 7;             case 'E': return 6;             case 'F': return 0;             default: return 0;  
        }  
    }  
  
    // Polymorphism: overriding displayInfo()     void displayInfo() override {         Person::displayInfo();    
        cout << "Total Subjects: " << totalSubjects << endl;  
    }  
  
    void calculateCGPA() {         int totalCredits = 0;         float weightedSum = 0;         for (int i = 0; i < totalSubjects; i++) {             int gp = 
gradeToPoint(getGrade(i));             weightedSum += gp * 
getCredit(i);             totalCredits += getCredit(i);  
        }  
  
        float cgpa = (float)weightedSum / totalCredits;         cout << "\n===== Final Result =====\n";         cout 
<< "Total Credits: " << totalCredits << endl;         cout 
<< "CGPA: " << cgpa << endl;  
    }  
};  
  
// Main function int main() {     string name;     int rollNo, subjects;  
  
    cout << "===== Student Result Calculator =====\n";     cout << "Enter Student Name: ";     getline(cin, name);     cout << "Enter Roll No: ";     cin >> rollNo;      cout << "Enter Number of Subjects: ";     cin >> subjects;  
  
      
  
// Create Result object  
    Result student(name, rollNo, subjects);  
  
    student.displayInfo();     student.inputSubjects();     student.calculateCGPA();      return 0;  
}  
