VELOZ AI — installable web-app package (prototype)

WHAT YOU HAVE
This is a Progressive Web App (PWA) package. It includes:
- Responsive VELOZ AI dashboard.
- Local CSV candle import and EMA20/EMA50/RSI14/MACD-style rule checks.
- Illustrative BUY/SELL/WAIT signal output, entry/SL/2R target.
- TradingView XAUUSD chart embed.
- Risk budget calculator.
- App manifest, icon and service worker for home-screen installation.

IMPORTANT LIMITATIONS
- This is not a native App Store iOS app.
- It must be hosted on an HTTPS website before Safari can install it as a PWA.
- The TradingView chart is display-only; it does not supply raw data to the signal engine.
- Signal engine works on imported candles or synthetic sample data only.
- No direct live market-data API, no Exness MT5 integration, no orders.
- Never enter or share broker passwords in this prototype.

HOW TO PUT IT ON IPHONE
1. Publish the contents of this folder to an HTTPS static host (for example, a
   GitHub Pages site or another static hosting provider).
2. Open the hosted HTTPS address in Safari on iPhone.
3. Tap Share, then Add to Home Screen.
4. Launch VELOZ AI from the new home-screen icon.

The files are ready, but this package is not published to a public URL from here.
For live market data and trading, Stage 3/4 need a secure backend and a permitted
market-data/broker integration. Do not place API secrets in frontend code.
