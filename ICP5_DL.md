**### Tensor board **

# Parameters
learning_rate = 0.002
training_iters = 10000
display_step = 1000
n_input = 4

# number of units in RNN cell
n_hidden = 450

# 2-layer LSTM, each layer has n_hidden units.
rnn_cell = rnn.MultiRNNCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])


![](https://github.com/burrav93/CS5590-DEEPLEARNING/blob/master/DeepLearning_Lesson5_SouceCode/TB_Graph.jpg)

![](https://github.com/burrav93/CS5590-DEEPLEARNING/blob/master/DeepLearning_Lesson5_SouceCode/TB_Scalars.jpg)