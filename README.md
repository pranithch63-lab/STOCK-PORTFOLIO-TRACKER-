# Hardcoded dictionary of stock prices
stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 140,
    "AMZN": 130,
    "MSFT": 320
}

total_investment = 0
portfolio = {}

print("=== Stock Portfolio Tracker ===")
print("Type 'done' when finished.\n")

while True:
    stock = input("Enter stock symbol (AAPL, TSLA, etc.): ").upper()

    if stock == "DONE":
        break

    if stock not in stock_prices:
        print("❌ Stock not found in price list!")
        continue

    try:
        quantity = int(input("Enter quantity: "))
    except ValueError:
        print("Please enter a valid number.")
        continue

    cost = stock_prices[stock] * quantity
    total_investment += cost
    portfolio[stock] = portfolio.get(stock, 0) + quantity

    print(f"Added {quantity} shares of {stock} @ ${stock_prices[stock]} each.\n")

# Display results
print("\n==============================")
print("Your Portfolio:")
for stock, qty in portfolio.items():
    print(f"{stock}: {qty} shares")

print("------------------------------")
print(f"Total Investment Value: ${total_investment}")
print("==============================\n")

# Optional: Save to file
save = input("Save result to a text file? (yes/no): ").lower()

if save == "yes":
    with open("portfolio_result.txt", "w") as file:
        file.write("=== Portfolio Summary ===\n")
        for stock, qty in portfolio.items():
            file.write(f"{stock}: {qty} shares\n")
        file.write(f"\nTotal Investment: ${total_investment}\n")

    print("💾 Saved to portfolio_result.txt")
