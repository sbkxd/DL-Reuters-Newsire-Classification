The goal of this project is to implement a Transformer-based text classifier for the Reuters Newswire dataset.
Unlike standard implementations, this architecture requires a dynamic Encoder stack where "intermediate"
blocks possess different feed-forward network (FFN) properties compared to the first and last blocks. We will
evaluate the performance impact of varying the depth of the encoder stack (3, 5, and 7 layers).
