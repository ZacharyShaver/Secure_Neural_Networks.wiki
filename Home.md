# Secure Neural Networks
## This project will be divided into three parts 
* Building a insecure network
* Hacking this network 
* Building a Secure network

## Why is this nessisary
With increasing technologies in facial, iris, and fingerprint identification the concept of passwords is expanding beyond strings of text. most of these sorts of applications are run and built using neural networks and deep learning. Hackers will always and already have found ways around these forms of passwords. There are many ways of solving this and as of now most companies don't rely on these amazing technologies to provide a potentially more secure way of logging in or end up using them as a second form of authentication. There are some companies that are already using things such as finger print recognition as a password like apple and other smart phones. This is necessary because these are reliability new technologies and at first glance seem secure but remember that neural nets are just nodes that calculate numerical values and with the right values and the right path you can get the desired results.

## Building a neural network 
The network i am building is a four layered network with three inputs and one output with two hidden layers. the purpose of this network is to take in a three one or zero values and use these to find their value when added together on a truth table for a slightly complicated logical problem shown below

![](https://github.com/ZacharyShaver/Secure_Neural_Networks/blob/master/logic_table.PNG)

The table takes in three values p, q, and z and has a specific output based on the logic.
This neural network is built in c++ and i will create the training data myself using the logic table as a rough input.

## Here is the code i used for my network 
add in the code once you update the code to take three input values and work on the logical output part of the code 