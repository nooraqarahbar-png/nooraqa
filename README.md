# nooraqa
java student management

) Student.java
public class Student {
    private int id;
    private String name;
    private String department;
    private double grade;

    public Student(int id, String name, String department, double grade) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.grade = grade;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public void displayStudent() {
        System.out.println("ID: " + id);
        System.out.println("Name: " + name);
        System.out.println("Department: " + department);
        System.out.println("Grade: " + grade);
        System.out.println("-------------------------");
    }
}
2) Login.java
public class Login {

    private String username = "admin";
    private String password = "12345";

    public boolean checkLogin(String user, String pass) {
        return username.equals(user) && password.equals(pass);
    }
}
3) StudentManager.java
import java.util.ArrayList;

public class StudentManager {

    ArrayList<Student> students = new ArrayList<>();

    public void addStudent(Student student) {
        students.add(student);
        System.out.println("Student Added Successfully!");
    }

    public void showStudents() {

        if(students.isEmpty()) {
            System.out.println("No Students Found!");
        }
        else {
            for(Student s : students) {
                s.displayStudent();
            }
        }
    }

    public void searchStudent(int id) {

        for(Student s : students) {

            if(s.getId() == id) {
                System.out.println("Student Found:");
                s.displayStudent();
                return;
            }
        }

        System.out.println("Student Not Found!");
    }
}
4) Main.java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        Login login = new Login();

        System.out.println("===== Noor Aqa Mayar Student System =====");

        System.out.print("Username: ");
        String username = input.next();

        System.out.print("Password: ");
        String password = input.next();


        if(login.checkLogin(username, password)) {

            StudentManager manager = new StudentManager();

            int choice;

            do {

                System.out.println("\n1. Add Student");
                System.out.println("2. Show Students");
                System.out.println("3. Search Student");
                System.out.println("4. Exit");

                System.out.print("Choose: ");
                choice = input.nextInt();


                switch(choice) {

                    case 1:

                        System.out.print("ID: ");
                        int id = input.nextInt();

                        input.nextLine();

                        System.out.print("Name: ");
                        String name = input.nextLine();

                        System.out.print("Department: ");
                        String dep = input.nextLine();

                        System.out.print("Grade: ");
                        double grade = input.nextDouble();


                        Student student =
                        new Student(id, name, dep, grade);

                        manager.addStudent(student);

                        break;


                    case 2:
                        manager.showStudents();
                        break;


                    case 3:

                        System.out.print("Enter ID: ");
                        int searchId = input.nextInt();

                        manager.searchStudent(searchId);

                        break;


                    case 4:
                        System.out.println("Thank You!");
                        break;


                    default:
                        System.out.println("Invalid Choice!");
                }

            } while(choice != 4);


        } else {

            System.out.println("Wrong Username or Password!");

        }

        input.close();
    }
}
5) README.md
# NoorAqaMayar Student Management System

A simple Java console-based project.

## Features
- Login System
- Add Student
- View Students
- Search Student
- Object Oriented Programming

## Language
Java

## Developer
Noor Aqa Mayar