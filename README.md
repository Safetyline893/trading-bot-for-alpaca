add_executable(crypto_bot alpaca_crypto_bot.cpp)

# Link libraries
target_link_libraries(crypto_bot 
    ${CURL_LIBRARIES} 
    ${JSONCPP_LIBRARIES}
    pthread
)

# Compile flags
target_compile_options(crypto_bot PRIVATE ${JSONCPP_CFLAGS_OTHER})
```

### 2. Build the project:
```bash
# Create build directory
mkdir build && cd build

# Generate makefiles
cmake ..

# Compile
make

# Or compile directly without CMake:
g++ -std=c++14 -O2 -pthread alpaca_crypto_bot.cpp -lcurl -ljsoncpp -o crypto_bot
```

## Configuration

### 1. Set your API credentials
Edit the main function in `alpaca_crypto_bot.cpp`:
```cpp
std::string api_key = "YOUR_ACTUAL_API_KEY_HERE";
std::string secret_key = "YOUR_ACTUAL_SECRET_KEY_HERE";
bool paper_trading = true; // Keep true for testing!
```

### 2. Customize trading parameters (optional):
In the `AlpacaCryptoBot` constructor, you can adjust:
- `crypto_symbols`: Which cryptocurrencies to trade
- Risk management parameters in `RiskManager`
- Neural network architecture parameters

## Running the Bot

```bash
# Run the bot
./crypto_bot

# Run with output logging
./crypto_bot 2>&1 | tee trading_log.txt
```

## Key Features Included

✅ **Real Alpaca API Integration**
- Live crypto market data
- Order execution and management
- Portfolio tracking
- Account balance monitoring

✅ **Advanced Technical Analysis**
- SMA, EMA, RSI, Bollinger Bands
- VWAP (Volume Weighted Average Price)
- Volatility and momentum indicators
- Volume analysis

✅ **Machine Learning**
- Self-learning neural network
- Feature engineering from market data
- Continuous retraining on new data
- Confidence-based trading decisions

✅ **Risk Management**
- Position sizing based on account balance
- Stop-loss and take-profit automation
- Daily loss limits
- Maximum position size controls

✅ **Production Ready Features**
- Error handling and recovery
- Rate limiting compliance
- Graceful shutdown handling
- Comprehensive logging

## Supported Cryptocurrencies

The bot trades these crypto pairs by default:
- BTC/USD (Bitcoin)
- ETH/USD (Ethereum) 
- DOGE/USD (Dogecoin)
- LTC/USD (Litecoin)
- BCH/USD (Bitcoin Cash)

You can modify the `crypto_symbols` vector to add more pairs supported by Alpaca.

## Safety Features

⚠️ **Important Safety Notes:**

1. **Start with Paper Trading** - Always test with paper trading first
2. **Small Position Sizes** - Default max position is 15% of account
3. **Stop Losses** - Automatic 3% stop loss on all positions
4. **Daily Loss Limits** - Trading halts if daily losses exceed 5%
5. **Rate Limiting** - Built-in delays to respect API limits

## Monitoring and Logs

The bot provides real-time output showing:
- Training progress and cycles
- Trading decisions (BUY/SELL/HOLD)
- Order execution results
- Portfolio status updates
- P&L tracking
- Risk management alerts

## Troubleshooting

### Common Issues:

1. **Compilation Errors:**
   ```bash
   # Install missing dependencies
   sudo apt install -y libcurl4-openssl-dev libjsoncpp-dev
   ```

2. **API Connection Issues:**
   - Verify your API keys are correct
   - Check internet connection
   - Ensure you're using paper trading initially

3. **No Trading Activity:**
   - Bot may be in "hold" mode due to low confidence
   - Check if sufficient historical data is available
   - Verify account has sufficient buying power

4. **Rate Limiting:**
   - Built-in delays should prevent this
   - If it occurs, increase sleep intervals

## Next Steps

Once comfortable with paper trading:

1. **Monitor Performance** - Run for several days/weeks
2. **Analyze Results** - Review trading decisions and P&L
3. **Tune Parameters** - Adjust risk management and ML parameters  
4. **Consider Live Trading** - Only after thorough testing
5. **Scale Gradually** - Start with small amounts in live trading

## Legal Disclaimer

This software is for educational purposes only. Cryptocurrency trading involves substantial risk of loss. Past performance does not guarantee future results. Trade at your own risk and never invest more than you can afford to lose.
