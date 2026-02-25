# binance-futures-trading-bot
Python-based trading bot for Binance Futures Testnet (USDT-M) that places Market and Limit orders via CLI with input validation, structured logging, and robust error handling.

# Binance Futures Testnet Trading Bot

# Overview
This is a simplified Python trading bot built for Binance Futures Testnet (USDT-M).
It supports Market and Limit orders using CLI input with proper logging and error handling.

  Features
  Place MARKET orders
  Place LIMIT orders
  Supports BUY and SELL sides
  CLI-based input using argparse
  Input validation
  Structured logging to file
  Exception handling for API and network errors

Tech Stack
  Python 3.x
  python-binance
  python-dotenv
  argparse
  logging
Setup Instructions

1. Clone the repository
2. Install dependencies:

   pip install -r requirements.txt

3. Create a `.env` file in the root directory:

   API_KEY_here  = 0gFWA6HjcERKttBmaCk4G987mLKpVq4WCjwMv6shkyWUULAWTRpjn1CMOUDyX6oB
   Api_secret_here = gQ90lnr62rZoXzXidVHx48h6FKEazSunz0VI71cHPEpJy8MCfd1vF8P7reTIUFB0

4. Use Binance Futures Testnet:
   https://testnet.binancefuture.com

# How to Run

# Market Order Example

python abbas.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

#Limit Order Example

python abbas.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 30000

#
Logging

All API requests and responses are logged in:
trading_bot.log


Assumptions
- User has a Binance Futures Testnet account
- API keys are valid and trading permission is enabled
- Sufficient USDT balance is available in testnet account

---
Code- import os
import argparse
import logging
from dotenv import load_dotenv
from binance.client import Client

# Load API keys
load_dotenv()
api_key = os.getenv("API_KEY")
api_secret = os.getenv("API_SECRET")

# Setup logging
logging.basicConfig(
    filename="trading_bot.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

# CLI input
parser = argparse.ArgumentParser()
parser.add_argument("--symbol", required=True)
parser.add_argument("--side", required=True)
parser.add_argument("--type", required=True)
parser.add_argument("--quantity", required=True, type=float)
parser.add_argument("--price", type=float)

args = parser.parse_args()

try:
    client = Client(api_key, api_secret, testnet=True)

    if args.type == "MARKET":
        order = client.futures_create_order(
            symbol=args.symbol,
            side=args.side,
            type="MARKET",
            quantity=args.quantity
        )
    else:
        order = client.futures_create_order(
            symbol=args.symbol,
            side=args.side,
            type="LIMIT",
            quantity=args.quantity,
            price=args.price,
            timeInForce="GTC"
        )

    print("\nOrder Placed Successfully!")
    print("Order ID:", order["orderId"])
    print("Status:", order["status"])
    print("Executed Qty:", order["executedQty"])

    logging.info(f"Order Success: {order}")

except Exception as e:
    print("Error:", e)
    logging.error(f"Order Failed: {e}")
