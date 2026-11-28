# Mutual friend recommender

Enter a user ID and this PySpark assignment recommends up to ten people that user's friends already know. It looks two steps out in the supplied friendship graph, excludes the user and their direct friends, and ranks the remaining IDs by the number of times they occur.

## Run a recommendation

The [assignment source](homework_1.py) is a Google Colab export. Its opening cells use notebook shell commands, install Java at a Linux-specific path, and download data from Google Drive. The same [adjacency list](soc-LiveJournal1Adj.txt) is already in this repository.

1. Use Python 3.11 and Java 17, with `java` on your path or `JAVA_HOME` set. Install the packages imported by the recommendation code with `python -m pip install "pyspark==3.5.8" pandas`. If Spark starts a different Python interpreter, set `PYSPARK_PYTHON` to the full path of the Python executable in that environment. See the [Spark 3.5.8 runtime requirements](https://spark.apache.org/docs/3.5.8/).
2. From `homework_1.py`, copy everything from `from pyspark.sql import *` through the final `print` into a local file named `recommend.py`. Keep that file and `soc-LiveJournal1Adj.txt` in the same working directory. In the copy, use `spark = SparkSession.builder.master("local[1]").getOrCreate()` to start Spark with one local worker thread.
3. Run `python recommend.py`. At **Input a user ID**, enter `231` to try the bundled data. User 231 lists one friend, 157. User 157 lists 95 and 231, so the only recommendation is `95`.

The program prints a comma-separated list. A short list means fewer than ten candidates qualified. Every ID must be numeric because the final ranking converts candidate IDs to integers.

## Try a five-person graph

For a smaller example, create a separate working directory with a copy of `recommend.py`. Save the five tab-separated rows below as `soc-LiveJournal1Adj.txt` there. Each row starts with one person's ID, followed by a tab and a comma-separated list of direct friends.

```text
10	20,30
20	10,40,50
30	10,40
40	20,30
50	20
```

Run the same command from that directory and enter `10`. Both friends, 20 and 30, know 40. Only 20 knows 50, so 40 ranks first.

![The recommender returns 40, 50 for user 10 in the five-person example.](docs/screenshots/recommendations.png)

*The program prints candidate IDs in ranked order. It counts the mutual connections internally.*

The implementation repeatedly collects intermediate Spark results into Python lists, including inside nested loops. Use a low-degree ID for a first run on the bundled data.

The assignment credits Michael Litvin for the implementation and Jason Haynberg and Tim Stumper as collaborators.
