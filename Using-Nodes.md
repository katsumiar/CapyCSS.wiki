Let's write a script to obtain the maximum value from a double-type array. We import the MathNet.Numerics.Statistics namespace, place a list-type node that contains double-type elements, create an array from that node, and connect it to MathNet.Numerics.Statistics.Maximum(double[]).

In CapyCSS, the Sequence serves as the starting point of execution. For this case, we place a ResultSequence node, connect it to its result, and execute "Run." As a result, 7 is returned.

![UsingNodes](https://user-images.githubusercontent.com/63950487/224489582-ee7783c4-033e-4002-a601-706fd4cfb94a.gif)