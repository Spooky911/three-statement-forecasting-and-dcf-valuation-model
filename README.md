# Three-Statement Forecasting & DCF Valuation Model

I built this as a self-directed portfolio project to practice integrated financial modeling and valuation. Both workbooks are **simulations based on historical financial statement data**. They use Apple's reported FY2021–FY2022 figures and an FY2022 modeling baseline. The FY2023–FY2027 figures are outputs from illustrative assumptions.

## Excel workbooks

| Workbook | Analysis |
| --- | --- |
| [Three-Statement Model](Apple-Three-Statement-Model.xlsx) | Links the income statement, balance sheet, and cash flow statement. Includes working capital, debt and equity roll-forwards, capital allocation, and a liquidity stress test. |
| [Discounted Cash Flow Model](Apple-DCF-Model.xlsx) | Estimates enterprise and equity value using unlevered free cash flow. Includes WACC and terminal growth sensitivity, a downside case, and a reverse DCF. |

## Example results

- In the FY2023 liquidity stress test, lower gross margin and faster supplier payments reduce projected closing cash to **$29.6 billion**, against a modeled **$20.0 billion** cash floor.
- From the historical FY2022 base, the DCF implies **$99.82 per share** in the base case and **$76.65 per share** in the downside case.

Open the workbooks in Excel. Start on **Capital Review** for the three-statement model or **Valuation** for the DCF. Edit the blue cells on **Assumptions** to test how the outputs respond.

## Data sources

Historical inputs and source references are embedded on the **Sources** tab in each workbook. The model uses selected rows from the historical dataset and supplemental figures from Apple's annual filing. The dataset's FY2022 market capitalization observation date is unspecified. [Historical financial statements dataset](https://www.kaggle.com/datasets/rish59/financial-statements-of-major-companies2009-2023) · [Apple FY2022 Form 10-K](https://www.sec.gov/Archives/edgar/data/320193/000032019322000108/aapl-20220924.htm)
