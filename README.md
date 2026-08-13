# CPP-Hash-Table-Sentiment-Analysis
C++ sentiment analysis program using a custom hash table with separate chaining to analyze movie reviews and classify user-entered text based on learned word sentiment scores.

This implementation uses a custom polynomial-style hash function and stores WordEntry objects in linked-list buckets, so collisions are handled through separate chaining.
When a word appears repeatedly, the program tracks its occurrence count and cumulative review score, then calculates an average sentiment value for that word.
The program then processes a labeled movie-review dataset, inserts individual words and their associated scores into a hash table, and uses those learned averages to classify newly entered reviews into positive or negative sentiment categories.
