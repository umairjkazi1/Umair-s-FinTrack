"""CMPSC 131 Final Project Journals

November 22, 2026

Understanding how a range of features can be combined to form a program was one of my initial difficulties when working on FinTrack. Throughout this semester, we learned various programming techniques (for example, classes, dictionaries, lists, file processing, sorting and recursion) which were needed for FinTrack. Initially I struggled to see how these could be combined to create a single program. To overcome this I analysed the initial code provided – determining the function of each method (both in the Transaction and BudgetTracker classes). This allowed me to recognise how transactions are represented (as objects) and how the BudgetTracker class processes and investigates transactions. Rather than attempting to write the whole program at once I chose to analyse each method separately.

December 8, 2026

I struggled to work out how to compile both summary category data and a matrix (with months as columns and categories as rows) to summarise my spending. To generate category summary data, I used a dictionary - with each category holding the total value for all transactions within that category. For the matrix, I learnt how to make a list of lists (with 12 zeros in each list) - one list per category. Using the date and category details for each transaction allowed me to add the transaction value to the correct position within the matrix. Overall, this helped me to further recognise how dictionaries and lists can be used to structure financial data.

December 10, 2026

While writing my code to load files, I had to work out how to parse each line of transactions.txt to produce Transaction objects. I initially learnt how to split a line of text (using commas) to extract the date, description, category, and amount. Again, I used the strip() and split() functions to do this. Converting the amount to a float was also necessary. Later on I then had to ensure that my program successfully loaded transactions from a file - through selecting the relevant menu item. Eventually, I tried out the load function and confirmed that it did successfully load transactions (although without providing any feedback to the user). To help check that transactions were successfully loaded from a file, I added a further print function to output how many transactions had been loaded.

December 11, 2026

	Two particularly difficult tasks were to perform ‘refund matching’ and to search for transactions by date. To do this, rather than using nested loops to check all combinations of transactions, I used a two-pointer approach. For the date search task, I needed to recognise how to implement a recursive binary search – and realise that transactions had to be sorted (by date) prior to carrying out such a search. Using selection sort, I sorted another version of the transactions data (by date) and then developed a recursive function to search for particular dates. Further code was written to find all transactions with dates matching a given date (as there may be more than one transaction per day). Examining these approaches allowed me to further understand how to both sort and search for data – as well as recognise when recursion can be effectively applied.

December 13, 2026

	I also had to work out how to store both original transactions (from the transactions.txt file) and stored sessions (which required storing both transactions and budget restrictions). To overcome this, I created two separate sections within files stored via save_session() – one marked as TRANSACTIONS and the other as BUDGET_LIMITS. For load_session(), I introduced a new variable (section) to recognise which section of information was being loaded. Further to this I developed the export_report() function to allow category totals and a monthly report to be output to another text file. This allowed me to explore ways of storing and re-loading information whilst maintaining the correct organisational structure.

December 14, 2026

	Finally, I needed to link all of my methods together using the menu – ensuring that they worked. Whilst doing so, I realised that my call to add_transaction() was not compatible with this method, as it was expecting four parameters (rather than receiving a single ‘Transaction’ object as I had done). I amended my code to send each parameter separately. I also recognised that my refund search facility was attempting to use a non-existent method – I altered this to use find_refund_matches() and added code to show the outcomes of this search. Further to this I recognised that my programme was storing expenditure details as negative values. I then modified my code so that it could recognise when expenditure went over a specified budget level. Lastly, I used the menu to load and view transaction data – verifying that core aspects of my programme were functioning as required.
"""
