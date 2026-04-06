# java6_18
class Calculation { 
    // Method Overloading (Compile-time Polymorphism)     void area(int side) { 
        System.out.println("Area of Square: " + (side * side)); 
    } 
 
    void area(int length, int breadth) { 
        System.out.println("Area of Rectangle: " + (length * breadth)); 
    } 
} 
 
class Shape { 
     
    void draw() { 
        System.out.println("Drawing a generic shape..."); 
    } 
} 
 
class Circle extends Shape { 
    @Override     void draw() { 
        System.out.println("Drawing a Circle."); 
    } 
} 
 
public class Pract10 { 
    public static void main(String[] args) { 
         
        Calculation calc = new Calculation();         calc.area(5);          // Calls 1-parameter version         calc.area(5, 10);      // Calls 2-parameter version 
 
        System.out.println("-------------------------"); 
 
         
        Shape myShape;  
         
        myShape = new Shape(); 
        myShape.draw();         
 
        myShape = new Circle();  
        myShape.draw();         
    } 
} 
 
 
  
 
 
 
