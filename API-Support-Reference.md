## Market

#### **Get Bybit Server Time**
  - Endpoint: `/v5/market/time`
  - Description: Retrieve the current server time from the Bybit API.

#### **Get Kline**
  - Endpoint: `/v5/market/kline`
  - Description: Query for historical klines (also known as candles/candlesticks). Charts are returned in groups based on the requested interval.

#### **Get Instruments Info**
  - Endpoint: `/v5/market/instruments-info`
  - Description: Query for the instrument specification of online trading pairs.

#### **Get Orderbook**
  - Endpoint: `/v5/market/orderbook`
  - Description: Query for orderbook depth data.

#### **Get Tickers**
  - Endpoint: `/v5/market/tickers`
  - Description: Query for the latest price snapshot, best bid/ask price, and trading volume in the last 24 hours.

#### **Get Funding Rate History**
  - Endpoint: `/v5/market/tickers`
  - Description: Query for historical funding rates. Each symbol has a different funding interval. For example, if the interval is 8 hours and the current time is UTC 12, then it returns the last funding rate, which settled at UTC 8.

#### **Get Open Interest**
  - Endpoint: `/v5/market/open-interest`
  - Description: Get the open interest of each symbol.

#### **Get Long Short Ratio**
  - Endpoint: `/v5/market/account-ratio`
  - Description: Get a long short Ratio.

## Trade

#### **Place Order**
  - Endpoint: `/v5/order/create`
  - Description: This endpoint supports to create the order for spot, spot margin, USDT perpetual, USDC perpetual, USDC futures, inverse futures and options.

#### **Amend Order**
  - Endpoint: `/v5/order/amend`
  - Description: Amend an existing order on the Bybit API. 

#### **Cancel Order**
  - Endpoint: `/v5/order/cancel`
  - Description: Cancel a previously placed order.

