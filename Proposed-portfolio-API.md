# Proposed Portfolio API

## Methods

Each request includes a user token for authentication in addition to the parameters specified below and may cause an authentication-related error such as `AUTH_TOKEN_INVALID` or `AUTH_TOKEN_EXPIRED`.

### `GET /portfolio/list`

Gets all portfolios of the current user with basic information to display in the portfolio dashboard.

#### Request

(no parameters)

#### Response

| parameter    | type                  |
| ------------ | --------------------- |
| `portfolios` | `portfolioOverview[]` |

#### Errors

(no errors)

### `GET /portfolio/details`

Gets portfolio details including key figures, scores and positions.

#### Request

| parameter | type     |
| --------- | -------- |
| `id`      | `string` |

#### Response

| parameter   | type               |
| ----------- | ------------------ |
| `portfolio` | `portfolioDetails` |

#### Errors

* `PORTFOLIO_ID_INVALID`

### ~~`GET /portfolio/modifications`~~

*This method is not required unless we need to display the portfolio history or perform calculations in the frontend but it's important that historic positions of the portfolio are stored.*

Gets the timestamps of modifications to the positions of a portfolio.

#### Request

| parameter | type     |
| --------- | -------- |
| `id`      | `string` |

#### Response

| parameter       | type                         |
| --------------- | ---------------------------- |
| `modifications` | `number[]` (UNIX timestamps) |

#### Errors

* `PORTFOLIO_ID_INVALID`

### ~~`GET /portfolio/positions`~~

*This method is not required unless we need to display the portfolio history or perform calculations in the frontend but it's important that historic positions of the portfolio are stored.*

Gets the positions of a portfolio at the given time.

#### Request

| parameter | type                      |                     |
| --------- | ------------------------- | ------------------- |
| `id`      | `string`                  |                     |
| `time?`   | `number` (UNIX timestamp) | Empty means current |

#### Response

| parameter   | type         |
| ----------- | ------------ |
| `positions` | `position[]` |

#### Errors

* `PORTFOLIO_ID_INVALID`
* `TIMESTAMP_INVALID`

### `GET /portfolio/performance`

Gets the data points to display a performance chart.

#### Request

| parameter | type     |
| --------- | -------- |
| `id`      | `string` |
| `range`   | `range`  |

#### Response

| parameter | type                 | description                                      |
| --------- | -------------------- | ------------------------------------------------ |
| `chart`   | `[number, number][]` | Each datapoint is a tuple of timestamp and value |

#### Errors

* `PORTFOLIO_ID_INVALID`
* `RANGE_INVALID`

### `GET /portfolio/stock`

Gets the portfolio name and quantity of a specified stock for all portfolios of the current user. This information is displayed to the user when adding a stock to his portfolios.

#### Request

| parameter | type     |
| --------- | -------- |
| `isin`    | `string` |

#### Response

| parameter    | type               |
| ------------ | ------------------ |
| `portfolios` | `portfolioStock[]` |

#### Errors

* `ISIN_INVALID`

### `POST /portfolio/create`

Creates a new, empty, virtual portfolio and saves the timestamp of the portfolio creation in the portfolio's history.

#### Request

| parameter | type     |
| --------- | -------- |
| `name`    | `string` |

#### Response

| parameter | type     |
| --------- | -------- |
| `id`      | `string` |

#### Errors

* `PORTFOLIO_NAME_INVALID`
* `PORTFOLIO_NAME_DUPLICATE`

### `POST /portfolio/delete`

Deletes a portfolio.

#### Request

| parameter | type     |
| --------- | -------- |
| `id`      | `string` |

#### Response

(empty)

#### Errors

* `PORTFOLIO_NOT_EXISTS`

### `POST /portfolio/rename`

Renames a portfolio.

#### Request

| parameter | type     |
| --------- | -------- |
| `id`      | `string` |
| `name`    | `string` |

#### Response

(empty)

#### Errors

* `PORTFOLIO_ID_INVALID`
* `PORTFOLIO_NAME_INVALID`
* `PORTFOLIO_NAME_DUPLICATE`

