# BSCS-NACINO-JUSTINE-KYLE-GENERICS-AND-ARRAY-LIST-ACTIVITIES

Justine Kyle Nacino          BSCS 1

•Array List hands on 


import java.util.ArrayList;

public class FruitLoopPractice {
    public static void main(String[] args) {
        
        ArrayList<String> fruits = new ArrayList<>();
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Mango");
        fruits.add("Orange");

       
        System.out.println("Fruits with indices:");
        for (int i = 0; i < fruits.size(); i++) {
            System.out.println("Index " + i + ": " + fruits.get(i));
        }

        
        System.out.println("\nFruits in uppercase:");
        for (String fruit : fruits) {
            System.out.println(fruit.toUpperCase());
        }
    }
}





•Generics hands on 



class Storage<T> {
    private T item;

    public void setItem(T item) {
        this.item = item;
    }

    public T getItem() {
        return item;
    }
}

public class GenericStorageContainer {
    public static void main(String[] args) {
        
        Storage<String> stringStorage = new Storage<>();
        stringStorage.setItem("Java Generics are powerful!");
        System.out.println("String Storage: " + stringStorage.getItem());

        
        Storage<Integer> integerStorage = new Storage<>();
        integerStorage.setItem(2026);
        System.out.println("Integer Storage: " + integerStorage.getItem());

        
    }
}
