# FAQ
## Topics
Questions are sorted below by topic, in the order covered in the course.  If you have a question not covered here, make sure to ask it on the Issues board.

### XML
* [How do I deal with overlapping elements?](#overlap)
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
### Answers
#### <a name="overlap"></a>How do I deal with overlapping elements? by [@djbpitt](https://github.com/djbpitt)
Here are three approaches:

* Fragmentation. If a theme shows up in several lines of a song, you may be able to tag it separately in each line. This is sensible if you don't need to pay attention to the continuity, that is, at whether, for example, the references to, say, "love" in lines 2 and 3 should be considered one long reference or two short ones.
* Discontinuous virtual elements. If you do care about those connections, you can tag the references or themes in the lines separately, but unite them with a shared attribute value. For example, you can have two elements with an attribute called "group" with a numerical value. All elements that have the same value for the "group" attribute would be considered to function as a single discontinuous virtual unit.
* Milestones. Milestones are empty elements that can be used to fake start and end tags in overlapping situations. In the Text Encoding Initiative (TEI), which we'll look at later, people sometimes need to tag paragraphs, but also pages, and since page breaks can fall in the middle of paragraphs, it isn't possible to use start and end tags for both page ranges and paragraph ranges. The milestone approach might tag all of the paragraphs with start and end tags, but it then uses empty <pb/> (= page break) tags to show where one page ends and the next begins. Empty elements can have attributes, so you can even record a page number, if you need to.
If you're thinking that none of these is particularly satisfactory, welcome to the club! There are markup languages under development that permit overlapping start and end tags, but none is sufficiently mature for real production use. In my own work, I've used all three of the strategies above, depending on the nature of the data and my research focus.