### `POST /portfolio/modify`

Modifies the positions of a portfolio and saves the timestamp of the modification in the portfolio's history.

If the specified quantity of a position is 0, the position of the specified stock is deleted if it exists.  
If there is no position of the specified stock, a new position with the specified quantity is created.  
Otherwise, the position of the specified stock is updated to match the specified quantity.

Positions not included in the request remain unchanged.

#### Request

| parameter       | type            |
| --------------- | --------------- |
| `id`            | `string`        |
| `modifications` | `positionQty[]` |

#### Response

(empty)

#### Errors

* `PORTFOLIO_ID_INVALID`
* `ISIN_INVALID`
* `QTY_INVALID`
* `REAL_PORTFOLIO_MODIFICATION`

### `PUT /portfolio/stock`

Modifies a stock's quantity within multiple portfolios simultaneously.

If the specified quantity for a portfolio is 0, the position in the specified portfolio is deleted if it exists.  
If there is no position in the specified portfolio, a new position with the specified quantity is created.  
Otherwise, the position in the specified portfolio is updated to match the specified quantity.

Positions not included in the request remain unchanged.

#### Request

| parameter       | type             |
| --------------- | ---------------- |
| `isin`          | `string`         |
| `modifications` | `portfolioQty[]` |

#### Response

(empty)

#### Errors

* `PORTFOLIO_ID_INVALID`
* `ISIN_INVALID`
* `QTY_INVALID`
* `REAL_PORTFOLIO_MODIFICATION`

### `POST /portfolio/duplicate`

Creates a new virtual portfolio as a duplicate of a real or virtual portfolio. Changes to a real portfolio will not be tracked in the duplicated version.

#### Request

| parameter | type     | description                 |
| --------- | -------- | --------------------------- |
| `id`      | `string` | ID of the portfolio to copy |
| `name`    | `string` | Name of the new portfolio   |

#### Response

| parameter | type     | description             |
| --------- | -------- | ----------------------- |
| `id`      | `string` | ID of the new portfolio |

#### Errors

* `PORTFOLIO_ID_INVALID`
* `PORTFOLIO_NAME_INVALID`
* `PORTFOLIO_NAME_DUPLICATE`



## Types

### `portfolioOverview`

| parameter          | type                      | description                                                     |
| ------------------ | ------------------------- | --------------------------------------------------------------- |
| `id`               | `string`                  | Unique portfolio ID                                             |
| `name`             | `string`                  | Portfolio name as specified by the user                         |
| `virtual`          | `boolean`                 | `true` if the the portfolio is virtual                          |
| `positionCount`    | `number` (Int)            | Number of positions currently in the portfolio                  |
| `value`            | `number` (FP)             | Total monetary value of the portfolio                           |
| `score?`           | `number`                  | Evaluation score (empty if `positionCount == 0`)                |
| `perf7d`           | `number` (FP)             | 7-day portfolio performance in %                                |
| `perf1y`           | `number` (FP)             | 1-year portfolio performance in %                               |
| `modified`         | `number` (UNIX timestamp) | Timestamp of the last modification to the portfolio's positions |

### `portfolioDetails`

*Includes everything from `portfolioOverview`*

| parameter             | type                      | description                     |
| --------------------- | ------------------------- | ------------------------------- |
| `positions`           | `position[]`              | All positions in the portfolio  |
| `risk`                | `riskAnalysis`            | Portfolio risk analysis         |
| `keyFigures`          | `keyFigures[]`            | key figures per year            |
| `nextDividend`        | `number` (UNIX timestamp) | next dividend payout            |
| `dividendPayoutRatio` | `number` (FP)             | dividend payout ratio           |
| `totalReturn`         | `number` (FP)             | return since portfolio creation |
| `totalReturnPercent`  | `number` (FP)             | return since portfolio creation |

### `position`

| parameter            | type          | description                     |
| -------------------- | ------------- | ------------------------------- |
| `stock`              | `stock`       |                                 |
| `qty`                | `number`      |                                 |
| `totalReturn`        | `number` (FP) | return since portfolio creation |
| `totalReturnPercent` | `number` (FP) | return since portfolio creation |

