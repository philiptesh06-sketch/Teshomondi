#include <iostream>
#include <string>
using namespace std;

// Abstract base class
class Employee {
protected:
    string firstName, lastName;
    char initial;

public:
    Employee(string f, char i, string l) 
        : firstName(f), initial(i), lastName(l) {}

    virtual double earnings() = 0; // Pure virtual function
    virtual void display() {
        cout << firstName << " " << initial << " " << lastName;
    }
};

// Derived class: SalaryEmployee
class SalaryEmployee : public Employee {
private:
    double monthlySalary;

public:
    SalaryEmployee(string f, char i, string l, double sal) 
        : Employee(f, i, l), monthlySalary(sal) {}

    double earnings() override { return monthlySalary; }

    void display() override {
        Employee::display();
        cout << " (Salary: " << earnings() << ")";
    }
};

// Derived class: HourlyEmployee
class HourlyEmployee : public Employee {
private:
    double wageRate;
    double hoursWorked;

public:
    HourlyEmployee(string f, char i, string l, double wage, double hours) 
        : Employee(f, i, l), wageRate(wage), hoursWorked(hours) {}

    double earnings() override { return wageRate * hoursWorked; }

    void display() override {
        Employee::display();
        cout << " (Hourly earnings: " << earnings() << ")";
    }
};

// Application file to test
int main() {
    SalaryEmployee sEmp("John", 'A', "Doe", 5000);
    HourlyEmployee hEmp("Jane", 'B', "Smith", 20, 160);

    sEmp.display();
    cout << endl;
    hEmp.display();
    cout << endl;

    return 0;
}
