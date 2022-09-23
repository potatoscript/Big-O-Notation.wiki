Big-O notation is used for "time complexity" and "space complexity."

* Finding a specific item in a Hash is faster than in an Array
* Avoid nested loops
* Watch out for accidental DB queries when generating lists in your views

<html>
<body>
<!--StartFragment-->

Big O | Rank | Meaning
-- | -- | --
O(1) | 😎 | Speed doesn't depend on the size of the dataset
O(log n) | 😁 | 10x the data means 2x more time
O(n) | 😕 | 10x the data means 10x more time
O(n log n) | 😖 | 10x the data means about 20x more time
O(n^2) | 😫 | 10x the data take 100x more time
O(2^n) | 😱 | The dilithium crystals are breaking up!

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

So when someone says Array#bsearch is better than Array#find 
because it's O(log n) vs O(n) you can just compare 😁 to 😕 and 
see that they might be onto something.
