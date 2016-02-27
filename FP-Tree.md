### **FP-Growth** 

FP-Growth is an algorithm in Data Mining which is used to generate the frequent itemsets without candidate itemset generation. This is a two step process.

1. Building of a data structure called **FP Tree** based on the transactions.
2. Extraction of the frequent item sets from the FP tree created.

This project however deals only with the creation of fp tree. 

### **About the project**

This project consists of a total of 5 files :

1. fpgrowth.c - The Source code for the project resides in this.
2. utils.c - Contains the code for merge sort implementation used during sorting of the items in a transaction based on their support.
3. header.h - Compilation of the various header files in C and the prototypes of the methods used in the above mentioned source files.
4. MakeFile - Required to compile both the dependent source files.
5. transactions.txt - A text file consisting of 6 transactions with 5 items as mentioned in [this](https://en.wikibooks.org/wiki/Data_Mining_Algorithms_In_R/Frequent_Pattern_Mining/The_FP-Growth_Algorithm) wiki page.