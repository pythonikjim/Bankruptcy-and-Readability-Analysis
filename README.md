# Bankruptcy-and-Readability-Analysis
As a disclosure, the .ipynb provided uses code provided for DATA 624 within Dr. Karasan's lecture notes, chiefly for the html to chunk functions.
DATA AVAILABILITY
The raw bog index data and SEC EDGAR filings are all publicly accessible. The Bog Data is contained for your convenience in this repository with a link to the source below, where the Bog Index data used in this study are publicly available from Professor Brian P. Miller's website and were introduced in Bonsall, Leone, Miller, and Rennekamp (2017) (https://doi.org/10.1016/j.jacceco.2017.03.002). The financial filings and corporate disclosure data analyzed in this study are publicly available through the U.S. Securities and Exchange Commission (SEC) EDGAR database at sec.gov.

Utilizes Bog Index Data and SEC EDGAR 10-K filings to test outdated and easily accessible GenAI capabilities in bankruptcy prediction.

The .ipynb file utilizes one Bog Index data file from Dr. Miller's work (https://sites.google.com/iu.edu/professorbrianpmiller/bog-data).
Within your Jupyter folder after running the file, an 'outputs' folder will be generated, containing four folders of GenAI output totaling <5mb.
 1. bankrupt - Will contain a folder for each bankrupt company containing their chunk analyses and overall summary of 10-K form.
 2. non_bankrupt - Will contain a folder for each non-bankrupt company containing their chunk analyses and overall summary of 10-K form.
 3. final_summary - Will contain a file comparing the 10-K summaries of all provided companies as well as a ranking of their bankruptcy likelihood.
 4. odd_one_out - Will contain a handful of files where bankrupt company is picked at random, mixed with nine other non-bankrupt companies, and a short decision is made about which company is most likely to go bankrupt.

BEFORE RUNNING
 1. Ensure that bogdata20240416.csv is in your projects 'data' folder.
 2. Have a Microsoft Azure OpenAI model deployed. I started the one month free trial with $200 credit and used GPT-4.1-mini for all work. Make sure your model version is correct!
 3. Make an api.env file filled with the following. The first four are obtained from your Azure OpenAI model deployment information, while the SEC_USER_AGENT is your name and email ("John Doe johndoe@email.com"):
    - AZURE_OPENAI_USE_API_KEY
    - AZURE_OPENAI_ENDPOINT
    - AZURE_OPENAI_DEPLOYMENT
    - AZURE_API_VERSION
    - SEC_USER_AGENT
 4. Ensure the proper python packages are installed.

The files in this package are:
 - c_long_bankruptcy_and_readability.ipynb
 - bogdata20240416.csv
