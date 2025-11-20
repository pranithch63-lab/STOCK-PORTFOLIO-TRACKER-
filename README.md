import java.util.*;
import java.io.*;

public class StockPortfolioTracker {

    public static void main(String[] args) {

        // Hardcoded dictionary of stock prices
        Map<String, Double> stockPrices = new HashMap<>();
        stockPrices.put("AAPL", 180.0);
        stockPrices.put("TSLA", 250.0);
        stockPrices.put("GOOGL", 140.0);
        stockPrices.put("AMZN", 130.0);
        stockPrices.put("MSFT", 320.0);

        Scanner scanner = new Scanner(System.in);
        double totalInvestment = 0.0;

        System.out.println("=== Stock Portfolio Tracker ===");

        while (true) {
            System.out.print("\nEnter stock symbol (or type 'done' to finish): ");
            String stock = scanner.next().toUpperCase();

            if (stock.equals("DONE")) {
                break;
            }

            if (!stockPrices.containsKey(stock)) {
                System.out.println("❌ Stock not found in price list.");
                continue;
            }

            System.out.print("Enter quantity: ");
            int quantity = scanner.nextInt();

            double price = stockPrices.get(stock);
            double investment = price * quantity;

            System.out.println("Added: " + stock + " x " + quantity + " @ $" + price);
            totalInvestment += investment;
        }

        // Display Result
        System.out.println("\n==============================");
        System.out.println("Total Investment: $" + totalInvestment);
        System.out.println("==============================");

        // Ask to save results
        System.out.print("Save result to a text file? (yes/no): ");
        String save = scanner.next().toLowerCase();

        if (save.equals("yes")) {
            saveToFile(totalInvestment);
            System.out.println("💾 Saved to portfolio_result.txt");
        }

        scanner.close();
    }

    // Save total investment to a .txt file
    public static void saveToFile(double total) {
        try {
            FileWriter writer = new FileWriter("portfolio_result.txt");
            writer.write("Total Investment: $" + total);
            writer.close();
        } catch (IOException e) {
            System.out.println("Error writing to file.");
        }
    }
}
