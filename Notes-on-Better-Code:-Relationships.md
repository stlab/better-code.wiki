Some thoughts on [this presentation](https://youtu.be/ejF6qqohp3M):

# @dabrahams


- [Here](https://youtu.be/ejF6qqohp3M?t=315) it says a relation is "distinct from a function in that the first entity does not uniquely determine the second.”

  Phrasing could be confusing depending on interpretation.  For example, sin(x) is a function.  sin(0) = 0 and sin(π) = 0.  So you could say the first entity (domain) does not uniquely determine the second (range): there are (at least) two elements of the domain that produce the same range value.  

  It would be more easily grasped to say that a relationship can be one-to-many, many-to-many, etc, and that a function is a special subclass of relation that is one-to-one or many-to-one.  I think that’s also more useful than just saying they’re distinct because it shows that functions are a refinement of relations.

- [Here](https://youtu.be/ejF6qqohp3M?t=371) "is married to" is given as an example of a relationship, but an opportunity is missed to say that this is a symmetric relationship, and not all relationships are like that.  I'd give a > b as an asymmetric relationship.

- On constraints [this example](https://youtu.be/ejF6qqohp3M?t=402) doesn't illustrate clearly how the dependent thing is a relationship: what are the related entities in ”for the result of division to be well-defined?”  It's just not obvious on its face.  I could see, for example, ”b <= a is required for a % b == 0 (a to be divisible by b) where a, b are natural numbers.”  b <= a is the constraint and the dependent relationship is a is divisible by b.  But that doesn't make a very compelling case for the importance of constraints.  So it's unclear what you're getting at by defining the term.

- Then it goes on to say that constraints are related to implication without describing what that relationship is.  Why so vague?  If a is a constraint for b, then b implies a; it's that simple! 

- [Here](https://youtu.be/ejF6qqohp3M?t=453) there is a presentation of a notation that seems to conflict with the initial definition of a relation being a set of *ordered pairs* mapping entities from a domain to a range.  The diagram shows three entities, not a pair.  Where are the domain and range?

- [Here](https://youtu.be/ejF6qqohp3M?t=541) directionality is added to the diagram and it is stated that (entities) “b and c implies a.” What other kind of entities can imply other entities? Only logical assertions, i.e. predicates, i.e. relationships.  So this description only makes sense if the entities are themselves relationships.  I don't know what's being aimed for, but it doesn't make any sense to me.