##Experiment configuration (.xml)
[under construction]    

The file containing the experiment configuration is a xml file in which the parameters are equivalent to the ones passed in the command line interface. Next we show an example of such a xml configuration file and what should go in each tag:

	<enash-exploitation value="0.4" />                          <!-- Value of the exploitation in an e-nash strategy -->
    <egreedy-exploration value="0.2" />                         <!-- Value of the exploration in an e-greedy strategy -->
    <shuffle-match-list value="true" />                         <!-- Boolean indicating if the list of matches will be shuffled -->
    <scorechart-file value="config/scorechart_fortress.csv" />  <!-- Output file in CSV format with the results of every repetition of matches -->
    <output-spreadsheet value="score-chart.xls" />              <!-- .xml file with outputs results -->
    <output-intermediate value="intermediate" />                <!-- .xml file with intermediate results  -->
    <random-seed value="1" />                                   <!-- Integer number of random seed for experiments -->
    <repetitions value="30" />                                  <!-- Number of repetitions for the tournament/matches -->
    <match-pool-file value="results_demo/fortress1000.txt" />   <!-- .txt file with the results -->
    <num-matches value="1000" />                                <!-- Number of matches between a and b -->
    <round-robin value="true" />                                <!-- Boolean to indicate whether to create a tournament with all strategies or not -->
    <verbose value="true" />                                    <!-- Boolean that allows to prints informations about the games -->
    <plot value="false" />                                      <!-- Boolean that allows to plot the results -->

##Scorechart file
Some strategy selection techniques use prior knowledge in the form of a tournament score chart among strategies. The score chart is supplied in tag `scorechart-file` of [experiment configuration](#Experiment-configuration) file.

It is a `.csv` file where its first line has the list of strategies and from the second line onwards we have the percent of victories of an strategy against another (rows and columns follow the order from the first line).

For example, consider the following score chart file:

```
Xelnaga,CruzBot,NUSBot,Aiur,Skynet
50,26,86,73,73
74,50,80,67,16
14,20,50,74,97
27,33,26,50,79
27,84,3,21,50
```

The value on 2nd row, 2nd col (26) means that Xelnaga won CruzBot on 26% of matches. Note that 2nd row of the file is the 1st of the score chart. And the 1st strategy on the list is Xelnaga. 2nd col of the file refers to 2nd strategy on the list (CruzBot).
The value on 4th row, 1st col (14) means that NUSBot won Xelnaga on 14% of matches.Note that 4th row of the file is the 3rd of the score chart. And the 3rd strategy on the list is NUSBot. 1st col of the file refers to 1st strategy on the list (Xelnaga).

Note that diagonals are filled with 50, which means that strategies win 50% of matches against themselves (or that they would draw if allowed).
