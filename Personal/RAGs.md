RAGs are the talk of the town today, for all the right reason. It's very much the long term memory of a model, where instead of having everything in context, with RAG you can put things in a database store and pull out that exact document and refer to the same whenever one needs it. 
Today I sat down to understand how it really works under the hood. 

RAGs simply stand for Retrieval Augmented Generation. So essentially it looks through a corpus of documents, and takes input from the user, find the most relevant information and generates response accordingly.

Since model automatically handles the generation part, the most important part is retrieval which mean given the query and a corpus of document find the most relevant document and then refer the same. Think about how you would implement this. 


### Temperature

To really understand we need to understand how a machine generates text. Since it's all
matrix multiplication under the hood the next generation would look a group of matrix values.

## Embedding


### RNN
![[Pasted image 20250901000401.png]]

The vanishing/exploding gradient problem: A tiny change each gradient goes on each layer hence keeps on increasing exponentially.

Vanishing gradient -> optimization takes too small network.
Exploding gradient -> takes overly large steps.

Sigmoid Activation Function -> Takes any x axis co-ordinate and turns it into any y-axis co-ordinate between 0 to 1.
TanH activation function -> Takes any x axis co-ordinate and turns it into any y-axis co-ordinate between -1 to 1.