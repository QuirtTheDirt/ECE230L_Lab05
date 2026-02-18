\# Lab 05 \- Combinatorial Logic

In this lab, you’ve learned real world applications of digital logic, as well
as how to assemble your own Verilog modules. In addition, you’ve learned how
the constraints file maps your inputs and outputs to real pins on the FPGA.

\#\# Rubric

| Item | Description | Value |
| \---- | \----------- | \----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

\#\# Name
Group 42 \- Isaac Larsen, Gabriel Jones, Triston Sinclair
\#\# Lab Summary
In this lab we created two circuit blocks from K-maps, then ran the output of one into an input of the other. We also created the Top and Constraints files to facilitate this.
\#\# Lab Questions

\#\#\# 1 \- Explain the role of the Top Level file.
The Top Level file is the file which represents the containing circuit board for each module. That is, the Top Level file represents the connections between the modules.
\#\#\# 2 \- Explain the function of the Constraints file.
The constraints file declares the physical hardware which the modules use. In our case, we used it to declare the input switches and the output LEDs.
\#\#\# 3 \- Was the selection of Minterm and Maxterm correct for each circuit? What would you have chosen?
The selection of Minterm and Maxterm is actually irrelevant for both of these circuits, as they require the same number of gates either way. The “correct” choice then is whichever one uses the foundational gate that’s cheaper to implement, be that the NAND or NOR.
