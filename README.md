# LendingClub – Bank Analytics | Power BI

## 1. Project Overview

An end-to-end banking analytics project focused on analyzing LendingClub's loan portfolio, funding performance, borrower characteristics, repayment patterns, and credit risk.

The project transforms raw financial datasets into interactive Power BI dashboards to identify business trends, evaluate lending performance, and support data-driven credit decisions.

## 2. Tools & Technologies

- Power BI
- Power Query
- DAX
- Data Modelling
- CSV-Datasource

## 3. Project Workflow

    ### Step 1: Data Import
    
        Imported two source datasets into Power BI:
        
        - `Finance_1.csv` – Loan and borrower information.
        - `Finance_2.csv` – Credit history, payment, and recovery information.
        
        Created reference queries to preserve the original datasets and performed transformations on:
        
        - `Finance_1(clean)`
        - `Finance_2(clean)`
    
    ### Step 2: Data Cleaning & Transformation
    
          Used Power Query Editor to prepare the datasets for analysis.
          
          **Finance_1 transformations:**
                - Promoted headers and assigned appropriate data types.
                - Rounded investor-funded amounts to two decimal places.
                - Replaced blank employment titles, descriptions, and titles with `UNKNOWN`.
                - Applied Trim and Clean to remove unwanted spaces and characters.
                - Standardized text using Proper Case and uppercase formatting for state codes.
                - Standardized payment plan values (`Y` to `YES`, `N` to `NO`).
                - Renamed `dti` to `dti(debt_to_income_ratio)`.
                
          **Finance_2 transformations:**
                - Promoted headers and assigned appropriate data types.
                - Replaced `NA` values with null in delinquency and public-record history fields.
                - Rounded revolving utilization and financial payment columns to two decimal places.
                - Standardized initial listing status using uppercase formatting.
          
    ### Step 3: Data Modelling
          
          - Created a one-to-one relationship between `Finance_1(clean)` and `Finance_2(clean)`.
          - Used the common `id` column as the relationship key.
          - Connected loan information with credit history and repayment information.
          - Established the data model for cross-table analysis.
    
    ### Step 4: DAX Measures & KPI Development
    
          Created DAX measures to calculate:
          
                - Total Loans
                - Total Loan Amount
                - Total Funded Amount
                - Average Loan Amount
                - Average Funded Amount
                - Investor Funded Amount
                - Fully Paid Loans and Fully Paid Rate
                - Charged-Off Loans and Charge-Off Rate
                - Average Interest Rate
                - Average DTI
                - Principal Received
                
                These measures were used to develop KPI cards and analytical visuals.
          
    ### Step 5: Interactive Dashboard Development
    
          Created three dashboard pages and a dedicated tooltip page.
          
          **Page 1 – Loan Portfolio & Credit Risk Analysis
              - Overall loan volume and funding performance.
              - Fully paid and charged-off loan analysis.
              - Funding distribution across loan statuses.
              - Loan growth and portfolio concentration.
              - Loan funding and principal recovery analysis.
                   ![Loan Portfolio & Credit Risk Analysis](https://raw.githubusercontent.com/praveenkumargavvala8-creator/LendingClub-Banking-                                        Analytics/193103c84c4ce91ed672a1685ea58528b21494f5/Screenshots/1.Loan%20Portfolio%20%26%20Credit%20Risk%20Analysis.png)   
                        
          **Page 2 – Loan Portfolio & Lending Analysis**
              - Funding by loan purpose.
              - State-wise loan funding.
              - Funding by home ownership.
              - Loan distribution by grade and loan term.
              - Interactive tooltip for detailed state-wise funding information.

                    ![Loan Portfolio & Lending Analysis](https://raw.githubusercontent.com/praveenkumargavvala8-creator/LendingClub-Banking-                                             Analytics/b7ece4159dda533ecc1fc66541fce3f543f67bed/Screenshots/2.Loan%20Portfolio%20%26%20Lending%20Analysis.png)

                    ![Lending Analysis Tooltip](https://raw.githubusercontent.com/praveenkumargavvala8-creator/LendingClub-Banking-                                                      Analytics/b7ece4159dda533ecc1fc66541fce3f543f67bed/Screenshots/3.Lending%20Analysis%20Tooltip.png)
              
          **Page 3 – Credit Risk & Loan Default Analysis**
              - Charged-off loan count and charge-off rate.
              - Charge-offs by loan grade.
              - Charge-offs by loan purpose.
              - Key Influencers analysis.
              - Credit risk comparison across loan segments.

                    ![Credit Risk & Loan Default Analysis](https://raw.githubusercontent.com/praveenkumargavvala8-creator/LendingClub-Banking-                                           Analytics/b7ece4159dda533ecc1fc66541fce3f543f67bed/Screenshots/4.Credit%20Risk%20%26%20Loan%20Default%20Analysis.png)

    
              
          **Interactive Features**
              - Page navigation using navigators.
              - Interactive slicers and filters.
              - Custom tooltip page for additional visual details.
              - Cross-filtering between dashboard visuals.
              
    ## 4. Key Business Insights
          
          | Business Metric     | Analysis Result      |
          |---------------------|----------------------|
          | Total Loans         |     39.7K            |
          | Total Loan Amount   |     $446M            |
          | Total Funded Amount |     $435M            |
          | Funding Fulfilment  |     97.58%           |
          | Fully Paid Rate     |     82.96%           |
          | Charged-Off Loans   |     Approximately 6K |
          | Charge-Off Rate     |     14.17%           |
          
    **Key Findings**
    
          - The portfolio received approximately $435M in funding against $446M in requested loans.
          - Debt Consolidation was the largest loan purpose, accounting for approximately $231M in funding.
          - California recorded the highest state-wise funding at approximately $77.8M.
          - Grade B represented the highest charged-off loan count, followed by Grades C and D.
          - Debt Consolidation recorded the highest charged-off loan count, at 2,767.
          - The charge-off rate increased to 15.04% in 2011, highlighting the importance of monitoring portfolio risk as lending grows.
          
    ## 5. Business Value for LendingClub
          
          The dashboard provides useful decision-making support in the following areas:
          
          - **Credit Risk Monitoring:** Identifies loan grades, purposes, and borrower segments associated with higher charge-off activity.
          - **Funding Optimization:** Highlights loan purposes and geographic markets receiving the largest funding allocations.
          - **Portfolio Management:** Helps monitor loan concentration and funding distribution across different lending categories.
          - **Repayment Monitoring:** Provides visibility into principal recovery and borrower payment performance.
          - **Data-Driven Lending:** Supports better evaluation of loan segments before making lending and risk-management decisions.
          
    ## 6. Project Outcome
    
          An interactive Power BI analytics solution that brings loan portfolio, funding, borrower, and credit-risk information together.
          
          The analysis provides LendingClub stakeholders with a clearer understanding of portfolio performance, funding exposure, and potential credit-risk areas.
============================================================================================

## 7. About Me

      **Praveen Kumar Gavvala**
      
      Aspiring Data Analyst | MBA-Business Analytics & Finance | Data Analytics
      
      Interested in transforming raw data into meaningful business insights and supporting better business decisions through analytics.
      
      **Technical Skills**
      - Excel
      - SQL
      - Power BI
      - DAX
      - Power Query
      - Data Analysis & Visualization
      
      **Career Objective**
      
      Seeking an opportunity as a Data Analyst where I can apply analytical skills, solve business problems, and contribute to data-driven decision-making.
      
