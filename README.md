		
import java.util.Scanner;

public class Calculator {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        double num1, num2;
        char op;

        System.out.print("Enter first number: ");
        num1 = sc.nextDouble();

        System.out.print("Enter operator (+, -, *, /): ");
        op = sc.next().charAt(0);

        System.out.print("Enter second number: ");
        num2 = sc.nextDouble();

        switch (op) {
            case '+':
                System.out.println("Answer: " + (num1 + num2));
                break;

            case '-':
                System.out.println("Answer: " + (num1 - num2));
                break;

            case '*':
                System.out.println("Answer: " + (num1 * num2));
                break;

            case '/':
                if (num2 != 0)
                    System.out.println("Answer: " + (num1 / num2));
                else
                    System.out.println("Cannot divide by zero!");
                break;

            default:
                System.out.println("Invalid operator!");
        }

        sc.close();
    }
}
