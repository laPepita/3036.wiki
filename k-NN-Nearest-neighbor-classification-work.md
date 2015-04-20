20/04/2015 10:00am start
------------------------
https://www.youtube.com/watch?v=k_7gMp5wh5A
------------------------
https://www.youtube.com/user/victorlavrenko

Complexity is one of the weaker points of this algorithm
Another issue is if you have incorrect data or outliers that can incorrectly label a large "shape area" to a class. To avoid this we can match it to a few nearest neighbors.
We build an algorithm around the intuition of nearest neighbor.

If we have a set of points (x,y); two classes.
Use intuition to classify a new point (**X**).
 * find the most similar training example (**X'**)
 * predict its class **y'**
  
### So the algorithm goes:
Given:
* training exmaples{xi,yi}
  * xi... attribute-value representaion of examples
  * yi.... class label: {ham,spam}, digit {0,1,2...9} etc.
* testing point x that we want to classify
then
* Computer distance D(x,xi) to every training example xi
* selesct k closest instances xi1......xik and their labels yi1.....yik
* output the class y* which is most frequent in yi1....yik