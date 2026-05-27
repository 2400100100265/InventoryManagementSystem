import java.util.*;

// Inventory Management System
public class InventoryManagementSystem {

    // Product Class
    static class Product {
        int productId;
        String productName;
        int quantity;
        double price;

        Product(int productId, String productName, int quantity, double price) {
            this.productId = productId;
            this.productName = productName;
            this.quantity = quantity;
            this.price = price;
        }
    }

    // Transaction Class
    static class Transaction {
        int transactionId;
        String type;
        int productId;
        String productName;
        int quantity;

        Transaction(int transactionId, String type,
                    int productId, String productName, int quantity) {

            this.transactionId = transactionId;
            this.type = type;
            this.productId = productId;
            this.productName = productName;
            this.quantity = quantity;
        }
    }

    static Scanner sc = new Scanner(System.in);

    static HashMap<Integer, Product> inventory = new HashMap<>();
    static ArrayList<Transaction> transactions = new ArrayList<>();

    static int transactionCounter = 1;

    // Add Product
    public static void addProduct() {

        System.out.print("Enter Product ID: ");
        int id = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter Product Name: ");
        String name = sc.nextLine();

        System.out.print("Enter Quantity: ");
        int qty = sc.nextInt();

        System.out.print("Enter Price: ");
        double price = sc.nextDouble();

        Product product = new Product(id, name, qty, price);

        inventory.put(id, product);

        System.out.println("Product Added Successfully!");
    }

    // View Products
    public static void viewProducts() {

        if (inventory.isEmpty()) {
            System.out.println("No Products Available!");
            return;
        }

        System.out.println("\n===== Product List =====");

        for (Product p : inventory.values()) {

            System.out.println("Product ID   : " + p.productId);
            System.out.println("Product Name : " + p.productName);
            System.out.println("Quantity     : " + p.quantity);
            System.out.println("Price        : " + p.price);
            System.out.println("----------------------------");
        }
    }

    // Stock In
    public static void stockIn() {

        System.out.print("Enter Product ID: ");
        int id = sc.nextInt();

        Product p = inventory.get(id);

        if (p == null) {
            System.out.println("Product Not Found!");
            return;
        }

        System.out.print("Enter Quantity to Add: ");
        int qty = sc.nextInt();

        p.quantity += qty;

        transactions.add(new Transaction(
                transactionCounter++,
                "STOCK IN",
                p.productId,
                p.productName,
                qty
        ));

        System.out.println("Stock Updated Successfully!");
    }

    // Stock Out
    public static void stockOut() {

        System.out.print("Enter Product ID: ");
        int id = sc.nextInt();

        Product p = inventory.get(id);

        if (p == null) {
            System.out.println("Product Not Found!");
            return;
        }

        System.out.print("Enter Quantity to Remove: ");
        int qty = sc.nextInt();

        if (qty > p.quantity) {
            System.out.println("Insufficient Stock!");
            return;
        }

        p.quantity -= qty;

        transactions.add(new Transaction(
                transactionCounter++,
                "STOCK OUT",
                p.productId,
                p.productName,
                qty
        ));

        System.out.println("Stock Removed Successfully!");
    }

    // View Transactions
    public static void viewTransactions() {

        if (transactions.isEmpty()) {
            System.out.println("No Transactions Found!");
            return;
        }

        System.out.println("\n===== Transaction History =====");

        for (Transaction t : transactions) {

            System.out.println("Transaction ID : " + t.transactionId);
            System.out.println("Type           : " + t.type);
            System.out.println("Product ID     : " + t.productId);
            System.out.println("Product Name   : " + t.productName);
            System.out.println("Quantity       : " + t.quantity);
            System.out.println("-------------------------------");
        }
    }

    // Search Product
    public static void searchProduct() {

        System.out.print("Enter Product ID to Search: ");
        int id = sc.nextInt();

        Product p = inventory.get(id);

        if (p == null) {
            System.out.println("Product Not Found!");
            return;
        }

        System.out.println("\n===== Product Details =====");
        System.out.println("Product ID   : " + p.productId);
        System.out.println("Product Name : " + p.productName);
        System.out.println("Quantity     : " + p.quantity);
        System.out.println("Price        : " + p.price);
    }

    // Main Method
    public static void main(String[] args) {

        int choice;

        do {

            System.out.println("\n===== Inventory Management System =====");
            System.out.println("1. Add Product");
            System.out.println("2. View Products");
            System.out.println("3. Stock In");
            System.out.println("4. Stock Out");
            System.out.println("5. View Transactions");
            System.out.println("6. Search Product");
            System.out.println("7. Exit");

            System.out.print("Enter Your Choice: ");
            choice = sc.nextInt();

            switch (choice) {

                case 1:
                    addProduct();
                    break;

                case 2:
                    viewProducts();
                    break;

                case 3:
                    stockIn();
                    break;

                case 4:
                    stockOut();
                    break;

                case 5:
                    viewTransactions();
                    break;

                case 6:
                    searchProduct();
                    break;

                case 7:
                    System.out.println("Exiting System...");
                    break;

                default:
                    System.out.println("Invalid Choice!");
            }

        } while (choice != 7);

        sc.close();
    }
}
