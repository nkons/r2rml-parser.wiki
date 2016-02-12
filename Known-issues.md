1. Blank node labels are mixed, probably by the Jena framework. E.g, instead of _:Student10 the produced blank node for a command to generate a blank node with the label "Student10" will be _:AStudent10

1. URI names will be escaped using %20 instead of + for spaces, e.g. an example URI will be 
<http://example.com/Student/10/Venus%20Williams> and not <http://example.com/Student/10/Venus+Williams>

1. Error messages have yet to become more descriptive

1. NQuads are not supported yet