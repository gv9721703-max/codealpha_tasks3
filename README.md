# codealpha_tasks3
Stock Portfolio Tracker
"""
Stock Portfolio Tracker
------------------------
A simple command-line tool that calculates total investment value
based on manually defined (hardcoded) stock prices.

Key concepts used: dictionary, input/output, basic arithmetic, file handling (optional).
"""

import csv

# ---------------------------------------------------------
# Hardcoded dictionary of stock prices (in USD)
# ---------------------------------------------------------
STOCK_PRICES = {
    "AAPL": 180,
    "TSLA": 250,
    "MSFT": 420,
    "GOOGL": 165,
    "AMZN": 185,
    "NVDA": 118,
    "META": 480,
}


def show_available_stocks():
    """Print the list of stocks the tracker knows the price of."""
    print("\nAvailable stocks and their prices:")
    for symbol, price in STOCK_PRICES.items():
        print(f"  {symbol:<6} -> ${price}")
    print()


def get_portfolio_from_user():
    """
    Ask the user to enter stock names and quantities one by one.
    Returns a dictionary like {"AAPL": 10, "TSLA": 5}.
    """
    portfolio = {}

    print("Enter your stock holdings below.")
    print("Type the stock symbol (e.g. AAPL) and press Enter.")
    print("Type 'done' when you are finished.\n")

    while True:
        symbol = input("Stock symbol: ").strip().upper()

        if symbol == "DONE":
            break

        if symbol not in STOCK_PRICES:
            print(f"  '{symbol}' is not in the price list. Please try again.")
            continue

        qty_input = input(f"Quantity of {symbol}: ").strip()
        try:
            quantity = int(qty_input)
            if quantity <= 0:
                print("  Quantity must be a positive number.")
                continue
        except ValueError:
            print("  Please enter a valid whole number for quantity.")
            continue

        # If the stock is already in the portfolio, add to the existing quantity
        portfolio[symbol] = portfolio.get(symbol, 0) + quantity
        print(f"  Added {quantity} share(s) of {symbol}.\n")

    return portfolio


def calculate_investment(portfolio):
    """
    Given a portfolio dictionary {symbol: quantity}, calculate the value
    of each holding and the total investment.
    Returns (details_list, total_value).
    """
    details = []
    total_value = 0

    for symbol, quantity in portfolio.items():
        price = STOCK_PRICES[symbol]
        value = price * quantity
        total_value += value
        details.append({
            "symbol": symbol,
            "quantity": quantity,
            "price": price,
            "value": value,
        })

    return details, total_value


def display_summary(details, total_value):
    """Print a neat summary table of the portfolio and the total investment."""
    print("\n" + "=" * 45)
    print("PORTFOLIO SUMMARY")
    print("=" * 45)
    print(f"{'Symbol':<8}{'Qty':<8}{'Price':<10}{'Value':<10}")
    print("-" * 45)

    for item in details:
        print(f"{item['symbol']:<8}{item['quantity']:<8}"
              f"${item['price']:<9}${item['value']:<9}")

    print("-" * 45)
    print(f"Total investment value: ${total_value}")
    print("=" * 45 + "\n")


def save_to_txt(details, total_value, filename="portfolio_summary.txt"):
    """Save the portfolio summary to a plain text file."""
    with open(filename, "w") as f:
        f.write("PORTFOLIO SUMMARY\n")
        f.write("=" * 45 + "\n")
        f.write(f"{'Symbol':<8}{'Qty':<8}{'Price':<10}{'Value':<10}\n")
        f.write("-" * 45 + "\n")
        for item in details:
            f.write(f"{item['symbol']:<8}{item['quantity']:<8}"
                     f"${item['price']:<9}${item['value']:<9}\n")
        f.write("-" * 45 + "\n")
        f.write(f"Total investment value: ${total_value}\n")
    print(f"Saved summary to '{filename}'.")


def save_to_csv(details, total_value, filename="portfolio_summary.csv"):
    """Save the portfolio summary to a CSV file."""
    with open(filename, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["Symbol", "Quantity", "Price", "Value"])
        for item in details:
            writer.writerow([item["symbol"], item["quantity"], item["price"], item["value"]])
        writer.writerow([])
        writer.writerow(["Total investment value", "", "", total_value])
    print(f"Saved summary to '{filename}'.")


def handle_file_saving(details, total_value):
    """Ask the user if they want to save the results, and in what format."""
    choice = input("Save results to a file? (y/n): ").strip().lower()
    if choice != "y":
        print("Skipped saving to file.")
        return

    fmt = input("Save as .txt or .csv? ").strip().lower()
    if fmt == "csv":
        save_to_csv(details, total_value)
    elif fmt == "txt":
        save_to_txt(details, total_value)
    else:
        print("Unrecognized format. Skipped saving to file.")


def main():
    print("=" * 45)"""
Stock Portfolio Tracker
------------------------
A simple command-line tool that calculates total investment value
based on manually defined (hardcoded) stock prices.

Key concepts used: dictionary, input/output, basic arithmetic, file handling (optional).
"""

import csv

