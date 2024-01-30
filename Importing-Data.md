The file formats imported were PDB and PARM7. 

**PARM7**

[PARM7](https://ambermd.org/prmtop.pdf) contains multiple data types and is designed to be parsed using simple Fortran code however the code used to parse the data in this project is C++. To import the data, a hashmap in combination with generics was used to store all the data. 

The PARM7 is written in the following format:
%FLAG SECTION \n
%COMMENT \n 
%FORMAT \n 
...data according to format...



The flag is read by the parser and used as the key (in the key-value pair) for the hashmap while the following format is read by the parser and then data is obtained and added as the value. 

This resulted in a hashmap that contained all the data within the PARM7 file with the flag section being the key for the values. 

The data types expected within the PARM7 were float, int, and char. This meant that the hashmap generic value was std::variant<int, double, std::string>

To extract data from the hashmap, it was important to declare the type of data being extracted so that the compiler knows how to handle the generic. This was done using get::(insert int, double, std::string)(HASHVALUE[INDEX]). 

parmParse.cpp and parm.h are the files associated with this import process. 

**PDB**

This was very straightforward and done in a very similar manner. You'll find the code in Environment.cpp and Env.h to be self explanatory.