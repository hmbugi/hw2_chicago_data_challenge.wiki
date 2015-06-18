Welcome to the hw2_chicago_data_challenge wiki!

Project Name: **INCOME AND HARDSHIP RELATION TO BIRTH AND DEATH**  
Language used: Python   
Author: Harrison Mbugi   
Date: June 2015  

**PROJECT FOCUS**  
To find if there is any relationship between per capital income and birth rate/average annual deaths in Chicago  
To find if there is any relationship between life hardship and birth rate/average annual deaths in Chicago

**DATASET INVOLVED**  
[Census Data - Selected socioeconomic indicators in Chicago, 2008 – 2012](https://data.cityofchicago.org/Health-Human-Services/Census-Data-Selected-socioeconomic-indicators-in-C/kn9c-c2s2)  
[Public Health Statistics- Selected public health indicators by Chicago community area](https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Selected-public-health-in/iqnk-2tcu)  
[Public Health Statistics- Selected underlying causes of death in Chicago, 2006 – 2010](https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Selected-underlying-cause/j6cj-r444)  
It has to be noted that all the above datasets where taken from [City of Chicago data portal](https://data.cityofchicago.org/)  

**Interesting data from the above datasets**
This project deals with the following data to establish conclusion on this problem:  
1. Per capital income of every community area in Chicago
2. Hardship index of every community area in Chicago
3. Birth rates of every community area in Chicago
4. Average annual number of deaths of every community area in Chicago  

**PROCEDURE TAKEN TO ESTABLISH CONCLUSION**  
A python program was created to manipulate all the data needed for this problem and display the results. This program was also tested. The python program, all the needed datasets and the tester program were uploaded to the github repository [hw2_chicago_data_challenge](https://github.com/hmbugi/hw2_chicago_data_challenge) which has 5 files(excluding the README.md) used to come up wit the result of the relationships.   

**data_challenge.py**
This is the python program written to manipualate the datasets and come up with the relatiohship among them.
1. datasets were parsed to lists using functions socialparser, birthparser and deathparser.
2. Functions incomebirth, incomedeath, harshipbirth and hardshipdeath prepare data needed for the correlation process.
3. the correlation is found withing function correlation which returns the correlation coeefficient  
4. Functions fileexists and isreadable makes sure that the csv files to be parsed exist and are readable