# ---------------------------------------------------------
# Hardcoded dictionary of stock prices (in USD)
# ---------------------------------------------------------
STOCK_PRICES = {
    "AAPL": 180,
    "TSLA": 250,
    "MSFT": 420,
    "GOOGL": 165,
    "AMZN": 185,
    "NVDA": 118,
    "META": 480,
}


def show_available_stocks():
    """Print the list of stocks the tracker knows the price of."""
    print("\nAvailable stocks and their prices:")
    for symbol, price in STOCK_PRICES.items():
        print(f"  {symbol:<6} -> ${price}")
    print()


def get_portfolio_from_user():
    """
    Ask the user to enter stock names and quantities one by one.
    Returns a dictionary like {"AAPL": 10, "TSLA": 5}.
    """
    portfolio = {}

    print("Enter your stock holdings below.")
    print("Type the stock symbol (e.g. AAPL) and press Enter.")
    print("Type 'done' when you are finished.\n")

    while True:
        symbol = input("Stock symbol: ").strip().upper()

        if symbol == "DONE":
            break

        if symbol not in STOCK_PRICES:
            print(f"  '{symbol}' is not in the price list. Please try again.")
            continue

        qty_input = input(f"Quantity of {symbol}: ").strip()
        try:
            quantity = int(qty_input)
            if quantity <= 0:
                print("  Quantity must be a positive number.")
                continue
        except ValueError:
            print("  Please enter a valid whole number for quantity.")
            continue

        # If the stock is already in the portfolio, add to the existing quantity
        portfolio[symbol] = portfolio.get(symbol, 0) + quantity
        print(f"  Added {quantity} share(s) of {symbol}.\n")

    return portfolio


def calculate_investment(portfolio):
    """
    Given a portfolio dictionary {symbol: quantity}, calculate the value
    of each holding and the total investment.
    Returns (details_list, total_value).
    """
    details = []
    total_value = 0

    for symbol, quantity in portfolio.items():
        price = STOCK_PRICES[symbol]
        value = price * quantity
        total_value += value
        details.append({
            "symbol": symbol,
            "quantity": quantity,
            "price": price,
            "value": value,
        })

    return details, total_value


def display_summary(details, total_value):
    """Print a neat summary table of the portfolio and the total investment."""
    print("\n" + "=" * 45)
    print("PORTFOLIO SUMMARY")
    print("=" * 45)
    print(f"{'Symbol':<8}{'Qty':<8}{'Price':<10}{'Value':<10}")
    print("-" * 45)

    for item in details:
        print(f"{item['symbol']:<8}{item['quantity']:<8}"
              f"${item['price']:<9}${item['value']:<9}")

    print("-" * 45)
    print(f"Total investment value: ${total_value}")
    print("=" * 45 + "\n")


def save_to_txt(details, total_value, filename="portfolio_summary.txt"):
    """Save the portfolio summary to a plain text file."""
    with open(filename, "w") as f:
        f.write("PORTFOLIO SUMMARY\n")
        f.write("=" * 45 + "\n")
        f.write(f"{'Symbol':<8}{'Qty':<8}{'Price':<10}{'Value':<10}\n")
        f.write("-" * 45 + "\n")
        for item in details:
            f.write(f"{item['symbol']:<8}{item['quantity']:<8}"
                     f"${item['price']:<9}${item['value']:<9}\n")
        f.write("-" * 45 + "\n")
        f.write(f"Total investment value: ${total_value}\n")
    print(f"Saved summary to '{filename}'.")


def save_to_csv(details, total_value, filename="portfolio_summary.csv"):
    """Save the portfolio summary to a CSV file."""
    with open(filename, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["Symbol", "Quantity", "Price", "Value"])
        for item in details:
            writer.writerow([item["symbol"], item["quantity"], item["price"], item["value"]])
        writer.writerow([])
        writer.writerow(["Total investment value", "", "", total_value])
    print(f"Saved summary to '{filename}'.")


def handle_file_saving(details, total_value):
    """Ask the user if they want to save the results, and in what format."""
    choice = input("Save results to a file? (y/n): ").strip().lower()
    if choice != "y":
        print("Skipped saving to file.")
        return

    fmt = input("Save as .txt or .csv? ").strip().lower()
    if fmt == "csv":
        save_to_csv(details, total_value)
    elif fmt == "txt":
        save_to_txt(details, total_value)
    else:
        print("Unrecognized format. Skipped saving to file.")


def main():
    print("=" * 45)
    print("      SIMPLE STOCK PORTFOLIO TRACKER")
    print("=" * 45)

    show_available_stocks()

    portfolio = get_portfolio_from_user()

    if not portfolio:
        print("No holdings entered. Exiting.")
        return

    details, total_value = calculate_investment(portfolio)
    display_summary(details, total_value)
    handle_file_saving(details, total_value)


if __name__ == "__main__":
    main()

    print("      SIMPLE STOCK PORTFOLIO TRACKER")
    print("=" * 45)

    show_available_stocks()

    portfolio = get_portfolio_from_user()

    if not portfolio:
        print("No holdings entered. Exiting.")
        return

    details, total_value = calculate_investment(portfolio)
    display_summary(details, total_value)
    handle_file_saving(details, total_value)


if __name__ == "__main__":
    main()

