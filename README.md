# Mutual friend recommender

Given one person's numeric ID, this PySpark assignment finds people they could meet through a friend. It reads a social graph in which each row lists a person and their direct connections. The output is a ranked list of up to ten IDs.

![The recommender returns 40, 50 for user 10 in the five-person example.](docs/screenshots/recommendations.png)

## How the ranking works

In the five-person example, user 10 knows 20 and 30. Both friends know 40, while only 20 knows 50. After excluding user 10 and their existing friends, the program prints `40, 50`. More mutual connections move a candidate up the list. The output includes just the IDs.

The same rule explains a result from the bundled graph. User 231 lists only 157. User 157 lists 95 and 231, leaving 95 as the sole recommendation. [LiveJournal adjacency list](soc-LiveJournal1Adj.txt)

## Tools and data

Michael Litvin wrote the assignment with collaborators Jason Haynberg and Tim Stumper. The Python source is a Google Colab export. Its opening cells set up Java and download the input from Google Drive. PyDrive handles the download in Colab. PySpark reads tab-separated rows into a Spark RDD, expands each list into pairs, and sorts the candidate counts. The implementation collects intermediate results into Python lists, including inside nested loops, so a user with few connections makes a practical first example. [Assignment source](homework_1.py)

## Try one ID

In the local Python 3.11, Java 17 and PySpark 3.5.8 setup, run the extracted assignment as `python recommend.py` beside `soc-LiveJournal1Adj.txt`. Enter `231` and expect `95`. The archived guide shows which Colab lines to omit, how to start one local worker, and the five-person sample input. [Local setup and example graph](https://github.com/mikelit15/mutualFriendRecommender/blob/44ce0973b163520dbe082115d97562fe5fa685a9/README.md) · [Spark runtime requirements](https://spark.apache.org/docs/3.5.8/)