#### **Get Open Orders (real-time)**
  - Endpoint: `/v5/order/realtime`
  - Description: Query unfilled or partially filled orders in real-time. To query older order records, please use the [order history](https://bybit-exchange.github.io/docs/v5/order/order-list) interface.

#### **Cancel All Orders**
  - Endpoint: `/v5/order/cancel-all`
  - Description: Cancel all open orders.

#### **Get Order History (2 years)**
  - Endpoint: `/v5/order/history`
  - Description: Query order history. As order creation/cancellation is asynchronous, the data returned from this endpoint may delay. If you want to get real-time order information, you could query this [endpoint](https://bybit-exchange.github.io/docs/v5/order/open-order) or rely on the [websocket stream](https://bybit-exchange.github.io/docs/v5/websocket/private/order) (recommended).

#### **Get Trade History (2 years)**
  - Endpoint: `/v5/execution/list`
  - Description: Query users' execution records, sorted by execTime in descending order. However, for Classic spot, they are sorted by execId in descending order.

#### **Batch Place Order**
  - Endpoint: `/v5/order/create-batch`
  - Description: This endpoint allows you to place more than one order in a single request.

#### **Batch Amend Order**
  - Endpoint: `/v5/order/create-batch`
  - Description: This endpoint allows you to amend more than one open order in a single request.

#### **Batch Cancel Order**
  - Endpoint: `/v5/order/cancel-batch`
  - Description: This endpoint allows you to cancel more than one open order in a single request.

#### **Get Borrow Quota (Spot)**
  - Endpoint: `/v5/order/spot-borrow-check`
  - Description: Query the available balance for Spot trading and Margin trading.

#### **Set DCP (Options)**
  - Endpoint: `/v5/order/disconnected-cancel-all`
  - Description: You can use [this endpoint](https://bybit-exchange.github.io/docs/v5/account/account-info) to get your current DCP configuration.

## Position

#### **Get Position Info**
  - Endpoint: `/v5/position/list`
  - Description: Query real-time position data, such as position size, cumulative realizedPNL.

#### **Set Leverage**
  - Endpoint: `/v5/position/set-leverage`
  - Description: Set the leverage.

#### **Switch Position Mode**
  - Endpoint: `/v5/position/switch-mode`
  - Description: It supports to switch the position mode for USDT perpetual and Inverse futures. If you are in one-way Mode, you can only open one position on Buy or Sell side. If you are in hedge mode, you can open both Buy and Sell side positions simultaneously.

#### **Get Closed PnL**
  - Endpoint: `/v5/position/closed-pnl`
  - Description: Query user's closed profit and loss records.

#### **Set Trading Stop**
  - Endpoint: `/v5/position/trading-stop`
  - Description: Set the take profit, stop loss or trailing stop for the position.

#### **Set Auto Add Margin**
  - Endpoint: `/v5/position/set-auto-add-margin`
  - Description: Turn on/off auto-add-margin for isolated margin position.

#### **Add Or Reduce Margin**
  - Endpoint: `/v5/position/add-margin`
  - Description: Manually add or reduce margin for isolated margin position.

## Account

#### **Get Wallet Balance**
  - Endpoint: `/v5/account/wallet-balance`
  - Description: Obtain wallet balance, query asset information of each currency, and account risk rate information. By default, currency information with assets or liabilities of 0 is not returned.

#### **Get Fee Rate**
  - Endpoint: `/v5/account/fee-rate`
  - Description: Get the trading fee rate.

#### **Get Account Info**
  - Endpoint: `/v5/account/info`
  - Description: Query the margin mode configuration of the account.

#### **Request Demo Trading Funds**
  - Endpoint: `/v5/account/demo-apply-money`
  - Description: Request Demo Trading Funds.

## Asset

#### **Get Coin Info**
  - Endpoint: `/v5/asset/coin/query-info`
  - Description: Query coin information, including chain information, withdraw and deposit status.

#### **Get Sub UID**
  - Endpoint: `/v5/asset/transfer/query-sub-member-list`
  - Description: Query the sub UIDs under a main UID. It returns up to 2000 sub accounts, if you need more, please call this [endpoint](https://bybit-exchange.github.io/docs/v5/user/page-subuid).

## User

#### **Get UID Wallet Type**
  - Endpoint: `/v5/user/get-member-type`
  - Description: Get available wallet types for the master account or sub account.

## Spot Leverage Token

#### **Get Leverage Token Info**
  - Endpoint: `/v5/spot-lever-token/info`
  - Description: Query leverage token information.

#### **Get Leveraged Token Market**
  - Endpoint: `/v5/spot-lever-token/reference`
  - Description: Get leverage token market information.

#### **Purchase**
  - Endpoint: `/v5/spot-lever-token/purchase`
  - Description: Purchase levearge token.

#### **Redeem**
  - Endpoint: `/v5/spot-lever-token/redeem`
  - Description: Redeem leverage token.

#### **Get Purchase/Redemption Records**
  - Endpoint: `/v5/spot-lever-token/order-record`
  - Description: Get purchase or redeem history.

## Spot Margin Trade (UTA)

#### **Get VIP Margin Data**
  - Endpoint: `/v5/spot-margin-trade/data`
  - Description: This margin data is for Unified account in particular.

#### **Toggle Margin Trade**
  - Endpoint: `/v5/spot-margin-trade/switch-mode`
  - Description: Turn on / off spot margin trade.

#### **Set Leverage**
  - Endpoint: `/v5/spot-margin-trade/set-leverage`
  - Description: Set the user's maximum leverage in spot cross margin.

#### **Get Status And Leverage**
  - Endpoint: `/v5/spot-margin-trade/state`
  - Description: Get Status And Leverage.

## Crypto Loan

#### **Get Unpaid Loans**
  - Endpoint: `v5/crypto-loan/ongoing-orders`
  - Description: Query for your ongoing loans.

#### **Toggle Margin Trade**
  - Endpoint: `/v5/crypto-loan/repay`
  - Description: Fully or partially repay a loan. If interest is due, that is paid off first, with the loaned amount being paid off only after due interest.

## Institutional Loan

#### **Get Product Info**
  - Endpoint: `/v5/ins-loan/product-infos`
  - Description: This endpoint can be queried without api key and secret, then it returns public product data. If your uid is bound with OTC loan product, then you can get your private product data by calling the endpoint with api key and secret. If your uid is not bound with OTC loan product but api key and secret are also passed, it will return public data only

#### **Get Margin Coin Info**
  - Endpoint: `v5/ins-loan/ensure-tokens-convert`
  - Description: This endpoint can be queried without api key and secret, then it returns public margin data. If your uid is bound with OTC loan product, then you can get your private margin data by calling the endpoint with api key and secret. If your uid is not bound with OTC loan product but api key and secret are also passed, it will return public data only.

#### **Get Loan Orders**
  - Endpoint: `/v5/ins-loan/loan-order`
  - Description: Get the past 2 years data by default. Get up to the past 2 years of data.

## C2C Lending

#### **Get Lending Coin Info**
  - Endpoint: `/v5/lending/info`
  - Description: Get the basic information of lending coins.

#### **Deposit Funds**
  - Endpoint: `/v5/lending/purchase`
  - Description: Lending funds to Bybit asset pool.

#### **Redeem Funds**
  - Endpoint: `/v5/lending/redeem`
  - Description: Withdraw funds from the Bybit asset pool.

#### **Cancel Redeem**
  - Endpoint: `/v5/lending/redeem-cancel`
  - Description: Cancel the withdrawal operation.

#### **Get Order Records**
  - Endpoint: `/v5/lending/history-order`
  - Description: Get lending or redeem history.

#### **Get Lending Account Info**
  - Endpoint: `/v5/lending/account`
  - Description: Get lending account Info.

## Broker

#### **Get Exchange Broker Earning**
  - Endpoint: `/v5/broker/earnings-info`
  - Description: Get exchange broker earning info.

#### **Get Exchange Broker Account Info**
  - Endpoint: `/v5/broker/account-info`
  - Description: Get exchange broker account info.

---
**Note:** Ensure that you have the necessary authentication and follow Bybit's API documentation for accurate implementation.