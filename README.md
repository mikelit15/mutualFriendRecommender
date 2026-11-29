# Mutual friend recommender

Given one person's numeric ID, this PySpark assignment finds people they could meet through a friend. It reads a social graph in which each row lists a person and their direct connections. The output is a ranked list of up to ten IDs.

![The recommender returns 40, 50 for user 10 in the five-person example.](docs/screenshots/recommendations.png)

## How the ranking works

In the five-person example, user 10 knows 20 and 30. Both friends know 40, while only 20 knows 50. After excluding user 10 and their existing friends, the program prints `40, 50`. More mutual connections move a candidate up the list. The output includes just the IDs.

The same rule explains a result from the bundled graph. User 231 lists only 157. User 157 lists 95 and 231, leaving 95 as the sole recommendation. [LiveJournal adjacency list](soc-LiveJournal1Adj.txt)

## What a graph row means

The bundled file has 49,995 rows keyed by ID. The text before the tab is the person whose connections are listed. The text after it is a comma-separated list of IDs. In this dataset, 871 rows in this file have a person ID and no listed neighbors. The recommender follows the connections as written. It takes each listed edge in its recorded direction and stops after two steps.

The five-person graph gives three possible endpoints after two steps.

| Candidate ID | Appears in the lists of | Mutual connections | Outcome for user 10 |
| --- | --- | ---: | --- |
| 10 | 20 and 30 | 2 paths back to the starting user | Excluded before ranking |
| 40 | 20 and 30 | 2 | First |
| 50 | 20 | 1 | Second |

The program also excludes anyone already in user 10's direct list, even if a friend names that person. Only the surviving IDs are printed, separated by commas. A short recommendation list is a valid result.

## Where Spark and Python share the work

Spark splits the source rows into keys and neighbor lists, finds the requested user's row, and expands the other lists into `(person, friend)` pairs. It gathers the matching pairs for each direct friend. The Python driver then compares candidates with those accumulated pairs to count appearances. Candidate IDs are converted to integers, and Spark takes the first ten after sorting by count in descending order.

The graph stays in a plain text file for each run. The code repeatedly calls `collect()` inside the counting loop, bringing intermediate results back to the Python process. Two IDs in the same dataset can therefore take very different amounts of work. User 231 has one direct friend to inspect. User 95's row has dozens of connections. Each run computes its ranking from the selected person's two-hop neighborhood. [Graph transformations](homework_1.py)

## Tools and data

Michael Litvin wrote the assignment with collaborators Jason Haynberg and Tim Stumper. The Python source is a Google Colab export. Its opening cells set up Java and download the input from Google Drive. PyDrive handles the download in Colab. The repository includes the same input file, which makes the recommendation step usable in a local Spark session with Java. [Assignment source](homework_1.py)

## Try one ID

In the local Python 3.11, Java 17 and PySpark 3.5.8 setup, run the extracted assignment as `python recommend.py` beside `soc-LiveJournal1Adj.txt`. Enter `231` and expect `95`. The archived guide shows which Colab lines to omit, how to start one local worker, and the five-person sample input. [Local setup and example graph](https://github.com/mikelit15/mutualFriendRecommender/blob/44ce0973b163520dbe082115d97562fe5fa685a9/README.md) · [Spark runtime requirements](https://spark.apache.org/docs/3.5.8/)
