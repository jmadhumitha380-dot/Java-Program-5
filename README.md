# Java-Program-5
Practice program
import java.util.Scanner;

class Rectangle {
double length, breadth;

Rectangle(double length, double breadth) {  
    this.length = length;  
    this.breadth = breadth;  
}  

double area() {  
    return length * breadth;  
}

}

public class RectangleArea {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);

System.out.print("Enter length: ");  
    double length = sc.nextDouble();  
    System.out.print("Enter breadth: ");  
    double breadth = sc.nextDouble();  

    Rectangle rectangle = new Rectangle(length, breadth);  
    System.out.println("Area of rectangle = " + rectangle.area());  
    sc.close();  
}

}
Output:

Enter length: 10
Enter breadth: 5
Area of rectangle = 50.0
