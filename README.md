# Day-12-java
Single inheritance
import java.util.Scanner;
class Animal
{
void cat()
{
System.out.println("Cat eat Cat eat:");
}
};
class Dog extends Animal
{
void bark()
{
System.out.println("Dog bark Dog Bark!!");
}
}
class Main
{
public static void main(String[] args)
{
    Scanner sc = new Scanner(System.in);
Dog d1 = new Dog();
d1.cat();
d1.bark();
}
}




\
