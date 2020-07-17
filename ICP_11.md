
**Introduction:**

This ICP is about Apache Spark Streaming

**Spark Streaming using Log File Generator** :

1. A text file is taken named lorem.txt to generate the log files.

1. file.py file is executed which generated the log files.

![](https://github.com/sowmyareddy14/BDP-ICP_11/blob/master/Documentation/1-1.png)

4. At the same time streaming.py file is executed which takes the generated log files and splits each line with delimiter space then maps with each word which got by splitting with space with the key 1.

Assume if the line is "Hi Hello Hi" the map method will make it (Hi,1) (Hello,1) (Hi,1)

After mapping, redcuce By Key takes the all keys in the above example(Hi,Hello,Hi) and combines each word with the keys(1,1,1) then sums the keys.

Hence the output will be (Hi,2),(Hello,1)

![](https://github.com/sowmyareddy14/BDP-ICP_11/blob/master/Documentation/1-2.png)

**Spark Streaming for TCP Socket:**

Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

**steps:**

1. This question is like the first question but the input will be taken from nc socket.

1. Entered into nc in the port number 8086 with the command nc -l -p 8086

1. Now in the port wrote a text "Hi How are you are"

![](https://github.com/sowmyareddy14/BDP-ICP_11/blob/master/Documentation/2-1.png)

4. Now wrote a program in the file socket Program which takes the text 8086 protocal and count the frequency of each word as explained in the question 13rd step.

![](https://github.com/sowmyareddy14/BDP-ICP_11/blob/master/Documentation/2-2.png)



