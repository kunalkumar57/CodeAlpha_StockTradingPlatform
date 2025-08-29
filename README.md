# CodeAlpha_StockTradingPlatform

   
    import java.util.ArrayList;
    import java.util.HashMap;
    import java.util.List;
    import java.util.Map;
    import java.util.Scanner;
    import java.time.LocalDateTime;
    import java.time.format.DateTimeFormatter;
    
    public class SimpleStockTradingPlatform {
    
        // Inner class to represent a Stock
        static class Stock {
            String name;
            String symbol;
            double price;
    
            public Stock(String name, String symbol, double price) {
                this.name = name;
                this.symbol = symbol;
                this.price = price;
            }
        }
    
        // --- Main data for the platform ---
        private static Map<String, Stock> market = new HashMap<>();
        private static double cashBalance = 10000.00; // Starting cash for the user
        private static Map<String, Integer> portfolio = new HashMap<>(); // Stores owned stocks
        private static List<String> transactionHistory = new ArrayList<>(); // Stores transaction logs
    
        public static void main(String[] args) {
            initializeMarket();
            Scanner scanner = new Scanner(System.in);
    
            while (true) {
                displayMenu();
                System.out.print("Enter your choice: ");
                String choice = scanner.nextLine();
    
                switch (choice) {
                    case "1":
                        displayMarketData();
                        break;
                    case "2":
                        handleBuyOperation(scanner);
                        break;
                    case "3":
                        handleSellOperation(scanner);
                        break;
                    case "4":
                        displayPortfolio();
                        break;
                    case "5":
                        displayTransactionHistory();
                        break;
                    case "6":
                        System.out.println("Exiting platform. Goodbye!");
                        scanner.close();
                        return;
                    default:
                        System.out.println("Invalid choice. Please try again.");
                }
            }
        }
    
        // Sets up the initial stocks
        private static void initializeMarket() {
            market.put("GOOGL", new Stock("Alphabet Inc.", "GOOGL", 150.00));
            market.put("AAPL", new Stock("Apple Inc.", "AAPL", 175.50));
            market.put("TSLA", new Stock("Tesla, Inc.", "TSLA", 220.75));
        }
    
        // Displays the main menu to the user
        private static void displayMenu() {
            System.out.println("\n--- Stock Trading Platform ---");
            System.out.println("1. View Market Data");
            System.out.println("2. Buy Stocks");
            System.out.println("3. Sell Stocks");
            System.out.println("4. View Portfolio");
            System.out.println("5. View Transaction History");
            System.out.println("6. Exit");
        }
    
        // Displays the current stock prices
        private static void displayMarketData() {
            System.out.println("\n--- Live Market Prices ---");
            for (Stock stock : market.values()) {
                System.out.printf("%s (%s): $%.2f%n", stock.name, stock.symbol, stock.price);
            }
        }
    
        // Handles the stock buying process
        private static void handleBuyOperation(Scanner scanner) {
            System.out.print("Enter stock symbol to buy: ");
            String symbol = scanner.nextLine().toUpperCase();
            Stock stockToBuy = market.get(symbol);
    
            if (stockToBuy == null) {
                System.out.println("Stock not found.");
                return;
            }
    
            System.out.print("Enter number of shares to buy: ");
            try {
                int shares = Integer.parseInt(scanner.nextLine());
                double totalCost = shares * stockToBuy.price;
    
                if (cashBalance >= totalCost) {
                    cashBalance -= totalCost;
                    portfolio.put(symbol, portfolio.getOrDefault(symbol, 0) + shares);
                    String log = String.format("[%s] BUY: %d shares of %s at $%.2f",
                        LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")),
                        shares, symbol, stockToBuy.price);
                    transactionHistory.add(log);
                    System.out.printf("Successfully bought %d shares of %s. Remaining balance: $%.2f%n",
                        shares, symbol, cashBalance);
                } else {
                    System.out.println("Insufficient funds.");
                }
            } catch (NumberFormatException e) {
                System.out.println("Invalid number of shares.");
            }
        }
    
        // Handles the stock selling process
        private static void handleSellOperation(Scanner scanner) {
            System.out.print("Enter stock symbol to sell: ");
            String symbol = scanner.nextLine().toUpperCase();
            Stock stockToSell = market.get(symbol);
    
            if (stockToSell == null) {
                System.out.println("Stock not found in the market.");
                return;
            }
    
            System.out.print("Enter number of shares to sell: ");
            try {
                int sharesToSell = Integer.parseInt(scanner.nextLine());
                int ownedShares = portfolio.getOrDefault(symbol, 0);
    
                if (ownedShares >= sharesToSell) {
                    cashBalance += sharesToSell * stockToSell.price;
                    int remainingShares = ownedShares - sharesToSell;
                    portfolio.put(symbol, remainingShares);
                    
                    String log = String.format("[%s] SELL: %d shares of %s at $%.2f",
                        LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")),
                        sharesToSell, symbol, stockToSell.price);
                    transactionHistory.add(log);
    
                    System.out.printf("Successfully sold %d shares of %s. New balance: $%.2f%n",
                        sharesToSell, symbol, cashBalance);
                    
                    if (remainingShares == 0) {
                        portfolio.remove(symbol);
                    }
                } else {
                    System.out.println("You do not own enough shares of " + symbol + ".");
                }
            } catch (NumberFormatException e) {
                System.out.println("Invalid number of shares.");
            }
        }
    
        // Displays the user's current holdings and total value
        private static void displayPortfolio() {
            System.out.println("\n--- Your Portfolio ---");
            System.out.printf("Cash Balance: $%.2f%n", cashBalance);
    
            if (portfolio.isEmpty()) {
                System.out.println("Your portfolio is empty.");
            } else {
                double totalPortfolioValue = 0;
                for (Map.Entry<String, Integer> entry : portfolio.entrySet()) {
                    String symbol = entry.getKey();
                    int shares = entry.getValue();
                    Stock stock = market.get(symbol);
                    double currentValue = shares * stock.price;
                    totalPortfolioValue += currentValue;
                    System.out.printf("%s: %d shares @ $%.2f/share = $%.2f%n",
                        symbol, shares, stock.price, currentValue);
                }
                System.out.printf("Total Portfolio Value: $%.2f%n", totalPortfolioValue);
            }
        }
    
        // Displays a log of all transactions
        private static void displayTransactionHistory() {
            System.out.println("\n--- Transaction History ---");
            if (transactionHistory.isEmpty()) {
                System.out.println("No transactions found.");
            } else {
                for (String log : transactionHistory) {
                    System.out.println(log);
                }
            }
        }
    }





