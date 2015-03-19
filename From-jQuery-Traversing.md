[[‹ Part of the “Nokogiri for jQuery Users” series|From jQuery]]

Each jQuery traversing method is listed with its description (from the [jQuery documentation](http://api.jquery.com/category/traversing/)) and the Nokogiri recipe or equivalent.

### $('selector')

See `.find()` on this page.

### .add()

> Add elements to the set of matched elements.

Note that a `NodeSet` can be joined with another `NodeSet` using the `+` operator in Nokogiri.


### .andSelf()

> Add the previous set of elements on the stack to the current set.

(I think the Nokogiri equivalent is to collect element references in an actual Ruby collection/array of some sort.)


### .children()

> Get the children of each element in the set of matched elements, optionally filtered by a selector.

Nokogiri: `.children`

### .closest()

> Get the first ancestor element that matches the selector, beginning at the current element and progressing up through the DOM tree.

`.ancestors("selector").first` will return closest element or `nil`.

### .contents()

> Get the children of each element in the set of matched elements, including text and comment nodes.

To document.

### .each()

> Iterate over a jQuery object, executing a function for each matched element.

Nokogiri:

    some_nokogiri_nodes.each do |node|
        # something
    end


### .end()

> End the most recent filtering operation in the current chain and return the set of matched elements to its previous state.

(I think the Nokogiri equivalent is to collect element references in an actual Ruby collection/array of some sort.)

### .eq()

> Reduce the set of matched elements to the one at the specified index.

To document.

### .filter()

> Reduce the set of matched elements to those that match the selector or pass the function's test.

(I think the Nokogiri equivalent is to collect element references in an actual Ruby collection/array of some sort, and then iterate over them or use a Rubyism like [`.reject!`](http://www.ruby-doc.org/core/classes/Array.html#M000259).)

### .find()

> Get the descendants of each element in the current set of matched elements, filtered by a selector, jQuery object, or element.

Nokogiri equivalent: `.css(selector)`. Or you can use an XPath expression - see [`NodeSet#search`](http://nokogiri.rubyforge.org/nokogiri/Nokogiri/XML/NodeSet.html#M000250) and [`Node#xpath`](http://nokogiri.rubyforge.org/nokogiri/Nokogiri/XML/Node.html#M000241)

### .first()

> Reduce the set of matched elements to the first in the set.

Nokogiri: `.first`

### .has()

> Reduce the set of matched elements to those that have a descendant that matches the selector or DOM element.

To document.

### .is()

> Check the current matched set of elements against a selector, element, or jQuery object and return true if at least one of these elements matches the given arguments.

To document.

### .last()

> Reduce the set of matched elements to the final one in the set.

### .map()

> Pass each element in the current matched set through a function, producing a new jQuery object containing the return values.

Nokogiri:

    some_nokogiri_nodes.each do |node|
        # something
    end

### .next()

> Get the immediately following sibling of each element in the set of matched elements. If a selector is provided, it retrieves the next sibling only if it matches that selector.

Nokogiri: `.next_element`

### .nextAll()

> Get all following siblings of each element in the set of matched elements, optionally filtered by a selector.

To document.

### .nextUntil()

> Get all following siblings of each element up to but not including the element matched by the selector, DOM node, or jQuery object passed.

To document.

### .not()

> Remove elements from the set of matched elements.

(I think the Nokogiri equivalent is to collect element references in an actual Ruby collection/array of some sort. See `.filter()` above.)

### .offsetParent()

> Get the closest ancestor element that is positioned.

To document.

### .parent()

> Get the parent of each element in the current set of matched elements, optionally filtered by a selector.

To document.

### .parents()

> Get the ancestors of each element in the current set of matched elements, optionally filtered by a selector.

To document.

### .parentsUntil()

> Get the ancestors of each element in the current set of matched elements, up to but not including the element matched by the selector, DOM node, or jQuery object.

To document.

### .prev()

> Get the immediately preceding sibling of each element in the set of matched elements, optionally filtered by a selector.

To document.

### .prevAll()

> Get all preceding siblings of each element in the set of matched elements, optionally filtered by a selector.

To document.

### .prevUntil()

> Get all preceding siblings of each element up to but not including the element matched by the selector, DOM node, or jQuery object.

To document.

### .siblings()

> Get the siblings of each element in the set of matched elements, optionally filtered by a selector.

To document.

### .slice()

> Reduce the set of matched elements to a subset specified by a range of indices.

To document.