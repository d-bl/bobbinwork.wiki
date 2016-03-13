By conventions lace makers mark twists in pair diagrams with short perpendicular lines. In our application this line goes approximately through the centre of a pair segment.

The figures below inspired the approximation (no need to be exact) of `t`. The final calculation used to be in the method ```Annotations.createTwistMark```. The black figures are adapted screen shots from the interactive pages of [AbleStable](http://www.ablestable.com/play/bezier/), follow the link to _Understanding Bezier Curves_

The basic idea for calculation: the ratio of the distances of the end points to both control points. Just `r1/(r1+r4)` is too simple as thus the direction would play no role.

![](https://raw.githubusercontent.com/wiki/d-bl/bobbinwork/images/bezier/Divide.gif)

Inspiration for the correction:

![](https://raw.githubusercontent.com/wiki/d-bl/bobbinwork/images/bezier/divide2.png)

The following diagram illustrates the variables used in further calculations.

![](https://raw.githubusercontent.com/wiki/d-bl/bobbinwork/images/bezier/Casteljau.png)

<!-- Start of StatCounter Code for Default Guide -->
<script type="text/javascript">
var sc_project=10867011; 
var sc_invisible=0; 
var sc_security="d3262d02"; 
var scJsHost = (("https:" == document.location.protocol) ?
"https://secure." : "http://www.");
document.write("<sc"+"ript type='text/javascript' src='" +
scJsHost+
"statcounter.com/counter/counter.js'></"+"script>");
</script>
<noscript><div class="statcounter"><a title="shopify
analytics ecommerce tracking"
href="http://statcounter.com/shopify/" target="_blank"><img
class="statcounter"
src="http://c.statcounter.com/10867011/0/d3262d02/0/"
alt="shopify analytics ecommerce
tracking"></a></div></noscript>
<!-- End of StatCounter Code for Default Guide -->