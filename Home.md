# Overview #

A picture says more than a thousands words:

![](https://raw.githubusercontent.com/wiki/jo-pol/bobbinwork/images/screenshot.png)

* [user guide.zip](https://raw.githubusercontent.com/wiki/jo-pol/bobbinwork/wikispaces-20140922-HTML.zip)
HTML files exported from the former [wikispace](http://bobbinwork.wikispaces.com/) sorry, the pages still have the wrong absolute links
* releases (.jar files)
  * [dec 2011](http://web.archive.org/web/20120907093429/http://code.google.com/p/bobbinwork/downloads/detail?name=BwDiagrams-rel-2.1.711.jar&can=2&q=) external examples, [GPL-v3](http://www.gnu.org/licenses/gpl.html) license
  * [feb 2008](http://web.archive.org/web/20150315115301/https://code.google.com/p/bobbinwork/downloads/detail?name=bwViewer.jar&can=2&q=) restrictive license but embedded examples
* [diagrams.zip](https://raw.githubusercontent.com/wiki/jo-pol/bobbinwork/diagrams.zip)
the XML files contain input for the application for sample diagrams, the corresponding PNG files are previews

# Why #

General purpose graphical tools don't understand the relations between the dots and lines of a lace design, so you have to do a lot of thinking to create and maintain the relationships, if possible at all. Graphical tools adapted for bobbin lace makers simplify the creational phase of some of the tasks, but don't solve the fundamental cohesion problem. Thus adjusting a design is still a tedious task.

# What #

The BobbinWork approach closely follows how a lace maker learns and applies the stitches in working order and thus creates and maintains the cohesion missed elsewhere. A single design can have various presentations, create just one to get them all at your finger tips:
  * descriptive instructions (presented as a folding tree for as much or little detail as desired)
  * thread diagrams
  * pair diagrams
  * prickings with conventions that can vary per lace style (not yet implemented)
  * animation (not unlike a [voodoo board](http://www.mail-archive.com/search?q=voodoo&l=lace%40arachne.com))
    * walk through the descriptive instructions to highlight the corresponding part in the diagram or vice versa,
    * generate a sequence of screen shots of the diagrams. Other tools can turn these screen shots in animated gifs or interactive slide shows.

# In practice #

The polar grid generator is not yet integrated. It allows for stitches with a constant shape, not high at the inside and wide at the outside.

The main application can't yet:
  * add pairs nor throw them out again
  * make knots nor sewings
  * let you drag and drop stitches around
it can:
  * construct basic and complex stitches from cross and twist
  * apply stitches in simple and complex grounds
  * make a variation of a complex ground with a few clicks
  * use pairs as threads
  * apply threads with different colors and widths
  * gimps (solitaire thick threads) are mimicked by using a pair as a thread (unfortunately a gimp is usually an added pair)
