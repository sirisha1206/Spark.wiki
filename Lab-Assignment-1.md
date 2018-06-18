### Name:Naga Sirisha Sunkara
### Class ID:21
### Team ID:5
### Technical partners details:
### Name:Vinay Santhosham
### Class ID:17

## Objective:
Task1: Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop.

Task2:

### Task1:MapReduce algorithm for facebook common friends problem

### Algorithm:
Person and List of friends are stored in a file in Person->List of Friends format.

Input:

A -> B C D

B -> A C D E

C -> A B D E

D -> A B C E

E -> B C D

The file with this input should be passed as an input to the mapper.Each line of the file will be an input to the mapper.The output will be a key value pair.The key is person along with the friend and value is list of friends.

A -> B C D:                 

(A B)  (B C D)

(A C)   (B C D)

(A D)  (B C D)

B -> A C D E:

(A B) (A C D E)

(A C)  (A C D E)

(A D)  (A C D E)

(A E)  (A C D E)

C -> A B D E:

(A C)   (A B D E)

(B C)  (A B D E)

(C D)  (A B D E)

(C E)  (A B D E)

D -> A B C E:

(A D)   (A B C E)

(B D)  (A B C E)

(C D)   (A B C E)

(D E)  (A B C E)

E -> B C D

(B E )  (B C D)

(C E)   (B C D)

(D E)   (B C D)

All this key value pairs will be input to the reducer.The reducer output be an intersection of value pairs with same keys.
The output of the reducer will be:

A B  (B C D) & (A C D E) --> (C D)

A C  (B C D) & (A B D E) --> (B D)

A D  (B C D) & (A B C E) --> (B C)

B C  (A C D E) & (A B D E) --> (A D E)

B D  (A C D E) & (A B C E) --> (A C E)

B E  (A C D E) & (B C D) --> (C D)

C D  (A B D E) & (A B C E) --> (A B E)

C E  (A B D E) & (B C D) --> (B D)

D E  (A B C E) & (B C D) --> (B C)

We have written the map reduce code in python.The following are the screenshots of code and output.
InputFile:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab1/Documentation/inputtextfile.PNG)

Mapper Code:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab1/Documentation/mapper.PNG)

Reducer Code:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab1/Documentation/reducer.PNG)

Output:

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab1/Documentation/output1.PNG)

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab1/Documentation/output2.PNG)

![](https://github.com/sirisha1206/Spark/blob/master/Lab/Lab1/Documentation/output3.PNG)




 