### `positionQty`

| parameter | type     |
| --------- | -------- |
| `isin`    | `string` |
| `qty`     | `number` |

### `portfolioQty`

| parameter | type     | description                          |
| --------- | -------- | ------------------------------------ |
| `id`      | `string` | Portfolio ID                         |
| `qty`     | `number` | Quantity of a stock in the portfolio |

### `portfolioStock`

| parameter | type     | description                          |
| --------- | -------- | ------------------------------------ |
| `id`      | `string` | Portfolio ID                         |
| `name`    | `string` | Portfolio name                       |
| `qty`     | `number` | Quantity of a stock in the portfolio |

### `stock`

| parameter  | type          | description                                               |
| ---------- | ------------- | --------------------------------------------------------- |
| `isin`     | `string`      |                                                           |
| `symbol`   | `string`      | Ticker symbol                                             |
| `name`     | `string`      |                                                           |
| `price`    | `number` (FP) | Price per share                                           |
| `perf7d`   | `number` (FP) | 7-day performance in %                                    |
| `perf1y`   | `number` (FP) | 1-year performance in %                                   |
| `country`  | `string`      |                                                           |
| `industry` | `string`      |                                                           |
| `score`    | `number`      | score within the portfolio (sell/hold/buy recommendation) |

### `range` (enum)

```
7D = 1,
1M = 2,
6M = 3,
YTD = 4,
1J = 5,
5J = 6,
MAX = 7
```

### `timeSeriesValue`

| parameter | type                      |
| --------- | ------------------------- |
| `time`    | `number` (UNIX timestamp) |
| `value`   | `number` (FP)             |

### `keyFigures`

| parameter             | type           | description                               |
| --------------------- | -------------- | ----------------------------------------- |
| `year`                | `number` (Int) |                                           |
| `pte`                 | `number` (FP)  | price to earnings ratio                   |
| `ptb`                 | `number` (FP)  | price to book ratio                       |
| `ptg`                 | `number` (FP)  | price to earning growth ratio             |
| `eps`                 | `number` (FP)  | earnings per share                        |
| `div`                 | `number` (FP)  | paid out dividend in percentage per share |
| `dividendPayoutRatio` | `number` (FP)  | dividend payout ratio                     |

### `riskAnalysis`

| parameter   | type   |
| ----------- | ------ |
| `countries` | `risk` |
| `segments`  | `risk` |
| `currency`  | `risk` |

### `risk`

| parameter  | type           | description                                                       |
| ---------- | -------------- | ----------------------------------------------------------------- |
| `count`    | `number` (Int) | number of distinct countries/segments/currencies in the portfolio |
| `score`    | `number`       | risk evaluation score                                             |
| `warnings` | `string[]`     | translation keys for risk warnings                                |

## Errors

HTTP Status code for application errors: *TBD*

Error response:

```
{
  error: XXX
}
```

Numeric error codes are mapped to these types:

| error                         | description                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------- |
| `AUTH_TOKEN_INVALID`          | The provided authentication token is missing or not valid.                        |
| `AUTH_TOKEN_EXPIRED`          | The user's session has expired.                                                   |
| `PORTFOLIO_ID_INVALID`        | The portfolio ID has an invalid format or the portfolio does not exist.           |
| `PORTFOLIO_NAME_INVALID`      | The portfolio name is empty or exceeds the allowed length.                        |
| `PORTFOLIO_NAME_DUPLICATE`    | The user has an existing portfolio with the same name.                            |
| `TIMESTAMP_INVALID`           | The provided timestamp has an invalid format or is not within the expected range. |
| `ISIN_INVALID`                | The ISIN has an invalid format or no stock has been found.                        |
| `QTY_INVALID`                 | The quantity is negative or too large.                                            |
| `RANGE_INVALID`               | The provided range is not valid.                                                  |
| `REAL_PORTFOLIO_MODIFICATION` | The positions of a real portfolio cannot be modified.                             |
