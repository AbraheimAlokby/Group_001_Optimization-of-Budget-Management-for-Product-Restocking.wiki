# Group 1 - Optimization of Budget Management for Product Restocking

This wiki is the main source of documentation for the users and developers of the software. Please read the README file which provides a brief description of the application and the instructions to build, test, and execute the application.

## Table of Contents

* [Project Description](https://github.com/AbraheimAlokby/Group_001_Optimization-of-Budget-Management-for-Product-Restocking/wiki#project-description)
* [Software Requirements](https://github.com/AbraheimAlokby/Group_001_Optimization-of-Budget-Management-for-Product-Restocking/wiki#software-requirements)
* [Software Design](https://github.com/AbraheimAlokby/Group_001_Optimization-of-Budget-Management-for-Product-Restocking/wiki#software-design)
* [Documentation](https://github.com/AbraheimAlokby/Group_001_Optimization-of-Budget-Management-for-Product-Restocking/wiki#documentation)

## Project Description

In applications that include mathematics, computer science, and economics, an optimization problem is important to find the best solution from all feasible solutions. Optimization problems are found in many applications within the fields described above, and what is being optimized may vary based on these applications. 

To apply a mathematical optimization model for real-world applications is a complex task, and to solve these problems would require an understanding of mathematics. For example, companies are in business to make profits and the availability of their product is very crucial for them to make an acceptable profit. The management at these companies should be able to get knowledge of which products can generate the most profit based on their consumer requirements. Although, they should not have to rely on their own calculations for this because of the possibility of conducting poor or inaccurate calculations derived from a biased attitude or lack of experience, which may lead to a loss of profit. It is then imperative for these companies to use a program that is able to conduct these calculations for product budget allocation to ensure that they remain unbiased and consistent for each fiscal ordering period, thus ensuring that these companies generate consistent maximized profits. 

In continuation, this issue for budget management may also apply to many small businesses with a limited budget looking to expand with whatever capital they have. With a limited capacity and workforce, every minute they spend working is very essential. Therefore, instead of figuring out the budget and product purchasing manually, it would be more efficient for them if they have access to software that conducts these computations automatically. Thus, allowing for that time to be re-allocated for other major tasks within the organization. Therefore, we see that budget management software is necessary for this sector. 

## Software Requirements

The requirements for the optimization problem that this software will be tasked with completing must be clearly set, to ensure that the client’s expectations are met. Listed below are the software requirements: 

1. Users must be able to provide a _.csv_ file containing the list of company products considered for restocking, which is in the correct format as specified by the program. The required information includes: product name, product ID, selling cost, purchase cost, initial stock at the beginning of the fiscal time period, current stock at the end of the time period, etc. 

2. Store the data from this file within a defined structure. 

3. Ask the user what they would like to do with the stored data. 

4. Upon request, the software must be able to display all or selected product information within the terminal. 

5. Upon request, the software must be able to update selected product information from the terminal. 

6. Upon request, the software must be able to write new product data from the terminal. 

7. Based on the final product data supplied by the user, the software will be required to calculate the product demand for that time period. 

8. Based on the final product data supplied by the user, the software will be required to calculate the product profit expected for that time period. 

9. Determine the number of products to be purchased for the next fiscal period, based on the demand rank, profits, and allocated budget. This information will be saved and displayed to the user upon completion. 

## Software Design

This software aims to improve the management of product purchases within a company to optimize the total profits that are expected within a fiscal period. Through this system, users will be able to submit the allocated budget for the fiscal period given between shipments and the set of data detailing the stock information of the company that is needed for purchasing. The program will take this data and organize the contents according to the user’s intent and will determine an optimized selection of what products to order based on the cost of purchasing the items and the value of selling them. A flow chart explaining the flow of the program is presented in Appendix A, and a detailed description of this flow chart is represented in the following paragraphs. 

Firstly, the user must provide the program with the location of the data file containing the stocking information of that fiscal period. The function _readFile_ will open the file specified in the defined file path. If the provided file is valid, the software will copy the information relating to the stock identification number, cost, value, current stock, and total stock, and place the data into a pre-defined structure. Otherwise, it will give a warning to the user and ask for another file path.

Once the data is secured, the program will run the function _askForCases_. This function will display options through the terminal that the user may choose to modify the data before optimization. Upon receiving a case value associated with a request, the function will run instructions. These cases include the following functions: _updateDataInFile_; _writeDataToFile_; and _showItems_.

Once the user has confirmed that all requested cases are completed within the terminal, the program will calculate the product demand and profit with the _calculateDemand_ and _calculateProfit_ functions respectively. 

Finally, the program will run the _optimizationAlgorithm_ function to optimize the results and determine the optimal selection of products to restock based on the profits, demand rank, and allocated budget for each item. This function finally displays selection amounts for the products. The flow chart representing the software functions and how they are connected with one another. 

<img src="https://github.com/AbraheimAlokby/Group_001_Optimization-of-Budget-Management-for-Product-Restocking/blob/Project_Version_1/Images/4006.jpg" width = "750" align = "centre">

## Documentation

* [Developer Documentation](https://github.com/AbraheimAlokby/Group_001_Optimization-of-Budget-Management-for-Product-Restocking/wiki/4.-Developer-Documentation)

* [Software User Manual](https://github.com/AbraheimAlokby/Group_001_Optimization-of-Budget-Management-for-Product-Restocking/wiki/3.-Software-User-Manual)



