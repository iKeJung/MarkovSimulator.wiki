# Morkov Chain Simulator
###### By Alessandra Helena and Henrique Jung
![Application UI](https://i.imgur.com/4vCd1h5.png)

With this application it's possible to simulate a markov chain provided via text file.

The model that has to be followed can be found in the examples folder. Or [cick here](../MarkovSimulatr/master/Examples/morkov.txt).

Through the `File` menu it's possible to access the `open` option, to read a markov matrix. The `save` option allows the user to save the results of the simulation along with the CTMC and DTMC matrixes which can later be read by the application if more simulations are needed.

The `Simulation` menu has all the options related to the simulation: the number of cycles (or steps) it has to simulate as well as the option to simulate the matrix normally or with threads. **Currently the simulation with multiple threads is taking longer then with just one, it's a problem we are still trying to solve**.